# Lovelycode for Claude Code

Make and edit websites on [Lovelycode](https://lovelycode.app) from Claude Code. Sign
in once; there is no token to paste.

## Install

```
/plugin marketplace add couzinhub/lovelycode-claude
/plugin install lovelycode@lovelycode
```

Then run `/mcp`, choose `lovelycode` and sign in. A Lovelycode page asks "Connect Claude
Code?"; press Allow.

## Use

Ask for what you want:

- "Make a new website on Lovelycode from this folder."
- "Change the heading on my portfolio site."
- "Put the previous version of my site back."
- "Push this branch and publish it on Lovelycode."

`/lovelycode:publish` publishes the folder you are in.

## What it can do

Make websites, list them, read and edit their files, change their settings, restore an
earlier version, and publish a branch of a GitHub repository (connect GitHub under
Account on lovelycode.app first). It cannot delete a website or read a password.

To disconnect, open Account, API on lovelycode.app and press Disconnect.

More: https://lovelycode.app/docs/connector
