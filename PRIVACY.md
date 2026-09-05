# RevitMCP Privacy Policy

**Effective:** 2026-09-05
**Applies to:** RevitMCP Revit add-in
**Contact:** lubimka.gmail@gmail.com

## Plain-language summary

- RevitMCP runs entirely on your own computer. It does not have its own server, and it does not collect, store, or transmit your Revit model data.
- The only outside communication is (a) the AI assistant you connect it to (e.g. Claude), which you control directly, (b) an optional Autodesk sign-in used only to confirm you have an active RevitMCP subscription, and (c) a small update check against a public GitHub release feed.
- We do not run analytics, do not show ads, and do not sell or share data with anyone.

## 1. What RevitMCP Is

RevitMCP is an add-in for Autodesk Revit. It runs a small server on your own computer, reachable only from your own computer (`127.0.0.1` / localhost), which lets an AI assistant such as Claude read and edit a Revit model open on your machine at your direction.

There is no RevitMCP-operated backend server. Every action - reading a wall's parameters, placing a family, editing a schedule - happens directly between your Revit session and your AI client, on your own machine.

## 2. Data We Do Not Collect

RevitMCP does not:

- Transmit your Revit model, project files, or any element/parameter data to us or to any third party.
- Collect usage analytics, telemetry, or crash reports.
- Show advertising.
- Sell, rent, or share any data with third parties for marketing purposes.

A local log file and a local list of running RevitMCP instances are written to your own computer for diagnostic purposes (troubleshooting which Revit session is connected to which port). These files never leave your machine unless you choose to share them yourself, for example when asking for support.

## 3. Your AI Assistant (e.g. Claude)

RevitMCP relays tool calls between your Revit model and the AI client you've connected it to (such as Claude Desktop or Claude Code). The conversation content and any data you choose to share with that assistant is governed by that provider's own privacy policy, not this one - see [Anthropic's Privacy Policy](https://www.anthropic.com/legal/privacy) if you're using Claude.

RevitMCP itself does not store, log, or forward your conversation content anywhere beyond the tool call already required to carry out the action you asked for, on your own machine.

We only support AI providers whose own published privacy policy commits to the same level of protection described in this policy - we do not connect RevitMCP to any provider that sells conversation data or uses it to train models without consent.

## 4. Autodesk Sign-In & Subscription Verification

RevitMCP is distributed as a paid subscription. To verify you have an active subscription, RevitMCP may ask you to sign in with your own Autodesk account. This sign-in:

- Happens directly between your computer and Autodesk's own authentication servers - RevitMCP never sees or stores your Autodesk password.
- Only runs when you explicitly start it (it is never triggered silently in the background).
- Is used solely to confirm your subscription is active, by checking your Autodesk account ID against Autodesk's entitlement records for RevitMCP.

The result of that check (entitled / not entitled) is cached on your own computer for up to 30 minutes so you aren't asked to sign in repeatedly. No model or usage data is included in this check.

Autodesk's handling of your account and sign-in data during this check is governed by [Autodesk's own Privacy Statement](https://www.autodesk.com/company/legal-notices-trademarks/privacy-statement), which provides at least the same protections described in this policy.

## 5. Checking for Updates

Each time Revit starts, RevitMCP makes one unauthenticated, anonymous request to a public GitHub release feed ([`Lubimka-dev/Revit-MCP-Releases`](https://github.com/Lubimka-dev/Revit-MCP-Releases)) to see whether a newer version is available. This request contains no personal data, no account information, and no model or usage data - it is a plain, anonymous check of the latest published version number.

If a newer version is found, the installer is downloaded to a temporary folder on your own computer and installed automatically the next time you close Revit. Nothing is installed without a newer version actually being available, and the update check never blocks or delays Revit's startup.

## 6. Data Retention & Your Choices

**What's retained, and for how long:** we don't retain anything on a RevitMCP-operated server, because none exists. On your own computer: the cached sign-in check (Section 4) expires automatically after 30 minutes; the local log file and instance list (Section 2) persist only until you delete them or uninstall RevitMCP; a downloaded update installer (Section 5) is removed once it finishes installing.

**How to revoke access or delete data:**

- **Autodesk sign-in:** revoke RevitMCP's access at any time from your Autodesk Account security settings at [myaccount.autodesk.com](https://myaccount.autodesk.com).
- **Local files:** delete `%APPDATA%\Autodesk\Revit\Addins\RevitMCP.log` and the `%LOCALAPPDATA%\RevitMCP\` folder yourself, or simply uninstall the add-in to remove them entirely.
- **AI conversation data:** managed directly through your AI provider's own account and data controls, since RevitMCP never stores that content itself.
- **Anything not covered above:** email us at [lubimka.gmail@gmail.com](mailto:lubimka.gmail@gmail.com) and we'll help directly.

## 7. Children's Privacy

RevitMCP is a professional tool for architecture, engineering, and construction workflows and is not directed at children. We do not knowingly collect data from children.

## 8. Changes to This Policy

If this policy changes, we'll update the effective date above and note the change in the product's release notes. Continued use of RevitMCP after a change means you accept the updated policy.

## 9. Contact

Questions about this policy or how RevitMCP handles data: **lubimka.gmail@gmail.com**

---

*RevitMCP - a Revit add-in connecting Autodesk Revit to AI assistants via the Model Context Protocol.*
