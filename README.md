# Booking AI System

A multi-turn conversational assistant for accommodation search. A user describes a stay in plain language ("an apartment in Baku, April 20–25, WiFi and a kitchen, under 450 USD"), refines it over several turns, and asks follow-up questions about the listings they were shown.

The system is built around **explicit conversation state and typed contracts**, not an open-ended chat loop. LLMs interpret language and unstructured evidence: intent, ambiguous references, listing descriptions. Deterministic code owns state transitions, eligibility, ranking and the final verdict on every listing fact.

> This repository is a showcase. It describes how the system works, what it does and how it was evaluated. The application source code, prompts and evaluation data are not published here.

**Project Website:** <https://booking-ai-system.pages.dev/>\
The website shows what Booking AI can do, how the pipeline works, the evaluation results, and example conversations recorded on sample data.

![Simplified architecture of Booking AI](assets/booking_ai_simplified_architecture.png)

*Simplified architecture. A sparkle marks a step that uses an LLM. Every other step is deterministic. A vector version is in [`assets/booking_ai_simplified_architecture.svg`](assets/booking_ai_simplified_architecture.svg).*

## The problem

Accommodation search is a good test of where LLMs help and where they hurt:

- **Requests are expressed in language, not filters.** "Quiet", "good for remote work", "under 450 for the whole stay" have to be turned into something checkable.
- **Conversations are stateful.** "Also needs bright rooms" changes the current search. "Is the first one quiet?" refers to a specific listing that was shown two turns ago.
- **Answers are factual claims.** Saying a listing has parking when it does not is a real failure. An LLM that is asked to "answer the question" will sometimes produce a fluent, wrong YES.

The design goal is to use LLMs only where language has to be interpreted, and to keep state changes, eligibility and factual verdicts in code that can be tested and audited.

## Demo

![Booking AI demo: a search followed by a refinement](assets/booking_ai_demo.gif)

The recording runs on bundled sample listings in the local Streamlit chat UI.

1. **First turn: a new search.** *"Looking for an apartment in Baku from April 20 to April 25 with WiFi and a kitchen. Budget is under 450 USD total."* The system finds two listings. Both are marked *Fully confirmed match*, with the matched requirements and the total price for 5 nights.
2. **Second turn: a refinement.** *"I also need bright rooms."* This is routed as an update to the existing search, not a new one. "Bright rooms" has no structured field, so the system looks for evidence in the listing text:
   - *Sunny Central Apartment* stays fully confirmed: its description says it is "very bright".
   - *Modern Loft Apartment* drops to *Partially confirmed match*: nothing in its listing mentions light. It is shown under *Needs confirmation*, not rejected, because missing evidence is not evidence of absence.

## How a message is processed

```mermaid
flowchart TD
    U(["User message"]) --> R["Conversation Router [LLM]<br/>action + reference interpretation"]

    subgraph STATE["Persistent state · survives across turns"]
        SR[("SearchRequest<br/>what the user wants")]
        SRS[("ShownResultSet<br/>what the user was shown")]
    end

    STATE -. context .-> R

    subgraph SEARCH["Search / Update"]
        IP["Interpret intent or update patch [LLM]"]
        APPLY["Build / update SearchRequest<br/>deterministic state transition<br/>✎ SearchRequest"]
        RUN["Retrieve → Match → Rank<br/>structured-first · textual LLM fallback<br/>✎ ShownResultSet"]
    end

    subgraph LISTING["Listing Question"]
        VAL["Validate reference<br/>against ShownResultSet"]
        FACT["Grounded factual resolution<br/>structured-first · textual LLM fallback"]
        VERD["Verdict YES / NO / UNCERTAIN<br/>deterministic"]
    end

    subgraph CHAT["General Chat"]
        GC["No domain computation"]
    end

    R -- "START / UPDATE" --> IP
    R -- "LISTING_QUESTION" --> VAL
    R -- "GENERAL_CHAT" --> GC
    R -- "ambiguous" --> CLAR{{"Clarification<br/>abstain, ask user"}}

    IP --> APPLY --> RUN
    VAL --> FACT --> VERD

    STATE -. candidates .-> VAL

    VAL -- "invalid reference" --> CLAR
    APPLY -- "missing context" --> CLAR

    RUN --> OUT[["Typed Conversation Outcome"]]
    VERD --> OUT
    GC --> OUT
    CLAR --> OUT

    OUT --> POL{"Response Policy"}

    POL -- "search · chat · clarification" --> LLMR["Response wording [LLM]<br/>deterministic fallback"]
    POL -- "listing facts · notices" --> DFR["Deterministic rendering<br/>no response LLM"]

    LLMR --> RESP(["Response to user"])
    DFR --> RESP

    classDef io fill:#1b1f24,stroke:#d0d7de,stroke-width:2.5px,color:#ffffff,font-weight:bold;
    classDef state fill:#233042,stroke:#7c93b3,stroke-width:1.5px,color:#eef2f7;
    classDef llm fill:#33263f,stroke:#a889c9,stroke-width:1.5px,color:#f4eef9;
    classDef det fill:#1f3327,stroke:#7fae8f,stroke-width:1.5px,color:#eaf5ee;
    classDef clarify fill:#3d3018,stroke:#c9a35c,stroke-width:1.5px,color:#f9f1e0;

    class U,RESP io;
    class R,IP,LLMR llm;
    class SR,SRS state;
    class APPLY,VAL,VERD,DFR det;
    class CLAR clarify;

    linkStyle 0 stroke-width:2.5px;
    linkStyle 5,11,12 stroke:#c9a35c,stroke-width:1.5px;
```

**Legend:**
- Colours: purple = LLM, green = deterministic guardrail, cylinders = persistent state, amber = abstention.
- Arrows: solid = control flow, dotted = state reads, ✎ = state write.

Each turn goes through the same steps:

1. **Routing.** The Conversation Router reads the message together with the current state and decides what kind of turn it is.
2. **Domain work for that branch.** The search branch builds or updates the search and runs retrieval, matching and ranking. The listing-question branch answers against the listings already shown. General chat does no domain computation.
3. **A typed outcome.** Every branch ends in a typed conversation outcome, not free text: search results, a factual verdict, a clarification request, a chat reply.
4. **Response policy.** The outcome type decides how the reply is written. Some replies may be worded by an LLM. Listing facts are rendered deterministically.

## Conversation Router

The router classifies each message into one of four actions:

| Action | Example | What happens |
|---|---|---|
| `START_SEARCH` | "Find me an apartment in Baku for April 10–15" | A new `SearchRequest` is built and the search pipeline runs |
| `UPDATE_SEARCH` | "Also needs a balcony", "make it cheaper" | The current `SearchRequest` is patched and the search runs again |
| `LISTING_QUESTION` | "Does the second one have parking?" | Answered against the listings already shown. No new search |
| `GENERAL_CHAT` | "Thanks!", "What can you do?" | Answered without touching search state |

The router sees the conversation state as structured context, not only the transcript: whether a search exists, which listings were shown, whether a clarification is pending. That lets it tell apart turns that look similar. For example, "what about one with a balcony?" is a change to the search, while "does it have a balcony?" is a question about a shown listing.

**Clarification is not a fifth action.** It is a shared short-circuit that any branch can take when the system should ask rather than guess:
- the router finds the turn genuinely ambiguous;
- a reference such as "the third one" does not match anything that was shown;
- a search lacks required context, for example no dates.

A pending clarification is carried into the next turn, so a short answer like "the first one" is interpreted as a reply to the question asked.

## Two kinds of state: `SearchRequest` and `ShownResultSet`

Two separate objects carry state across turns, because they answer different questions.

- **`SearchRequest`: what the user currently wants.** City, dates, guests, budget, and typed constraints with priorities (must-have or nice-to-have). It changes only through deterministic state transitions.
- **`ShownResultSet`: what the user was actually shown.** A snapshot of the listings returned by the latest executed search, with stable result identities and the listing data needed for follow-up questions.

Keeping them apart avoids a common failure of chat-based assistants: answering a follow-up about "the first one" against a re-run or re-ranked search instead of the list the user is looking at.
- A new search replaces the shown-result snapshot. Read-only turns leave it untouched.
- When the router interprets a reference like "the second one", the identity it proposes is checked deterministically against `ShownResultSet` before anything is answered.

## The LLM proposes, deterministic code applies

LLM output never becomes state directly.

- **`START_SEARCH`:** an LLM extracts the user's intent into a typed structure, and deterministic code builds the `SearchRequest` from it. Missing required context such as city or dates leads to a clarifying question, not a silent default.
- **`UPDATE_SEARCH`:** the LLM proposes a **patch**, not a replacement state. A patch is a set of explicit operations: set or clear the city, dates or guests; add or remove constraints; set or clear filters such as the budget; add or remove property types. Deterministic code validates the patch and applies it to the existing `SearchRequest`, so unrelated parts of the search cannot be lost or rewritten by accident.
- **Ambiguous values become questions, not guesses.** For example, a budget given without "per night" or "for the whole stay" triggers one clarifying question.
- **Validation of LLM-resolved identities.** Any listing identity an LLM produces is checked against real state before it is used.

## Matching: structured first, LLM evidence only when needed

Each requirement in the search is checked against each retrieved listing in two stages.

1. **Structured matching.** If the requirement maps to a structured listing field (amenities, property type, bedrooms, price, occupancy), it is decided by rules over that field. No LLM is involved.
2. **Textual evidence fallback.** Only requirements that the structured matcher cannot resolve, such as "bright rooms" or "quiet location", go to an LLM. It reads the listing's free-text description and returns **evidence signals**: support, contradiction or insufficient evidence, with the quoted text. It does not return a verdict.

A separate deterministic decision layer turns those signals into the final **`YES` / `NO` / `UNCERTAIN`** for each requirement:
- A `YES` from text is accepted only when the supporting quote is verified and is a direct statement or a measurement.
- Anything weaker stays `UNCERTAIN`.

The system is deliberately **open-world**: a requirement that cannot be confirmed is reported as "not confirmed", never as "absent". This is why, in the demo, a listing that says nothing about light is shown as *partially confirmed*, not removed.

## From matches to results

**Decision and ranking are rule-based:**
- A listing is excluded only on a confirmed mismatch: a failed must-have requirement, explicit negative evidence, or the wrong property type.
- The remaining listings are split into fully confirmed and partially confirmed matches, with fully confirmed shown first, and ordered deterministically.
- Unverified nice-to-have requirements are shown as *Not confirmed (optional)*.

**The response depends on the outcome type:**
- **Search results, general chat and clarifications** may be worded by an LLM. It works over an outcome that is already decided, and there is a deterministic fallback if the call fails.
- **Listing facts and notices** are rendered deterministically and **bypass the response LLM entirely**. A decided fact cannot be paraphrased into something different on its way to the user.

## Grounded listing follow-ups

When a user asks about something already shown, such as "Does the second one have parking?" or "Which of these has a balcony?", the question is not handed to a single LLM to answer. It goes through a short pipeline, and only two narrowly scoped steps use an LLM:

```mermaid
flowchart TD
    SRS[(ShownResultSet)] --> CS[Candidate Selection]
    CS --> FCE["Factual Constraint<br/>Extraction [LLM]"]
    FCE --> SM[Structured Matcher]

    SM -- "resolved" --> DV["Deterministic Verdict<br/>(YES / NO / UNCERTAIN)"]
    SM -- "unresolved" --> TES["Textual Evidence<br/>Signals [LLM]"]
    TES --> DV

    DV --> DR[Deterministic Factual Rendering]

    classDef state fill:#233042,stroke:#7c93b3,stroke-width:1.5px,color:#eef2f7;
    classDef llm fill:#33263f,stroke:#a889c9,stroke-width:1.5px,color:#f4eef9;
    classDef det fill:#1f3327,stroke:#7fae8f,stroke-width:1.5px,color:#eaf5ee;

    class SRS state;
    class FCE,TES llm;
    class DV,DR det;
```

1. **Candidate selection.** Candidates come from `ShownResultSet`. They are never re-derived or re-ranked here.
2. **Factual constraint extraction (LLM).** An LLM turns the question into one or more factual constraints. Its role is to interpret the question, not to answer it.
3. **Structured matching.** Each constraint is checked first against structured listing fields. If that resolves it, nothing else runs.
4. **Textual evidence signals (LLM).** Only unresolved constraints go to a second LLM call. It reads the listing text and returns evidence signals.
5. **Deterministic verdict and rendering.** Deterministic code reduces the signals to `YES` / `NO` / `UNCERTAIN` and renders the answer directly from that verdict.

### Example interaction

*Based on the bundled sample listings.*

> **👤 User:** I am looking for an apartment in Baku for these dates April 10–15. The apartment have to be with WiFi
>
> **🤖 Assistant:** I found 2 matching options:
> 1. **Sunny Central Apartment**: WiFi confirmed
> 2. **Modern Loft Apartment**: WiFi confirmed
>
> **👤 User:** Is the first one in a quiet location?
>
> **🤖 Assistant:** Sunny Central Apartment has a quiet location.

What happens on the second turn:
1. The router classifies it as `LISTING_QUESTION` and resolves "the first one" to a result ID, which is validated against `ShownResultSet`.
2. "Quiet location" has no structured field, so the listing's description ("Quiet street but still central") is passed to the evidence step.
3. The LLM reports supporting evidence. The `YES` verdict and the sentence the user sees are produced deterministically.

## Evaluation

Core components were evaluated separately against hand-labelled golden sets. All results below are **historical**: they were recorded on earlier versions of the system, and the pipeline has changed since. They have not been re-run on the current version and should not be read as its current quality.

| Area | What it measures | Result | Set | Status |
|---|---|---|---|---|
| Constraint extraction | Natural-language request → structured search constraints | F1 0.79; exact constraint-set match 0.80 | 166 cases | Historical (April 2026 version) |
| Constraint resolution | Listing evidence → `YES` / `NO` / `UNCERTAIN` per requirement | Accuracy 98/114 = 0.86; 0 critical YES↔NO flips | 120 cases attempted, 114 valid | Historical (April 2026 version) |
| Ranking & selection | Which eligible listings are surfaced and in what order | Top-1 101/103; 0 cases with an ineligible listing surfaced | 103 cases | Historical (April 2026 version) |
| End-to-end search decision | User request → YES / NO / UNCERTAIN claim and top result, full pipeline | Decision accuracy 28/49 = 0.57; critical false YES 6/25; false NO 5/24; top-1 acceptable 19/24 | 50 cases (49 scored, 1 invalid model response) | **Baseline before targeted fixes** (October 2026) |

**How to read the end-to-end row:**
- **What it is.** The first end-to-end run under a stricter decision contract, recorded to find failure patterns. It does not describe the current application. Gemini 2.5 Flash-Lite was used for every stage, the top 2 results were scored, and no provider failures occurred.
- **What changed after it.** Targeted fixes were made for date handling, confirmation of textual evidence, optional requirements, budget scope and area measurements. No new end-to-end run has been recorded since.
- **Why part of the gap is conservative answers.** The golden labels are closed-world, while the system is open-world: it answers `UNCERTAIN` rather than `NO` when a listing is silent. Part of the gap is therefore conservative answers rather than wrong claims.

**Not covered by a scored evaluation:**
- The full `LISTING_QUESTION` flow is covered by unit tests and manual smoke runs. It does not have a dedicated scored evaluation yet.
- The project has an offline unit and multi-turn integration test suite that runs without network access or API keys. Tests check behaviour. They are not a quality metric and are not counted as evaluation above.

### Experimental router benchmark

The Conversation Router decides what every message is, so its quality, latency and cost affect every turn. A separate experiment, run with live calls to the Jev and Gemini APIs, compared three ways to implement it on the same labelled routing turns. **This was an experiment, not a production integration:** the application runtime uses the Gemini router, and Jev is not part of it.

**Three routing pipelines:**

| Pipeline | How it routes |
|---|---|
| Gemini 2.5 Flash router | The application's own router: one LLM call per message, with instructions describing the four actions and the clarification and reference rules. The output is JSON constrained by a Pydantic schema and is read directly as the route. |
| Gemini 3.5 Flash-Lite router | The same router and identical instructions, with a different model. |
| Jev 1.14.0 pipeline | The message and state are sent to Jev (TypeSafe AI) as a set of independent **multiple-choice questions**. A deterministic Python projection then combines the answers into a route. |

**How the Jev pipeline works:**
- **Which questions are asked** depends only on the structure of the state, never on the wording of the message:
  - what the action would be on its own;
  - which shown listing is meant, if results are shown;
  - whether the message reads as a search change or a question about the results, if both a search and results exist;
  - how an open clarification is resolved, if one is pending.

  A request contains between one and five questions.
- **The projection** fills each route field from the answers that apply to it, or from a fixed contract rule, and records where every value came from.
- **When answers contradict each other or leave a field undetermined,** it returns no route instead of silently picking one.

So the difference is in the interface: Gemini produces the whole decision in one structured output, while the Jev pipeline splits the decision into small closed questions and assembles the route in code.

**Dataset.** 139 labelled routing turns: 58 development and 81 holdout. Most were adapted from public hotel-booking dialogues (Taskmaster-2), and a smaller part are synthetic. The holdout was frozen before the published runs. Each turn is scored against a gold route: action, clarification status and reason, result scope, target listing, and resolution of a pending clarification.

**Results on the holdout (81 cases, one run per pipeline, November 2026):**

| Metric | Gemini 2.5 Flash router | Gemini 3.5 Flash-Lite router | Jev 1.14.0 pipeline |
|---|---:|---:|---:|
| Effective routing accuracy | 77/81 | 76/81 | 77/81 |
| No route returned | 0 | 0 | 3 |
| Router latency, p50 / p95 | 2.17 s / 6.58 s | 1.43 s / 1.78 s | 0.47 s / 0.83 s |
| Estimated API cost per 1,000 requests | $1.06 | $1.37 | $0.09 |

*Effective routing accuracy:* agreement with the gold route after the application's deterministic handling of certain routes. A turn without a returned route counts as incorrect.

On the 58 development cases, effective accuracy was 54/58 (Gemini 2.5 Flash), 51/58 (Gemini 3.5 Flash-Lite) and 55/58 (Jev).

**Limitations:**
- **Too few cases to rank the pipelines.** The sample is small and each pipeline was run once. On the holdout, accuracy differs by at most one case (one case ≈ 1.2 percentage points), and the pipelines miss different cases. No significance tests or confidence intervals are reported.
- **No clarification turns in the holdout.** All holdout cases have a resolvable gold route. Clarification and pending-clarification handling appear only in a small part of the development set.
- **Pipelines, not models.** The pipelines differ in interface, instructions, model and request size at the same time, so the results compare pipelines, not base models.
- **Latency.** Latency is client-side time for the routing step only, including network and provider queueing. It is not the time of a full assistant reply.
- **Cost.** Cost is **estimated** from provider-reported token usage and published prices. It is not a billed amount. The Gemini figures include implicit prompt caching as it occurred in the runs.
- **Incomplete outcomes.** What the application would do with a turn where the Jev pipeline returned no route was not evaluated.

**Takeaway.** At this sample size the three pipelines cannot be separated on routing accuracy. The Jev pipeline routed about 3–5× faster and at an estimated 11–19× lower API cost. Its trade-off is that, in 3 of 81 holdout cases, its answers did not combine into a route. The decomposition also makes every route field traceable to a specific answer or rule. On this dataset, a closed-question design with deterministic assembly reached the same accuracy range as structured output at much lower latency and estimated cost. The experiment does not show that one model or design is better in general.

## Engineering beyond the core flow

- **Failure handling.** When a pipeline stage fails, the turn returns a typed "processing unavailable" outcome instead of crashing. If the textual-evidence step fails, the requirement degrades to `UNCERTAIN` instead of a guess.
- **Observability.** Every turn produces a request-level trace: per-step latency, LLM calls, token usage where available, estimated cost, external calls and success or failure. Traces are written locally and explored in a Streamlit dashboard. This is local developer observability, not a hosted monitoring stack.
- **HTTP API.**
  - A thin FastAPI layer over the same turn-processing service, with in-memory sessions.
  - Usage limits are checked **before** any LLM call: per visitor, per day and concurrent turns.
  - The API only searches the bundled sample listings.
- **Listing sources.** Retrieval sits behind a common interface. Besides the bundled sample listings used for the demo, there are adapters for external providers (Apify and the LiteAPI sandbox).

## Limitations

- **Demo data.** The demo and the HTTP API run on bundled sample listings (fixture data), not on live inventory.
- **Historical metrics.** The evaluation results above come from earlier versions of the system. The end-to-end number is a pre-fix baseline.
- **No scored evaluation for listing questions.** `LISTING_QUESTION` factual resolution has unit and smoke coverage but no dedicated scored evaluation.
- **No post-generation check.** Search, chat and clarification replies are LLM-worded over already-decided outcomes, with a deterministic fallback, but there is no separate post-generation factual verifier.
- **Disabled soft-evidence pipeline.** An experimental pipeline for subjective preferences ("quiet", "good for remote work") is built but disabled in application traffic. It uses embedding-based evidence retrieval, evidence cleanup, and semantic verification, with offline comparisons between an LLM verifier and a DeBERTa NLI model. It has not been validated as a live decision path.
- **No production deployment.** Sessions are in memory and observability is local. The system is a working, tested prototype, not a production service.

## Tech stack

Python, Pydantic, Google ADK, Gemini (default) and Groq-hosted models, FastAPI, Streamlit, Astro + React (web front end), pytest.

## License and attribution

The materials in this repository are by **Leyla Mehtiyeva** and are licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). That covers the text of this README, the architecture diagrams and the demo recording. The full license text is in [`LICENSE`](LICENSE).

You may reuse and adapt them, including commercially, as long as you:

- credit Leyla Mehtiyeva as the author;
- link to the original repository: <https://github.com/leylamehtiyeva/booking-ai-showcase>;
- link to the license: <https://creativecommons.org/licenses/by/4.0/>;
- indicate if you made changes.

The license applies only to the materials published in this showcase repository. It does not cover the source code, prompts, data or any other part of the Booking AI System application, none of which is published here.
