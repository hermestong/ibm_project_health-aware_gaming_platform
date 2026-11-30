# Play To Win — Project Description


## The Problem

Across Asia-Pacific, two interconnected crises run in parallel and largely unaddressed. First, a health literacy gap: despite cardiovascular disease being the number-one cause of death in Asia and approximately 9 million cancer deaths occurring annually in the region (WHO, 2022), awareness of preventable risk factors — poor diet, inactivity, smoking, unmanaged blood pressure — remains low, particularly in rapidly urbanising middle-income populations. Second, a protection gap: life and critical illness insurance penetration in many Southeast Asian nations sits below 5%, versus 10–12% in developed markets. The result is that families who do suffer a serious illness face catastrophic out-of-pocket costs with no financial safety net — a problem that is simultaneously a public health failure and an insurance market opportunity.

Traditional health education — brochures, clinic posters, government campaigns — fails to convert awareness into lasting behaviour change. It is passive, forgettable, and reaches people only when they are already seeking care.

## The Solution

"Play To Win" is a browser-based, HTML-first interactive health education platform that uses game mechanics to teach health literacy and insurance awareness to general consumers in Asian markets. The core premise: if people are willing to spend twenty minutes playing a casual mobile game, they can spend the same twenty minutes learning something that could save their life — provided the experience is engaging enough to hold attention.

The MVP, built as a single self-contained HTML5 file requiring no installation, demonstrates this concept through three linked mini-games delivered in a holiday-themed Snoopy / Macy's Parade aesthetic:

1. Word Search — players find health-related terms (YOGA, SALMON, BROCCOLI, FIBER, etc.) hidden in a letter grid, encoding vocabulary around exercises that lower LDL cholesterol and foods that stabilize blood sugar.
2. Health Quiz — three evidence-based multiple-choice questions on hydration, aerobic exercise and cholesterol, and food substitutions for refined sugar, each with an immediate educational explanation on answer selection.
3. Memory Recall — players are asked to type back any word from the first game, testing whether health vocabulary was retained rather than merely scanned.

Upon completion, players see their personal scorecard and are invited to complete a brief health awareness survey — capturing country, age, gender, smoking status, exercise habits, insurance ownership, and email opt-in — generating first-party data that is directly relevant to insurance and health product distribution teams.

## Why It Matters

Play To Win sits at the intersection of consumer engagement, health education, and insurance lead generation. It is designed as a top-of-funnel tool: by the time a player finishes three games, they have encountered the clinical terms, understood why lifestyle choices matter, and self-selected their health risk profile — making them a meaningfully warmer audience for health insurance conversations than any cold-outreach campaign could produce.

## How Play To Win Uses IBM Bob and watsonx Orchestrate

IBM Bob — The Development Engine

IBM Bob is an AI coding agent that operates across three documented modes — **Plan**, **Agent**, and **Ask** — each purpose-built for a different stage of the software development lifecycle.

Play To Win was built entirely within IBM Bob. Here is precisely how each capability was used:

"Plan mode" was used to scope the architecture before writing a single line of code. Bob's Plan mode allows you to write a structured planning prompt, receive a detailed implementation plan across all layers, review and iterate on that plan, and only then approve implementation. For this project, the Plan mode was used to design the full game flow: Welcome screen → Word Search → Completion → Quiz → Quiz Results → Memory Recall → Final Results → Survey — confirming screen-by-screen logic, data dependencies, and state management before code was generated.

"Agent mode" was used for all implementation. Bob's Agent mode combines file reading, code editing, command execution, and tool use in a single agentic loop. Concretely, it:
- Wrote and iteratively rewrote the full 1,500-line HTML5 file (`healthplay-mvp.html`) using `write_file`, `apply_diff`, and `search_and_replace` tools
- Ran shell commands (`python3`) to simulate the word-placement algorithm 10,000 times and verify 0% failure rate before shipping
- Read the companion pitch deck (`healthplay-asia-deck.html`) to extract health concepts, word lists, and business context, then applied that context directly into game content — ensuring the game and the deck are conceptually aligned
- Diagnosed and fixed bugs (placement algorithm, quiz rendering failure, interaction model) across multiple turns without losing context of prior decisions

"Ask mode" provided the documentation lookups that underpin the health content. Quiz questions — on hydration guidelines, aerobic exercise and LDL cholesterol, and food substitutions for refined sugar — are grounded in publicly documented health guidance rather than invented. Bob's Ask mode was used to retrieve and cross-check these facts before embedding them as quiz answers with explanations.

The result is a production-ready MVP built through a human–AI pair-programming loop documented in IBM Bob's own tutorials: plan → generate → explain → refactor → verify.

watsonx Orchestrate — The Production Backbone

"watsonx Orchestrate" is IBM's AI agent orchestration platform, purpose-built for deploying multi-agent workflows that automate business tasks. Its Agent Lab (now the production Agent Builder, replacing the watsonx.ai beta) enables building agents with specific tools, skills, and decision logic that act on behalf of users.

Play To Win is designed as a "top-of-funnel data capture and lead qualification system". After a player completes all three games, they complete a survey capturing: country, age, gender, smoking status, exercise habits, insurance ownership, healthcare newsfeed interest, marketing consent, and email. This is first-party health risk profile data — precisely the input a health insurance sales or distribution workflow needs to route and act on.

watsonx Orchestrate would sit downstream of the game, orchestrating what happens with that data:

Agent 1 — Lead Classifier: Receives the survey payload via API. Uses a watsonx.ai foundation model to score and segment the respondent (e.g., uninsured + smoker + 45–54 age range = high-priority outreach). Routes to the appropriate downstream agent based on risk profile and geography.

Agent 2 — Personalized Content Agent: For respondents who opted into the healthcare newsfeed, this agent selects and schedules relevant health articles (cardiovascular, cancer, lifestyle) matched to the player's declared profile, dispatching them through a CRM or email integration skill.

Agent 3 — Insurance Outreach Agent: For respondents in markets where insurance products are available and who consented to marketing notifications, this agent triggers an outreach sequence — drafting a personalized message referencing the user's quiz performance and health profile, handed off to a human agent or sent directly via integrated channels.

"watsonx.governance" tracks each of these agents through the full lifecycle — evaluation metrics, compliance with consent flags, and audit trails — ensuring that marketing consent data captured in the game maps correctly to what each agent is permitted to do.

In short: IBM Bob built the game. watsonx Orchestrate turns the game's survey output into a governed, automated insurance and health content distribution pipeline — closing the loop from consumer education to commercial action.

## Video Demonstration URL:
https://youtu.be/vOVn9J8PK5Y
