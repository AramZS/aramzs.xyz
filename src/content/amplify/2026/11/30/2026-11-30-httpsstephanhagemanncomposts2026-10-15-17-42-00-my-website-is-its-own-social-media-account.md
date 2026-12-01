---
author: stephanhagemann.com
cover_image: 'https://stephanhagemann.com/images/posts/2026-10-15-architecture.png'
date: '2026-12-01T01:45:27.324Z'
dateFolder: 2026/11/30
description: >-
  Five years ago I wrote about making this website come to life by connecting it
  to social media. The idea was, and still is, that my writing lives here, and
  the…
isBasedOn: >-
  https://stephanhagemann.com/posts/2026-10-15-17-42-00-my-website-is-its-own-social-media-account/
link: >-
  https://stephanhagemann.com/posts/2026-10-15-17-42-00-my-website-is-its-own-social-media-account/
slug: >-
  2026-11-30-httpsstephanhagemanncomposts2026-10-15-17-42-00-my-website-is-its-own-social-media-account
tags:
  - code
  - tech
  - decentralization
title: My website is now its own social media account
---
<p>Five years ago I wrote about <a data-preview="2021-11-06-social-media-on-website" href="https://stephanhagemann.com/posts/2021-11-06-social-media-on-website/">making this website come to life by connecting it to social media</a>. The idea was, and still is, that my writing lives here, and the conversation about it should show up here too. For most of those five years, the connections ran through other people’s services: <a data-url="webmention.io" href="https://webmention.io">webmention.io</a> collected the comments, <a data-url="brid.gy" href="https://brid.gy">Bridgy</a> and later <a data-url="fed.brid.gy" href="https://fed.brid.gy">Bridgy Fed</a> carried my posts out to Twitter, the fediverse and Bluesky, and carried the replies and likes back.</p>
<p>Last week I cut those out. This site is now its own fediverse account, its own Bluesky account, and it receives its own webmentions. Nothing sits between you and it except the protocols.</p>
<h2>Why</h2>
<p>I wanted the experience to be self-contained. When somebody replied to a post, the reply went to Bridgy Fed, which turned it into a webmention, which went to webmention.io, which my build picked up on its next run. Every one of those hops was a place where things could go quiet without anybody noticing.</p>
<p>And I wanted to push the boundary of what I can do with self-hosted web publishing and social media on one small server. The site had already grown webmention push notifications and a little mobile posting pipeline. The obvious next question was: how much of the social part can live here too? It turns out, pretty much all of it.</p>
<p>Let me be clear about Bridgy Fed, though: it is a gift to the open web. It did exactly what it promised for a year and a half, and its migration tools are the reason this move was possible at all. If you want your website on the fediverse this afternoon, Bridgy Fed is still the answer.</p>
<h2>The new setup</h2>
<p>There is one static website, plus three small services.</p>
<figure><img alt="The new setup: a regular build turns the Git repository into the static site and hands posts, profile and follow list to the activitypub service. That service talks to the fediverse and, through its own Bluesky PDS, to Bluesky, and passes replies, likes, reposts and quotes to the webmentions service, which also receives webmentions from other websites. The build reads all interactions back from the webmentions service." src="https://stephanhagemann.com/images/posts/2026-10-15-architecture.png"/><figcaption>The new setup: a regular build turns the Git repository into the static site and hands posts, profile and follow list to the activitypub service. That service talks to the fediverse and, through its own Bluesky PDS, to Bluesky, and passes replies, likes, reposts and quotes to the webmentions service, which also receives webmentions from other websites. The build reads all interactions back from the webmentions service.</figcaption></figure>
<p><strong>A webmention receiver.</strong> A small Rust service now accepts webmentions for stephanhagemann.com, verifies that the source really links to the target, stores the source, and keeps a copy of the author’s photo so comments don’t depend on somebody else’s avatar server. The same service was already sending the push notifications for new comments, so it is now the one place where every interaction lands.</p>
<p><strong>A fediverse account.</strong> A <a data-url="fedify.dev" href="https://fedify.dev">Fedify</a> service makes this site a fediverse actor. The handle is now the short one: <code>@stephan@stephanhagemann.com</code>. My favorite part is that a post’s URL <em>is</em> the post. Ask for <code>/posts/&lt;slug&gt;</code> with a browser and you get the page. Ask for it with an ActivityPub <code>Accept</code> header and you get the object that Mastodon sees. There is no second copy somewhere under a bridge’s domain. Replies, likes, boosts and quotes arrive in the service’s inbox and go straight into the webmention store, next to the webmentions proper.</p>
<p><strong>A Bluesky account on its own PDS.</strong> The <a data-url="atproto.com/guides/self-hosting" href="https://atproto.com/guides/self-hosting">Personal Data Server</a> is Bluesky’s own, unchanged, running as one more container. The account kept its identity (the DID), so the handle, the posts and the followers all came along. An adapter publishes new posts to the PDS and polls its notifications for replies, likes, reposts and mentions, which end up in the same store as everything else.</p>
<p>Then there is the thing that didn’t change: the site itself. Posts are still Markdown files in a git repository, and the site is still static, rebuilt regularly. The services read the build’s output and deliver it; they don’t own anything. A reply from Mastodon shows up on the post page at the next build, like it did before. <a data-preview="2025-04-21-05-41-24-post" href="https://stephanhagemann.com/posts/2025-04-21-05-41-24-post/">Slowcial</a>, as I called it when I tested the posting pipeline last year, is still the right speed for me and this website.</p>
<h2>What moved and what got lost</h2>
<p>The fediverse migration is an ActivityPub <code>Move</code>: the old account tells its followers’ servers “I am now over there,” and the servers follow the new account on your behalf. Some of them did. If you followed this site before and the follow didn’t make it, please search for <code>@stephan@stephanhagemann.com</code> and follow again. I’d love to see you back!</p>
<p>What the <code>Move</code> does not carry is the other direction. The accounts I followed through Bridgy Fed stayed behind, and the Bridgy Fed account is gone now. I rebuilt the list by hand, and in the process gave it a home that cannot get lost again: the people this site follows are a YAML file in the repository. The service follows exactly that list, on whichever network a handle belongs to, and collects what those accounts post into a timeline on a private page. Following somebody now means a git commit. I get more joy out of that than I probably should.</p>
<h2>What this is not</h2>
<p>This is not a Mastodon client. I do not act as the account from a phone app. The private timeline is rudimentary, and there is no reply button (yet). When I want to answer somebody, I write a reply post here, and the services deliver it to the thread it answers, on the fediverse or on Bluesky. The site is the account, and everything the account does is something the site published.</p>
