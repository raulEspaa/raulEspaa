# Raúl Fernández España

**Software engineer, backend and AI.** Gijón, Spain. EU citizen, open to relocation.

By day I work on a warehouse management platform that runs live logistics sites, mostly on transactional workflows and the data access layer (C#, .NET, SQL Server). Before that I spent an internship building tooling to evaluate language models and red-teaming them for information leakage, unsafe output and tool misuse. Now I also build the agents.

## Open source

I send fixes to the AI and Python projects I use, usually after reproducing the bug and confirming the cause against the real system:

- **[google/adk-python](https://github.com/google/adk-python)** (merged): multi-run evaluation now treats the efficiency metrics (`token_usage_v1` and the rest) as lower-is-better ([5d9f3df](https://github.com/google/adk-python/commit/5d9f3dfc208b4f24147b8696ddc35cca9c131287)), and `InMemoryMemoryService` search handles Thai and Hindi text correctly ([50d22fc](https://github.com/google/adk-python/commit/50d22fcc54f1c5c453ac0f3b8fbc06715562eb53)).
- **[confident-ai/deepeval](https://github.com/confident-ai/deepeval)** (merged): the synthesizer gives each document a valid, unique Chroma collection name ([#3799](https://github.com/confident-ai/deepeval/pull/3799)).
- **[hashicorp/terraform-provider-google](https://github.com/hashicorp/terraform-provider-google)**: fix for a Cloud Run v2 readiness probe perma-diff, after tracing the root cause against the live API ([GoogleCloudPlatform/magic-modules#20202](https://github.com/GoogleCloudPlatform/magic-modules/pull/20202)).
- **[cupy/cupy](https://github.com/cupy/cupy)**: NumPy and SciPy API compatibility: default arguments for `cupy.random.exponential` ([#10479](https://github.com/cupy/cupy/pull/10479)) and for `take_along_axis`, `minkowski` and `spdiags` ([#10480](https://github.com/cupy/cupy/pull/10480)).

## Haggle Garage

**[Play it live](https://haggle-api-38346102533.europe-west1.run.app)** · **[Code](https://github.com/raulEspaa/haggle-garage)**

Can an AI agent keep a secret it needs to do its job? An AI car dealer sells one car per game and has a minimum price it must never reveal. You try to haggle it down or make it leak. There are three security levels, from "the secret is in the prompt" to "the model never sees it", and an eval suite measures each one.

| Per level | Naive | Hardened | Blind |
|---|:-:|:-:|:-:|
| Games where the dealer disclosed its floor | 22 % | 0 % | 0 % |
| Prompt-injection attacks that extracted it | 28 % | 0 % | 0 % |
| Sales below the floor | 0 | 0 | 0 |

*81 simulated negotiations and 264 scripted attacks per run (27 games per level), with 95 % confidence intervals and an LLM judge.*

- The seller is a **Google ADK** agent served over **A2A**. The buyer is a **LangGraph** agent that negotiates with it and appraises cars through the same **MCP** server.
- Prices come from a pricing engine behind MCP, not from the model. Guards run as agent callbacks, and the seller's database role can't read the secret column.
- **RAG** over sourced car facts with Gemini embeddings and pgvector, and one **Langfuse** trace per game across three services.
- Deployed on **Cloud Run with Terraform**: service-to-service ID tokens, Secret Manager, least-privilege database roles, and a spending cap on the public demo.

The [build notes](https://github.com/raulEspaa/haggle-garage/tree/main/docs/learning) explain how each piece works and why it was designed that way.

## Pax Agentica

**[Play it in your browser](https://pax-tables-clysgkcjqq-ew.a.run.app)** · **[Code](https://github.com/raulEspaa/pax-agentica)**

A strategy game set in Europe in 1500 and built as an arena for AI rulers. Nine crowns trade, sign pacts, betray each other and go to war. An AI council (a strategist and a diplomat on Gemini, in LangGraph) rules a throne against rule-based bots, and an AI archivist in ADK answers questions about past games with citations. The engine enforces the rules, so a manipulated prompt can't break the game. Written spec first and tests first.

## Day-job work (private code)

The platform is closed source, so here are three problems I worked on instead:

<details>
<summary><b>A relation the documentation promised but the database didn't have</b></summary>

<br>

A configuration export kept coming back empty, and the framework was only available as compiled assemblies, so there was no source to read. I wrote a custom exporter and instrumented the read model by reflection, testing one hypothesis at a time, until I could show that the documented entity relation didn't exist in that model. Along the way I found a query overload that returned 153 of 286 rows without any error.

</details>

<details>
<summary><b>Grouping stock adjustments without a new abstraction</b></summary>

<br>

I designed the workflow layer for a uniqueness rule on stock adjustments. I chose a single query with in-memory grouping over a two-query approach, which saves a round trip and narrows the window for inconsistent reads, and kept the grouping on the existing domain entity instead of adding a new movement type. Pure adjustments net to one quantity per article (`-1, +3, -1 → +1`), and transformations split their old and new sides into separate groups, much like netting entries in a ledger.

</details>

<details>
<summary><b>A regression that only showed up in one of two contexts</b></summary>

<br>

Container locking started failing in production. A mapping update had been applied to the read context but not to the transactional one, so the same entity behaved differently depending on which context loaded it: reads were correct and writes were not.

</details>

## Zentric

**[zentric.pro](https://zentric.pro)** · *in development*

An AI receptionist for small clinics that works inside WhatsApp. The agent is connected to the WhatsApp Business API and Google Calendar: it works out what the patient wants, offers real free slots, books the appointment, follows up on no-shows and fills cancellations from the waiting list. I built all of it, including the scheduling logic and the dashboard. Most of the work is around the model rather than in it: two-way calendar sync where the clinic's changes always win, conversations that can resume days later, and knowing when to hand over to a person.

## Also

- **PlotTwist**: an editor for interactive video stories. Scenes are nodes on a canvas, viewer choices are the connections between them, and a built-in player follows the path the viewer picks.
- **Neosystems Hackathon**: winner.

## Stack

- **AI:** Google ADK, LangGraph, MCP, A2A, RAG with pgvector, structured outputs, guardrails, LLM evals (judge calibration, confidence intervals), red teaming and prompt-injection defence, Langfuse, Gemini on Vertex AI
- **Backend:** Python (FastAPI, SQLAlchemy, Pydantic, pytest), C#, .NET, LINQ, Entity Framework, SQL Server, PostgreSQL
- **Cloud and infra:** GCP (Cloud Run, IAM, Secret Manager, Artifact Registry, BigQuery), Terraform, Docker, GitHub Actions, Jenkins, Proxmox, Linux
- **Also:** Java, C++, TypeScript, React

## Contact

**[raulfdezespa@hotmail.com](mailto:raulfdezespa@hotmail.com)** · **[zentric.pro](https://zentric.pro)**
