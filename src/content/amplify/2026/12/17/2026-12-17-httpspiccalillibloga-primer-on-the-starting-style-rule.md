---
author: Felix Graßl
cover_image: >-
  https://piccalil.b-cdn.net/api/og-image?slug=a-primer-on-the-starting-style-rule/
date: '2026-12-17T22:41:18.194Z'
dateFolder: 2026/12/17
description: >-
  The @starting-style rule gives us capabilities with transitions that we could
  only dream of in the past! Felix Graßl has popped along to give you a primer
  on how it works, with some examples of when it’s really useful.
isBasedOn: 'https://piccalil.li/blog/a-primer-on-the-starting-style-rule/'
link: 'https://piccalil.li/blog/a-primer-on-the-starting-style-rule/'
slug: 2026-12-17-httpspiccalillibloga-primer-on-the-starting-style-rule
tags:
  - code
  - design
title: A primer on the @starting-style rule?
---
<p>The <a href="https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@keyframes"><code>@keyframes</code> rule</a> has enabled multi-step animations for years. For simple state changes however, it’s better to use the <code>transition</code> property, because transitions can be interrupted at any time and revert cleanly. The downside though, is that for elements that are newly added to the DOM or become visible via <code>display: none</code>, there’s no initial value, so no transition occurs. This is exactly where <a href="https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@starting-style"><code>@starting-style</code></a> comes in to help.</p>
<p>It has been a baseline feature since August 2024 and is now available to about <a href="https://caniuse.com/mdn-css_at-rules_starting-style">93% of users</a>. It allows you to design transitions for elements that are initially invisible, because they are added to the DOM via a JavaScript process or had their visibility toggled from <code>display: none</code>, for example.</p>
<p>This is possible by defining the styles in a <code>@starting-style</code> block, from which the transition then begins.</p>
<pre>
<code>@starting-style {
  /* your starting styles */
}
</code>
</pre>
<p><a href="https://piccalil.li/courses/"><figure><picture><figure><img alt="Save 35% on all courses, using the code WINTER35" src="https://piccalil.b-cdn.net/images/ads/winter35-2026-graphical-landscape.png?format=webp"/><figcaption><a href="https://piccalil.li/courses/">Save 35% on all courses, using the code WINTER35</a></figcaption></figure></picture></figure></a> </p>
<p>There are two different ways to apply the rule in your CSS. Firstly, as its own block that contains the selectors that you’d want to target, much like a media query, or container query:</p>
<pre>
<code>@starting-style {
  .myselector {
    /* your starting styles */
  }
  /* other selectors */
}
</code>
</pre>
<p>Or as a block, nested inside your targeted selector:</p>
<pre>
<code>.myselector {
  /* other styles */
  @starting-style {
    /* your starting styles */
  }
}
</code>
</pre>
<p>It’s important to note that <code>@starting-style</code> does not have higher or special specificity calculation. Therefore, it has the same specificity as normal rules. Consequently, the starting styles must either be applied after the final styles or marked with <code>!important</code>. Otherwise, the normal styles will take precedence and the transition will not work.</p>
<p>Since the <code>!important</code> keyword can lead to unpleasant surprises or hours of debugging as the project progresses, it’s worth <a href="https://piccalil.li/blog/a-primer-on-the-cascade-and-specificity/#the-c-in-css-stands-for-cascade">relying on source order</a> right from the start. Keep it simple!</p>
<pre>
<code>.myselector {
  /* CSS Styling */
  opacity: 1;
  transition: opacity 0.5s;

  @starting-style {
    opacity: 0; /* wins via source order */
  }
}
</code>
</pre>
<p>If you’re already using <a href="https://css-tricks.com/css-cascade-layers/">Cascade Layers</a> in your project or are slightly familiar with those, you can also solve this cascading issue by putting the starting styles in a layer declared later, provided that the remaining styles are also in a layer.</p>
<p>Here’s the pattern in action:</p>
<p>The list items don’t exist until you click “Add item”, and JavaScript creates them on the fly. Thanks to <code>@starting-style</code> , they still fade and slide into place instead of just popping up.</p>
<p>As mentioned above, even elements that are revealed from <code>display: none</code> can be animated using <code>@starting-style</code>, even though they have no initial value to transition <em>from</em> when they appear.</p>
<p>Things get interesting when they fade out, as <code>display</code> cannot be animated smoothly and therefore jumps immediately to <code>none</code>. The element disappears before the transition can even begin. The <code>allow-discrete</code> keyword helps here: it ensures that <code>display</code> changes only at the end of the transition.</p>
<pre>
<code>.myselector {
  display: none;
  opacity: 0;
  transition: opacity 0.3s, display 0.3s allow-discrete;
}

.myselector.open {
  display: block;
  opacity: 1;

  @starting-style {
    opacity: 0;
  }
}
</code>
</pre>
<p><code>@starting-style</code> ensures a clean fade-in, while <code>allow-discrete</code> ensures a smooth fade-out. Only together do they create a seamless transition in both directions.</p>
<p>A major advantage of this solution becomes apparent when a transition is interrupted by the user, such as when an interactive element is opened and immediately closed again. In this case, a keyframe animation stops abruptly, the element jumps back to its normal style or to the starting value of the fade-out animation, resulting in a visible jerk.</p>
<p>A transition, on the other hand, reverts from the current point where it was interrupted. If the element was only halfway through fading in, it will fade out again starting exactly from that halfway point. The transition remains smooth in every situation, without any additional JavaScript for the animation itself.</p>
<p>Click the buttons to see the difference. Notice how when you cancel the <code>@keyframes</code> animation, regardless of where it is in the timeline, it’ll jump to full opacity, whereas the <code>transition</code> version cancels from where it was.</p>
<p>What happens with browsers that don’t recognize <code>@starting-style</code>? Well, it’s actually not that complicated because browsers running on an outdated version or that don’t support this rule just ignore <code>@starting-style</code>, thanks to CSS’ declarative nature. The element appears and disappears without animation.</p>
<p>Of course, the <a href="https://www.w3.org/WAI/WCAG22/quickref/">WCAG Accessibility Guidelines</a> must also be taken into account here. This includes considering users who have enabled reduce motion in their operating system settings, for example, because animations trigger dizziness or nausea for them. The browser does not automatically disable transitions in this case; you have to handle that yourself. However, with the <code>prefers-reduced-motion</code> media query, a few lines of code are all it takes:</p>
<pre>
<code>@media (prefers-reduced-motion: reduce) {
  .myselector {
    transition: none; 
  }
}
</code>
</pre>
<p>This is more relevant for movement-based transitions, rather than fade-in, fade-out transitions though.</p>
<p>With <code>@starting-style</code> and <code>allow-discrete</code>, CSS fills a gap that previously could only be addressed with <code>@keyframes</code> or JavaScript tricks. Just a few lines are all it takes for elements to appear and disappear just as smoothly as they do during any other state transition.</p>
<p>Thanks to progressive enhancement, you can already use this rule without hesitation. In the worst-case scenario, there just won’t be any animation, which is a perfectly good <a href="https://piccalil.li/blog/its-about-time-i-tried-to-explain-what-progressive-enhancement-actually-is/#what-is-a-minimum-viable-experience">minimum viable experience</a>.</p>
<p><strong>Enjoyed this article?</strong> <em>You can support us by <a href="https://opencollective.com/piccalilli/contribute/leave-a-tip-90508/checkout?interval=oneTime&amp;amount=3">leaving a tip</a> via Open Collective</em></p>
<aside data-author-summary-variant="post"><figure><figcaption>Author<h2>Felix Graßl</h2></figcaption></figure><p>A front-end web developer who likes smooth and good-looking web experiences without relying on JS or third-party libraries.</p></aside>
<h2><p>Save 35% on all of our high quality, premium courses using the code <code>WINTER35</code> at checkout.</p></h2>
<p>Use the code <code>WINTER35</code> at checkout to get our courses for only £249 <strong>£161.85</strong>. By taking our courses, you’re supporting independent publishing, rooted in doing right for workers in design, development and leadership.</p>
<figure><a href="https://piccalil.li/courses"><img alt="Save 35% on all courses" src="https://piccalil.b-cdn.net/images/ads/winter35-2026-graphical-home-and-social.png?format=webp"/></a><figcaption><a href="https://piccalil.li/courses">Save 35% on all courses</a></figcaption></figure>
<h2>Newsletter</h2>
<p>Newsletter</p>
<p>Join thousands of subscribers and discover our weekly newsletter, featuring high quality, curated design, dev and tech links.</p>
<dl data-key-value-group-variant="large-titles"><dt>Short.</dt><dd>A handful of links, weekly</dd><dt>Digestible.</dt><dd>Readable in a couple of minutes</dd><dt>Curated.</dt><dd>Good links, curated by humans, not AI</dd><dt>Free.</dt><dd>Zero cost, and no spam, ever</dd></dl>
<h2><p>Piccalilli exists to help you produce the best work of your career</p></h2>
<p>Founded by <a href="https://piccalil.li/author/andy-bell">Andy Bell</a> in 2018, and now also produced by the wider team at <a href="https://set.studio">Set.Studio</a>, Piccalilli is an independent publisher providing high quality <a href="https://piccalil.li/courses">premium courses</a>, <a href="https://piccalil.li/blog">articles</a> and a <a href="https://piccalil.li/the-index">newsletter</a>.</p>
<figure><a href="https://piccalil.li/about"><img alt="" src="https://piccalil.b-cdn.net/images/circle-arrow-north-east.png?format=webp"/></a></figure>
