---
author: David Gerard
cover_image: 'https://pivot-to-ai.com/wp-content/uploads/2025/05/prompt-engineering-bot.webp'
date: '2026-12-02T13:40:34.969Z'
dateFolder: 2026/12/02
description: >-
  Anthropic spent the past two weeks announcing that AI had doomed us all yet
  again. This time, the AI had cracked cryptography! All your passwords are
  broken! All the bitcoin will be stolen! Encrypt…
isBasedOn: >-
  https://pivot-to-ai.com/2026/12/01/anthropic-runs-a-cryptography-scare-for-a-stock-pump/
link: >-
  https://pivot-to-ai.com/2026/12/01/anthropic-runs-a-cryptography-scare-for-a-stock-pump/
slug: >-
  2026-12-02-httpspivot-to-aicom20261201anthropic-runs-a-cryptography-scare-for-a-stock-pump
tags:
  - ai
  - tech
title: Anthropic runs a cryptography scare for a stock pump
---
<figure><img alt="" sizes="(max-width: 889px) 100vw, 889px" src="https://pivot-to-ai.com/wp-content/uploads/2025/05/prompt-engineering-bot.webp" srcset="https://pivot-to-ai.com/wp-content/uploads/2025/05/prompt-engineering-bot.webp 889w, https://pivot-to-ai.com/wp-content/uploads/2025/05/prompt-engineering-bot-300x225.webp 300w, https://pivot-to-ai.com/wp-content/uploads/2025/05/prompt-engineering-bot-768x576.webp 768w"/></figure>
<p>Anthropic spent the past two weeks announcing that AI had doomed us all yet again. This time, the AI had cracked cryptography! All your passwords are broken! All the bitcoin will be stolen! Encryption has fallen to the power of Claude!</p>
<p>Scott Aaronson is a respected computer scientist who knows his stuff in his field. He’s also an AI doomsday believer who hangs out with the rationalists, and a massive AI pumper, who worked at OpenAI for two years. He thinks the chatbot is awesome and about to trash cryptography: [<a href="https://scottaaronson.blog/?p=10379"><i>blog post</i></a><i>, </i><a href="https://archive.ph/7vOBf"><i>archive</i></a>]</p>
<blockquote><p>I’m virtually certain, from multiple reliable sources, that the AI labs are now sitting on one or more bombshells in that area.</p></blockquote>
<p>That was it. Aaronson put qualifiers around that statement. He did not claim any particular breakthrough.</p>
<p>But this one nonspecific sentence in the blog post got quoted in a wave of breathless press speculation that this was a bombshell. I strongly suspect the hand of an AI vendor PR agency. Probably Tarbell.</p>
<p>The big rumour — which Aaronson did not claim, to be clear — was that the AI had broken RSA encryption. That would be huge news. So many systems would just be wide open. System administrators and security people had to scramble to move stuff off RSA ahead of time.</p>
<p>The Cryptography Incident Review Group was announced on Sunday 29 November — two days ago — by Steve Weis from Anthropic. This was a “new group of cryptographers volunteering to review and help navigate cryptanalytic advances.” There are multiple existing groups who look at cryptography, but Anthropic has its own one now. [<a href="https://x.com/sweis/status/2126956656768799014"><i>Twitter</i></a><i>, </i><a href="https://archive.ph/BOfRb"><i>archive</i></a>]</p>
<p>The CIRG website had a list of names and affiliations and the words: “Forthcoming statement.” That’s all. [<i>CIRG, </i><a href="https://archive.ph/y1qIr"><i>archive</i></a><i> of 30 November</i>]</p>
<p>Then yesterday, on Monday 30 November, a claimed title leaked for Anthropic’s huge revelation! “Quasi-polynomial quantum algorithms for integral lattices and module lattices of small rank over power-of-two cyclotomic rings.” Okay. [<a href="https://x.com/_mixy1/status/2127374724791697629"><i>Twitter</i></a><i>, </i><a href="https://archive.ph/othxZ"><i>archive</i></a>]</p>
<p>Anthropic released the claimed proofs a few hours after this. They’re a pile of code for the Lean proof assistant. [<a href="https://github.com/anthropics/formal-math/tree/main/lattices"><i>GitHub</i></a>]</p>
<p>The claim is a result in quantum computing, which is a field that, in 2026, is <a href="https://pivot-to-ai.com/2025/09/16/the-hype-after-ai-lads-its-looking-really-quantum/">mostly hypothetical</a>. But cryptographers are planning for it already.</p>
<p>This new finding might be big news when we have a quantum computer that can factor numbers as vast as … thirty-five. They can’t even do that yet.</p>
<p>Also, for this new attack, we’ll need a few more universes to run all the calculation it needs. Like, unimaginably many more universes: [<a href="https://www.npr.org/2026/11/30/nx-s1-6058206/anthropic-ai-lattice-advanced-encryption"><i>NPR</i></a>]</p>
<blockquote><p>While the attack is possible in theory, it is completely impractical, three independent researchers who reviewed the Anthropic paper on the matter told NPR. That’s because the attack would require the use of a quantum computer with at least 2<sup>1000</sup> quantum bits or “qubits.” Such a machine would require many more atoms than exist in the observable Universe.</p></blockquote>
<p>This ”attack” would literally need new physics to reach multiple new universes. Once you’ve already got quantum computing.</p>
<p>Anthropic admit this new quantum attack is <em>less</em> efficient than a non-quantum attack. And brute force doesn’t require new universes made of quantum computronium. [<a href="https://x.com/AnthropicAI/status/2127538548119339339"><i>Twitter</i></a><i>, </i><a href="https://archive.ph/8kF23"><i>archive</i></a>]</p>
<p>To be fair, when there’s a new attack, cryptographers look at it and improve it. A lot of cryptographic attacks look completely implausible at first, then a few years later there’s a more plausible version, then in a few more years the NSA could run the attack, then a bit after that you could run the attack at home. But this one should be fine for the moment.</p>
<p>Is this new result useful to the mathematics of cryptography? Might be! The theorists are very interested! If they can decode the AI-fuzz-tested Lean code.</p>
<p>Is the result of the slightest practical importance? No. Not a dot.</p>
<p>Anthropic made a huge fuss over a nothingburger and wasted everyone’s time.</p>
<p>Anthropic had this claimed “attack” in mid-November. They organised a secret response group, then spent two weeks pushing wild speculation that encryption might be broken. <i>Be afraid!</i></p>
<p>System administrators had to go out and fix stuff urgently, just in case someone had in fact weakened RSA.</p>
<p>And it was all hot air. Why? To pump Anthropic’s stock price.</p>
<p>That stock price went up thirty dollars in the past week. Not bad.</p>
<p>Anthropic’s pet Cryptography Incident Review Group posted a statement. It translates as: we are not going to admit this was a great big nothingburger, and we knew it was one for two weeks and didn’t speak up. [<a href="https://cirg.org/statements/1/"><i>CIRG</i></a><i>, </i><a href="https://archive.ph/0DiE1"><i>archive</i></a>]</p>
<p>Anyone in this review group should not be taken seriously again until they at the very least apologise for their role in wasting everyone’s time with an utterly gratuitous panic. These are serious professionals — and they’ve abused that reputation for the sake of Anthropic’s stock price. They cannot claim not to have known that’s what Anthropic got them in for. Treat these people as the clowns they just behaved like.</p>
<p>I’m now seeing cryptographers telling the rest of us we need to assume good faith in known bad faith actors. I can see why people might feel a need to talk like this about their colleagues — the job market’s tough. But that doesn’t mean the rest of us have to follow you over the cliff. We can call an obvious shill a shill, and we can call an obvious scam a scam. This operation was a scam.</p>
<p>This story is zero to do with cryptography or mathematics. It’s 100% to do with a desperate pump for an AI company. It was a stock manipulation stunt. With a lot of shills who just burnt their reputations.</p>
<p>Will this happen again? Yeah, probably. If Anthropic’s fourth quarter numbers are not <i>glorious</i> — which they won’t be — they’ll really need more stock pumping.</p>
<p>Anthropic has also delayed its next AI model for six weeks. For safety, you understand. And not because the training is going badly. Maybe they’re afraid the AI is <i>too</i> aligned, and it’ll start running stock scams for the good of humanity. [<a href="https://app.ft.com/content/834ac613-74c9-411c-b8a8-5c7ad8e27c73"><i>FT</i></a><i>, </i><a href="https://archive.ph/pgZ4V"><i>archive</i></a>]</p>
<p>You know the story of the boy who cried wolf. What happens at the end of that story? The wolf eats the boy.</p>
<h3><em>Related</em></h3>
<figure><a data-origin="9652" data-position="2" href="https://pivot-to-ai.com/2026/11/19/anthropics-plan-to-loot-your-pension-is-running-as-planned/"><img alt="" src="https://i0.wp.com/pivot-to-ai.com/wp-content/uploads/2026/11/nasdaq-protest.webp?resize=1400%2C800&amp;ssl=1" srcset="https://i0.wp.com/pivot-to-ai.com/wp-content/uploads/2026/11/nasdaq-protest.webp?resize=350%2C200&amp;ssl=1 1x, https://i0.wp.com/pivot-to-ai.com/wp-content/uploads/2026/11/nasdaq-protest.webp?resize=525%2C300&amp;ssl=1 1.5x, https://i0.wp.com/pivot-to-ai.com/wp-content/uploads/2026/11/nasdaq-protest.webp?resize=700%2C400&amp;ssl=1 2x, https://i0.wp.com/pivot-to-ai.com/wp-content/uploads/2026/11/nasdaq-protest.webp?resize=1050%2C600&amp;ssl=1 3x, https://i0.wp.com/pivot-to-ai.com/wp-content/uploads/2026/11/nasdaq-protest.webp?resize=1400%2C800&amp;ssl=1 4x"/></a></figure>
