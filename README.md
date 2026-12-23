I'm Soroush Yousefpour (gabrimatic), a senior software engineer in Berlin. I build mobile apps, Mac apps, and AI tools, with a focus on local inference, voice, and coding agents.

I started with native Android and iOS development and have worked with Flutter in production since 2019. More about me is on [my website](https://www.gabrimatic.info).

Every name here is its own project:

- **[Local AI](#user-content-local-ai)**: Local Whisper, kokoro-mlx, qwen3-asr-mlx, OCR Capture, Threadstone, personal_ollama_cli
- **[Flutter and Dart](#user-content-flutter-and-dart)**: my work inside Flutter itself, then restart_app, PassesBox, otp_auth, graphql_fragment_builder, persian_datetimepickers, center_the_widgets, flutter_chrome_extension
- **[Mac apps](#user-content-mac-apps)**: Notchline, Shotcard, Inkbar, Dockline, Toolchest, Switchtone
- **[One game](#user-content-one-game)**: Glowshift
- **[Tools for agents](#user-content-tools-for-agents)**: tmux-mcp, MCP Web Search Tool, mcp-prose-memory, Realtime Operator

## Local AI

Speech, text, and chat that run on your own device.

<a href="https://github.com/gabrimatic/local-whisper"><picture><source media="(prefers-color-scheme: dark) and (max-width: 560px)" srcset="assets/local-whisper-phone-dark.svg"><source media="(max-width: 560px)" srcset="assets/local-whisper-phone-light.svg"><source media="(prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 860px)" srcset="assets/local-whisper-phone-dark.svg"><source media="(min-width: 768px) and (max-width: 860px)" srcset="assets/local-whisper-phone-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/local-whisper-dark.svg"><img src="assets/local-whisper-light.svg" width="100%" alt="A spoken sentence turning into text: I discussed the new onboarding flow with the design team."></picture></a>

<h3><a href="https://github.com/gabrimatic/local-whisper"><img src="assets/icon-local-whisper.png" width="28" align="absmiddle" alt=""></a> <a href="https://github.com/gabrimatic/local-whisper">Local Whisper</a></h3>

On-device dictation and transcription for macOS, iOS, and Android, with desktop shortcuts and mobile keyboards.

<br clear="left">

<a href="https://github.com/gabrimatic/kokoro-mlx"><picture><source media="(prefers-color-scheme: dark) and (max-width: 560px)" srcset="assets/kokoro-mlx-dark.svg" width="640"><source media="(max-width: 560px)" srcset="assets/kokoro-mlx-light.svg" width="640"><source media="(prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 860px)" srcset="assets/kokoro-mlx-dark.svg" width="640"><source media="(min-width: 768px) and (max-width: 860px)" srcset="assets/kokoro-mlx-light.svg" width="640"><source media="(prefers-color-scheme: dark)" srcset="assets/kokoro-mlx-dark.svg"><img src="assets/kokoro-mlx-light.svg" width="42%" align="left" alt="The word Hello, spoken as a sound wave"></picture></a>

<p><b><a href="https://github.com/gabrimatic/kokoro-mlx">kokoro-mlx</a></b></p>

MLX inference library for Kokoro text-to-speech on Apple Silicon.

<br clear="left">

<a href="https://github.com/gabrimatic/qwen3-asr-mlx"><picture><source media="(prefers-color-scheme: dark) and (max-width: 560px)" srcset="assets/qwen3-asr-mlx-dark.svg" width="640"><source media="(max-width: 560px)" srcset="assets/qwen3-asr-mlx-light.svg" width="640"><source media="(prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 860px)" srcset="assets/qwen3-asr-mlx-dark.svg" width="640"><source media="(min-width: 768px) and (max-width: 860px)" srcset="assets/qwen3-asr-mlx-light.svg" width="640"><source media="(prefers-color-scheme: dark)" srcset="assets/qwen3-asr-mlx-dark.svg"><img src="assets/qwen3-asr-mlx-light.svg" width="42%" align="left" alt="A microphone and the words it heard: Hello, world. English."></picture></a>

<p><b><a href="https://github.com/gabrimatic/qwen3-asr-mlx">qwen3-asr-mlx</a></b></p>

MLX inference library for Qwen3-ASR speech recognition on Apple Silicon.

<br clear="left">

<a href="https://github.com/gabrimatic/ocr-capture"><picture><source media="(prefers-color-scheme: dark) and (max-width: 560px)" srcset="assets/ocr-capture-dark.svg" width="640"><source media="(max-width: 560px)" srcset="assets/ocr-capture-light.svg" width="640"><source media="(prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 860px)" srcset="assets/ocr-capture-dark.svg" width="640"><source media="(min-width: 768px) and (max-width: 860px)" srcset="assets/ocr-capture-light.svg" width="640"><source media="(prefers-color-scheme: dark)" srcset="assets/ocr-capture-dark.svg"><img src="assets/ocr-capture-light.svg" width="42%" align="left" alt="A selection drawn around words on a screen"></picture></a>

<p><b><a href="https://github.com/gabrimatic/ocr-capture">OCR Capture</a></b></p>

Copy text from a screen region or image using Apple's on-device Vision framework.

<br clear="left">

<a href="https://github.com/gabrimatic/threadstone"><picture><source media="(prefers-color-scheme: dark) and (max-width: 560px)" srcset="assets/threadstone-dark.svg" width="640"><source media="(max-width: 560px)" srcset="assets/threadstone-light.svg" width="640"><source media="(prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 860px)" srcset="assets/threadstone-dark.svg" width="640"><source media="(min-width: 768px) and (max-width: 860px)" srcset="assets/threadstone-light.svg" width="640"><source media="(prefers-color-scheme: dark)" srcset="assets/threadstone-dark.svg"><img src="assets/threadstone-light.svg" width="42%" align="left" alt="A chat that runs on the Mac, with no internet"></picture></a>

<p><b><a href="https://github.com/gabrimatic/threadstone">Threadstone</a></b></p>

Offline terminal chat with MLX models on Apple Silicon, with streaming replies and session recovery.

<br clear="left">

<a href="https://github.com/gabrimatic/personal_ollama_cli"><picture><source media="(prefers-color-scheme: dark) and (max-width: 560px)" srcset="assets/ollama-cli-dark.svg" width="640"><source media="(max-width: 560px)" srcset="assets/ollama-cli-light.svg" width="640"><source media="(prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 860px)" srcset="assets/ollama-cli-dark.svg" width="640"><source media="(min-width: 768px) and (max-width: 860px)" srcset="assets/ollama-cli-light.svg" width="640"><source media="(prefers-color-scheme: dark)" srcset="assets/ollama-cli-dark.svg"><img src="assets/ollama-cli-light.svg" width="42%" align="left" alt="A question typed into a terminal, and its answer"></picture></a>

<p><b><a href="https://github.com/gabrimatic/personal_ollama_cli">personal_ollama_cli</a></b></p>

A terminal client for local Ollama models.

<br clear="left">

## Flutter and Dart

<a href="https://www.gabrimatic.info/flutter-sdk"><picture><source media="(prefers-color-scheme: dark) and (max-width: 560px)" srcset="assets/flutter-sdk-phone-dark.svg"><source media="(max-width: 560px)" srcset="assets/flutter-sdk-phone-light.svg"><source media="(prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 860px)" srcset="assets/flutter-sdk-phone-dark.svg"><source media="(min-width: 768px) and (max-width: 860px)" srcset="assets/flutter-sdk-phone-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/flutter-sdk-dark.svg"><img src="assets/flutter-sdk-light.svg" width="100%" alt="Parts of Flutter: a password field, text read in order, a scrollbar, a custom border, a slider in a table and an animation curve"></picture></a>

<h3><a href="https://www.gabrimatic.info/flutter-sdk">Contributions to Flutter</a></h3>

In April 2026 I started fixing Flutter itself. Not a package around it: the framework every Flutter app runs on. Some of the parts I worked on: password fields, the order screen readers read text in, scrollbars, custom borders, sliders inside tables, and animation curves.

Everything that landed is here, newest first: [gabrimatic.info/flutter-sdk](https://www.gabrimatic.info/flutter-sdk). The pull requests themselves: [flutter/flutter](https://github.com/flutter/flutter/pulls?q=is%3Apr+author%3Agabrimatic).

### Apps and packages

The packages are also on [pub.dev](https://pub.dev/publishers/gabrimatic.info/packages).

<br clear="left">

<a href="https://github.com/gabrimatic/restart_app"><picture><source media="(prefers-color-scheme: dark) and (max-width: 560px)" srcset="assets/restart-app-dark.svg" width="640"><source media="(max-width: 560px)" srcset="assets/restart-app-light.svg" width="640"><source media="(prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 860px)" srcset="assets/restart-app-dark.svg" width="640"><source media="(min-width: 768px) and (max-width: 860px)" srcset="assets/restart-app-light.svg" width="640"><source media="(prefers-color-scheme: dark)" srcset="assets/restart-app-dark.svg"><img src="assets/restart-app-light.svg" width="42%" align="left" alt="A browser, a phone and a desktop window starting again"></picture></a>

<p><b><a href="https://github.com/gabrimatic/restart_app">restart_app</a></b></p>

Restart or relaunch Flutter apps across mobile, desktop, and web, with platform-specific behavior.

<br clear="left">

<a href="https://github.com/gabrimatic/passes_box"><picture><source media="(prefers-color-scheme: dark) and (max-width: 560px)" srcset="assets/passes-box-dark.svg" width="640"><source media="(max-width: 560px)" srcset="assets/passes-box-light.svg" width="640"><source media="(prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 860px)" srcset="assets/passes-box-dark.svg" width="640"><source media="(min-width: 768px) and (max-width: 860px)" srcset="assets/passes-box-light.svg" width="640"><source media="(prefers-color-scheme: dark)" srcset="assets/passes-box-dark.svg"><img src="assets/passes-box-light.svg" width="42%" align="left" alt="A list of hidden passwords, one of them locked"></picture></a>

<p><b><a href="https://github.com/gabrimatic/passes_box">PassesBox</a></b></p>

An offline password manager.

<br clear="left">

<a href="https://github.com/gabrimatic/otp_auth"><picture><source media="(prefers-color-scheme: dark) and (max-width: 560px)" srcset="assets/otp-auth-dark.svg" width="640"><source media="(max-width: 560px)" srcset="assets/otp-auth-light.svg" width="640"><source media="(prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 860px)" srcset="assets/otp-auth-dark.svg" width="640"><source media="(min-width: 768px) and (max-width: 860px)" srcset="assets/otp-auth-light.svg" width="640"><source media="(prefers-color-scheme: dark)" srcset="assets/otp-auth-dark.svg"><img src="assets/otp-auth-light.svg" width="42%" align="left" alt="A six-digit code and the time it has left"></picture></a>

<p><b><a href="https://github.com/gabrimatic/otp_auth">otp_auth</a></b></p>

Generate and verify HOTP and TOTP one-time passwords in Dart.

<br clear="left">

<a href="https://github.com/gabrimatic/graphql_fragment_builder"><picture><source media="(prefers-color-scheme: dark) and (max-width: 560px)" srcset="assets/graphql-dark.svg" width="640"><source media="(max-width: 560px)" srcset="assets/graphql-light.svg" width="640"><source media="(prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 860px)" srcset="assets/graphql-dark.svg" width="640"><source media="(min-width: 768px) and (max-width: 860px)" srcset="assets/graphql-light.svg" width="640"><source media="(prefers-color-scheme: dark)" srcset="assets/graphql-dark.svg"><img src="assets/graphql-light.svg" width="42%" align="left" alt="A GraphQL query using a fragment called Profile"></picture></a>

<p><b><a href="https://github.com/gabrimatic/graphql_fragment_builder">graphql_fragment_builder</a></b></p>

Build GraphQL queries, variables, and reusable fragments in Dart.

<br clear="left">

<a href="https://github.com/gabrimatic/persian_datetimepickers"><picture><source media="(prefers-color-scheme: dark) and (max-width: 560px)" srcset="assets/persian-pickers-dark.svg" width="640"><source media="(max-width: 560px)" srcset="assets/persian-pickers-light.svg" width="640"><source media="(prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 860px)" srcset="assets/persian-pickers-dark.svg" width="640"><source media="(min-width: 768px) and (max-width: 860px)" srcset="assets/persian-pickers-light.svg" width="640"><source media="(prefers-color-scheme: dark)" srcset="assets/persian-pickers-dark.svg"><img src="assets/persian-pickers-light.svg" width="42%" align="left" alt="A date wheel showing the Jalali date 1405/10/1"></picture></a>

<p><b><a href="https://github.com/gabrimatic/persian_datetimepickers">persian_datetimepickers</a></b></p>

Jalali (Persian) and Gregorian date and time pickers for Flutter.

<br clear="left">

<a href="https://github.com/gabrimatic/center_the_widgets"><picture><source media="(prefers-color-scheme: dark) and (max-width: 560px)" srcset="assets/center-widgets-dark.svg" width="640"><source media="(max-width: 560px)" srcset="assets/center-widgets-light.svg" width="640"><source media="(prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 860px)" srcset="assets/center-widgets-dark.svg" width="640"><source media="(min-width: 768px) and (max-width: 860px)" srcset="assets/center-widgets-light.svg" width="640"><source media="(prefers-color-scheme: dark)" srcset="assets/center-widgets-dark.svg"><img src="assets/center-widgets-light.svg" width="42%" align="left" alt="A phone layout centered in a wide window"></picture></a>

<p><b><a href="https://github.com/gabrimatic/center_the_widgets">center_the_widgets</a></b></p>

Keep mobile layouts centered and readable on larger screens.

<br clear="left">

<a href="https://github.com/gabrimatic/flutter_chrome_extension"><picture><source media="(prefers-color-scheme: dark) and (max-width: 560px)" srcset="assets/chrome-extension-dark.svg" width="640"><source media="(max-width: 560px)" srcset="assets/chrome-extension-light.svg" width="640"><source media="(prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 860px)" srcset="assets/chrome-extension-dark.svg" width="640"><source media="(min-width: 768px) and (max-width: 860px)" srcset="assets/chrome-extension-light.svg" width="640"><source media="(prefers-color-scheme: dark)" srcset="assets/chrome-extension-dark.svg"><img src="assets/chrome-extension-light.svg" width="42%" align="left" alt="An extension opening from the browser toolbar"></picture></a>

<p><b><a href="https://github.com/gabrimatic/flutter_chrome_extension">flutter_chrome_extension</a></b></p>

A Manifest V3 Chrome extension starter built with Flutter Web.

<br clear="left">

## Mac apps

Free, open-source menu bar apps for macOS.

<br clear="left">

<a href="https://github.com/gabrimatic/notchline"><picture><source media="(prefers-color-scheme: dark) and (max-width: 560px)" srcset="assets/notchline-dark.svg" width="640"><source media="(max-width: 560px)" srcset="assets/notchline-light.svg" width="640"><source media="(prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 860px)" srcset="assets/notchline-dark.svg" width="640"><source media="(min-width: 768px) and (max-width: 860px)" srcset="assets/notchline-light.svg" width="640"><source media="(prefers-color-scheme: dark)" srcset="assets/notchline-dark.svg"><img src="assets/notchline-light.svg" width="42%" align="left" alt="The MacBook notch, open as a music player"></picture></a>

<p><b><a href="https://github.com/gabrimatic/notchline"><img src="assets/icon-notchline.png" width="28" align="absmiddle" alt=""></a> <a href="https://github.com/gabrimatic/notchline">Notchline</a></b></p>

Turns the MacBook notch into an island for music, volume, battery, calendar, and a shelf for files.

<br clear="left">

<a href="https://github.com/gabrimatic/shotcard"><picture><source media="(prefers-color-scheme: dark) and (max-width: 560px)" srcset="assets/shotcard-dark.svg" width="640"><source media="(max-width: 560px)" srcset="assets/shotcard-light.svg" width="640"><source media="(prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 860px)" srcset="assets/shotcard-dark.svg" width="640"><source media="(min-width: 768px) and (max-width: 860px)" srcset="assets/shotcard-light.svg" width="640"><source media="(prefers-color-scheme: dark)" srcset="assets/shotcard-dark.svg"><img src="assets/shotcard-light.svg" width="42%" align="left" alt="A fresh screenshot in the corner, with Copy and Save As buttons"></picture></a>

<p><b><a href="https://github.com/gabrimatic/shotcard"><img src="assets/icon-shotcard.png" width="28" align="absmiddle" alt=""></a> <a href="https://github.com/gabrimatic/shotcard">Shotcard</a></b></p>

Copies every screenshot and screen recording to the clipboard and shows a card of quick actions.

<br clear="left">

<a href="https://github.com/gabrimatic/inkbar"><picture><source media="(prefers-color-scheme: dark) and (max-width: 560px)" srcset="assets/inkbar-dark.svg" width="640"><source media="(max-width: 560px)" srcset="assets/inkbar-light.svg" width="640"><source media="(prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 860px)" srcset="assets/inkbar-dark.svg" width="640"><source media="(min-width: 768px) and (max-width: 860px)" srcset="assets/inkbar-light.svg" width="640"><source media="(prefers-color-scheme: dark)" srcset="assets/inkbar-dark.svg"><img src="assets/inkbar-light.svg" width="42%" align="left" alt="A bar of actions above selected text"></picture></a>

<p><b><a href="https://github.com/gabrimatic/inkbar"><img src="assets/icon-inkbar.png" width="28" align="absmiddle" alt=""></a> <a href="https://github.com/gabrimatic/inkbar">Inkbar</a></b></p>

Select text in any app and get a bar of actions, with on-device translation and Apple Intelligence.

<br clear="left">

<a href="https://github.com/gabrimatic/dockline"><picture><source media="(prefers-color-scheme: dark) and (max-width: 560px)" srcset="assets/dockline-dark.svg" width="640"><source media="(max-width: 560px)" srcset="assets/dockline-light.svg" width="640"><source media="(prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 860px)" srcset="assets/dockline-dark.svg" width="640"><source media="(min-width: 768px) and (max-width: 860px)" srcset="assets/dockline-light.svg" width="640"><source media="(prefers-color-scheme: dark)" srcset="assets/dockline-dark.svg"><img src="assets/dockline-light.svg" width="42%" align="left" alt="Three window previews above an icon in the Dock"></picture></a>

<p><b><a href="https://github.com/gabrimatic/dockline"><img src="assets/icon-dockline.png" width="28" align="absmiddle" alt=""></a> <a href="https://github.com/gabrimatic/dockline">Dockline</a></b></p>

Window previews on the Dock and an Option-Tab window switcher, sharp even with Stage Manager.

<br clear="left">

<a href="https://github.com/gabrimatic/toolchest"><picture><source media="(prefers-color-scheme: dark) and (max-width: 560px)" srcset="assets/toolchest-dark.svg" width="640"><source media="(max-width: 560px)" srcset="assets/toolchest-light.svg" width="640"><source media="(prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 860px)" srcset="assets/toolchest-dark.svg" width="640"><source media="(min-width: 768px) and (max-width: 860px)" srcset="assets/toolchest-light.svg" width="640"><source media="(prefers-color-scheme: dark)" srcset="assets/toolchest-dark.svg"><img src="assets/toolchest-light.svg" width="42%" align="left" alt="Six tools: cut, quit guard, Hyper key, text capture, mic mute, Keep Awake"></picture></a>

<p><b><a href="https://github.com/gabrimatic/toolchest"><img src="assets/icon-toolchest.png" width="28" align="absmiddle" alt=""></a> <a href="https://github.com/gabrimatic/toolchest">Toolchest</a></b></p>

Finder cut and paste, a quit guard, a Hyper key, text capture, mic mute, Keep Awake, and more.

<br clear="left">

<a href="https://github.com/gabrimatic/switchtone"><picture><source media="(prefers-color-scheme: dark) and (max-width: 560px)" srcset="assets/switchtone-dark.svg" width="640"><source media="(max-width: 560px)" srcset="assets/switchtone-light.svg" width="640"><source media="(prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 860px)" srcset="assets/switchtone-dark.svg" width="640"><source media="(min-width: 768px) and (max-width: 860px)" srcset="assets/switchtone-light.svg" width="640"><source media="(prefers-color-scheme: dark)" srcset="assets/switchtone-dark.svg"><img src="assets/switchtone-light.svg" width="42%" align="left" alt="A keyboard with sound rising from the key being pressed"></picture></a>

<p><b><a href="https://github.com/gabrimatic/switchtone"><img src="assets/icon-switchtone.png" width="28" align="absmiddle" alt=""></a> <a href="https://github.com/gabrimatic/switchtone">Switchtone</a></b></p>

Real mechanical keyboard sounds for every key you press, placed in 3D.

<br clear="left">

## One game

<a href="https://gabrimatic.github.io/glowshift/"><picture><source media="(prefers-reduced-motion: reduce) and (max-width: 560px)" srcset="assets/glowshift-game-phone-still.webp"><source media="(prefers-reduced-motion: reduce) and (min-width: 768px) and (max-width: 860px)" srcset="assets/glowshift-game-phone-still.webp"><source media="(prefers-reduced-motion: reduce)" srcset="assets/glowshift-game-still.webp"><source media="(max-width: 560px)" srcset="assets/glowshift-game-phone.webp"><source media="(min-width: 768px) and (max-width: 860px)" srcset="assets/glowshift-game-phone.webp"><img src="assets/glowshift-game.webp" width="100%" alt="Glowshift gameplay: a cyan arrow collects sparks and dashes through red hunters."></picture></a>

<h3><a href="https://github.com/gabrimatic/glowshift"><img src="assets/icon-glowshift.png" width="28" align="absmiddle" alt=""></a> <a href="https://github.com/gabrimatic/glowshift">Glowshift</a></h3>

A neon arena game made in Godot. You can [play it in your browser](https://gabrimatic.github.io/glowshift/).

## Tools for agents

Three MCP servers and a voice agent.

<br clear="left">

<a href="https://github.com/gabrimatic/tmux-mcp"><picture><source media="(prefers-color-scheme: dark) and (max-width: 560px)" srcset="assets/tmux-mcp-dark.svg" width="640"><source media="(max-width: 560px)" srcset="assets/tmux-mcp-light.svg" width="640"><source media="(prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 860px)" srcset="assets/tmux-mcp-dark.svg" width="640"><source media="(min-width: 768px) and (max-width: 860px)" srcset="assets/tmux-mcp-light.svg" width="640"><source media="(prefers-color-scheme: dark)" srcset="assets/tmux-mcp-dark.svg"><img src="assets/tmux-mcp-light.svg" width="42%" align="left" alt="An agent and a person typing in the same terminal"></picture></a>

<p><b><a href="https://github.com/gabrimatic/tmux-mcp">tmux-mcp</a></b></p>

Persistent terminals for AI agents. You can attach to the same session, see what's happening, and take over.

<br clear="left">

<a href="https://github.com/gabrimatic/mcp-web-search-tool"><picture><source media="(prefers-color-scheme: dark) and (max-width: 560px)" srcset="assets/web-search-dark.svg" width="640"><source media="(max-width: 560px)" srcset="assets/web-search-light.svg" width="640"><source media="(prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 860px)" srcset="assets/web-search-dark.svg" width="640"><source media="(min-width: 768px) and (max-width: 860px)" srcset="assets/web-search-light.svg" width="640"><source media="(prefers-color-scheme: dark)" srcset="assets/web-search-dark.svg"><img src="assets/web-search-light.svg" width="42%" align="left" alt="A search and its three numbered sources"></picture></a>

<p><b><a href="https://github.com/gabrimatic/mcp-web-search-tool">MCP Web Search Tool</a></b></p>

Web search, page reading, and source citations for assistants.

<br clear="left">

<a href="https://github.com/gabrimatic/mcp-prose-memory"><picture><source media="(prefers-color-scheme: dark) and (max-width: 560px)" srcset="assets/prose-memory-dark.svg" width="640"><source media="(max-width: 560px)" srcset="assets/prose-memory-light.svg" width="640"><source media="(prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 860px)" srcset="assets/prose-memory-dark.svg" width="640"><source media="(min-width: 768px) and (max-width: 860px)" srcset="assets/prose-memory-light.svg" width="640"><source media="(prefers-color-scheme: dark)" srcset="assets/prose-memory-dark.svg"><img src="assets/prose-memory-light.svg" width="42%" align="left" alt="A fact saved in one session and recalled in the next"></picture></a>

<p><b><a href="https://github.com/gabrimatic/mcp-prose-memory">mcp-prose-memory</a></b></p>

Structured memory that agents can keep across sessions.

<br clear="left">

<a href="https://github.com/gabrimatic/realtime-operator"><picture><source media="(prefers-color-scheme: dark) and (max-width: 560px)" srcset="assets/realtime-operator-dark.svg" width="640"><source media="(max-width: 560px)" srcset="assets/realtime-operator-light.svg" width="640"><source media="(prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 860px)" srcset="assets/realtime-operator-dark.svg" width="640"><source media="(min-width: 768px) and (max-width: 860px)" srcset="assets/realtime-operator-light.svg" width="640"><source media="(prefers-color-scheme: dark)" srcset="assets/realtime-operator-dark.svg"><img src="assets/realtime-operator-light.svg" width="42%" align="left" alt="A spoken request opening the Notes app"></picture></a>

<p><b><a href="https://github.com/gabrimatic/realtime-operator">Realtime Operator</a></b></p>

Voice control for local tools on your computer, using the OpenAI Realtime API.

<br clear="left">

## Beyond code

I'm into photography, books, and cinema, especially film theory and storytelling. I spent two years working in bookstores.

<p><picture><source media="(prefers-color-scheme: dark) and (max-width: 560px)" srcset="assets/beyond-phone-dark.svg"><source media="(max-width: 560px)" srcset="assets/beyond-phone-light.svg"><source media="(prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 860px)" srcset="assets/beyond-phone-dark.svg"><source media="(min-width: 768px) and (max-width: 860px)" srcset="assets/beyond-phone-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/beyond-dark.svg"><img src="assets/beyond-light.svg" width="100%" alt="A lens, a shelf of books and a strip of film"></picture></p>
