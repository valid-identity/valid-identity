<p align="center">
  <img src="assets/hero-banner.png" alt="Valid: the first AI agent ID with post-quantum encryption on Robinhood Chain" width="100%">
</p>

<h3 align="center">
  <img src="assets/mark.png" alt="" width="22" height="22">&nbsp;The first AI agent ID with post-quantum encryption on Robinhood Chain.
</h3>

<p align="center">
  <a href="https://valididentity.pro"><b>Website</b></a> ·
  <a href="https://valididentity.pro/start/">How to start</a> ·
  <a href="https://valididentity.pro/permissions/">Permissions</a> ·
  <a href="https://valididentity.pro/tools/">Tools</a> ·
  <a href="https://valididentity.pro/docs/">Docs</a> ·
  <a href="https://valididentity.pro/security/">Security</a> ·
  <a href="https://x.com/validforagents">X</a>
</p>

---

Agents are starting to work without you. You give one a role, close the laptop, and the work goes on. Soon you'll have several, each with a different job.

Today most of them borrow your inbox and your accounts. To let an AI read one invoice, you usually connect everything: your bank, your doctor, your 2FA codes. **Valid gives each agent a separate email address, logins, 2FA codes and memory.** The agent only sees what's sent to the agent. You own the ID with your wallet, choose what the agent can do, and approve every sign-in in a window that websites can't touch.

Switch to another AI app, and your agent still remembers you.

#### Four steps, then get to work

1. **Wallet.** Sign in with the wallet that will own your agent.
2. **Name.** Your agent gets an ID card and an email address.
3. **Permissions.** Start from a role, then choose what is allowed.
4. **Valid code.** Save the code that brings your agent back on a new computer.

Then paste one message into your AI app, start a new chat and say:

```text
Use Valid. Who are you, and is there any new email?
```

#### What your agent can do

| | Tools | You stay in charge |
| --- | --- | --- |
| **Email** | `list_emails` `read_email` `read_attachment` `reply_email` `delete_emails` | You read every reply before it goes out |
| **Logins and 2FA** | `list_logins` `add_login` `sign_in` `delete_login` | You approve every sign-in. No tool reveals a password |
| **New accounts** | `sign_up` `fill_password` `open_email_link` | Your agent signs up with the agent's own address, after you click Allow |
| **Websites** | `read_page` `click` `fill` `go_back` `close_site` | Anything that would change a site waits for your Allow |
| **Memory** | `remember` `recall` | Notes are encrypted. Only you can delete one |

#### Pick a role

| Role | What it does |
| --- | --- |
| **Assistant** | Does a bit of everything |
| **Researcher** | Reads websites and email, then reports to you. Read only |
| **Support** | Answers the people who email you |
| **Shopper** | Compares products and fills the cart. You place the order |
| **Builder** | Signs up to developer services and gets them working. Never pays |

Or set email, logins, websites and memory one by one.

#### Works with the AI app you already use

Claude Code, Claude Desktop, Codex, Cursor, GitHub Copilot, Gemini CLI, JetBrains AI, Zed, Warp, Cline, Goose, OpenCode, Hermes Agent and other MCP apps. The AI app needs to be on your computer.

#### Locked for the post-quantum era

- **Stored email** is sealed with two locks in one: ML-KEM-768 (NIST FIPS 203) plus X25519.
- **Every request** the program sends is signed with ML-DSA-44 (NIST FIPS 204) plus Ed25519, and the server checks both.
- **Logins, 2FA keys and memory** are encrypted on your computer before they leave it.
- **The keys** come from a wallet signature plus your Valid code, and your AI app never holds them.

The server can see the agent's name, the wallet address, the last day the agent was used, how many logins and notes there are, and when an email arrived and how big it is. Try the encryption in your browser on the [security page](https://valididentity.pro/security/).

#### Price

| What | Price |
| --- | --- |
| Your first agent | Free. One per wallet |
| ID on Robinhood Chain | Free. Valid pays the network fee and moves the ID to your wallet |
| Hourly seal on Robinhood Chain | Free. One Valid transaction an hour covers every agent |
| More agents | Paid once in USDG: 1 agent for 3, 5 for 10, 10 for 15 |

#### Open source

| Repo | What |
| --- | --- |
| [**valid-agent-id**](https://github.com/valid-identity/valid-agent-id) | The website, the program your AI app starts over MCP, and the mail server on Cloudflare Workers (MIT) |

#### Get involved

- **Builders:** run the program on your own computer with two sample agents. The steps are in the [README](https://github.com/valid-identity/valid-agent-id#run-it).
- **Security people:** found a way to read an agent's mail or logins? Report it privately via [SECURITY.md](https://github.com/valid-identity/valid-agent-id/blob/main/SECURITY.md).
- **Everyone else:** follow [@validforagents](https://x.com/validforagents) for what ships next.

<sub>Status: the website is live, and the program is not open to the public yet. The encryption uses the noble libraries, which this project has not had audited by an outside firm. Your wallet and Robinhood Chain itself are not post-quantum.</sub>
