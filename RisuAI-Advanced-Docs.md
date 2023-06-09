# Risu Advanced Docs
This page is about advanced features with RisuAI. for basics, see [Quick-Start](https://github.com/kwaroran/RisuAI/wiki/RisuAI-Quick-Start)


# SupaMemory
> Additional Program Required ❌

> AI Model Required ✔️

## What is SupaMemory?
SupaMemory is a long-term memory system which almost makes infinite memory.
Unlike other long-term memory solutions in other frontends, SupaMemory achieves long-term memory byjust simply automaticly request summarize to an AI when token is full, and re-summarizes the summarizations when if its needed.

This solution makes response more reference past chats then other solutions, and works without additional programs.

## How do I able it
First, go to the app's settings > other bots and set SupaMemory Model to one of the models.

If the setting is not Auxiliary Model, you have to provide an API key. usely OpenAI key is required. you can put a same key in chat bot settings.

You can also see the SuperMemory Prompt in the settings too. SuperMemory Prompt decides what prompt should be sent to summarize. if you leave it blank, it will use the default prompt. leaving blank is recommended.

After it is all setup, you can able it in the setting of a character.

# TTS
## What is TTS in RisuAI?

TTS (Text to speech) makes character's response to a speech. you can config at the character screen, and set it per-character. As of 1.24.2 version, currently three providers ElevenLabs, Web Speech and VOICEVOX

