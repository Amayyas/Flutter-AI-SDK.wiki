# Providers

Flutter AI SDK supports multiple AI providers through a unified interface.

## Available Providers

```dart
enum AIProvider {
  openai,      // OpenAI (GPT-5.5, GPT-5.4, etc.)
  anthropic,   // Anthropic (Claude Opus, Sonnet, Haiku)
  ollama,      // Ollama (local models)
  googleAI,    // Google AI (Gemini)
  mistral,     // Mistral AI (Mistral Large, Medium, Small...)
  xai,         // xAI (Grok family)
  deepseek,    // DeepSeek (DeepSeek-V, DeepSeek-R...)
  openrouter,  // OpenRouter (unified routing across many models)
}
```

## Provider Comparison

| Feature | OpenAI | Anthropic | Google AI | Mistral | xAI | DeepSeek | OpenRouter |
|---------|:------:|:---------:|:---------:|:-------:|:---:|:--------:|:----------:|
| Text Generation | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Vision (Images) | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| Audio Input | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| Function Calling | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Streaming | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| JSON Mode | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Thinking/Reasoning | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ |
| Embeddings | ✅ | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ |
| Batch Processing | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |

Mistral, xAI, DeepSeek and OpenRouter all expose an OpenAI-compatible chat
completions API, so they share a single `OpenAICompatibleProvider`
implementation (and the same request/response mapper as the OpenAI
provider) — only the endpoint, default model and capability set differ.

## OpenAI Provider

### Supported Models

| Model | Context | Vision | Audio | Best For |
|-------|---------|:------:|:-----:|----------|
| `gpt-5.5` | 400K | ✅ | ❌ | Complex tasks, coding |
| `gpt-5.4` | 400K | ✅ | ✅ | Affordable all-rounder |
| `gpt-5.4-mini` | 400K | ✅ | ✅ | Cost-effective |
| `gpt-5.4-nano` | 400K | ✅ | ❌ | Fast & cheap |
| `gpt-5.1` | 400K | ✅ | ❌ | Agentic coding |

### Usage

```dart
final ai = FlutterAI(
  provider: AIProvider.openai,
  config: AIConfig(
    apiKey: 'sk-...',
    model: 'gpt-5.5',
    temperature: 0.7,
    maxTokens: 1000,
  ),
);

final response = await ai.chat('Explain quantum computing');
print(response.text);
```

### Vision with OpenAI

```dart
final response = await ai.chatWithContent([
  const TextContent('What is in this image?'),
  const ImageContent.fromUrl(
    'https://example.com/image.jpg',
    detail: ImageDetail.high,
  ),
]);
```

### Get API Key

🔗 [platform.openai.com/api-keys](https://platform.openai.com/api-keys)

---

## Anthropic Provider

### Supported Models

| Model | Context | Vision | Best For |
|-------|---------|:------:|----------|
| `claude-opus-4-8` | 1M | ✅ | Maximum capability |
| `claude-sonnet-5` | 1M | ✅ | General use, coding |
| `claude-sonnet-4-6` | 1M | ✅ | Previous generation |
| `claude-haiku-4-5` | 200K | ✅ | Speed & cost |

### Usage

```dart
final ai = FlutterAI(
  provider: AIProvider.anthropic,
  config: AIConfig(
    apiKey: 'sk-ant-...',
    model: 'claude-opus-4-8',
    systemPrompt: 'You are a helpful coding assistant.',
    maxTokens: 4096,
  ),
);

// Streaming response
await for (final chunk in ai.streamChat('Write a haiku about coding')) {
  if (chunk.isDelta) {
    stdout.write(chunk.delta);
  }
}
```

### Vision with Anthropic

```dart
import 'dart:io';
import 'dart:typed_data';

// From file
final bytes = await File('image.png').readAsBytes();
final response = await ai.chatWithContent([
  const TextContent('Describe this image'),
  ImageContent.fromBytes(bytes, mimeType: 'image/png'),
]);
```

### Get API Key

🔗 [console.anthropic.com](https://console.anthropic.com/)

---

## Google AI Provider

### Supported Models

| Model | Context | Vision | Audio | Best For |
|-------|---------|:------:|:-----:|----------|
| `gemini-3.5-flash` | 1M | ✅ | ✅ | Speed & quality |
| `gemini-3.1-pro-preview` | 1M | ✅ | ✅ | Maximum capability |
| `gemini-3.1-flash-lite` | 1M | ✅ | ❌ | Lowest cost |

### Usage

```dart
final ai = FlutterAI(
  provider: AIProvider.googleAI,
  config: AIConfig(
    apiKey: 'AIza...',
    model: 'gemini-3.5-flash',
  ),
);

final response = await ai.chat('What are the planets in our solar system?');
print(response.text);
```

### Multimodal with Google AI

```dart
// Analyze image
final response = await ai.chatWithContent([
  const TextContent('Analyze this image in detail'),
  const ImageContent.fromUrl('https://example.com/chart.png'),
]);

// With audio (Gemini only)
final audioBytes = await File('audio.mp3').readAsBytes();
final response = await ai.chatWithContent([
  const TextContent('Transcribe this audio'),
  AudioContent.fromBytes(audioBytes, mimeType: 'audio/mp3'),
]);
```

### Get API Key

🔗 [aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)

---

## Switching Providers

The SDK makes it easy to switch providers with minimal code changes:

```dart
// Configuration factory
AIConfig createConfig(AIProvider provider, String apiKey) {
  return AIConfig(
    apiKey: apiKey,
    model: switch (provider) {
      AIProvider.openai => 'gpt-5.5',
      AIProvider.anthropic => 'claude-opus-4-8',
      AIProvider.googleAI => 'gemini-3.5-flash',
    },
    temperature: 0.7,
    maxTokens: 1000,
  );
}

// Usage
final openai = FlutterAI(
  provider: AIProvider.openai,
  config: createConfig(AIProvider.openai, openaiKey),
);

final anthropic = FlutterAI(
  provider: AIProvider.anthropic,
  config: createConfig(AIProvider.anthropic, anthropicKey),
);
```

## Provider-Specific Features

### OpenAI: Response Format

```dart
final config = AIConfig(
  apiKey: 'your-key',
  model: 'gpt-5.5',
  responseFormat: ResponseFormat.jsonObject,
);
```

### Anthropic: Extended Thinking

```dart
// Claude models excel at step-by-step reasoning
final config = AIConfig(
  apiKey: 'your-key',
  model: 'claude-opus-4-8-latest',
  systemPrompt: 'Think step by step before answering.',
);
```

### Google AI: Long Context

```dart
// Gemini 3 supports up to 1M tokens
final config = AIConfig(
  apiKey: 'your-key',
  model: 'gemini-3.5-flash',
  maxTokens: 8192,
);

// Analyze a large document
final doc = await File('large-doc.txt').readAsString();
final response = await ai.chat('Summarize this: $doc');
```

## Related

- [OpenAI Provider](OpenAI-Provider) - Detailed OpenAI guide
- [Anthropic Provider](Anthropic-Provider) - Detailed Anthropic guide
- [Google AI Provider](Google-AI-Provider) - Detailed Google AI guide
- [Configuration](Configuration) - Configuration options

---

## Ollama Provider (local models)

Run open models locally through an [Ollama](https://ollama.com) server —
no API key, no cloud.

### Setup

```dart
final ai = FlutterAI(
  provider: AIProvider.ollama,
  config: AIConfig(
    apiKey: '', // not required
    model: 'llama3.1',
    // baseUrl: 'http://192.168.1.10:11434/api', // remote server
  ),
);
```

### Supported Models

Any model available in your local Ollama library. Popular choices:

| Model | Best For |
|-------|----------|
| `llama3.1` | General use, tools |
| `deepseek-r1` | Reasoning |
| `qwen3-coder` | Coding |
| `gemma3` | Lightweight setups |

### Notes

- Streaming uses Ollama's native NDJSON protocol
- Tools use the OpenAI function schema
- Vision models (e.g. `llama3.2-vision`) accept base64 images
- JSON mode via `responseFormat: JsonResponseFormat()`

---

## Mistral AI Provider

### Setup

```dart
final ai = FlutterAI(
  provider: AIProvider.mistral,
  config: AIConfig(
    apiKey: '...',
    model: 'mistral-large-latest',
  ),
);
```

### Supported Models

| Model | Context | Vision | Best For |
|-------|---------|:------:|----------|
| `mistral-large-latest` | 262K | ✅ | Flagship, general use |

### Get API Key

🔗 [console.mistral.ai](https://console.mistral.ai/)

---

## xAI Provider (Grok)

### Setup

```dart
final ai = FlutterAI(
  provider: AIProvider.xai,
  config: AIConfig(
    apiKey: '...',
    model: 'grok-4.5',
  ),
);
```

### Supported Models

| Model | Context | Vision | Best For |
|-------|---------|:------:|----------|
| `grok-4.5` | 500K | ✅ | Flagship, general use |

### Get API Key

🔗 [console.x.ai](https://console.x.ai/)

---

## DeepSeek Provider

### Setup

```dart
final ai = FlutterAI(
  provider: AIProvider.deepseek,
  config: AIConfig(
    apiKey: '...',
    model: 'deepseek-v4-flash',
  ),
);
```

### Supported Models

| Model | Context | Vision | Best For |
|-------|---------|:------:|----------|
| `deepseek-v4-flash` | 1M | ❌ | Fast, cost-effective |

### Notes

- Base URL has no `/v1` segment: `https://api.deepseek.com`
- No vision support
- Reasoning-oriented fields (`thinking`, `reasoning_effort`,
  `reasoning_content`) aren't specially handled — they're either omitted
  from the request or silently ignored in the response

### Get API Key

🔗 [platform.deepseek.com/api_keys](https://platform.deepseek.com/api_keys)

---

## OpenRouter Provider

Routes requests to a wide range of underlying models through a single
OpenAI-compatible API.

### Setup

```dart
final ai = FlutterAI(
  provider: AIProvider.openrouter,
  config: AIConfig(
    apiKey: '...',
    model: 'openrouter/auto', // or any model slug from openrouter.ai/models
    headers: {
      'HTTP-Referer': 'https://your-app.example.com', // optional attribution
      'X-OpenRouter-Title': 'Your App Name',            // optional attribution
    },
  ),
);
```

### Notes

- Vision and other capabilities depend on the routed model and aren't
  guaranteed by the SDK's declared capabilities
- `openrouter/auto` picks a model automatically per request

### Get API Key

🔗 [openrouter.ai/keys](https://openrouter.ai/keys)
