### Hello, I am Drew Mercurio, an engineering leader in payments and e-commerce, based in Yardley, PA

- 👔 Most recently **Director of Engineering at Audible (Amazon)**, with 21+ years in the industry, 14 of them at Amazon/Audible
- 💬 Ask me about engineering leadership, org design and manager development, payments at global scale, operational excellence, and AI strategy for engineering orgs
- 📫 How to reach me: [LinkedIn](https://www.linkedin.com/in/andrewmercurio/) or andrew.m.mercurio[at]gmail.com
- 🛠 **Still writes code.** Everything below I designed, built, and shipped with AI assistance. Staying hands-on is what keeps my architecture reviews honest

Here are my projects:

#### 🤖 AI & agent tooling

- 🧠 **Claude Second Brain** ([code](https://github.com/drewmerc302/claude-second-brain))
  Self-installing second brain for Claude Code: an Obsidian vault the agent reads at session start and writes at session end, giving it session logs, topic notes, and memory that survives across conversations. Claude Code itself is the installer.
  Type: Developer tooling
  Keywords: *JavaScript, Claude Code, MCP, Obsidian, cross-platform*

- 🧰 **Claude Skills** ([code](https://github.com/drewmerc302/claude-skills))
  My working Claude Code environment: the agent skills, hooks, and background scripts I run every day. The parts of my AI stack that are worth stealing.
  Type: Developer tooling
  Keywords: *Shell, Claude Code, hooks, agent skills*

#### ⚙️ LLM pipelines & automation

- 📊 **Job Tracker** ([code](https://github.com/drewmerc302/jobTracker))
  End-to-end pipeline: scrapes target company career pages, dedupes, filters for EM roles with an LLM, tailors a resume and cover letter per match, then emails a digest with PDFs attached. SQLite with migrations, concurrent scrapers, and a Textual TUI on top.
  Type: Backend + TUI
  Keywords: *Python, SQLite, Textual, Anthropic API, Typst, Jinja2*

- 🧭 **Job Pilot** ([code](https://github.com/drewmerc302/jobPilot))
  Local-first job search tool that finds, ranks, and tailors matches against your resume. Everything stays on your machine.
  Type: Backend
  Keywords: *Python, Claude API, local-first*

- 📎 **Gmail Attachment Downloader** ([code](https://github.com/drewmerc302/gmail-attachment-downloader))
  Pulls every Gmail attachment into categorized local folders. Incremental runs, dry-run mode, date and sender filtering, CSV logging.
  Type: Backend
  Keywords: *Python, Gmail API, OAuth*

#### 🎸 Music & audio gear

- 🎛 **NAM A2 → A1 Converter** ([code](https://github.com/drewmerc302/nam-a2a1-converter))
  Distills Neural Amp Modeler A2 captures into GP-50-ready A1 `.nam` files. Standalone desktop converter for Windows, macOS, and Linux, with optional NVIDIA acceleration.
  Type: Desktop + ML
  Keywords: *Python, PyTorch, NAM, CUDA, cross-platform packaging*

- 🎚 **Valeton GP-50 Editor** ([code](https://github.com/drewmerc302/valeton-gp50))
  Browser-based preset editor for the Valeton GP-50 and GP-5: read, edit, reorder, rename, and write presets live over WebMIDI. SysEx protocol reverse-engineered from scratch. No vendor SDK, no backend.
  Type: Frontend + hardware protocol
  Keywords: *Python, WebMIDI, SysEx, reverse engineering*

- 🥁 **Metronome Friend** ([code](https://github.com/drewmerc302/metronomeFriend))
  Professional metronome for iOS and macOS. Precise timing, multiple time signatures, five click sounds, home screen widgets, and Siri Shortcuts.
  Type: iOS/macOS app
  Keywords: *Swift, SwiftUI, AVFoundation, WidgetKit, App Intents*

- 🎼 **Guitar Tutor** ([code](https://github.com/drewmerc302/guitarTutor))
  Interactive fretboard visualizer for chords, scales, arpeggios, and progressions. Music theory you can actually see.
  Type: Mobile
  Keywords: *TypeScript, React Native, Expo*

#### 🍎 Apple platform apps

- 🧮 **Classy-O 80** ([code](https://github.com/drewmerc302/classyo80))
  Faithful iPhone and iPad replica of the classic 8-digit desk calculator handed out in finance and consulting case interviews: truncating left-to-right math, the quirky percent key, K constants, memory, currency conversion, and cost/sell/margin keys. The engine was built test-first against every worked example in the original user's guide.
  Type: iOS/iPadOS app
  Keywords: *Swift, SwiftUI, Swift Testing, TDD, XcodeGen*

- 📹 **PauseCam** ([code](https://github.com/drewmerc302/PauseCam))
  Pause and resume video recording on iPad and iPhone, something the stock iPad Camera app can't do. Shoot multiple scenes into one continuous clip with no editing. AVAssetWriter timestamp surgery under a SwiftUI camera UI.
  Type: iOS/iPadOS app
  Keywords: *Swift, SwiftUI, AVFoundation, AVAssetWriter*

- 🌦 **wttrApp** ([code](https://github.com/drewmerc302/wttrApp))
  Weather for iOS, iPadOS, and macOS rendered as terminal-style ASCII art, inspired by wttr.in.
  Type: Frontend
  Keywords: *Swift, SwiftUI, multiplatform*

