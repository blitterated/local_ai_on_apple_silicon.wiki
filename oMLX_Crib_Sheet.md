# oMLX Crib Sheet

## General Info

__MLX__ is the local machine learning framework and model execution path for Apple silicon.

__oMLX__ sits on top of MLX. It turns the MLX model path into something that other tools can connect to.

oMLX is the operational layer that gives you:

* A local application
* A dashboard
* A model manager
* An OpenAI compatible API server

Here's a simple view of the stack:

* The model is the neural network
* MLX is the Apple silicon runtime path
* oMLX is the local server and control layer


## Installation

Add tap and install with Homebrew

```sh
brew tap jundot/omlx https://github.com/jundot/omlx
brew install jundot/omlx/omlx
```

Install optional MCP support

```sh
/opt/homebrew/opt/omlx/libexec/bin/pip install mcp
```


## Quick Start

1. Start the oMLX server using brew services.

  ```sh
  brew services start omlx
  ```

1. Browse to the [Admin Dashboard](http://localhost:8000/admin).
1. Click the "Chat" link at the top of the page.


### API key required by admin when serving locally?

#### Option 1: Skip API key verification

1. Open the [Admin Dashboard](http://localhost:8000/admin).
1. Click the "Settings" link at the top.
1. Enable "Skip API key verification".


#### Option 2: Supply the API key

1. Grab the API key from the settings file.

   ```sh
   jq -r ".auth.api_key" "${HOME}/.omlx/settings.json" | pbcopy
   ```
1. Provide the API key to the admin's login page.


## List Models using curl

```sh
curl http://127.0.0.1:8000/v1/models -H "Authorization: Bearer $(jq -r ".auth.api_key" "${HOME}/.omlx/settings.json")" | jq
```

```json
{
  "object": "list",
  "data": [
    {
      "id": "Llama-3.2-3B-Instruct-8bit",
      "object": "model",
      "created": 1789860889,
      "owned_by": "omlx",
      "max_model_len": 131072
    },
    {
      "id": "Qwen2.5-Coder-7B-Instruct-MLX-8bit",
      "object": "model",
      "created": 1789860889,
      "owned_by": "omlx",
      "max_model_len": 32768
    },
    {
      "id": "Qwen3.5-9B-MLX-8bit",
      "object": "model",
      "created": 1789860889,
      "owned_by": "omlx",
      "max_model_len": 262144
    },
    {
      "id": "Qwen3.8-27B-8bit",
      "object": "model",
      "created": 1789860889,
      "owned_by": "omlx",
      "max_model_len": 262144
    }
  ]
}
```


## Run Multiple Models Together

oMLX will automatically load models into memory when a request specifying that model arrives. 
If there's not enough memory, oMLX will unload the LRU model unless it's pinned.

[How LRU Eviction Works for Multi-Model Serving in oMLX](https://instagit.com/jundot/omlx/how-lru-eviction-works-multi-model-serving-omlx/)


### Run multiple models via curl

[How to Use the oMLX Anthropic Messages API Endpoint](https://instagit.com/jundot/omlx/how-to-use-omlx-anthropic-messages-api-endpoint/)
[How to Use oMLX as an OpenAI API Compatible Replacement](https://instagit.com/jundot/omlx/how-to-use-omlx-openai-api-compatible-replacement/)
[Running oMLX on Apple Silicon](https://medium.com/@sami.bister/running-omlx-on-apple-silicon-installation-models-and-shell-management-aa50f06aff2d)


#### Start one model by curling against the OpenAI API

```sh
curl http://127.0.0.1:8000/v1/completions \
     --no-buffer \
     --header "Content-Type: application/json" \
     --header "Authorization: Bearer $(jq -r ".auth.api_key" "${HOME}/.omlx/settings.json")" \
     --data '{
               "model":       "Llama-3.2-3B-Instruct-8bit",
               "prompt":      "Write a haiku about grape jelly.",
               "max_tokens":  50,
               "temperature": 0.7
             }' | jq
```

```json
{
  "id":"cmpl-f5467107",
  "object":"text_completion",
  "created":1789861112,
  "model":"Llama-3.2-3B-Instruct-8bit",
  "choices":[{
    "index":0,
    "text":"grape jelly's sweetness\nGolden, sticky, fine\nSummer's sweetest, tangy kiss\nGrape jelly's delight\n\nNote: Haiku is a traditional form of Japanese poetry that consists of three lines with a 5-7-5",
    "finish_reason":"length"
  }],
  "usage":{
    "prompt_tokens":9,
    "completion_tokens":50,
    "total_tokens":59,
    "input_tokens":9,
    "output_tokens":50,
    "prompt_tokens_details":{"cached_tokens":0},
    "total_time":0.51
  }
}
```


#### Start another model by curling against the Anthropic API

No reason for switching vendor APIs other than, "why not?"

```sh
curl http://localhost:8000/v1/messages \
     --no-buffer \
     --header "Content-Type: application/json" \
     --header "Authorization: Bearer $(jq -r ".auth.api_key" "${HOME}/.omlx/settings.json")" \
     --data '{
               "model": "Qwen3.5-9B-MLX-8bit",
               "messages": [
                   {"role": "user", "content": "Write a haiku about being lost in the woods."}
               ],
               "max_tokens": 256,
               "temperature": 0.7
             }' | jq
```

```json
{
  "id": "msg_71e274cd58374ff7b4ed0c96",
  "type": "message",
  "role": "assistant",
  "model": "Qwen3.5-9B-MLX-8bit",
  "content": [
    {
      "type": "text",
      "text": "Thinking Process:\n\n1.  **Analyze the Request:**\n    *   Topic: Being lost in the woods.\n    *   Format: Haiku (5-7-5 syllables).\n\n2.  **Brainstorming Imagery & Themes:**\n    *   Trees, shadows, fog, silence, confusion, fear, nature, sun, path.\n    *   Feeling small, directionless.\n    *   Keywords: trees, path, lost, green, dark, sun.\n\n3.  **Drafting - Attempt 1:**\n    *   5: I am lost in trees (5) - *Okay*\n    *   7: No way to find my way back home (7) - *Okay*\n    *   5: The shadows get dark (4) - *No, needs 5.*\n    *   5: The shadows grow long (5) - *Okay*\n    *   *Critique:* A bit generic.\n\n4.  **Drafting - Attempt 2:**\n    *   5: Deep within the woods (5)\n    *   7: No path leads where I can see (7)\n    *",
      "cache_control": null
    }
  ],
  "stop_reason": "max_tokens",
  "stop_sequence": null,
  "usage": {
    "input_tokens": 21,
    "output_tokens": 256,
    "cache_creation_input_tokens": 0,
    "cache_read_input_tokens": 0
  }
}
```


## Life cycle

### Manage a daemon server

Daemon auto-restarts on crash.

```sh
omlx start
omlx stop
omlx restart
```


### Manage a foreground server process

Server process will be attached to the current terminal process.

```sh
omlx serve --model-dir ~/.omlx/models
```


## Memory configuration

### With macOS

From [this article](https://medium.com/macoclock/your-mac-mini-is-hiding-ram-heres-the-one-terminal-command-to-unlock-it-f7a5cecfee07):

macOS puts a fence around how much of unified memory the GPU is allowed to “wire” (lock down) for itself.


#### View the fence

```sh
sysctl iogpu.wired_limit_mb
```

A `0` means "use the macOS default." Otherwise, the fence will be displayed in megabytes.
The macOS default is roughly two-thirds to three-quarters of your RAM. 


#### Set a custom fence

Take the gigabytes you want to give the GPU and multiply by 1024.

Example:

    24 GB * 1024 = 24576 MB.

Set it with `sudo`.

```sh
sudo sysctl iogpu.wired_limit_mb=24576
```


#### Suggested settings

| Your RAM | macOS default | Safe pick       | Aggressive       | Leave free |
| -------- | ------------- | --------------- | ---------------- | ---------- |
| 8 GB     | ~5.3 GB       | leave default   | 6144 (6 GB)      | 2 GB+      |
| 16 GB    | ~11.8 GB      | 12288 (12 GB)   | 14336 (14 GB)    | 2–4 GB     |
| 24 GB    | ~16 GB        | 18432 (18 GB)   | 20480 (20 GB)    | 4–6 GB     |
| 32 GB    | ~21 GB        | 24576 (24 GB)   | 28672 (28 GB)    | 4–8 GB     |
| 48 GB    | ~36 GB        | 40960 (40 GB)   | 45056 (44 GB)    | 4–8 GB     |
| 64 GB    | ~48 GB        | 57344 (56 GB)   | 61440 (60 GB)    | 4–8 GB     |
| 128 GB   | ~96 GB        | 114688 (112 GB) | 122880 (120 GB)  | 8–16 GB    |


#### Suggested models by size

| Your RAM  | Models                                   | Notes                             |
| --------- | ---------------------------------------- | --------------------------------- |
| 16 GB     | Llama 3.1 8B                             | &nbsp;                            |
| &nbsp;    | Qwen 3.5 9B                              | &nbsp;                            |
| &nbsp;    | Gemma 4 12B                              | &nbsp;                            |
| &nbsp;    | Phi-4 14B                                | &nbsp;                            |
| &nbsp;    | gpt-oss:20b                              | fits only after the bump + short context.<br/>Honest ceiling: 8–14B. |
| 24 GB     | gpt-oss:20b                              | comfortable now                   |
| &nbsp;    | Gemma 4 26B-A4B                          | &nbsp;                            |
| &nbsp;    | Qwen 3.6–27B                             | &nbsp;                            |
| 32 GB     | Qwen 3.5/3.6–35B-A3B                     | MoE, fast                         |
| &nbsp;    | Gemma 4 31B                              | &nbsp;                            |
| &nbsp;    | Qwen2.5-Coder 32B                        | &nbsp;                            |
| 48 GB     | 35B-A3B @ Q8, 32B distills + big context | new-mini ceiling                  |
| 64 GB     | Llama 3.3 70B                            | ~3–5 tok/s. older minis / Studio  |
| 128 GB    | gpt-oss-120B, 70B @ Q8                   | Mac Studio                        |


#### Watch memory pressure

__Activity Monitor__ → __Memory__ → __Memory Pressure__ graph at bottom

| Color  | What it means                                    |
| ------ | ------------------------------------------------ |
| Green  | You’re fine                                      |
| Green  | You’re fine                                      |
| Yellow | You’re pushing it                                |
| Red    | Back off. Lower the fence or run a smaller model |


### With oMLX

From the README: [CLI Configuration](https://github.com/jundot/omlx/blob/main/README.md#cli-configuration)

```sh
# Start with default settings (memory guard tier = balanced, manage via admin UI)
omlx serve --model-dir ~/models

# Choose a memory guard tier at startup
omlx serve --model-dir ~/models --memory-guard safe

# Set a custom memory guard ceiling in GB
omlx serve --model-dir ~/models --memory-guard-gb 48

# Enable SSD cache for KV blocks
omlx serve --model-dir ~/models --paged-ssd-cache-dir ~/.omlx/cache

# Set in-memory hot cache size
omlx serve --model-dir ~/models --hot-cache-max-size 20%

# Adjust max concurrent requests (default: 8)
omlx serve --model-dir ~/models --max-concurrent-requests 16

# With MCP tools
omlx serve --model-dir ~/models --mcp-config mcp.json

# HuggingFace mirror endpoint (for restricted regions)
omlx serve --model-dir ~/models --hf-endpoint https://hf-mirror.com

# API key authentication
# Localhost-only: skip verification via admin panel global settings
omlx serve --model-dir ~/models --api-key your-secret-key
```


## oMLX dashboard

The oMLX dashboard is the control surface.

* See available models
* Load or unload a model
* Adjust generation settings
* Check server state
* Control how the local model is exposed to other applications

If you haven't changed the port, the dashboard is availabe at this location:

    [Admin Dashboard](http://localhost:8000/admin)


## Testing oMLX

Test oMLX in layers

1. Confirm that the oMLX server is running
1. Confirm that the model appears in the model list
1. Load the model
1. Test [direct chat](http://localhost:8000/admin/chat) or a [direct API](http://localhost:8000/v1) request
1. Connect an external client like PI or open code

If direct oMLX chat works, then the model and server path are working.

If PI works but feels slower, then PI is adding some wrapper overhead.

If open code works but feels slower, then the agent prompt is likely larger.
This is normal for coding agents. A coding agent is sending more than your typed prompt.

It may also send:

* System instructions
* Tool definitions
* Permissions
* Project context
* Workflow rules

The model has to read all of that before it starts generating.
This input reading phase is called _Prefill_.


## Connect PI to oMLX

The main settings are:

* Provider Name
* Base URL
* Model Name: this should match the model name exposed by oMLX.
* Local API key: the API key created inside oMLX for the local server.

Once those are set, PI can send requests to the local oMLX server instead of a cloud model.

Open code follows the same idea:

* You define an OpenAI compatible provider
* point it to the oMLX base URL
* provide the local API key
* select the model name exposed by oMLX.

The difference is that open code is a fuller agentic coding environment.
It can carry more instructions and tool context. That can be useful,
but it also increases the amount of text the model has to process before responding.


## Testing and Triaging

1. Test [direct oMLX chat](http://localhost:8000/admin/chat) first.
   * Direct oMLX tells you the raw model and server behavior.
1. Test PI
   * PI tells you how a lighter coding client behaves.
1. Test open code
   * Open code tells you how a fuller agent workflow behaves.

The layered flow is simple:

* oMLX owns the model process.
* oMLX exposes the local API endpoint.
* Pi or open code sends the request.
* The model runs locally through the MLX path.
* The response returns through the oMLX server.

MLX gives Apple silicon a native model execution path.
oMLX gives that path a local server and dashboard.

Pi and open code give you different client experiences on top of the same local endpoint.
For a practical setup, keep the process simple.

1. Install oMLX
1. Start the local server
1. Load an MLX model
1. Test direct chat
1. Then connect PI
1. Then connect open code
1. Compare the response time at each layer

If oMLX is fast but open code is slower, inspect the agent prompt and context size.
If oMLX itself is slow, inspect the model type, backend path, context window, token limits, and server settings.

Do not debug everything at once:

1. Validate the server
1. Validate the model
1. Validate the client
1. Tune the workflow

The stack is clear:

1. MLX is the runtime path
1. oMLX is the local server
1. PI is the lighter coding client
1. Open Code is the heavier agentic coding client


## Resources

* [oMLX README.md](https://github.com/jundot/omlx/blob/main/README.md)
* [Everything You Need to Know About MLX and oMLX for Local AI on Mac](https://www.youtube.com/watch?v=680jAB6MW88)
* [Medium: Your Mac Mini Is Hiding RAM — Here’s the One Terminal Command to UNLOCK It](https://medium.com/macoclock/your-mac-mini-is-hiding-ram-heres-the-one-terminal-command-to-unlock-it-f7a5cecfee07)


## Appendices

### URLs

This table assumes the port has not been changed.

| URL                   | Link                                                                 |
| --------------------- | -------------------------------------------------------------------- |
| OpenAI-compatible API | [http://localhost:8000/v1](http://localhost:8000/v1)                 |
| Admin Dashboard       | [http://localhost:8000/admin](http://localhost:8000/admin)           |
| Built-in chat UI      | [http://localhost:8000/admin/chat](http://localhost:8000/admin/chat) |


### File locations

#### Config file

After the first time starting `omlx`, a default config file will be written.

```sh
bat ~/.omlx/settings.json
```


#### Models directory

```
tree ~/.omlx/models
```


### Logs

Logs are written to two locations.

| Log file    | Contents                   |                                     |
| ----------- | -------------------------- | ----------------------------------- |
| Service log | `STDOUT` and `STDERR`      | `$(brew --prefix)/var/log/omlx.log` |
| Server log: | Structured application log | `~/.omlx/logs/server.log`           |


## URLs

This table assumes the port has not been changed.

| URL                   | Link                                                                 |
| --------------------- | -------------------------------------------------------------------- |
| OpenAI-compatible API | [http://localhost:8000/v1](http://localhost:8000/v1)                 |
| Admin Dashboard       | [http://localhost:8000/admin](http://localhost:8000/admin)           |
| Built-in chat UI      | [http://localhost:8000/admin/chat](http://localhost:8000/admin/chat) |


### Environment variables

From `omlx/settings.py`:

```text
OMLX_HOST
OMLX_PORT
OMLX_LOG_LEVEL
OMLX_PRESERVE_MID_SYSTEM_CACHE
OMLX_MODEL_DIR
OMLX_MAX_CONCURRENT_REQUESTS
OMLX_EMBEDDING_BATCH_SIZE
OMLX_CACHE_ENABLED
OMLX_SSD_CACHE_DIR
OMLX_SSD_CACHE_MAX_SIZE
OMLX_HOT_CACHE_ONLY
OMLX_HOT_CACHE_WRITE_THROUGH
OMLX_GDN_SNAPSHOT_STORAGE
OMLX_GDN_SSD_SPLIT_ENABLED
OMLX_GDN_SSD_PENDING_MAX_SIZE
OMLX_GDN_SIDECAR_STATE_DTYPE
OMLX_INITIAL_CACHE_BLOCKS
OMLX_API_KEY
OMLX_MCP_CONFIG
OMLX_HF_ENDPOINT
OMLX_HF_CACHE_ENABLED
OMLX_MS_ENDPOINT
OMLX_HTTP_PROXY
OMLX_HTTPS_PROXY
OMLX_NO_PROXY
OMLX_CA_BUNDLE
OMLX_LOG_DIR
OMLX_LOG_RETENTION_DAYS
OMLX_MARKITDOWN_ENABLED
OMLX_MARKITDOWN_EXPOSE_MODEL
OMLX_MARKITDOWN_PDF_PROCESSING_ENGINE
HF_HUB_CACHE
HF_HOME
```


### Persisting macOS memory fence settings between reboots

#### Create a launch daemon config

Create the launch daemon plist file.

```sh
cat <<-'EOLAUNCH' > /Library/LaunchDaemons/com.local.iogpu-wired-limit.plist:
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key><string>com.local.iogpu-wired-limit</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/sbin/sysctl</string>
        <string>-w</string>
        <string>iogpu.wired_limit_mb=14336</string>
    </array>
    <key>RunAtLoad</key><true/>
</dict>
</plist>
EOLAUNCH
```

Set the correct permissions

```sh
sudo chown root:wheel /Library/LaunchDaemons/com.local.iogpu-wired-limit.plist
sudo chmod 644 /Library/LaunchDaemons/com.local.iogpu-wired-limit.plist
sudo launchctl bootstrap system /Library/LaunchDaemons/com.local.iogpu-wired-limit.plist
````


#### Remove a launch daemon config

```sh
sudo launchctl bootout system /Library/LaunchDaemons/com.local.iogpu-wired-limit.plist
sudo rm /Library/LaunchDaemons/com.local.iogpu-wired-limit.plist
```
