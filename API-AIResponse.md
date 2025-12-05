# API Reference: AIResponse

Represents a response from an AI model.

## Class Definition

```dart
class AIResponse with EquatableMixin {
  const AIResponse({
    required String id,
    required List<Content> content,
    required FinishReason finishReason,
    List<ToolCallContent>? toolCalls,
    Usage? usage,
    String? model,
    AIProvider? provider,
    DateTime? createdAt,
    Map<String, dynamic>? metadata,
  });
}
```

---

## Properties

### id

```dart
final String id
```

Unique identifier for this response.

---

### content

```dart
final List<Content> content
```

The generated content as a list of `Content` objects.

---

### finishReason

```dart
final FinishReason finishReason
```

Why the model stopped generating.

```dart
enum FinishReason {
  stop,          // Normal completion
  maxTokens,     // Hit token limit
  contentFilter, // Blocked by safety
  toolCalls,     // Model called tools
  unknown,       // Unknown reason
}
```

---

### toolCalls

```dart
final List<ToolCallContent>? toolCalls
```

Tool calls made by the model (if any).

---

### usage

```dart
final Usage? usage
```

Token usage statistics.

---

### model

```dart
final String? model
```

The model that generated this response.

---

### provider

```dart
final AIProvider? provider
```

The provider that generated this response.

---

### createdAt

```dart
final DateTime? createdAt
```

When this response was created.

---

### metadata

```dart
final Map<String, dynamic>? metadata
```

Additional metadata from the provider.

---

## Computed Properties

### text

```dart
String get text
```

Gets the combined text content of the response.

```dart
final response = await ai.chat('Hello');
print(response.text); // "Hello! How can I help you?"
```

---

### hasToolCalls

```dart
bool get hasToolCalls
```

Whether this response contains tool calls.

```dart
if (response.hasToolCalls) {
  for (final call in response.toolCalls!) {
    // Handle tool call
  }
}
```

---

### wasMaxTokens

```dart
bool get wasMaxTokens
```

Whether the response was cut off due to max tokens.

```dart
if (response.wasMaxTokens) {
  print('Response was truncated');
}
```

---

### wasFiltered

```dart
bool get wasFiltered
```

Whether the response was filtered for safety.

```dart
if (response.wasFiltered) {
  print('Content was filtered');
}
```

---

## Methods

### copyWith

Creates a copy with updated fields.

```dart
AIResponse copyWith({
  String? id,
  List<Content>? content,
  FinishReason? finishReason,
  List<ToolCallContent>? toolCalls,
  Usage? usage,
  String? model,
  AIProvider? provider,
  DateTime? createdAt,
  Map<String, dynamic>? metadata,
})
```

---

### toJson

Converts to a JSON-serializable map.

```dart
Map<String, dynamic> toJson()
```

```dart
final json = response.toJson();
// {
//   'id': 'resp_123',
//   'content': [...],
//   'finish_reason': 'stop',
//   'usage': {...},
//   ...
// }
```

---

## Usage Class

Token usage statistics.

```dart
class Usage {
  final int promptTokens;
  final int completionTokens;
  final int totalTokens;
}
```

```dart
final usage = response.usage;
if (usage != null) {
  print('Prompt tokens: ${usage.promptTokens}');
  print('Completion tokens: ${usage.completionTokens}');
  print('Total tokens: ${usage.totalTokens}');
}
```

---

## Examples

### Basic Usage

```dart
final response = await ai.chat('What is Dart?');

// Get text
print('Answer: ${response.text}');

// Check finish reason
print('Finished: ${response.finishReason}');

// Token usage
if (response.usage != null) {
  print('Tokens used: ${response.usage!.totalTokens}');
}
```

### Handling Tool Calls

```dart
final response = await ai.chatWithTools(
  'What is the weather?',
  tools: [weatherTool],
);

if (response.hasToolCalls) {
  for (final call in response.toolCalls!) {
    print('Tool: ${call.name}');
    print('Args: ${call.arguments}');
    
    // Execute and submit result
    final result = await executeToolCall(call);
    await ai.submitToolResult(
      toolCallId: call.id,
      name: call.name,
      result: result,
    );
  }
} else {
  print(response.text);
}
```

### Checking Completion

```dart
final response = await ai.chat(message);

switch (response.finishReason) {
  case FinishReason.stop:
    print('Completed normally');
    break;
  case FinishReason.maxTokens:
    print('Response was truncated');
    break;
  case FinishReason.contentFilter:
    print('Content was filtered');
    break;
  case FinishReason.toolCalls:
    print('Waiting for tool results');
    break;
  case FinishReason.unknown:
    print('Unknown finish reason');
    break;
}
```

### Exporting Response

```dart
final response = await ai.chat('Hello');

// Export to JSON
final json = response.toJson();

// Save to file/database
await saveResponse(json);
```

---

## StreamChunk

For streaming responses, the SDK emits `StreamChunk` objects.

```dart
class StreamChunk {
  final StreamEventType type;
  final String? delta;
  final ToolCallContent? toolCallDelta;
  final FinishReason? finishReason;
  final Usage? usage;
  final Object? error;
  final Map<String, dynamic>? metadata;
  
  // Convenience getters
  bool get isStart;
  bool get isDelta;
  bool get isDone;
  bool get isError;
}
```

### Stream Event Types

```dart
enum StreamEventType {
  start,          // Stream started
  delta,          // Text chunk
  toolCallDelta,  // Tool call chunk
  done,           // Stream completed
  error,          // Error occurred
}
```

### Streaming Example

```dart
await for (final chunk in ai.streamChat('Tell me a story')) {
  if (chunk.isStart) {
    print('Starting...');
  }
  
  if (chunk.isDelta) {
    stdout.write(chunk.delta);
  }
  
  if (chunk.isDone) {
    print('\n\nDone!');
    print('Finish reason: ${chunk.finishReason}');
    print('Total tokens: ${chunk.usage?.totalTokens}');
  }
  
  if (chunk.isError) {
    print('Error: ${chunk.error}');
  }
}
```

---

## Related

- [API-FlutterAI](API-FlutterAI) - Main class reference
- [Streaming](Streaming) - Streaming guide
- [Function Calling](Function-Calling) - Tool calls
