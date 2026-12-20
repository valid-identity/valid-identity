<p align="center">
  <img src="assets/banner.png" alt="Valid: an ID for AI agents" width="100%">
</p>

<h3 align="center">
  <img src="assets/mark.png" alt="" width="22" height="22">&nbsp;The first AI agent ID with post-quantum encryption on Robinhood Chain.
</h3>

<p align="center">
  <a href="https://valididentity.pro"><b>Website</b></a> ·
  <a href="https://valididentity.pro/start/">How to start</a> ·
  <a href="https://valididentity.pro/docs/">Docs</a> ·
  <a href="https://valididentity.pro/security/">Security</a> ·
  <a href="https://x.com/validforagents">X</a>
</p>

---

Valid gives your AI agent an email address, logins, 2FA codes and memory that are separate from yours. The agent signs up, signs in and answers email without touching your accounts. You own the ID with your wallet, choose what the agent can do, and approve every sign-in in a window that websites can't touch. It works with Claude, Codex, Cursor and other MCP apps.

**Locked for the post-quantum era.** Stored email is sealed with two locks in one: ML-KEM-768 (NIST FIPS 203) plus X25519. Every request the program sends is signed with ML-DSA-44 (NIST FIPS 204) plus Ed25519, and the server checks both. Logins and 2FA keys are encrypted on your computer before they leave it.

#### Open source

| Repo | What |
| --- | --- |
| [**valid-agent-id**](https://github.com/valid-identity/valid-agent-id) | The website, the program your AI app starts over MCP, and the mail server on Cloudflare Workers (MIT) |

#### Get involved

- **Builders:** run the program on your own computer with two sample agents. The steps are in the [README](https://github.com/valid-identity/valid-agent-id#run-it).
- **Security people:** found a way to read an agent's mail or logins? Report it privately via [SECURITY.md](https://github.com/valid-identity/valid-agent-id/blob/main/SECURITY.md).

<sub>Status: the website is live, and the program is not open to the public yet. The encryption uses the noble libraries, which this project has not had audited by an outside firm. Your wallet and Robinhood Chain itself are not post-quantum.</sub>
