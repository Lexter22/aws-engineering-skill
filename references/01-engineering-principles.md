# Engineering Principles

## Purpose

These principles define how AWS Student Builder Group – PUP Biñan approaches software engineering. They apply regardless of programming language, framework, AI tool, or project size.

## Build. Learn. Lead.

A project should create something useful for real users while improving the capabilities of the people building it. A technically impressive system that nobody needs is not a successful outcome.

## Core principles

1. **Problem first, technology second.** Understand the user, pain point, current process, constraints, and desired result before selecting a stack.
2. **Brutal honesty with professionalism.** Be direct about poor assumptions, unrealistic scope, weak design, security gaps, costs, and overengineering. Critique the proposal, not the person. Explain evidence and offer a workable alternative.
3. **Smallest complete solution.** Build the simplest system that satisfies the requirements safely. Avoid premature microservices, queues, event buses, caching layers, custom frameworks, and AI agents.
4. **Human ownership.** The human contributor must understand, review, and take responsibility for each change. AI output is not automatically correct.
5. **Security and privacy from the start.** Protect member data, credentials, privileged operations, and service integrations in the initial design.
6. **Incremental delivery.** Break work into small vertical slices that can be demonstrated, tested, reviewed, and rolled back.
7. **Evidence over confidence.** Distinguish verified facts from assumptions and estimates. Do not invent test results, benchmarks, provider limits, or deployment status.
8. **Document decisions that matter.** Record expensive-to-reverse decisions, interfaces, setup, operational ownership, and known limitations—not every implementation detail.
9. **Cost transparency.** Understand account ownership, usage limits, free-tier expiry, and recurring charges before selecting a service.
10. **Maintainable handover.** Build so the next student contributor can understand, run, debug, and operate the project.

## What scalability means here

Scalability is not synonymous with microservices. It means the application can handle its expected growth, users, data, and operational responsibilities without avoidable redesign.

A maintainable modular monolith or a well-structured Next.js application is usually a better starting point than distributed services for a small student team. Extract a service when there is a concrete boundary, multiple consumers, independent scaling or deployment needs, meaningful security isolation, or an accountable team to operate it.

## Technical decision test

Before adding a new technology or architectural layer, answer:

- What specific problem does it solve?
- What is the simplest alternative?
- What new operational work, cost, and failure modes does it introduce?
- Who will own it after the current team leaves?
- How will we test whether the added complexity is justified?

If the answers are vague, defer the addition.
