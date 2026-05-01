# WebLLM Chat — Low Level Design (LLD)

## 1. Overview

This document specifies the internal design of each major module: data structures, algorithms, function signatures, state transitions, and inter-component contracts. It is intended for engineers making code-level changes.

---

## 2. Data Structures

### 2.1 Core Chat Types (`app/client/api.ts`, `app/store/chat.ts`)

```typescript
// Roles permitted in a message
export const ROLES = ["system", "user", "assistant"] as const;
export type MessageRole = (typeof ROLES)[number];

// Multimodal content item (text or image)
export interface MultimodalContent {
  type: "text" | "image_url";
  text?: string;                              // for type="text"
  image_url?: { url: string };               // for type="image_url" (base64 data URL)
  dimension?: { width: number; height: number }; // image dimensions
}

// Message sent to the LLM API
export interface RequestMessage {
  role: MessageRole;
  content: string | MultimodalContent[];
}

// Persisted chat message (extends RequestMessage)
export type ChatMessage = RequestMessage & {
  id: string;                               // nanoid()
  date: string;                             // toLocaleString()
  streaming?: boolean;                      // true while tokens are arriving
  isError?: boolean;                        // true on permanent error
  stopReason?: ChatCompletionFinishReason;  // "stop" | "length" | "tool_calls" | "content_filter"
  model?: Model;                            // which model generated this
  usage?: CompletionUsage;                  // token usage stats from the engine
};

// Per-session statistics
export interface ChatStat {
  tokenCount: number;
  wordCount: number;
  charCount: number;
}

// A single conversation thread
export interface ChatSession {
  id: string;                          // nanoid()
  topic: string;                       // auto-generated or user-set title
  memoryPrompt: string;                // compressed long-term memory
  messages: ChatMessage[];
  stat: ChatStat;
  lastUpdate: number;                  // timestamp (ms)
  lastSummarizeIndex: number;          // index of last summarised message
  clearContextIndex?: number;          // context-break marker set by user
  isGenerating: boolean;
  template: Template;                  // per-session persona
}
```

### 2.2 LLM Configuration Types (`app/client/api.ts`, `app/store/config.ts`)

```typescript
// Config passed per inference call
export interface LLMConfig {
  model: string;
  cache: CacheType;
  temperature?: number;
  context_window_size?: number;
  top_p?: number;
  stream?: boolean;
  presence_penalty?: number;
  frequency_penalty?: number;
  enable_thinking?: boolean;
}

// Persisted model settings
export type ModelConfig = {
  model: Model;
  temperature: number;         // default 1.0
  context_window_size?: number;
  top_p: number;               // default 1.0
  max_tokens: number;          // default 4000
  presence_penalty: number;    // default 0
  frequency_penalty: number;   // default 0
  mlc_endpoint: string;        // URL for MLC-LLM API mode
};

// Callbacks for streaming inference
export interface ChatOptions {
  messages: RequestMessage[];
  config: LLMConfig;
  onUpdate?: (message: string, chunk: string) => void;  // called per token
  onFinish: (
    message: string,
    stopReason?: ChatCompletionFinishReason,
    usage?: CompletionUsage,
  ) => void;
  onError?: (err: Error) => void;
}
```

### 2.3 App Configuration Type (`app/store/config.ts`)

```typescript
export enum SubmitKey {
  Enter = "Enter",
  CtrlEnter = "Ctrl + Enter",
  ShiftEnter = "Shift + Enter",
  AltEnter = "Alt + Enter",
  MetaEnter = "Meta + Enter",
}

export enum Theme { Auto = "auto", Dark = "dark", Light = "light" }
export enum CacheType { Cache = "cache", IndexDB = "index_db" }
export enum ModelClient { WEBLLM = "webllm", MLCLLM_API = "mlc-llm-api" }

export type ConfigType = {
  lastUpdate: number;
  submitKey: SubmitKey;
  avatar: string;                          // emoji code (e.g. "1f603")
  fontSize: number;
  theme: Theme;
  tightBorder: boolean;
  sendPreviewBubble: boolean;
  enableAutoGenerateTitle: boolean;
  sidebarWidth: number;
  disablePromptHint: boolean;
  hideBuiltinTemplates: boolean;
  sendMemory: boolean;
  historyMessageCount: number;             // default 4
  compressMessageLengthThreshold: number;  // default 1000
  enableInjectSystemPrompts: boolean;
  template: string;                        // input template (default "{{input}}")
  modelClientType: ModelClient;
  models: ModelRecord[];
  cacheType: CacheType;
  logLevel: LogLevel;
  enableThinking: boolean;
  modelConfig: ModelConfig;
};
```

### 2.4 Template Type (`app/store/template.ts`)

```typescript
export type Template = {
  id: string;
  createdAt: number;
  avatar: string;
  name: string;
  hideContext?: boolean;       // hide system prompts in chat UI
  context: ChatMessage[];     // seed messages (system / user / assistant)
  syncGlobalConfig?: boolean;
  lang: Lang;
  builtin: boolean;
};
```

### 2.5 Prompt Type (`app/store/prompt.ts`)

```typescript
export interface Prompt {
  id: string;
  isUser?: boolean;     // false for built-in prompts
  title: string;
  content: string;
  createdAt: number;
}
```

### 2.6 Model Record (`app/client/api.ts`, `app/constant.ts`)

```typescript
export interface ModelRecord {
  name: string;              // unique identifier (e.g. "Llama-3.2-1B-Instruct-q4f32_1-MLC")
  display_name: string;      // short display name (e.g. "Llama")
  provider?: string;         // vendor name (e.g. "Meta")
  size?: string;
  quantization?: string;
  family: ModelFamily;       // enum: LLAMA, PHI, QWEN, GEMMA, ...
  recommended_config?: {
    temperature?: number;
    context_window_size?: number;
    top_p?: number;
    presence_penalty?: number;
    frequency_penalty?: number;
  };
}
```

---

## 3. Zustand Store Implementation

### 3.1 `createPersistStore` Factory (`app/utils/store.ts`)

```typescript
function createPersistStore<T extends object, M>(
  state: T,
  methods: (set: SetStoreState<T & MakeUpdater<T>>,
            get: () => T & MakeUpdater<T>) => M,
  persistOptions: SecondParam<typeof persist<T & M & MakeUpdater<T>>>,
)
```

**What it does:**
1. Merges `state` with `{ lastUpdateTime: 0 }`.
2. Injects two utility methods into every store:
   - `markUpdate()` — sets `lastUpdateTime` to `Date.now()`
   - `update(updater)` — deep-clones state, runs `updater`, writes back with new `lastUpdateTime`
3. Wraps everything in `zustand/combine` + `zustand/persist`.
4. Uses `deepClone()` to prevent accidental direct mutation.

**Persistence key:** each store passes a unique `StoreKey` enum value as the `name` in `persistOptions`.

### 3.2 Chat Store Algorithms

#### 3.2.1 `getMessagesWithMemory()` — Context Window Assembly

```
Input:  current session, app config
Output: RequestMessage[] to send to the LLM

Algorithm:
  1. Collect contextPrompts = session.template.context
  2. If enableInjectSystemPrompts:
       systemPrompts = [fillTemplateWith("", DEFAULT_SYSTEM_TEMPLATE)]
     Else:
       systemPrompts = []
  3. clearContextIndex = session.clearContextIndex ?? 0
  4. shouldSendLongTermMemory = sendMemory &&
                                  memoryPrompt.length > 0 &&
                                  lastSummarizeIndex > clearContextIndex
  5. longTermMemoryStartIndex = lastSummarizeIndex
  6. shortTermMemoryStartIndex = max(0, totalMessages - historyMessageCount)
  7. memoryStartIndex = shouldSendLongTermMemory
                          ? min(longTermMemoryStartIndex, shortTermMemoryStartIndex)
                          : shortTermMemoryStartIndex
  8. contextStartIndex = max(clearContextIndex, memoryStartIndex)
  9. Walk messages from end backward:
       for i = totalMessages-1 downto contextStartIndex:
         if message not error AND tokens < max_tokens:
           add to reversedRecentMessages
  10. Return: [
        ...systemPrompts,
        ...longTermMemoryPrompts,
        ...contextPrompts,
        ...reversedRecentMessages.reverse()
      ]
```

**Key insight:** Messages are collected in reverse (newest first) and then reversed, so the token budget is spent on the most recent messages first.

#### 3.2.2 `summarizeSession(llm)` — Automatic History Compression

Triggered after every bot response via `onNewMessage()`.

```
Algorithm:
  Phase 1 — Auto-generate topic title:
    if enableAutoGenerateTitle &&
       topic === DEFAULT_TOPIC &&
       countMessages(messages) >= 50:
      Send: [...messages, {role:"user", content: Locale.Store.Prompt.Topic}]
      Config: { stream: false, enable_thinking: false }
      onFinish(title): session.topic = trimTopic(title) || DEFAULT_TOPIC

  Phase 2 — Compress history:
    toBeSummarizedMsgs = messages[lastSummarizeIndex … end]
    historyMsgCount = countMessages(toBeSummarizedMsgs)
    if historyMsgCount > compressMessageLengthThreshold:
      Send: [...toBeSummarizedMsgs, {role:"user", content: Locale.Store.Prompt.Summarize}]
      Config: { stream: false, enable_thinking: false }
      onFinish(summary):
        session.memoryPrompt = summary
        session.lastSummarizeIndex = messages.length
```

#### 3.2.3 `onUserInput(content, llm, attachImages?)` — Send Message

```
1.  modelConfig = useAppConfig.getState().modelConfig
2.  userContent = fillTemplateWith(content, appConfig)
3.  if attachImages present:
      mContent = [{type:"text", text:userContent}, ...images.map(toImageUrl)]
    else:
      mContent = userContent
4.  userMessage = createMessage({role:"user", content:mContent})
5.  botMessage  = createMessage({role:"assistant", streaming:true, model})
6.  sendMessages = getMessagesWithMemory() + userMessage
7.  Append [userMessage, botMessage] to session.messages
8.  session.isGenerating = true
9.  llm.chat({
      messages: sendMessages,
      config: { ...modelConfig, cache, stream:true, enable_thinking },
      onUpdate(msg):
        botMessage.content = msg
        trigger re-render
      onFinish(msg, stopReason, usage):
        botMessage.streaming = false
        if !enable_thinking: strip empty <think></think>
        botMessage.content = msg
        onNewMessage(botMessage, llm)
        session.isGenerating = false
      onError(err):
        botMessage.content += "\n\n" + err.message
        mark userMessage.isError = botMessage.isError = !isAborted
        session.isGenerating = false
    })
```

#### 3.2.4 `moveSession(from, to)` — Drag-and-Drop Session Reordering

```
Algorithm:
  newSessions = [...sessions]
  session = newSessions[from]
  newSessions.splice(from, 1)      // remove from source
  newSessions.splice(to, 0, session) // insert at destination

  // Adjust currentSessionIndex pointer:
  if oldIndex === from:            newIndex = to
  elif oldIndex > from && oldIndex <= to: newIndex -= 1
  elif oldIndex < from && oldIndex >= to: newIndex += 1
  else:                            newIndex = oldIndex
```

#### 3.2.5 `deleteSession(index)` — Delete with Undo

```
1. Save restoreState = { currentSessionIndex, sessions }
2. Remove session at index
3. Compute new currentSessionIndex
4. If last session deleted: push a new empty session
5. Apply new state
6. showToast("Deleted", {text:"Revert", onClick: () => set(restoreState)}, 5000ms)
```

### 3.3 Config Store — `selectModel(model)`

```
1. Find config = DEFAULT_MODELS.find(m => m.name === model)
2. set({
     modelConfig: {
       ...state.modelConfig,
       model,
       ...(config?.recommended_config || {})
     }
   })
```

Applying `recommended_config` ensures each model starts with its vendor-tuned parameters.

---

## 4. LLM Client Implementation

### 4.1 `WebLLMApi` (`app/client/webllm.ts`)

#### 4.1.1 Constructor

```typescript
constructor(type: "serviceWorker" | "webWorker", logLevel: LogLevel = "WARN")
```

**Service Worker path:**
```
engineConfig = {
  appConfig: { ...prebuiltAppConfig, useIndexedDBCache: llmConfig?.cache === "index_db" },
  logLevel
}
engine = new ServiceWorkerMLCEngine(engineConfig, KEEP_ALIVE_INTERVAL=5000)
```

**Web Worker path:**
```
worker = new Worker("../worker/web-worker.ts", { type: "module" })
engine = new WebWorkerMLCEngine(worker, engineConfig)
```

#### 4.1.2 `chat(options: ChatOptions): Promise<void>`

```
1. if !initialized || isDifferentConfig(options.config):
     llmConfig = { ...llmConfig, ...options.config }
     if isQwen3Model(llmConfig.model) && llmConfig.enable_thinking:
       override: temperature=0.6, top_p=0.95
     try:
       await initModel(options.onUpdate)
     catch err:
       options.onError(err); return

2. try:
     { content, stopReason, usage } = await chatCompletion(
       config.stream, options.messages, options.onUpdate)
   catch err:
     if WebGPU error: inject caniuse.com link
     options.onError(err); return

3. if content:
     content = fixMessage(content)
     options.onFinish(content, stopReason, usage)
   else:
     options.onError(new Error("Empty response"))
```

#### 4.1.3 `initModel(onUpdate?)`

```
1. if !llmConfig: throw Error("llmConfig is undefined")
2. engine.setInitProgressCallback((report) => onUpdate?.(report.text, report.text))
3. await engine.reload(llmConfig.model, llmConfig)
   // Downloads weights if not cached, compiles WGSL shaders
4. initialized = true
```

#### 4.1.4 `isDifferentConfig(config): boolean`

```
if !llmConfig: return true
if llmConfig.model !== config.model: return true
for field in ["temperature","context_window_size","top_p","stream",
              "presence_penalty","frequency_penalty","enable_thinking"]:
  if both defined AND not equal: return true
return false
```

**Rationale:** Only reloads the model when something meaningful changes, avoiding expensive weight loading on every message.

#### 4.1.5 `chatCompletion(stream, messages, onUpdate?)`

**Streaming path:**
```
asyncChunks = engine.chat.completions.create({ stream:true, messages, ...llmConfig })
for chunk of asyncChunks:
  delta = chunk.choices[0].delta.content ?? ""
  reply += delta
  onUpdate?.(reply, delta, chunk.usage)
  if chunk.usage: usage = chunk.usage
  if chunk.choices[0].finish_reason: stopReason = finish_reason
return { content: reply, stopReason, usage }
```

**Non-streaming path:**
```
result = await engine.chat.completions.create({ stream:false, messages, ...llmConfig })
return {
  content: result.choices[0].message.content,
  stopReason: result.choices[0].finish_reason,
  usage: result.usage
}
```

#### 4.1.6 `abort(): Promise<void>`

```
await engine.interruptGenerate()
```

Calls the WebLLM engine's interrupt mechanism, which halts token generation mid-stream.

---

### 4.2 `MlcLLMApi` (`app/client/mlcllm.ts`)

#### 4.2.1 `chat(options: ChatOptions): Promise<void>`

```
abortController = new AbortController()

payload = { messages, ...config }

response = await fetch(`${endpoint}/v1/chat/completions`, {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify(payload),
  signal: abortController.signal
})

if config.stream:
  reader = response.body.getReader()
  while true:
    { value, done } = await reader.read()
    if done: break
    chunk = decode(value)
    match = chunk.match(/data: (.+)/)
    if match:
      data = JSON.parse(match[1])
      reply += data.choices[0].delta.content
      onUpdate?.(reply, chunk)
      capture finish_reason and usage
    if chunk.includes("[DONE]"): break
  onFinish(reply, stopReason, usage)
else:
  data = await response.json()
  onFinish(data.choices[0].message.content, data.choices[0].finish_reason, data.usage)

catch AbortError: log "chat aborted" (silent)
catch other: log error; onError(error)
```

#### 4.2.2 `models(): Promise<ModelRecord[]>`

```
response = await fetch(`${endpoint}/v1/models`)
json = await response.json()
return json.data.map(m => ({
  name: m.id,
  display_name: m.id.split("/").at(-1)
}))
```

---

## 5. Worker Layer

### 5.1 Service Worker (`app/worker/service-worker.ts`)

**Lifecycle:**

| Event | Action |
|---|---|
| `install` | `skipWaiting()` immediately; opens `chatgpt-next-web-cache` |
| `activate` | Instantiates `ServiceWorkerMLCEngineHandler` if not already done |
| `message` | Routes to `ServiceWorkerMLCEngineHandler.onmessage()` OR handles `checkWebGPUAvilability` |

**`checkWebGPUAvilability` handler:**
```
1. if !("gpu" in navigator): return false
2. adapter = await navigator.gpu.requestAdapter()
3. return adapter !== null
4. postMessage({ kind:"return", uuid: msg.uuid, content: gpuAvailable })
```

**Serwist caching strategy:**
- All static assets (JS, CSS, fonts, images) are precached from the Serwist manifest.
- `/ping.txt` uses `CacheFirst` with 365-day expiry to keep the Service Worker alive.
- Default Serwist runtime caching applies to everything else.

### 5.2 Web Worker (`app/worker/web-worker.ts`)

```typescript
let handler: WebWorkerMLCEngineHandler;

self.onmessage = (msg: MessageEvent) => {
  if (!handler) {
    handler = new WebWorkerMLCEngineHandler();
  }
  handler.onmessage(msg);
};
```

Lazily instantiates the handler on the first message.

---

## 6. Component Implementation Details

### 6.1 `<Home />` — Service Worker Negotiation

```
useWebLLM():
  isWebllmInitialized = useRef(false)
  
  // Timeout fallback: 2000ms
  timeout = setTimeout(() => {
    if (!isWebllmInitialized.current && !isWebllmActive && !webllm):
      setWebLLM(new WebLLMApi("webWorker", logLevel))
      setWebllmAlive(true)
  }, 2000)

  useEffect():
    if "serviceWorker" in navigator:
      navigator.serviceWorker.ready.then(() => {
        // Poll the SW every 200ms asking about WebGPU
        sendEventInterval = setInterval(() => {
          navigator.serviceWorker.controller?.postMessage({
            kind: "checkWebGPUAvilability",
            uuid: crypto.randomUUID(),
            content: ""
          })
        }, 200)

        webGPUCheckCallback = (event) => {
          if event.data.kind === "return" && event.data.uuid matches:
            clearInterval(sendEventInterval)
            clearTimeout(timeout)
            if event.data.content (=== true):
              setWebLLM(new WebLLMApi("serviceWorker", logLevel))
            else:
              setWebLLM(new WebLLMApi("webWorker", logLevel))
            setWebllmAlive(true)
            isWebllmInitialized.current = true
        }
        navigator.serviceWorker.addEventListener("message", webGPUCheckCallback)
      })
    else:
      // No Service Worker API → directly use Web Worker
      setWebLLM(new WebLLMApi("webWorker", logLevel))
      setWebllmAlive(true)
```

### 6.2 `<Chat />` — Input Handling

**Auto-grow textarea:**
```
onInput(e):
  autoGrowTextArea(e.target)   // adjusts height based on scrollHeight
  if UNFINISHED_INPUT key:
    localStorage.setItem(UNFINISHED_INPUT(session.id), e.target.value)
```

**Submit logic:**
```
doSubmit(userInput):
  if !userInput.trim(): return
  if llm.isGenerating: return
  chatStore.onUserInput(userInput, llm, attachedImages)
  setUserInput("")
  setAttachedImages([])
  scrollToBottom()
```

**Key handler:**
```
onKeyDown(e):
  if matchSubmitKey(e, submitKey):
    e.preventDefault()
    doSubmit(userInput)
  elif e.key === "ArrowUp" && input empty:
    setUserInput(lastInput from localStorage)
```

**Prompt hint trigger:**
```
onInput(value):
  if value.startsWith("/"):
    searchResult = SearchService.search(value.slice(1))
    setPromptHints(searchResult)
  else if value.startsWith(":"):
    commandSuggestions = useChatCommand.search(value)
    setPromptHints(commandSuggestions)
  else:
    setPromptHints([])
```

### 6.3 `<Chat />` — Message Rendering

Each `ChatMessage` is rendered as follows:

```
<div class="chat-message-[user|assistant]">
  <Avatar />              ← user emoji or bot icon
  <div class="chat-message-container">
    <div class="chat-message-date">  ← date string
    <div class="chat-message-item">
      if streaming && content empty:
        <LoadingIcon />
      elif isError:
        <div class="error">content</div>
      else:
        <Markdown content={message.content} />
        if message.usage:
          <TokenCount usage={usage} stopReason={stopReason} />
    <div class="chat-message-actions">
      ← Copy, Edit, Delete, Retry buttons (on hover)
```

**Thinking mode display:**
- If `enable_thinking`, content may contain `<think>…</think>` blocks.
- These are rendered in a collapsible "thinking" section with a `<BrainIcon />`.
- Empty `<think></think>` tags are stripped in `onFinish` when thinking is disabled.

### 6.4 `<ModelSelect />` — Search and Filter Algorithm

```
On mount / searchTerm change:
  1. allModels = group DEFAULT_MODELS by family
  2. filter by selectedFamilies (if any)
  3. filter by searchTerm (case-insensitive substring match on model name)
  4. group remaining models: Map<displayName, string[]>
     (e.g. "Llama-3.2-1B-Instruct" → ["q4f32_1-MLC", "q4f16_1-MLC", ...])
  5. Render each group as a collapsible <ModelRow />

extractModelDetails(modelName):
  split by "-"
  parts before first quantisation token (starts with "q" or "b") → displayName
  remaining parts (excl. "MLC") → quantBadges
```

### 6.5 Sidebar Resize (`sidebar.tsx` — `useDragSideBar`)

```
onDragStart(e):
  startX = e.clientX
  startWidth = config.sidebarWidth
  dragStartTime = Date.now()

  onPointerMove(e):
    if Date.now() - lastUpdateTime < 20ms: return  // throttle to ~50fps
    delta = e.clientX - startX
    nextWidth = min(MAX_SIDEBAR_WIDTH, startWidth + delta)
    if nextWidth < MIN_SIDEBAR_WIDTH:
      config.sidebarWidth = NARROW_SIDEBAR_WIDTH (100px)
    else:
      config.sidebarWidth = nextWidth

  onPointerUp():
    remove listeners
    if Date.now() - dragStartTime < 300ms:
      toggleSideBar()  // click → collapse/expand

CSS effect:
  useEffect([sidebarWidth]):
    --sidebar-width = isMobile ? "100vw" : `${barWidth}px`
    document.documentElement.style.setProperty(...)
```

---

## 7. Utility Functions

### 7.1 `fillTemplateWith(input, modelConfig)` (`app/store/chat.ts`)

Applies the user's input template (default: `"{{input}}"`) with variable substitution.

```
Variables:
  {{provider}}  ← modelInfo.provider (from DEFAULT_MODELS)
  {{model}}     ← modelConfig.modelConfig.model
  {{time}}      ← new Date().toString()
  {{lang}}      ← getLang()
  {{input}}     ← the user's raw input

Algorithm:
  1. Find modelInfo in DEFAULT_MODELS by name
  2. Build vars map
  3. output = modelConfig.template ?? DEFAULT_INPUT_TEMPLATE
  4. if input.startsWith(output): output = ""  // de-duplicate
  5. if !output.includes("{{input}}"): output += "\n{{input}}"
  6. Replace all {{key}} occurrences with values (regex, global flag)
  7. Return output
```

### 7.2 `estimateTokenLength(input)` (`app/utils/token.ts`)

Fast O(n) heuristic — does not use a real tokenizer:

```
for each char in input:
  charCode = input.charCodeAt(i)
  if charCode < 128:           // ASCII
    if 65 ≤ charCode ≤ 122:   // a-Z (letters)
      tokenLength += 0.25
    else:
      tokenLength += 0.5
  else:                        // Unicode / CJK
    tokenLength += 1.5
return tokenLength
```

**Rationale:** BPE tokenisers typically encode 4 ASCII letters as 1 token (0.25 each), punctuation/spaces as ~0.5, and CJK characters as ~1.5.

### 7.3 `compressImage(file, maxSize)` (`app/utils.ts`)

```
Algorithm:
  Read file as Data URL → draw to canvas
  Initial: quality=0.9, width=image.width, height=image.height
  do:
    canvas.toDataURL("image/jpeg", quality) → dataUrl
    if dataUrl.length < maxSize: break
    if quality > 0.5: quality -= 0.1   // prefer quality reduction first
    else:             width *= 0.9; height *= 0.9  // then size reduction
  while dataUrl.length > maxSize
  resolve({ url: dataUrl, width, height })
```

### 7.4 `trimTopic(topic)` (`app/utils.ts`)

Cleans LLM-generated topic strings:

```
1. Strip leading/trailing quotes and asterisks: /^["""*]+|["""*]+$/g
2. Strip trailing CJK/ASCII punctuation: /[，。！？"""、,.!?*]*$/
3. Remove <think>…</think> blocks (including multiline): /<think>[\s\S]*?<\/think>/g
```

### 7.5 `collectModelTable(models, customModels)` (`app/utils/model.tsx`)

```
Algorithm:
  1. Build table from DEFAULT_MODELS
  2. Parse customModels string (comma-separated):
     - "+ModelName" or "ModelName"  → add/enable
     - "-ModelName"                 → exclude (not yet implemented)
     - "ModelName=DisplayName"      → custom display name
  3. Return merged table as Record<name, {name, display_name, provider}>
```

### 7.6 `ModalConfigValidator` (`app/store/config.ts`)

Boundary-checks all model config numeric fields before applying:

| Field | Min | Max | Default |
|---|---|---|---|
| `max_tokens` | 0 | 131072 | 1024 |
| `context_window_size` | 0 | 131072 | 1024 |
| `presence_penalty` | -2 | 2 | 0 |
| `frequency_penalty` | -2 | 2 | 0 |
| `temperature` | 0 | 2 | 1 |
| `top_p` | 0 | 1 | 1 |

---

## 8. Markdown Rendering Pipeline

```
Raw LLM output string
        │
        ▼
escapeDollarNumber()    → prevents $123 from being parsed as math
        │
        ▼
escapeBrackets()        → converts \(...\) → $...$ and \[...\] → $$...$$
        │
        ▼
ReactMarkdown (with plugins):
  remark-math           → parses $...$ and $$...$$
  remark-gfm            → tables, task lists, strikethrough
  remark-breaks         → soft newlines
  rehype-katex          → renders math as HTML
  rehype-highlight      → syntax highlights code blocks
  custom PreCode:
    └─ If language-mermaid detected (debounced 600ms):
         render <Mermaid code={...} />
         (uses mermaid.run() → SVG via click-to-view)
```

---

## 9. Command System (`app/command.ts`)

### 9.1 URL Commands (`useCommand`)

Parses React Router search params on mount:
- `?fill=<text>` → pre-fills chat input
- `?submit=<text>` → pre-fills and submits
- `?template=<id>` → opens template

Parameters are removed from the URL after being consumed.

### 9.2 Chat Commands (`useChatCommand`)

Prefix: `:` (colon)

| Command | Action |
|---|---|
| `:new` | `chatStore.newSession()` |
| `:newt` | Open template picker then `newSession(template)` |
| `:next` | `chatStore.nextSession(+1)` |
| `:prev` | `chatStore.nextSession(-1)` |
| `:clear` | `chatStore.updateCurrentSession(s => s.clearContextIndex = messages.length)` |
| `:del` | `chatStore.deleteSession(currentIndex)` |

`search(input)` returns autocomplete suggestions for partial command input.

---

## 10. Build Configuration

### 10.1 `next.config.mjs`

```javascript
// SVG handling
config.module.rules.push({ test: /\.svg$/, use: ["@svgr/webpack"] })

// Browser polyfills
config.resolve.fallback = { fs: false, module: false, perf_hooks: false,
                             child_process: false }

// Serwist PWA integration
export default withSerwistInit({
  swSrc: "app/worker/service-worker.ts",
  swDest: "public/sw.js",
})(nextConfig)

// Output mode
output: process.env.BUILD_MODE ?? "export"  // "standalone" | "export"
```

### 10.2 Content Security Policy (CSP)

Applied as HTTP headers (standalone mode) or `<meta http-equiv>` (export mode):

```
default-src 'self'
script-src  'self' 'unsafe-eval' 'unsafe-inline'   ← required for WebAssembly
worker-src  'self'
connect-src 'self' blob: data: https: http:         ← model CDN downloads
style-src   'self' 'unsafe-inline'
img-src     'self' blob: data: https:
font-src    'self'
object-src  'none'
frame-ancestors 'none'                              ← clickjacking protection
upgrade-insecure-requests
```

`'unsafe-eval'` is required because WebAssembly compilation uses `eval`-like mechanisms. This is a known limitation of WebGPU/WASM-based inference in browsers.

---

## 11. Internationalization Implementation

### 11.1 Locale Auto-Detection

```typescript
// app/locales/index.ts
const userLang = navigator?.language ?? "en"

// Maps browser language codes to app locale modules:
// "zh-CN"/"zh-SG" → cn, "zh-TW"/"zh-HK" → tw,
// "ar" → ar, "de" → de, ... fallback → en

export default getLang() === "cn" ? CN : getLang() === "en" ? EN : ...
```

### 11.2 Partial Locale Merging

```typescript
// Each non-English locale:
const locale: PartialLocaleType = { ... }
export default merge(EN, locale)  // deep merge, EN fills gaps
```

### 11.3 RTL Support

Arabic locale triggers RTL layout via a CSS class:

```tsx
// Screen component:
className={getLang() === "ar" ? styles["rtl-screen"] : ""}
```

---

## 12. Persistence Schema

All stores are serialised to `localStorage` as JSON. Keys:

| Store | localStorage key |
|---|---|
| Chat sessions | `chat-next-web-store` |
| App config | `app-config` |
| Templates | `templates-store` |
| Prompts | `prompt-store` |

**Migration:** Zustand's `persist` middleware supports a `version` field for schema migrations. Currently no explicit migrations are defined; fields simply default to their initial values if missing from the stored JSON.

**Size limits:** `localStorage` has a ~5–10 MB limit per origin. Long conversation histories with many images (base64) can approach this limit. The summarisation mechanism helps by compressing older messages into a single `memoryPrompt` string.

---

## 13. PWA Keep-Alive Mechanism

The Service Worker can be garbage-collected by the browser if it is idle. To prevent this:

```
// In WebLLMApi constructor (serviceWorker type):
KEEP_ALIVE_INTERVAL = 5000 ms

ServiceWorkerMLCEngine is constructed with keepAliveMs=5000.
The engine internally fetches /ping.txt every 5 seconds from the SW.
The SW serves /ping.txt from a CacheFirst cache (365-day TTL).
This periodic fetch keeps the SW active during inference sessions.
```

---

## 14. Export System (`app/components/exporter.tsx`)

### 14.1 Markdown Export

```
1. User selects messages via <MessageSelector />
2. Build markdown string:
   for each message:
     if role === "user":   "#### " + Locale.Export.MessageFromYou + "\n" + content
     if role === "assistant": "#### " + Locale.Export.MessageFromWebLLM + "\n" + content
3. Copy to clipboard via navigator.clipboard.writeText()
   OR downloadAs(markdown, "chat-history.md")
```

### 14.2 PNG Image Export

```
1. Render selected messages in a styled hidden DOM node
   (class: EXPORT_MESSAGE_CLASS_NAME)
2. toBlob(node) or toPng(node) via html-to-image library
3. Share via navigator.share({ files: [blob] })  (if Web Share API available)
   OR showImageModal(url) → user long-presses to save
   OR copy to clipboard as image/png blob
```

---

## 15. Model Family Identification

```typescript
// app/utils/model.tsx
export const modelDetailsList: ModelDetails[] = [
  { family: ModelFamily.LLAMA,    name: "Llama",    icon: MetaIcon },
  { family: ModelFamily.DEEPSEEK, name: "DeepSeek", icon: DeepSeekIcon },
  { family: ModelFamily.QWEN,     name: "Qwen",     icon: <img src="./qwen.webp"> },
  { family: ModelFamily.GEMMA,    name: "Gemma",    icon: GoogleIcon },
  { family: ModelFamily.PHI,      name: "Phi",      icon: MicrosoftIcon },
  { family: ModelFamily.MISTRAL,  name: "Mistral",  icon: MistralIcon },
  { family: ModelFamily.SMOL_LM,  name: "SmolLM",   icon: <img src="./smollm.png"> },
  { family: ModelFamily.STABLE_LM,name: "StableLM", icon: StablelmIcon },
  { family: ModelFamily.REDPAJAMA,name: "RedPajama", icon: Shirt },
  { family: ModelFamily.WIZARD_MATH,name:"Wizard Math",icon: WandSparkles },
]
```

`identifyModelFamily(model)` looks up the `ModelRecord` in the store by name and returns its `family` field. This drives icon selection in `<ModelSelect />` and the model family filter tabs.

---

## 16. Qwen3 Thinking Mode

Qwen3 models support an extended "thinking" mode (chain-of-thought before answering), surfaced as `<think>…</think>` blocks in the output.

**Activation check:**
```typescript
const isQwen3Model = llmConfig.model.toLowerCase().startsWith("qwen3")
const isThinkingEnabled = llmConfig.enable_thinking === true
```

**Config overrides when enabled:**
```typescript
llmConfig.temperature = 0.6    // vendor-recommended for thinking mode
llmConfig.top_p = 0.95
```

**UI rendering:**
- `<think>` blocks are extracted and rendered in a collapsible section with a `<BrainIcon />`.
- Non-thinking `<think></think>` tags (empty) are stripped from `onFinish` output.
- The `enable_thinking` flag is set to `false` for topic title generation and history summarisation to avoid think overhead.
