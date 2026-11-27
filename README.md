# AdPortal: case study

A client dashboard for an agency in Dhaka that runs Meta and TikTok ad accounts for local brands.

Clients top up a wallet in taka, watch their ad accounts and spending in dollars, send requests and chat with the team. The agency gets an admin panel to run it all.

> This is a real client project, so the code stays private. This page shows what was built. All names and numbers in the screenshots are demo data.

![Overview dashboard](screens/advertising-overview-desktop.png)

## The goal

Give every client one place to see their money, ad accounts and requests, and give the agency one place to run all of it.

## What I built

- **Home and overview:** spend, credit left, active accounts and anything that needs attention, all on one screen.
- **All / Meta / TikTok switch:** one tap filters every number, chart and list.
- **Wallet and top-ups:** clients pay in taka at the agency's rate and see the dollars land in each ad account.
- **Requests:** new ad accounts, name changes and Business Manager access, each with a clear status.
- **Support:** live chat, tickets and a help centre.
- **Team:** invite teammates with seats and roles.
- **Admin panel:** the agency approves top-ups, manages clients and controls admin levels.
- White and dark themes, works on phones.

| Funding history | Campaigns | Admin levels |
|---|---|---|
| ![Funding](screens/advertising-funding-desktop.png) | ![Campaigns](screens/advertising-campaigns-desktop.png) | ![Admins](screens/admins-page-levels.jpg) |

## Built with

Next.js 15 · React 19 · TypeScript · Tailwind CSS 4 · Supabase (login, database, row-level security so each client sees only their own data) · Recharts · hosted on Cloudflare

---

Designed and built by [Mahfuz Tawhid](https://mahfuz-tawhid.netlify.app). Want something like this for your business? [Get in touch on LinkedIn](https://www.linkedin.com/in/mahfuz-tawhid-4633b132a/).
