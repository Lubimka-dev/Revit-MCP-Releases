# BIM MCP Connect Privacy Policy

**Effective:** 2026-11-28 (previous version: 2026-09-05)
**Applies to:** BIM MCP Connect add-in for Autodesk Revit (formerly named RevitMCP)
**Contact:** lubimka.gmail@gmail.com

## Plain-language summary

- BIM MCP Connect runs entirely on your own computer. It does not have its own server, and it does not collect, store, or transmit your Revit model data.
- The only outside communication is (a) the AI assistant you connect it to (e.g. Claude or ChatGPT), which you control directly, (b) Autodesk sign-in and Autodesk's own entitlement check, used only to confirm you have an active BIM MCP Connect subscription, and (c) a small update check against a public GitHub release feed.
- We do not run analytics, do not show ads, and do not sell or share data with anyone.

## 1. What BIM MCP Connect Is

BIM MCP Connect is an add-in for Autodesk Revit. It runs a small server on your own computer, reachable only from your own computer (`127.0.0.1` / localhost), which lets an AI assistant such as Claude read and edit a Revit model open on your machine at your direction.

There is no BIM MCP Connect-operated backend server. Every action - reading a wall's parameters, placing a family, editing a schedule - happens directly between your Revit session and your AI client, on your own machine.

## 2. Data We Do Not Collect

BIM MCP Connect does not:

- Transmit your Revit model, project files, or any element/parameter data to us or to any third party.
- Collect usage analytics, telemetry, or crash reports.
- Show advertising.
- Sell, rent, or share any data with third parties for marketing purposes.

A local log file and a local list of running instances are written to your own computer for diagnostic purposes (troubleshooting which Revit session is connected to which port). These files never leave your machine unless you choose to share them yourself, for example when asking for support.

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

If a newer version is found, the installer is downloaded to a temporary folder on your own computer and installed automatically the next time you close Revit. Nothing is installed without a newer version actually being available, and the update check never blocks or delays Revit's startup.

## 6. Data Retention & Your Choices

**What's retained, and for how long:** we don't retain anything on a BIM MCP Connect-operated server, because none exists. On your own computer: the encrypted sign-in session and the last subscription-check result (Section 4) stay until you sign out of Autodesk, revoke access, delete them or uninstall the add-in; the local log file and instance list (Section 2) persist only until you delete them or uninstall the add-in; a downloaded update installer (Section 5) is removed once it finishes installing.

**How to revoke access or delete data:**

- **Autodesk sign-in:** revoke the add-in's access at any time from your Autodesk Account security settings at [myaccount.autodesk.com](https://myaccount.autodesk.com).
- **Local files:** delete `%APPDATA%\Autodesk\Revit\Addins\RevitMCP.log` and the `%LOCALAPPDATA%\RevitMCP\` folder (it holds the encrypted sign-in session, the last check result and the instance list) yourself, or simply uninstall the add-in. These internal file and folder names were kept from the add-in's former name, RevitMCP.
- **AI conversation data:** managed directly through your AI provider's own account and data controls, since BIM MCP Connect never stores that content itself.
- **Anything not covered above:** email us at [lubimka.gmail@gmail.com](mailto:lubimka.gmail@gmail.com) and we'll help directly.

## 7. Children's Privacy

BIM MCP Connect is a professional tool for architecture, engineering, and construction workflows and is not directed at children. We do not knowingly collect data from children.

## 8. Changes to This Policy

If this policy changes, we'll update the effective date above and note the change in the product's release notes. Continued use of BIM MCP Connect after a change means you accept the updated policy.

2026-11-28: the add-in was renamed from RevitMCP to BIM MCP Connect, and Section 4 now describes how the sign-in session is kept and re-checked in the background (in place since version 1.1.0). No new data is collected.

## 9. Contact

Questions about this policy or how BIM MCP Connect handles data: **lubimka.gmail@gmail.com**

---

*BIM MCP Connect - an add-in connecting Autodesk Revit to AI assistants via the Model Context Protocol.*
