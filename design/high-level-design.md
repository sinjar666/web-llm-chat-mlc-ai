# WebLLM Chat — High Level Design (HLD)

## 1. Overview

This document describes the major modules of the WebLLM Chat application, their responsibilities, their relationships to one another, and the primary data flows between them. It is intended for engineers who need to understand the system before making changes or adding new features.

---

## 2. Module Map

```
web-llm-chat/
├── app/
│   ├── client/          ← LLM back-end abstraction
│   ├── components/      ← React UI components
│   ├── config/          ← Build-time and runtime configuration
│   ├── locales/         ← i18n strings (20+ languages)
│   ├── store/           ← Zustand global state stores
│   ├── templates/       ← Built-in chat persona templates
│   ├── utils/           ← Shared utility functions
│   └── worker/          ← Service Worker & Web Worker entry points
├── public/              ← Static assets, PWA manifest
└── scripts/             ← Dev/deploy helper scripts
```

---

## 3. Module Descriptions

### 3.1 LLM Client Layer (`app/client/`)

**Purpose:** Provide a uniform interface to send chat completions to any inference back-end, abstracting over where and how inference runs.

**Files:**

| File | Responsibility |
|---|---|
| `api.ts` | Abstract base class `LLMApi`, shared types (`ChatOptions`, `LLMConfig`, `RequestMessage`, `ModelRecord`) |
| `webllm.ts` | `WebLLMApi` — wraps `@mlc-ai/web-llm`; manages Service Worker / Web Worker engine lifecycle |
| `mlcllm.ts` | `MlcLLMApi` — talks to a user-hosted MLC-LLM server via HTTP fetch |

**Key interface (`LLMApi`):**

```typescript
abstract class LLMApi {
  abstract chat(options: ChatOptions): Promise<void>;
  abstract abort(): Promise<void>;
  abstract models(): Promise<ModelRecord[] | Model[]>;
}
```

**Engine selection (WebLLMApi):**

```
Constructor(type)
    ├─ "serviceWorker" → ServiceWorkerMLCEngine (preferred)
    └─ "webWorker"     → WebWorkerMLCEngine (fallback)
```

**Config change detection:** `WebLLMApi` tracks the last `LLMConfig` used and calls `engine.reload()` only when the model or generation parameters change — avoiding expensive re-initialisation on every message.

---

### 3.2 State Management Layer (`app/store/`)

All stores are created with `createPersistStore` (a thin wrapper around `zustand/combine + zustand/persist`) and serialised to `localStorage`.

#### 3.2.1 Chat Store (`chat.ts`) — `StoreKey.Chat`

**Purpose:** Manage all chat sessions and message history.

**State shape:**

```typescript
{
  sessions: ChatSession[];       // all sessions, newest first
  currentSessionIndex: number;   // active session pointer
}
```

**`ChatSession` shape:**

```typescript
{
  id: string;
  topic: string;                 // auto-generated or user-set title
  memoryPrompt: string;          // compressed history summary
  messages: ChatMessage[];
  stat: ChatStat;                // token/word/char counts
  lastUpdate: number;
  lastSummarizeIndex: number;    // up to which message summarisation has run
  clearContextIndex?: number;    // manual context-break marker
  isGenerating: boolean;
  template: Template;            // per-session persona
}
```

**Key actions:**

| Action | Description |
|---|---|
| `newSession(template?)` | Creates a blank session, optionally pre-loaded with a template |
| `deleteSession(index)` | Removes session; shows 5-second undo toast |
| `selectSession(index)` | Switches active session |
| `moveSession(from, to)` | Reorders session list (drag-and-drop) |
| `onUserInput(content, llm, images?)` | Core action: prepends template, creates messages, calls `llm.chat()` |
| `onNewMessage(message, llm)` | Post-response hook: updates stats, triggers session summarisation |
| `summarizeSession(llm)` | Uses the LLM itself to generate a topic title and compress history into `memoryPrompt` |
| `getMessagesWithMemory()` | Returns the messages sent to the LLM (recent window + system prompt + memory) |
| `updateCurrentSession(updater)` | Immer-style functional update on the active session |

#### 3.2.2 App Config Store (`config.ts`) — `StoreKey.Config`

**Purpose:** Hold all user preferences and the active model configuration.

**Key config fields:**

| Field | Type | Description |
|---|---|---|
| `modelClientType` | `ModelClient` | `webllm` or `mlc-llm-api` |
| `modelConfig.model` | `Model` | Active model identifier string |
| `cacheType` | `CacheType` | `cache` (Cache API) or `index_db` (IndexedDB) |
| `theme` | `Theme` | `auto`, `light`, or `dark` |
| `submitKey` | `SubmitKey` | Which key combination sends a message |
| `historyMessageCount` | `number` | Number of past messages included in each request |
| `sendMemory` | `boolean` | Include compressed memory prompt in requests |
| `enableThinking` | `boolean` | Enable extended thinking for Qwen3 models |
| `logLevel` | `LogLevel` | loglevel log verbosity |
| `enableInjectSystemPrompts` | `boolean` | Prepend default system prompt to every conversation |
| `compressMessageLengthThreshold` | `number` | Token threshold that triggers history summarisation |

**Key actions:**

| Action | Description |
|---|---|
| `selectModel(model)` | Switches model and applies its `recommended_config` |
| `setModels(models)` | Replaces model list (used when fetching from MLC-LLM server) |
| `reset()` | Restores all defaults |
| `update(updater)` | Functional update (generic) |

#### 3.2.3 Template Store (`template.ts`) — `StoreKey.Templates`

**Purpose:** Manage user-created and built-in chat personas ("templates" / "masks").

**`Template` shape:**

```typescript
{
  id: string;
  name: string;
  avatar: string;       // emoji code or "mlc-ai"
  context: ChatMessage[]; // system/seed messages
  lang: Lang;
  builtin: boolean;
  hideContext?: boolean;
  syncGlobalConfig?: boolean;
  createdAt: number;
}
```

`getAll()` merges user templates with `BUILTIN_TEMPLATES` from `app/templates/`.

#### 3.2.4 Prompt Store (`prompt.ts`) — `StoreKey.Prompt`

**Purpose:** Manage user-created and built-in prompt shortcuts (accessed via `/` in the chat input).

Uses **Fuse.js** for fuzzy-search over prompt titles. The `SearchService` singleton maintains two separate Fuse indexes (user prompts and built-in prompts) and merges results.

---

### 3.3 React Component Layer (`app/components/`)

Components are organised by feature. Heavy components are loaded via `next/dynamic` (code-split) to keep the initial bundle small.

#### 3.3.1 Application Shell

```
<Home />         ← Root client component; initialises WebLLM/MLC-LLM APIs,
                   provides them via React Context, handles service-worker negotiation
  └─ <Screen />  ← HashRouter view; renders SideBar + route outlet
       ├─ <SideBar />        ← Session list, navigation, theme toggle
       └─ Route outlet:
            ├─ /           → <Chat />
            ├─ /chat       → <Chat />
            ├─ /settings   → <Settings />
            └─ /templates  → <TemplatePage />
```

#### 3.3.2 `<Home />` — `home.tsx`

Primary responsibilities:
- Detects Service Worker availability; falls back to Web Worker after a 2-second timeout.
- Checks WebGPU availability via the Service Worker before committing to `ServiceWorkerMLCEngine`.
- Creates `WebLLMApi` or `MlcLLMApi` instances and exposes them through `WebLLMContext` and `MLCLLMContext`.
- Applies the user's theme preference to `<body>` class names.
- Loads async fonts after hydration.
- Handles hydration: renders `<Loading />` until React hydrates.

#### 3.3.3 `<SideBar />` — `sidebar.tsx`

- Renders the list of chat sessions using `<ChatList />`.
- Provides new-session, delete-session, and navigation-to-settings controls.
- Implements resizable sidebar width using pointer events stored in `useAppConfig`.
- Keyboard shortcuts: `Alt/Ctrl + ↑/↓` to navigate sessions.
- Theme toggle cycles through `Auto → Light → Dark`.

#### 3.3.4 `<Chat />` — `chat.tsx`

The largest and most complex component. Key sub-responsibilities:

| Concern | Implementation |
|---|---|
| Message rendering | Maps `session.messages` to `<ChatMessage>` items |
| Streaming indicator | `streaming: true` flag on bot messages |
| Auto-scroll | `scrollToBottom()` pinned unless user scrolled up |
| Input handling | Textarea with auto-grow, paste-image support, file upload |
| Submit key | Configurable (`Enter`, `Ctrl+Enter`, etc.) |
| Prompt search | `/` prefix opens `<PromptHints>` using `SearchService` |
| Chat commands | `:new`, `:next`, `:prev`, `:clear`, `:del` via `useChatCommand` |
| Image upload | `compressImage()` utility; appended as `MultimodalContent` |
| Stop generation | Calls `llm.abort()` |
| Model selection | Inline `<ModelSelect />` modal |
| Export | `<ExportMessageModal />` modal |
| Session config | `<SessionConfigModel />` for per-session template/topic editing |
| Thinking mode | Displays `<think>` block content only when `enableThinking` is on |

#### 3.3.5 `<Settings />` — `settings.tsx`

Provides a comprehensive settings panel covering:
- Model client type selection (WebLLM vs MLC-LLM API)
- Model and generation parameter configuration (`<ModelConfigList />`)
- Submit key, font size, theme
- Message history and memory settings
- Prompt library management (add, edit, delete, search)
- Cache type and log level

#### 3.3.6 `<TemplatePage />` — `template.tsx`

Displays built-in and user-created persona templates. Allows:
- Creating a new template from the current session's context
- Selecting a template to start a new chat session
- Deleting user-created templates

#### 3.3.7 `<ModelSelect />` — `model-select.tsx`

A modal search/filter component for selecting a model:
- Filters by model family (Llama, Phi, Qwen, Gemma, DeepSeek, …)
- Full-text search across model names
- Groups variants (quantisation levels) under a collapsible row
- Shows vendor icons sourced from `app/utils/model.tsx`

#### 3.3.8 `<Markdown />` — `markdown.tsx`

Rich-text renderer backed by `react-markdown` with the following plugins:

| Plugin | Function |
|---|---|
| `remark-math` | Parse `$inline$` and `$$block$$` math |
| `rehype-katex` | Render math with KaTeX |
| `remark-gfm` | GitHub Flavored Markdown (tables, task lists, strikethrough) |
| `remark-breaks` | Soft line breaks |
| `rehype-highlight` | Syntax highlighting for code blocks |
| Custom `PreCode` | Adds copy button; detects and renders Mermaid diagrams |
| Custom `Mermaid` | Renders Mermaid diagrams; click to view SVG in a modal |

Pre-processing steps before rendering:
1. `escapeDollarNumber` — prevents `$123` from being parsed as math
2. `escapeBrackets` — converts `\(…\)` and `\[…\]` LaTeX syntax to `$…$` / `$$…$$`

#### 3.3.9 `<Exporter />` — `exporter.tsx`

Multi-step export wizard:
1. **Select** — choose which messages to include via `<MessageSelector />`
2. **Preview** — preview as Markdown or as an image

Export formats:
- **Markdown**: copy to clipboard or download as `.md` file
- **PNG image**: render message DOM to canvas via `html-to-image`; copy to clipboard or share via Web Share API

---

### 3.4 Worker Layer (`app/worker/`)

#### 3.4.1 Service Worker (`service-worker.ts`)

- Built with Serwist; precaches all static assets.
- Handles a keep-alive ping route (`/ping.txt`) with a 365-day `CacheFirst` strategy to prevent the browser from discarding the worker.
- Instantiates `ServiceWorkerMLCEngineHandler` on the first message (lazy initialisation).
- Responds to `checkWebGPUAvilability` messages so the main thread can decide whether to proceed with WebGPU.

#### 3.4.2 Web Worker (`web-worker.ts`)

- A minimal wrapper that instantiates `WebWorkerMLCEngineHandler` on the first message and forwards all subsequent messages to it.
- Used as the fallback when the Service Worker is unavailable.

---

### 3.5 Configuration Layer (`app/config/`)

| File | Responsibility |
|---|---|
| `build.ts` | Reads git commit hash/date and `BUILD_MODE` at build time |
| `client.ts` | `getClientConfig()` — reads build config from a `<meta name="config">` tag on the client or directly from `getBuildConfig()` on the server |

---

### 3.6 Utilities (`app/utils/`)

| File | Key Exports |
|---|---|
| `store.ts` | `createPersistStore` — factory for Zustand persist stores |
| `token.ts` | `estimateTokenLength` — fast heuristic token count (ASCII ≈ 0.25–0.5, Unicode ≈ 1.5 tokens) |
| `model.tsx` | `collectModelTable`, `collectModels`, `modelDetailsList` (vendor icons) |
| `format.ts` | `prettyObject` — pretty-prints objects for error display |
| `clone.ts` | `deepClone` — deep-copies store state before mutations |
| `merge.ts` | Deep-merge utility for locale partial overrides |
| `cors.ts` | CORS proxy helpers (unused in main flow; for self-hosted proxy mode) |
| `object.ts` | Generic object utilities |

Top-level `app/utils.ts` exposes UI utilities: `copyToClipboard`, `downloadAs`, `compressImage`, `readFromFile`, `useMobileScreen`, `isVisionModel`, `getMessageTextContent`, `getMessageImages`, `fixMessage`.

---

### 3.7 Internationalization (`app/locales/`)

- `index.ts` — auto-selects locale; exports `Locale` (active strings), `getLang()`, `changeLang()`.
- `cn.ts` — reference locale; defines the full `LocaleType` type.
- All other locale files (`en.ts`, `ar.ts`, `de.ts`, …) export a `PartialLocaleType` merged with English.
- `getLang()` returns the ISO code; `getISOLang()` returns the IETF tag for `<html lang>`.

---

### 3.8 Templates (`app/templates/`)

- `typing.ts` — `BuiltinTemplate` type.
- `en.ts` — English built-in templates (GitHub Copilot, Prompt Improver, CAN coder, Expert, …).
- `index.ts` — exports `BUILTIN_TEMPLATES` (all language templates) and `BUILTIN_TEMPLATE_ID`.

---

## 4. Context API

Two React Contexts bridge the `<Home />` initialisation logic with deeply nested consumer components:

| Context | Type | Consumer |
|---|---|---|
| `WebLLMContext` | `WebLLMApi \| undefined` | `<Chat />`, `<Settings />` |
| `MLCLLMContext` | `MlcLLMApi \| undefined` | `<Chat />` |

Components select the correct API instance at runtime based on `config.modelClientType`.

---

## 5. Routing

React Router DOM's `HashRouter` is used (not Next.js file-based routing) for client-side navigation. All routes are defined in `<Screen />`:

| Path | Component | Description |
|---|---|---|
| `/` | `<Chat />` | Default chat view |
| `/chat` | `<Chat />` | Chat view (explicit) |
| `/settings` | `<Settings />` | Settings panel |
| `/templates` | `<TemplatePage />` | Template library |

Hash-based routing allows the app to be deployed as a static export without server-side routing configuration.

---

## 6. Model Lifecycle

```
User selects model in <ModelSelect />
        │
        ▼
useAppConfig.selectModel(model)
  └─ Applies recommended_config (temperature, top_p, etc.)

First chat message sent:
        │
        ▼
WebLLMApi.chat(options)
  ├─ isDifferentConfig(options.config) → true (first time)
  ├─ initModel(onUpdate)
  │   ├─ engine.setInitProgressCallback(report → onUpdate(report.text))
  │   └─ engine.reload(model, config)
  │       ├─ Downloads model weights (shown as progress in chat bubble)
  │       └─ Compiles WGSL compute shaders via WebGPU
  └─ initialized = true

Subsequent messages (same model):
        │
        ▼
WebLLMApi.chat(options)
  └─ isDifferentConfig() → false → skips initModel()
```

---

## 7. Memory & History Summarisation

To keep context windows manageable, the application implements an automatic summarisation pipeline:

```
After each bot response:
  summarizeSession(llm)
    │
    ├─ Count tokens in messages since lastSummarizeIndex
    ├─ If count > compressMessageLengthThreshold (default 1000 tokens):
    │   ├─ Collect messages[lastSummarizeIndex … N]
    │   ├─ Call llm.chat({ messages: [...history, summarise_prompt] })
    │   ├─ Store result as session.memoryPrompt
    │   └─ Update lastSummarizeIndex = N
    │
    └─ If enableAutoGenerateTitle && topic === DEFAULT_TOPIC:
        ├─ Call llm.chat({ messages: [...recent, title_prompt] })
        └─ Store trimmed result as session.topic
```

`getMessagesWithMemory()` constructs the message array sent to the LLM:
1. System prompt (if `enableInjectSystemPrompts`)
2. Memory prompt (if `sendMemory` and `memoryPrompt` is non-empty)
3. Last `historyMessageCount` messages (default 4)

---

## 8. Image & Vision Support

The application supports multimodal (vision) models:

- `isVisionModel(model)` detects models with vision capability (e.g., Phi-3.5-vision-instruct).
- Users can paste images or use the upload button in the chat input.
- `compressImage(file, maxSize)` resizes/recompresses images to stay under a size limit.
- Images are encoded as base64 data URLs and attached as `MultimodalContent` items in the message.
- The `RequestMessage.content` field is `string | MultimodalContent[]` to accommodate both text-only and multimodal messages.

---

## 9. Theme System

Three themes are supported (`auto`, `light`, `dark`):
- `useSwitchTheme()` hook in `home.tsx` adds `"light"` or `"dark"` to `document.body.classList`.
- SCSS variables in `styles/globals.scss` are overridden by class selectors `.dark` and `.light`.
- `theme-color` meta tags are updated dynamically for mobile browser chrome.
- Individual components opt out of theme inversion using the `no-dark` CSS class.

---

## 10. Error Handling Strategy

| Layer | Strategy |
|---|---|
| Component | `<ErrorBoundary />` wraps the entire app; catches React render errors |
| LLM init | `initModel()` errors are caught; error message shown in the chat bubble via `onError` |
| WebGPU unavailable | Error message includes a link to the WebGPU compatibility chart |
| Streaming parse error | Logged; stream continues; individual chunk errors do not abort the response |
| AbortError | Detected by name; silently ignored (user clicked Stop) |
| Network error (MLC-LLM) | `onError` callback propagates the error message to the chat |
