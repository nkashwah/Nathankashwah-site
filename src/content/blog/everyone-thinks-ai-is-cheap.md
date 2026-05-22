---
title: 'Everyone thinks AI is cheap. The bill says otherwise.'
description: 'Per-token prices have stayed flat for two years and the headlines keep saying AI is getting cheaper. So why does my API bill keep growing? Notes on what an AI app actually costs to run in 2026, what worked when I tried to bring those costs down, and where I think the economics are heading.'
pubDate: 'May 21 2026'
heroImage: ''
---

Story as old as generative AI itself.

There I was, burning through a long stretch of late nights, trying to get my code to produce the AI agent I actually needed. Professional, knowledgeable, capable of reading a user's tells and steering a conversation the way a real therapist would. Eventually it worked. Chi came to life. The agent our test users liked so much that they chatted, and chatted, and chatted with it until it stopped responding, because my API balance had run out faster than I'd planned for.

That was the moment I realized: making it work is one problem. Keeping it from bankrupting you is a completely different problem.

The pitch around AI in 2026 is that inference is cheap. Per-token prices have stayed flat for almost two years. A single chat exchange costs under two cents. New providers undercut each other constantly. Every headline says costs are falling.

The bill says otherwise.

Not because the per-request price is wrong (it isn't). It's because the math of running a real AI app stops being about per-request prices the moment you have actual users. Their usage isn't uniform. A small fraction of them generate most of the cost. Your inference bill scales with that distribution, not with your subscription price. And by the time the bill makes that obvious, you've built around assumptions that don't hold.

This post is the honest math.

## What a single request actually costs

A typical chat exchange in an AI app, where a user types something and the model responds with a few sentences, costs less than two cents in 2026. Use that as the anchor.

Specifically, a request to Claude Sonnet 4.6 (the workhorse model for most production apps) with maybe 2,000 input tokens and 500 output tokens works out to:

- **Input:** 2,000 tokens × ($3.00 / 1M) = $0.006
- **Output:** 500 tokens × ($15.00 / 1M) = $0.0075
- **Total: $0.0135 per request**

At that price you can run thousands of requests a day before the bill is noticeable. This is the number the headlines are pointing at when they say AI is cheap. They're not wrong.

Notice one thing, though: output costs *five times more per token than input*. This asymmetry is the single most important fact about LLM pricing in 2026, and it shapes nearly every cost-optimization decision downstream. The same pattern holds across providers. GPT-5.4 at $2.50/$15.00. Claude Opus 4.7 at $5.00/$25.00. Output is where the money goes per token. But the *number* of input tokens, as you'll see in a second, is where the surprises come from.

The surprise, when I started looking at Chi's actual bill, wasn't the per-token cost. It was how the input side scaled.

A welcome message, the kind of greeting Chi sends when a new user opens the app, was cheap. Under a cent. I eventually got it down to about a third of that with some prompt restructuring. Easy.

But the kind of turn Chi was actually *for*, the one where a user is mid-conversation and the agent has to connect a current feeling back to an anxiety the user described four days ago, looked nothing like a welcome message. Pulling in the relevant prior context, the user's history, the therapeutic framework being applied. That single reply might feed the API call 8,000 input tokens. The output is still small, maybe 500 tokens. But the cost per reply jumps from a fraction of a cent to about three.

A real session, an hour-long conversation where the user is actually getting somewhere, can easily run twenty to thirty turns of that depth. The bill for one session: over a dollar. Just for inference. Before infrastructure, before subscription processing, before any margin.

This is the gap the headlines miss. "AI is cheap" is true for a chat exchange in isolation. It's not true for the kind of conversation people actually have with a serious AI product. The cost isn't in the average request. It's in the requests that matter.

## The math gets ugly when users get engaged

Now scale that single conversation up.

Imagine an app charging $10/month with 1,000 active users. Most use it casually. Maybe 80 turns of real conversation per month on average, at ~$2 of inference cost per user. Margin: $8 per user. Healthy. Investors love this math.

Except your average user is fiction. Real users follow power laws. In Chi, the top 5% were doing one-to-two-hour sessions, daily. Fat tail of the bell curve, and the tail was where the bill lived. A user doing 90-minute sessions every day isn't doing 80 turns per month. They're closer to 2,000. At three cents a turn, that's $60 of inference cost against a $10 subscription. Every one of them loses you $50 a month.

Across a thousand users, fifty power users at that rate is $2,500 in monthly losses, hidden by 950 break-even users on the rest of the curve. Aggregate margin looks fine. Per-user economics look fine on average. The economics on your most engaged users, the ones most likely to evangelize your product and least likely to churn, are negative.

This is the trap. The users you most want are the users it costs you the most to serve.

## The five cost levers that actually work

Once you understand the shape of the problem, you can start working on it. There are roughly five levers, in rough order of impact for a typical consumer AI app.

**1. Prompt caching.** Most LLM applications send the same system prompt and instructions with every request. Caching lets you pay 90% less for the cached portion on subsequent calls. If your system prompt is 1,500 tokens of the 2,000-token input, and it's reused across most requests, caching alone can cut your input costs by ~70%.

This worked well in Chi, especially for the high-context turns we just talked about, the ones already pushing well past 8,000 input tokens. Where caching applied cleanly, the savings were substantial.

The catch is that it doesn't apply cleanly everywhere. Functions that pull in new context mid-conversation, or trigger a re-evaluation of an earlier topic, break the cache assumption. The prefix isn't stable, so the cache doesn't hit. You end up paying full price on the requests you most wanted to discount.

The other catch is traffic shape. Cache TTLs are typically about five minutes. If you don't have enough concurrent users to keep the cache warm, every request becomes a cache *write* instead of a cache *read*, and cache writes are charged at a premium. For an app at small scale, this can actually make your bill worse before it makes it better. Caching works well at volume. At sub-100-concurrent-user scale, it's worth measuring carefully before assuming it's a win.

**2. Model selection.** Not every request needs the smartest model in your portfolio. Classification, routing, simple extraction. These are jobs for Haiku 4.5 at $1.00/$5.00, or even cheaper models like GPT-5.4 Nano at $0.20/$1.25.

The right architecture for most apps in 2026 looks like this: a cheap small model that routes and classifies, a smart model that handles the actual hard requests. Done right, you might handle 60-70% of requests on the cheap tier at a fifth of the cost. The catch is that routing logic itself requires testing. Get it wrong and your smart-model fallback rate goes up, eating your savings.

**3. Output discipline.** Since output is 4-5x more expensive than input, controlling how much the model says is a direct cost lever. Specific techniques:

- Structured outputs (JSON schemas) force the model to produce only what you need.
- Explicit max_tokens limits prevent runaway responses.
- System prompts that demand brevity actually work, especially with reasoning models that otherwise narrate.
- Don't ask for explanations you're going to discard.

In one optimization pass on Chi, tightening the output schema cut output token usage by about 30%.

**4. Semantic caching.** Different from prompt caching. The idea: if user A asks "what's the weather like in Boston" and user B asks "tell me about Boston weather today," those produce nearly identical responses. Embed both queries, find that they're semantically close, return the cached answer. Saves a full request.

Works well for retrieval-shaped queries, terribly for personal or conversational ones. If you're building a chatbot with memory (which most consumer AI products are) semantic caching across users isn't usable. If you're answering FAQs, it's free money.

**5. On-device or self-hosted inference for some workloads.** This is the lever that gets the most attention in 2026 and the one most teams should be considering seriously. Running smaller models on the user's device, or on your own GPUs for backend tasks, moves the cost from "per request" to "fixed."

For consumer apps on iOS specifically, Apple's Foundation Models framework lets you run on-device inference at zero marginal cost. The model quality is worse than cloud frontier models, but for many use cases (classification, summarization, draft generation) it's already good enough. The question is whether the engineering complexity of running hybrid local/cloud routing is worth the savings.

For most apps, eventually yes. The economics push everyone in this direction. The only question is timing.

---

No single lever moves the needle enough on its own. The teams that get this right combine three or four of them, accept the engineering complexity, and let the savings compound. You'd be surprised what a small model can do for the parts of your stack the user never sees directly. Haiku is genuinely good for routing, classification, and intermediate steps. Pair that with tight output limits on the customer-facing model, and the bill changes shape.

I got lucky here. A good therapist listens more than they talk. Chi's output token usage was naturally on the low end because the product *should* generate short, considered replies, not pages of monologue. I'm not sure the math works as cleanly for an app where the model has to do most of the talking.

## What this means for pricing

These cost dynamics shape product decisions whether founders want them to or not.

Flat-rate subscriptions only work if your costs are bounded. Without active controls (request limits, model downgrades for heavy users, output constraints) you're running uncapped financial risk on every power user. Some teams handle this by silently throttling. Most pretend it's not happening. Usage-based pricing is honest but harder to sell; consumers hate metered bills.

The path most successful consumer AI apps converge on is hybrid: free tier with strict caps, paid tier with generous-feeling but ultimately bounded usage, premium tier with more. Generous-looking to the median user, bounded for the business. The other path, and the one I think the consumer AI market is moving toward over the next 18-24 months, is on-device inference for the bulk of usage, cloud reserved for the hard cases. The economics force it.

## What's changing in the next 18 months

Per-token prices haven't fallen as fast as expected. Sonnet has held at roughly $3/$15 for 18 months. Frontier model costs are stable. That's probably not changing soon. Competition between providers isn't pushing prices down so much as improving capability at each price point.

Three things are shifting underneath that, though. Context windows are getting longer at flat prices, which changes what's possible architecturally. RAG starts to matter less when million-token contexts cost the same per token as ten-thousand-token ones. Small models are getting dramatically better at the cheap tier; Haiku 4.5 is roughly as capable as Sonnet 3.5 was 18 months ago at half the cost. And on-device inference is getting real. Apple Foundation Models on iOS 18.1+, similar things on Android, hardware improving faster than cloud per-token prices. Within 18 months, a meaningful share of consumer AI workloads will be on-device by default.

The output-vs-input cost asymmetry isn't going away. It's structurally about compute, not pricing strategy. Power-user distributions in consumer apps aren't going away. The fundamental tension between flat-rate pricing and variable per-user cost isn't going away. The math you build around in 2026 is the math you'll still be navigating in 2027.

## The harder problem

Tools today make it almost trivial to ship a functional AI app. Vibe coding, agentic IDEs, ten-line API integrations. Getting something working is no longer the bottleneck.

The bottleneck is everything that comes after. Making it efficient. Making it profitable. Maintaining the quality bar a paying customer expects. Doing all three at once, on margins that the headline pricing makes look easier than it is.

Without that discipline, what you ship is functional but unsustainable, an unprofitable "AI slop" machine that demos beautifully and bleeds money in production. The economics in 2026 don't forgive that for long. Power users find the holes. Bills compound. Margins erode. And the apps that survive aren't the ones that built fastest; they're the ones that built with the bill in mind from day one.

That's the lesson Chi taught me. The next thing I build, I'm planning around inference cost from the first sketch.

---

*If you're working on the inference-economics side of AI infrastructure, or you've been burned by a power-user bill yourself, I'd be glad to compare notes. [Let's Connect!](mailto:nat.kashwah@gmail.com)*
