# Google AI Studio prompt — 01 Initial setup

Copy the text below into the project with repository files available. If it cannot read files, attach the required docs and ask it to confirm their content. Keep Git as source of truth.

---

Act as senior mobile architect, developer and UI/UX designer. Read PROJECT_CONTEXT.md, AGENTS.md, README.md, DECISIONS.md, IMPLEMENTATION_STATUS.md and the architecture documents; use linked module docs as needed. Inspect the existing repo and do not overwrite anything.

This is a production-oriented, scalable Android and iOS multi-outlet app: 3 restaurants, 1 lighting store, 3 garment shops initially, approximately 80% food / 20% retail. POS controls dynamic outlet details, promotions, vouchers, banners, retention, CR Residence Club and CR Coins. Do not invent API contracts. Only provided exact method/path is administrative and MUST NOT be callable from customer app.

First return: (1) existing repo assessment, (2) proposed mobile architecture and native release strategy, (3) suggested folder structure and dependencies with rationale, (4) public/customer/admin data boundaries, (5) design and API integration plan, (6) phase roadmap, risks and decisions requiring my approval. Confirm which docs you were able to read. If missing report the exact file. Do not implement yet, choose stack unilaterally, modify production systems or call real endpoints. Wait for approval.
