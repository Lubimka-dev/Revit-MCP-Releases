# BIM MCP Connect Privacy Policy

**Effective:** 2026-12-18 (previous version: 2026-11-28)
**Applies to:** BIM MCP Connect add-in for Autodesk Revit (formerly named RevitMCP)
**Contact:** lubimka.gmail@gmail.com

## Plain-language summary

- BIM MCP Connect runs entirely on your own computer. It does not have its own server, and it does not collect, store, or transmit your Revit model data.
- The only outside communication is (a) the AI assistant you connect it to (e.g. Claude or ChatGPT), which you control directly, (b) Autodesk sign-in and Autodesk's own entitlement check, used only to confirm you have an active BIM MCP Connect subscription, and (c) a small check for a newer version number against a public GitHub release feed.
- We do not run analytics, do not show ads, and do not sell or share data with anyone.

## 1. What BIM MCP Connect Is

BIM MCP Connect is an add-in for Autodesk Revit. It runs a small server on your own computer, reachable only from your own computer (`127.0.0.1` / localhost), which lets an AI assistant such as Claude read and edit a Revit model open on your machine at your direction.

There is no BIM MCP Connect-operated backend server. Every action - reading a wall's parameters, placing a family, editing a schedule - happens directly between your Revit session and your AI client, on your own machine.

## 2. What the Add-in Collects and How It Is Used

BIM MCP Connect has no server of its own, so nothing below is sent to us. The add-in handles these items, all on your own computer unless stated otherwise:

| Item | Where it is kept | What it is used for |
|---|---|---|
| **Autodesk sign-in token** (an OAuth refresh token) | `%LOCALAPPDATA%\RevitMCP\refresh_token.dat`, encrypted with Windows data protection so only your Windows account can read it | Renewing your Autodesk sign-in in the background, so the subscription check (Section 4) runs without asking you to sign in again |
| **Subscription data**: your Autodesk account ID and the last check result (active / not active, and when it was checked) | The account ID is sent only to Autodesk with each check. The result is kept in `%LOCALAPPDATA%\RevitMCP\entitlement_cache.dat`, encrypted the same way | Turning the add-in's tools on or off according to your BIM MCP Connect subscription |
| **Local log** (`%APPDATA%\Autodesk\Revit\Addins\RevitMCP.log`) | Your computer only | Troubleshooting: start-up events, which tools were called, the names of their parameters, whether they succeeded, and technical error details. It does not record parameter values, model data or script text. Versions before 1.1.3 did record tool inputs, so an existing log may still contain them; delete the file if you do not want to keep it. |
| **Connection secret** (`%LOCALAPPDATA%\RevitMCP\session-<port>.token`) | Your computer only; replaced each time Revit starts and deleted when it closes | Letting only programs run by your Windows account reach the add-in |
| **Instance list and settings** (`%LOCALAPPDATA%\RevitMCP\instances.json`, `policy.json`) | Your computer only | Telling several open Revit windows apart, and your own safety settings |

These files never leave your machine unless you choose to share them. The "Send logs" link in the MCP Status window opens a GitHub page in your browser with the end of the log pre-filled; nothing is sent until you review it and submit it there, and what you submit is public.

BIM MCP Connect does not:

- Transmit your Revit model, project files, or any element/parameter data to us or to any third party.
- Collect usage analytics, telemetry, or crash reports.
- Show advertising.
- Sell, rent, or share any data with third parties for marketing purposes.

## 3. Your AI Assistant (e.g. Claude or ChatGPT)

BIM MCP Connect relays tool calls between your Revit model and the AI client you've connected it to (such as Claude Desktop, Claude Code or ChatGPT Desktop). The conversation content and any data you choose to share with that assistant is governed by that provider's own privacy policy, not this one - for example [Anthropic's Privacy Policy](https://www.anthropic.com/legal/privacy) if you're using Claude, or [OpenAI's Privacy Policy](https://openai.com/policies/privacy-policy) if you're using ChatGPT.

BIM MCP Connect itself does not store, log, or forward your conversation content anywhere beyond the tool call already required to carry out the action you asked for, on your own machine.

We only support AI providers whose own published privacy policy commits to the same level of protection described in this policy - we do not connect BIM MCP Connect to any provider that sells conversation data or uses it to train models without consent.

## 4. Autodesk Sign-In & Subscription Verification

BIM MCP Connect is distributed as a paid subscription through the Autodesk App Store. To verify you have an active subscription, you sign in once with your own Autodesk account from the add-in's **MCP Status** window. This sign-in:

- Happens directly between your computer and Autodesk's own authentication servers in your web browser - BIM MCP Connect never sees or stores your Autodesk password.
- Is started only by you, from the MCP Status window.
- Is used solely to confirm your subscription is active, by checking your Autodesk account ID against Autodesk's own App Store entitlement records for this app.

To avoid asking you to sign in again every time, the add-in keeps the sign-in session (an Autodesk refresh token) on your own computer, encrypted with Windows' own data protection so that only your Windows user account can read it. While Revit is open, the add-in uses it to repeat the same subscription check with Autodesk in the background about once an hour, without opening a browser. The result (active / not active) is also kept on your computer; an "active" result is trusted for at most 12 hours if Autodesk cannot be reached. No model or usage data is included in these checks.

Autodesk's handling of your account and sign-in data is governed by [Autodesk's own Privacy Statement](https://www.autodesk.com/company/legal-notices-trademarks/privacy-statement), which provides at least the same protections described in this policy.

## 5. Checking for Updates

Each time Revit starts, BIM MCP Connect makes one unauthenticated, anonymous request to a public GitHub release feed ([`Lubimka-dev/Revit-MCP-Releases`](https://github.com/Lubimka-dev/Revit-MCP-Releases)) to see whether a newer version is available. This request contains no personal data, no account information, and no model or usage data - it is a plain, anonymous check of the latest published version number.

If a newer version exists, the add-in shows a notice in the MCP Status window. It does not download or install anything; new versions are obtained from the Autodesk App Store.

## 6. Data Retention & Your Choices

**What's retained, and for how long:** we don't retain anything on a BIM MCP Connect-operated server, because none exists. On your own computer: the encrypted sign-in session and the last subscription-check result (Section 4) stay until you revoke access or delete them (a rejected session is deleted automatically); the local log file and instance list (Section 2) stay until you delete them. Uninstalling the add-in removes the program files but not these data files.

**How to revoke access or delete data:**

- **Autodesk sign-in:** revoke the add-in's access at any time from your Autodesk Account security settings at [myaccount.autodesk.com](https://myaccount.autodesk.com).
- **Local files:** delete `%APPDATA%\Autodesk\Revit\Addins\RevitMCP.log` and the `%LOCALAPPDATA%\RevitMCP\` folder (it holds the encrypted sign-in session, the last check result and the instance list) yourself; uninstalling the add-in does not remove them. These internal file and folder names were kept from the add-in's former name, RevitMCP.
- **AI conversation data:** managed directly through your AI provider's own account and data controls, since BIM MCP Connect never stores that content itself.
- **Anything not covered above:** email us at [lubimka.gmail@gmail.com](mailto:lubimka.gmail@gmail.com) and we'll help directly.

## 7. International Data Transfers

We operate no server and receive none of this data ourselves. The services the add-in contacts may process data outside your country, including in the United States:

- **Autodesk** receives your sign-in and subscription-check requests (your Autodesk account ID and IP address).
- **GitHub** receives the version check (your IP address and the add-in's name).
- **Your AI provider** receives whatever your AI assistant reads from the model through the add-in. You choose the provider and what to ask.

Each handles that data, including any cross-border transfer, under its own privacy policy.

## 8. Children's Privacy

BIM MCP Connect is a professional tool for architecture, engineering, and construction workflows and is not directed at children. We do not knowingly collect data from children.

## 9. Changes to This Policy

If this policy changes, we'll update the effective date above and note the change in the product's release notes. Continued use of BIM MCP Connect after a change means you accept the updated policy.

Version 1.1.3: the add-in no longer downloads or installs updates, the local log no longer records tool inputs, Section 2 now lists everything the add-in collects (including the sign-in token and subscription data) and how it is used, and Section 7 covers international transfers.

2026-11-28: the add-in was renamed from RevitMCP to BIM MCP Connect, and Section 4 now describes how the sign-in session is kept and re-checked in the background (in place since version 1.1.0). No new data is collected.

## 10. Contact

Questions about this policy or how BIM MCP Connect handles data: **lubimka.gmail@gmail.com**

---

*BIM MCP Connect - an add-in connecting Autodesk Revit to AI assistants via the Model Context Protocol.*
