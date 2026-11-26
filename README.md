<a href="https://pairclear.github.io/sixteen-associations/"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img alt="PairClear: 16 associations" src="assets/banner-light.png" width="100%">
</picture></a>

# 16 associations: a free self-reflection exercise in your browser

**[Open the tool →](https://pairclear.github.io/sixteen-associations/)** · [Русская версия](README.ru.md) · [ChatGPT prompt](prompts/chatgpt-en.md) · [Claude skill](SKILL.md)

![No install](https://img.shields.io/badge/install-none-3a362e) ![Works offline](https://img.shields.io/badge/works-offline-3a362e) ![No tracking](https://img.shields.io/badge/tracking-none-3a362e) ![RU + EN](https://img.shields.io/badge/lang-RU%20%7C%20EN-6b665d) [![Made by PairClear](https://img.shields.io/badge/made%20by-PairClear-b5613f?labelColor=16150f&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0MCA0MCI%2BPHBhdGggZD0iTTEzIDVDNSAxMyA1IDI3IDEzIDM1TTI3IDVDMzUgMTMgMzUgMjcgMjcgMzUiIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSI0LjYiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxjaXJjbGUgY3g9IjIwIiBjeT0iMjAiIHI9IjQuNCIgZmlsbD0iI0UwOEE2MyIvPjwvc3ZnPg%3D%3D)](https://pairclear.com/en/tests/?utm_source=github&utm_medium=readme&utm_campaign=sixteen-associations)

> **Self-reflection, not diagnosis.** This exercise is not a test, a diagnosis or therapy. It measures nothing and does not replace a professional. If you are thinking about hurting yourself or there is violence at home, call emergency services (112 in Europe, 911 in the US and Canada) or find a free helpline at [findahelpline.com](https://findahelpline.com).

## See it in action

<p align="center"><img src="assets/demo.gif" alt="Demo: 16 associations (invented example)" width="820"></p>

<p align="center"><img src="assets/chain-example.png" alt="Example of a 16 associations chain: 16 words merged in pairs down to one" width="720"></p>

**[Try it in your browser →](https://pairclear.github.io/sixteen-associations/?lang=en)** No install, nothing is sent anywhere.

You write 16 associations with one topic, then merge them in pairs down to a single word: 16 → 8 → 4 → 2 → 1. The final word, and the path to it, is something to think about: what does this topic actually mean to you?

## What's in the repo

| File | What it is |
|---|---|
| [`index.html`](index.html) | The whole tool: one HTML file, no dependencies, no build step |
| [`prompts/chatgpt-en.md`](prompts/chatgpt-en.md) | A prompt that runs the exercise in ChatGPT, Claude, Gemini or any chat |
| [`prompts/chatgpt-ru.md`](prompts/chatgpt-ru.md) | The same prompt in Russian |
| [`SKILL.md`](SKILL.md) | The exercise as a skill for Claude and other agents |

## Quick start

- **In the browser:** open [the tool](https://pairclear.github.io/sixteen-associations/). Nothing to install.
- **Offline:** download `index.html` and open it. It works without internet.
- **In a chat:** copy the prompt from [`prompts/chatgpt-en.md`](prompts/chatgpt-en.md) into a new chat.
- **Already did it in the tool?** Press "Prompt for ChatGPT or Claude" on the result screen. It copies your chain with rules that stop the chat from diagnosing or "decoding" your words.

## Features

- RU and EN, picked from your browser language (switch any time, or add `?lang=en`)
- The whole chain as a bracket, saved as a PNG or copied as text
- Optional quick mode: a soft 8-second bar under each field nudges you to write the first thing that comes up
- Progress and notes are kept in your browser's local storage, so a reload loses nothing; one button erases everything
- Light and dark theme, works on phones, prints cleanly

## Privacy

Everything is computed in your browser. The page makes no network requests, has no analytics, cookies or fonts from third parties, and never sends what you type anywhere. Check it yourself: it is one readable file.

## Where the exercise comes from

It is often called "Jung's 16 associations", but Carl Jung never described it in this form. In the early 1900s Jung worked with the **word association experiment**: a person heard stimulus words one at a time, and the researcher recorded the answer and the reaction time. Jung read delays and unusual answers as traces of emotionally charged themes.

The "16 words merged in pairs down to one" format is a popular modern self-reflection practice inspired by that idea. We found no published research on its effectiveness, so we make no claims about it. Treat the result as a prompt for thinking, not as an answer about you.

## FAQ

**Is this a psychological test?** No. It measures nothing, has no scores and no "correct" answers.

**What topic should I pick?** Something concrete from your life works best: a relationship, a decision, a feeling. Abstract topics ("life") tend to give abstract chains.

**The final word seems random. Did I do it wrong?** No. Look at the whole chain instead: sometimes a word from step two or three says more.

**Can I use this with clients?** You can share the link or the file. It is a reflection aid, not an assessment instrument, and it is not validated.

**Why does a relationships site make this?** [PairClear](https://pairclear.com/en/?utm_source=github&utm_medium=readme&utm_campaign=sixteen-associations) makes short quizzes about what is happening between two people, also computed in the browser. This exercise is a quiet companion to them.

## Contributing

Translations are welcome: add a language object to `T` in `index.html` and a prompt file in `prompts/`. Please keep the safety texts and the "not a diagnosis" framing.

## More free tools from PairClear

| Repo | What it is |
|---|---|
| [Psychology lenses](https://github.com/pairclear/psychology-lenses) | One situation through Freud, Jung, CBT and 5 more schools |
| [Reflection journal](https://github.com/pairclear/reflection-journal) | Questions after a fight, before a hard talk, weekly check-in |
| [Thoughts after a fight](https://github.com/pairclear/conflict-thought-diary) | A CBT thought diary for conflicts with a partner |
| [Not a therapist](https://github.com/pairclear/not-a-therapist) | Safety rules for AI chats about relationships |
| [Relationship questionnaires](https://github.com/pairclear/relationship-questionnaires) | Seven short open questionnaires, scored in your browser |
| [Couples counselling kit](https://github.com/pairclear/couples-counseling-kit) | Templates, homework and AI prompts for practitioners |

All tools and articles: [pairclear.com](https://pairclear.com/en/?utm_source=github&utm_medium=readme&utm_campaign=sixteen-associations) · [github.com/pairclear](https://github.com/pairclear)

## Licence

Code: [MIT](LICENSE). Texts and prompts: [CC BY 4.0](LICENSE-TEXT.md). Texts were written with AI assistance.
