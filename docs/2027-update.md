# 2027 update: choosing the target per workload

This hub points to the full per-cloud playbooks. This update adds the strategy layer that sits above them: in 2027 the question is no longer "which cloud do we move to" but "which workload goes where, and which ones deliberately stay". The inventory fields in `docs/INVENTORY.md` and the disposition logic behind `docs/REHOST.md` and `docs/REBUILD.md` are the inputs; the rules below are how to decide.

## 1. The 2027 decision table: AWS, Azure, or stay

Score every application, not the whole estate. The estate-level answer is a portfolio of these rows.

| Signal | Leans AWS | Leans Azure | Leans stay (one term) |
|--------|-----------|-------------|----------------------|
| Dominant OS / stack | Linux-heavy, mixed | Windows Server, SQL Server, .NET | Appliance-bound, no cloud path |
| License position | No Microsoft EA leverage | EA / Hybrid Benefit leverage | Contract already paid through the term |
| Data gravity | Data already in S3 or AWS analytics | Data in Microsoft 365 / Entra ecosystem | Training data too large to move before deadline |
| Team skills | AWS platform team in place | Azure platform team in place | No landing zone ready yet |
| Deadline fit | Wave fits before renewal date | Wave fits before renewal date | Wave cannot fit; price the renewal instead |

Rules that override the table:

- **Identity gravity wins ties.** If the company lives in Entra ID and Microsoft 365, Azure friction is lower for user-facing apps; if identity is neutral, decide on data gravity.
- **Never split an application across clouds** to satisfy a portfolio target. Dependencies documented in `docs/INVENTORY.md` move together or not at all.
- **Stay is a priced decision**, with a named renewal cost and a revisit date, recorded like any other disposition.

## 2. AI workload placement is its own decision

Do not let the general cloud choice silently decide where AI workloads land. Score them separately:

- **GPU availability and quota** in the target region beat list price. A cheaper cloud with no capacity is not cheaper.
- **Model access**: which managed model services the workload needs, and whether they are available in the required region with private networking.
- **Data gravity for training data**: training sets are the heaviest data most companies own. If the training corpus stays on-prem or in one cloud for legal or cost reasons, training lands next to it; inference can live elsewhere.
- **Egress math**: RAG and inference patterns move embeddings and prompts continuously. Price the data path, not just the compute.

## 3. Licensing deadlines are program risk, not procurement detail

- Put every relevant deadline (VMware renewal, Microsoft EA true-up, Oracle audit windows) on one program risk register with dates and owners.
- A deadline that a wave plan cannot meet converts into a **negotiation workstream**, started early, with the stay list as its scope.
- Record the assumption set in writing: core counts, portability terms, audit exposure. Strategy built on assumed license terms fails at the worst moment.

## 4. Data gravity decides more than compute does

- Inventory data by **weight and movement cost**, not only by application: backup archives, file shares, training corpora, log data.
- Data that cannot move before the deadline defines the stay list more honestly than application preference does.
- For AI specifically: embeddings and vector indexes are derived data and can be rebuilt at the target; source documents and training data cannot. Plan moves for the source, rebuilds for the derived.

## 5. How to run the decision

1. Extend `docs/INVENTORY.md` exports with three fields per application: license leverage, data weight (TB and egress class), AI role (training, inference, RAG, none).
2. Score with the table above in a workshop with platform, security, and finance in the room. One pass, decisions recorded, no re-litigation per wave.
3. Publish the resulting split (percent per target, stay list with prices) as the program baseline that the per-cloud playbooks then execute.
