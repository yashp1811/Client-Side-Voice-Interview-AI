# Client-Side Voice Interview

A browser prototype for voice interviews. It transcribes speech, detects pauses, turns each answer into a short summary point, and speaks a filler phrase while the candidate thinks. There is no application server.

## How it works

```
Microphone
  -> Web Speech API (transcript)
  -> 1.2 s silence timer (pause detection)
  -> Web Worker (summary point)
  -> page update + spoken filler phrase
```

- **Summaries** are rule-based. The worker matches common interview intents, such as introductions or asking for the next question, and otherwise keeps the first few words.
- **Web Worker** processing keeps the page responsive.
- **Metrics** for model load time and summary time are shown live.

## Model status

The worker loads a quantized MiniLM-L6 model (about 22 MB) with ONNX Runtime Web and reports its load time. The model does not produce the summaries yet. Using its embeddings for intent matching, with a proper tokenizer, is the next step.

## Run it

Use Chrome or Edge, which support the Web Speech API.

```bash
git clone https://github.com/yashp1811/Client-Side-Voice-Interview-AI.git
cd Client-Side-Voice-Interview-AI
python -m http.server
```

Open <http://localhost:8000>, click **Start Interview**, and pause for a moment after each answer.

## Example

| Spoken | Summary |
| --- | --- |
| "My name is Yash Patil" | Introduced himself as Yash Patil |
| "Can we move to the next question" | Requested to move to the next question |
| "I am interested in a software engineer role" | Mentioned interest in a software engineering role |

## Privacy and offline use

Some browsers, including Chrome, send audio to their own servers for speech recognition. ONNX Runtime is loaded from a CDN. The app is therefore not fully offline.

## License

The code is available under the [MIT License](LICENSE). The MiniLM model keeps its own license.
