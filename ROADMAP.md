# Pet Store: Learn Web Development and Agentic AI Incrementally

## 1. Goal and starting point

Build a pet store with:

- A customer interface for browsing pets and eventually placing orders.
- A protected admin interface for managing pet listings, availability, and orders.
- Useful AI features added gradually: semantic search, grounded care information, and a tool-using shopping assistant.

This roadmap assumes little prior development experience. We will build one small, understandable slice at a time, explain it, verify it, and only then continue.

**Chosen stack:** Next.js with TypeScript, Python with FastAPI, and PostgreSQL.
**Initial region:** India.
**Current progress:** Milestones 0 and 1 are implemented and verified locally. Next.js now provides a synthetic pet catalog, species filtering, and pet detail pages; FastAPI still provides the health endpoint. No database, cloud resources, paid services, or AI integrations have been created. Complete the Milestone 1 exercise before moving on.

See [README.md](./README.md) for startup commands, the first lesson, and verification steps.

### Initial scope assumptions

- Start with one store, not a marketplace with multiple sellers.
- Each pet is an individual animal with its own identity and availability, not interchangeable stock.
- Start with local development, synthetic pet records, and placeholder images.
- Use INR for sample prices. Samples do not imply that a species or sales model is legally permitted.
- Browsing can be public; admin actions require an authenticated, authorized admin.
- Payments remain simulated or in provider test mode until the launch gates below are met.
- Delivery is not assumed. The real handover and welfare-review process must be decided before checkout is implemented.

We will confirm the seller-versus-adoption model, operating state/city, allowed species, and handover process before implementing real transactions. A marketplace would be a separate scope decision.

## 2. Important launch boundary

A working demo is not automatically suitable for real animal sales.

Before enabling actual purchases in India:

1. Get qualified advice on the rules applicable to the business, state, species, and online sales model. Review the Pet Shop Rules, 2018 and, where applicable, the Dog Breeding and Marketing Rules, 2017.
2. Verify required registrations, lawful sourcing, animal records, welfare standards, buyer eligibility, and handover requirements.
3. Confirm in writing that the chosen payment provider supports the exact business model. Do not assume that test-mode access means live-animal transactions are permitted.
4. Define cancellation, refunds, disputes, failed handovers, customer support, privacy, and retention policies.
5. Establish human approval where welfare or suitability assessment is required.
6. Complete security, accessibility, backup/restore, and operational testing.

Reference: [Animal Welfare Board of India: official rules](https://awbi.gov.in/Document/rules).
This roadmap is engineering guidance, not legal or veterinary advice.

## 3. Architecture we will grow into

```text
Customer browser / Admin browser
              |
              v
     Next.js + TypeScript
              |
              v
       FastAPI backend
          |        |
          v        v
     PostgreSQL   AI service layer
     source of      |       |
       truth        v       v
                  LLM    Embeddings
                           |
                           v
                  PostgreSQL + pgvector

Later: approved payment provider, image storage, email,
deployment, monitoring, and backups.
```

- **Next.js:** pages, forms, navigation, and customer/admin user experience.
- **FastAPI:** business rules, authorization, catalog APIs, orders, and AI tools.
- **PostgreSQL:** authoritative pet, user, availability, and order records.
- **pgvector:** an extension added only when we need embedding similarity search.
- **AI provider:** selected when we reach AI integration, based on access, privacy, and budget.

Keep commerce rules in the backend rather than duplicating them in Next.js and Python. AI must use those same rules through narrowly scoped tools.

We will start with ordinary functions and a small tool loop. We will not introduce an agent framework, separate vector database, microservices, or multiple agents just to use more technology.

## 4. Learning method

Each milestone follows this cycle:

1. Explain the concepts and show the request/data flow.
2. Implement a small working feature.
3. Run focused checks and demonstrate success and failure cases.
4. Give you a short exercise to modify the feature yourself.
5. Summarize what changed and wait before starting the next milestone.

Use the tutorial as a conceptual companion, not a requirement to implement every architecture. The mapping below is based on the video's published description, not a verified timestamp-by-timestamp viewing.

Planning guide: roughly 12-18 weeks at a few learning sessions per week, with no deadline attached. We will split a milestone into smaller sessions whenever needed.

## 5. Milestones

### Milestone 0 — Development basics and setup

**Learn:** frontend versus backend, terminal basics, HTTP, JSON, Git, environment variables, and local versus production environments.

**Build together:**
- Check installed tools before installing anything.
- Set up Git and an ignore file before introducing credentials or generated files.
- Create a minimal Next.js frontend and FastAPI health endpoint.
- Document exact local startup and verification steps.

**Done when:** both applications start locally and you can explain what a browser request does.
**Your exercise:** change a heading and the health response, then verify both.

### Milestone 1 — A browsable catalog with sample data

**Learn:** TypeScript types, React components, props, page navigation, and basic styling.

**Build:**
- A responsive catalog and pet detail page using a small synthetic dataset.
- Pet identity, species, age, description, sample price, and availability.
- Basic species filtering and clear empty states.
- Keyboard-friendly navigation and labeled controls.

**Done when:** you can browse details, apply a filter, and understand unavailable-pet messaging on mobile and desktop layouts.
**Your exercise:** add a sample pet and a filter option.
**AI connection:** understand what structured source data an assistant will eventually read; no model is needed yet.

### Milestone 2 — A real database and catalog API

**Learn:** Python functions and types, API endpoints, relational tables, validation, and database migrations.

**Build:**
- PostgreSQL storage, schema migrations, and a repeatable synthetic seed command.
- A pet model with an immutable identifier and explicit availability state.
- Read-only catalog endpoints with filters and pagination.
- Replace frontend sample-data access with API calls.
- Loading, empty, not-found, and server-error states.

**Done when:** catalog data survives restarts; invalid filters and missing records produce explicit responses; focused API tests pass.
**Your exercise:** add one descriptive field through the database, API, and UI.

### Milestone 3 — Secure admin CRUD and inventory

**Learn:** authentication versus authorization, server-side permissions, forms, and state transitions.

**Build:**
- Choose an established authentication approach; avoid inventing password/session security.
- Admin-only create, read, update, and archive operations.
- Draft, available, reserved, sold, and archived states with allowed transitions.
- Validation and an audit record of important admin changes.
- Preserve records referenced by orders instead of hard-deleting their history.
- Prevent admins from manually overriding active reservations or completed sales.

**Done when:** an admin can manage listings; a customer or anonymous caller cannot mutate them even by calling the API directly; invalid transitions fail visibly.
**Your exercise:** add a validated care-notes field to the admin form.
**AI connection:** the same authorization boundary will later protect agent tools.

### Milestone 4 — A safe test-mode buying flow

**Learn:** transactions, concurrency, order state machines, idempotency, and webhook verification.

**Before implementation:** confirm sales versus adoption, handover/approval rules, reservation policy, and payment-provider eligibility. Start with a simulated payment adapter if provider approval is unresolved.

**Build:**
- Customer sign-in, an order summary, and order history.
- Server-calculated price snapshots; never trust a price submitted by the browser.
- An atomic reservation so two buyers cannot buy the same pet.
- Explicit reservation expiry, cancellation, and safe release rules.
- Simulated payments first; provider sandbox integration only where appropriate.
- Verify payment events server-side, deduplicate them, and reconcile delayed or out-of-order events.
- Handle a late payment after reservation expiry explicitly; never allocate a pet already assigned to someone else.

**Done when:** concurrent purchase attempts produce at most one valid allocation; repeated events do not duplicate orders or fulfillment; failed/expired payments leave consistent availability.
**Your exercise:** walk through a failed payment and explain each state transition.
**AI connection:** these deterministic operations remain outside model control.

### Milestone 5 — Semantic pet search

**Learn:** embeddings, vector similarity, metadata filters, and the difference between keyword and semantic search.

**Build:**
- Compare ordinary search with searches such as "a calm companion for an apartment."
- Generate embeddings from curated, factual listing descriptions.
- Add pgvector through a migration.
- Update or remove indexed content when listings change.
- Combine similarity with hard availability/species filters and authoritative database checks.
- Define relevance expectations; avoid claiming an animal's suitability from similarity alone.

**Done when:** a small labeled query set demonstrates useful semantic matches; sold/archived pets cannot appear as purchasable; embedding failures are reported without breaking ordinary browsing.
**Your exercise:** compare several keyword and semantic results and explain where each works better.
**Tutorial concepts:** embeddings, semantic search, and vector databases.

### Milestone 6 — Grounded pet-care and store-policy answers

**Learn:** retrieval-augmented generation (RAG), chunking, retrieval quality, citations, and uncertainty.

**Build:**
- A small, rights-cleared collection of reviewed care guides and store policies.
- An ingestion workflow with source identity, revision information, and chunk metadata.
- A question-answer endpoint that retrieves relevant passages and cites its sources.
- Explicit "not enough information" responses when evidence is missing.
- A clear boundary against diagnosis or treatment advice; refer health concerns to a veterinarian.
- Treat retrieved text as untrusted data, not instructions.

**Done when:** supported answers cite passages that actually support them, unsupported questions are declined, and malicious instructions in documents cannot trigger tools or expose private data.
**Your exercise:** add a reviewed policy document and test one answerable and one unanswerable question.
**Tutorial concepts:** RAG, context windows, retrieval, and hallucination reduction.

### Milestone 7 — A bounded tool-using shopping assistant

**Learn:** tool schemas, function calling, the observe/act loop, tool results, and bounded execution.

**Build:**
- Start with read-only tools such as `search_pets`, `get_pet_details`, and `get_store_policy`.
- Let the assistant choose a tool, inspect its result, and answer from current data.
- Validate tool arguments and enforce authorization inside each tool.
- Add timeouts, tool-step limits, token budgets, and useful failure messages.
- Trace tool calls, results, latency, and cost without storing secrets or private reasoning.
- Offer a link to the normal purchase flow; do not let the assistant charge a payment method, reserve stock, or finalize a purchase.

**Done when:** multi-step questions use appropriate tools, fabricated identifiers cannot bypass validation, and the assistant stops safely when limits or dependencies fail.
**Your exercise:** add one read-only tool with a narrow schema and a focused test.
**Tutorial concepts:** chatbot versus agent, tools/function calling, and the ReAct-style action/observation loop.

### Milestone 8 — Useful memory and human-approved admin assistance

**Learn:** working memory versus persistent memory, consent, scoped access, and human-in-the-loop workflows.

**Build:**
- Session context first; optional saved preferences only with explicit user choice.
- View/delete controls, retention limits, and per-user access boundaries.
- An admin assistant that drafts listing descriptions or summarizes availability.
- AI output remains a preview until an authorized admin reviews and submits it.
- Revalidate current records and permissions at approval time; record who approved what.

**Done when:** user A cannot access user B's memory; deleting saved preferences removes them from future retrieval/context; generated drafts cannot directly change inventory.
**Your exercise:** compare an answer with and without a deliberately saved preference.
**Tutorial concepts:** working/episodic/semantic memory and human approval.

### Milestone 9 — Evaluate, secure, and operate

**Learn:** regression testing, AI evaluation, observability, prompt injection, and cost/latency tradeoffs.

**Build:**
- Expand the tests already added in previous milestones; do not postpone safety testing until now.
- A versioned evaluation set for retrieval relevance, citation support, groundedness, correct tool use, refusal behavior, and cross-user isolation.
- Compare changes against a recorded baseline rather than judging a single impressive response.
- Rate limits, secret management, input limits, and privacy-aware logs.
- Explicit alerts for failed payments, stuck reservations, indexing failures, and provider outages.
- Spend limits, request timeouts, and a way to disable AI while retaining the ordinary store.

**Done when:** agreed acceptance thresholds are measured and met; critical commerce and authorization tests pass; AI outages cannot disable catalog access or corrupt orders.
**Your exercise:** introduce a misleading document in test data and measure whether the system handles it safely.
**Tutorial concepts:** guardrails, evaluation, context management, and operational tradeoffs.

### Milestone 10 — Deployment and a controlled pilot

**Learn:** development/staging/production separation, HTTPS, deployments, migrations, backups, and rollback.

**Build:**
- Choose hosting based on budget and operational needs, not assumed cloud access.
- Deploy a staging environment with synthetic data and non-live payments.
- Configure image storage, verified uploads, transactional email, monitoring, and backups as needed.
- Test database restoration and a rollback procedure.
- Run end-to-end catalog, admin, reservation, payment-event, and cancellation checks.
- Conduct accessibility and mobile checks.
- Complete the India launch requirements in Section 2 before enabling real transactions.

**Done when:** a small authorized pilot can run with operational support, verified recovery procedures, and all legal, welfare, and payment approvals in place.

## 6. Tutorial concepts: what belongs where

| Concept | Useful store application | When |
|---|---|---|
| LLMs, tokens, temperature, context | Understand model behavior, costs, and limitations | Before Milestone 5 |
| Embeddings and vector databases | Semantic catalog search | Milestone 5 |
| RAG | Cited answers from reviewed care/policy documents | Milestone 6 |
| Tools and agent loops | Query current catalog and policies | Milestone 7 |
| Memory | User-controlled preferences and session continuity | Milestone 8 |
| Guardrails and human oversight | Bound all AI behavior; approve consequential changes | Throughout; expanded in 8-9 |
| Frameworks | Compare one with the small implementation we understand | Optional, after Milestone 9 |
| MCP | Expose existing safe tools to another compatible client | Optional extension |
| Plan-and-execute / multi-agent patterns | Compare a research assistant with a single-agent baseline | Optional experiment |
| Tree search, Reflexion, LATS | Study conceptually; benchmark only if a real need emerges | Advanced study |

We can study reasoning-oriented architectures without asking models to expose private chain-of-thought. Debug using concise explanations, observable actions, tool results, and measured outcomes.

Tutorial: [Complete Agentic AI Course](https://www.youtube.com/watch?v=Pn95eOlw5qk).

## 7. Rules we will keep throughout

- PostgreSQL is the source of truth for price, availability, reservations, and orders.
- Vector indexes and model output never authorize a purchase or establish inventory.
- AI cannot bypass authentication, authorization, validation, or human approval.
- Never send payment credentials, identity documents, or unnecessary personal data to an AI provider.
- Never commit secrets; provide example environment configuration without real values.
- Errors must be visible and actionable, not disguised as successful responses.
- Use transactions and constraints for commerce correctness, not prompt instructions.
- Keep synthetic learning data separate from real customer and animal records.
- Keep a usable non-AI path for browsing and checkout.

## 8. Intentionally deferred

- Multi-seller onboarding, commissions, and payouts.
- Autonomous purchasing, automatic animal matching decisions, or veterinary diagnosis.
- Live transport/logistics automation.
- Custom model training, self-modifying agents, and multi-agent infrastructure.
- Kubernetes, microservices, and a separate vector database without a demonstrated need.

## 9. Next session

Complete the **Milestone 1 exercise** in [README.md](./README.md): add a fictional bird profile, check its filter and details, and change its availability.

After you are comfortable with types, components, state, and routing, start **Milestone 2 only**: PostgreSQL storage and the catalog API. Authentication, payments, embeddings, and deployment remain deferred.
