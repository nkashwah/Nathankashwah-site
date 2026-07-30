---
title: "The inference bill sent me on-device. Here's what Apple Silicon can actually do."
description: "A technical follow-up to the cost problem in Chi: why memory bandwidth, not TOPS, governs on-device LLM throughput, what changed in the 2026 hardware and model generation, and why provider-swapping being solved at the framework level makes per-request routing the real problem worth solving."
pubDate: 'July 29 2026'
---

The fix for Chi's inference bill was a chip already in every user's phone, one my app had never touched.

Last time I wrote about Chi, my AI therapy app, it was to complain about that bill: on cloud-only inference the most engaged users cost the most to serve, and your best users quietly become your biggest losses. I said the next thing I built, I'd plan around cost from the first sketch. So I went looking for where the cost could go, and a lot of it turns out to come straight off the cloud, because every recent iPhone already runs a real language model for free.

The catch is that the hardware doesn't behave the way the keynotes imply, and the part everyone treats as hard, getting a model running on-device, is the part that's already solved. The real problem is deciding, request by request, when to use it.

## What the chip can actually do

The first thing I had to unlearn was the TOPS number.

The Neural Engine's headline throughput has been close to flat for three generations: 35 trillion operations per second on the A17 Pro, the same 35 on the A18 and A18 Pro, 38 on the M4. Track only that and you'd think on-device AI hardware stalled in 2023.

It didn't, but that's the wrong number to track. Generating text token by token means streaming the model's weights out of memory and through the compute units, over and over. For a workload shaped like that you're bounded by how fast you can move weights, not by peak arithmetic. Throughput follows memory bandwidth, and the operations-per-second ceiling mostly sits idle.

Apple's own published rate makes the point. The on-device model ran at about 30 tokens per second on the iPhone 15 Pro in 2024, and runs at about 30 tokens per second on the iPhone 17 Pro today. Compute went up. Bandwidth went up by half. Throughput didn't move.

That looks like a contradiction until you see what Apple did with the headroom. They didn't spend it on speed. Thirty tokens a second already clears the only bar that matters, faster than anyone reads and easy on the battery. They spent it on the model. But first the bandwidth, because it's the figure that actually moved:

| Chip (year) | Neural Engine | Memory bandwidth | What changed |
| --- | --- | --- | --- |
| A17 Pro (2023) | 35 TOPS, 16-core | ~51 GB/s (LPDDR5) | First Apple Intelligence-capable iPhone silicon |
| A18 / A18 Pro (2024) | 35 TOPS, 16-core | ~60 GB/s (LPDDR5X) | On-device capability reaches non-Pro iPhone 16 |
| M4 (2024) | 38 TOPS | ~120 GB/s | Desktop-class unified-memory bandwidth |
| A19 / A19 Pro (2025) | 16-core (no headline TOPS change) | 68 / 77 GB/s | Neural accelerators added to the GPU cores |
| M5 (2025) | 16-core | ~153 GB/s (+30% vs M4) | GPU neural accelerators, higher base bandwidth |

Bandwidth is what climbed: about 50% on the phone line from A17 Pro to A19 Pro, 30% on the base M-series from M4 to M5. And the real architectural move of the 2025 generation wasn't the Neural Engine. Apple put neural accelerators directly inside the GPU cores on the A19 and M5, pulling matrix-multiply work onto the GPU pipeline where it shares the same unified memory, up to roughly 4x the peak ML compute on the A19 Pro versus the A18 Pro. For inference, that means more of the chip can be aimed at the bandwidth-bound problem at once. That's the lever.

## What the headroom bought

That extra bandwidth bought a better model running at the same speed, and at WWDC 2026 it showed up.

For two years the on-device model was a roughly 3-billion-parameter dense model. Good at a narrow band of work, summarization, extraction, classification, refinement, short structured replies, and Apple was blunt that it wasn't a general-knowledge chatbot. Unglamorous, but it's also most of what a real app calls a model for: the routing and transformation work the user never thinks of as "AI."

The third generation changed the architecture, not the speed. The on-device model now carries about 20 billion parameters but activates only 1 to 4 billion per request. It keeps the full weight set in flash and pages only the experts a given prompt needs into memory, choosing them once per request through a lightweight predictor Apple calls Instruction-Following Pruning. Because active parameters stay near the old 3B footprint, per-token memory traffic stays flat, which is exactly why a 20B model still streams at the same ~30 tokens per second. The reported result: about 9B-dense-model quality at 3B-dense cost, at no loss in throughput. That's what the bandwidth headroom was for. The 2026 generation also added image input, so the same on-device path now handles screenshot parsing and receipt extraction with no round trip.

I've spent real time finding where that capability line falls, by pushing some of Chi's simpler calls through the local model. The welcome message. The "summarize what we covered last session." The classify-this-message-so-I-know-which-flow-to-run step. They work, they're free, and they come back instantly with no spinner and no network. Then you ask the local model to be the actual therapist, to hold four days of context and respond with something a person would pay for, and it isn't close to Sonnet or Opus. Pretending otherwise just ships a worse product. That's the honest split in 2026: local handles the plumbing, cloud handles the reasoning.

## The math that makes the split worth it

Per-request cloud inference is cheap, a cent or a few cents an exchange. The aggregate bill isn't set by the average request, though. It's set by a power-law tail of heavy users whose volume runs far past what a flat subscription assumes. In Chi, the top few percent were doing daily, hour-plus sessions, closer to two thousand turns a month than eighty. At a few cents a turn, that's sixty dollars of inference against a ten-dollar subscription. The users you most want are the ones it costs you the most to serve.

On-device bends that curve, because it moves the high-volume calls to zero marginal cost. If most of a heavy user's requests are the classification, summarization, and short-reply work the local model handles well, and those never leave the phone, the cost of serving them drops by whatever fraction you routed locally. For a user who'd lose you fifty dollars a month on pure cloud, the gap between routing nothing and routing two-thirds on-device is the gap between negative and positive on the cohort least likely to churn.

One honest complication from WWDC, since a sharp reader will raise it: Apple now gives developers under two million first-time downloads free access to its models on Private Cloud Compute. That lowers the floor on the cheap tier. It doesn't settle the routing question. It's Apple-model quality rather than a frontier model for your hard cases, it's still a network round trip so it does nothing for latency or offline, and it caps out at scale. It adds a third destination to choose between rather than removing the choice.

## Apple just made the routing question unavoidable

The thing that made me look up from the keynote was a piece of plumbing.

Apple introduced a new LanguageModel protocol in the Foundation Models framework. The on-device model conforms to it, and so do third-party cloud providers, with Anthropic and Google both publishing packages that implement the same Swift interface. You can target Apple's local model, Claude, or Gemini and swap between them without changing your session code. Apple pitched it directly as a basis for fallback routing and benchmarking.

That gives away the part that used to be integration work. A uniform call surface across local and cloud is now first-party, which means the differentiator stops being whether your app can call both and becomes which one each request should go to. A protocol that lets you call either one tells you nothing about that.

And the choice is genuinely multivariate. A welcome message and a four-day-context therapy turn sit at opposite ends of every axis that matters: marginal cost, latency, privacy, offline behavior, and the quality bar. So do the same request on an iPhone 17 Pro and an iPhone 14, or on wifi and on a subway with one bar. The right call changes with the request, the device, and the moment, and picking it well is the actual work.

## What routing well actually takes

Get the decision wrong and the failure is quiet. Route a request to the local model on a thermally throttled iPhone 14 mid-session, and it doesn't error, it just returns something slightly worse and slower, and the user never tells you why they churned. There's no exception to catch. The only way to know is to have measured.

Which is why making the call well is an infrastructure problem, and almost none of it is the routing logic. The logic itself, read a few signals and pick a destination, is trivial. Cursor will write it for you in an afternoon. The hard parts are around it:

**Empirical per-device data.** Thresholds have to be grounded in measured generation rates per device class, under real thermal load, battery state, and context length, not one keynote figure. That headline number is one device under ideal conditions. Routing needs the distribution across the fleet, which is a benchmarking job against physical hardware most teams will never run.

**Cost attribution.** The cloud bill gives you a total. It won't tell you which requests could have been served locally for free, what each one actually cost, or what the other route would have cost instead.

**A quality gate.** When the local model returns something not good enough, the system has to catch it and fall back to cloud without the user feeling the seam. That's a validation signal, not just a rule.

**Remote-configurable policy.** Thresholds need to move without shipping a build through App Review every time. A policy baked into a release is one you can't tune against live data.

Those four are an operating layer, separate from the protocol the framework now gives you. The protocol is the easy ten percent. The operating layer is the ninety percent that decides whether hybrid saves money or just hands you a new surface for bugs, and it's the part that resists being generated on demand, because its value lives in measurement and accumulated device data, not in code.

## Where this goes

The next eighteen months look fairly legible. On-device takes a growing share of the high-volume, low-complexity calls as bandwidth keeps climbing and sparse models keep improving capability per active parameter. Cloud keeps the reasoning tail, because that gap isn't closing on the same clock. The mix tilts local but stays hybrid.

Two things hold that in place. Per-token cloud prices have barely moved in a year and a half, with Sonnet-class models steady near $3 in and $15 out per million, so the pressure stays on architecture rather than on waiting for prices to drop. And model access is now commoditized at the framework level, which pushes the real engineering advantage upstream, from which models you can call to how well you decide between them.

The hardware is in the field, the model finally crossed the line that matters, and the calling convention is first-party. The piece nobody hands you is the judgment layer in the middle, and that's the part I'm building toward now, planning around it from the first sketch like I said I would.

If you've benchmarked the local-versus-cloud line on real hardware and worked out a routing approach, I'd like to compare notes. Let's connect.
