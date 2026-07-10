# Connectors (the power tools)

Connectors let your AI reach outside its own window and act in real apps and
services. This is what takes it from "smart chat" to "operates at a high level."
You add them once through the Claude app's **Connectors** settings, then they
stay on.

## How to add most of them (the one-click method)

In the Claude app: **Settings -> Connectors -> Add custom connector -> paste the
URL -> Add -> Connect -> sign in with your account.** That is it. Do this for
each hosted connector below.

## The connectors you want

| Connector | What it does | How to add | You need |
|---|---|---|---|
| **GitHub** | Your home base. Saves and backs up all your work. | Connectors UI (search GitHub) or `gh` CLI | Free GitHub account |
| **Google** | Read your Gmail, Calendar, and Drive. Draft emails for your approval. | Connectors UI (Google) | Your Google account |
| **Supabase** | A real database and logins for any app you build. Turns prototypes into real products. | Connectors UI, URL: `https://mcp.supabase.com/mcp` | Free Supabase account (supabase.com) |
| **Higgsfield** | AI video and animation. Real moving content. | Connectors UI, URL: `https://mcp.higgsfield.ai/mcp` | Higgsfield account + credits |
| **Firecrawl** | Web research and scraping. Real live data for leads and audits. | Needs an API key (see below) | Free key from firecrawl.dev |
| **Claude Design** | Design polished pages and app screens, then hand them to Claude Code to build. | Already on your Claude plan, nothing to install | Claude Pro/Max |

## Firecrawl (the one that uses a key, not one-click)

1. Sign up free at firecrawl.dev and copy your API key (starts with `fc-`).
2. Ask your AI: "add Firecrawl as a connector, here is my key: fc-..." and it will
   wire it into your Claude Code config for you. Your key stays on your machine.

## Order to add them

1. **GitHub** first (your home base).
2. **Google** (email and calendar).
3. **Supabase** (real backends).
4. **Firecrawl** (research).
5. **Higgsfield** (video) when you need it.
6. **Claude Design** is already there, just start using it.

## The rule for all of them

Even when connected, your AI **drafts and prepares, then waits for your yes**
before it sends an email, spends money, or publishes anything. You always have
the final say.
