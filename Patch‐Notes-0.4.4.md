## Version 0.4.4 Notes 📝 (April 26, 2023): Browser UI Update!
Overhauled the browser UI to make it more visually pleasing and user friendly.

+ [Buttons](#buttons) Buttons
+ [Chat Window](#chat_window) Chat Window Improvements
+ [Text Input](#text_input) Text Input Improvements
+ [User Profile Management](#user_profile_management) User Profile Management
+ [Style Improvements](#style_improvements) Style Improvements
+ [Bug Fixes](#bug_fixes) Bug Fixes

### <a name="buttons"></a>Buttons! 🔘
Updated the buttons to be more visually pleasing and user friendly. The Listening (mic) and self-prompting (timer) buttons now change colour to indicate if that feature is on or off, and the status of these features are clearly visible to the user just above the buttons.

### <a name="chat_window"></a>Chat Window Improvements! 💬
The chat window now has a scrollbar to make it easier to read the conversation, and the chat bubbles are now a bit larger and more visually pleasing. A scroll to bottom button has been added to the chat window to make it easier to return to the current position in the conversation. The chat window now scales with the size of the text input.

### <a name="text_input"></a>Text Input Improvements! ⌨️
Added a text input feature to allow for typing messages to the AI, which will continue to use TTS to reply to the user. Text input now scales with the size of the written message for easier readability, and a scrollbar was added in case it gets too long. Send button sends the text message directly to the AI in the same way as voice input, in the same queue. Both text input and STT can be used at the same time.

### <a name="user_profile_management"></a>User Profile Management! 👥
Manually input and switch the user profile, allowing for the AI to be more personal in conversation as well as "remember" things relevant to each different user.

### <a name="style_improvements"></a>Style Improvements! 🎨
Updated the style of the UI to be more visually pleasing and user friendly with the help of updates to the html, css and javascript files. Added AJAX for better seamless functionality. More UI improvements to come in the future, such as dark/light mode and possibly other themes and buttons as needed.
### <a name="bug_fixes"></a>Bug Fixes! 🐛
+ Fixed a bug where the chat window would not allow scrolling while chat was open.
+ Fixed a bug where ending chat would redirect to a blank html page with only the "chat ended" status.
+ Fixed a bug where AI messages would sometimes duplicate or attempt to do live text response streaming at the same time as a final AI message.
+ Fixed a bug where the chat window would flash white and refresh too often when a new message was added to the chat window.
+ Other minor updates.