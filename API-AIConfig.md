# API Reference: AIConfig

Configuration class for AI requests.

## Constructor

```dart
const AIConfig({
  required String apiKey,
  String? model,
  int? maxTokens,
  double? temperature,
  double? topP,
  double? frequencyPenalty,
  double? presencePenalty,
  List<String>? stopSequences,
  String? systemPrompt,
  List<Tool>? tools,
  ToolChoice? toolChoice,
  ResponseFormat? responseFormat,
  String? baseUrl,
  Duration? timeout,
  Map<String, String>? headers,
  Map<String, dynamic>? metadata,
})
```

---

## Properties

### apiKey

```dart
final String apiKey
```

**Required.** API key for authentication with the provider.

---

### model

```dart
final String? model
```

The model to use. If not specified, uses provider's default.

| Provider | Default Model |
|----------|---------------|
| OpenAI | `gpt-3.5-turbo` |
| Anthropic | `claude-3-sonnet-20240229` |
| Google AI | `gemini-1.0-pro` |

---

### maxTokens

```dart
final int? maxTokens
```

Maximum number of tokens to generate in the response.

---

### temperature

```dart
final double? temperature
```

Sampling temperature (0.0 to 2.0). Higher values = more random.

| Value | Behavior |
|-------|----------|
| 0.0 | Deterministic, focused |
| 0.7 | Balanced (default) |
| 1.0+ | Creative, varied |

---

### topP

```dart
final double? topP
```

Nucleus sampling parameter (0.0 to 1.0). Alternative to temperature.

---

### frequencyPenalty

```dart
final double? frequencyPenalty
```

Reduces repetition of frequent tokens (-2.0 to 2.0).

---

### presencePenalty

```dart
final double? presencePenalty
```

Reduces repetition of any used tokens (-2.0 to 2.0).

---

### stopSequences

```dart
final List<String>? stopSequences
```

Sequences that stop text generation.

```dart
final config = AIConfig(
  apiKey: 'key',
  stopSequences: ['END', '\n\n', '```'],
);
```

---

### systemPrompt

```dart
final String? systemPrompt
```

System instructions for the AI.

```dart
final config = AIConfig(
  apiKey: 'key',
  systemPrompt: 'You are a helpful coding assistant. Always provide examples.',
);
```

---

### tools

```dart
final List<Tool>? tools
```

Available tools/functions for the AI to call.

---

### toolChoice

```dart
final ToolChoice? toolChoice
```

How the model should use tools.

```dart
ToolChoice.auto       // Let the model decide (default)
ToolChoice.none       // Never use tools
ToolChoice.required   // Must use a tool
ToolChoice.function('name')  // Use specific tool
```

---

### responseFormat

```dart
final ResponseFormat? responseFormat
```

Output format configuration.

```dart
ResponseFormat.text        // Plain text (default)
ResponseFormat.jsonObject  // JSON output
```

---

### baseUrl

```dart
final String? baseUrl
```

Custom base URL for the API (for proxies or custom endpoints).

```dart
final config = AIConfig(
  apiKey: 'key',
  baseUrl: 'https://my-proxy.com/v1',
);
```

---

### timeout

```dart
final Duration? timeout
```

Request timeout duration. Default is 60 seconds.

```dart
final config = AIConfig(
  apiKey: 'key',
  timeout: Duration(seconds: 120),
);
```

---

### headers

```dart
final Map<String, String>? headers
```

Custom HTTP headers to include in requests.

```dart
final config = AIConfig(
  apiKey: 'key',
  headers: {
    'X-Custom-Header': 'value',
    'X-Request-ID': uuid(),
  },
);
```

---

### metadata

```dart
final Map<String, dynamic>? metadata
```

Additional metadata for custom purposes.

---

## Methods

### copyWith

Creates a copy with updated fields.

```dart
AIConfig copyWith({
  String? apiKey,
  String? model,
  int? maxTokens,
  double? temperature,
  double? topP,
  double? frequencyPenalty,
  double? presencePenalty,
  List<String>? stopSequences,
  String? systemPrompt,
  List<Tool>? tools,
  ToolChoice? toolChoice,
  ResponseFormat? responseFormat,
  String? baseUrl,
  Duration? timeout,
  Map<String, String>? headers,
  Map<String, dynamic>? metadata,
})
```

```dart
final baseConfig = AIConfig(
  apiKey: 'key',
  model: 'gpt-4-turbo',
  temperature: 0.7,
);

// Create variations
final creativeConfig = baseConfig.copyWith(temperature: 1.2);
final fastConfig = baseConfig.copyWith(model: 'gpt-3.5-turbo');
```

---

## Examples

### Minimal Configuration

```dart
final config = AIConfig(
  apiKey: 'your-api-key',
);
```

### Full Configuration

```dart
final config = AIConfig(
  apiKey: 'your-api-key',
  model: 'gpt-4-turbo',
  maxTokens: 2000,
  temperature: 0.7,
  topP: 0.9,
  frequencyPenalty: 0.5,
  presencePenalty: 0.5,
  stopSequences: ['END'],
  systemPrompt: 'You are a helpful assistant.',
  tools: [weatherTool, calculatorTool],
  toolChoice: ToolChoice.auto,
  responseFormat: ResponseFormat.text,
  timeout: Duration(seconds: 60),
  headers: {'X-Request-ID': 'abc123'},
  metadata: {'user_id': '12345'},
);
```

### Code Generation Config

```dart
final codeConfig = AIConfig(
  apiKey: 'key',
  model: 'gpt-4-turbo',
  temperature: 0.0,  // Deterministic
  maxTokens: 2000,
  stopSequences: ['```\n\n'],
  systemPrompt: '''
You are a code generator. 
- Output only valid, working code
- Include comments
- Follow best practices
''',
);
```

### Creative Writing Config

```dart
final creativeConfig = AIConfig(
  apiKey: 'key',
  model: 'claude-3-5-sonnet-latest',
  temperature: 1.0,
  topP: 0.95,
  maxTokens: 4000,
  systemPrompt: 'You are a creative storyteller.',
);
```

### JSON Output Config

```dart
final jsonConfig = AIConfig(
  apiKey: 'key',
  model: 'gpt-4-turbo',
  temperature: 0.3,
  responseFormat: ResponseFormat.jsonObject,
  systemPrompt: '''
Always respond with valid JSON in this format:
{
  "answer": "your answer",
  "confidence": 0.0-1.0,
  "sources": ["list", "of", "sources"]
}
''',
);
```

---

## Related

- [Configuration](Configuration) - Configuration guide
- [API-FlutterAI](API-FlutterAI) - Main class reference
- [Providers](Providers) - Provider-specific settings
