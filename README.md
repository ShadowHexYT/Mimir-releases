<p align="center"><img src="icon.png" width="128" alt="Aside"></p>

<h1 align="center">Aside</h1>
<p align="center">Press a key, ask Claude or ChatGPT out loud, hear the answer.</p>

Aside is for the quick question you don't want to open an app for, like what an item does while you're in a game. Ask out
loud, listen, and get back to what you were doing.

## How it works

One key does everything. It starts as F9, and you can change it to almost any key, a combination, or a middle or side
mouse button.

- **Press F9, ask, and stop talking.** It sends by itself, or press F9 again to send right away. If you'd rather hold the key
  while you talk, change "Key works by" to Hold.
- The answer is read out loud as it's written, and a small card shows the text. You can turn either one off.
- **Press F9 while it's answering to stop it.** The text stays. Press it once more to ask a follow-up. The card has a Stop
  button too.
- The card shows only the newest question and answer, and closes 15 seconds after the answer ends. Resting your mouse on it
  holds it open. You can pick 5 to 60 seconds, or keep it open until you close it.
- Drag the card to any spot on any screen, make its text smaller or larger, and make it see-through.
- **Ask "what is this?"**, "what am I looking at?" or "take a screenshot" to ask about what's on your screen. You can turn this off.
- Pick a model for Claude and one for ChatGPT under Asking.
- When a picture helps, it shows with the answer. You can turn pictures off.
- **Recent** keeps your last 10 chats so you can read them again. Keep up to 50, or none.
- Shift+F9 opens the quick panel, an optional small overlay for typing a question or changing a setting. Games need to run in
  windowed or borderless mode.

## Two looks

- **Studio** shows the real popup over a game while you change it. Drag it there, or press "Move it on my screen" to place it for real.
- **Desk unit** is a small piece of audio gear: a key you can press to change it, an amber screen with the last answer, three knobs, and
  a drawer for everything else.

Pick one in setup and switch under More. Both come in dark and light.

## Your accounts

Pick Claude or ChatGPT in the window and change it whenever you like. You only need the one you use, and you don't need an API key.

Aside works through the command line apps from Anthropic (`claude`) and OpenAI (`codex`). It starts with the account they're
already signed in to on your PC, the same one T3 Code uses. Under Account you can log in with a different account that
only Aside uses, log out, or go back to the PC's own sign-in. None of that changes your other apps. You log in on Anthropic's
or OpenAI's page in your browser, so Aside never sees your password. Questions count toward the usage limits of your plan.

## The voices

Answers are read by one of five natural voices that run on your PC, for free. Ten older ones are there too if you like them better,
as extra downloads. These are not the voices you hear in the Claude and ChatGPT apps: neither company lets other apps use those with a
normal sign-in. If you want OpenAI's voices, you can add your own OpenAI API key under Account. OpenAI charges for that separately, and
the text of the answer is sent to OpenAI to be spoken.

If a voice says a name wrong, open "Fix how a word sounds" under Voice and write it the way it should sound.

The speech files leave memory when you haven't asked anything for a few minutes. You can change how long that takes.

## What's private and what isn't

- Your voice is turned into text on your PC. The recording never leaves it and is never saved.
- The text of your question goes to Anthropic or OpenAI, because that's who answers it. Their own privacy rules apply
  to what they receive. What you write under "About you" goes along with every question.
- "Know what I'm playing" sends the name of a full-screen game with your question. It doesn't look at other windows.
- A picture of your screen is taken only when your words ask for it, such as "what is this?", "what am I looking at?" or "take a
  screenshot". Claude and ChatGPT can't ask for one. It shows the whole screen, so check what's open first. It goes along with that one
  question, is never written to your disk, and is gone from memory when the chat closes. The card says "Looked at your screen" when it happened.
- When an answer comes with a picture, its subject is looked up on Wikipedia and Openverse, so they see that search. Turn off
  "Pictures" to stop it.
- Your recent chats are saved on your PC as plain text: the last 10, unless you change that. Delete one, clear them all, or turn
  it off under Recent. Recordings and pictures are never saved.
- An OpenAI key, if you add one, is kept in Windows Credential Manager.

## Requirements

- Windows 10 or Windows 11, 64-bit, and a microphone.
- The Claude or Codex command line app. You only need both if you want to switch between them.
- An internet connection for the answers.
- A one-time download for listening and speaking: about 555 MB with the most accurate listening file, or about 175 MB with the small
  English one. The older voices are another 168 MB and 129 MB, only if you pick one.

## Credits

Aside speaks and listens with work other people share:

| What | By | License |
| --- | --- | --- |
| [Phonon](https://huggingface.co/gradium) | Gradium | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| [Pocket TTS](https://github.com/kyutai-labs/pocket-tts) | Kyutai | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [Voices from VCTK](https://datashare.ed.ac.uk/handle/10283/3443) | University of Edinburgh | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [Alba's voice](https://huggingface.co/kyutai/tts-voices) | Alba MacKenna | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [Donated voices](https://huggingface.co/kyutai/tts-voices) | Kyutai's voice donations | [CC0](https://creativecommons.org/publicdomain/zero/1.0/) |
| [Supertonic 3](https://huggingface.co/Supertone/supertonic-3) | Supertone | OpenRAIL-M |
| [Parakeet](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) | NVIDIA | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) | k2-fsa | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |

## Install

Download `Aside_x.y.z_x64-setup.exe` from the [releases](https://github.com/ShadowHexYT/Aside-releases/releases/latest).
Aside updates itself.
