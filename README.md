# Pocket Agent

An AI agent that lives on your phone. It needs no server, no key and no
account, and it keeps working with the internet switched off.

Built for the **Agents of Change Buildathon** at DevFest Nepal 2026.

![Flutter](https://img.shields.io/badge/Flutter-3.44%2B-02569B)
![flutter_edge_ai](https://img.shields.io/badge/flutter__edge__ai-2.8.0-E2543B)

---

## What it does

You type *"turn on the flashlight"*. The model reads it, works out that
`turn_on_torch` is the function it wants, and your app runs it. **The
flashlight comes on.** Say "buzz twice" and it picks a different function
instead.

Nobody wrote an if-statement for any of that. That is all anyone means by an AI
agent, and it is about twenty lines of Dart.

The tools here switch on real hardware rather than writing to a list, because
that is the part people don't believe until they see it.

## Try it

You need Flutter 3.44+ and a real phone. Android 11 or newer, or an iPhone on
iOS 15+ if you have a Mac and Xcode. An emulator won't do: there's no GPU the
model can use, and no flashlight or vibration motor to switch on.

```bash
git clone https://github.com/jakansha2001/pocket-agent.git
cd pocket-agent/app
flutter pub get
flutter run
```

The app asks which model to use. Take the first one. It is 284 MB, it does
nothing except call functions, and it runs on anything. You download it once
and after that you can take it on a plane.

Full setup instructions, including what to do before the workshop, are in
[`web/setup.html`](web/setup.html).

## The workshop

- **[`web/index.html`](web/index.html)** — the hands-on codelab, five steps
- **[`web/slides.html`](web/slides.html)** — the fifteen-minute intro
- **[`app/SOLUTION.md`](app/SOLUTION.md)** — the worked answer, once you've tried

## Where to look in the code

| File | What's in it |
| --- | --- |
| **`lib/agent/tools.dart`** | **Start here.** The functions the model can call, and why the descriptions are written the way they are |
| `lib/agent/agent.dart` | The chat loop. Smaller than you'd expect |
| `lib/agent/model_choices.dart` | The model picker, generated from the package catalog |
| `lib/agent/device_actions.dart` | The torch, the buzzer and the screen timeout, and putting them all back when you leave |

## Picking a model

All of these are free and none need a Hugging Face account.

| Model | Download | Calls your code | Reads photos |
| --- | --- | --- | --- |
| FunctionGemma 270M | 284 MB | yes | no |
| Qwen3 0.6B | 345 MB | yes | no |
| Gemma 4 E2B | 2.59 GB | yes | yes |

There is nothing in the middle. The cheapest model that can read an image *and*
call your functions is that 2.59 GB one. There are ones from about 361 MB that
look at pictures, but they can't run your code.

The full list, with which phones each has been tested on, is at
[flutteredge.ai/docs/registry](https://flutteredge.ai/docs/registry).

## Notes for anyone building on this

**Versions are pinned exactly, and `pubspec.lock` is committed.** These two
packages move together, and a caret range will happily land you on a pair
nobody has ever run together. If you bump one, bump both, then test on a real
phone.

**`ToolChoice` stays on `auto`.** There is a `required` that forces a tool call
every turn, and on FunctionGemma it does nothing at all. The prompt format
can't express the constraint, so the package logs a warning and carries on as
`auto`. That is worse than throwing, because you will think it worked. And
`auto` is what you want anyway, since sometimes the right answer is just to
talk.

(The "refused on every NPU and on Android GPUs that aren't Adreno, Mali or
PowerVR" rule is real, but it applies to structured output, `responseFormat`,
not to tool choice.)

**A tool with no arguments still needs the full schema.** That means
`'type': 'object'` with empty properties and an empty `required`. Leave it out
and generation fails with an error that explains nothing.

**The app knows what the hardware is doing. The model doesn't.** Ask a 270M
model whether the torch is on and it will say yes, because that was the plan,
not because it checked. `DeviceActions` keeps the real state and the screen
reads from there.

**Anything that touches hardware has to tidy up after itself.** A torch left
burning outlives the screen that turned it on, and a wakelock outlives the app,
so `releaseAll()` runs on dispose. Chatbots never have to think about this.

## Built with

[flutter_edge_ai](https://pub.dev/packages/flutter_edge_ai) by Sasha Denisov,
running [Gemma](https://ai.google.dev/gemma) and friends through
[LiteRT-LM](https://github.com/google-ai-edge/LiteRT-LM) on the phone's own GPU.

## Licence

MIT.
