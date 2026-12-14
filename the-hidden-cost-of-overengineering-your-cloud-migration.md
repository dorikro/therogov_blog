# The Hidden Cost of Overengineering Your Cloud Migration

## You can spend a year planning a migration and still know very little about actually running your workloads in the cloud. Another steering committee probably won't fix that.

One project I worked on took 12 months just to plan, and another six months to convince the customer to stop theorizing and start deploying.

Not to finish the migration. To start.

Everyone was terrified of making mistakes, and the plan had become so overengineered it might as well have been a monument to indecision. There were technical questions, sure. But there were also political knots, unclear ownership, and a growing distance between what people were discussing and what anyone had actually tried.

When my team got involved, the job wasn't just architecture. It was getting things moving.

At one point, I manually brought up in a few hours what the team had estimated would take months to build.

Now, before someone closes the tab: no, bringing something up manually is not the same as making it production-ready. It doesn't prove that the migration could have been finished that afternoon. Security, automation, resilience, operations; all of that still matters.

What it did was challenge the estimate. We had something concrete to inspect instead of another theoretical discussion about why the next step was enormous.

That's the part I want to talk about. Not "planning is bad." Planning is necessary. But at some point, the plan needs to survive contact with an actual workload.

![A conceptual loop from planning to review to more questions, then back to planning without a deployment or new runtime evidence.](images/cloud-migration-01-planning-loop.png)

The planning loop: more review, same untested assumptions.

## Your migration plan is making assumptions too

The usual argument for more planning is risk reduction. Understand the dependencies, design the target architecture, establish governance, then migrate.

Reasonable. Until "understand the dependencies" quietly becomes "resolve every uncertainty across the entire estate before moving anything."

You won't.

An application inventory can tell you that a service connects to a database. It may not tell you about the scheduled job running under someone's old service account, the DNS assumption buried in a script, or the batch process that only becomes interesting at month-end.

Those are examples, not reasons to skip discovery. Do the discovery. Talk to the people operating the systems. Look at traffic and configuration, not just the diagram someone updated two years ago.

But recognize what the exercise produces: a working understanding, with gaps. A migration plan doesn't stop being an assumption just because it has been approved.

A bounded deployment gives you another way to test it. Can the application reach what it needs? Does authentication behave as expected? Can the operations team see a failure? What happens when you try to restore the data?

You can discuss those questions for months. Eventually, someone needs to run the test.

## Stop making the first workload carry the entire transformation

A migration is apparently an excellent time to fix everything.

The network. The identity model. The deployment process. The application architecture. The operating model. And, while we're here, let's introduce Kubernetes.

Some of those changes may be necessary. Doing all of them before the first workload moves is a separate decision, and it deserves a much harder look.

If you're changing the hosting environment, application structure, database technology, and release process together, troubleshooting becomes an exercise in guessing which transformation broke the other three.

Separate what must change to move safely from what you want to improve later.

For example, unsupported software, unacceptable access controls, or a dependency that cannot work in the target environment may block the migration. Rewriting a functioning application into microservices because that's the preferred future state usually needs a different justification.

There are good reasons to modernize before moving. There are also workloads worth replacing, retiring, or leaving where they are. I'm not arguing for lifting and shifting the entire data center out of stubbornness.

I'm arguing against turning every workload into a referendum on your perfect future architecture.

## A landing zone needs to support a workload, not every possible workload

You need a foundation. Account or subscription structure, identity, network boundaries, logging, policy, and cost ownership aren't optional decorations.

But a foundation can become its own never-ending program.

Suddenly, the first application is waiting for a shared platform that supports every region, every business unit, three connectivity models, and a disaster recovery requirement nobody has assigned to an actual service.

Start with the requirements of the workloads you're genuinely about to migrate, plus the organization-wide controls you cannot compromise. Build that foundation so it can evolve.

That means making conscious decisions about what is required now and what is deferred. Write down the deferrals, assign owners, and identify what would make you revisit them. "We'll deal with it later" isn't much of an engineering decision without those details.

For the first migration, I want concrete answers:

- Who can deploy, approve changes, and access the environment?
- Where are the network and data boundaries?
- Where do logs go, and who responds to alerts?
- Who owns the bill?
- How will we back up, restore, and roll back?
- Who operates the workload after the migration team leaves?

The exact implementation depends on the workload. A stateless internal service and a regulated database should not inherit the same checklist by accident.

## That manual deployment is evidence. It isn't the operating model.

Back to those few hours.

A quick manual deployment can show that a technical path is possible. It can expose an incorrect assumption, make a dependency visible, or help a team understand what the proposed platform actually requires.

It cannot establish all the work needed for production.

That's an important distinction, especially if you're the person doing the demo. You don't get to dismiss the team's operational concerns because your test environment came up before lunch.

The useful next step is to examine the difference between what you demonstrated and what the organization needs to run:

- Which steps need to become infrastructure as code?
- Which permissions were acceptable for a test but not for normal operation?
- What needs monitoring, and what should trigger a response?
- What availability and recovery requirements still need to be tested?
- Can someone other than you deploy and support it?

Now the estimate has something underneath it. Instead of "this takes months," you can discuss the actual tasks, dependencies, and decisions.

Some of them may still take months. Fine. At least you know what you're waiting for.

```text
| A QUICK DEPLOYMENT          | READY TO OPERATE                  |
|-----------------------------|-----------------------------------|
| Shows a path can work       | Repeatable deployment             |
| Tests a bounded scope       | Approved access and boundaries    |
| Exposes concrete gaps       | Monitoring and incident response  |
| Does not prove recovery     | Tested recovery and rollback      |
| May depend on its creator   | Named owner and usable runbooks   |
```

A conceptual comparison, not a checklist of what was missing on that customer project. Getting it running and being ready to operate it are different milestones.

## Pick a first workload that teaches you something

"Start small" is good advice, but it's incomplete.

Migrating a disposable application with no meaningful dependencies may prove very little about the systems coming next. Starting with your most business-critical database is a different kind of bad idea.

Pick something with a bounded impact if it goes wrong, a team that can participate, and enough real dependencies to test the migration path.

You want to exercise the parts that matter: identity, connectivity, deployment, observability, recovery, and support. Not necessarily every part on the first attempt, but enough that the result informs the next one.

Agree on success before you start. "It's running in the cloud" is too weak.

Can users complete the expected workflow? Is performance acceptable against an agreed baseline? Can the team detect and investigate a failure? Has recovery been tested? Does someone understand the cost?

And define rollback properly. If the application writes data after cutover, "point traffic back" may leave you with a consistency problem. Decide how you'll handle those writes before discovering the issue during an incident.

This is where planning earns its keep.

## There is a bill for waiting

Migration cost discussions tend to focus on the destination: compute, storage, network traffic, licensing.

Meanwhile, the source environment is still running.

Depending on your contracts and timelines, delays can extend infrastructure costs, consume migration support budgets, or bring another hardware or licensing renewal into the conversation. Engineers also keep spending time maintaining the old environment while attending meetings about its replacement.

None of that means "move immediately, whatever the risk." It means delay belongs in the decision, rather than being treated as the financially neutral option.

Then there's the team.

If engineers spend months producing designs that never get tested, don't be surprised when enthusiasm disappears. It's hard to build confidence in a migration when the only visible output is another revision of the plan.

A workload that has been deployed, tested, and handed over gives the next team something useful: evidence, reusable automation, and a list of things that actually went wrong.

Much better than inheriting the same unanswered questions in a newer template.

## Make each migration reduce the work for the next one

After the first workload, don't just celebrate the cutover and send the team elsewhere.

Capture what changed. Which assumptions were wrong? Which controls helped? Which manual steps caused trouble? What did operations need that the migration plan missed?

Turn the repeatable parts into code and the exceptions into explicit decisions. Then test that approach on the next workload.

That doesn't mean every application should fit the same template. It means teams shouldn't have to rediscover the same DNS, access, logging, and handover problems independently.

I'd rather see a migration approach improve through a few bounded, representative deployments than see another six months spent trying to perfect it in advance.

```text
+-------------------+     +-------------------+
| BOUNDED WORKLOAD  |---->| DEPLOY + TEST     |
| Owner + guardrails|     | Check assumptions |
+---------^---------+     +---------+---------+
          |                         |
          |                         v
+---------+---------+     +---------+---------+
| CAPTURE + AUTOMATE|<----| OPERATE + VERIFY  |
| Improve next move |     | Observe + recover |
+-------------------+     +-------------------+
```

The useful loop: test assumptions, operate the workload, and carry the evidence into the next move. Each step still has its own readiness checks.

## Plan enough to move safely. Then move.

Some migrations genuinely need long preparation. Data gravity, regulatory obligations, legacy dependencies, and contractual constraints don't disappear because someone writes a blunt blog post.

But if the next planning cycle cannot explain which specific risk it will reduce, what decision it will enable, or what evidence it will produce, challenge it.

Ask what can be tested now. Ask which workload can move without waiting for every other workload's future to be settled. Ask who owns the next decision and what they need to make it.

You don't need to choose between reckless deployment and endless preparation.

You do need to stop treating the absence of deployment as proof that you're managing risk.
