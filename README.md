# Response Shift PM Frameworks

Twelve product management frameworks as boards in your chat, by Response Shift.

Ask your agent about a product decision. It picks the framework that fits, or more
than one, and opens it as a board filled only with what you already said. You drag,
score and edit. Nothing leaves the board until you press Submit; your agent then
reviews the board with that framework's guidance and can reopen it with changes.

Frameworks: Opportunity Solution Tree, Impact vs Effort, Jobs To Be Done, Feature
comparison, Positioning, RICE, ICE, MoSCoW, RACI, Roadmap builder, KPI tree and
Affinity diagram.

## Free with any Response Shift account

The first time you use it, Claude asks you to sign in with a Response Shift account.
Creating one is free. Each account has 60 tool calls an hour and 300 a day, shared by
all the apps you connect. Response Shift runs no AI model for the plugin and stores no
board content. It keeps your account id with your connections and this hour's and
today's call counts, plus an anonymous daily count of use per tool, framework and kind
of app. Read the [privacy statement](https://product.responseshift.com/plugin/privacy).

## Install

See [product.responseshift.com/plugin](https://product.responseshift.com/plugin) for
every app. In Claude Code you can also add the server directly:

```sh
claude mcp add --transport http pm-companion-frameworks https://product.responseshift.com/plugin/mcp
```

Then run `/mcp` in Claude Code, choose the server and sign in.

A terminal shows no board, so there your agent works through the framework with
you in text, with the same guidance.

## What is in this folder

- `.claude-plugin/plugin.json`: the plugin manifest.
- `.mcp.json`: the server address, `https://product.responseshift.com/plugin/mcp`.
- `skills/pm-companion/SKILL.md`: how your agent chooses, opens and reviews boards.

## Support

support@responseshift.com
