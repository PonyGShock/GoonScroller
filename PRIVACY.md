# Privacy policy

GoonScroller does not collect, store or send any personal data. There are no analytics, no
tracking, no ads and no servers of our own.

**What it stores.** Your settings (auto-scroll delay, options, page keys) are kept in the browser's
extension storage. If you're signed in to your browser with sync turned on, the browser syncs them
across your devices. Nobody else can see them.

**What it reads.** On reddit.com, x.com / twitter.com, inside redgifs.com embeds and (only if you
turn it on) in the local IBOH app, the extension looks at the page to find posts, pictures, videos
and buttons, so it can scroll to them and start or pause videos. This happens only in your browser.
Nothing from those pages is copied anywhere.

**Network requests.** The only requests the extension makes itself are when *you* press Save on
Reddit: it asks Reddit (reddit.com, or oauth.reddit.com for the newer kind of Reddit login), with
your existing Reddit login, to save or unsave that post and to check that it worked. These are the
same kind of requests Reddit's own Save button makes. Your login is only used for that and never
sent anywhere else.

**Permissions and why:**

- *Access to reddit.com, x.com, twitter.com:* to find and scroll to posts, and to flip galleries,
  play videos, upvote/like and save when you ask.
- *Access to redgifs.com:* only inside redgifs videos embedded in Reddit or X pages, to see how long
  the video is and to start/pause it. The helper only talks to that Reddit/X page, and only
  exchanges the video's length and position and "play"/"pause".
- *Access to localhost (optional, off by default):* only if you tick "Work in IBOH" in the panel.
  It lets GoonScroller scroll IBOH, a local imageboard app that runs on your own computer
  (`localhost:8787`). Any other local page is left alone, and unticking it gives the access back.
- *storage:* to remember your settings.
- *scripting:* so it works in Reddit/X tabs that were already open when you installed it.

Questions: open an issue on the project's GitHub page.
