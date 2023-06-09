# Risu Advanced Docs
This page is about advanced features with RisuAI. for basics, see [Quick-Start](https://github.com/kwaroran/RisuAI/wiki/RisuAI-Quick-Start)


# SupaMemory
> Additional Program Required ❌
>
> AI Model Required ✔️
> 
> Non-Chat AI Model API key Needed ❌

## What is SupaMemory?
SupaMemory is a long-term memory system which almost makes infinite memory.
Unlike other long-term memory solutions in other frontends, SupaMemory achieves long-term memory byjust simply automaticly request summarize to an AI when token is full, and re-summarizes the summarizations when if its needed.

This solution makes response more reference past chats then other solutions, and works without additional programs.

## How do I able it
First, go to the App's settings > other bots and set SupaMemory Model to one of the models.

If the setting is not Auxiliary Model, you have to provide an API key. usely OpenAI key is required. you can put a same key in chat bot settings.

You can also see the SuperMemory Prompt in the settings too. SuperMemory Prompt decides what prompt should be sent to summarize. if you leave it blank, it will use the default prompt. leaving blank is recommended.

After it is all setup, you can able it in the setting of a character.

# TTS
> Additional Program Required ❓
>
> AI Model Required ❌
> 
> Non-Chat AI Model API key Needed ❓

## What is TTS in RisuAI?

TTS (Text to speech) makes character's response to a speech. you can config at the character screen, and set it per-character. As of 1.24.2 version, currently three providers ElevenLabs, Web Speech and VOICEVOX. the config is different for each provider.

### Configuring Web Speech
> Additional Program Required ❌
>
> AI Model Required ❌
> 
> Non-Chat AI Model API key Needed ❌

Web Speech is the eaziest, free TTS

To configure Web Speech, just go to the character's TTS menu, and select provider and speech.
keep in mind, Web Speech's speech varies from browser to browser.


### Configuring ElevenLabs
> Additional Program Required ❌
>
> AI Model Required ❌
> 
> Non-Chat AI Model API key Needed ✔️

ElevenLabs is high-quality paid TTS service.

Before configuring in character, you must provide an api key.
1. get a api key in [elevenlabs website](https://beta.elevenlabs.io/)
1. Go to the App's settings > Other bots > ElevenLabs API key and put it.

Then you can go to the character's TTS screen and select the provider to ElevenLabs. and set the Speech.

### Configuring VOICEVOX
> Additional Program Required ✔️
>
> AI Model Required ❌
> 
> Non-Chat AI Model API key Needed ❌

VOICEVOX is high-quality japanese TTS program.

Before configuring in character, you must provide an url.
1. get a url in [Colab](https://colab.research.google.com/drive/1tyeXJSklNfjW-aZJAib1JfgOMFarAwze) or copy the workspace and run and get url
1. Go to the App's settings > Other bots > VOICEVOX URL and put it.

Then you can go to the character's TTS screen and select the provider to VOICEVOX. and set the Speech.

# Lorebook
# Regex Script
# Translator
# Additional Assets
# Additional Character Screen
# Background Embedding