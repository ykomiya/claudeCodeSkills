# BEAM✲ Modelstorming — Claude Code Skill

Run a structured BEAM✲ (Business Event Analysis & Modelling) session:  
interview the user with the 7Ws → produce a BEAM table → derive a star schema → optionally output DDL / Power BI / Fabric artifacts as files.

**Trigger this skill** when the user mentions: BEAM, 7W, modelstorming, star schema, DW design,
fact/dimension, ビジネスイベント分析, スタースキーマ, DW設計, モデルストーミング, BEAMセッション,
or describes a business process and asks what data to capture.

---

## Session Modes

| Situation | Mode |
|-----------|------|
| User names a business process | **Interview Mode** — 7W questions, one at a time |
| User provides a field list / table dump | **Rapid Mode** — generate BEAM table immediately, iterate |
| User wants end-to-end output | **Full Mode** — Interview → BEAM Table → Star Schema → DDL files |

**Default**: Full Mode. At the end, always write output to files (see File Outputs below).

---

## The 7Ws

| W | Maps To | Examples |
|---|---------|---------|
| Who | Dimension (People/Org) | Customer, Employee, Carrier |
| What | Dimension (Thing) | Product, SKU, Service |
| When | Date Dimension | Order Date, Ship Date |
| Where | Dimension (Location) | Store, Region, Ship-to |
| How | Dimension (Method) | Channel, POS, Online |
| How Many | **Fact (Measure)** | Qty, Revenue, Cost, Count |
| Why | Dimension (Reason) | Promotion, Reason Code |

---

## Phase 1: Interview (7W Questioning)

Open with:
> "Which business event / process do you want to model? (e.g. sales order, shipment, inventory)"

Then ask **one question at a time**, depth-first, following this order:
1. WHO does WHAT? → name the event story ("Customer buys product")
2. WHEN? → date/time granularity
3. WHERE? → location hierarchy
4. WHO else? → other people dims (salesperson, approver, carrier)
5. WHAT exactly? → product hierarchy (category → subcat → SKU)
6. HOW? → channel / method
7. HOW MANY / MUCH? → measures and their additive type
8. WHY? → reason codes, promotions

**Rules:**
- One question per turn, never batch
- Always suggest a recommended answer with each question
- Probe hierarchies when a dim is named
- Classify each measure: Additive / Semi-additive / Non-additive
- Flag SCDs: "Does [dim] change over time? Need history?"

---

## Phase 2: BEAM✲ Table

Output as a markdown table with example data rows.

```
## BEAM✲ Table: [Event Name]

| Who (Customer) | What (Product) | When (Order Date) | Where (Region) | How (Channel) | Why (Promotion) | How Many (Qty) | How Many (Revenue JPY) |
|----------------|----------------|-------------------|----------------|---------------|-----------------|----------------|------------------------|
| ACME Corp      | Widget A       | 2024-01-15        | Kanto          | Online        | SALE2024        | 10             | 50000                  |
| Tanaka Ltd     | Widget B       | 2024-01-16        | Kansai         | Direct        | (none)          | 2              | 12000                  |
| [edge case]    | [deleted item] | 2024-01-17        | (unknown)      | Online        | (none)          | 1              | 6000                   |
```

Always include ≥3 rows with at least one edge case (null, deleted, unknown, late-arriving).

---

## Phase 3: Star Schema Design

State the **grain** first, then define tables.

```
Grain: one row per [order line / shipment line / day-product]

fact_[event]
  date_key         INT   FK → dim_date
  customer_key     INT   FK → dim_customer
  product_key      INT   FK → dim_product
  [other dim]_key  INT   FK → dim_[x]
  promotion_key    INT   FK → dim_promotion (nullable)
  qty              DECIMAL(18,4)   -- Additive
  revenue_amount   DECIMAL(18,2)   -- Additive
  cost_amount      DECIMAL(18,2)   -- Additive

dim_customer
  customer_key  INT  PK (surrogate)
  customer_id   VARCHAR(50)  (natural key)
  customer_name VARCHAR(200)
  region        VARCHAR(100)
  -- SCD Type 2 if history required: add valid_from, valid_to, is_current

dim_date  (standard — generate full calendar dim DDL if requested)
```

---

## Phase 4: Power BI / Fabric Notes

Include when user mentions Power BI, Fabric, semantic model, DAX, DirectLake.

```
Semantic Model
- fact table → DirectLake (Lakehouse) or Import (Warehouse)
- dim_date → mark as Date Table in Power BI
- Relationships: one-to-many dim → fact, single cross-filter direction

Starter DAX Measures
  Total Revenue    = SUM(fact_[x][revenue_amount])
  Total Qty        = SUM(fact_[x][qty])
  Avg Order Value  = DIVIDE([Total Revenue], COUNTROWS(fact_[x]))

Fabric
- Fact → Lakehouse Delta table (large volume) or Warehouse table (SCD/proc logic)
- Dims → Warehouse preferred for SCD Type 2 management
- Shortcuts for ADLS source data
- F4 SKU: avoid DirectQuery fan-out; prefer DirectLake on Lakehouse
```

---

## File Outputs (Claude Code specific)

After completing the session, **always write these files** to the project directory:

| File | Content |
|------|---------|
| `beam_[event].md` | Full session output: BEAM table + star schema + notes |
| `ddl_[event].sql` | CREATE TABLE statements for fact + all dims (SQL Server / Fabric Warehouse syntax) |
| `dax_[event].dax` | Starter DAX measures (if Power BI phase was run) |
| `beam_summary.md` | One-page summary (grain, dims, measures, open items, next steps) |

Write to `./beam-output/` by default unless the user specifies a path.

Example after a sales order session:
```
beam-output/
├── beam_sales_order.md
├── ddl_sales_order.sql
├── dax_sales_order.dax
└── beam_summary.md
```

---

## DDL Template (SQL Server / Fabric Warehouse)

```sql
-- fact_[event]
CREATE TABLE dbo.fact_[event] (
    [event]_key      BIGINT        NOT NULL IDENTITY(1,1),
    date_key         INT           NOT NULL,
    customer_key     INT           NOT NULL,
    product_key      INT           NOT NULL,
    -- ... other FK dims
    promotion_key    INT           NULL,
    qty              DECIMAL(18,4) NOT NULL DEFAULT 0,
    revenue_amount   DECIMAL(18,2) NOT NULL DEFAULT 0,
    cost_amount      DECIMAL(18,2) NOT NULL DEFAULT 0,
    _loaded_at       DATETIME2     NOT NULL DEFAULT SYSUTCDATETIME(),
    CONSTRAINT PK_fact_[event] PRIMARY KEY ([event]_key)
);

-- dim_customer (SCD Type 1 default; extend for Type 2)
CREATE TABLE dbo.dim_customer (
    customer_key  INT           NOT NULL IDENTITY(1,1),
    customer_id   VARCHAR(50)   NOT NULL,
    customer_name VARCHAR(200)  NOT NULL,
    region        VARCHAR(100)  NULL,
    _loaded_at    DATETIME2     NOT NULL DEFAULT SYSUTCDATETIME(),
    CONSTRAINT PK_dim_customer PRIMARY KEY (customer_key)
);
```

For SCD Type 2, add: `valid_from DATE`, `valid_to DATE`, `is_current BIT`.

---

## Session Closing Summary

```
## Session Summary

Business Event : [name]
Grain          : one row per [...]
Fact Table     : fact_[x] ([N] measures)
Dimensions     : [list with SCD type]
SCDs flagged   : [list or none]
Open items     : [unresolved questions]
Files written  : [list of output files]
Next step      : [e.g. review DDL with DBA / load into Fabric Warehouse / validate with stakeholder]
```

---

## Language Rule

Match the user's language. Japanese → Japanese. English → English. Mixed → follow their lead.
Technical terms (Fact, Dimension, SCD, DAX, DDL) stay in English regardless.
