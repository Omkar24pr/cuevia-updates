# Cuevia AI

**Prepare smarter. Practise better. Speak with confidence.**

![Platform](https://img.shields.io/badge/Platform-Windows-0078D4?logo=windows)
![AI](https://img.shields.io/badge/AI-Multiple%20Providers-0D5946)
![Privacy](https://img.shields.io/badge/Architecture-Local%20First-0D5946)

Cuevia AI is a Windows desktop AI copilot for interview preparation, mock interviews, communication improvement and authorised real-time meeting assistance. It listens to speech, understands questions, retrieves relevant personal knowledge and generates context-aware responses. It combines a dedicated workspace with a floating live assistant, so users can prepare, practise and review their progress in one application.

Developed by **Omkar Prajapati**.

[Download from Releases](../../releases) · [Installation](#installation) · [How to use](#how-to-use) · [AI configuration](#ai-configuration) · [Troubleshooting](#troubleshooting) · [Support](#support)

## Dashboard

![Cuevia AI dashboard](assets/dashboard.png)

The Home dashboard provides quick access to new sessions, mock interviews, resume uploads and previous sessions. Overview displays session counts, completed sessions, total time, questions answered, interview reports, average mock score, document count and AI response latency when available. Recent activity links to previous sessions and reports.

## Contents

- [Features](#features)
- [How it works](#how-it-works)
- [Installation](#installation)
- [AI configuration](#ai-configuration)
- [How to use](#how-to-use)
- [Practice and mock interviews](#practice-and-mock-interviews)
- [Personalisation and knowledge base](#personalisation-and-knowledge-base)
- [Languages and voices](#languages-and-voices)
- [Usage and limits](#usage-and-limits)
- [Settings and shortcuts](#settings-and-shortcuts)
- [Privacy and responsible use](#privacy-and-responsible-use)
- [Troubleshooting](#troubleshooting)
- [Support](#support)

## Features

| Feature | What it does |
| --- | --- |
| Live copilot | Listens to computer audio and optionally the microphone during a session. |
| Speech recognition | Converts speech into text for question detection and conversation context. |
| Auto AI Answer | Detects questions and generates responses while filtering small talk. |
| Manual Answer and Chat | Request an answer or type a question about the available session context. |
| Streaming responses | Displays answers as they are generated. |
| Glance mode | Shows concise key points instead of lengthy responses. |
| Humanize | Produces more natural, conversational wording. |
| Desi Mode | Generates responses in Hinglish. |
| Screen analysis | Explains authorised screenshots, code, errors, slides and documents. |
| Personalised answers | Uses selected resumes, reference documents, About Me and session instructions. |
| Project context | Retrieves relevant text and code from a connected project folder where configured. |
| Practice interviews | Offers hints, feedback and improved answers after questions. |
| Mock interviews | Simulates an interview with a timer and a final report. |
| AI interviewer | Configurable female or male voice and interviewer name. |
| Session history | Review saved transcripts, answers, notes and completed reports; export supported records. |
| Analytics | Review actual activity and practice performance through Home → Overview. |
| AI configuration | Select providers and models, configure credentials and check usage information. |
| Local profile | Personalise your workspace with your own name and background. |
| Settings and shortcuts | Configure application behaviour, audio and editable keyboard shortcuts. |
| Floating workspace | Movable, resizable assistant with answer navigation and display controls. |

## How it works

```mermaid
flowchart TD
    A[Open Cuevia AI] --> B[Configure AI provider and profile]
    B --> C{Choose workflow}
    C --> D[New interview or meeting session]
    C --> E[Guided practice]
    C --> F[Mock interview]
    D --> G[Select context and answer preferences]
    G --> H[Audio or manual question or authorised screenshot]
    H --> I[Speech recognition and question detection as needed]
    I --> J[Relevant profile and document context]
    J --> K[Selected AI model]
    K --> L[Stream answer to copilot]
    E --> M[AI interviewer asks questions]
    F --> M
    M --> N[User answers]
    N --> O{Practice or mock?}
    O -->|Practice| P[Hints and feedback]
    O -->|Mock| Q[Continue without hints]
    P --> M
    Q --> M
    P --> R[End session and review]
    Q --> R
    L --> R
    R --> S[History and overview]
```

## Installation

### Requirements

- Windows 10 or 11 is the target platform; consult the release notes for tested versions.
- A microphone for spoken practice and an available audio output device for computer audio capture.
- Internet access for cloud AI providers.
- Your own API credentials for cloud services, or a configured local Ollama installation for supported offline workflows.
- An ordinary laptop with 8 GB RAM is the design target; local models may require additional memory and processing power.

### Install Cuevia AI

1. Open the repository's [Releases page](../../releases).
2. Select the latest published Windows release and download its installer, if available.
3. Run the installer and follow the instructions.
4. Launch Cuevia AI from the Start menu or desktop shortcut if created by the installer.
5. Open **About Me** and enter your name and professional information.
6. Open **AI Configuration**, configure your provider and test the connection.
7. Check your audio devices in **Settings** before starting a session.

Only download releases from a trusted source. An unsigned installer may trigger Windows SmartScreen; verify the publisher and release checksum where provided. Do not disable Windows security protections.

> Installer filenames, release availability and supported Windows builds depend on the published release. This README does not certify that a clean-machine installation has been tested.

## AI configuration

Cuevia AI uses a bring-your-own-key approach for cloud providers. Each user configures their own credentials. The developer's key is not intended to be included in distributed builds.

| Provider | Recommended use | Setup / caveat |
| --- | --- | --- |
| Google Gemini | Everyday practice and an easy starting point | [Google AI Studio](https://aistudio.google.com/apikey); eligible models have free-tier quotas. |
| Groq | Fast responses or backup speech service | [Groq Console](https://console.groq.com/keys); model-specific rate limits apply. |
| Azure OpenAI | Configured cloud workflows and eligible student credit | [Azure Portal](https://portal.azure.com/); endpoint, deployment and access may be required. |
| OpenAI | Cloud AI and compatible speech workflows | [API keys](https://platform.openai.com/api-keys); charges may apply. |
| Anthropic Claude | Text reasoning | [Anthropic Console](https://console.anthropic.com/); configure a separate speech provider. |
| OpenRouter | Access to compatible text models | [OpenRouter keys](https://openrouter.ai/keys); configure a separate speech provider. |
| Ollama | Private, local text generation and offline practice where supported | [Ollama](https://ollama.com/); install a compatible model and configure local speech recognition for fully offline voice workflows. |

### Recommended configurations

- **New users:** Gemini with Groq as an optional backup.
- **Everyday practice:** Gemini within its available quota.
- **Authorised live sessions or heavier use:** Azure if you have a suitable deployment and available credit; Gemini as a backup if configured.
- **Private practice:** Ollama, with local speech processing if voice input is needed.

Eligible students can explore [Azure for Students](https://azure.microsoft.com/free/students/). Student credit does not guarantee access to every Azure OpenAI model or deployment.

### Add a provider

1. Open **AI Configuration** in the sidebar.
2. Choose a provider and enter your own API key (or local endpoint for Ollama).
3. Enter endpoint or deployment details if required.
4. Select a supported model.
5. Configure speech separately if your chosen provider does not support the required audio workflow.
6. Test the connection and save.
7. Select the configured model when creating a session.

Gemini, Groq, OpenAI and Azure can support multiple capabilities under a single provider credential in compatible configurations, but not every model supports speech, vision and text. Check the available model options. Claude and OpenRouter configurations described in the development notes require a separate speech service for voice sessions.

## How to use

### 1. Create a session

![Session creation form](assets/session-setup.png)

Click **New Session** on Home or in the sidebar.

| Field | Instructions |
| --- | --- |
| Session Type | Choose Interview or Meeting. |
| Company | Enter the company or organisation. |
| Position | Enter the target role. |
| Interview Language | Choose a language or Automatic. |
| AI Model | Select a configured compatible model. |
| Select Resume | Choose an uploaded resume or use the add button. |
| Reference Docs | Select relevant supporting documents. |
| Job Description | Paste the job description if available. |

Click **Continue**.

### 2. Configure answer preferences

![Answer preferences](assets/answer-preferences.png)

- **Desi Mode:** answers in Hinglish.
- **Humanize:** natural, conversational answers.
- **Start in Glance mode:** show key points for quick reading.
- **Auto AI Answer:** automatically respond to detected questions; disable it for manual control.
- **Custom Instructions:** add session-specific guidance, such as short answers, STAR format, simple explanations or a preferred programming language. About Me instructions also apply.

Click **Continue** and follow the remaining setup prompts. Check the audio sources and permissions before starting.

### 3. Use the live copilot

![Live floating copilot](assets/live-copilot.png)

The floating workspace provides listening status, audio controls, a session timer and three primary actions:

| Action | Purpose |
| --- | --- |
| Answer | Generate a response to the available question or conversation context. |
| Analyse | Analyse an authorised screen capture. |
| Chat | Type a question or request a summary of processed conversation. |
| Previous / Next | Navigate available answers. |
| Pause | Pause the relevant active operation. |
| Opacity | Adjust panel readability. |
| Clear | Clear the displayed content; use history or privacy controls for persistent deletion. |

Computer audio can capture speech from compatible calls and videos. Microphone capture is optional. The original implementation uses Ctrl+Shift+Space for push-to-talk; check your current shortcut configuration. The original speech detection waits for approximately 1.8 seconds of silence; current behaviour may depend on settings and release.

For technical questions, request simple logic, code, complexity analysis or debugging explanations. For business cases, request a structured approach, assumptions and calculations. For HR questions, use your real experience and ask for STAR-style guidance. For communication improvement, request a natural English rewrite or translation in Chat. These are examples of AI requests, not a claim that every specialised backend workflow has been independently tested.

### 4. End and review

End the session using the session controls. Open **Session History** to review saved content and available exports. Use Home → Overview → **See detailed analytics** to inspect your activity. Retention depends on your settings and session type.

## Practice and mock interviews

Open **Practice and Mock** in the sidebar. Both modes use the AI interviewer but serve different purposes.

| | Guided Practice | Mock Interview |
| --- | --- | --- |
| Goal | Learn and improve | Test readiness |
| Hints | Available | No assistance during assessment |
| Feedback | After each question | At the end |
| Improved answers | Provided during practice | Review after assessment |
| Timer | Depends on configuration | Interview timer |
| Report | Review practice feedback | Full final report |

1. Select Practice or Mock Interview.
2. Choose the role, interview settings, language and available resume or job context.
3. Select the interviewer voice and optionally customise its name.
4. Use **Hear the voice** to preview the introduction.
5. Start the interview. The introduction plays before the first question.
6. Respond using the available voice or text controls.
7. Review feedback in practice, or complete the mock without hints.
8. Open the finished report and revisit weak areas.

```mermaid
flowchart LR
    A[Choose mode and role] --> B[Select voice and language]
    B --> C[Introduction]
    C --> D[AI question]
    D --> E[Your answer]
    E --> F{Mode}
    F -->|Practice| G[Immediate feedback]
    F -->|Mock| H[Continue assessment]
    G --> I{Finished?}
    H --> I
    I -->|No| D
    I -->|Yes| J[Review report and history]
```

AI-generated feedback is guidance, not an objective hiring prediction.

## Personalisation and knowledge base

Use **About Me** to enter your name, professional background, education, skills, projects, experience and preferred answer style. The local workspace displays your name and initials rather than requiring an online login.

Use **Knowledge Base** to upload your resume and relevant reference documents. Select the appropriate files when creating a session. The app can use this context to answer questions about your background. Where project-folder integration is available, connect the relevant folder to provide code and text context.

Example custom instructions:

> Answer in simple Indian English. Keep answers concise. Use STAR for behavioural questions. Explain coding logic before code. Use only my actual experience and clearly label hypothetical examples.

Review generated answers for accuracy. Never present invented qualifications or project results as your own.

## Languages and voices

The documented language options include English, Hindi, Hinglish and Bengali. Automatic language selection is available in session setup. Desi Mode specifically requests Hinglish answers.

The AI interviewer supports a female and male voice, named Zara and David by default in the latest supplied development notes. You can customise each name. The introduction appears on screen and plays before the first question, following the selected language where supported.

Voices use Windows text-to-speech rather than a paid cloud voice service. Depending on installed voices, the application may use Heera/Ravi or Zira/David. Voice availability and pronunciation vary by Windows language packs.

The latest notes describe a silent application launch, with introductions at the beginning of Practice or Mock. Earlier notes mention Home voice-preview buttons; the current dashboard screenshot does not show them. Use the interviewer preview in the interview form. Introduction controls are documented under **Settings → Audio and speech**.

## Usage and limits

Cuevia does not require a subscription or payment workflow in the described application. Cloud providers may independently charge for usage or enforce quotas.

| Action | AI usage |
| --- | --- |
| Changing language or Desi Mode | Setting change itself does not require an AI request. |
| Translate / rewrite | Requires AI processing; may consume provider quota. |
| Auto AI Answer | Repeated requests as questions are detected. |
| Automatic write-down options, where enabled | May trigger additional requests after speech segments. |
| Windows voice playback | No cloud AI request for the voice itself. |
| Local profile editing, audio tests, shortcuts | Generally no AI request. |
| Opening saved reports and exports | Generally no new AI request unless regeneration is requested. |
| Document upload | Local upload itself may work without a key; indexing or embeddings can depend on configuration. |

Use **See my usage and limits** in AI Configuration where available, and check the provider dashboard for authoritative limits. Free-tier limits vary by model, region and account and can change. Avoid sharing API keys. Turn off automatic answering or optional write-down features during long sessions if you need to conserve quota.

Without a cloud key, local screens and saved content remain accessible. AI sessions require a working configured provider, which may be local Ollama for compatible workflows. Fully offline operation also requires local speech and any other needed processing; Ollama alone does not provide every capability.

## Settings and shortcuts

- **AI Configuration:** provider credentials, models and connection setup.
- **Settings:** audio and speech, appearance, session and privacy preferences as available.
- **How to Use:** tutorials, troubleshooting and keyboard shortcuts.
- **About Me:** personal profile and answer preferences.
- **Support:** developer contact and assistance.

Open **How to Use → Keyboard Shortcuts** to inspect or customise shortcuts where supported. Keep default shortcuts if you do not wish to change them. Check for Windows shortcut conflicts. Use the application menu for normal window visibility and session controls.

## Privacy and responsible use

- Use live assistance only with permission and in accordance with meeting or assessment rules.
- Obtain appropriate consent before capturing other people's speech or screen content.
- Cloud providers may receive audio, text, screenshots or selected document context when needed for a request. Review their privacy and retention policies.
- Local Ollama text inference does not by itself guarantee that all other application processing is offline.
- Avoid uploading confidential documents or capturing passwords, private messages or sensitive screens unnecessarily.
- Keep API credentials private and review session retention and deletion settings.
- Do not use Cuevia to misrepresent your experience or circumvent assessment monitoring.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| API connection fails | Verify key, model, endpoint, deployment, internet and provider access. |
| Quota exceeded | Check provider dashboard, wait for reset or select an authorised alternative provider. |
| No computer audio | Check output device, headset connection, volume and audio meters. |
| Microphone not detected | Check Windows microphone permissions and selected input device. |
| Questions not detected | Check audio levels, language and speech completion; try manual Answer. |
| Slow answers | Choose a faster compatible model, reduce unnecessary context and check network. |
| Screen analysis fails | Check capture permission and vision-model compatibility. |
| Voice sounds robotic | Try another installed Windows voice or language pack. |
| Incorrect personal answers | Update About Me, select the correct resume and provide explicit instructions. |
| Local model is slow | Try a smaller compatible Ollama model or use a cloud provider. |
| Shortcut does not work | Check current bindings and conflicts in How to Use. |

## Support

Use **Support** inside Cuevia AI to access the developer contact channel. When reporting a bug, include the application version, Windows version, steps to reproduce and a redacted screenshot if useful. Never include API keys or confidential session content.

Developer: **Omkar Prajapati** · [GitHub](https://github.com/Omkar24pr) · [LinkedIn](https://www.linkedin.com/in/omkar-prajapati-05810a297/)

For updates, consult the [Releases page](../../releases) or the in-app update controls where available.

---

**Cuevia AI — Listen. Understand. Respond.**

Feature availability may vary by release and configured AI provider. This documentation describes the supplied application screenshots and development notes; it does not represent an independent source-code or security audit.
