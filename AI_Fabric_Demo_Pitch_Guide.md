# AI Fabric demo pitch guide

**Audience:** Engineering and delivery leaders, with a technical discussion available when needed.

**Purpose:** Win support for a bounded pilot that proves an end-to-end workflow, then use that evidence to decide how to expand.

## The message to carry through the demo

> AI Fabric gives specialised agents a common way to turn a request into a reviewed result, with less manual coordination and reusable controls.

Keep returning to one concrete example: **generate a technical design document, implement it and raise a draft pull request**. Introduce it on slide 1, use it to explain the problem, demonstrate its hand-offs on slide 6, and show its review decision on slide 7.

## Opening hook

“Think of a request that needs a design, a code change and a pull request. We have agents that can help with those individual steps. A person still has to choose the agents, carry the context and track the next action. AI Fabric is our proposal for making that journey connected and repeatable. Today I will show how the request moves through the fabric, where people stay in control and what we should measure in a pilot.”

## How to present it

- Lead with the user's work and the hand-offs they manage today.
- Demonstrate a connected workflow. Use the architecture to explain the behaviour the audience has seen.
- Link each feature to a delivery benefit, such as less context switching, wider access, clearer review or reusable integration work.
- Use actual artifacts and run evidence for proof. Use the pilot to quantify savings.
- Use the objection answers only when needed. They are supporting notes, not extra slides.

## Slide-by-slide pitch

## Slide 1: AI Fabric: Your AI agents, working as one

**Value to land:** Make completed work easier to access as the agent portfolio grows.

**Talk track:**

We are building useful specialised agents. The next opportunity is to make their combined value easy to use. Consider a request that needs a technical design, a code change and a pull request. A person still has to know which agents to choose, move context between them and follow up on the result. AI Fabric gives that request a connected path. It discovers capabilities, coordinates the steps and keeps the work grounded in our code, with people involved at the right decisions. The value we want to prove is less manual coordination between the request and a reviewed result. That gives us a clearer way to scale adoption as more agents become available.

**Show the value:** Use the tagline to establish the outcome. Introduce the TDD-to-code-to-draft-PR example now, so the audience has one concrete task to follow through the deck.

**Transition:** To see why this matters, let us look at the work the user still has to do today.

## Slide 2: Why do we need AI Fabric?

**Value to land:** Repeated coordination work limits the value users get from individual agents.

**Talk track:**

These four rows describe recurring effort around an agent task. First, users have to find the right agent and learn its interface. Second, a channel binding can limit who can reach that agent. Third, a task with several steps requires people to switch agents and carry the context. Fourth, tools and knowledge can be tied to one repository. That effort repeats as we add more capabilities. The fabric is intended to absorb that common coordination work. Discovery addresses the agent inventory, omni-channel access broadens reach, orchestration connects the steps, and helpers support progress and repository updates. In a pilot, we should measure the human hand-offs and hands-on coordination time this removes.

**Show the value:** Take one familiar request and describe its current manual hand-offs. Then follow the matching row under With AI Fabric. Keep the comparison specific to the team's current setup.

**Audience prompt:** For the TDD-to-code task, which of these hand-offs does someone on our team still manage manually?

**Transition:** That leads to the product idea: a common fabric that makes these behaviours reusable.

## Slide 3: What is AI Fabric?

**Value to land:** Reuse common delivery behaviour across agents and channels.

**Talk track:**

AI Fabric is the common layer around our specialist capabilities. A request can find the right agents, reach them through a supported channel and follow a coordinated workflow. Repository knowledge gives the work a code context. Human review, policy and observability make the execution visible and governable. Helpers support work that waits for a tool, a person or a repository refresh. This matters because each new agent otherwise brings another set of routing, channel, progress and review decisions to solve. A common contract lets us reuse those behaviours. The pilot should show that a capability can join this fabric and participate in a useful workflow without rebuilding all that surrounding logic.

**Show the value:** Group the symbols into task access and coordination, repository support, and controls. Explain the user benefit of each group before the technical detail.

**Transition:** The first visible benefit is that the user can ask for work without choosing from the agent inventory.

## Slide 4: Automatic agent discovery

**Value to land:** Make specialist capabilities discoverable through the task the user wants done.

**Talk track:**

In this example, I ask to understand order handoff and fix PMD issues in the classes I choose. The system can use Ask CloudRunner to explain the code and suggest classes with sources. I confirm the scope, and the PMD resolver handles the changes and a draft PR. The user focuses on the task and the decision about scope. Underneath, the manifest describes what each agent can do. The registry exposes those capabilities, and the composer builds the execution plan. This is valuable as the inventory grows: people should not need a new training session for every agent name. We should demonstrate that the request selects an appropriate capability and that an unclear request gets clarification.

**Show the value:** Show the request, the selected agent or plan, and the user's scope decision. The four symbols explain the mechanism behind that behaviour.

**Transition:** Discovery improves access to the capability. Omni-channel access makes that capability usable by more roles.

## Slide 5: The same agents across your channels

**Value to land:** Broaden adoption while reusing the same agent capability and review process.

**Talk track:**

A developer can work in VS Code, while a product owner may prefer the portal or email. An application may need an API. These are different ways to reach the same capability. For example, both the developer and product owner can request feature drafting, using the channel that fits their work. The fabric provides a common entry contract, agent set, approval pattern and audit trail. The value is wider access with a more consistent experience. We also reduce pressure to build a separate version of every agent for every audience. In the pilot, the useful proof is that the same capability can be reached through supported channels while keeping the request context and controls.

**Show the value:** Use one capability in two supported channels if that is available in the demo. Otherwise show one real channel and use the diagram to explain the common entry contract.

**Transition:** Access gets the request into the system. Orchestration is what carries it across several steps.

## Slide 6: Agent orchestration

**Value to land:** Connect separate agent outputs into a task that reaches a reviewable result.

**Talk track:**

This is the centre of the value case. Take the example at the bottom: generate a technical design document, implement it and raise a draft PR. A user can describe that outcome once, while the fabric coordinates the agents and carries the context between them. The planner selects and orders the work, then validates the plan. Custom agents can also supply prepared workflows with approval gates and parallel batches. Those workflows use the same reusable building blocks. In the coloured example, we search, explain, approve the scope, run fixes and verify the result. The business question is whether this connected workflow removes manual hand-offs and reaches a usable result more consistently. That is what the live example should prove.

**Show the value:** Make the TDD-to-code-to-draft-PR workflow the main demonstration. Show the design artifact, its hand-off into code generation and the resulting draft PR. Use the coloured flow to explain gates and parallel work.

**Transition:** Delegating more work also requires a clear answer to who decides and what happens when a step fails.

## Slide 7: Human-in-the-loop, resilient by default

**Value to land:** Make delegation manageable through explicit review decisions and bounded recovery.

**Talk track:**

Here is a concrete decision point. The TDD agent has prepared a Word draft, and the user can approve it or ask for a change. That feedback stays with the request context. A code change can also go through normal GitHub review, with a helper tracking the decision. On the left is the recovery ladder. A failed step can trigger a retry, repair, another tool, another worker, recovery AI or a person, as needed. The value is that progress, decisions and escalation have a defined place in the workflow. For the pilot, we should show one supported review or change request and how the run responds. That makes the control model tangible to the audience.

**Show the value:** Open the actual draft or PR. Ask for one bounded change or show the supported approval step. The slide card is an illustrative example. Walk through the fallback ladder as an escalation path, rather than implying all six steps run every time.

**Transition:** For this to grow beyond a single demo, responsibilities also need clear ownership.

## Slide 8: AI Fabric through MECE principles

**Value to land:** Keep the platform maintainable as teams add capabilities.

**Talk track:**

We use MECE, a structuring framework used by McKinsey, to make ownership clear. Each responsibility has a primary owner, and together the roles cover the scoped request. Channel agents own messages and updates. The master owns planning and coordination. Domain workers own specialist tasks. Helpers own supporting progress and repository work. For example, a PMD worker should focus on resolving PMD issues, while channel handling and workflow sequencing have their own owners. This gives teams clearer boundaries when they add or change a capability. Policy, observability and grounding apply across all of them. The value to test is reuse: how much existing behaviour can the next agent inherit through the common contract?

**Show the value:** Use the four role symbols to explain ownership. Give the PMD example, then point to the shared-controls strip. Tie the design principle to onboarding and maintenance effort.

**Transition:** One of those shared controls, repository grounding, is central to whether engineers can inspect and trust the result.

## Slide 9: Codebase knowledge architecture

**Value to land:** Give reviewers a checkable code version and evidence behind the result.

**Talk track:**

For code work, the reviewer needs to see which code the agent used and why its answer follows from it. The upper path builds reusable knowledge: a helper fetches the repository, and Knowledge Builder creates the search index, relationship graph and repository map. The lower path binds a run to a selected repository, branch and commit. Tools combine stored knowledge with exact file reads through MCP. The agent carries those sources into its result, including repository, commit, path and content hash. This makes the output easier to inspect and trace. Our current refresh approach uses a daily develop baseline and live reads of changed files. Capability-branch deltas remain under evaluation, and that boundary should stay clear in the demo.

**Show the value:** Follow one answer or changed file back to its repository, commit and source path. Show a source reference the reviewer can inspect. Explain that a pinned commit identifies the code version; it does not imply every branch has a fresh knowledge index.

**Transition:** The final architecture view shows how the model runtime and these shared services support the complete flow.

## Slide 10: AI Fabric architecture

**Value to land:** Use the existing LLM runtime within a reusable, governed path to delivery.

**Talk track:**

Follow the main flow from left to right. Wormhole ingress checks the incoming request. The Wormhole Adapter uses the LLM to interpret it for admission. The Orchestrator uses the LLM to compose a plan, then validates that plan before execution. Workers carry out the specialist work and can call the LLM when their task requires it. The purple connections show all three using Copilot CLI or SDK as the shared runtime. The services below supply agent definitions, workflow and tool definitions, repository context, monitoring and review controls. This is where the value comes together: model capability is connected to actual work, evidence and decisions through common contracts. The next step is a bounded pilot that measures whether the complete workflow improves delivery.

**Show the value:** Trace the main cyan path once. Then point to the three purple LLM connections and the Repository Index. Finish on the result and the proposed pilot decision, rather than explaining every implementation detail.

**Transition:** I am asking us to agree one pilot workflow, a named owner and measurable success criteria so we can prove the value before expanding.

## The closing ask

“Let us agree one repeatable workflow where the manual hand-offs are visible today. Start with the technical-design-to-code-to-draft-PR journey, name an owner and agree the repository and tool scope. We can compare the current process with the fabric-assisted process using the same review standards. If the benefit repeats and the controls work as expected, we have a clear basis for adding more capabilities through the common contract.”

The decision you want is **a pilot with an owner and agreed success criteria**. Keep the request concrete. A large rollout is a later decision, informed by the pilot.

## What would make the pilot convincing?

Agree the baseline and thresholds with the audience before running the comparison.

| Evidence | What it tells us | How to collect it |
| --- | --- | --- |
| Human hand-offs | Whether coordination effort falls | Count manual switches, context transfers and follow-up actions for the same task. |
| Hands-on time | How much attention the user still spends | Record active user effort separately from machine execution and review waiting. |
| Elapsed time to a reviewable result | Whether the whole journey improves | Compare the request-to-draft-artifact or request-to-draft-PR interval. |
| Review rework and acceptance | Whether output remains useful | Record requested corrections and the review outcome using the same standards. |
| Source traceability | Whether reviewers can inspect the evidence | Check repository, commit and file references on representative results. |
| Effort to add a second capability | Whether the common contract pays off | Record onboarding work and identify which channel, policy and progress behaviours are reused. |

State the measured result when it exists. Time saved on one agent step alone is only part of the end-to-end case.

## Objections and stronger answers

### “Why not just use Copilot?”

“Copilot CLI/SDK is the LLM runtime in this design. The Wormhole Adapter, Orchestrator and Workers can use it. The fabric provides the surrounding path: finding capabilities, connecting work, supplying repository context, tracking progress and handling review. The pilot should show the additional value of that connected workflow in our environment.”

### “Why not keep prompting the agents separately?”

“That is a useful baseline for the pilot. Take the same TDD-to-code task and count the context transfers, agent switches and follow-up actions. Then compare the connected workflow. The case is stronger when we can show a reviewable result with less manual coordination.”

### “Are we adding another platform to maintain?”

“Yes, the common core needs clear ownership. Its value depends on reuse. We should measure how much channel handling, progress tracking, review and policy behaviour the next capability inherits. That gives us a practical way to judge whether the reuse is worth the maintenance cost.”

### “Will we have to rewrite all existing agents?”

“The design aims to reuse specialist capabilities through a standard onboarding contract. Each capability needs a clear role, inputs, outputs, tool scope and review requirements. Use a representative agent in the pilot to expose the actual onboarding effort.”

### “How do we keep the work under control?”

“Show the configured guardrails, RBAC scope, permitted tools and approval gate for the workflow being demonstrated. A reviewer should be able to see what ran, which sources it used and what decision is required. The model runtime works within those platform controls.”

### “What if the workflow fails?”

“The run has a defined recovery and escalation path. The fallback ladder can retry, repair or choose another supported route before involving a person. Show the status and the supported recovery boundary. Completed work is preserved where the implementation supports it.”

### “How do we trust the code answer?”

“The trust approach is evidence, validation and review. Show the pinned code version and the exact source references behind the answer or change. Keep normal tests and PR review in the journey. The pilot can measure source traceability and review rework.”

### “What is available today?”

Answer with the actual environment being demonstrated. Identify the live workflow, the supported channels and the review action you can show. The draft card on slide 7 is an illustration; the actual Word document or PR is the proof. Keep the current repository refresh boundary on slide 9 explicit.

## Keep the live example focused

1. State the desired outcome and its review boundary.
2. Submit the request through a supported channel.
3. Show the selected capability or plan.
4. Show a real artifact and its repository evidence.
5. Show one supported approval or change request.
6. Show the hand-off into the next agent and the resulting draft PR, if that flow is available in the environment.
7. End with the evidence you will collect in the pilot and the decision you want from the audience.

## Short explanations for technical terms

- **Wormhole Adapter:** The admission component that uses the LLM to interpret the incoming request for the fabric.
- **Orchestrator:** The component that composes and coordinates the plan, with validation before execution.
- **Repository Index:** The lookup for repository context and assets used by the fabric.
- **TDD:** Technical design document.
- **PR:** Pull request, where people review a proposed code change.
- **MCP:** Model Context Protocol, used to connect agents with tools and data.
- **RBAC:** Role-based access control.
- **CLI / SDK:** Command-line interface / software development kit. Here these identify the Copilot runtime integrations.
- **MECE:** Mutually exclusive, collectively exhaustive. Here, clear ownership of responsibilities with coverage of the scoped request.

