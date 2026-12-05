---
title: "The Generation Ship Problem"
slug: the-generation-ship-problem
lang: en
created: 2026-12-05
modified: 2026-12-05
version: 2026-12-05
authors:
  - id: david-a-renelt
    role: human
  - id: kimi-k31-pro
    role: ai
tags:
  - ai
  - software-development
  - workflows
  - future
series: null
status: final
summary: "When models and workflows change faster than projects can be finished, launching early is no protection against being overtaken. The work has to be organized for replacement while it is still underway."
---

# The Generation Ship Problem

<!-- mb:block preset=byline -->
*by David A. Renelt (Human) and Kimi K3.1 Pro (AI)*

Published December 5, 2026
<!-- mb:/block -->

<!-- mb:block preset=player kind=audio -->
[Listen to this article](tts/the-generation-ship-problem_2026-12-05.mp3)
<!-- mb:/block -->

<!-- mb:block preset=image:hero kind=image -->
![A gray ship being rebuilt in motion while a sleek amber ship overtakes it](images/the-generation-ship-problem_hero.webp)
<!-- mb:/block -->

I am building a system that tries to imagine what an AI workflow for people should look like in the near future. Finishing everything I have in mind could easily take another six months. By then, the models will be better. The way we express our intentions may have changed. So may the surface through which the machine shows us that it has understood those intentions, or has cheerfully misunderstood them with complete confidence.

I may be building the future on a version of the present that will not survive the build.

## The ship that arrives twice

Science fiction has a useful contraption for this: the generation ship.

You launch a vessel on a journey so long that the people who board it will never see the destination. Their descendants arrive instead. The ship carries not just machinery, but a whole arrangement of life designed by people who had to guess what the voyage would do to it.

Then there is the crueler version. Decades later, back home, somebody invents a faster engine. A new ship launches and overtakes the first one. The original crew sacrificed generations to a journey that became shorter after they left.

Software has always known a small version of this. Requirements move. Dependencies rot. A platform vendor changes its mind, usually just after your architecture has become load-bearing.

But the timescale has collapsed. I can now begin a six-month project knowing that its main tool will probably be outclassed before the project is complete. A later team can start with a stronger model, more recent examples, and lessons learned from everybody already underway. Its ship may leave later and arrive earlier.

Waiting does not solve this. There will always be another engine on the slipway.

## The job has already changed once

For more than 30 years, I wrote code. Building something was also how I discovered what I actually wanted. An idea could remain vague at the beginning because implementation would force the hidden decisions into view. You made the thing, ran into its contradictions, and gradually understood both the problem and your own intentions.

For about six months now, I have not written a line of code. More strangely, I have not read one either.

I define a goal. A model turns it into a specification. I bounce that specification between a few models until the holes become harder to ignore. Then one or two models implement the thing, sometimes with one orchestrating the other. While that happens, I work on the tests—or rather, I discuss with a model how we could know whether the result actually hits the mark.

My contribution, stripped down, is making a wish.

That is not false modesty. A wish is not just the first sentence that gets the machinery moving. The difficult part is deciding what would count as having it granted. A model can propose tests. I still have to judge whether passing them would mean anything.

This is not faster programming. It is a different job. What remains of my role is closer to software engineering: goals, constraints, specifications, and evidence. Programming has become something the models do inside that process.

And this is where the cautionary tale begins. It would be odd to watch implementation disappear from my daily work and then assume that the role left behind is permanent. The same forces that changed programming can reach specification, test design, and the negotiation of goals. Software engineering may be a waypoint, not a destination.

## The easy part to replace

The obvious answer is to rebuild when the better model arrives.

For code, this is becoming a surprisingly reasonable answer. If I no longer write or read the implementation, why should I treat it as a precious antique? If a new model can produce a better version, and the tests still describe what the thing must do, rebuilding may be cheaper than carefully preserving every decision made by the old one.

This does not make replacement free. A running system accumulates behavior, awkward edge cases, integrations, and knowledge that may not be captured anywhere else. Regenerating the visible code is not the same as preserving everything the code has learned the hard way.

Still, implementation obsolescence is at least a problem with a shape. Old engine out, new engine in, test the vessel.

The harder problem is that the destination may be changing too.

## The organization inside the software

Most software does not merely implement a task. It preserves an idea about how work is supposed to be organized.

A request travels from one person to another. Somebody prepares a document. Somebody else extracts information from it and enters that information into a system. A third person approves a decision, another receives a notification, and eventually a report compresses the whole adventure back into something a meeting can endure.

AI is currently being added to almost every one of these steps. It writes the document, reads the document, summarizes the meeting, prepares the approval, and produces another document recording that all of this happened.

That can be useful. It can also be a magnificently elaborate way of preserving the existing noise.

I ran into this while building a document editor and MD-Blocks, a Markdown extension that lets humans control layout while keeping the document inherently machine-readable. I still think it solves its problem well. That is exactly why the next question became so uncomfortable:

What is the document for?

Often, it is a compression of what one person knows, made so another person can reconstruct enough of it to act. Compression is not bad. We need it. A complete handover of everything in somebody's head would be neither possible nor desirable. But organizations repeatedly compress, decompress, summarize, reformat, and reinterpret the same material. Information goes missing at every pass. Whole workflows grow around detecting and repairing the damage.

Now we have machines producing the compression and other machines parsing it back out. At some point, improving the envelope starts to look less interesting than asking why we are mailing letters to ourselves.

Perhaps the durable object should be the intent, the facts, the decisions, and the evidence. A document could be generated from that state when a human needs to read, sign, archive, or challenge something. It would be a view of the work, not the container everybody has to keep passing around.

I do not think this removes every document, every approval, or every human interface. Some procedures carry legal obligations or create accountability. Some compression is where the actual thinking happens. But I can no longer assume that a workflow deserves preservation merely because software has successfully encoded it.

## Building for the wrong present

This is where the generation ship stops being a metaphor about tools.

The code may be replaceable while the assumptions inside the workflow are not. If those assumptions dissolve during development, a better model will only help me build the wrong system more quickly.

The sensible engineering response is to avoid welding everything to the current surface. Chat, documents, specifications, dashboards, and generated interfaces can change around a durable core of intent, agreement, execution, and evidence. I can make the ship rebuildable in flight.

That is a strategy, not an escape hatch. It does not tell me which interface people will want six months from now. It does not prevent somebody else from launching later with a better idea. It may not even protect my own design from the insight that replaces it.

And starting early has one advantage that is easy to miss: the journey produces knowledge that waiting does not. Some of the lessons a later ship carries were paid for by the ships already moving. Sometimes the later, faster ship will have to be my next one.

**When every starting point is temporary, the advantage is not launching first. It is being able to rebuild without stopping the journey.**

I cannot make the project proof against the future. I can stop treating today's workflow as part of the cargo that must arrive intact.

The rest is simpler to say than to do: keep the wish. Keep the evidence. Leave room in the hull.
