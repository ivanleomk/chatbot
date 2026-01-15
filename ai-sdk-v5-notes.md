# AI SDK v5 Implementation Notes

## Key Changes in v5
- useChat now uses transport-based architecture
- No longer manages input state internally
- Messages have a `parts` property instead of just `content`
- Use `sendMessage()` instead of `handleSubmit()`

## Frontend Setup
```tsx
import { useChat } from '@ai-sdk/react';
import { DefaultChatTransport } from 'ai';
import { useState } from 'react';

const { messages, sendMessage, status } = useChat({
  transport: new DefaultChatTransport({
    api: '/api/chat',
  }),
});

// Manage input state manually
const [input, setInput] = useState('');

// Send message
sendMessage({ text: input });

// Render messages using parts
messages.map(message => (
  message.parts.map(part =>
    part.type === 'text' ? part.text : null
  )
))
```

## Backend Setup
```ts
import { convertToModelMessages, streamText, UIMessage } from 'ai';

export async function POST(req: Request) {
  const { messages }: { messages: UIMessage[] } = await req.json();
  
  const result = streamText({
    model: openai.chat('gemini-2.5-flash'),
    messages: await convertToModelMessages(messages),
  });
  
  return result.toUIMessageStreamResponse();
}
```

## Status Values
- `submitted`: Request sent, awaiting response
- `streaming`: Receiving chunks
- `ready`: Complete, can send new message
- `error`: Request failed
