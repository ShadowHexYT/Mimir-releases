<p align="center"><img src="icon.png" width="128" alt="Mimir"></p>

<h1 align="center">Mimir</h1>
<p align="center">Press a key, ask Claude or ChatGPT out loud, hear the answer.</p>

Mimir is for the quick question you don't want to open an app for, like what an item does while you're in a game. Ask out
loud, listen, and get back to what you were doing.

Mimir used to be called Aside. If you have Aside, its next update turns it into Mimir and keeps your settings, sign-ins
and recent chats.

## How it works

One key does everything. It starts as F9, and you can change it to almost any key, a combination, or a middle or side
mouse button. Left and right Ctrl, Shift, Alt and Win count as different keys, and a right one works by itself.
If you choose Right Ctrl alone, you can keep Shift or Left Ctrl held while you press it. The same works with the sides reversed.
When one Ctrl key is your talk shortcut, Mimir uses keyboard events to catch quick taps and holds without polling.
It checks the background listener when you leave Settings or close the quick panel.
In full-screen and borderless games, you can also start moving with WASD, the arrow keys or Space while holding your Ctrl talk key.
With a modifier as your talk key, release it to confirm Send or End chat. Shortcuts such as Ctrl+C still work.

- **Press F9, ask, and stop talking.** It sends by itself, or press F9 again to send right away. If you'd rather hold the key
  while you talk, change "Key works by" to Hold. With automatic sending on, Mimir can recognize a short, complete
  question during a pause and send after 0.6 seconds of quiet. If you hesitate, it waits the usual 0.9 seconds.
- **Say "Hey Mimir"** instead of pressing the key, if you turn that on under Asking. Say your question right after it, or wait for
  the sound first. It's off until you do, and the key always works.
- The answer is read out loud as it's written, and a small card shows the text. You can turn either one off.
- **Check a source.** When a web answer includes useful references, select the source count on the card to see
  up to two page titles and their domains. Select a title to open it in your browser. Mimir skips web addresses
  when speaking. It doesn't load these pages in the background.
- Answers are just the answer, usually a few words. Say "explain" when you want more.
- **Follow up within a minute.** After the card fades, ask again by key, wake phrase or quick panel to continue the same conversation.
  The card says “Follow-up” when you continue. Each answer starts a new minute. This does not keep the microphone
  open. Closing the card yourself ends the chat.
- **Correct a misheard question.** Say “No, I meant Fallout 76” in the same conversation. Mimir uses your original
  question and the corrected detail. After a chat ends, ask the full question again.
- **Press F9 while it's answering to stop it.** The text stays. Press it once more to ask a follow-up. The card has a Stop
  button too.
- **Hold F9 for half a second to talk back and forth.** Mimir listens again after each answer, so you don't press anything between
  questions. Press F9 to end it, or say "that's all". It also ends after 30 seconds without a word. If "Key works by" is set to Hold,
  press the key twice quickly instead.
- The card shows only the newest question and answer, and closes 15 seconds after the answer ends. Resting your mouse on it
  holds it open. You can pick 5 to 60 seconds, or keep it open until you close it.
- Drag the card to any spot on any screen, make its text smaller or larger, and make it see-through. Scroll up to
  read earlier lines while the answer arrives. Scroll back to the bottom to follow along again.
- **Ask "what is this?"**, "what am I looking at?" or "take a screenshot" to ask about what's on your screen. You can turn this off.
- **Ask Mimir to point something out.** Say or type “Circle the settings button on my screen” or “Show me where to click.” With **See my screen when I ask** on, Mimir sends a still image of the active display to your selected assistant. A gold ring marks one location for five seconds and lets clicks pass through. It can miss, especially if the target moves. It never clicks for you.
- **Pin it.** Ask for "a list of materials for a Gauss minigun and pin it to my screen", or say "pin it" after an answer. Pins stay
  on your screen, even after a restart. Up to two fit, and a third one replaces the oldest. Say "unpin the materials", "unpin
  everything", or unpin from the quick panel. While the quick panel is open, drag a pinned list anywhere on any screen. Select its title in the panel to check off items or adjust width and opacity.
- Pick a model for Claude and one for ChatGPT under Asking.
- Ask “Who’s in TWICE?” and follow up with “Show me photos of them.” With **Pictures** on under **Card**, Mimir can show up to 12 labeled photos. Scroll to see more. Try “Paste those here” to ask again.
- Ask “What does The Fixer look like in Fallout 76?” for a real item image. Name the game if Mimir doesn’t already know it. Pictures depend on the public pages available. Open Sources for linked profiles and item pages.
- **Recent** keeps your last 10 chats so you can read them again. Keep up to 50, or none.
- Shift+F9 opens the quick panel, an optional small overlay for typing a question or changing a setting. Games need to run in
  windowed or borderless mode.

## Draw over your screen

Move your pointer to the display you want to annotate and press **Shift+F2**. Your desktop stays live. Drawing works without a microphone, screenshot or assistant. In games, use windowed or borderless mode.

- Drag the grip to move the toolbar. Choose a tool or press **1–6** for pen, arrow, circle, rectangle, highlighter or eraser. Pick a color and line width.
- Hold **Shift** as you draw for straight pen and highlighter strokes, snapped arrows, perfect circles and squares. **Ctrl+Z** undoes a change, including Clear. **Ctrl+Shift+Z** redoes it.
- Choose **Done** or press the shortcut again to leave the marks visible and use the app underneath. Press the same shortcut on that display to edit them again.
- While drawing, **Esc** or **Close** removes that display’s drawings and closes its toolbar. Nothing is saved when you quit Mimir.

Change **Draw on screen** under **Asking**. If Shift+F2 already belongs to Talk or the quick panel, it stays assigned there. Choose a different drawing key.

## Things you can say

Press the key and say one of these instead of a question:

| Say | What happens |
| --- | --- |
| "Say that again" | Reads the last answer again |
| "Slower" or "faster" | Changes how fast it talks and reads the answer again |
| "Shorter" | The same answer in fewer words |
| "Ask ChatGPT instead" | Sends your last question to the other one |
| "Switch to Claude" | Uses that one from now on |
| "Pin it" or "unpin it" | Keeps the answer on your screen, or takes it off |
| "Set a timer for 10 minutes" | Plays a sound and shows the card when it's up |
| "Remind me to check the oven in 10 minutes" | The same, with your reminder on the card |
| "How much time is left?" | Tells you what your timers have left |
| "Cancel the timer" | Ends it. The quick panel has a button for that too |
| "Never mind" | Closes the card |

Timers run up to 24 hours, 10 at most. They are only in memory, so closing Mimir ends them.

## The window

The Card page shows a preview that matches your display and leaves room for the taskbar. Click a spot or drag the card
to move it. Use the arrow keys to adjust its position, or hold Shift to move one pixel at a time. The larger sample below
shows the actual text size. Choose "Move it on my screen" to drag the card across displays.

The bottom of the window shows what Mimir is doing. Select Stop during transcription to cancel a question.
When Follow up appears, your next question will continue the conversation. The quick panel has the same controls.
If timers push your lists out of view, select the pin count to jump to them.

The question mark at the top opens Help with things you can say, fixes for common problems, patch notes and a short tour.
"Test Mimir" in Help checks your account, speech files, microphone, voice and key one by one. What you say there isn't sent or saved.
If the talk key stops responding, use **Help → Test Mimir → Key** to try a few taps without opening the microphone.
If the quick panel still opens, you can select **Talk** with the text box empty to start listening without the talk key.
The microphone test and the listening card show the same waveform. Peaks follow your voice and the line flattens when you pause.
If your selected microphone is missing, the card tells you when Mimir uses the Windows default. If your mic disconnects
mid-question, reconnect it and ask again. The microphone test checks the input you selected.
If Windows takes more than five seconds to open your microphone, try a different input in Mimir or reconnect the device.
Try several taps and holds in the key test, then pause for two seconds to see the results. The test reports canceled presses
and missing releases. While this page is visible you can compare CPU and memory readings, see how long opening the mic took
and check the time from sending to the first spoken answer. A search announcement doesn't count.
Mimir checks for updates every hour. In Mimir, you choose when to install them. If you enable automatic updates in
FrozenKingdom, it can also update Mimir in the background. Windows briefly closes the running copy during installation.
Mimir then returns to the tray without opening Settings. If you quit Mimir before the update, it stays closed.

## Your accounts

Pick Claude or ChatGPT in the window and change it whenever you like. You only need the one you use, and you don't need an API key.

Mimir works through the command line apps from Anthropic (`claude`) and OpenAI (`codex`). It starts with the account they're
already signed in to on your PC, the same one T3 Code uses. Under Accounts you can log in with a different account that
only Mimir uses, log out, or go back to the PC's own sign-in. None of that changes your other apps. You log in on Anthropic's
or OpenAI's page in your browser, so Mimir never sees your password. Questions count toward the usage limits of your plan.

If you have neither app, press "Install Claude Code" or "Install Codex" during setup or under Accounts. Mimir downloads the installer
from Anthropic or OpenAI and runs it, and then you log in. Nothing is installed until you press the button.

## The voices

Open **Voice** and press play next to a name. You can hear all eight new voices before downloading a pack.
Choose a name, then download its pack when prompted. You can also set a different voice for each assistant.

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

If a voice says a name wrong, open "Fix how a word sounds" under Voice and write it the way it should sound.

With wake listening on, the larger speech models unload after one idle minute. With it off, you can choose how long
to keep the models in memory under Settings.

## What's private and what isn't

- Your voice is turned into text on your PC. The recording never leaves it and is never saved.
- "Hey Mimir" is off unless you turn it on. Then your microphone is on all the time, Windows shows it as in use, and Bluetooth
  headphones can sound worse. Your PC listens for those words by itself and keeps only the last few seconds, in memory. Nothing
  is sent unless you said them. When off, the wake detector stays unloaded. The separate interruption option opens the microphone during spoken answers. Use headphones to reduce echo.
- The text of your question goes to Anthropic or OpenAI, because that's who answers it. Their own privacy rules apply
  to what they receive. What you write under "About you" goes along with every question.
- "Know what I'm playing" sends the name of a full-screen game with your question. It doesn't look at other windows.
- A picture of your screen is taken only when your words ask for it, such as "what is this?", "what am I looking at?" or "take a
  screenshot". Claude and ChatGPT can't ask for one. It shows the whole screen, so check what's open first. It goes along with that one
  question. Optional screen awareness also recognizes questions like "Should I equip this?" in games. It keeps the last screen
  in memory for up to five minutes so you can compare it with the next one. The card says "Looked at your screen" when it happened.
- With Pictures on, Mimir can send a subject to Wikipedia, Wikimedia Commons and Openverse and load images from their public hosts or a direct image link. When you ask for photos, it can also look up a group on KProfiles or an item on a game wiki or Wowhead. Those sites see the group, game or item requested. Mimir keeps the pictures in memory and leaves them out of Recent. Turn off Pictures under Card to stop these lookups.
- Your recent chats are saved on your PC as plain text: the last 10, unless you change that. Delete one, clear them all, or turn
  it off under Recent. Recordings and pictures are never saved.
- With Recent on, answers to repeat game questions and their sources stay in memory for up to six hours. They go when you close
  Mimir, delete or clear recent chats, or turn Recent off.
- What you pin is saved on your PC as plain text until you unpin it. Turning off Recent doesn't change that.
- Optional game memory includes up to four earlier exchanges with the same assistant in the same game window. It expires after 30 idle minutes.
- Auto routing may choose either assistant for new text questions. A retry can share the question, game and instructions with both services.
- Agent mode is off by default. Say "Have Opus" or "Have Codex" followed by a task. Review the selected text file and task before sending
  them to the provider. Review the proposed edit before applying it. Jobs cannot run shell commands. Avoid sharing private files or secrets.
- Exported settings include your instructions and game profiles. They exclude credentials and chat history.
- Speech playback runs locally. Mimir no longer accesses keys saved for its former paid voices.

## Requirements

- Windows 10 or Windows 11, 64-bit, and a microphone.
- Claude Code (about 330 MB) or Codex (about 200 MB), and an account with one of them. Mimir can install either one for you.
- An internet connection for the answers.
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
