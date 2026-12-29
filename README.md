# Awesome AI Tools

**English** | [Français](README.fr.md) | [Español](README.es.md) | [中文](README.zh-CN.md) | [日本語](README.ja.md) | [Русский](README.ru.md)

An opinionated map of AI tools that are actually useful in late 2026. This is not a directory of every product with an AI label. It is a buyer's shortlist: 78 tools, what each one is genuinely best at, what the pricing page does not make obvious, and where each tool tends to disappoint.

Last fact-check pass: **2026-11-29**. Prices are public list prices in USD unless noted, before tax, and they change often. Treat every number as a snapshot, not a permanent truth.

## How to read this list

Each entry uses the same format:

- **Actually best at**: the narrow job where the tool is strong, not the marketing category it claims.
- **Pricing reality**: free-tier usefulness, subscription starting point, credit traps, and whether API use is separate.
- **Limitation**: the weakness a vendor comparison page usually omits.

Selection rules:

1. A tool must solve a real workflow problem, not just wrap a chat prompt.
2. Free means usable free capacity, not merely a pricing page with a signup button.
3. Credit-based products are judged by what a credit buys, not by the size of the credit number.
4. Open-source tools are included when the project is still active and practical to run.
5. Retired or degraded products are called out explicitly instead of being copied forward from old listicles.

## Fast picks by job

| Job to be done | Best first choice | Best alternative | Why not just pick the famous one |
|---|---|---|---|
| General assistant | Claude Pro | ChatGPT Plus | Claude is strong for long writing and code review; ChatGPT is broader in consumer tools. |
| Web research with citations | Perplexity Pro | Gemini Notebook | Perplexity is faster for source discovery; Notebook is better when you already have the sources. |
| Day-to-day coding in an IDE | Cursor Premium | GitHub Copilot Pro | Cursor is more agentic; Copilot is cheaper and more tightly integrated with GitHub. |
| Terminal-first repo work | Claude Code | Aider | Claude Code has stronger managed ergonomics; Aider is open and model-agnostic. |
| No-code app prototype | Lovable | Bolt.new | Both can produce demos quickly, but production hardening still requires engineering. |
| Image aesthetics | Midjourney | Leonardo.Ai | Midjourney still has strong taste; Leonardo gives more workflow controls and model choice. |
| Text inside images | Ideogram | Recraft | Ideogram is the safer first test for legible typography. |
| Production video generation | Runway | Google Flow | Runway is a creative suite, not just a model; Flow is attractive if already paying for Google AI. |
| Business avatar videos | HeyGen | Synthesia | HeyGen is faster for creator-style output; Synthesia is stronger for training and governance. |
| Voice quality | ElevenLabs | Murf | ElevenLabs is the quality benchmark, but minute and credit costs can dominate a budget. |
| Music generation with export rights | Suno paid plan | Udio only if in-app playback is enough | Udio downloads were disabled during its label-transition period, a decisive practical limitation. |
| Meeting transcription | Otter.ai or Fathom | Fireflies.ai | Pick based on calendar and CRM integrations, not transcription claims alone. |
| Visual automation | n8n self-hosted | Make | n8n is more developer-friendly and self-hostable; Make is easier for operations teams. |
| Business agent delegation | Lindy | Relevance AI | Lindy is easier to start; Relevance gives more explicit action and vendor-cost separation. |
| Local model running | Ollama | LM Studio or Open WebUI | Ollama is the simplest server layer; Open WebUI is the friendlier multi-user front end. |

## The 2026 pricing reality

| Pricing pattern | Examples | What to check before paying |
|---|---|---|
| Flat subscription with soft caps | ChatGPT, Claude, Gemini, Copilot | "Unlimited" often means abuse-guarded or rate-limited, not literally unlimited. |
| Credits that map poorly to output | Runway, Luma, Pika, HeyGen, Synthesia | Calculate cost per finished minute after failed generations and iteration, not per credit. |
| Seats plus usage | Figma, Notion, Lindy, Relevance AI | A cheap seat can become expensive once agents or credits are used heavily. |
| API pass-through or BYOK | Gumloop, Relevance AI, LangGraph, CrewAI | The platform fee is not the model bill. Ask whether model cost is marked up. |
| Free open-source software | Aider, Continue, ComfyUI, Ollama | The software is free; GPUs, electricity, model hosting, and maintenance are not. |
| Enterprise-only pricing | AlphaSense, Writer Enterprise, Synthesia Enterprise | Expect annual contracts, procurement, and minimum commitments. |

## 1. General assistants and answer engines

- **[ChatGPT](https://chatgpt.com/)** - Broad consumer assistant for writing, analysis, coding help, images, files, voice, and agent-style work.
  - Actually best at: Being the default generalist when one subscription must cover many unrelated tasks.
  - Pricing reality: Free tier; Plus is $20/month; Pro tiers are $100, $200, and $500/month; API usage is separate.
  - Limitation: Model and feature access change frequently, and the best reasoning or coding capacity is concentrated in expensive tiers.

- **[Claude](https://claude.com/)** - Assistant strong at long-form writing, careful reasoning, document work, and coding workflows.
  - Actually best at: Editing complex documents, reasoning through tradeoffs, and producing code that is easier to review.
  - Pricing reality: Free tier; Pro is $20/month monthly or $17/month annual; Max is $100/month; Ultra is $200/month; API is separate.
  - Limitation: Usage is still windowed, so heavy all-day work can push users from Pro into Max or Ultra.

- **[Gemini](https://gemini.google.com/)** - Google's assistant across web, mobile, Workspace, search, images, video, and developer tools.
  - Actually best at: Work already centered in Gmail, Docs, Drive, Android, and Google Search.
  - Pricing reality: Free tier; Google AI Plus is $4.99/month, Pro is $19.99/month, Ultra is $99.99 or $199.99/month depending on usage level.
  - Limitation: Feature availability varies sharply by country, account type, age verification, and Workspace administrator settings.

- **[Microsoft Copilot](https://copilot.microsoft.com/)** - Microsoft's assistant for consumers and for Microsoft 365 work data.
  - Actually best at: Drafting and analysis inside Word, Excel, PowerPoint, Outlook, and Teams when the organization already lives in Microsoft 365.
  - Pricing reality: A free consumer version exists; meaningful app integration is tied to Microsoft 365 Personal, Premium, or business licenses rather than a simple standalone Copilot fee.
  - Limitation: Licensing is confusing, some AI benefits apply only to the subscription owner, and advanced agents can be metered separately.

- **[Seb AI](https://sebaioffical.lovable.app)** — Free AI chat, no sign-up, with tools and reasoning; trained by Seb AI Inc. (URL spelling intentional)
  - Actually best at: Free chat with a choice of models, plus API access.
  - Pricing reality: Free S1 Mini, S1, S1 Pro, S2 Coder and S3; premium S4 and S4.1.
  - Limitation: Newer, smaller provider than the major assistants.
- **[Perplexity](https://www.perplexity.ai/)** - Answer engine built around cited web research rather than a blank chat box.
  - Actually best at: Fast source discovery, comparison research, market scans, and questions where citations matter.
  - Pricing reality: Free tier; Pro starts at $17/month billed annually; Max starts at $167/month billed annually; API is separate.
  - Limitation: Citations reduce but do not eliminate hallucination, and deep research quality still depends on source quality.

- **[Mistral Vibe](https://mistral.ai/)** - Mistral's assistant and coding product, successor to the Le Chat branding.
  - Actually best at: A lower-cost general assistant with European provider optionality and access to Mistral models.
  - Pricing reality: Free tier; Pro is $14.99/month; Team is $24.99/user/month; verified students have a discounted Pro offer.
  - Limitation: The ecosystem of connectors, memory, and enterprise controls is younger than OpenAI, Google, or Microsoft.

- **[Poe](https://poe.com/)** - Multi-model consumer hub that exposes many third-party chat, image, video, and audio bots through one points system.
  - Actually best at: Comparing model behavior without maintaining separate subscriptions and API keys.
  - Pricing reality: Free daily points; paid plans run roughly $4.99 to $249.99/month depending on point volume; unused points often do not roll over.
  - Limitation: A subscription is not unlimited access to every model; expensive media bots can drain points quickly.

- **[WebGPT](https://gptweb.ru/)** - Russian-language hosted assistant with GPT, Claude, Gemini, and DeepSeek in one web interface, alongside image and video generation.
  - Actually best at: Comparing responses from several model providers in one browser workflow with billing in rubles and Russian card or SBP support.
  - Pricing reality: The [public pricing page](https://gptweb.ru/#pricing) lists five messages per day on basic models for free; paid plans start at 490 RUB/month (checked 2026-11-30).
  - Limitation: The free plan is limited to basic models, and the [privacy policy](https://gptweb.ru/policy) says prompts can be sent to third-party model providers.

- **[DeepSeek](https://www.deepseek.com/)** - Low-cost model provider with a free consumer chat and prepaid developer API.
  - Actually best at: Price-sensitive experimentation, high-volume API tests, and reasoning tasks where marginal cost matters.
  - Pricing reality: Consumer chat is free; API is prepaid token billing, with deepseek-flash far cheaper than frontier flagship APIs.
  - Limitation: Data governance, regional compliance, content controls, and enterprise assurances require more diligence than with a local or enterprise vendor.

- **[Grok](https://grok.com/)** - xAI assistant bundled with the broader X Subscription and, unusually, Cursor coding usage.
  - Actually best at: Users who want Grok, X features, and Cursor-model usage under one bill.
  - Pricing reality: Free tier; Plus $8/month, Premium $30/month, Super $100/month, Ultra $200/month; third-party models in Cursor are billed separately.
  - Limitation: The bundled pricing is attractive only if you actually use several parts of the bundle; otherwise it is hard to compare cleanly.

- **[HuggingChat](https://huggingface.co/chat/)** - Hugging Face's chat interface for open models, including Omni routing across multiple providers.
  - Actually best at: Comparing open-weight model behavior without installing local infrastructure.
  - Pricing reality: Free accounts no longer receive recurring included inference credits in current documentation; PRO is $9/month and includes only $2 of compute credits.
  - Limitation: It is not an unlimited flat chatbot subscription; model provider, latency, context length, and cost can vary from one message to the next.

- **[Orkas](https://orkas.ai/)** - Desktop AI workspace for macOS and Windows that combines research, writing, and file-based work.
  - Actually best at: Turning project documents and a source brief into an editable report or presentation.
  - Pricing reality: The app is free to download with welcome credits. Hosted models and services use credits, and your own provider may bill for usage. [Official pricing](https://orkas.ai/pricing/), checked December 3, 2026.
  - Limitation: Included official-model access depends on the account, sign-in, and available credits.

## 2. Coding, app building, and software agents

- **[Cursor](https://cursor.com/)** - AI-first code editor built around agentic editing, repo context, inline help, and model choice.
  - Actually best at: Daily professional coding where an agent edits multiple files but the developer still reviews every diff.
  - Pricing reality: Free tier; Plus $8/month, Premium $30/month, Super $100/month, Ultra $200/month; third-party model usage can cost extra.
  - Limitation: Cost is now tied to changing usage pools and model routing, so heavy users need weekly budget monitoring.

- **[Claude Code](https://claude.com/product/claude-code)** - Anthropic's terminal and IDE coding agent for real repositories.
  - Actually best at: Multi-step implementation, refactoring, test repair, and explanation in existing codebases.
  - Pricing reality: Included in Claude paid plans subject to usage limits; heavier all-day use pushes toward Max or Ultra; direct API usage is separate.
  - Limitation: It can burn through a session allowance on large repos, and it still needs explicit tests and review gates.

- **[OpenAI Codex](https://openai.com/codex/)** - OpenAI's coding agent across desktop, CLI, IDE extension, web, and cloud tasks.
  - Actually best at: Delegating repo tasks that continue in cloud environments while the developer works elsewhere.
  - Pricing reality: Included in ChatGPT plans, but meaningful cloud and high-volume usage belongs to Plus, Pro, Business, or credit-based enterprise arrangements; Plus is $20/month and Pro starts at $100/month.
  - Limitation: Local messages, cloud chats, and ChatGPT Work can share plan allowances, and exact limits vary by model, speed, plan, and abuse guardrails.

- **[GitHub Copilot](https://github.com/features/copilot)** - GitHub-native completion, chat, review, CLI, and agent features.
  - Actually best at: Teams standardized on GitHub that want procurement, policy controls, and IDE support in one place.
  - Pricing reality: Free tier; Pro $10/month, Pro+ $39/month, Max $100/month, Business $19/user/month, Enterprise $39/user/month; usage is metered through AI credits.
  - Limitation: Completions are included, but advanced models and cloud-agent work consume credits, so the seat price is not the full cost.

- **[Devin Desktop](https://devin.ai/)** - The former Windsurf IDE, now positioned inside Cognition's Devin agent ecosystem.
  - Actually best at: Managing multiple local or cloud coding agents from one command center rather than using a simple autocomplete plugin.
  - Pricing reality: Free tier; Pro $20/month; Max $200/month; extra usage can be billed at API pricing and team packaging has changed during the transition.
  - Limitation: The Windsurf-to-Devin transition creates plan and naming confusion; verify what quota a legacy account actually has.

- **[Aider](https://github.com/Aider-AI/aider)** - Open-source terminal pair programmer that edits git repositories through many model providers.
  - Actually best at: Developers who want transparent diffs, local control, model choice, and no editor lock-in.
  - Pricing reality: Apache-2.0 software is free; you pay the model API or local inference cost.
  - Limitation: Repository activity slowed in 2026 compared with the fastest-moving commercial agents, so test maintenance status before standardizing a team on it.

- **[Continue](https://www.continue.dev/)** - Open-source copilot extension for VS Code and JetBrains with configurable models and context providers.
  - Actually best at: Teams that want an open, hackable coding assistant layer rather than a closed IDE.
  - Pricing reality: Core open-source extension is free under Apache-2.0; model inference, hosted hub features, and team infrastructure can cost money.
  - Limitation: Flexibility means more setup work; out-of-the-box agent quality depends heavily on the selected model and configuration.

- **[Amp](https://ampcode.com/)** - Sourcegraph's coding agent product, built around threads, tools, and sharable agent work.
  - Actually best at: Developers who like terminal-native agents but also need team sharing and flexible token sources.
  - Pricing reality: Hobby is free with BYOK or pay-as-you-go hosted usage; Individual starts at $20/month; teams have no extra seat charge beyond member plans and usage.
  - Limitation: New concepts such as hosted orbs and always-on boxes introduce another cost surface beyond ordinary chat tokens.

- **[Replit](https://replit.com/)** - Browser development environment with AI app building, hosting, databases, and collaboration.
  - Actually best at: Getting a small working web app online without first assembling local tooling, hosting, and deployment.
  - Pricing reality: Core is about $20/month with included credits; Pro is about $100/month for heavier commercial builds; AI work beyond free modes is effort-priced.
  - Limitation: Easy demos can become expensive to iterate, and complex production systems eventually need conventional engineering discipline.

- **[v0](https://v0.app/)** - Vercel's AI builder for web interfaces and full-stack application scaffolding.
  - Actually best at: React, Next.js, shadcn-style interfaces, and rapid iteration close to a Vercel deployment.
  - Pricing reality: Free includes limited daily messages; Plus is $30/user/month; Business is $100/user/month; usage is token-metered by model.
  - Limitation: It is most compelling inside the Vercel ecosystem; backend correctness, auth edge cases, and data modeling still need review.

- **[Lovable](https://lovable.dev/)** - AI app builder aimed at fast-moving teams and less-technical founders.
  - Actually best at: Turning a product idea into a clickable, hosted, database-backed prototype with collaboration features.
  - Pricing reality: Free grants are limited; Pro starts at $25/month and Business at $50/month, with credits used for both building and running apps.
  - Limitation: Credits cover generation and cloud operation, so a successful app can keep consuming budget after the build is finished.

- **[Bolt.new](https://bolt.new/)** - Browser-based AI builder for websites, web apps, and mobile apps.
  - Actually best at: Fast prototypes where hosting, database, and iteration are bundled into one simple workflow.
  - Pricing reality: Free has daily and monthly token limits; Lite has been offered at $9/month; Pro starts around $25/month; Teams around $30/member/month.
  - Limitation: Token allowances measure model work, not finished business value, and experimental model modes can change or disappear.

- **[Google Antigravity](https://antigravity.google/)** - Google's agent-first development platform spanning app, CLI, IDE extensions, browser use, and background agents.
  - Actually best at: Multi-agent coding workflows for developers already using Gemini models or Google Cloud.
  - Pricing reality: Individual baseline access is free with a weekly quota; higher quotas come through Google AI Pro or Ultra, and business access is tied to Google Cloud packaging.
  - Limitation: Gemini CLI is being transitioned into Antigravity for consumers, while enterprise access follows different terms, so documentation from before mid-2026 is often stale.

## 3. Writing, knowledge, and workplace productivity

- **[Grammarly](https://www.grammarly.com/)** - Writing correction, rewrite, tone, plagiarism, and organizational style tooling.
  - Actually best at: High-volume business writing where consistency and correctness matter more than dramatic generation.
  - Pricing reality: Free tier; Pro is $30/member/month monthly or $144/member/year; Enterprise is sold through the Superhuman suite.
  - Limitation: It is expensive if used only as a spelling checker, and generated rewrites can flatten a distinctive voice.

- **[Jasper](https://www.jasper.ai/)** - Marketing AI platform with brand voice, campaign workflows, agents, and governance.
  - Actually best at: Marketing teams that need on-brand variations across channels rather than one-off copy generation.
  - Pricing reality: Pro is $69/month monthly or $59/month annual for one seat; Business is custom, commonly annual, with some advanced usage metered by credits.
  - Limitation: A general assistant can imitate simple copy tasks, so Jasper only makes sense when brand controls and workflow scale justify the premium.

- **[Copy.ai](https://www.copy.ai/)** - Go-to-market AI platform for chat, sales, marketing, enrichment, and automated workflows.
  - Actually best at: Repeatable GTM workflows such as account research, outbound drafting, and lead processing.
  - Pricing reality: Chat is $29/month for 5 seats; serious workflow plans jump to roughly $1,000/month and up billed annually.
  - Limitation: The cheap chat tier is not the automation platform; evaluate credits and workflow volume before assuming it is a low-cost tool.

- **[Lead Scorer](https://lead-scorer.com/mcp-server)** - Connects AI agents to a shared B2B marketing and sales workspace over OAuth MCP.
  - Actually best at: Using the same workspace to follow market conversations, plan and schedule approved LinkedIn content, qualify prospects, and track opportunities through closing.
  - Pricing reality: The core CRM and standard MCP access are free with an account. Pro starts at €99/month. Some enrichment and scoring operations use credits.
  - Limitation: Content Studio is in early access. Workspace access requires authentication and paid operations remain subject to the workspace plan.

- **[Writer](https://writer.com/)** - Enterprise AI writing and agent platform with brand, compliance, knowledge, and model controls.
  - Actually best at: Regulated or brand-sensitive organizations that need governed AI output across many teams.
  - Pricing reality: Starter is a limited self-serve team plan; Enterprise is custom and uses credits for model and agent consumption.
  - Limitation: Enterprise implementation is the product; small teams may find the platform heavier and costlier than their writing problem.

- **[Lex](https://lex.page/)** - AI-assisted writing environment for essays, articles, and thoughtful long-form drafting.
  - Actually best at: Writers who want AI embedded in the document rather than a separate chat window.
  - Pricing reality: Freemium product with paid tiers for heavier AI use; exact limits and prices change, so compare the cost against a general assistant subscription.
  - Limitation: It improves drafting flow, but it does not replace research, taste, or fact checking.

- **[Sudowrite](https://www.sudowrite.com/)** - Fiction-writing assistant for scene generation, revision, sensory detail, outlines, and character development.
  - Actually best at: Novelists and screenwriters who want genre-aware ideation rather than generic marketing copy.
  - Pricing reality: Subscription tiers are based on monthly AI credits; no meaningful permanent free tier beyond trial-style access.
  - Limitation: Long fiction still requires structural control, continuity editing, and taste; generated prose can become melodramatic or repetitive.

- **[Notion AI](https://www.notion.com/product/ai)** - AI inside Notion for search, meeting notes, database autofill, agents, and workspace knowledge.
  - Actually best at: Teams whose source of truth already lives in Notion and want AI grounded in those pages.
  - Pricing reality: Free and Plus include only a trial; meaningful AI is bundled into Business at about $20/member/month annual, with monthly credits and paid top-ups.
  - Limitation: Credits are split into types and do not roll over, so a cheap workspace seat does not imply unrestricted agent use.

- **[Gemini Notebook](https://notebook.google/)** - Google's source-grounded research notebook, formerly known as NotebookLM.
  - Actually best at: Summarizing, questioning, and synthesizing a fixed corpus of PDFs, docs, links, and notes with citations back to sources.
  - Pricing reality: Free access exists; higher source and feature limits come through Google AI Plus, Pro, Ultra, or qualifying Workspace plans.
  - Limitation: It is strongest inside a bounded source set; it is not a full web-wide answer engine or a replacement for reading primary material.

- **[DeedArc Case Assistant](https://deedarc.com/security/)** - Source-linked document search inside a UK limited company’s property bridging finance case.
  - Actually best at: Finding and opening the original passages behind answers drawn from text and images in case attachments.
  - Pricing reality: DeedArc charges borrowers no broker fee. The lender pays DeedArc if the loan funds, and lender interest and fees are separate. [Published fees](https://deedarc.com/help/#fees), checked December 4, 2026.
  - Limitation: It requires a signed-in DeedArc case and searches files attached to that case. The lender makes credit decisions.

- **[GoatHub 58q8](https://www.58q8.com/compare)** - AI tool selection checker that verifies free quota, watermark, commercial-use terms, and direct access from China field by field before you pay, with 24 workflow scene packs and a 16-dimension no-score comparison.
  - Actually best at: The pre-purchase check for Chinese creators and small teams: is the free tier actually usable, does output carry a watermark, can it be used commercially, and does it work from China without extra network setup. Deep-verified facts cover 30 tools (10 confirmed direct-from-China), each tied to official sources with a check date.
  - Pricing reality: Free to use, no account needed for the comparison, scene, and China-direct pages. Checked December 29, 2026.
  - Limitation: The interface is Chinese-first, and the deep-verified set is deliberately small (30 tools) rather than exhaustive, so it complements rather than replaces checking a vendor's own pricing page.

## 4. Research and scientific literature tools

- **[Elicit](https://elicit.com/)** - AI research assistant for literature search, extraction, systematic review, and research reports.
  - Actually best at: Turning a research question into a paper corpus, comparison table, and first-pass evidence extraction.
  - Pricing reality: Basic is free with limited agent usage; Plus starts around $11/user/month annual, Pro around $49/user/month annual, with usage pooled monthly.
  - Limitation: Extraction errors are common enough that systematic reviews still require human verification and documented screening decisions.

- **[Consensus](https://consensus.app/)** - Scientific answer engine that surfaces claims and evidence from academic papers.
  - Actually best at: Quick evidence scans for questions in health, psychology, education, and social science.
  - Pricing reality: Free usage is limited; paid plans unlock higher search, analysis, and export allowances.
  - Limitation: A paper count is not evidence quality; small or poorly controlled studies can look equally authoritative in a summary.

- **[Scite](https://scite.ai/)** - Citation analysis tool that classifies whether papers support, mention, or contrast cited claims.
  - Actually best at: Checking how a claim has been received by later literature instead of counting raw citations.
  - Pricing reality: Primarily a paid institutional and individual subscription product; trial access is limited.
  - Limitation: Citation classification is imperfect and less useful in very new or sparsely cited research areas.

- **[Semantic Scholar](https://www.semanticscholar.org/)** - Free academic search engine with AI-assisted summaries, citation graphs, and author pages.
  - Actually best at: Broad, no-cost discovery across computer science, biomedicine, and adjacent fields.
  - Pricing reality: Free; operated as a nonprofit research project, with API access subject to rate limits.
  - Limitation: Coverage and metadata quality vary by field, and automated summaries are not substitutes for reading methods sections.

- **[SciSpace](https://scispace.com/)** - Paper reading and literature workflow tool with explanations, chat, extraction, and writing support.
  - Actually best at: Making dense papers more approachable for students and interdisciplinary researchers.
  - Pricing reality: Freemium; paid plans expand paper chat, extraction, and advanced research limits.
  - Limitation: Explanations can oversimplify equations, assumptions, and statistical caveats if prompts are too broad.

- **[AlphaSense](https://www.alpha-sense.com/)** - Enterprise market intelligence platform using AI search across filings, transcripts, research, and business content.
  - Actually best at: Finance, strategy, and corporate intelligence teams that need licensed premium content and audit-friendly search.
  - Pricing reality: Enterprise sales only; expect annual contracts rather than self-serve monthly pricing.
  - Limitation: Overkill for individual research, and the value depends heavily on which expensive content sources are included.

## 5. Image generation and design

- **[Midjourney](https://www.midjourney.com/)** - High-aesthetic image and short-video generation service with a strong community style feedback loop.
  - Actually best at: Art direction, concept exploration, cinematic imagery, and visual styles that need taste rather than exact brand control.
  - Pricing reality: Basic $10/month or $8/month annual; Standard $30/month or $24 annual; Pro $60/month or $48 annual; Mega $120/month or $96 annual.
  - Limitation: Relax mode and privacy are tier-dependent; Stealth is only on Pro and Mega, so client-confidential work is not cheap.

- **[Ideogram](https://ideogram.ai/)** - Image generator especially known for legible typography, posters, logos, and design-like compositions.
  - Actually best at: Text-in-image rendering, ad concepts, book covers, thumbnails, and graphic layouts.
  - Pricing reality: New accounts generally need paid credits or a subscription; Plus is $20/month or $15/month annual, Pro $60/month or $42/month annual.
  - Limitation: Typography is better than competitors but still not reliable enough to skip manual inspection, especially for brand names.

- **[Adobe Firefly](https://www.adobe.com/products/firefly.html)** - Adobe's generative AI layer across Firefly, Photoshop, Illustrator, Express, and video/audio features.
  - Actually best at: Commercial design workflows that need integration with Adobe creative tools and enterprise licensing.
  - Pricing reality: Free users get limited generations; paid Creative Cloud and Firefly plans include monthly generative credits, with add-on credit packs for heavy use.
  - Limitation: Credit consumption varies by model, resolution, and modality, making simple cost-per-image comparisons difficult.

- **[Canva](https://www.canva.com/)** - Mass-market design suite with templates, brand kits, editing, presentations, video, and AI creation tools.
  - Actually best at: Non-designers producing social, sales, education, and internal visual assets quickly.
  - Pricing reality: Free is useful; Pro is about $144/year for one person; Business is about $250/year/person; advanced AI allowances and AI Pass cost extra.
  - Limitation: AI usage is a shared allowance across Standard, Premium, and Ultra tools, so heavy generation can require top-ups even on paid plans.

- **[Recraft](https://www.recraft.ai/)** - Design-oriented image model and editor with strong vector, style, brand, and layout control.
  - Actually best at: Vector assets, icon sets, brand-consistent image families, and production graphics rather than pure fantasy art.
  - Pricing reality: Free tier exists; Basic starts at $12/month, Pro starts at $20/month with more credits; API pricing is per image or operation.
  - Limitation: Credits and API units are not the same mental model as unlimited generation; vector and pro modes cost more.

- **[Leonardo.Ai](https://leonardo.ai/)** - Creative platform spanning image, video, custom models, asset pipelines, and API generation.
  - Actually best at: Game assets, product concepts, consistent style exploration, and creators who want many models in one interface.
  - Pricing reality: Free tier; Essential starts at $12/month, Premium $30/month, Ultimate $60/month; team plans and API usage are separate.
  - Limitation: Unlimited relaxed generation applies only to selected models and can be queued or slowed under demand.

- **[Photoroom](https://www.photoroom.com/)** - Product-photo and commerce visual tool for background removal, AI scenes, fashion models, ads, and batch workflows.
  - Actually best at: E-commerce sellers who need large volumes of clean product visuals rather than general art generation.
  - Pricing reality: Free is non-commercial and limited; Pro starts around $7.50/month annual, with Max and Ultra tiers for video, export volume, and 4K.
  - Limitation: App subscriptions do not include API usage, and each workspace or Space can require its own plan.

- **[Figma AI](https://www.figma.com/ai/)** - AI assistance embedded in Figma design, FigJam, Make, and product-design workflows.
  - Actually best at: Product teams that already use Figma and want AI close to components, prototypes, and handoff.
  - Pricing reality: Starter includes limited monthly AI credits; Professional full seats are $16/month plus included credits, with add-on AI credit subscriptions for heavier use.
  - Limitation: Seat type determines credit allowance, and heavy agentic generation can make AI add-ons a separate recurring cost.

- **[ComfyUI](https://github.com/comfyanonymous/ComfyUI)** - Open-source node-based interface for building image, video, and multimodal generation pipelines.
  - Actually best at: Technical creators who need reproducible pipelines, custom nodes, control models, and local experimentation.
  - Pricing reality: GPL-3.0 software is free; local GPUs, cloud GPUs, model storage, and maintenance are the real costs.
  - Limitation: Steep learning curve, fragile dependency chains, and workflow files that may break when custom nodes change.

- **[Nor Canvas](https://norcanvas.com/)** - Hosted infinite-canvas workbench for generating, connecting, and recombining images, text, and short videos.
  - Actually best at: Creators who want image, text, and short-video generation on one canvas without bringing their own model API keys.
  - Pricing reality: New accounts receive 100 welcome credits. English pages sell prepaid USD packs that do not auto-renew; 30-day packs are $7.99 / $14.99 / $59.99, and 365-day packs are $5.99 / $14.99 / $53.99. Chinese pages have a separate CNY price list.
  - Limitation: Sign-in is required to generate. This is a preview site embedding the MIT-licensed Infinite Canvas workbench; it is not an official Infinite Canvas or Kunrou AI product, and there is no official public GitHub repository.
- **[Kite](https://kite.new/)** - UI design canvas that AI agents and a team share: Claude, ChatGPT, Cursor or Codex connect through a hosted MCP server and draw editable frames, text, components and auto layout.
  - Actually best at: Letting coding agents draft real, editable screens your team then refines in the same file, and copying frames out as HTML, React or Tailwind.
  - Pricing reality: Free plan with unlimited editors, 3 files and 200 agent actions a day (no AI credits; agents run on your own Claude/ChatGPT/Cursor plan). Pro $16 per editor/month billed yearly or $20 monthly.
  - Limitation: Young product with a smaller plugin and template ecosystem than Figma; it does not generate images itself.


## 6. Video generation, avatars, and editing

- **[Runway](https://runway.com/)** - Creative AI video suite combining multiple generation models, editing, upscaling, audio, and production workflows.
  - Actually best at: Professional creative iteration where a team needs generation plus editing assets in one workspace.
  - Pricing reality: Free has a one-time 125 credits; Standard starts at $12/month or $8.40/month annual, Pro $28/month or $19.60 annual, Max $76/month or $53.20 annual.
  - Limitation: Credit estimates on the pricing page are for ideal single-model use; iteration, upscaling, and failed takes materially raise cost per finished minute.

- **[Google Flow](https://labs.google/flow/)** - Google's AI filmmaking studio using Veo, Gemini Omni, image models, scenes, and creative direction tools.
  - Actually best at: Cinematic clips and image-to-video workflows for users already inside the Google AI ecosystem.
  - Pricing reality: Non-subscribers get limited daily credits; Google AI Pro adds about 1,000 monthly Flow credits, while Ultra adds 10,000 or 25,000 depending on tier.
  - Limitation: Model availability, region, age verification, retirement dates, and credit costs change quickly; check the model picker before every project.

- **[Kling AI](https://kling.ai/)** - Video generation platform from Kuaishou with strong motion, image-to-video, and multiple quality tiers.
  - Actually best at: Dynamic shots, character motion, and stylized clips where motion quality matters more than editing workflow.
  - Pricing reality: Limited free access exists; paid plans start under $10/month but useful high-resolution generation consumes credits quickly and top-ups can cost more than plan credits.
  - Limitation: First-month discounts, expiring credits, watermarks, and commercial-use rules make headline prices look better than real production cost.

- **[Pika](https://pika.art/)** - Multi-model creative suite for video, images, and audio with transparent per-generation credit tables.
  - Actually best at: Rapid social content and model comparison without locking into a single video model.
  - Pricing reality: Free has no monthly allowance but supports paid credit packs; Starter $10/month for 600 credits, Creator $35/month for 2,600, Fancy from $95/month.
  - Limitation: A 5-second high-end third-party model generation can consume dozens of credits, so cheap subscriptions buy fewer finished clips than expected.

- **[Luma Agents](https://lumalabs.ai/)** - Luma's creative agent workspace, successor to the original Dream Machine experience, powered by Ray and other models.
  - Actually best at: Visual development, consistent creative direction, image-to-video, and high-quality cinematic experiments.
  - Pricing reality: Plus $30/month or $25/month annual for 10,000 credits; Pro $90/month or $75 annual; Ultra $300/month or $250 annual.
  - Limitation: High-resolution or HDR video costs dramatically more credits, and new users are being moved into the Agents workflow rather than classic Dream Machine.

- **[HeyGen](https://www.heygen.com/)** - Avatar, translation, voice, and AI video platform for creator, marketing, and business communication videos.
  - Actually best at: Talking-head localization, personalized avatar clips, and fast business video production.
  - Pricing reality: Free includes a few short watermarked videos; Creator is $29/month, Pro $49/month, and team pricing starts higher with shared credits.
  - Limitation: Avatar realism is good but still detectable in emotional or long-form content, and advanced models or voice clones consume credits unevenly.

- **[Synthesia](https://www.synthesia.io/)** - Enterprise-oriented avatar video platform for training, enablement, localization, and templated business communication.
  - Actually best at: Corporate training videos where governance, collaboration, SCORM, templates, and repeatable production matter.
  - Pricing reality: Basic free tier includes small monthly allowances; Starter is around $19/month list price, Pro around $99/month before promotions, Team and Enterprise scale by credits.
  - Limitation: It is optimized for structured business video, not cinematic storytelling; the avatar format becomes monotonous if overused.

- **[Descript](https://www.descript.com/)** - Text-based audio and video editor with transcription, overdub-style voice tools, screen recording, and publishing workflow.
  - Actually best at: Editing podcasts, interviews, courses, and talking-head video by editing the transcript instead of the timeline.
  - Pricing reality: Free tier is limited; paid plans scale by transcription hours, AI features, and export quality.
  - Limitation: AI cleanup cannot rescue unusably bad source audio, and transcript-based editing is less natural for highly visual or frame-accurate work.

- **[LobbyClip](https://www.lobbyclip.com/)** - Turns two photos into short Hotel Lobby-style duo videos of friends, couples or pets.
  - Actually best at: A focused two-photo duo scene, exporting 1–15-second MP4 at 480p/720p in three aspect ratios.
  - Pricing reality: $4.99 per 480p video or $8.99 per 720p video, one-time with optional prepaid packs and no subscription; free PNG layout preview is separate from AI video.
  - Trial limits: One lifetime 3-second 480p clip for eligible Google accounts, during daily trial hours and subject to capacity; no permanent free video tier.
  - Limitation: Maximum clip length is 15 seconds; no public API or timeline editor. Check the linked official privacy/terms for uploaded-photo and reuse conditions.

## 7. Audio, voice, music, and transcription

- **[ElevenLabs](https://elevenlabs.io/)** - Voice, speech-to-text, dubbing, music, sound effects, conversational agents, and voice cloning platform.
  - Actually best at: High-quality expressive text-to-speech, multilingual voice agents, and production voice cloning with consent controls.
  - Pricing reality: Free tier; Starter then about $6/month, Creator $22/month, Pro $99/month, Scale $299/month, Business $990/month; API and agent minutes consume credits.
  - Limitation: High-quality output is expensive at scale, and voice cloning requires explicit rights, consent, and fraud-prevention review.

- **[Suno](https://suno.com/)** - Full-song generation platform with vocals, lyrics, arrangement, stems, and editing tools.
  - Actually best at: Rapid song prototypes, genre exploration, demos, and social music concepts.
  - Pricing reality: Free tier has limited trial downloads and no commercial rights; paid Pro, Premier, and Platinum tiers include commercial rights for downloaded songs.
  - Limitation: Paid downloads are capped monthly, and label/licensing history means commercial users should read the current terms rather than assume permanent rights clarity.

- **[Udio](https://www.udio.com/)** - AI music generation service now in a label-partnership transition with Universal and Warner arrangements.
  - Actually best at: In-app music experimentation and listening when file export is not required.
  - Pricing reality: Free tier; Standard about $10/month and Pro about $30/month with larger credit ceilings.
  - Limitation: As of the 2026 transition documentation, audio, video, and stem downloads were disabled, which is a decisive limitation for production use.

- **[Murf AI](https://murf.ai/)** - Business text-to-speech, dubbing, voice changer, speech-to-text, and voice-agent API platform.
  - Actually best at: Corporate narration, e-learning voiceover, and API voice where cost predictability matters.
  - Pricing reality: Studio free access is limited; API pay-as-you-go rates start around $0.01 to $0.03 per 1,000 characters depending on model, with custom enterprise terms.
  - Limitation: Voice quality is solid but usually less emotionally rich than the best ElevenLabs output for demanding creative work.

- **[OpenAI Whisper](https://github.com/openai/whisper)** - Open-source speech recognition model family for transcription and translation.
  - Actually best at: Local, batch, offline, or privacy-sensitive transcription where engineering control matters.
  - Pricing reality: MIT-licensed model code is free; you pay for compute, storage, and operational engineering.
  - Limitation: It is a model, not a complete transcription product; diarization, punctuation workflows, speaker names, and real-time scaling require extra systems.

- **[AssemblyAI](https://www.assemblyai.com/)** - Speech-to-text and speech-understanding API for batch, streaming, voice agents, and audio intelligence.
  - Actually best at: Developer transcription pipelines that need predictable API behavior, streaming support, and add-on analysis.
  - Pricing reality: Pay-as-you-go; pre-recorded transcription is around $0.21/hour for the current flagship tier, with real-time streaming billed by session duration.
  - Limitation: Streaming bills while the websocket is open, including silence, so careless session management inflates cost.

- **[Deepgram](https://deepgram.com/)** - Speech-to-text, text-to-speech, voice-agent, and audio-intelligence APIs.
  - Actually best at: Low-latency voice agents and high-volume transcription where per-minute cost matters.
  - Pricing reality: Starts with a free credit allowance, then pay-as-you-go; current promo rates can be around $0.0043 to $0.0078/minute depending on model and mode.
  - Limitation: Several rates are labeled promotional without a clear end date, so long-term budgets should use the non-promo worst case.

- **[Auphonic](https://auphonic.com/)** - Automated audio post-production for leveling, noise reduction, loudness, multitrack cleanup, and podcast mastering.
  - Actually best at: Making spoken-word audio consistently listenable without hiring an audio engineer for every episode.
  - Pricing reality: Free for 2 processed hours/month; recurring plans start around $11/month annual for 9 hours, with one-time credits available.
  - Limitation: It polishes audio rather than creatively editing it, and recurring unused hours do not roll over.

## 8. Automation, agents, and local AI infrastructure

- **[Zapier](https://zapier.com/)** - Large no-code automation platform connecting thousands of SaaS apps, now with AI steps and agent orchestration.
  - Actually best at: Business operations teams that value connector breadth, reliability, and admin familiarity over low-level control.
  - Pricing reality: Free tier exists, but AI steps on free are restricted; paid pricing is task-based, and AI model tiers can multiply task consumption.
  - Limitation: Complex loops, high-volume workflows, and premium AI steps can become expensive faster than expected.

- **[Make](https://www.make.com/)** - Visual automation platform for branching scenarios, data transformation, API workflows, and AI operations.
  - Actually best at: Operations builders who need more visual control and transformation power than simple trigger-action tools.
  - Pricing reality: Free includes about 1,000 credits/month; Core starts around $12/month annual at low credit volume; AI operations can consume variable credits.
  - Limitation: The credit model is granular, and poorly designed loops can consume thousands of credits without producing business value.

- **[n8n](https://n8n.io/)** - Source-available workflow automation platform with self-hosting, code nodes, AI agents, MCP, and cloud hosting.
  - Actually best at: Technical teams that want automation control, self-hosting, custom code, and AI workflows without per-step SaaS pricing.
  - Pricing reality: Community edition can be self-hosted; cloud Starter is about 20 EUR/month annual, Pro about 50 EUR/month annual, with execution limits.
  - Limitation: Self-hosting shifts reliability, upgrades, secrets, scaling, and security work onto your team.

- **[Activepieces](https://www.activepieces.com/)** - Open-core automation platform with visual flows, agents, tables, MCP access, and a self-hostable MIT-licensed core.
  - Actually best at: Teams that want a more open Zapier-style automation platform with the option to self-host unlimited runs.
  - Pricing reality: Cloud Free includes 1,000 credits/month; Plus is about $20/month monthly or $16/month annual; the MIT community edition is free to self-host but omits enterprise controls.
  - Limitation: The connector ecosystem is smaller than Zapier or Make, and SSO, audit logs, projects, and Git sync belong to paid or enterprise editions.

- **[Lindy](https://www.lindy.ai/)** - AI teammate platform for delegating inbox, calendar, research, operations, and multi-step work.
  - Actually best at: Non-engineering teams that want usable agents connected to everyday business tools without building workflows node by node.
  - Pricing reality: Trial starts with time-limited free credits; Team starts at $29.99/user/month for 3,000 credits, with top-ups around $10 per 1,000 credits.
  - Limitation: Credit consumption is task-variable, so an apparently simple recurring job can become a meaningful monthly operating cost.

- **[Gumloop](https://www.gumloop.com/)** - Agent automation platform for connecting tools, company knowledge, model calls, and long-running work.
  - Actually best at: Teams that want transparent pass-through model costs plus explicit tool, compute, and orchestration accounting.
  - Pricing reality: Pro is about $37/month with a monthly credit pool; no permanent free tier, only a card-backed trial; credits are nominally $0.005 each.
  - Limitation: The billing transparency is good, but deep research and long compute sessions can consume credits quickly.

- **[Relevance AI](https://relevanceai.com/)** - AI workforce platform for building agents, tools, multi-agent systems, and go-to-market automation.
  - Actually best at: Teams that want separation between platform actions and pass-through vendor model costs, including BYOK.
  - Pricing reality: Free plan is retired; Pro starts around $19/month annual, Team around $234/month annual, with actions and vendor credits metered separately.
  - Limitation: The two-meter model is more honest but also harder to forecast; failed tool runs can still count as actions.

- **[LangGraph](https://github.com/langchain-ai/langgraph)** - MIT-licensed framework for stateful, controllable agent graphs in Python and JavaScript.
  - Actually best at: Engineering teams building production agents that need explicit state, retries, branching, human approval, and observability hooks.
  - Pricing reality: Library is free and open source; LangSmith Developer is free for one seat, Plus is $39/seat/month plus usage for observability and deployment.
  - Limitation: It is infrastructure, not a finished agent; teams still need prompt design, evaluation, tools, security, and operations.

- **[CrewAI](https://github.com/crewAIInc/crewAI)** - Open-source Python framework for role-based multi-agent crews and event-driven flows.
  - Actually best at: Prototyping collaborative agent patterns and business workflows in Python with relatively approachable abstractions.
  - Pricing reality: MIT-licensed framework is free; hosted control-plane features have a free tier and custom enterprise pricing.
  - Limitation: Multi-agent theater can hide simple problems that one good model call or deterministic workflow would solve more cheaply.

- **[Ollama](https://ollama.com/)** - Local model runner and server for open-weight language, vision, and embedding models.
  - Actually best at: Running useful local models on a laptop, workstation, or small server with minimal setup.
  - Pricing reality: MIT-licensed software is free; model weights, RAM, GPU, power, and inference-time opportunity cost are yours.
  - Limitation: Local models still trail frontier hosted models for many reasoning and agentic coding tasks, and memory requirements are unforgiving.

- **[Open WebUI](https://github.com/open-webui/open-webui)** - Self-hosted web interface for local and remote models, teams, RAG, tools, and admin controls.
  - Actually best at: Giving a team a ChatGPT-like interface over Ollama, local models, or API providers while keeping deployment control.
  - Pricing reality: Open-source software is free to self-host; infrastructure, SSO hardening, backups, and model inference are operational costs.
  - Limitation: A polished UI does not solve data governance by itself; permissions, document ingestion, and external model routing still need careful configuration.

- **[LM Studio](https://lmstudio.ai/)** - Desktop app for discovering, running, and serving local open-weight models, now with optional hosted-model features.
  - Actually best at: Nontechnical local-model experimentation on Mac, Windows, or Linux with a polished model management interface.
  - Pricing reality: The desktop app is free for personal and internal business use; optional Bionic+ cloud features start around $20/month and team or enterprise controls are separate.
  - Limitation: It is free software but not open source, and every downloaded model still carries its own license and hardware requirements.

- **[OpenRouter](https://openrouter.ai/)** - Unified API and chat interface across hundreds of models and many inference providers.
  - Actually best at: Model comparison, fallback routing, and avoiding separate provider onboarding during early product development.
  - Pricing reality: Inference is passed through at provider list prices, but credit purchases carry a platform fee, commonly 5.5% on Standard and 8% on Business.
  - Limitation: An extra intermediary adds data-flow, logging, availability, and compliance questions that direct provider contracts may avoid.

- **[SealedIn](https://sealedin.ai/)** - Privacy-focused AI router with no account, email or registration required, offering uncensored models and abliterated routes.
  - Actually best at: Selecting open-weight models explicitly and discovering current models, prices and documentation through a public MCP endpoint.
  - Pricing reality: [MCP discovery](https://sealedin.ai/mcp) is free without an API key; inference is separately prepaid with USDC on Solana. [Token prices](https://sealedin.ai/models) checked December 20, 2026.
  - Limitation: Beta service; uncensored and abliterated labels describe model behavior, not privacy guarantees. Review the [trust boundaries](https://sealedin.ai/trust); the public HTTPS MCP endpoint does not independently attest the inference path.

## Privacy and data-use questions that matter more than benchmarks

Before connecting any tool to real work, answer these in writing:

1. **Training use:** Are prompts, files, images, audio, or code used to train models by default? Is the setting per user or per workspace?
2. **Retention:** How long are prompts, outputs, uploaded files, logs, and deleted projects retained? Can retention be set to zero?
3. **Subprocessors:** Which model providers, cloud regions, vector databases, and analytics vendors touch the data?
4. **Permissions:** Can the tool read everything connected to it, or only selected repos, folders, mailboxes, and channels?
5. **Agent authority:** Can it send email, modify code, purchase items, publish posts, or call external APIs without per-action approval?
6. **Export and deletion:** Can you export your data, delete derivatives, and prove deletion after the subscription ends?
7. **Licensing:** Do generated outputs have commercial-use restrictions, watermark rules, voice-consent duties, or model-license conditions?
8. **Enterprise mismatch:** Is the business plan actually covered by the data terms you read, or are you testing with a consumer plan under different terms?

A tool that is slightly worse but transparent about these answers is often the better production choice.

## Comparison tables competitors usually omit

### Assistant subscriptions are not interchangeable

| Product | Best use case | Hidden cost or cap | Poor fit |
|---|---|---|---|
| ChatGPT Plus | Broad personal productivity | Advanced reasoning, deep research, and coding capacity vary by plan | Teams that need simple procurement or fixed usage |
| Claude Pro | Long writing, nuanced editing, code reasoning | Session and weekly caps can interrupt heavy work | Users needing unlimited all-day generation |
| Gemini Pro | Google-centric work and multimodal features | Region, Workspace, and age restrictions | Organizations not standardized on Google |
| Perplexity Pro | Cited research and answer comparison | Deep research and premium data sources are tiered | Creative writing or private codebase reasoning |
| Mistral Vibe Pro | Lower-cost general assistant and Mistral ecosystem | Smaller enterprise ecosystem | Buyers needing mature compliance integrations |

### Image pricing: what actually matters

| Product | Starting paid tier | Privacy/commercial catch | Practical cost driver |
|---|---|---|---|
| Midjourney | $10/month Basic | Stealth requires Pro or Mega | Fast GPU hours and iteration volume |
| Ideogram | $20/month Plus | Credit purchase required for most new generation | Priority credits and high-volume batch work |
| Adobe Firefly | Depends on Creative Cloud/Firefly plan | Enterprise terms differ from individual use | Credits vary by model, resolution, and modality |
| Canva | About $144/year Pro | AI allowance is shared across feature tiers | Premium and Ultra AI consumption plus AI Pass |
| Recraft | $12/month Basic | Commercial usage while subscribed | Pro/vector generations and top-ups |
| Leonardo | $12/month Essential | Team and API billing are separate | Fast tokens, custom models, and video |

### Video generation cost is cost per accepted clip

| Product | Entry price signal | What the entry price does not tell you |
|---|---|---|
| Runway | Standard around $12/month | A few seconds can cost dozens of credits before iteration and upscale. |
| Google Flow | Included credits with Google AI plans | Model retirement and regional access can break a production pipeline. |
| Kling | Under $10/month entry | High-resolution, longer duration, and watermark-free commercial use consume far more credits. |
| Pika | $10/month Starter | Third-party flagship models can use more than 100 credits for one 5-second clip. |
| Luma | $30/month Plus | 1080p, HDR, keyframes, and longer duration multiply credit consumption. |
| HeyGen | $29/month Creator | Avatar generation, translation, voice cloning, and video agent work share one credit pool. |

## Important corrections to older AI-tool lists

1. **Sora is not a current production option.** OpenAI discontinued the Sora web and app experiences in April 2026 and the Sora API in September 2026. Do not copy old recommendations forward without checking the replacement strategy.
2. **Windsurf is now Devin Desktop.** Existing users may still have legacy plans, but new evaluation should start from Cognition's current Devin Desktop documentation.
3. **NotebookLM is now Gemini Notebook.** The source-grounded product remains useful, but plan names and Workspace entitlements changed.
4. **Udio is not currently a normal download-and-use music tool.** Its 2026 label-transition help documentation says audio, video, and stem downloads are disabled.
5. **Adobe Podcast Premium is being folded into Firefly Pro.** The free enhancement tier still exists, but new paid access is bundled differently.
6. **Free does not mean commercial use.** Suno, Pika, Photoroom, Midjourney, and many others attach commercial rights, privacy, watermark, or export rules to paid tiers.
7. **Open source does not mean zero cost.** ComfyUI, Ollama, Whisper, LangGraph, and CrewAI shift cost into compute, integration, maintenance, and evaluation.

## A sensible buying sequence

### For an individual

1. Start with one general assistant: Claude Pro, ChatGPT Plus, or Gemini Pro.
2. Add Perplexity only if cited research is a weekly need.
3. Add a coding tool only if you write code several times per week.
4. Buy media generation monthly, not annually, until you know your real output volume.
5. Use open-source local tools for privacy experiments before renting GPUs or building complex infrastructure.

### For a small team

1. Standardize the assistant that matches the existing suite: Microsoft, Google, or platform-neutral.
2. Pick one coding-agent workflow and measure accepted pull requests, review load, and incidents.
3. Use Notion AI or Gemini Notebook only if the underlying workspace is already trusted and organized.
4. Build automation in n8n or Make before buying a full AI-workforce platform.
5. Put spend alerts on every credit-based product from day one.

### For a regulated organization

1. Start with data classification, retention, consent, and model-provider terms.
2. Prefer enterprise agreements with zero-retention or contractual controls where needed.
3. Treat voice cloning, face generation, automated outreach, and customer-facing agents as high-risk workflows.
4. Require evals and human approval for external actions before scaling agent autonomy.
5. Budget for observability and audit logs, not just model tokens.

## What this list intentionally leaves out

- Products that are mostly a thin prompt wrapper with no durable workflow advantage.
- Tools with unclear licensing, inactive maintenance, or no credible support path.
- Hundreds of near-identical directories, headshot generators, PDF chat wrappers, and logo makers.
- New model names without a stable product or API surface.
- Tools that require a sales call before even basic pricing or documentation is visible.

## Contributing

Contributions should improve signal, not list length. A good submission includes:

- The exact workflow the tool is best at.
- The current public pricing page and date checked.
- Free-tier or trial limitations.
- Commercial-use, privacy, export, or API restrictions.
- One honest weakness discovered through use or documentation.
- Evidence that the product is still maintained.

Please keep descriptions concise, factual, and free of affiliate links.

## License

MIT
