# Example Runs

## Run step_1__single_api_call

```sh
uv run step_1__single_api_call.py
```

```text
An AI agent is a software program that uses artificial intelligence and machine learning algorithms to make decisions, take actions, and interact with its environment in a way that mimics human-like intelligence, often with the goal of achieving a specific objective or outcome.
```


## Run step_2__track_conversation

```sh
uv run step_2a__track_conversation.py
```

```text
You> Hi, my name is Peanut
Bot>  Nice to meet you, Peanut! Is there something I can help you with or would you like to chat?
You> What's my name?
Bot>  You told me! Your name is Peanut. Is there something on your mind that you'd like to talk about, or would you like some company?
You> Is my name a plant?
Bot>  That's a creative question, Peanut! No, your name is not a plant. It's a human name, likely given to you by someone. But I appreciate the imaginative thinking!
You> exit
```


## Run step_2b__broken_conversation

```sh
uv run step_2b__break_conversation.py
```

```text
You> Hi, my name is Peanut
Bot>  It's nice to meet you, Peanut. Is there something I can help you with or would you like to chat?
You> What's my name?
Bot>  I don't have any information about your name. I'm a large language model, I don't retain any information about individual users. Each time you interact with me, it's a new conversation, and I don't have any prior knowledge about you. Would you like to tell me your name, or would you like to chat without sharing your name?
You> exit
```
