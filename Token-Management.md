# Token Management

Understanding and managing tokens in Flutter AI SDK.

## What are Tokens?

Tokens are pieces of words that AI models process. Roughly:
- 1 token ≈ 4 characters in English
- 100 tokens ≈ 75 words

## Token Usage

### Accessing Usage

```dart
final response = await ai.chat('Hello!');

if (response.usage != null) {
  print('Prompt tokens: ${response.usage!.promptTokens}');
  print('Completion tokens: ${response.usage!.completionTokens}');
  print('Total tokens: ${response.usage!.totalTokens}');
}
```

### Usage Object

```dart
class Usage {
  final int promptTokens;      // Tokens in your input
  final int completionTokens;  // Tokens in the response
  final int totalTokens;       // Sum of both
}
```

## Token Limits by Model

### OpenAI

| Model | Context Window | Max Output |
|-------|---------------|------------|
| gpt-5.5 | 400,000 | 128,000 |
| gpt-5.4 | 400,000 | 128,000 |
| gpt-5.4-mini | 400,000 | 128,000 |
| gpt-5.4-nano | 400,000 | 128,000 |

### Anthropic

| Model | Context Window | Max Output |
|-------|---------------|------------|
| claude-opus-4-8 | 1,000,000 | 128,000 |
| claude-sonnet-5 | 1,000,000 | 128,000 |
| claude-sonnet-4-6 | 1,000,000 | 128,000 |
| claude-haiku-4-5 | 200,000 | 64,000 |

### Google AI

| Model | Context Window | Max Output |
|-------|---------------|------------|
| gemini-3.5-flash | 1,048,576 | 65,536 |
| gemini-3.1-pro-preview | 1,048,576 | 65,536 |
| gemini-3.1-flash-lite | 1,048,576 | 65,536 |

## Exact Token Counting

Since 1.3.0, `countTokens` returns **exact server-side counts** on
Anthropic and Google AI (their native counting endpoints), and a local
estimation on other providers:

```dart
final tokens = await ai.countTokens(message: 'My long prompt...');
```

## Estimating Tokens

### Before Requests

```dart
// Access token counter
final tokenCounter = ai.context.estimatedTokens;
print('Current context tokens: $tokenCounter');

// Check available tokens
final available = ai.context.availableTokens;
print('Available for response: $available');
```

### Rough Estimation

```dart
int estimateTokens(String text) {
  // Rough estimate: 1 token ≈ 4 characters
  return (text.length / 4).ceil();
}

// Usage
final estimate = estimateTokens('Hello, how are you today?');
print('Estimated tokens: $estimate'); // ~7 tokens
```

## Setting Max Tokens

```dart
final ai = FlutterAI(
  provider: AIProvider.openai,
  config: AIConfig(
    apiKey: 'your-key',
    maxTokens: 500, // Limit response length
  ),
);
```

## Context Window Management

### ContextManager Settings

```dart
final contextManager = ContextManager(
  maxTokens: 8000,       // Maximum for context
  reservedTokens: 1000,  // Reserved for response
);
```

### Monitoring Context Size

```dart
// Before making requests
if (ai.context.estimatedTokens > 6000) {
  print('Warning: Context is getting large');
}

if (ai.context.availableTokens < 500) {
  print('Warning: Limited room for response');
  ai.clearContext();
}
```

### Handling Context Overflow

```dart
try {
  await ai.chat(message);
} on AIContextLengthError catch (e) {
  print('Context too long!');
  print('Max: ${e.maxTokens}');
  print('Requested: ${e.requestedTokens}');
  
  // Clear and retry
  ai.clearContext();
  await ai.chat(message);
}
```

## Cost Management

### Tracking Usage

```dart
class TokenTracker {
  int totalInputTokens = 0;
  int totalOutputTokens = 0;
  
  void track(Usage? usage) {
    if (usage != null) {
      totalInputTokens += usage.promptTokens;
      totalOutputTokens += usage.completionTokens;
    }
  }
  
  double estimateCost(double inputPrice, double outputPrice) {
    return (totalInputTokens / 1000 * inputPrice) +
           (totalOutputTokens / 1000 * outputPrice);
  }
}

// Usage
final tracker = TokenTracker();

final response = await ai.chat('Hello');
tracker.track(response.usage);

// Pricing example (check your provider's current rates)
final cost = tracker.estimateCost(0.01, 0.03); // $/1K tokens
print('Estimated cost: \$${cost.toStringAsFixed(4)}');
```

### Streaming Token Usage

```dart
await for (final chunk in ai.streamChat(message)) {
  if (chunk.isDone && chunk.usage != null) {
    print('Stream used ${chunk.usage!.totalTokens} tokens');
  }
}
```

## Best Practices

### 1. Set Appropriate Limits

```dart
// For concise responses
final config = AIConfig(
  apiKey: 'key',
  maxTokens: 300,
);

// For detailed responses
final config = AIConfig(
  apiKey: 'key',
  maxTokens: 2000,
);
```

### 2. Monitor Usage

```dart
class AICostMonitor {
  int sessionTokens = 0;
  final int budget = 10000; // Token budget
  
  Future<AIResponse> chat(FlutterAI ai, String message) async {
    if (sessionTokens >= budget) {
      throw Exception('Token budget exceeded');
    }
    
    final response = await ai.chat(message);
    sessionTokens += response.usage?.totalTokens ?? 0;
    
    print('Session tokens: $sessionTokens / $budget');
    return response;
  }
}
```

### 3. Optimize Prompts

```dart
// Verbose - uses more tokens
final response = await ai.chat('''
Hello! I hope you are doing well today.
I have a question for you that I would like you to answer.
Can you please tell me what the capital of France is?
Thank you very much in advance for your help!
''');

// Concise - uses fewer tokens
final response = await ai.chat('What is the capital of France?');
```

### 4. Clear Context Strategically

```dart
// After completing a task
ai.clearContext();

// Or periodically
if (ai.conversation.length > 20) {
  // Summarize first
  final summary = await ai.chat(
    'Summarize our conversation briefly',
    addToContext: false,
  );
  
  ai.clearContext();
  ai.context.addUserMessage('Previous context: ${summary.text}');
}
```

## Related

- [Context Management](Context-Management) - Managing conversation history
- [Configuration](Configuration) - Setting maxTokens
- [Error Handling](Error-Handling) - Handling context length errors
