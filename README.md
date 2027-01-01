<p align="center"><img src="icon.png" width="128" alt="Mimir"></p>

<h1 align="center">Mimir</h1>
<p align="center">Press a key, ask your assistant out loud and hear the answer.</p>

Mimir is for the quick question you don't want to open an app for, like what an item does while you're in a game. Ask out
loud, listen, and get back to what you were doing.

Mimir used to be called Aside. If you have Aside, its next update turns it into Mimir and keeps your settings, sign-ins
and recent chats.

## How it works

One key does everything. It starts as F9, and you can change it to almost any key, a combination, or a middle or side
mouse button. Left and right Ctrl, Shift, Alt and Win count as different keys, and a right one works by itself.
If you choose Right Ctrl alone, you can keep Shift or Left Ctrl held while you press it. The same works with the sides reversed.
When one Ctrl key is your talk shortcut, Mimir uses keyboard events to catch quick taps and holds without polling.
It checks the background listener when you leave Settings or close the quick panel, and restarts it if the listener exits.
In full-screen and borderless games, you can also start moving with WASD, the arrow keys or Space while holding your Ctrl talk key.
With a modifier as your talk key, release it to confirm Send or End chat. Shortcuts such as Ctrl+C still work.

- **Press F9, ask, and stop talking.** “Starting mic” means Windows is still opening the input. Speak when the waveform appears.
  Press Stop to cancel a slow start. Your question sends by itself, or press F9 again to send right away. To hold the key
  while you talk, choose **Everyday → Talk mode → Hold to talk**. With automatic sending on, Mimir can recognize a short, complete
  question during a pause and send after 0.6 seconds of quiet. If you hesitate, it waits the usual 0.9 seconds.
- **Say "Hey Mimir"** with wake listening enabled. Turn it on from **Everyday**, then say the phrase and your question
  together or wait for the sound. Wake listening is off by default. The key always works.
- The answer is read out loud as it's written, and a small card shows the text. You can turn either one off.
- **Check a source.** When a web answer includes useful references, select the source count on the card to see
  up to two page titles and their domains. Select a title to open it in your browser. Mimir skips web addresses
  when speaking. Opening the source list doesn't load the pages.
- Answers are just the answer, usually a few words. Say "explain" when you want more.
- **Follow up within a minute.** After the card fades, ask again by key, wake phrase or quick panel to continue the same conversation.
  The card says “Follow-up” when you continue. Each answer starts a new minute. This does not keep the microphone
  open. Closing the card yourself ends the chat.
- **Correct a misheard question.** Say or type “No, I meant Fallout 76” in the same conversation. Mimir uses your original
  question and the corrected detail. After a chat ends, ask the full question again.
- **Interrupt an answer.** In Tap to talk, tap F9 to stop a reply and keep the text. Hold through the reply to start a
  conversation immediately after the half-second hold. In Hold to talk, start your next question by holding F9 as usual.
  You can also type in the quick panel and press Enter before the answer finishes.
- **Hold F9 for half a second to talk back and forth.** Mimir listens again after each answer, so you don't press anything between
  questions. Press F9 to end it, or say "that's all". It also ends after 30 seconds without a word. In **Hold to talk** mode,
  press the key twice quickly instead.
- The card shows only the newest question and answer, and closes 15 seconds after the answer ends. Resting your mouse on it
  holds it open. You can pick 5 to 60 seconds, or keep it open until you close it.
- Drag the card to any spot on any screen, make its text smaller or larger, and make it see-through. Scroll up to
  read earlier lines while the answer arrives. Scroll back to the bottom to follow along again.
- **Pin it.** Ask for "a list of materials for a Gauss minigun and pin it to my screen", or say "pin it" after an answer. Pins stay
  on your screen, even after a restart. Up to two fit, and a third one replaces the oldest. Say "unpin the materials", "unpin
  everything", or unpin from the quick panel. While the quick panel is open, drag a pinned list anywhere on any screen. Select its title in the panel to check off items or adjust width and opacity.
- Pick a connected assistant on **Everyday** or in the quick panel. Set Claude and ChatGPT models in **Settings → Answers & search → Advanced**.
  Choose Gemini, Grok, Meta AI and local models under **Settings → Manage accounts**.
- Ask “Who’s in TWICE?” and follow up with “Show me photos of them.” Enable **Pictures** in **Settings → Answers & search** to see up to 12 labeled photos. Scroll to see more. Try “Paste those here” to ask again.
- Ask “What does The Fixer look like in Fallout 76?” for a real item image. Name the game if Mimir doesn’t already know it. Pictures depend on the public pages available. Open Sources for linked profiles and item pages.
- **Recent** keeps your last 10 chats so you can read them again. Keep up to 50, or none.
- Shift+F9 opens the quick panel, an optional small overlay for typing a question or changing a setting. Games need to run in
  windowed or borderless mode.

## Memories

Say **“Remember that Eviction Notice is worth doing.”** Mimir adds your words to **Quick notes** on this PC and
confirms the save. You can also type these commands into the quick panel. To keep the text of the answer you just
heard, say **“Remember this.”**

| Say or type | What Mimir does |
| --- | --- |
| “Add Eviction Notice to my Fallout 76 events list” | Creates the list if needed and adds one line. |
| “Add Radiation Rumble to that list” | Adds to the list you just used. Follow up within a minute. |
| “Should I do Eviction Notice?” | Quotes a matching note. With no match, the question can go to your assistant. |
| “Is Eviction Notice on my list?” | Checks only your saved notes, even if nothing matches. |
| “What about Tea Time?” | Checks the same list for another item. |
| “Read my Fallout 76 events list” | Reads and shows the list. Open Memories for the rest of a long note. |
| “Pin my Fallout 76 events list” | Keeps a separate copy visible over your game. |
| “Open my notes” | Opens the notebook in Mimir. |

Choose the **notebook** beside Recent or press **Ctrl+K** and search for **Memories**. You can search titles
and text, add a line, or choose **Edit** to rename, change or delete a note. Use one line per item when making
a list. Include words like “always join” or “skip” to hear your reason when you ask about the event.

If several notes match, repeat your question with the full list name. A pin is a snapshot, so edits and deletions
leave the pinned copy alone. Unpin it separately in the quick panel. Pins fit a 60-character title and up to
20 lines of 160 characters each.

## Find something on your screen

To check the overlay first, move the pointer onto your game. Say **“Test the ring”** or type it in the quick panel.
Look for a gold ring around the pointer for five seconds. This check takes no screenshot and sends nothing to an assistant.
The typed command works while signed out. If you don't see a ring, try borderless or windowed mode.

Keep the app or game in focus and say “Circle the workbench” or “Locate the vendor on my screen.”
That request gives Mimir permission to send **one still of the entire active display** to your selected assistant,
even with **General screen questions** off. Say “without a screenshot” to skip sharing.
For smaller targets, name the part of the screen, as in “Find the marker on my minimap” or “Circle the selected item on my Pip-Boy.”
Mimir remembers the window and display from the start of your question. If either changes before the still is ready, ask again with the target in front.

If the assistant spots the target, a gold ring marks it for five seconds. You can click through the ring.
Keep the view steady while you wait. The ring won't follow a moving target, and switching apps or moving
the window clears it. In games, use windowed or borderless mode.

Open **Screen & games** from **Everyday**. Turn on **General screen questions** for broader questions like “What am I looking at?” or “What is this?”
Try “Take a picture of my screen and read the question.” Mimir sends a fresh view with your question, even if **Pictures** and **Search the web** are off.
For a multiple-choice question, ask which choice is correct. If the text is too small, zoom in and say **“Look now.”**

With **General screen questions** on, “Look again” works within a minute of a direct screen answer in the same conversation.
Each request shares one new still of the same display with the same window in front. After asking for a ring, you can move the map
and say “Look now” to check the same target. If you switch windows or displays, name the target in a new screen request.

## Read a picture from the web

In **Settings → Answers & search**, turn on **Pictures** and **Search the web**. When a search depends on a visual detail,
a cloud model that supports pictures can inspect a public image from the results. Mimir can also look for a labeled illustration
in a guide the assistant cites. These lookups don't capture your screen.

- Ask “Find a Fallout 76 map online and circle Vault 76.” If the assistant can locate it, the gold ring appears on the map in the answer card.
- After a photo appears, ask “Read the first picture” or “What does the sign in that photo say?” in the same conversation.
- With a map on the card, “Circle Vault 76” refers to the map. Say “on my screen” to point to the live display instead.
- In the quick panel, paste a direct public HTTPS image link with a request like “Translate this image.” Use a JPG, PNG, WebP or GIF link without a query string or a sign-in. Choose an image up to 4 MB and 12 megapixels, with neither side over 7,680 pixels.

## Draw over your screen

Move your pointer to the display you want to annotate and press **Shift+F2**. Your desktop stays live. Drawing works without a microphone, screenshot or assistant. In games, use windowed or borderless mode.

- Drag the grip to move the toolbar. Choose a tool or press **1–6** for pen, arrow, circle, rectangle, highlighter or eraser. Pick a color and line width.
- Hold **Shift** as you draw for straight pen and highlighter strokes, snapped arrows, perfect circles and squares. **Ctrl+Z** undoes a change, including Clear. **Ctrl+Shift+Z** redoes it.
- Choose **Done** or press the shortcut again to leave the marks visible and use the app underneath. Press the same shortcut on that display to edit them again.
- While drawing, **Esc** or **Close** removes that display’s drawings and closes its toolbar. Nothing is saved when you quit Mimir.

To change the shortcut, open **Everyday → Draw on screen**. If Shift+F2 already belongs to Talk or the quick panel, it stays assigned there. Choose a different drawing key.

## Things you can say

Press the key and say one of these commands.

| Say | What happens |
| --- | --- |
| "Say that again" | Reads the last answer again |
| "Slower" or "faster" | Changes how fast it talks and reads the answer again |
| "Shorter" or "make that shorter" | Condenses the current answer into one sentence |
| "Try again" | Retries a recent plain-text question with the same assistant. After a failure you have one minute. Ask again explicitly for a screen or picture. |
| "Open my microphone settings" | Opens the microphone picker. You can also say “Open voice settings” or “Take me to the talk shortcut.” |
| "Ask ChatGPT instead" | Asks ChatGPT your last question. For a screen location, switch assistants and ask again. |
| "Switch to Gemini" or "Use Muse Spark" | Sets a connected assistant as your default |
| "Ask Grok instead" | Asks Grok the last question once |
| "Use the local model" | Switches to your chosen model on this PC |
| "Open Gemini settings" | Opens its connection in Mimir |
| "Pin it" or "unpin it" | Keeps the answer on your screen, or takes it off |
| "Set a timer for 10 minutes" | Plays a sound and shows the card when it's up |
| "Remind me to check the oven in 10 minutes" | The same, with your reminder on the card |
| "How much time is left?" | Tells you what your timers have left |
| "Cancel the timer" | Ends it. The quick panel has a button for that too |
| "Never mind" | Closes the card |

Timers run up to 24 hours, 10 at most. They are only in memory, so closing Mimir ends them.

## The window

**Everyday** puts your talk, quick panel and drawing shortcuts next to your assistant, voice and answer controls.
Turn **Start with Windows** on or off at the bottom. **Memories**, **Recent** and **Help** are in the title bar.

Press **Ctrl+K** in the Mimir window or use **Find a setting** to search by name. Choose a result to open the right group, including any hidden
**Advanced** options. You can also browse the six groups under **Settings**.

| Group | Main controls | Advanced |
| --- | --- | --- |
| Shortcuts | Talk mode, keys, automatic sending, wake listening | Custom wake phrase, interruptions, sounds |
| Voice & microphone | Voice, microphone, speakers, speed, volume | Assistant voices, pronunciation, noise reduction, speech recognition |
| Answers & search | Assistant, accounts, answer length, web search, pictures | Models, retries, tone, About you |
| Answer card | Display, position, text size, opacity, time on screen | Live words, reading time, pins, timers |
| Screen & games | General screen questions, game detection, hints, spoilers | In-game screen questions, game memory, profiles |
| App & privacy | Startup, recent chats, theme, low memory mode, updates | Backups, file edits, speech files, memory timeout, first-time setup |

The Card page shows a preview that matches your display and leaves room for the taskbar. Click a spot or drag the card
to move it. Use the arrow keys to adjust its position, or hold Shift to move one pixel at a time. The larger sample below
shows the actual text size. Choose "Move it on my screen" to drag the card across displays.

The bottom of the window shows what Mimir is doing. Select Stop during transcription to cancel a question.
When Follow up appears, your next question will continue the conversation. The quick panel has the same controls.
If timers push your lists out of view, select the pin count to jump to them.

The question mark at the top opens Help with things you can say, fixes for common problems, patch notes and a short tour.
"Test Mimir" in Help checks your account, speech files, microphone, voice and key one by one. What you say there isn't sent or saved.
If the talk key stops responding, use **Help → Test Mimir → Key** to try a few taps without opening the microphone.
The shortcut status describes the background listener. A ready listener still needs the keyboard to send the key you chose.
If the quick panel still opens, you can select **Talk** with the text box empty to start listening without the talk key.
The microphone test and the listening card show the same waveform. Peaks follow your voice and the line flattens when you pause.
If your selected microphone is missing, the card tells you when Mimir uses the Windows default. If your mic disconnects
mid-question, reconnect it and ask again. The microphone test checks the input you selected.
If Windows takes more than five seconds to open your microphone, try a different input in Mimir or reconnect the device.
Try several taps and holds in the key test, then pause for two seconds to see the results. The test reports canceled presses
and missing releases. While this page is visible you can compare CPU and memory readings, see how long opening the mic took
and check the time from sending to the first spoken answer. A search announcement doesn't count.
**Since launch** counts questions sent to an assistant. A retry through a second assistant counts once.
Canceled questions are separate from failures. After three text replies you can see the median time to first text for up to 31 recent replies.
After sleep, look here to see whether a reply has arrived since Windows woke up.
If a request stops, look for the stage that failed. These readings reset when Mimir quits and contain no questions, answers, recordings or screenshots.
Putting Windows to sleep ends the active conversation. When you wake the PC, Mimir reconnects its shortcuts and audio.
It only resumes waiting for the wake phrase if you enabled it.
Mimir checks for updates every hour. In Mimir, you choose when to install them. If you enable automatic updates in
FrozenKingdom, it can also update Mimir in the background. Windows briefly closes the running copy during installation.
Mimir then returns to the tray without opening Settings. If you quit Mimir before the update, it stays closed.

## Your accounts

Open **Settings → Manage accounts** or press **Ctrl+K** and type an assistant's name. Select a row to manage its connection.
Use **Talk to** to choose who answers. You can change that choice on Everyday and in the quick panel.
Use **Voice → Advanced** for a different voice per assistant and **Screen & games** for per-game choices.

### Gemini, Grok and Meta AI

1. Get a developer key from [Google AI Studio](https://aistudio.google.com/apikey), the [xAI console](https://console.x.ai/team/default/api-keys)
   or the [Meta Model API dashboard](https://dev.meta.ai/). Meta AI uses the Muse Spark family. Your provider controls access and API charges.
2. Paste the key into the matching assistant's field and choose **Find models**. Pick a chat model and select **Connect**.
3. Choose the assistant under **Talk to**. To change models, use **Find models** again, choose one and select **Save changes**.

Your provider can charge separately for API usage and web search. Model access, search and image support vary.
Mimir saves new keys in Windows Credential Manager. **Disconnect** removes the saved connection and its key from this PC.
To revoke a key with its provider, use the provider's own dashboard.

### Local

Start your model server on this PC, then choose **Local**. Mimir supports [Ollama](https://docs.ollama.com/) on port 11434,
[LM Studio](https://lmstudio.ai/docs/developer) on 1234 and [llama.cpp](https://github.com/ggml-org/llama.cpp/tree/master/tools/server) on 8080.
For another local server that supports `/v1/models` and streaming `/v1/chat/completions`, select **Other local server**
and enter its port (1024–65535). Use the Ollama preset for port 11434. If your server needs a token, enter it in the server token field.
Only the loopback address `127.0.0.1` is accepted. Verify which program owns the port before sending a key or a question.

Select **Find models**, choose an installed chat model, select **Connect** and set **Talk to** to **Local**.
If no models appear, check that the server is running and has a model ready. Mimir doesn't launch a server or install a model.
Screen questions need a model that accepts images. Local skips web search, public photo lookups and automatic retries to other assistants.
Mimir sends requests only to the selected server on this PC. Choose a server and model you trust to process requests locally.
Mimir filters out Ollama cloud models and checks the selected model again before sending a question.

### Claude and ChatGPT

These two use your existing sign-ins without an API key.
Mimir works through the command line apps from Anthropic (`claude`) and OpenAI (`codex`). It starts with the account they're
already signed in to on your PC, the same one T3 Code uses. Under Accounts you can log in with a different account that
only Mimir uses, log out, or go back to the PC's own sign-in. None of that changes your other apps. You log in on Anthropic's
or OpenAI's page in your browser, so Mimir never sees your password. Questions count toward the usage limits of your plan.

If you have neither app, press "Install Claude Code" or "Install Codex" during setup or under Accounts. Mimir downloads the installer
from Anthropic or OpenAI and runs it, and then you log in. Nothing is installed until you press the button.

## The voices

Open **Voice** and press play next to a name. You can hear all eight new voices before downloading a pack.
Choose a name, then download its pack when prompted. In **Voice → Advanced** you can set a different voice for each assistant.

| Pack | Voices | Download |
| --- | --- | --- |
| Kokoro | June, Ellis, Clara, Theo and Heart | 350 MB |
| Qwen 3 | Aiden, Serena and Ryan | 2.3 GB |

Kokoro starts faster. Qwen 3 uses more memory and CPU and needs an x64 processor with AVX2, FMA and F16C.
Both run locally. Mimir and Readout share the downloads on the same Windows account and keep separate settings.
Mimir keeps one voice pack in memory at a time. The first reply after switching packs may take a little longer.
Switching voices within the same pack avoids that wait. Both downloads stay on your PC.
These are the only voices in Mimir. June is the default, or Aiden if only Qwen 3 is installed.
Older voice choices switch to this default. Your game profiles and sign-ins stay in place.

If a voice says a name wrong, open **Voice → Advanced → Pronunciation** and write it the way it should sound.

With wake listening or **Low memory mode** on, the larger speech models unload after one idle minute. When both are off,
choose how long to keep the models in memory under **Settings → App & privacy → Advanced → Unload models after**.

## What's private and what isn't

- Your voice is turned into text on your PC. The recording never leaves it and is never saved.
- Mimir writes notes you ask it to remember to `%APPDATA%\app.aside.desktop\memories.json` as plain text.
  The notebook stays separate from Recent, temporary game memory and settings backups. Saving and looking up
  notes happen on this PC. Mimir does not add saved notes to assistant prompts. Clearing Recent leaves notes intact.
- If Windows blocks erasing Recent, Mimir tells you. Use **Retry erase** when the file is available again.
  If Mimir can't read existing settings, it leaves them and your history alone. Restore access and restart Mimir.
- "Hey Mimir" is off unless you turn it on. Then your microphone is on all the time, Windows shows it as in use, and Bluetooth
  headphones can sound worse. Your PC listens for those words by itself and keeps only the last few seconds, in memory. Nothing
  is sent unless you said them. When off, the wake detector stays unloaded. The separate interruption option opens the microphone during spoken answers. Use headphones to reduce echo.
- Your selected assistant receives the question, any active chat context, and instructions you write in **About you**.
  Cloud requests go to Anthropic, OpenAI, Google, xAI or Meta. Their data policies apply. Mimir requests no stored responses
  from Grok and Meta AI and manages follow-ups in memory. Your local server controls how it handles its requests.
- **Detect my game** sends the name of a full-screen game with your question. It doesn't look at other windows.
- Only your words can request a screenshot. Check what's visible on the whole display before asking. The card says
  “Looked at your screen” when Mimir shares it. A direct request to circle or locate something on screen shares one still
  even with **General screen questions** off. Mimir doesn't keep that still for comparisons.
- With **General screen questions**, **Detect my game** and **In-game screen questions** on,
  “Should I equip this?” can also send your screen. Mimir keeps the last game screenshot in memory for up to five minutes
  so you can say “Compare this to the last one.”
- With **Pictures** on, Mimir can send a subject to Wikipedia, Wikimedia Commons and Openverse or look up a group
  on KProfiles or an item on a game wiki or Wowhead. Those sites see the subject you requested.
- With **Pictures** and **Search the web** on, Mimir can load a cited guide or direct image link and send a public image
  to your assistant to answer a visual question. Mimir keeps images in memory and leaves them out of Recent.
  Turn off **Pictures** in **Settings → Answers & search** to stop image lookups.
- By default, Mimir keeps your last 10 chats on your PC as plain text. Open **Recent** to delete one, clear them all
  or stop keeping chats. Recordings and pictures are never saved.
- With Recent on, answers to repeat game questions and their sources stay in memory for up to six hours. They go when you close
  Mimir, delete or clear recent chats, or turn Recent off.
- What you pin is saved on your PC as plain text until you unpin it. Turning off Recent doesn't change that.
- Optional game memory includes up to four earlier exchanges with the same assistant in the same game window. It expires after 30 idle minutes.
- Only Claude and ChatGPT take part in Auto or automatic retries. A retry can share the question, game and instructions with both services.
- **Review file edits** is off by default. Turn it on in **Settings → App & privacy → Advanced**. Say "Have Opus", "Have Codex", "Have Gemini" or "Have the local model" followed by a task. Review the selected text file and task before sending
  them to the provider. Review the proposed edit before applying it. Jobs cannot run shell commands. Avoid sharing private files or secrets.
- Exported settings include your instructions and game profiles. They exclude connections, keys and chat history.
- Speech playback runs locally. Mimir no longer accesses keys saved for its former paid voices.

## Requirements

- Windows 10 or Windows 11, 64-bit, and a microphone.
- One assistant connection. Use Claude Code (about 330 MB), Codex (about 200 MB), a supported cloud API or your own local server.
- Internet access for initial speech downloads, cloud answers, web pictures and updates. Local answers can work offline with an installed model.
- The one-time listening download is about 488 MB for the most accurate model or 108 MB for the small English model.
  The small model also shows your words on the card as you speak. For spoken answers, download Kokoro or Qwen 3 once.
  "Hey Mimir" needs another 17 MB, only if you turn it on.

## Credits

Mimir speaks and listens with work other people share:

| What | By | License |
| --- | --- | --- |
| [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M) | hexgrad | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| [Qwen3-TTS](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice) | Qwen Team | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| [qwentts.cpp](https://github.com/ServeurpersoCom/qwentts.cpp) | Serveurperso | MIT |
| [Loqui English pronunciation](https://github.com/Awakened-Labs/loqui) | Awakened Labs | MIT |
| [Parakeet](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) | NVIDIA | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [Listening for "Hey Mimir"](https://github.com/k2-fsa/icefall) | k2-fsa | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) | k2-fsa | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |

## Install

Download `Mimir_x.y.z_x64-setup.exe` from the [releases](https://github.com/ShadowHexYT/Mimir-releases/releases/latest).
Mimir updates itself.
