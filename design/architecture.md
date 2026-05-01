# WebLLM Chat — Architecture Document

## 1. Executive Summary

WebLLM Chat is a fully client-side AI chat application that runs large language models (LLMs) natively inside the browser using WebGPU. No data is sent to a remote server for inference; the model weights are downloaded once to the browser and all subsequent inference runs locally. The application is built with Next.js 13 (App Router) and React 18, and it ships as a Progressive Web App (PWA).

Two inference back-ends are supported:

| Back-end | Where inference runs | How it works |
|---|---|---|
| **WebLLM** (default) | Browser (WebGPU) | `@mlc-ai/web-llm` runs inside a Service Worker or Web Worker |
| **MLC-LLM API** | Remote server | HTTP calls to any OpenAI-compatible `/v1/chat/completions` endpoint |

---

## 2. System Context Diagram

```
┌──────────────────────────────────────────────────────────────────────┐
│                          User's Browser                              │
│                                                                      │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │                    Next.js / React SPA                       │    │
│  │  (Rendered once; all subsequent navigation is client-side)   │    │
│  └──────────────────────────┬──────────────────────────────────┘    │
│                             │                                        │
│          ┌──────────────────┼──────────────────┐                    │
│          ▼                  ▼                  ▼                    │
│  ┌───────────────┐ ┌────────────────┐ ┌──────────────────┐         │
│  │ Service Worker│ │  Web Worker    │ │  IndexedDB /     │         │
│  │ (MLC Engine)  │ │  (MLC Engine)  │ │  Cache Storage   │         │
│  │  WebGPU       │ │  WebGPU        │ │  (model weights) │         │
│  └───────────────┘ └────────────────┘ └──────────────────┘         │
│                                                                      │
└─────────────────────────────────────────┬────────────────────────────┘
                                          │  (optional, MLC-LLM mode only)
                                          ▼
                               ┌─────────────────────┐
                               │  MLC-LLM API Server  │
                               │  (user-hosted)       │
                               │  /v1/chat/completions│
                               └─────────────────────┘
```

---

## 3. High-Level Architecture

### 3.1 Tier Breakdown

```
┌────────────────────────────────────────────────────────┐
│  Presentation Layer (React Components)                 │
│  Home · SideBar · Chat · Settings · TemplatePage       │
│  Markdown · Exporter · ModelSelect · ModelConfig       │
└──────────────────────────────┬─────────────────────────┘
                               │ reads / dispatches
┌──────────────────────────────▼─────────────────────────┐
│  State Management Layer (Zustand Stores)                │
│  useChatStore · useAppConfig · useTemplateStore         │
│  usePromptStore                                         │
└──────────────────────────────┬─────────────────────────┘
                               │ calls
┌──────────────────────────────▼─────────────────────────┐
│  LLM Client Layer                                       │
│  LLMApi (abstract) ─► WebLLMApi  /  MlcLLMApi          │
└──────────────────────────────┬─────────────────────────┘
                               │
     ┌─────────────────────────┼─────────────────────────┐
     ▼                                                   ▼
┌──────────────────┐                          ┌──────────────────────┐
│  Worker Layer    │                          │  Network Layer       │
│  Service Worker  │                          │  fetch() to          │
│  Web Worker      │                          │  MLC-LLM API server  │
│  (WebGPU)        │                          └──────────────────────┘
└──────────────────┘
```

### 3.2 Deployment Modes

The application supports two Next.js build modes controlled by the `BUILD_MODE` environment variable:

| Mode | `next build` output | Hosting |
|---|---|---|
| `standalone` | Node.js server bundle | Any Node-capable host (Vercel, Docker) |
| `export` | Static HTML/CSS/JS files | Any static host (S3, GitHub Pages, CDN) |

A `Dockerfile` and `vercel.json` are provided for containerised and Vercel deployments respectively.

---

## 4. Key Architectural Decisions

### 4.1 Fully In-Browser Inference via WebGPU

The defining architectural choice is that LLM inference runs **inside the browser** using WebGPU compute shaders compiled by the MLC (Machine Learning Compilation) framework. This eliminates the need for any server-side GPU infrastructure and makes the application trivially deployable as static files.

**Trade-offs:**
- ✅ Complete user privacy — no chat data leaves the device
- ✅ No API costs or rate limits
- ✅ Works offline after initial model download
- ❌ Requires a WebGPU-capable browser (Chrome 113+, Edge 113+)
- ❌ First-run model download can be hundreds of megabytes
- ❌ Limited by client device GPU memory

### 4.2 Service Worker as Primary Inference Host

The MLC engine preferentially runs inside a **Service Worker** rather than a Web Worker. This keeps the inference process alive across page navigation and reloads, avoiding repeated model reloads. A 2-second activation timeout falls back to a Web Worker if the Service Worker is unavailable or fails to respond.

### 4.3 Abstract LLM Client Interface

All inference is routed through an abstract `LLMApi` class (`app/client/api.ts`). The two concrete implementations — `WebLLMApi` and `MlcLLMApi` — are swapped at runtime depending on the user's `modelClientType` setting. This makes the rest of the application agnostic to where inference actually runs.

### 4.4 Zustand + localStorage Persistence

Global state is managed with **Zustand**. Every store (`useChatStore`, `useAppConfig`, `useTemplateStore`, `usePromptStore`) uses the `persist` middleware backed by `localStorage`. The `createPersistStore` factory in `app/utils/store.ts` wraps Zustand's `combine` + `persist` middlewares and adds a `lastUpdateTime` field to every store for change tracking.

### 4.5 Progressive Web App (PWA)

The application is registered as a PWA using **Serwist** (`@serwist/next`). The Service Worker (`app/worker/service-worker.ts`) extends Serwist's default caching strategy and doubles as the MLC inference host. Precached assets are served from `Cache Storage`, enabling offline use after the first visit.

### 4.6 Security

The application enforces a strict **Content Security Policy** (set in both `next.config.mjs` and `app/layout.tsx`) that:
- Restricts `worker-src` to `'self'`
- Restricts `connect-src` to `'self' blob: data: https: http:` (allows model downloads from CDNs)
- Disallows `<frame>` embedding (`frame-ancestors 'none'`)
- Upgrades insecure requests

---

## 5. Technology Stack

| Category | Technology | Version |
|---|---|---|
| Framework | Next.js | ^13.4.9 |
| UI Library | React | ^18.2.0 |
| Language | TypeScript | — |
| LLM Runtime | @mlc-ai/web-llm | ^0.2.81 |
| State Management | Zustand | ^4.3.8 |
| Routing | react-router-dom (HashRouter) | ^6.23.1 |
| PWA / Service Worker | @serwist/next | ^9.0.2 |
| Styling | SCSS Modules | sass ^1.59.2 |
| Markdown | react-markdown | ^9.0.1 |
| Math Rendering | remark-math / rehype-katex | — |
| Diagram Rendering | mermaid | ^10.6.1 |
| Syntax Highlighting | rehype-highlight | ^7.0.0 |
| Drag-and-Drop | @hello-pangea/dnd | ^16.5.0 |
| Fuzzy Search | fuse.js | ^7.0.0 |
| Unique IDs | nanoid | ^5.0.3 |
| Image Export | html-to-image | ^1.11.11 |
| Icons | lucide-react | ^0.454.0 |
| Logging | loglevel | ^1.9.1 |

---

## 6. Data Flow: Chat Message Lifecycle

```
User types message in <Chat /> component
        │
        ▼
useChatStore.onUserInput(content, llm, attachImages?)
        │
        ├─ fillTemplateWith(content, config)   ← applies {{input}} template
        ├─ Creates ChatMessage{role:"user"}
        ├─ Creates ChatMessage{role:"assistant", streaming:true}
        ├─ Appends both to session.messages
        │
        ▼
llm.chat({ messages, config, onUpdate, onFinish, onError })
        │
        ├── [WebLLM path] ──────────────────────────────────────────────┐
        │   WebLLMApi.chat()                                            │
        │   ├─ Checks if model changed → initModel() if needed          │
        │   ├─ Applies Qwen3 thinking-mode overrides if applicable      │
        │   └─ chatCompletion(stream, messages, onUpdate)               │
        │       └─ postMessage to Service Worker / Web Worker           │
        │           └─ WebGPU compute → token stream                   │
        │                                                               │
        └── [MLC-LLM API path] ─────────────────────────────────────────┘
            MlcLLMApi.chat()
            └─ fetch POST /v1/chat/completions
                └─ SSE stream reader

        │
        ▼
onUpdate(message, chunk)  ← called per token/chunk
        │
        └─ botMessage.content = message
           session.messages updated (triggers re-render)

        │
        ▼
onFinish(message, stopReason, usage)
        │
        ├─ botMessage.streaming = false
        ├─ Strips empty <think></think> tags (if thinking disabled)
        ├─ useChatStore.onNewMessage(botMessage, llm)
        │   ├─ updateStat() ← token / word / char counts
        │   └─ summarizeSession(llm) ← generates topic title & memory
        └─ session.isGenerating = false
```

---

## 7. Worker Architecture

```
Browser Main Thread
      │
      │  postMessage (ChatCompletion request)
      ▼
Service Worker  ────────────────────────────────────────────────┐
  ServiceWorkerMLCEngineHandler                                 │
  ├─ On first message: instantiates handler                     │
  ├─ checkWebGPUAvilability() ← replies to main thread          │
  └─ Routes LLM messages to @mlc-ai/web-llm engine             │
       └─ WebGPU Compute Shaders (WGSL)                        │
                                                                │
  (fallback if SW not available or times out in 2 s)            │
      │                                                         │
      ▼                                                         │
Web Worker                                                      │
  WebWorkerMLCEngineHandler                                     │
  └─ Routes LLM messages to @mlc-ai/web-llm engine             │
       └─ WebGPU Compute Shaders (WGSL)                        │
──────────────────────────────────────────────────────────────┘

Model Weights Storage:
  ├─ Cache Storage API (default, CacheType.Cache)
  └─ IndexedDB (optional, CacheType.IndexDB)
```

---

## 8. Internationalization Architecture

The application supports 20+ locales. All user-facing strings are centralised in `app/locales/`. The `index.ts` file auto-selects the locale matching the browser's language setting. Each locale file exports a deeply nested object conforming to the `LocaleType` interface defined in `app/locales/cn.ts` (the reference locale). Partial locales use `PartialLocaleType` and are deep-merged with the English fallback at runtime.

---

## 9. Build Pipeline

```
Source (TypeScript + SCSS + SVG)
        │
        ▼
Next.js build
  ├─ SWC compiler (TypeScript → JS)
  ├─ @svgr/webpack (SVG → React components)
  ├─ sass (SCSS → CSS Modules)
  ├─ Serwist (generates service-worker precache manifest)
  └─ Output:
      ├─ standalone/  (Node server, default)
      └─ out/         (static export, BUILD_MODE=export)
```

---

## 10. Infrastructure & Deployment

```
Developer machine
    │  git push
    ▼
GitHub Repository (mlc-ai/web-llm-chat)
    │
    ├─ Vercel CI (vercel.json)  →  Production deployment at chat.webllm.ai
    │      └─ BUILD_MODE=standalone
    │
    └─ Docker build (Dockerfile)  →  Self-hosted deployment
           └─ Node 18 image, port 3000
```

The `scripts/delete-deployment-preview.sh` script cleans up Vercel preview deployments on PR closure.

---

## 11. Non-Functional Characteristics

| Attribute | Approach |
|---|---|
| **Privacy** | Zero server-side inference; model runs locally |
| **Offline capability** | PWA with Serwist precaching; model weights cached in browser |
| **Responsiveness** | CSS `--sidebar-width` CSS variable, mobile breakpoints, RTL support |
| **Accessibility** | Semantic HTML, ARIA roles in UI primitives |
| **Performance** | Dynamic imports for heavy components (Chat, Settings, TemplatePage, Markdown); debounced sidebar resize |
| **Security** | CSP, no eval on data, AbortController for cancellable requests |
| **Extensibility** | Abstract `LLMApi` allows adding new inference back-ends without changing UI |
