## All that is needed to do at this step
Download Ollama from here: [Ollama Download](https://ollama.com/download)

Once it's downloaded and installed on Windows, it's ready for use. There is a UI designed for Windows that allows you to start a chat immediately.

Go to [[Step 2 Clone the Git Repo]]

## To test
Enter this URL in the browser `http://localhost:11434`, and you should be able to see `Ollama is running`, which means the Ollama is running in the backend.

The chat API is `http://localhost:11434/api/chat`. The example usage is from [Ollama's Docs](https://docs.ollama.com/):

### curl [doc](https://docs.ollama.com/capabilities/thinking#curl)
```
curl http://localhost:11434/api/chat -d '{
  "model": "qwen3",
  "messages": [{
    "role": "user",
    "content": "How many letter r are in strawberry?"
  }],
  "think": true,
  "stream": false
}'
```

### python [doc](https://docs.ollama.com/capabilities/thinking#python)
```
from ollama import chat

response = chat(
  model='qwen3',
  messages=[{'role': 'user', 'content': 'How many letter r are in strawberry?'}],
  think=True,
  stream=False,
)

print('Thinking:\n', response.message.thinking)
print('Answer:\n', response.message.content)
```
