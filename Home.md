# Welcome to the BnuuyBotApp wiki! 🐰💕✨

This project is an AI virtual assistant chatbot that uses speech recognition, text-to-speech, and voice activation detection to have a conversation with you. It is locally hosted and uses an open source LLM using `LM Studio`, `faster-whisper` for speech-to-text, and `openai-edge-tts` for text-to-speech and `Flask` for the web interface in a browser.

The project was a way for me to get back into learning coding again by learning how to use Python and studying the general functions and usage of LLMs within NLP. The project has slowly become a hybrid study on the use and understanding of the English language just as much as it is the study of LLMs.

I will update this welcome home page with latest updates and patch notes, as well as current and future planned features, as well as other things as the project grows.

## Current App Features 🎉✨

+ **Speech to Speech:** Open mic using VAD to allow for STT and TTS to talk with the virtual assistant.
+ **STT:** STT uses `faster-whisper` and a little code to make a VAD system so that the mic is always listening for input. A total hands free experience. The mic/transcriptions can be stopped and started with a button.
+ **TTS:** TTS using `openai-edge-tts` so that the chatbot responds in voice too.

+ **Chat History:** Chat history is appended to a variable so that the AI has all the relevant context needed for the current conversation.
+ **Chat Logs:** Chat logs are exported as a json file, for debugging and training purposes.

+ **Web UI:** Local webpage as UI, allowing a chat box for easy visual display of the chat.
+ **Buttons in UI:** Start/Stop Listening (transcription), Start/Stop Timer (for auto self prompting), Clear History (in UI only) and End Chat to close the app.
+ **Set User ID:** Can manually change and set the user id
+ **Chatbox:** Names and time stamps are visible in chat bubbles, and a button to scroll to bottom if you scrolled up.

+ **Self Prompting:** A small timer that rolls a random number between 5s-30s so that the virtual assistant can continue the conversation on its own, to minimize extended silence and also to carry the conversation more "naturally".

+ **User Profile Manager:** Saves a json for the user id, allowing the app to save relevant information (based on some keywords I picked).
Some user info could be preferences (likes/dislikes), important dates, hobbies, foods, activities, skills, etc. Just general ways for the assistant to better interact with the user.
+ **Preferences Module:** For extracting if there are mentions of user preferences in an input transcription. 

+ **Memory Manager:** A module to handle the creation, organization, adding, removing and searching of things that are deemed relevant for the conversation or use profile. Will also be used in the future to organize previous conversations, make summarizations of chat logs (so that they aren't way too long) and storage of other data relevant to the assistant's tasks/features.
+ **Memory Storage:** A module to handle storage of larger memories and context, in the long term, via vector embeddings in json files. (Will be further developed in the future.)

## [Version 0.4.4 Patch Notes 📝 (April 26, 2023): Browser UI Update!](https://github.com/LumiBunny/BnuuyBotApp/wiki/1.-Patch-Notes):
Overhauled the browser UI to make it more visually pleasing and user friendly.

+ Buttons
+ Chat Window Improvements
+ Text Input Improvements
+ User Profile Management
+ Style Improvements
+ Bug Fixes

**[📝Click here to read the full patch notes.](https://github.com/LumiBunny/BnuuyBotApp/wiki/1.-Patch-Notes)**

## Getting Started 🌟

Follow these steps to get BunnyBot up and running.

1. **Install Prerequisites:**
   * Install [Python 3.10+](https://apps.microsoft.com/detail/9pjpw5ldxlz5?hl=en-US&gl=US), [LM Studio](https://lmstudio.ai), and [Docker](https://docs.docker.com/desktop/setup/install/windows-install).
   * Set up a local server in LM Studio and load an LLM of your choice.
   * Run the [**Docker quick start setup**](https://github.com/travisvn/openai-edge-tts?tab=readme-ov-file#%EF%B8%8F-quick-start]) for TTS functionality.
2. **Clone the Repository:**
   * `git clone https://github.com/LumiBunny/BnuuyBotApp.git`
3. **Install Python Dependencies:**
   * `pip install -r requirements.txt`
4. Run the Application:
   * `python main.py`

### My Working Setup:
As this is an app in early development, I have not used or tested it on any other hardware. Here is my current PC configuration:

[_**📝 See my full PC configuration, including drivers and software, on the Wiki for more details.**_](https://github.com/LumiBunny/BnuuyBotApp/wiki/2.-Getting-Started#my-working-setup)

### Future Features 🚀

There are many features I plan to add to this app in the future, with no specific timeline in mind. There are many things to learn, and the order in which features are developed and released is not set in stone, nor will any features be guaranteed to be added, released, or kept in the future.

Some of the features I plan to add include:

+ **Voice Activated Commands**: The ability to use voice commands to control the app, such as commands and phrases to get the chatbot to listen, similar to how you might use a voice assistant on your phone or how you would address someone in person to get their attention.
+ **Sentiment Analysis**: The ability to analyze the sentiment of the conversation and provide feedback to the user, such as whether the conversation is positive, negative, or neutral. I want to implement it in two ways, one would be where the chatbot might "grade" the users sentiment, and react accordingly. The other would be where sentiment analysis could be used to "grade" the chatbot's sentiment and I can use that for if and when I try to make an animated character/image for it. Example, if the chatbot is acting happy I can have it smile as a visual queue, obtained via the sentiment analysis.
+ **Memory Module for Long Term Memory**: AI chatbots and LLMs don't store chats or "remember" things outside of the context window. Close the chat and it's gone forever. I would like to implement something where if it is important and relevant information, the AI would be able to store it (likely in a vector store using SQL) and retrieve it when needed. This would be useful for things like reminders, notes, or anything that might be important to the user. Could also be used for preferences, likes and dislikes, important dates, things the AI thinks it should note down and remember about the user and generalized chat summaries, to help it condense and contextualize past conversations.
+ **Functions**: Practical functions that can be used via voice controls such as asing it to remember/memorize something (add to Memory), ask if it remembers something (Memory search), delete/update/change a memory, set reminders/timers, write notes, and whatever else might be useful to the user.

These are just a few ideas. Everything is up in the air for now.
