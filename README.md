# Zoonk

Run a company's Zoonk learning page. See what its customers struggle with, write courses and lessons, and suggest changes a person approves.

You need a [page for your company](https://brands.zoonk.com) with an active plan. Installing this connects your AI to it: you log in to Zoonk once, in your browser, and pick your company. Your AI reads the page, its courses, what customers ask and the numbers. Whatever it suggests waits until someone on your team approves it with a passkey.

## Install

**Claude Code**

```sh
claude plugin install zoonk --marketplace zoonk/plugin
```

**Codex**

```sh
codex plugin marketplace add zoonk/plugin &&
codex plugin add zoonk@zoonk
```

**Grok Build, in the terminal**

```sh
grok plugin install zoonk/plugin --trust
```

**Antigravity**

```sh
agy plugin install https://github.com/zoonk/plugin
```

[Every other tool](https://brands.zoonk.com/docs), Claude, ChatGPT, Grok and Muse Code included.

## Then ask

> What did customers struggle with this week?

[What you can ask](https://brands.zoonk.com/docs/asking) · [How approval works](https://brands.zoonk.com/docs/approving) · [Privacy](https://zoonk.com/privacy)

These files are written from [zoonk/zoonk](https://github.com/zoonk/zoonk). Send changes there.
