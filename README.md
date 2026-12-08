# Product Manager Wingman

Seventeen product management frameworks as boards in your chat, by Response Shift.
The boards, the checks they run and the optional Response Shift review are built on
Response Shift's product management knowledge.

Ask your agent about a product decision. It picks the framework that fits, or more
than one, and opens it as a board with what you already said. Anything your agent
filled in is marked as its own until you change or confirm it. You drag, score and
edit, and the board shows what your entries add up to as you work: a first place
that hangs on one estimate, a scope where most things are a Must, a feature planned
before what it depends on. Nothing goes to your agent until you press Submit; your
agent then works from the board as your input and can reopen it with changes.

## A review only when you ask

Your boards go to your own agent, and nothing on a board reaches a Response Shift
model. Your agent reviews a board when you ask it to. Only when you ask for a Response Shift review, on the board or through your
agent, is that board, with a short summary of your chat, sent to our reviewer. A
review costs Product Mastery credits, and a connection can ask for one only if you
allowed it when you connected it or later on the Connections page.

Frameworks: Opportunity Solution Tree, Impact vs Effort, Jobs To Be Done, Feature
comparison, Positioning, RICE, ICE, MoSCoW, RACI, Roadmap builder, KPI tree, Affinity
diagram, SWOT, Business Model Canvas, Ansoff Matrix, Value Proposition Canvas and
Lean Canvas.

## Free with any Response Shift account

The first time you use it, Claude asks you to sign in with a Response Shift account.
Creating one is free. Each account has 60 tool calls an hour and 300 a day, shared by
all the apps you connect. Response Shift stores no board content. It keeps your
account id with your connections and this hour's and today's call counts, a credit
record for each review you ask for, and an anonymous daily count of use per tool,
framework and kind of app. Read the [privacy statement](https://product.responseshift.com/plugin/privacy).

## Install

See [product.responseshift.com/plugin](https://product.responseshift.com/plugin) for
every app. In Claude Code you can also add the server directly:

```sh
claude mcp add --transport http pm-companion-frameworks https://product.responseshift.com/plugin/mcp
```

Then run `/mcp` in Claude Code, choose the server and sign in.

A terminal shows no board, so there your agent works through the framework with
you in text.

## What is in this folder

- `.claude-plugin/plugin.json`: the plugin manifest.
- `.mcp.json`: the server address, `https://product.responseshift.com/plugin/mcp`.
- `skills/pm-companion/SKILL.md`: how your agent chooses and opens boards, and when it
  asks for a Response Shift review.

## Support

support@responseshift.com
