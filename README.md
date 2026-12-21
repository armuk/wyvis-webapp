# wyvis.app

Static files for the public apex `wyvis.app`, served by GitHub Pages. Nothing
else of Wyvis is public; the server is internal at `home.wyvis.app`.

- `.well-known/apple-app-site-association`: lets Apple verify the iOS app
  (`DJWV696HM8.app.wyvis`) for the sign-in universal link and passkeys.
- `oauth/callback.html`: the page (served at `/oauth/callback` with no redirect) behind the sign-in universal link. The app
  normally catches the link first; this page only shows if it doesn't. It has
  no scripts.
- `.nojekyll`: publish the `.well-known` folder as is.

No analytics, no scripts, no third-party requests.
