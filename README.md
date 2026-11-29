# Awesome AI Tools

**English** | [Francais](README.fr.md) | [Espanol](README.es.md) | [Chinese](README.zh-CN.md) | [Japanese](README.ja.md) | [Russian](README.ru.md)

A deeply curated, current guide to AI tools that are actually useful in late 2026. This is not a dump of every launch
announcement. Each entry explains what the tool is good at, where it falls short, how the pricing really works, and what
data-use question to ask before adopting it.

> **Verification date:** November 28, 2026. Pricing, quotas, model names and product packaging change quickly. Treat every price below as a dated snapshot and click through before making a purchase decision.

## How to use this list

Start with the job, not the model. A chatbot subscription, an image generator, an automation platform and a coding agent
solve different problems even when vendors market all of them as AI. The entries below favor tools with durable utility,
clear product surfaces, meaningful free tiers or defensible paid value.

- **Free tier** means a recurring free allowance unless the entry explicitly says trial or one-time credits.
- **Pricing reality** includes the cheapest useful paid tier when it is known, plus the hidden unit that matters:
  messages, credits, tasks, minutes, tokens or seats.
- **Data-use reality** is a prompt to inspect training, retention and permission settings. It is not legal advice and it
  is not a substitute for an enterprise contract.
- **Open source** is used precisely. Source-available licenses such as n8n are not called ordinary open source.
- The list intentionally excludes dead products, thin wrappers with no workflow value, and tools whose free tier is
  effectively unusable.

## Important late-2026 corrections

- **Windsurf is now Devin Desktop:** Windsurf became Devin Desktop in June 2026. Devin Local is the successor to
  Cascade, and the IDE now includes an Agent Command Center for local and cloud agents.
- **Mistral Le Chat is now Mistral Vibe:** Accounts and plans carried over, but current documentation and pricing use
  the Vibe name.
- **NotebookLM is now Gemini Notebook:** The product remains source-grounded, but the Google branding and plan limits
  have changed.
- **Microsoft AutoGen is archived:** Microsoft Agent Framework is the supported successor for new .NET and Python agent
  applications.
- **OpenAI Agent Builder is winding down:** OpenAI says Agent Builder and Evals become unavailable after November 30,
  2026. Use the Agents SDK for code-first workflows.
- **Flowise requires caution:** The original GitHub repository is archived after the Workday acquisition. Verify the
  current cloud service and maintenance status before adopting it.
- **Sora should not be recommended uncritically:** OpenAI deprecated or removed several older video surfaces during 2026
  product consolidation. Verify the currently supported creation surface before writing a workflow around it.
- **Ideogram no longer has a normal free tier for new users:** As of late November 2026, new accounts without a creator
  badge receive zero recurring free credits.

## Quick decision matrix

| Need | Start with | Avoid if |
|---|---|---|
| General assistant | ChatGPT, Claude or Gemini | You need strict offline or local-only processing |
| Cited web research | Perplexity plus primary-source reading | You need deep private document analysis |
| Free coding help | OpenCode, Aider, Cline or Copilot Free | You expect unlimited frontier-model use at no cost |
| Professional coding agent | Claude Code, Codex, Cursor or Copilot paid | You cannot send code to a cloud provider |
| High-end still images | Midjourney, ChatGPT images or Google image tools | You need a reliable free commercial tier |
| Local image pipelines | ComfyUI plus properly licensed models | You lack suitable GPU hardware |
| Voice generation | ElevenLabs | You cannot document voice consent |
| Video generation | Runway, Google Flow, Pika or Luma | You expect long coherent films from one prompt |
| Workflow automation | n8n, Make, Zapier or Activepieces | You have not modeled task/credit consumption |
| Private local inference | Ollama or LM Studio | You need frontier-model quality or support |

## Chat, search and general assistants

This section contains 10 tools. The order is practical, not a claim that one tool is universally best.

### ChatGPT
[Open ChatGPT](https://chatgpt.com/)

- **Best for:** General-purpose assistant, multimodal analysis, writing, coding, data work, custom workflows and agentic
  Work/Codex tasks.
- **What it is genuinely good at:** Strong product surface: web, desktop, mobile, voice, file uploads, image generation,
  memory, projects and a large integration ecosystem. The 2026 model lineup is fast and capable, but model names and
  limits change often.
- **Limits, pricing and data-use reality:** Free is useful but limited. Go is $8/month, Plus $20/month and Pro tiers
  start at $100/month; exact message caps are intentionally vague and vary by demand. Consumer content may be used for
  training unless the user disables that setting. Do not paste secrets or regulated data without an enterprise
  agreement.

### Claude
[Open Claude](https://claude.ai/)

- **Best for:** Long documents, careful writing, nuanced analysis, coding, Claude Code and multi-step project work.
- **What it is genuinely good at:** Excellent long-context reasoning, restrained writing style, artifacts, projects,
  desktop/mobile access and strong coding integration. Pro includes Claude Code, with usage shared across chat and
  coding.
- **Limits, pricing and data-use reality:** Free is constrained by rolling five-hour and weekly limits. Pro is $20/month
  or $17/month annually; Max is $100/month and Ultra $200/month with larger limits and API credits. Consumer training
  use is controllable; commercial Team, Enterprise and API usage is not used for training absent opt-in.

### Google Gemini
[Open Google Gemini](https://gemini.google.com/)

- **Best for:** Google-centric multimodal assistance, image and video generation, research, Workspace context and very
  long-context tasks.
- **What it is genuinely good at:** Deeply connected to Android, Chrome, Drive, Gmail, Docs, Google AI Studio, Gemini
  Notebook, Flow and Antigravity. Paid tiers add much larger context and media credits.
- **Limits, pricing and data-use reality:** Free is capable. AI Plus is $4.99/month, AI Pro $19.99/month and Ultra tiers
  are $99.99 or $199.99/month. Personal/free use can be reviewed and used for improvement unless the user opts out;
  business and Cloud usage has stricter data terms.

### Mistral Vibe
[Open Mistral Vibe](https://mistral.ai/)

- **Best for:** Fast European-hosted chat, work assistance, coding sessions and access to Mistral models.
- **What it is genuinely good at:** Vibe is the successor to Le Chat. It combines normal work chat and coding-oriented
  sessions, exposes connectors and sits close to Mistral Studio and the API.
- **Limits, pricing and data-use reality:** Free includes limited messages, searches, coding sessions and image
  generation. Pro is $14.99/month; Team is $24.99/user/month with a minimum team spend. API credit bundling changed in
  November 2026, so do not rely on old blog posts quoting fixed included credits.

### DeepSeek
[Open DeepSeek](https://chat.deepseek.com/)

- **Best for:** Free general chat, mathematics, code and access to strong open-weight DeepSeek models.
- **What it is genuinely good at:** The web and mobile chat remain unusually generous, and the underlying models are
  important open-weight releases. It is a practical way to test reasoning and coding behavior without a subscription.
- **Limits, pricing and data-use reality:** There is no normal consumer paid tier; availability is governed by capacity
  rather than a published quota. The paid product is the API. Treat the hosted service as unsuitable for confidential
  data, and separate model quality from jurisdiction, retention and governance concerns.

### Perplexity
[Open Perplexity](https://www.perplexity.ai/)

- **Best for:** Citation-first web research, quick source comparison, market scans and answer-engine workflows.
- **What it is genuinely good at:** Pro Search, Research reports, Comet browsing assistance, file analysis and model
  choice make it stronger for sourced research than a generic chatbot. It is not a substitute for reading primary
  sources.
- **Limits, pricing and data-use reality:** Free includes limited Pro usage. Pro is commonly shown at $17/month billed
  annually; Max is $167/month billed annually with 10,000 monthly credits and maximum Computer usage. Precise consumer
  search caps are not published and can change.

### Microsoft Copilot
[Open Microsoft Copilot](https://copilot.microsoft.com/)

- **Best for:** Windows, Edge, Microsoft 365 and enterprise-assistant scenarios.
- **What it is genuinely good at:** Consumer Copilot is convenient in Windows and Edge, while Microsoft 365 Copilot can
  ground answers in organizational email, meetings and documents when properly licensed and configured.
- **Limits, pricing and data-use reality:** A free consumer tier exists, but the useful business product is tied to
  Microsoft subscriptions and tenant controls. Pricing and packaging are unusually dependent on account type. Verify
  data residency, retention, Copilot Studio agents and Graph permissions before deployment.

### Poe
[Open Poe](https://poe.com/)

- **Best for:** Trying many third-party and community models through one subscription and simple bot interface.
- **What it is genuinely good at:** Poe is useful as a model sampler and for lightweight custom bots. It is convenient
  for comparison but adds another intermediary between the user and the model provider.
- **Limits, pricing and data-use reality:** It is subscription and credit based rather than a dependable free power-user
  tier. Rate and model availability vary. Because traffic passes through Poe, do not assume that provider-specific
  privacy settings in another app apply here.

### HuggingChat
[Open HuggingChat](https://huggingface.co/chat/)

- **Best for:** Open-model experimentation, Omni routing across many models and direct access to the Hugging Face
  ecosystem.
- **What it is genuinely good at:** Omni can route prompts across more than a hundred models and multiple providers. It
  is excellent for comparing open-weight behavior without installing anything.
- **Limits, pricing and data-use reality:** The old assumption of included monthly free inference credit is no longer
  safe. In late 2026 free users generally need purchased credits or a PRO account for meaningful provider-backed usage.
  Hugging Face PRO is $9/month and includes only a small compute credit.

### Grok
[Open Grok](https://grok.com/)

- **Best for:** X-centric real-time commentary, casual assistant use and access to xAI models.
- **What it is genuinely good at:** Grok is tightly connected to X and can be useful when public-post context matters.
  It is also appearing in other products through licensing arrangements, including Cursor's lower tiers.
- **Limits, pricing and data-use reality:** Plan packaging is entangled with X and xAI offerings and changes frequently.
  Use the official account page rather than third-party pricing posts. Public posts, account region and subscription
  level can all affect the experience.

## Image, design and visual assets

This section contains 10 tools. The order is practical, not a claim that one tool is universally best.

### Midjourney
[Open Midjourney](https://www.midjourney.com/)

- **Best for:** High-aesthetic concept art, editorial imagery, moodboards, stylized illustration and fast creative
  exploration.
- **What it is genuinely good at:** Still one of the strongest taste engines for images. Fast and Relax modes, style
  controls and web-based creation are mature. It is less attractive when exact text, strict brand control or transparent
  licensing terms are the priority.
- **Limits, pricing and data-use reality:** There is no general free trial on the website or Discord in late 2026; only
  a limited niji journey mobile-app trial remains. Basic is $10/month or $8/month annually; Relax-mode unlimited images
  start at Standard. Stealth requires Pro or Mega.

### ChatGPT image generation
[Open ChatGPT image generation](https://chatgpt.com/)

- **Best for:** Instruction-following image edits, diagrams, product mockups, multimodal iteration and images embedded
  in a broader chat workflow.
- **What it is genuinely good at:** The advantage is iterative control in context: upload references, discuss changes,
  combine text and images, then reuse the result in documents or code. It is convenient rather than a specialist high-
  volume image pipeline.
- **Limits, pricing and data-use reality:** Free access is limited; higher use belongs to Go, Plus and Pro. Usage caps
  are not stable public numbers. Business data terms depend on the ChatGPT plan, so check training and retention
  controls before uploading client material.

### Google Flow and Gemini image tools
[Open Google Flow and Gemini image tools](https://labs.google/flow/)

- **Best for:** Google's current generation models, image editing, video experimentation and credits shared across
  Google AI media surfaces.
- **What it is genuinely good at:** Flow is the creative front end for Google's media models, while Gemini exposes image
  generation and editing in the assistant. The ecosystem is moving quickly and is closely tied to Google AI
  subscriptions.
- **Limits, pricing and data-use reality:** Free Google accounts receive limited Flow credits; paid AI Plus, Pro and
  Ultra tiers increase monthly credits. Consumer prompts and generated media may be governed by consumer improvement
  settings unless using business or Cloud arrangements.

### Adobe Firefly
[Open Adobe Firefly](https://firefly.adobe.com/)

- **Best for:** Commercially cautious image generation, Adobe app integration, generative fill and brand-adjacent
  creative work.
- **What it is genuinely good at:** Firefly is strongest inside Photoshop, Illustrator and Adobe Express rather than as
  a standalone novelty. Adobe positions it for commercial use and provides content credentials in many workflows.
- **Limits, pricing and data-use reality:** A free plan with limited daily generations exists, but the exact daily
  allowance is plan and feature dependent. Paid Creative Cloud plans may include unlimited standard generations while
  premium video/audio features consume generative credits. Verify the current Adobe plan page before budgeting.

### Canva AI
[Open Canva AI](https://www.canva.com/)

- **Best for:** Non-designers producing social assets, presentations, simple brand kits, quick image edits and
  lightweight video.
- **What it is genuinely good at:** Canva's value is the whole design workflow, not just a model. Magic tools,
  templates, brand assets and collaboration make it practical for small teams.
- **Limits, pricing and data-use reality:** Free includes only a limited AI allowance and Canva does not publish one
  simple monthly number. Free video generation is limited to short silent clips; higher-quality generation and larger
  allowances require paid plans. Check whether a feature consumes standard or premium AI usage.

### Ideogram
[Open Ideogram](https://ideogram.ai/)

- **Best for:** Posters, logos, typography-heavy images and images where legible text matters.
- **What it is genuinely good at:** Historically one of the best tools for rendered text in images. It remains useful
  for graphic concepts, but the economics changed sharply for new users.
- **Limits, pricing and data-use reality:** Critical late-2026 change: new accounts without a creator badge receive zero
  recurring free credits. Eligible older accounts may keep 30 free credits per week. Plus starts at $20/month or
  $15/month annually; pay-as-you-go credits are about one cent each.

### Recraft
[Open Recraft](https://www.recraft.ai/)

- **Best for:** Vector-oriented graphics, brand systems, icon sets, product illustrations and design iteration.
- **What it is genuinely good at:** More design-tool-like than many image generators, with vector output, style
  consistency, mockups and asset editing. Useful when the output must fit an existing visual system.
- **Limits, pricing and data-use reality:** A limited free allowance may be available, but commercial use, private
  assets and heavier generation require paid plans. Exact credits and model access change often; verify the live pricing
  page before adopting it in a team workflow.

### ComfyUI
[Open ComfyUI](https://github.com/comfyanonymous/ComfyUI)

- **Best for:** Local, node-based image and video pipelines with complete control over models, samplers, LoRAs and
  custom nodes.
- **What it is genuinely good at:** ComfyUI is the power user's open interface for diffusion workflows. It can run
  locally, be scripted, reproduce pipelines and connect to a huge ecosystem of community nodes.
- **Limits, pricing and data-use reality:** The software is free and open source, but local inference has real hardware
  costs. Model licenses vary widely; open weights do not automatically mean unrestricted commercial use. You are
  responsible for model provenance, security of custom nodes and copyright compliance.

### FLUX models
[Open FLUX models](https://blackforestlabs.ai/)

- **Best for:** High-quality image generation through APIs, partner apps and local or hosted open-weight variants where
  available.
- **What it is genuinely good at:** Black Forest Labs models are a major current image ecosystem. Different variants
  target speed, quality and local deployment, and they are exposed through many third-party tools.
- **Limits, pricing and data-use reality:** Do not describe FLUX as one uniformly free product. Some weights or demos
  are accessible, while commercial API use is paid and license terms differ by model. Check the exact model card and
  provider before using output commercially.

### Leonardo AI
[Open Leonardo AI](https://leonardo.ai/)

- **Best for:** Game assets, product imagery, consistent styles, canvas editing and team-oriented generation.
- **What it is genuinely good at:** Combines model access, editing, asset management and workflow features. It is more
  production-oriented than a simple prompt box and can be useful for repeatable asset pipelines.
- **Limits, pricing and data-use reality:** There is usually a limited free allowance, but commercial quality, private
  generation, model training and team features require paid plans. Treat third-party plan summaries cautiously because
  credit packaging changes frequently.

## Coding and software agents

This section contains 10 tools. The order is practical, not a claim that one tool is universally best.

### GitHub Copilot
[Open GitHub Copilot](https://github.com/features/copilot)

- **Best for:** Inline completion, chat, code review, CLI and agent workflows inside the GitHub ecosystem.
- **What it is genuinely good at:** Best default for teams already living in GitHub. It works across major editors, has
  mature organization controls and now includes third-party agents in some plans.
- **Limits, pricing and data-use reality:** Free is limited. Pro is $10/month, Pro+ $39/month and Max $100/month;
  Business is $19/user/month and Enterprise $39/user/month. AI credits matter for chat, agent and review usage, but
  completions do not consume credits. Individual interaction data may train models unless the user opts out; Business
  and Enterprise data are not used for training.

### Cursor
[Open Cursor](https://cursor.com/)

- **Best for:** A full AI-first editor, repository-aware edits, cloud agents, Bugbot and multi-model development.
- **What it is genuinely good at:** Cursor remains a leading integrated AI IDE. The X Subscription restructured plans in
  late 2026: Plus emphasizes bundled models, while Premium and above unlock cloud agents, third-party models and heavier
  use.
- **Limits, pricing and data-use reality:** Free is limited. Plus is $8/month, Premium $30/month, Super $100/month and
  Ultra $200/month; third-party model use can bill separately. Privacy Mode prevents training by Cursor and providers
  under documented arrangements. Cloud Agents are the exception because repositories and VM snapshots must be stored.

### Claude Code
[Open Claude Code](https://claude.com/product/claude-code)

- **Best for:** Terminal, desktop, IDE, web, mobile, Slack and GitHub coding-agent workflows with strong reasoning.
- **What it is genuinely good at:** Excellent at reading real repositories, planning multi-file edits, running tests and
  explaining tradeoffs. The Claude Agent SDK allows teams to build custom agents on the same loop.
- **Limits, pricing and data-use reality:** There is no real free tier. Access requires a paid Claude plan,
  Team/Enterprise or API billing. Pro starts at $20/month, but heavy users often need Max or Ultra. Consumer training
  use is user-controllable; commercial usage is generally not used for training absent opt-in.

### OpenAI Codex
[Open OpenAI Codex](https://developers.openai.com/codex/)

- **Best for:** OpenAI coding tasks in the desktop app, CLI, IDE extension, web, cloud sandboxes and code review.
- **What it is genuinely good at:** Codex is now a family of coding surfaces rather than one CLI. Cloud execution,
  GitHub integration and task isolation are the differentiators. Local and cloud usage share plan allowances.
- **Limits, pricing and data-use reality:** Limited trial access exists on Free and Go, but Codex Cloud is not included
  with those tiers. Plus is $20/month for lighter use; serious daily use generally points to Pro tiers starting at
  $100/month. Personal data controls in ChatGPT also cover Codex when using a personal account.

### Devin Desktop and Devin Cloud
[Open Devin Desktop and Devin Cloud](https://devin.ai/)

- **Best for:** Delegating complete tickets, running local and cloud agents, managing parallel work and using the
  successor to Windsurf.
- **What it is genuinely good at:** Windsurf became Devin Desktop in June 2026. It remains a full IDE but adds the Agent
  Command Center, Kanban, Spaces and support for ACP-compatible agents. Devin Local is the successor to Cascade.
- **Limits, pricing and data-use reality:** Free has a light quota. Pro is $20/month and Max $200/month. Teams pricing
  was inconsistent across official and older materials in late 2026, so verify the live page before quoting a seat
  price. Cloud execution necessarily sends code and environment data to Devin infrastructure.

### Gemini CLI and Antigravity
[Open Gemini CLI and Antigravity](https://github.com/google-gemini/gemini-cli)

- **Best for:** Open-source terminal agent work, Google model access, large-context repository analysis and Google Cloud
  integration.
- **What it is genuinely good at:** Gemini CLI is Apache-licensed and scriptable. Antigravity is Google's newer agentic
  development environment and is tied to Google AI subscriptions and Cloud identity.
- **Limits, pricing and data-use reality:** CLI quotas depend on identity: personal accounts, AI Pro, AI Ultra and API
  keys have different daily limits. Personal/free use may collect prompts, code and outputs for improvement unless opted
  out; business and Cloud use has stricter terms. Verify product migration notes because individual Code Assist
  packaging changed in 2026.

### OpenCode
[Open OpenCode](https://opencode.ai/)

- **Best for:** Open-source terminal, desktop and mobile coding-agent workflows with provider choice.
- **What it is genuinely good at:** MIT-licensed, model-agnostic and practical. It supports local models, many hosted
  providers, some included free models and can use subscriptions such as ChatGPT Plus/Pro or Copilot where supported.
- **Limits, pricing and data-use reality:** The core product is free. Optional OpenCode Go is $10/month, Go Plus
  $40/month and Go Teams $20/member/month with a two-member minimum. Privacy depends heavily on the selected model
  provider and whether local models are used.

### Aider
[Open Aider](https://aider.chat/)

- **Best for:** Terminal pair programming, git-native edits and transparent control over model and cost.
- **What it is genuinely good at:** Apache-2.0 open source. It maps the repository, edits files, creates commits,
  supports many languages and can run lint/test loops. It is especially good for developers who want the model provider
  separated from the editing tool.
- **Limits, pricing and data-use reality:** Aider itself is free and has no paid tier; users pay their model provider.
  Since code is sent to whichever model API is configured, the privacy outcome is determined by that provider and by
  local redaction discipline.

### Cline
[Open Cline](https://cline.bot/)

- **Best for:** VS Code, CLI and JetBrains agentic coding with explicit approval gates and broad model choice.
- **What it is genuinely good at:** Apache-2.0 open source. Strong for controlled autonomous edits, browser/tool use,
  checkpoints and bring-your-own-key workflows. Enterprise options add governance rather than changing the core model.
- **Limits, pricing and data-use reality:** Free for individuals; users pay inference costs or use their own keys.
  Optional ClinePass is $9.99/month. Enterprise adds SSO, central billing, RBAC, audit and deployment controls. Privacy
  is provider-dependent.

### Zed AI
[Open Zed AI](https://zed.dev/)

- **Best for:** A fast native editor with collaborative editing and integrated AI assistance.
- **What it is genuinely good at:** Zed is attractive when editor performance matters. Its AI support is improving
  quickly and can use multiple providers, but it is not as mature a full agent ecosystem as Cursor or Claude Code.
- **Limits, pricing and data-use reality:** Editor and AI packaging should be checked on the live site. The important
  privacy question is which provider receives code and whether Zed itself stores prompts or project context. Do not
  assume local editor means local inference.

## Audio, voice and music

This section contains 6 tools. The order is practical, not a claim that one tool is universally best.

### ElevenLabs
[Open ElevenLabs](https://elevenlabs.io/)

- **Best for:** High-quality text-to-speech, voice cloning, dubbing, conversational voice and sound effects.
- **What it is genuinely good at:** The quality bar for synthetic voices, with a broad API and product suite. Voice
  cloning and multilingual output are strong, but consent, rights and disclosure are essential.
- **Limits, pricing and data-use reality:** Free includes 10,000 shared credits/month for personal use only and three
  Studio projects. Starter is $6/month; Creator $22/month adds commercial licensing and professional cloning. Roughly
  one credit per TTS character, but rates vary by model and feature.

### OpenAI Whisper
[Open OpenAI Whisper](https://github.com/openai/whisper)

- **Best for:** Local speech recognition, batch transcription, subtitles and transcription pipelines.
- **What it is genuinely good at:** Open-source and widely deployed. It is not the newest hosted speech model, but local
  execution, broad language support and a huge tooling ecosystem keep it relevant.
- **Limits, pricing and data-use reality:** Software is free; hardware and compute are the real cost. Local use is the
  privacy-friendly option. Compare accuracy and diarization needs against hosted services before building a production
  pipeline.

### Adobe Podcast Enhance
[Open Adobe Podcast Enhance](https://podcast.adobe.com/)

- **Best for:** Quick cleanup of spoken audio, especially noisy voice recordings.
- **What it is genuinely good at:** The Enhance Speech tool is extremely easy and often produces a dramatic improvement.
  It is best as a cleanup step, not a full podcast production suite.
- **Limits, pricing and data-use reality:** Free enhancement is audio-only, one file at a time, up to 30 minutes or 500
  MB, with fixed strength and one hour enhanced per day. Studio downloads are limited to 30-minute projects and two
  projects per day. Paid plans relax limits.

### Suno
[Open Suno](https://suno.com/)

- **Best for:** Generating complete songs with vocals, genre experimentation and rapid music ideation.
- **What it is genuinely good at:** Very strong for turning prompts into coherent songs quickly. Downloads, commercial
  rights and studio features depend on the plan.
- **Limits, pricing and data-use reality:** A free tier exists but is limited and generally non-commercial. Pro is
  $10/month or $8/month annually with 2,500 song credits/month and 20 song downloads; Premier and Platinum raise limits.
  Check copyright and distribution rules before commercial release.

### Udio
[Open Udio](https://www.udio.com/)

- **Best for:** Song generation, arrangement experiments and high-quality musical drafts.
- **What it is genuinely good at:** A major Suno alternative with its own sound and editing workflow. Useful for
  comparing musicality, vocals and arrangement control.
- **Limits, pricing and data-use reality:** A limited free tier exists. Standard is $10/month or $8/month annually with
  2,400 monthly credits and no three-song daily cap on shorter songs. Credit cost depends on model and duration.
  Licensing and distribution terms require care.

### Descript
[Open Descript](https://www.descript.com/)

- **Best for:** Editing podcasts and video by editing text, removing filler, clipping and transcription-driven
  production.
- **What it is genuinely good at:** The transcript-first editing model is genuinely productive for spoken-word content.
  It combines recording, transcription, editing, captions and publishing rather than being only an AI feature.
- **Limits, pricing and data-use reality:** A free plan exists with constrained transcription and export features. Paid
  plans are needed for serious production. Check minutes, export watermarking, AI-speech limits and team pricing because
  packaging changes often.

## Video generation and editing

This section contains 6 tools. The order is practical, not a claim that one tool is universally best.

### Runway
[Open Runway](https://runwayml.com/)

- **Best for:** Professional AI video generation, editing, visual effects and controlled iterative creation.
- **What it is genuinely good at:** One of the most mature AI video platforms, with generation, editing and production-
  oriented controls. Credit consumption is highly model- and duration-dependent.
- **Limits, pricing and data-use reality:** Free is a one-time 125-credit allotment, not a monthly refill. Standard is
  around $15/month or $12/month annually with 625 monthly credits; Pro and Max raise credits and parallelism. Gen-4.5
  can consume credits quickly, so test before committing.

### Pika
[Open Pika](https://pika.art/)

- **Best for:** Fast social-video generation, image-to-video, effects and rapid creative iteration.
- **What it is genuinely good at:** Pika is approachable and strong for short-form effects. It is less predictable for
  long narrative continuity than specialist professional pipelines.
- **Limits, pricing and data-use reality:** A free tier exists, but recurring free credits are limited and plan benefits
  changed in November 2026. Starter is $10/month with 600 credits; Creator $35/month and Fancy $95/month. Commercial
  licensing starts at paid tiers.

### Luma Dream Machine
[Open Luma Dream Machine](https://lumalabs.ai/)

- **Best for:** Cinematic text-to-video and image-to-video with Ray-family models and agent-assisted workflows.
- **What it is genuinely good at:** Strong motion quality and a polished creation interface. Credit costs depend heavily
  on model, resolution and duration.
- **Limits, pricing and data-use reality:** Do not assume a permanent free tier; official pricing presentation has been
  unclear. Plus is $30/month with 10,000 credits, Pro $90/month with 40,000 and Ultra $300/month with 150,000. Verify
  commercial rights per plan.

### Google Flow
[Open Google Flow](https://labs.google/flow/)

- **Best for:** Google Veo/Omni-style video creation, scene assembly and media generation tied to Google AI plans.
- **What it is genuinely good at:** Flow is a creation environment rather than just a model endpoint. It benefits from
  Google's rapid media-model releases and integration with Gemini assets.
- **Limits, pricing and data-use reality:** Free accounts receive limited daily or monthly credits depending on feature
  and region. Paid Google AI tiers raise credit allowances substantially. Consumer-generated prompts and outputs may be
  subject to consumer improvement settings.

### HeyGen
[Open HeyGen](https://www.heygen.com/)

- **Best for:** Avatar videos, localization, training content and talking-presenter generation.
- **What it is genuinely good at:** Useful when the desired output is a presenter-led business or educational video
  rather than cinematic generation. Translation and lip-sync workflows are central.
- **Limits, pricing and data-use reality:** Free or trial access is limited and often watermarked. Serious use is
  subscription-based, with limits by minutes, avatar features and team seats. Consent and likeness rights are critical;
  do not clone a person without documented permission.

### CapCut
[Open CapCut](https://www.capcut.com/)

- **Best for:** Fast editing, captions, effects, template-driven social video and lightweight AI assistance.
- **What it is genuinely good at:** The AI features sit inside a practical editor used by many creators. Auto captions,
  background removal and templates are often more valuable than text-to-video generation.
- **Limits, pricing and data-use reality:** A free tier exists, but commercial use, cloud storage, premium assets and
  some AI features require payment or are region-dependent. Review asset licensing and the privacy implications of
  uploading source footage.

## Writing, research and knowledge work

This section contains 6 tools. The order is practical, not a claim that one tool is universally best.

### Grammarly
[Open Grammarly](https://www.grammarly.com/)

- **Best for:** Grammar, tone, rewriting, workplace writing assistance and plagiarism/AI-detection workflows.
- **What it is genuinely good at:** Works across browsers and apps, making it more embedded than a destination writing
  tool. Generative writing is only one part of the product.
- **Limits, pricing and data-use reality:** Free includes grammar and spelling plus about 100 generative AI
  prompts/month. Pro includes about 2,000 prompts/month and is commonly shown at $12/month on annual billing. Enterprise
  adds unlimited prompts and controls. Text is processed by Grammarly, so review organizational data policies.

### Notion AI
[Open Notion AI](https://www.notion.com/product/ai)

- **Best for:** Workspace Q&A, drafting, meeting notes, agents and enterprise search inside Notion.
- **What it is genuinely good at:** The differentiator is context: it can use workspace pages, databases and connected
  tools rather than starting from a blank prompt. Useful for teams already standardized on Notion.
- **Limits, pricing and data-use reality:** Free and Plus include only a trial, not continuing free AI usage. Business
  is $20/seat/month and includes monthly Standard and Select AI credits. Moving existing notes into Notion has privacy
  and permission implications.

### Gemini Notebook
[Open Gemini Notebook](https://notebook.google/)

- **Best for:** Source-grounded research notebooks, synthesis, citations, audio/video overviews and study or analysis
  workflows.
- **What it is genuinely good at:** This is the successor to NotebookLM. It is strongest when you upload or connect
  sources and want answers grounded in those materials instead of open-ended chat.
- **Limits, pricing and data-use reality:** Free allows about 100 notebooks per user and 50 sources per notebook. Higher
  Google AI tiers raise notebook, source and generation limits. Large-source limits are generous but not infinite.
  Consumer data-use settings depend on the Google account type.

### Elicit
[Open Elicit](https://elicit.com/)

- **Best for:** Literature discovery, evidence extraction and systematic research workflows.
- **What it is genuinely good at:** Elicit is built around papers and evidence tables rather than casual chat. It can
  save time on screening and extraction, but results still require expert verification.
- **Limits, pricing and data-use reality:** A limited free tier is generally available, with paid plans for heavier
  extraction and systematic-review use. Do not treat extracted claims as authoritative without checking the original
  paper and context.

### Semantic Scholar
[Open Semantic Scholar](https://www.semanticscholar.org/)

- **Best for:** Free academic search, citation graph exploration, author tracking and paper discovery.
- **What it is genuinely good at:** A genuine public-good research tool with broad coverage, APIs and useful citation
  context. It is not a generative writing tool, but it is essential infrastructure for literature work.
- **Limits, pricing and data-use reality:** Free to use. API access has rate limits and some bulk or commercial use may
  require separate arrangements. It is a strong first stop before paying for AI-assisted research summarization.

### Jasper
[Open Jasper](https://www.jasper.ai/)

- **Best for:** Marketing teams producing brand-controlled campaign copy, workflows and collaborative content
  operations.
- **What it is genuinely good at:** Jasper is aimed at organizations rather than casual writing. Brand voice, campaign
  workflows and governance are more important than raw model access.
- **Limits, pricing and data-use reality:** It is primarily a paid SaaS product with trials rather than a durable free
  tier. Evaluate whether its workflow layer justifies cost compared with direct model subscriptions. Customer data terms
  depend on the plan and enterprise agreement.

## Automation, agents and infrastructure

This section contains 10 tools. The order is practical, not a claim that one tool is universally best.

### Zapier
[Open Zapier](https://zapier.com/)

- **Best for:** No-code SaaS automation, quick integration work, AI-assisted Zap building and broad app coverage.
- **What it is genuinely good at:** The largest mainstream automation ecosystem, with many integrations, tables, forms,
  chatbots and agents. It is optimized for speed and accessibility rather than low-level control.
- **Limits, pricing and data-use reality:** Free includes 100 tasks/month, two-step Zaps and 15-minute polling. AI model
  use can multiply task consumption and tool calls multiply usage. Publishing AI-by-Zapier steps with tools is
  restricted on Free. Costs can rise quickly at volume.

### Make
[Open Make](https://www.make.com/)

- **Best for:** Visual multi-step scenarios, data transformation, branching logic and operations teams that need more
  control than simple Zaps.
- **What it is genuinely good at:** Make is powerful and cost-effective for complex workflows, but its credit billing
  requires understanding operations, data size and AI token use.
- **Limits, pricing and data-use reality:** Free includes 1,000 credits/month, two active scenarios, 15-minute
  scheduling and no extra credit purchases. Most modules consume one credit; routers and error handlers consume zero.
  Verify current Core pricing directly because late-2026 sources disagreed.

### n8n
[Open n8n](https://n8n.io/)

- **Best for:** Self-hostable workflow automation, technical teams, AI agents and controlled data flows.
- **What it is genuinely good at:** n8n is powerful and extensible, with code nodes, many integrations and self-hosting.
  It is source-available rather than ordinary open source under the Sustainable Use License.
- **Limits, pricing and data-use reality:** Self-hosting is free for many internal business, personal and nonprofit-
  style uses, but resale, hosted service and some client configurations require commercial licensing. Cloud Starter is
  EUR 20/month billed annually; Pro EUR 50/month annually.

### Activepieces
[Open Activepieces](https://www.activepieces.com/)

- **Best for:** Open-core automation, self-hosting, embedded integrations and simpler Zapier-style flows.
- **What it is genuinely good at:** The core is MIT-licensed and the self-hosted community edition is unmetered. Cloud
  adds credits, hosted operations, agents, tables and enterprise controls.
- **Limits, pricing and data-use reality:** Cloud Free is $0 with 1,000 credits/month and unlimited flows. Plus is
  $20/month or $16/month annually; Team is much higher but adds projects, users, SSO and roles. Extra cloud credits are
  usage-priced.

### OpenAI Agents SDK
[Open OpenAI Agents SDK](https://openai.github.io/openai-agents-python/)

- **Best for:** Building production agent loops in Python or TypeScript with tools, handoffs, sessions, tracing and
  guardrails.
- **What it is genuinely good at:** MIT-licensed and provider-agnostic despite the OpenAI name. It supports OpenAI
  Responses/Chat Completions and many other model providers. It is the recommended code-first successor path as OpenAI
  Agent Builder winds down.
- **Limits, pricing and data-use reality:** The SDK is free; model, tool, tracing and infrastructure providers cost
  money. OpenAI Agent Builder and Evals are being wound down and become unavailable after November 30, 2026, so do not
  start new builds there.

### LangGraph
[Open LangGraph](https://github.com/langchain-ai/langgraph)

- **Best for:** Stateful agent graphs, durable execution, human-in-the-loop workflows and complex control flow.
- **What it is genuinely good at:** MIT-licensed and widely adopted for agents that need explicit state and control
  rather than a black-box autonomous loop. Strong ecosystem integration with LangChain and LangSmith.
- **Limits, pricing and data-use reality:** The framework is free. Deployment and observability are separate: LangSmith
  Developer is free with limited traces, while cloud deployment generally requires Plus or above. Budget for tracing and
  model costs in production.

### CrewAI
[Open CrewAI](https://github.com/crewAIInc/crewAI)

- **Best for:** Role-based multi-agent crews, event-driven flows and business-process prototypes.
- **What it is genuinely good at:** MIT-licensed framework with a useful mental model for collaborative agents. Flows
  provide more deterministic orchestration around agent steps.
- **Limits, pricing and data-use reality:** The framework is free and users pay model providers. CrewAI AMP Basic
  includes only a small monthly execution allowance; Enterprise is custom-priced with governance, SSO, RBAC and
  deployment options.

### Ollama
[Open Ollama](https://ollama.com/)

- **Best for:** Running open-weight language and multimodal models locally with a simple CLI and local API.
- **What it is genuinely good at:** One of the easiest ways to prototype local inference. Good for privacy-sensitive
  experiments, offline development and small internal tools, but production serving may need a different runtime.
- **Limits, pricing and data-use reality:** The software is free. Hardware, memory, quantization quality and model
  licenses determine real cost and usability. Local execution reduces third-party exposure but does not solve model
  license, security or output-quality issues.

### LM Studio
[Open LM Studio](https://lmstudio.ai/)

- **Best for:** Desktop local-model discovery, testing and a local server for developers and non-specialists.
- **What it is genuinely good at:** Polished model browser and local inference experience. Useful for evaluating models
  before committing to a production stack.
- **Limits, pricing and data-use reality:** Free for many individual uses, but license and business-use terms should be
  reviewed rather than assumed. Local inference privacy is strong if network features are understood and unnecessary
  sharing is disabled.

### OpenRouter
[Open OpenRouter](https://openrouter.ai/)

- **Best for:** One API and billing layer for many hosted models, rapid comparison and fallback routing.
- **What it is genuinely good at:** Very useful for model evaluation and resilient multi-provider applications. It
  normalizes access but adds an intermediary and sometimes different limits or data terms.
- **Limits, pricing and data-use reality:** Pay-per-use. Prices, provider routing, data retention and training policies
  can differ per model. Free models exist but often have strict rate limits or data-use conditions. Read the per-model
  privacy policy rather than assuming one policy covers all.

## Selection checklist

- Run a real task with your own data sample before paying. Benchmarks and screenshots rarely predict workflow fit.
- Measure the unit cost: credits per second of video, tasks per automation, tokens per coding session, or minutes per
  transcription.
- Check whether the free tier is recurring, a trial, or a one-time credit grant. Those are fundamentally different.
- Inspect training, retention, region, deletion and human-review settings before uploading confidential material.
- Confirm commercial-use rights for generated media and voice. Model output quality does not settle copyright or
  likeness questions.
- Prefer exportable data and standard formats when the tool becomes part of a business process.
- For teams, test permission inheritance. A tool that can read too much workspace context can create a data-leak path.
- For coding agents, require tests, diff review and a rollback path. Do not merge agent output because it looks
  confident.
- For local models, verify the model license, quantization quality, memory requirement and security of community
  extensions.
- Re-check pricing quarterly. In this market, a six-month-old pricing screenshot is often already wrong.

## License and contribution notes

This repository documentation is licensed under the terms in the LICENSE file. Contributions should add or update a tool
only when they include the practical strength, limitation, pricing unit and data-use consideration. A bare name and
marketing slogan is not enough.

Last verified: November 28, 2026. If a vendor has changed a plan, the correction should cite the official pricing or
documentation page and the date checked.
