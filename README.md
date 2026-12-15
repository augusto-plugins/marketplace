# Augusto plugins for Claude

Claude plugins from [Augusto Digital](https://augusto.digital), the AI Activation Partner for mid-market companies.

| Plugin | What it does |
| --- | --- |
| [Personal Second Brain by Augusto](https://github.com/augusto-plugins/personal-second-brain) | Build your own second brain and put it to work, with Claude. |

## Add the marketplace

You need Claude on a paid plan: Pro, Max, Team or Enterprise.

**Claude Desktop:** go to **Customize**, then **Plugins**, then **Add**, then **Add marketplace**, then **Add from a repository**. Enter `augusto-plugins/marketplace`, leave **Sync automatically** on and click **Sync**. Then click **Add** next to the plugin you want.

**Claude Code:**

```
/plugin marketplace add augusto-plugins/marketplace
/plugin install personal-second-brain@augusto
```

Each plugin lives in its own repository, with its own install guide, releases and license. New versions reach you through Claude.

## Prefer your own marketplace?

Want to control which versions you run, or offer these plugins to everyone at your company? Install from a marketplace you own instead. There are two ways:

- **Make a private copy of this marketplace.** On GitHub, go to [github.com/new/import](https://github.com/new/import), paste `https://github.com/augusto-plugins/marketplace`, pick your account or your company's organization, choose **Private**, and click **Begin import**. Then add your copy, for example `your-account/marketplace`, in place of `augusto-plugins/marketplace` above, or have your Claude admin sync it as your company's marketplace. Use a copy, not a fork: GitHub does not let a fork of a public repository be private, and Claude accepts only a private or internal repository as a company marketplace.
- **Add a plugin to a marketplace you already run.** Copy that plugin's entry from this repository's [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) into the `plugins` list of your own.

Either way, each entry points at the plugin's public repository, so new versions still arrive when your marketplace syncs. To hold a version, add a `sha` field to the plugin's `source`. Each plugin's install guide has the full steps.

## Help

Email support@augustodigital.com, or visit augusto.digital.
