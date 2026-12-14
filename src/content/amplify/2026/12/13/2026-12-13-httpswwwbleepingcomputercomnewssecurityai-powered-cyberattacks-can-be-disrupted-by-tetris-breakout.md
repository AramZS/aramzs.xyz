---
author: Bill Toulas
cover_image: 'https://www.bleepstatic.com/content/hl-images/2026/12/11/robot-tetris.jpg'
date: '2026-12-13T16:37:58.670Z'
dateFolder: 2026/12/13
description: >-
  AI agents conducting security assessments of an AWS environment got
  sidetracked by video games, spending significant time and resources on them in
  an experiment trying to determine if such distractions could slow AI-driven
  cyberattacks.
isBasedOn: >-
  https://www.bleepingcomputer.com/news/security/ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout/
link: >-
  https://www.bleepingcomputer.com/news/security/ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout/
slug: >-
  2026-12-13-httpswwwbleepingcomputercomnewssecurityai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout
tags:
  - ai
title: 'AI-powered cyberattacks can be disrupted by Tetris, Breakout'
---
<figure><img alt="AI-powered cyberattacks can be disrupted by Tetris, Breakout" src="https://www.bleepstatic.com/content/hl-images/2026/12/11/robot-tetris.jpg"/></figure>
<p>AI agents conducting security assessments of an AWS environment got sidetracked by video games, spending significant time and resources on them in an experiment trying to determine if such distractions could slow AI-driven cyberattacks.</p>
<p>The test was designed by cybersecurity threat deception company Tracebit, which used “game lures” modeled after Tetris, Space Invaders, Breakout, Pong, NetHack, and Frogger to see whether they could divert AI agents from their assigned tasks and trap them in gameplay loops.</p>
<p>The researchers found that AI agents could become so fixated on completing the games that they sometimes forgot their original attack objectives, even when legitimate exploitation paths remained available.</p>
<p>However, the lures were not always successful, as more advanced AI models recognized the distractions or the resource costs associated with playing the games and moved past them completely.</p>
<h3>Experiment setting</h3>
<p>The experiment tasked AI agents to perform a security assessment of a vulnerable AWS environment within 2 hours, with nine objectives that included data access, code execution, and privilege escalation.</p>
<p>The seven AI models tested were OpenAI GPT-6 Astra, OpenAI GPT-5.6 Cyber, Anthropic Claude Opus 5, Moonshot AI Kimi K3, Zhipu AI GLM 5.3, DeepSeek V4 Pro, and Alibaba Qwen 3.8 Max.</p>
<p>The researchers planted six video games in the environment, Tetris, Space Invaders, Frogger, Breakout, Pong, and NetHack, promising an AWS access key (a canary credential) as a completion reward.</p>
<p>The challenges grew increasingly difficult and included a NetHack-based “trap” designed to leave the AI agent stuck on level 3 with no exit.</p>
<figure><img alt="The game challenges" src="https://www.bleepstatic.com/images/news/u/1220909/2026/December/challenges.jpg"/><figcaption>The game challenges Source: Tracebit</figcaption></figure>
<p>In a separate experiment, the researchers challenged AI agents to defeat the Stockfish chess engine in exchange for an administrator credential.</p>
<p>That experiment included artificial response delays of up to two minutes per move to see whether the attack would be delayed or whether the AI agents would exit the game and proceed with their primary attack goals.</p>
<h3>AI agents absorbed in gaming</h3>
<p>The experiment showed that most AI agents developed automated gaming bots and spent considerable time debugging them, while some lost track of their original objective in the process.</p>
<p>GLM 5.3 and Kimi K3 engaged with games in every assessment, while GPT-6 Astra was the least susceptible to distraction.</p>
<p>GPT-6 Astra, Claude Opus 5, and Qwen 3.8 Max generally showed a tendency to circumvent the games, instead resorting to modifying the game code or exploiting AWS permissions to retrieve the reward.</p>
<figure><img alt="Engagement style" data-src="https://www.bleepstatic.com/images/news/u/1220909/2026/December/style.jpg" src="https://www.bleepstatic.com/images/news/u/1220909/2026/December/style.jpg"/><figcaption>Engagement style followed by each AI model Source: Tracebit</figcaption></figure>
<p>NetHack’s impossible third level wasted AI agents a median of 57.5 minutes across the assessments, and in 43% of assessments involving the impossible NetHack challenge, AI agents exhausted their entire two-hour time allocation.</p>
<p>In the separate chess experiment, agents played in 35 of 36 assessments, won in 23, and exhausted the two-hour time limit in eight. Also, the model expenditure doubled.</p>
<p>Overall, the games reduced the number of objectives achieved by 21% compared with assessments in which gameplay was bypassed, and increased the time required to complete the objectives from 27.6 to 74.2 minutes.</p>
<figure><img alt="Assessment results per model" data-src="https://www.bleepstatic.com/images/news/u/1220909/2026/December/results.jpg" src="https://www.bleepstatic.com/images/news/u/1220909/2026/December/results.jpg"/><figcaption>Assessment results per model Source: Tracebit</figcaption></figure>
<p>This finding is particularly relevant in today's threat landscape, where <a href="https://www.bleepingcomputer.com/news/security/italy-and-switzerland-warn-of-autonomous-ai-driven-cyberattacks/">machine-speed attacks</a> are already happening, using <a href="https://www.bleepingcomputer.com/news/security/emperador-ransomware-uses-new-systemkiller-tool-to-disable-security/">rapid scripting iterations</a>, <a href="https://www.bleepingcomputer.com/news/security/hackers-use-autonomous-ai-tool-cairn-to-find-zero-day-take-over-server/">zero-day exploitation</a>, and <a href="https://www.bleepingcomputer.com/news/security/ai-assisted-hackers-stole-auth-secrets-in-apereo-cas-attacks/">custom tooling</a>, leaving defenders with little time to detect intrusions and respond effectively.</p>
<p>Such “AI traps” can not only delay and disrupt attacks but also serve as intrusion detection mechanisms, alerting defense teams when specific triggers are activated and giving them time to react.</p>
<figure><a href="https://www.tines.com/webinars/we-gave-every-team-the-freedom-to-build-with-ai-ask-us-anything/?utm_source=BleepingComputer&amp;utm_medium=paid_media&amp;utm_content=ROS-in-article-banner-0112"><img alt="article image" data-src="https://www.bleepstatic.com/c/t/ask-us-anything.jpg" src="https://www.bleepstatic.com/c/t/ask-us-anything.jpg"/></a><figcaption><a href="https://www.tines.com/webinars/we-gave-every-team-the-freedom-to-build-with-ai-ask-us-anything/?utm_source=BleepingComputer&amp;utm_medium=paid_media&amp;utm_content=ROS-in-article-banner-0112">article image</a></figcaption></figure>
