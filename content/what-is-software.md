Title: What work remains?
Description: If writing code isn’t the hard part, what work is left for software developers?
Slug: what-work-remains
Date: 2026-12-30 12:00
Category: Programming

Hi Judah,

In your [request for ideas](https://joodaloop.com/riffs/rfi-what-is-software/) you ask: what do we say to new grads and young people working in software? What might they be working on, given that the bit where you actually write the code has been largely automated? If "writing code isn’t the hard part", then what is the hard part? I don't have direct advice for new grads, but I can speak to what work there is left to do.

## Values

The job of a software developer is to produce code that is valuable to someone. Breaking that down you get properties like:

- it exists
- it solves their (personal/business) problem
- is robust
- is performant
- is secure

It's the developer's job to care about these things. You may wonder, well, your CEO also cares about these things, so can't they just yell at Claude to make the app exist and solve someone's problem and be secure etc. 

You need someone who cares about these properties, is able to evaluate whether they have been achieved, and can steer a coding agent towards them. The CEO can't do that, and Claude can't do it alone. Your coding agent doesn't know about your goals, constraints and affordances (and often you don't either, explicitly). They don't know your value function and left alone they won't reliably care about what you care about. There needs to be someone who can say:

- Yes, that's what we want.
- No, that's not what we want. 
- You need to pay attention to this.

Given the correct series of nudges, frontier models do a really good job at software development! For now you need a human nudger.

The developer needs to be able to weigh in on decisions (features, ux, architecture, tradeoffs) across many layers of the stack. You need technical understanding and hands on coding experience to be able to do this well. Say an app "needs to be secure". Well... how secure? Who is the modelled attacker? What risk can we accept?

I think the term "intuition" undersells this skill of judgement - it sounds like some fuzzy heuristic, which Claude could approximate with enough training data. But I think the kind of intuition that people often refer to in this context is actually the ability to navigate a value landscape which is (for now at least) uniquely human. It's difficult to speculate about the long term future of AI, but if the current model training approach (pretrain, sft, rlhf/rlvr) continues I don't see this changing.

> But can't you just write down what you value into the prompt?

No! Your values are an inexpressible hyperobject! What makes you think that you can write that down as a text file? Maybe one day we'll be able to pull a 4096 dim vector out of your brain and pass it to Claude, but for now they're trapped in you.


To give a concrete example: my frontier coding agent recently decided that a large performance regression was acceptable in order to avoid a very unlikely race condition that would have crashed the page. I overruled it - no way! It's a financial modelling app, correctness usually trumps performance, except in this case where the crash was unlikely and the result was an error page rather than a wrong result. I could have written that decision down as a rule, to cover this niche case, but the phrase "combinatorial explosion" comes to mind.


PS. Astra also wants to note that: "you discover your own values in the process of developing the software." which I think is a neat point.

## Compounding Decisions

Reading about Anthropic's huge autonomous agent swarms in the recent [METR report](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/#summary-of-important-background-context) made me feel a tingling of insecurity. My first reaction was "these people are nuts". They are ridden with Claude psychosis... but of course Anthropic employees are smart and clearly good at winning.

Am I even relevant? I had just done two huge agent-assisted refactors in my app. I got Astra to review my chat logs with Opus and Astra (implementer and reviewer respectively) across both streams to see if I was actually adding any value, or if I was just waving changes through and getting in the way.

And the report back was that I was waving a lot of changes through, and then some fraction of the time I was stopping to get things explained to me when I didn't understand. And then some fraction of those I was giving feedback and changing the direction of the implementation. Pivotal nudges included:

- stopping the agents from dropping an entire class of functions from the scope of a refactor
- questioning an architectural constraint that had been glibly accepted, dropping the need to accommodate it
- pointing out that the new service layer tests never checked whether anything was written to the database
- insisting on big rewrites now, rather than maintaining compatibility layers long-term

Post review I am confident that the job would have gone off the rails without me.

So what are agent swarms doing so well? Consider these jobs:

- optimising a gpu kernel or db query
- discovering a vulnerability
- finding a better training algo
- proving a theorem

In all these cases 999 failures can be discarded in favour of one very valuable, verifiable right answer. I don't think this same dynamic works in long-term software projects, which require that you make choices and commit to them: your architecture, your API, your UI, your business rules. Then you need to build on top of that, again and again. Many of these choices are based on speculative (unverifiable) judgements: do we need to refactor now? Fuckups can't be easily discarded, they become embedded in the codebase and make further development slower and riskier.

Persistent codebases need stewardship.

