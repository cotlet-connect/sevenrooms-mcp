# SevenRooms API integration and MCP server: connect SevenRooms to ChatGPT, Claude and any AI agent

**SevenRooms API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your SevenRooms account.** SevenRooms has no official MCP server and no ChatGPT or Claude app; its own AI is Voice AI and AI notes inside the platform, and its API is for approved partners (checked 26 Nov 2026). Cotlet.dev connects your own signed-in SevenRooms account to any AI agent, so you ask in plain words and the AI helps you prepare tomorrow's book, block dates for holidays, find lapsed regulars and report covers and no shows.

## What you can ask

> Override Saturday December 20: close lunch, cap dinner at 60 covers and add a late seating at 9:30pm. Show me before saving.

> List tomorrow's reservations by time with party size, tags, allergies and notes, and flag VIPs and first timers.

> List guests tagged Regulars with no visit in 90 days with email, last visit and spend, in a sheet for my win-back email.

> Export the full guest list with visit history, notes, tags and marketing consent as a file and tell me which fields are missing.

> List no-shows and late cancellations from last month with party size, card on file and the fee charged. Do not charge anything.

## What owners, general managers and hosts of restaurants, bars and venue groups on SevenRooms ask their AI to do in SevenRooms

From owners, general managers and hosts of restaurants, bars and venue groups on SevenRooms' posts on Reddit, forums, review sites and the SevenRooms help center (checked 26 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Block dates and change shifts for a holiday | "Override Saturday December 20: close lunch, cap dinner at 60 covers and add a late seating at 9:30pm. Show me before saving." | When you ask |
| Tomorrow's book for the host | "List tomorrow's reservations by time with party size, tags, allergies and notes, and flag VIPs and first timers." | Daily |
| Regulars who have not been back | "List guests tagged Regulars with no visit in 90 days with email, last visit and spend, in a sheet for my win-back email." | Monthly |
| Export my guest list before I switch | "Export the full guest list with visit history, notes, tags and marketing consent as a file and tell me which fields are missing." | When you ask |
| No-shows and cancellation fees | "List no-shows and late cancellations from last month with party size, card on file and the fee charged. Do not charge anything." | When you ask |
| Weekly covers and revenue by shift | "Pull last week's covers, no-show rate and revenue per cover by shift and compare it to the week before." | Weekly |
| Win-back and birthday emails | "Show me which automated emails are on, how many guests each reached last month, and draft a win-back email for guests gone 120 days." | When you ask |
| Waitlist and walk-ins tonight | "How long is the waitlist now, who has waited longest, and which tables free up in the next 30 minutes?" | When you ask |
| Negative feedback to answer today | "List guest feedback from the last 3 days under 4 stars with the guest, the visit and the comment, newest first." | When you ask |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## SevenRooms API

SevenRooms has an API for reservations, availability, clients and orders, but it is not self-serve: documentation and credentials go to approved partners and venue groups through the partnerships form or the account manager (checked 26 Nov 2026). With Cotlet.dev you build your own SevenRooms API: show your AI agent a job once in your signed-in SevenRooms account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/sevenrooms

Endpoints you can build in a few minutes (none of them exists until you build it):

- `tomorrows-book`: Reservations for a day with tags, notes and allergies
- `lapsed-regulars`: Guests with a tag and no visit in a number of days
- `no-shows-month`: No-shows and late cancellations with the fee charged
- `shift-override`: Change the shifts for one date after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/tomorrows-book`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its SevenRooms tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"sevenrooms":{"command":"uvx","args":["sevenrooms-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t sevenrooms-mcp .
docker run -i --rm -e COTLET_API_KEY sevenrooms-mcp
```

Tools: `sevenrooms_guide`, `sevenrooms_status`, `sevenrooms_open`, `sevenrooms_read`, `sevenrooms_click`, `sevenrooms_type`, `sevenrooms_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install sevenrooms-mcp        # or run it once: uvx sevenrooms-mcp connect
sevenrooms-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 sevenrooms_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 sevenrooms_agent.py status    # is SevenRooms ready in your Cotlet.dev account
python3 sevenrooms_agent.py guide     # SevenRooms screens and sign-in link
python3 sevenrooms_agent.py read      # open SevenRooms, read the page, close the browser
python3 sevenrooms_agent.py tools     # list Cotlet.dev tools
python3 sevenrooms_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in SevenRooms

These are real jobs SevenRooms users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in SevenRooms account.

### Shifts and holidays

#### Can ChatGPT or Claude block dates and change shifts for a holiday in SevenRooms?

Yes. SevenRooms handles holidays with a date override on Shifts and Access Rules. With Cotlet, ChatGPT or Claude opens it in your signed-in account and sets it: close lunch, cap dinner covers or add a late seating. Nothing changes until you say yes.

Ask your agent: "Override Saturday December 20 in SevenRooms: close lunch, cap dinner at 60 covers and add a late seating at 9:30pm. Show me before saving."

### Tonight and tomorrow

#### Can ChatGPT or Claude prepare tomorrow's book for the host in SevenRooms?

Yes. With Cotlet, your agent reads tomorrow's reservations in your signed-in SevenRooms account and lists them by time with party size, tags, allergies and notes. It flags VIPs and first timers so the host sees them first.

Ask your agent: "List tomorrow's SevenRooms reservations by time with party size, tags, allergies and notes, and flag VIPs and first timers."

As an API endpoint: Yes. Save the list as an endpoint in Cotlet and call it every afternoon from n8n, Make or Zapier to send the host's sheet.

#### Can ChatGPT or Claude tell me about the waitlist and walk-ins tonight in SevenRooms?

Yes. With Cotlet, your agent reads the Waitlist in your signed-in SevenRooms account and tells you how long it is, who has waited longest and which tables free up in the next 30 minutes. It only reads.

Ask your agent: "How long is the SevenRooms waitlist now, who has waited longest, and which tables free up in the next 30 minutes?"

As an API endpoint: Yes. Save the waitlist read as an endpoint in Cotlet and call it from n8n, Make or a script during service.

### Guests and win-backs

#### Can ChatGPT or Claude find the regulars who have not been back in SevenRooms?

Yes. With Cotlet, your agent filters guests tagged Regulars in your signed-in SevenRooms CRM who have not visited in 90 days. It gives you email, last visit and spend as a CSV or a Google Sheet for your win-back email.

Ask your agent: "List SevenRooms guests tagged Regulars with no visit in 90 days with email, last visit and spend, in a sheet for my win-back email."

As an API endpoint: Yes. Save the lapsed-guest list as an endpoint in Cotlet and call it monthly from n8n, Make or Zapier to fill a Google Sheet.

#### Can ChatGPT or Claude handle win-back and birthday emails in SevenRooms?

Yes. SevenRooms Marketing Automation has 13 pre-built emails that run on their own. With Cotlet, an automation checks every day in the cloud which are on and how many guests each reached last month, then sends a win-back email to guests gone 120 days. Nothing is sent until you say yes to the rule once. After that it runs alone.

Ask your agent: "Show me which SevenRooms automated emails are on, how many guests each reached last month, and draft a win-back email for guests gone 120 days."

#### Can ChatGPT or Claude list the negative guest feedback I should answer today in SevenRooms?

Yes. With Cotlet, your agent reads guest feedback in your signed-in SevenRooms account and lists the last 3 days under 4 stars, newest first, with the guest, the visit and the comment. It only reads.

Ask your agent: "List SevenRooms guest feedback from the last 3 days under 4 stars with the guest, the visit and the comment, newest first."

As an API endpoint: Yes. Save the feedback list as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to post it to Slack.

### No-shows and reports

#### Can ChatGPT or Claude check no-shows and cancellation fees in SevenRooms?

Yes. With Cotlet, your agent reads last month's reservations in your signed-in SevenRooms account and lists no-shows and late cancellations with party size, card on file and the fee charged. It only reads and never charges a card.

Ask your agent: "List SevenRooms no-shows and late cancellations from last month with party size, card on file and the fee charged. Do not charge anything."

As an API endpoint: Yes. Save the list as an endpoint in Cotlet and call it on the first of each month from n8n, Make or a script.

#### Can ChatGPT or Claude pull weekly covers and revenue by shift from SevenRooms?

Yes. SevenRooms reports can be exported on demand or scheduled. With Cotlet, your agent reads last week's covers, no-show rate and revenue per cover by shift in your signed-in account and compares them with the week before.

Ask your agent: "Pull last week's SevenRooms covers, no-show rate and revenue per cover by shift and compare it to the week before."

As an API endpoint: Yes. Save the weekly table as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

### Exports and switching

#### Can ChatGPT or Claude export my guest list from SevenRooms before I switch?

Yes. With Cotlet, your agent goes through the guest profiles and reports in your signed-in SevenRooms account and saves visit history, notes, tags and marketing consent as files you keep. It tells you which fields it could not find.

Ask your agent: "Export the full SevenRooms guest list with visit history, notes, tags and marketing consent as a file and tell me which fields are missing."

## Questions from SevenRooms users

**Does SevenRooms have an API?**

SevenRooms has an API for reservations, availability, clients and orders, but it is not self-serve: documentation and credentials go to approved partners and venue groups through the partnerships form or the account manager (checked 26 Nov 2026). With Cotlet.dev you build your own SevenRooms API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/sevenrooms

**How do I connect SevenRooms to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to SevenRooms once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no SevenRooms API key.

**Is there a way to use Claude with SevenRooms?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own SevenRooms account.

**Is there a SevenRooms MCP server?**

SevenRooms has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own SevenRooms account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does SevenRooms have an official MCP server?**

No (checked 26 Nov 2026). SevenRooms has Voice AI and AI notes inside the platform. A community MCP server on GitHub needs a SevenRooms API key. Cotlet.dev works in your own SevenRooms panel in a cloud browser.

**Can I get a SevenRooms API key for my venue?**

Not by signing up. SevenRooms issues API documentation and credentials to approved partners and venue groups. Cotlet.dev works in your signed-in account and needs no key.

## Find it on

- [SevenRooms on Cotlet.dev](https://cotlet.dev/integrations/mcp/sevenrooms?utm_source=github&utm_medium=readme&utm_campaign=sevenrooms&utm_content=find)
- [PyPI package sevenrooms-mcp](https://pypi.org/project/sevenrooms-mcp/)
- [Odel](https://odel.app/modules/cotlet/sevenrooms)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/sevenrooms/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/sevenrooms?utm_source=github&utm_medium=readme&utm_campaign=sevenrooms

Start free: https://cotlet.dev/signup?app=sevenrooms&utm_source=github&utm_medium=readme&utm_campaign=sevenrooms
