# Josh Idell

**Builder at Idell Construction · Greeneville, Tennessee**

I build houses for a living, and I build and run the software my business runs on. Apps, websites, self-hosted servers, and a team of more than 40 Grok Bot agents keep a residential construction company's office work moving.

---

## Apps & tools built

- **Idell Hub**: my web app for job records, cost codes, chart of accounts, daily logs, and a Drawings viewer that labels plan pages by sheet name.
- **Hub Projects MCP connector:** read-only job numbers, cost codes and accounts for my agents. A team version serves a project manager's own bot.
- **Lowe's bill converter:** converts Lowe's bills and pulls job names from the Hub connector.
- **Payroll import converter:** turns the week's timesheet into a ProContractor import file.
- **UPS monitoring dashboard:** a phone-friendly status dashboard with its own login, plus a watcher that alerts my phone during power outages.
- **Custom MCP bridges:** CourtListener for case law and TaxCite for the tax code and regulations.
- **Wall-display kiosk:** a dashboard screen with a now-playing bar and a Grok voice transcript overlay.

## Open source and contributions

- **[sage50-gl-viewer](https://github.com/joshidell/sage50-gl-viewer):** a read-only viewer for old Sage 50 Quantum books, built after switching accounting software left about 15 years of data unreadable.
- **[homekit-mdns-relay](https://github.com/joshidell/homekit-mdns-relay):** a small relay that lets iPhones find HomeKit accessories running inside a Docker container, like Home Assistant's HomeKit Bridge, without host networking.
- **[firefox-trackpad-overlay](https://github.com/joshidell/firefox-trackpad-overlay):** a phone trackpad overlay for the Firefox-in-Docker web page, so an iPhone can drive a remote Firefox like a laptop.
- **[private-crawl4ai-mcp](https://github.com/joshidell/private-crawl4ai-mcp):** an MCP server for a self-hosted Crawl4AI scraper behind its own VPN. On the Node.js releases page, raw HTML was 110,052 tokens and markdown was 3,082, 97% fewer. A reply on X suggested that benchmark, and the [fix making plain markdown the default](https://github.com/joshidell/private-crawl4ai-mcp/commit/14ee495798af25ed9f118b347d8b7c0a8bee18ec) was merged the same evening.
- **SlowBooks Pro, upstream:** a merged fix that lets report windows scroll to the last row ([PR #1338](https://github.com/VonHoltenCodes/SlowBooks-Pro-2026/pull/1338)), and an open PR for a Profit & Loss with a column per week ([PR #1342](https://github.com/VonHoltenCodes/SlowBooks-Pro-2026/pull/1342)).

## Websites maintained

- **[idellconstruction.com](https://idellconstruction.com):** the company site on WordPress, with a staging copy for review and a contact form that feeds HubSpot.
- **[idellcounseling.com](https://idellcounseling.com):** the Squarespace site I build and maintain for Idell Counseling.

## SEO & AEO

- **Content pipeline:** my SEO & AEO agent turns keyword and Search Console research into writer briefs built for AI answers, with question-style headings and short direct answers. My writing agent turns those into WordPress drafts for review.
- **Real output:** new service pages, a batch of blog drafts, a question-and-answer company facts page, and a set of custom-home pages staged for review.
- **Listings cleanup:** set up Bing Places and Bing Webmaster Tools with the sitemap, confirmed IndexNow, and corrected business details across directories like BuildZoom and MapQuest.
- **Social:** an @IdellBuilds account on X with a weekly approve-then-schedule posting flow through Buffer.
- **Tools:** Search Console, Google Analytics, Google Ads, Semrush and Buffer, plus agent skills for search reports, page audits, keyword research and AI question maps.

## Hosting & infrastructure

- My apps are self-hosted in containers on my own TrueNAS servers, one at the office and one at home.
- A private Tailscale network links my servers, desktops, Mac and the agents' computer.
- Apps are published to the outside world behind sign-in, and only where needed.
- A self-hosted Crawl4AI scraper runs behind its own VPN, so agents can read public web pages.
- A Grok CLI server on my Mac handles long research and coding jobs.
- Idell Counseling's books are moving to a self-hosted SlowBooks Pro.

## AI agent system

One **Master Agent** takes my requests the way an office manager would and routes each job to a specialist with one role and clear limits. The specialists cover:

- email
- shopping and returns
- timesheets and payroll
- estimates
- ProContractor through Azure Virtual Desktop
- HubSpot leads
- shipment tracking
- SEO and blogging
- the Hub
- the servers
- 3D printing
- family history
- land scouting
- research

A weekly delegation check flags work that went to the wrong bot.

## Selected results

- **Weekly payroll:** the timesheet agent checks for missing hours, builds the ProContractor import, and hands me a summary to approve.
- **Lead intake:** website forms and transcribed voicemails become HubSpot contacts and deals without retyping.
- **Amazon receipts:** agents pull the receipt PDF and send it to accounts receivable for job coding.
- **Printing:** "print the plan set to the office printer" lands on the right printer.
- **QuickBooks Online to SlowBooks Pro:** an agent is moving Idell Counseling's books section by section. It exports attachments and bank rules and brings me only the decisions that need my OK.

## Guardrails

No agent sends a message, publishes, spends money, or changes an account without my OK on the exact action. Secrets stay in a vault or locked files, never in chat. When an agent isn't sure, it stops and asks.

---

Contact: josh@idellconstruction.com
