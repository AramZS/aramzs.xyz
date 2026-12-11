---
author: Simon Willison
cover_image: 'https://static.simonwillison.net/static/2026/dbshare-squirrels.webp'
date: '2026-12-10T05:35:26.475Z'
dateFolder: 2026/12/10
description: >-
  dbshare.town by Alex Garcia is a neat new platform for sharing SQLite
  databases on top of Bluesky’s AT Protocol distributed social network. AT
  Protocol is mostly used for social media …
isBasedOn: 'https://simonwillison.net/2026/Dec/9/dbshare-town/'
link: 'https://simonwillison.net/2026/Dec/9/dbshare-town/'
slug: 2026-12-10-httpssimonwillisonnet2026dec9dbshare-town
tags:
  - tech
  - decentralization
title: dbshare.town publishes SQLite databases via AT Protocol and Bluesky
---
<h2>dbshare.town publishes SQLite databases via AT Protocol and Bluesky</h2>
<p><a href="https://dbshare.town/">dbshare.town</a> by Alex Garcia is a neat new platform for sharing SQLite databases on top of Bluesky’s <a href="https://atproto.com">AT Protocol</a> distributed social network. AT Protocol is mostly used for social media posts, images, and videos, but the underlying PDS (Personal Data Server) mechanism can host files of other types as well, and the protocol actively supports experimentation with different formats. <strong>dbshare.town</strong> uses this to store public SQLite database files directly on your PDS, and also supports private databases thanks to the new <a href="https://atproto.com/guides/spaces">Spaces mechanism</a>, which entered public beta <a href="https://atproto.com/blog/the-spaces-public-beta-is-now-live">on December 1st</a>.</p>
<p>Here’s what I see when I’m signed in:</p>
<figure><img alt='Screenshot of the dbshare.town web app. Top navigation: dbshare.town logo, Explore, a "+ New database" button and a user avatar menu. Heading: Publish SQLite databases to your PDS. Text: dbshare.town is a place to share databases you create or curate: city budgets, bird counts, side-project scrapers. Your databases live in your own ATProto account (highlighted), under the handle you already use. Find what others have published, like the ones you love, and open any of them in the browser to start digging. To the right is a large blue circle logo showing a building with a flag. Tabs: Explore, Your databases 2 (selected), Liked 0. A filter bar reads: All 2 · Public 1 · Private 1. First database: 2018 Central Park Squirrel Census, with a green "listed" badge - From https://github.com/mine-cetinkaya-rundel/nycsqui (truncated) - 616.0 KB · CC0 1.0 Universal · Created just now - with links Open in, Edit, Delete. The "Open in" menu is expanded showing: lite.datasette.io Datasette Lite, pdsls.dev the raw record, Blob URL downloads the file. Second database: fitness-data, with a padlock "private" badge - 956.0 KB · Created 4 days ago - with links Edit, Delete.' src="https://static.simonwillison.net/static/2026/dbshare-squirrels.webp"/></figure>
<p>I’ve shared a copy of the <a href="https://github.com/mine-cetinkaya-rundel/nycsquirrels18">NYC squirrel census</a>, compiled into a SQLite database. You can see the <a href="https://dbshare.town/@simonwillison.net/3n46v7zz7ud2d">dbshare.town page for that here</a>, but note that the actual data is stored in my PDS. If you click the “Open in Datasette Lite” link you’ll get a URL like this one:</p>
<p><a href="https://lite.datasette.io/?url=https%3A%2F%2Fshimeji.us-east.host.bsky.network%2Fxrpc%2Fcom.atproto.sync.getBlob%3Fdid%3Ddid%253Aplc%253Akft6lu4trxowqmter2b6vg6z%26cid%3Dbafkreide26nce64d5hprjsb24o24m2ha4hsa6uuo5ejzkfbes2b6hih2py%26name%3D%2F3n46v7zz7ud2d.db">https://lite.datasette.io/?url=https%3A%2F%2Fshimeji.us-east.host.bsky.network%2Fxrpc%2Fcom.atproto.sync.getBlob%3Fdid%3Ddid%253Aplc%253Akft6lu4trxowqmter2b6vg6z%26cid%3Dbafkreide26nce64d5hprjsb24o24m2ha4hsa6uuo5ejzkfbes2b6hih2py%26name%3D%2F3n46v7zz7ud2d.db</a></p>
<p>Which decodes to:</p>
<p><code>...?url=https://shimeji.us-east.host.bsky.network/xrpc/com.atproto.sync.getBlob?did=did%3Aplc%3Akft6lu4trxowqmter2b6vg6z&amp;cid=bafkreide26nce64d5hprjsb24o24m2ha4hsa6uuo5ejzkfbes2b6hih2py&amp;name=/3n46v7zz7ud2d.db</code></p>
<p>That URL for retrieving the SQLite database file from my PDS is stable—the <code>?did=</code> is my identity, the <code>&amp;cid=</code> is a content hash. I’m not sure what <code>&amp;name=</code> is for, it’s not <a href="https://atp.readthedocs.io/en/latest/models/com/atproto/sync/getBlob/">listed in the getBlob documentation</a>—maybe it’s there just to ensure the URL ends in <code>.db</code>?</p>
<p>Bluesky’s PDS serves open CORS headers (confirmed by my <a href="https://tools.simonwillison.net/cors-fetch#url=https%3A%2F%2Fshimeji.us-east.host.bsky.network%2Fxrpc%2Fcom.atproto.sync.getBlob%3Fdid%3Ddid%253Aplc%253Akft6lu4trxowqmter2b6vg6z%26cid%3Dbafkreide26nce64d5hprjsb24o24m2ha4hsa6uuo5ejzkfbes2b6hih2py%26name%3D%2F3n46v7zz7ud2d.db">CORS fetch tester tool</a>), which means client-side web apps <a href="https://simonwillison.net/2026/Nov/17/datasette-lite/">like Datasette Lite</a> can directly access files that are hosted there.</p>
<h4>Outsourcing file hosting to someone else</h4>
<p>Hosting files for other people is a risky business, especially as a free, volunteer-run service. <a href="https://denise.dreamwidth.org/91757.html">A guide to potential liability pitfalls for people running a Mastodon instance</a> is a handy description of some of the challenges involved.</p>
<p>A neat thing about hosting files in a PDS is that the complexity and liability of handling content moderation and DMCA takedown notices is outsourced to the user’s own provider of choice.</p>
<p>Apps like <code>dbshare.town</code> work as tools and aggregators, but are not responsible for hosting the content themselves. This makes it feasible for way more people to build interesting file storage and sharing applications without having to engage a lawyer before they launch their service!</p>
<h4>A bit more on how it works</h4>
<p>You sign into <code>dbshare.town</code> using your AT Protocol handle (mine is <code>simonwillison.net</code>)—which redirects you to your host (likely Bluesky itself) and presents the following authorization dialog:</p>
<figure><img alt="Screenshot of a Bluesky authorization dialog. Below the blue Bluesky butterfly logo: Authorize. Grant access to your account: @simonwillison.net. https://dbshare.town/client-metadata.json wants to access your account. Repository: Publish changes. Spaces: town.dbshare.vault spaces you own, with three permission badges: Read own data, Write, Manage. A yellow warning box reads: Spaces can hold private data. Use caution when granting apps access. Subject to the app's terms of service and privacy policy. Two buttons: Deny access and a blue Authorize button." src="https://static.simonwillison.net/static/2026/atproto-dbshare.webp"/></figure>
<p>Note that it’s requesting Spaces access to <strong>town.dbshare.vault</strong>.</p>
<p>If you view that <a href="https://dbshare.town/client-metadata.json">dbshare.town/client-metadata.json</a> file you can see the encoded scopes it’s requesting, pretty-printed here:</p>
<pre><code>atproto
repo:town.dbshare.database
repo:town.dbshare.like
repo:town.dbshare.profile
blob:application/x-sqlite3
blob:image/*
space:town.dbshare.vault
  ?collection=town.dbshare.database
  &amp;action=read_self
  &amp;action=create
  &amp;action=update
  &amp;action=delete
  &amp;manage=create
</code></pre>
<p>Those <code>repo:town.dbshare.</code> scopes define collections in the user’s repository (a “content-addressed Merkle-tree”, <a href="https://atproto.com/specs/repository">for what it’s worth</a>) that the application will be able to write to. This is where your public shared databases will be stored—on your own PDS, not on the <code>dbshare.town</code> service.</p>
<p>The <code>blob:</code> scopes define the types of files that can be uploaded by the app—here that’s SQLite database files and any type of image.</p>
<p>The <code>space:town.dbshare.vault</code> bit is <a href="https://github.com/bluesky-social/proposals/tree/main/0016-permissioned-data#oauth-scopes">documented here</a>. A space is effectively a namespace within your PDS that you can control access to, so it’s private by default but specific AT Protocol users (or groups of users) can be granted permission to access it.</p>
<h4>CORS-enabled file uploads</h4>
<p>I uploaded a new file through the <code>dbshare.town</code> UI and used “copy as curl” to grab the request made by my browser. The uploaded data went directly to my PDS via the <code>com.atproto.repo.uploadBlob</code> method:</p>
<pre><code>curl 'https://shimeji.us-east.host.bsky.network/xrpc/com.atproto.repo.uploadBlob' \
  -X 'POST' \
  -H 'Content-Type: application/x-sqlite3' \
  -H 'Accept: */*' \
  -H 'Authorization: DPoP eyJ0e...' \
  -H 'Sec-Fetch-Site: cross-site' \
  -H 'Sec-Fetch-Mode: cors' \
  -H 'Origin: https://dbshare.town' \
  -H 'Content-Length: 835584' \
  -H 'DPoP: eyJhb...' \
  -H 'Priority: u=3, i' \
  -H 'atproto-accept-labelers: did:plc:ar7c4by46qjdydhdevvrndac;redact' \
  --data-raw $'SQLite format 3\x00\x10\x00...'
</code></pre>
<p>Being able to sign in with Bluesky / AT Protocol to any web application and then have that application push file uploads directly to your PDS (via a CORS-enabled API, so no need for the application to proxy the file upload) feels like a really useful capability.</p>
