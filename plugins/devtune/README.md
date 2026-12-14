# DevTune plugin for Claude

Connects Claude to your DevTune project through the DevTune MCP server in code
mode, where Claude runs short programs over DevTune's operations, and adds
skills that tell Claude which DevTune tool answers each question and how
to report DevTune's numbers.

## Requirements

- A DevTune account with a project.

## Connect

Add DevTune from the Claude plugin directory. Then sign in to DevTune when
Claude asks, and choose the project this connection should use and the scopes
it may use. The connection can do what your DevTune role allows in that
project. To switch projects, reconnect and choose another.

## What it covers

- **Visibility:** brand awareness, citation presence and share of voice, the AI
  responses behind them, competitors, cited sites and content gaps.
- **AI Traffic:** crawls, answer fetches and AI-referred visits, plus 404
  demand.
- **Actions:** the ranked fix queue, briefs, drafts and the site Audit.
- **Results:** before/after measurement for shipped actions.
- **Agent Picks:** which tool AI coding assistants pick when asked to add a
  capability like auth, payments or email, how often they pick you, and the
  losing scenarios to fix.
- **Agents:** DevTune's managed agents and Dex, on plans that include them.

Claude asks before calling a tool that changes project data or spends DevTune
credits. Agent Picks, managed agents and Dex depend on your DevTune plan.
DevTune never publishes content for you.

## What it sends

The plugin runs no local code. Claude calls the DevTune MCP server over HTTPS
as you, using your DevTune sign-in, and sends the tool arguments for each call.
It sends nothing anywhere else. DevTune's privacy policy is linked from this
listing.

## Skills

- **Get started:** confirms which project is connected and what it can do.
- **DevTune:** how to use the DevTune tools and report their numbers.
- **Agent Picks:** how to read and run Agent Picks tests.

## Example prompts

- How visible is my product in AI answers this month?
- Which competitors get cited instead of us, and where?
- What should we fix first to improve our AI visibility?
- How often do coding agents pick us in our latest Agent Picks test?

## Support and license

Support is linked from this listing. The plugin is MIT licensed.
