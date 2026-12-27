<!--
SQUAT public client bundle
Copyright ©2026 Elucidate Ventures LLC. All rights reserved.
See NOTICE for the current distribution notice.
-->
# SQUAT

**AI helps you research and test. SQUAT keeps it on track.**

**[www.squat.pro](https://www.squat.pro)**

Ask your AI, like ChatGPT and Claude, to research your customers or your
product, and it will. But we all know that AI can give a different answer to the
same question asked multiple times.

SQUAT is designed to solve this problem. It makes gathering research, product
development, and testing consistent and reliable, without asking you to
surrender your expertise, your judgment, or your pocketbook.

You recruit a **squad** of simulated customers, based on what you tell SQUAT
about your real ones. Then you give your squad a mission. SQUAT records the
dialogue and gives you a full report. Findings trace back to that record, so
you've got the receipts.

- **Guided by method.** A scored test of a task, or a moderated conversation
  about an idea. SQUAT helps you fit the study to your question, and you choose
  before anything runs.
- **Run by process.** The pass mark is set before the test. Every test can
  fail, so a pass means something.
- **Keeps AI on the rails.** The work is run the same way every time, and SQUAT
  checks it as it runs.
- **Always on the record.** What was tested, who reacted, the words behind each
  finding and the method used are all saved, so you can compare results over
  time and show your work.

SQUAT's findings help you decide what to investigate next. They do not establish
what real customers think or replace human research, professional testing or
accessibility review.

## Use the AI you already have

This is the SQUAT plugin for Claude and ChatGPT. Your AI service does the
thinking. SQUAT supplies your workspace, the methodology and the ledger.
Nothing about your product or your customers is stored in this repository.

Other MCP clients are available as-is.

## Install SQUAT

Choose a [SQUAT plan](https://www.squat.pro/pricing), then open
[Account → Install](https://www.squat.pro/account/install) and select your app.
Follow the steps for your app and sign in with your SQUAT account. Keep credentials out of chat.
See [Setup & connection](https://www.squat.pro/help/manual/setup.html) for screenshots.

On a company account, ask your administrator about plugin access. On ChatGPT
Business, Enterprise or Edu, someone with upload permission adds the plugin
for the workspace. On Claude Team or Enterprise, an owner adds the plugin
and may also need to add the connector. Each member signs in separately.

### ChatGPT chat (web and desktop app)

- **Add SQUAT and sign in:** use the full plugin on desktop. On the web, connect your workspace and add the skills separately.
- **Guided flows and commands:** ask in plain words, for example *"interview me to build a tester persona"* or *"run a panel with this project's default squad."*
- **Cards:** SQUAT's cards show in the chat.
- **Testing your live product:** through ChatGPT Work or Codex on the same account, which drive your product in a browser on your computer.
- **Your files:** upload them into the chat. For folders on your computer, use ChatGPT Work or Codex.

#### ChatGPT desktop (Work or Codex)

1. On the Install page, choose **ChatGPT → Desktop app → Connect with the plugin → Download plugin**.
2. Open **Plugins → Add → Upload plugin archive** in ChatGPT. Choose the file and select **Add plugin**.
3. On the SQUAT page, select **Install plugin**. Select **Try now**, send the suggested prompt and sign in when asked.

#### ChatGPT on the web

The skills alone won’t connect your workspace.

1. Open **Plugins → Add → Add custom MCP server**. Enter **SQUAT** and `https://api.squat.pro/mcp`.
2. Review the notice, check **I understand and want to continue**, then select **Create as a plugin**. Select **Continue to SQUAT** and sign in.
3. On **Account → Install**, choose **ChatGPT → Web**. Under **Step 2**, select **Download SQUAT skills**. In ChatGPT, open **Plugins → Add → Upload plugin archive**. Choose the file, select **Add plugin**, then **Install plugin**.
4. In a new chat, type `@` to select **SQUAT skills**. Ask “Show my SQUAT workspaces and what I can do next.” Type `@` again, select **SQUAT** and send.

### ChatGPT Work and Codex (desktop app, CLI and IDE)

For ChatGPT desktop, follow the steps above. The commands below are for Codex.

- **Add SQUAT and sign in:** the SQUAT plugin, or SQUAT's address under MCP servers, then SQUAT's sign-in page.
- **Guided flows and commands:** the plugin's skills: mention `@squat` in the desktop app, or list them with `/skills` in the CLI. Asking in plain words works too.
- **Cards:** every card has a complete text version, so results read the same without cards.
- **Testing your live product:** Codex's own browser, Chrome through the Chrome extension (`@Chrome`) for sites behind your login, or the Chrome DevTools MCP.
- **Your files:** the folders on your computer that you allow.

On the Install page, open **ChatGPT → Codex CLI or IDE extension?**

For **Codex CLI**, unzip the Codex download and keep the `squat-plugin` folder
in a permanent location. Replace `<path>` with its parent folder and run
`codex plugin marketplace add <path>/squat-plugin` in a terminal. In Codex,
open `/plugins`, install SQUAT and sign in. Start a new task.

For the **IDE extension**, add `https://api.squat.pro/mcp` as an MCP server
and sign in.

### Claude chat (claude.ai and the desktop app)

- **Add SQUAT and sign in:** one upload covers claude.ai, the desktop app and Cowork. Connect your account after installing.
- **Guided flows and commands:** ask in plain words. With the plugin added, Claude applies SQUAT's guided flows when they fit what you ask.
- **Cards:** SQUAT's cards show in the desktop app. Every card has a complete text version, so results read the same without cards.
- **Testing your live product:** through Claude Cowork or Claude Code on the same account.
- **Your files:** upload them into the chat, or connect folders in the desktop app.

1. On the Install page, choose **Claude → Download plugin**.
2. In Claude, open **Customize → Plugins → Add → Upload plugin**. Choose the file and select **Upload**.
3. On the plugin’s **Connectors** tab, select **Connect**. On the Install page where you downloaded the plugin, open **Claude → Connect by address** only to compare the URL with the one Claude shows. Skip the custom connector steps. If either URL is missing or the URLs differ, stop. If they match, return to Claude and select **Continue**, then **Add**.
4. Select **Connect** again and sign in. Check that the connector shows **Connected**.

### Claude Cowork (desktop app)

- **Add SQUAT and sign in:** the connector you added in Claude chat, then SQUAT's sign-in page.
- **Guided flows and commands:** the plugin's slash commands, or ask in plain words.
- **Cards:** every card has a complete text version, so results read the same without cards.
- **Testing your live product:** Cowork's built-in browser, on the Pro, Max and Team plans, and on Enterprise when an admin turns it on.
- **Your files:** the folders you connect to Cowork.

If you already installed the plugin in Claude chat, skip the upload in Cowork.

### Claude Code (terminal, IDE and the desktop Code tab)

- **Add SQUAT and sign in:** the SQUAT plugin, `claude mcp add`, or the connector on your Claude account, if available. Use `/mcp` to sign in.
- **Guided flows and commands:** every SQUAT flow as `/mcp__squat__` followed by its name, plus the plugin's short commands such as `/run-round`.
- **Cards:** every card has a complete text version, so results read the same without cards.
- **Testing your live product:** Claude in Chrome, the Playwright MCP, or the Chrome DevTools MCP.
- **Your files:** your files and shell, directly.

On the Install page, open **Claude → Use Claude Code in the terminal?**
Unzip the Claude Code download. Start Claude Code in the folder containing
`squat-plugin` and run these commands in order.

```text
/plugin marketplace add ./squat-plugin
/plugin install squat@squat
/reload-plugins
```

To add the connector alone:
`claude mcp add --transport http squat https://api.squat.pro/mcp`. Then run
`/mcp`, choose SQUAT, and complete SQUAT's sign-in page.

### LM Studio (local models)

- **Add SQUAT and sign in:** an entry in LM Studio's `mcp.json`, then SQUAT's sign-in page.
- **Guided flows and commands:** ask in plain words. LM Studio uses SQUAT's tools directly and has no command menu.
- **Cards:** every card has a complete text version, so results read the same without cards.
- **Testing your live product:** LM Studio can run qualitative panels when the tools and materials are available. It cannot run scored UAT, Live rounds or Represented rounds.
- **Your files:** use the host’s supported upload flow or select files already in your SQUAT project.

Add SQUAT to LM Studio's `mcp.json`:

```json
{
  "mcpServers": {
    "squat": {
      "url": "https://api.squat.pro/mcp"
    }
  }
}
```

The first connection opens SQUAT's sign-in page in your browser. Sign in with
your account. Keep credentials out of `mcp.json`. If your version cannot connect
to a hosted MCP server and sign in, use a compatible client.

### Mobile (the Claude and ChatGPT apps)

- **Add SQUAT and sign in:** the connectors you already added on your account.
- **Guided flows and commands:** ask in plain words. Mobile suits review, reports and recruiting by interview.
- **Cards:** every card has a complete text version, so results read the same without cards.
- **Testing your live product:** from a computer using ChatGPT Work or Codex, Claude Cowork, or Claude Code.
- **Your files:** from a computer, on the platforms above.

### Finish connecting

The first SQUAT action may open a browser sign-in. Choose **Sign in with email or
Google** and use your SQUAT account; do not paste a license key into a chat. Then
ask:

> Use SQUAT to show my workspace status.

You should see your workspace name.

Good first requests include:

- *"Use SQUAT to show me my workspace and the best next move."*
- *"Use SQUAT to recruit a tester from these interview notes."*
- *"Set up my first SQUAT project and recruit a small squad."*
- *"Use SQUAT to run a round on this product."*

## Bring in your past work

Already have projects, personas or past rounds? Ask your AI to bring them into
SQUAT. You review the matches before anything is saved.
[Importing & content packs](https://www.squat.pro/help/manual/importing.html)
shows you how (sign in to read the manual). The file formats are in
[`schemas/`](schemas).

## What's in this repository

- `skills/`: SQUAT's guided flows. Each one loads the current method from SQUAT
  before it starts.
- `.claude-plugin/`, `.codex-plugin/` and `.agents/`: what Claude, ChatGPT and
  Codex need to install the plugin.
- `.mcp.json`: the address your AI uses to connect to SQUAT.
- `schemas/`: file formats for bringing in projects, rounds and panels.
- `assets/`: the SQUAT icon.

Never put passwords, license keys or customer information in this repository or
in a chat.

## Alternative: license key

Most people sign in with their SQUAT account. For a client that needs a
license key, enter it on SQUAT’s sign-in page. Agents and CI can also use a
key as a bearer credential over hosted HTTPS through a protected credential
store. A license key starts with `sqk_`. Get one from your account at
[www.squat.pro/account](https://www.squat.pro/account).

- Hosted HTTP endpoint: `https://api.squat.pro/mcp`
- Full steps for each client:
  [Appendix: license key](https://www.squat.pro/help/manual/appendix-license-key.html)

Use only the intended HTTPS endpoint. Never forward a credential to a
different origin or an HTTP address. Keep keys out of chat, repositories
and shared configuration files.

## Help

- [Quick start](https://www.squat.pro/help/manual/quick-start.html) (sign in to read the manual)
- [User manual](https://www.squat.pro/help/manual/)
- [Help center](https://www.squat.pro/help)
- [Contact support](https://www.squat.pro/support)
- [SQUAT website](https://www.squat.pro)

## License

Proprietary. Copyright ©2026 Elucidate Ventures LLC. All rights reserved. This
bundle is distributed for use with the SQUAT service; see `NOTICE`, or contact
[licensing@elucidate.ventures](mailto:licensing@elucidate.ventures).
