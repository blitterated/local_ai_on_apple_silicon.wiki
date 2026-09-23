# Models

## [I Tried 100+ LLMs on M4 Mac mini](https://medium.com/macoclock/i-tried-100-llms-on-m4-mac-mini-these-9-are-insane-772306e6eca3)

### The Brains (Text)

#### The best all-round private chatbot (your offline ChatGPT)

| Model        | Size   | tok/s |
| ------------ | ------ | ----- |
| Qwen3.5–9B   | 6.6 GB | 18    |
| gpt-oss:20b  | ???    | 24    |
| Llama 3.2 3B | ???    | 48    |


#### The best coding sidekick

| Model            | Size   | tok/s |
| ---------------- | ------ | ----- |
| qwen2.5-coder-7B | 4.7GB  | 22.7  |


#### The best summarizer for long docs, webpages & YouTube

| Model      | Size   | tok/s |
| ---------- | ------ | ----- |
| Qwen3.5–9B | 6.6 GB | 18    |


### Your Own Data

#### The best way to chat with your own files (private RAG)

1. [RecurseChat](https://recurse.chat/) (Qwen3.5–9B  plus Qwen3-Embedding-0.6B)


| Model      | Size   | tok/s |
| ---------- | ------ | ----- |
1. Gemma 4 12B, ??? GB, ??? tok/s, The best offline translator

### The Senses (Image, Vision, Voice)

#### The best image generator

| Model                                                    | Size   | Performance                                                    |
| -------------------------------------------------------- | ------ | -------------------------------------------------------------- |
| [Draw Things](https://drawthings.ai/)<br/>(FLUX.2 klein) | ??? GB |  ~18 seconds per image at 512×512<br/>~57 seconds at 1024×1024 |


#### The best “read my screenshots” vision model (+ OCR)

| Model      | Size   | tok/s |
| ---------- | ------ | ----- |
| Qwen3-VL-4B | 3.3GB | 31.7  |


#### Local AI video with sound

| Model   | Size   | tok/s |
| ------- | ------ | ----- |
| LTX-2.3 | ??? GB | ???   |


#### The best transcriber (faster than real-time)

| Model                         | Size   | Performance    |
| ----------------------------- | ------ | -------------- |
| NVIDIA Parakeet TDT 0.6B v3   | ??? GB | 16.9x realtime |
| OpenAI Whisper large-v3-turbo | ??? GB | 9.4× real-time |

Other Whisper Options:

* [MacWhisper](https://goodsnooze.gumroad.com/l/macwhisper?a=5026131)
* [Superwhisper](https://superwhisper.com/)
* `brew info whisper-cpp`

#### The best text-to-speech & voice cloner

| Model      | Size   | Performance    | Notes                       |
| ---------- | ------ | -------------- | --------------------------- |
| Kokoro     | ~0.3GB | 2.9× real-time | Best for reading text aloud |
| Chatterbox | ??? GB | ???            | Best for voice cloning      |

Menu bar app for Kokoro: [Kokori](https://kokori.app/)


## More Models

| Model            | Size   | tok/s |
| ---------------- | ------ | ----- |
| llama3.1:8b      | 4.9GB  | ~20   |
