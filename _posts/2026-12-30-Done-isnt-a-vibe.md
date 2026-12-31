---
layout: post
title:  "For your software 'Done' isn't a vibe"
post_description: "Understanding 'Done' is all about what you write down, whether you're using AI or not."
categories: ["Software Development", "Product Management"]
---

## When done really wasn't
Imagine you've been leading a team for a while, the work has been happening, the PRs have been getting merged, and you find yourself doing on-call escalation. Then the pages come. The PR that merged yesterday —the one you thought was fine — wasn't. Now you're scrambling for help, maybe reverting, maybe fixing forward. It turns out the work wasn't 'done.'

We're going to try to answer a few questions including: 'what is done?,' 'what happens if we learn something new in the middle?,' and 'is this effort appropriately sized?' If you have a solid sense of these you can avoid some unpleasant surprises that can hurt your team's ability to deliver.

## What is done?
Usually the answer points at stuff like 'acceptance criteria' for a story or epic that we've been working on. That is a big part, but there are more layers to consider as your team grapples with the question: the guardrails you use for reliability, quality, and regression protection. The work is done when your acceptance criteria and those checks are both complete — both are necessary and important. Write them down where the whole team can see.

As a project grows, you start to find that pull requests (PRs) have an ever harder to pin down zone of impact. Something that sounds like a small change in plain language may turn out to touch multiple systems and dependencies.

But where to start? As with many things in technology I'd advise starting with your inventory. Do you already have checks today that run against your PRs? Are there automated or manual checks that happen outside that PR process that impact whether work is accepted? Note that I didn't say 'deployed' here. That's a step, but sometimes there are post deploy checks that lead to an unaccepted result.

Let's look at a real world example from a project I worked on. I've taken out identifying names, but it was a multi-team kind of thing. 

| Item | Description | Automated process? |
| --- | --- | --- |
| Are the acceptance criteria met? | Product Manager/Owner agrees the criteria are met. | No |
| The PR follows accepted development patterns or we've made an informed and documented decision not to follow them in this case. | This tends to happen in the review step, but also includes some automatic tools like linters. | Partially |
| Unit testing | Includes front-end and back-end aspects of the application and its services. Some examples include UI components, server based services and handlers, as well as independent or self contained services impacted by work. | Yes |
| End to End testing | Automated browser interaction tests. These are meant to test high-value interactions to protect them against regression. | Yes |
| Load testing | Primarily for work affecting a particular backend service. As one creates or modifies handlers it needs updating to ensure continued usefulness. Load testing occurs on a schedule rather than with PRs due to project specific constraints. | Partially |
| API simulator | When we make changes to the external use API, the simulation tool needs to be aware of those changes. | No |
| Visual Regression testing | Automated testing tool that checks if individual components have visually changed from a PR's work. Such changes are noted in the PR as a warning for reviewers and the author. | Yes |
{:class="table table-bordered"}
<br/>

Something to take from the example is that there can be a mix of manual and automated checks. Manual checks may provide opportunities to save some time by automating them. In the example I can see that the API use simulator is one such spot, where implementing detection for changes that impact it in a PR could automatically give the author and reviewers a warning or disallow a merge.

## What happens if we learn something in the middle?
Usually when we build stuff we learn more as we do it. It's the point of the iterative development process that many champion, whether we're talking about 'agile' or some other framework. It's a difficult scenario for the developer working on the code and for those that planned the work though. Ideally, you've done the leg work to create a high-trust style environment where you've empowered individual contributors to raise their hand and say 'oh hey wait it turns out this is different than we expected.' If you don't have this yet, then that's where you should start. That warrants a future write-up of its own, but for now know that building a 'high-trust' environment with a team is part system design, part attention, part humility, and part embracing that leaders don't get to control all the things they're accountable for.

Then we enter the realm of risk management. You usually have a few choices on your menu: 
- Break the work up into multiple parts
- Change the acceptance criteria
- Accept the risk of increased complexity
- Accept the risk of doing nothing
- Throw this work out and move on to something else

Depending on what you've learned will bias you toward one option or another. For example, if you learn something that creates a bunch of new work or makes the whole thing more complicated, then you might choose to break it up. You can then do the most important part(s) now and schedule the rest. Or if you learn from user feedback that the thing you've started pursuing is just the wrong thing altogether, then the throwing it out option might be a good bet even if there was wasted time. On the latter example it's easy to get pulled into a sunk cost mindset, where you see the time wasted as itself reason to go on — don't. 

No matter what you choose, perhaps with the exception of doing nothing, you'll need to update the written criteria for the work. This step is important. When acceptance criteria drift without a conversation with a product person, you get a defect report later, because the work wasn't truly done.

## Is the effort appropriately sized?
This is a question you're likely trying to answer as you do your team ceremonies. It's one of those things that's highly circumstantial and hard to give a one-size-fits-all answer to. Especially since you often have to rely on intuition from contributors who can give different answers to the same question. 

The key thing I'd express to you though is that you should break up work such that it's the smallest thing that is both testable and provides some user value. Both of those conditions are important. Generally speaking if you've done this you should end up with items that can be completed within your sprint and perhaps much faster than that. 

You also don't want to forget to include the time for those items that help you understand that work is 'done.' It's easy to focus in on 'oh it should take me about a day to figure this out' and forget about the time it takes to get a review, to work through developing new tests, to ensure dependencies on the work are in good shape, etc. Those parts of the work are just as crucial as churning out the initial solution.

If you have an item that feels too big there are questions I'd advise asking yourself: 
- Can this be done in multiple independent items?
- Is there a lower fidelity version of this I can do now and add more onto it later?

Facilitating a discussion and getting input from other practices is a key part of being a software leader. What those answers are will depend on what you're building and who you're building them with, but taking the time to build strong relationships and systems to talk about the work will get you to the right place most of the time.

## But what about AI?
Artificial Intelligence (AI) may be playing a significant role in your team's development cycle. If that's so, all of the stuff we've talked about here is still useful, perhaps even more so. A significant challenge with AI-assisted software development is figuring out where to put your bottlenecks — the places where judgement intentionally lives. The checklist items we talked about can help you decide where those are and what guardrails you have at your disposal.

Some of these are inherently people things and require ownership. One from our example talked about intentionally breaking from established patterns and documenting them. This is a place, perhaps via your review process, that makes sense as an intentional bottleneck. Another is the acceptance criteria themselves. They represent what humans want, and changing them should require some friction.

Let's consider unit testing, visual regression testing, practices (linting), and end to end testing items from our example. Those now become the feedback signal that something requires attention. If these are concrete they can directly inform your AI tooling and avoid increasing your cognitive load. For example, you could require a successful linter run on every change request. Maintaining end to end tests for your valuable interactions also lets you know beforehand whether that handy refactor the agent offered broke something crucial before it goes live.

You could stretch this further, including things like documentation generation and checks that it's happened. For example, on a project I work on there's a [python unit test](https://github.com/Ryan-Koch/child-care-provider-scraper/blob/main/provider_scrape/spiders/test_pipeline_details_drift.py) that checks if a generated [document](https://github.com/Ryan-Koch/child-care-provider-scraper/blob/main/state_pipeline_details.md) has drifted due to changes in its source material. If it fails, then that becomes a block for my PR. You can even include checklist documentation in your folder structure in markdown as context for your AI tools.

I would suggest caution and review attention on how your AI tooling interacts with your testing requirements. Not unlike some human developers it may decide that the best way to resolve a failing case is to delete or modify the test. That's something you could trust yourself to spot or a thing that can be a warning flagged by an automatic detection. I'd urge you to flag and review.

## Closing it out
Taking the time to write down what it takes for work to be accepted as 'done' is worth your time. This prevents you from having to make decisions over and over again, it keeps your systems honest, and helps prevent stressful incidents. You're creating signal and feedback mechanisms to let your development cycle know that something has gone wrong. When you do that you have more space to maneuver and to fix things. And with that space comes the time to think and make good decisions. So this week get started — write down a list of the checks you already have and the ones stuck in your head too.
