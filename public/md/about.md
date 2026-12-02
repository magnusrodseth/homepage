# About

Who I am, what I work on, and what I write about.

## Who I am

I'm Magnus Rødseth, a developer in Oslo. I work as AI Tech Lead at [Pureservice](https://www.pureservice.com/), which makes service management software for Nordic organisations, many of them in the public sector. I lead the technical direction for AI and work to get AI features to customers, tested and measured.

Before that, I was a [Capra Consulting](https://capraconsulting.no/) consultant building **Hei, huset!** for [Gjensidige](https://www.gjensidige.no/), a conversational AI assistant that lets homeowners talk to their house. Most of my day was agent orchestration in Python (LangGraph, LangChain, Azure OpenAI), streaming document extraction with RAG on PostgreSQL and pgvector, and the frontend that sat on top of it in React and TypeScript. The other half was dragging the team's way of working toward agents that can be trusted with real work: living `AGENTS.md` docs, domain-specific skills, and an agent-agnostic MCP setup.

I hold a Master's degree in Computer Science from the [Norwegian University of Science and Technology](https://www.ntnu.edu/), specialising in Software Systems. I'm an Anthropic Claude Certified Architect and a Board Member at [Junior Consulting](https://www.juniorconsulting.no/), where I was previously Partner and Head of Technology.

## What I build on the side

I build and sell [Eden Stack](https://eden-stack.com), a production-ready monorepo for AI-native SaaS. Smaller things end up on [GitHub](https://github.com/magnusrodseth): most recently `sparebank1-cli`, a Rust CLI that gives an AI agent read access to my own bank data, which an agent wrote almost end to end while I was at work.

A [full list of projects and work history](https://www.magnusrodseth.com/projects) lives on this site, and the [tools I actually use every day](https://www.magnusrodseth.com/daily-drivers) are listed too, kept honest rather than aspirational.

## What I write about

I write about agentic software development, mostly in Norwegian: how to prepare a repository for agents that run unattended, spec-driven development, context engineering, the Model Context Protocol, ReAct and planning loops, multi-agent orchestration, evaluating systems that are not deterministic, prompt injection and agent security, what the EU AI Act actually asks of developers, and where the token economics land.

Posts are experience reports, not documentation. They are dated and I do not revise them as models change, so read the date before you trust a benchmark or a price in one. Several first ran at [Capra Consulting](https://capraconsulting.no/vare-historier) or [Kode24](https://www.kode24.no/); those say so at the top and link back to the original.

Everything is at [/blog](https://www.magnusrodseth.com/blog), and there is a [feed](https://www.magnusrodseth.com/feed.xml) if you would rather not check back.

## For agents

This site publishes a machine-readable copy of itself. Start at [llms.txt](https://www.magnusrodseth.com/llms.txt) for an index, or append `Accept: text/markdown` to any page URL to get that page as Markdown. [openapi.json](https://www.magnusrodseth.com/openapi.json) describes every endpoint; the blog is available as JSON at `/api/v1/posts`. No key and no rate limit.
