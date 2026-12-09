# AI Spirit

AI Spirit is an assistant that runs on your own Windows PC.
Your notes, documents and mail stay in a local data vault on your computer, not with us.
For each task you choose the AI that thinks: one on your PC, or an online AI such as Claude, Gemini or ChatGPT.
An online AI only gets your question and the passage it needs, with bank details, email and phone numbers masked first.

**Free beta, no expiry, no key needed · Windows 10/11 · Android app in closed testing · Download: https://get-ai-spirit.com**

---

## What Spirit does on your PC

- **Finds your documents.** Invoices, contracts, deadlines, amounts. Spirit answers and opens the file.
- **Reads and searches your mail** (Gmail, GMX, Web.de, iCloud), writes replies as drafts, and sends only after you say "Yes, send".
- **Operates your PC.** It opens programs and websites, sorts files and fills in forms. Sending, paying, signing in, final deletion and restarting the PC need your "Yes".
- **Works from your phone.** The Android app talks to Spirit on your PC (the PC has to be switched on). It is in closed testing on Google Play. There is no iPhone app and no Mac version.

## Why developers might like it

- **A real, connected test bed.** Spirit is wired to a local vault, files, mail and a paired phone. If you build agents or MCP servers, you can test them against a working assistant instead of a toy demo.
- **MCP both ways.** The Spirit app runs its own MCP server on your PC. Claude Desktop or your own agent can search the vault, read files, write drafts and, with a confirmation step for risky actions, operate the PC.
- **A web connector for Claude, ChatGPT and Gemini.** It gives a cloud AI five tools (see below). It cannot read mail or control your PC.
- **Local by design.** The vault lives on your disk. No account with us, no tracking, no ads.

## Try it without installing anything

1. In Claude, open Settings, Connectors, Add custom connector.
2. Paste `https://relay.get-ai-spirit.com/mcp`.
3. On the next page enter the code `SPIRITDEMO`.

You only see made-up sample notes. Anything Claude saves is kept for one hour. A step-by-step page is at https://get-ai-spirit.com/with-claude/.

## The web connector

The connector (Claude, ChatGPT, Gemini) offers exactly five tools:

| Tool | What it does |
|---|---|
| status | shows whether Spirit is reachable |
| search | searches your notes |
| read | reads a note |
| knowledge map | shows connections between your notes |
| save draft | saves a draft as a new file (nothing is overwritten) |

Through the connector nothing is deleted, no money is spent, no program is opened, no mail is read and your PC is not controlled. Mail and PC control exist only inside the Spirit app on your PC and in the Claude program on that PC, with your confirmation.

Registry name: `com.get-ai-spirit/spirit` (MCP Registry). The connector config files live in a separate repository: https://github.com/facesaft-sudo/ai-spirit

## Your data

Your notes stay on your PC. Connector traffic runs over HTTPS through our relay (`relay.get-ai-spirit.com`). It is not end-to-end encrypted: the relay passes the traffic on and stores nothing. Your PC must be switched on, otherwise the AI cannot reach Spirit.

## Quick start

1. Download the Windows installer from **https://get-ai-spirit.com** and double-click it.
   Windows may show "Windows protected your PC" (SmartScreen). Click **More info** and check that the publisher is "710 Seven Ten Co., Ltd.". Only then click **Run anyway**. If the publisher is different, do not run the file.
2. Open AI Spirit. It sets itself up and asks one thing on first start: which AI should think (free with Google, your Claude subscription, or an AI on your PC). You can switch any time.
3. Optional: install the Android app and scan the QR code shown on your PC.

## Write rules with us

Spirit follows a local **rulebook**. It decides, for example, which knowledge may be shared at which level (everything / friend / acquaintance / work), how Spirit answers, and how notes get sorted. We would like outside developers to write **rule packs**:

- **Sharing rules**: which kind of knowledge may be shared at which level
- **Behaviour rules**: tone, how many questions to ask, what never to say
- **Sorting rules**: where notes, receipts or documents belong

A rule pack is a small folder with a `pack.json` and a short `README.md`. See:

- [`rule-packs/_format.md`](rule-packs/_format.md): the proposed format
- [`rule-packs/basic-sharing/`](rule-packs/basic-sharing/): example sharing pack
- [`rule-packs/polite-tone/`](rule-packs/polite-tone/): example behaviour pack
- [`rule-packs/no-device-names/`](rule-packs/no-device-names/): example behaviour pack
- [`CONTRIBUTING.md`](CONTRIBUTING.md): how to submit a pack

We review every pack for privacy, quality and simplicity before it ships. Contributors are credited in the changelog and inside the app.

## Work with us

We are a young team and welcome independent developers, whether you write a few rule packs, test your MCP server against Spirit, or want to work with us more closely. Email **support@get-ai-spirit.com** with a short note and a link to something you built. See [`TEAM.md`](TEAM.md).

## Honest limits

- **Beta.** Expect rough edges.
- **Windows only.** There is no Mac or iPhone version. The Android app is in closed testing and needs your Windows PC switched on.
- **The web connector is small on purpose.** Five tools, no mail, no PC control.
- **Developer mode for loading rule packs is not available yet.** You can write and submit packs, but not load them yourself.
- **The rule-pack format is a proposal.** It may change based on your feedback.
- **Online AIs.** Spirit also works with an AI on your PC alone; some online providers may bill you separately.

## Security

Please report vulnerabilities privately to **support@get-ai-spirit.com**, not as public issues. See [`SECURITY.md`](SECURITY.md).

## License and trademarks

The rule packs and documentation in this repository are released under the [MIT License](LICENSE).
The AI Spirit software itself is proprietary and is not part of this repository. "AI Spirit" and the AI Spirit logo are trademarks of 710 Seven Ten Co., Ltd. and are not licensed under the MIT License.

Maintained by 710 Seven Ten Co., Ltd. (Thailand) · [get-ai-spirit.com](https://get-ai-spirit.com)
