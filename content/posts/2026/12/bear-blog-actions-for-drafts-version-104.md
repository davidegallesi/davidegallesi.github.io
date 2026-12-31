{
  "date" : "2026-12-16T10:00:00+01:00",
  "lastmod" : "2026-12-29T12:33:48+01:00",
  "params" : {

  },
  "slug" : "bear-blog-actions-for-drafts-version-104",
  "title" : "Bear Blog actions for Drafts version 1.0.4",
  "url" : "/2026/12/bear-blog-actions-for-drafts-version-104/"
}

A small update to the Drafts actions for Bear Blog, with a fix worth installing.

I have noticed that the `bearblog` credential never showed up in Drafts' Settings > Credentials, even though the actions worked fine. I went looking for the cause and found it in my own code: Configure removed the credential and saved it again in the same run. Drafts syncs credentials between devices, and that sequence hid the entry from the list.

While investigating I also learned that the API key is not stored on a single device, as I had written in the documentation. Drafts syncs it, so a key entered on the Mac is available on the iPhone and iPad too. The README now explains this properly in the Security section.

Configure is simpler as a result. Run it and it shows the blog your credentials belong to; if there are none, it asks for them. A key that fails the connection test is not kept. To switch blog or key, forget `bearblog` in Drafts' Settings > Credentials and run Configure again.

To update, replace all the files with the new ones. If the credential still does not appear in Drafts' settings, the README explains how to reset it.

[Download version 1.0.4 on GitHub](https://github.com/davidegallesi/DratfsToBearBlog/releases/latest)
