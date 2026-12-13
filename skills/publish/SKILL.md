---
description: Publish a folder of static files as a website on Lovelycode, update one already there, or make a website follow a GitHub branch. Use when asked to put a site online, publish, deploy or host it with Lovelycode.
---

# Publish to Lovelycode

Lovelycode hosts static websites. The `lovelycode` tools make and change them; every
change is live when the tool answers.

## Before you start

- If the `lovelycode` tools are missing or answer that sign-in is needed, ask the person
  to run `/mcp`, choose `lovelycode` and sign in. Do not ask for a token.
- Find the folder that IS the site: the one whose `index.html` should be the homepage. If
  the project has a build step, that is the build output (`dist`, `build`, `out`,
  `_site`), built first.

## A new website

1. `create_website` with a name. Keep the `id` and the address it answers.
2. `change_files` with the files (see "Sending files").
3. Give the person the address.

## A website that exists

1. `list_websites`. If it is not certain which one the person means, ask, naming them
   by address. Never guess, and never make a second website to avoid asking.
2. `list_files` to see what is there. `read_file` before changing a page: a write
   replaces the whole file.
3. `change_files` with what changed, and `delete` for files that are gone.

A change that went wrong is undone with `restore_version` and `"previous"`.

## From a GitHub branch

When the person asks to publish a branch ("push this branch and publish it on
Lovelycode"), the website follows the branch: every push updates it.

1. Push the branch. `git remote get-url origin` names the repository, as `owner/name`.
2. `create_website` with a name. Send no files.
3. `link_github` with the website's id, the repository and the branch.
4. Give the person the address. From then on a change is a push, never `change_files`.

- The top of the repository must be the site, with `index.html` there. If the site is
  built into a folder (`dist`), say so and publish that folder with `change_files`
  instead.
- `github_not_connected`: ask the person to connect GitHub on lovelycode.app, under
  Account, GitHub, then try again.
- "This connection is not allowed to do that": ask the person to disconnect Claude Code
  under Account, API on lovelycode.app, then sign in again with `/mcp`.
- To follow another branch of the same repository, call `link_github` again on the same
  website, a minute or more after the last. Another repository needs a new website.
  Never link a website that already has files of its own: it is refused.
- `github_unavailable` or `deploy_running`: wait a minute and call again.
- To stop following and edit by hand: `unlink_github`. The files stay. Say first that
  linking it again is done on lovelycode.app, not from here.

## Sending files

- A path is relative to the site folder, with forward slashes: `index.html`,
  `css/site.css`.
- Text files (HTML, CSS, JavaScript, SVG, JSON, XML, plain text) go as they are.
- Anything else (images, fonts) goes with `"encoding": "base64"`.
- One `change_files` call takes at most 100 files and about 4 MB. Send a larger site in
  several calls, pages last, so no page is live before what it loads.
- Leave out every file or folder whose name starts with a dot (`.git`, `.env`,
  `.DS_Store`); they are refused. `.well-known` is the one exception.

## When the folder is large

Files sent this way pass through the conversation. For a site with many images, or more
than a few megabytes, say so and offer the command-line tool instead, which uploads the
folder directly:

```
npx @lovelycode/cli deploy ./dist
```

It needs a token from Account, API on lovelycode.app, set as `LOVELYCODE_TOKEN`. Never
ask the person to paste the token into the conversation. It publishes to a website of
its own, not to one made with the tools above.

## What these tools do not do

They do not delete a website, and they never read back a password or the value of an
environment variable. Settings (Online or Offline, the address, a password, a custom
domain) are `change_setting`, one per call.
