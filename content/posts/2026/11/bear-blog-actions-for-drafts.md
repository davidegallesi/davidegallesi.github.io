{
  "date" : "2026-11-29T10:45:36+01:00",
  "lastmod" : "2026-12-29T12:33:48+01:00",
  "params" : {

  },
  "slug" : "bear-blog-actions-for-drafts",
  "title" : "Bear Blog actions for Drafts",
  "url" : "/2026/11/bear-blog-actions-for-drafts/"
}

For a while now I've been writing and publishing this blog from [Drafts](https://getdrafts.com) using a small set of actions I built for myself, with a little help from Claude.
They've reached a point where I'm happy so I'm sharing them as version 1.0.

The idea is simple: write in Drafts, publish to Bear Blog on the Mac, iPhone or iPad. I wanted my notes to stay clean, just a title and the text, so everything else (type, status, tags, description) is set from a dialog of the Properties action. Sync works both ways. You can edit a post in Drafts or on the Bear dashboard and keep the two aligned, and if the same text has changed in both places nothing gets overwritten.

There are five actions: Configure, to set up the connection; Sync, Publish, Properties, for tags and metadata and an optional Site action, which lets you edit the home page, the navigation and the theme CSS without leaving Drafts.

You'll need Drafts Pro and an upgraded Bear Blog plan, since the API is only available on upgraded blogs.

You can find the releases [here](https://github.com/davidegallesi/DraftsToBearBlog/releases).

The [README](https://github.com/davidegallesi/DraftsToBearBlog/blob/main/README.md) on GitHub has all the informations you need to install and use the actions, including how your API key is stored and kept safe.

If you give them a try I'd love to hear how it goes you can [write me](mailto:ciao@marginalia.cc).
