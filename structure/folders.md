# How Rashad AI is organised

Only the top level is shown.

```
rashad-ai/
  src/
    pages/          one file per page: chat, blog, account, legal pages
      admin/        the pages of the panel
      auth/         sign up, login, new password
      profile/      the member's own pages: chat history, saved answers, settings
    components/     shared parts, such as the header, the typing effect, a comment
      admin/        24 parts used only in the panel
    store/          one Zustand store per subject: chat, login, blog, language
    lib/            the lines out: Supabase, email, images
    i18n/locales/   every word on the site, in Arabic and English
  api/              the email service, as it runs online
  server/           the same service, for working on my computer
  supabase/         the SQL for the tables and the access rules
```

A page does not call the AI itself. It hands the question to the chat store, and the store sends it, waits, and gives the answer back to the screen. When the model changes, that one file is where I work.
