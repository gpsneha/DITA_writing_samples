# Enterprise Warehouse Goods Movement User Guide (DITA 1.3)

A structured technical documentation sample built in **DITA 1.3 XML** using **Oxygen XML Editor**, demonstrating modular topic-based authoring, single-sourcing, and content reuse for an enterprise inventory management application (**ApexERP Inventory**).

---

## Project Overview

This documentation suite guides warehouse operators and supervisors through core inventory transactions—receiving vendor stock, reconciling physical cycle counts, and troubleshooting posting validation errors.

* **Target Audience:** Warehouse Operators, Inventory Supervisors, and ERP Support Analysts
* **Authoring Standard:** OASIS DITA 1.3 (Concept, Task, and Reference information types)
* **Authoring Tool:** Oxygen XML Editor
* **Key DITA Features:** `keydef`/`keyref` variable management, `conref` content reuse, semantic UI markup (`<uicontrol>`, `<codeph>`), and audience profiling (`audience="supervisor"`)

---

## Repository Structure

```text
warehouse-goods-movement/
├── warehouse-goods-movement.ditamap
├── reuse/
│   └── common-components.dita
├── topics/
│   ├── what-is-goods-movement.dita
│   ├── post-goods-receipt.dita
│   ├── approve-stock-adjustment.dita
│   └── movement-types-reference.dita
├── out/
│   ├── html5/
│   │   └── index.html
│   └── pdf/
│       └── ApexERP-Warehouse-Goods-Movement-Guide.pdf
└── README.md
```

---

## DITA Architecture & Content Reuse

To avoid duplication and simplify product rebranding or policy updates, this project separates reusable components from topic-specific content:

1. **Variable Management (`keydef` / `keyref`):**
   * Product and module names (`ApexERP Inventory` and `Goods Movement`) are defined once in `warehouse-goods-movement.ditamap` using `<keydef>` elements and referenced dynamically across all topics via `<keyword keyref="..."/>`.
2. **Component Reuse (`conref`):**
   * Standardized system prerequisites and compliance warnings (such as purchase order verification rules and irreversible posting cautions) are stored in `reuse/common-components.dita` and embedded into multiple task topics via `conref`.
3. **Strict Information Typing (Concept–Task–Reference):**
   * **Concept (`what-is-goods-movement.dita`):** Explains Goods Receipts (GR), Goods Issues (GI), Transfer Postings (TP), and stock statuses.
   * **Task (`post-goods-receipt.dita`, `approve-stock-adjustment.dita`):** Uses imperative `<cmd>` steps, `<prereq>`, `<result>`, and worked `<example>` blocks.
   * **Reference (`movement-types-reference.dita`):** Organizes three-digit movement codes (`101`–`702`) and validation error codes (`M7-021`, `M7-064`, `M7-053`) into scannable lookup tables.
4. **Role-Based Profiling Readiness:**
   * `approve-stock-adjustment.dita` is tagged with `audience="supervisor"`, enabling conditional `.ditaval` filtering to generate role-specific guides for Warehouse Operators versus Warehouse Supervisors.

---

## How to Build & Preview

1. Open `warehouse-goods-movement.ditamap` in **Oxygen XML Editor** (DITA Maps Manager) or any **DITA Open Toolkit (DITA-OT)** environment.
2. Run **Validate and Check for Completeness** to verify all `keyref` and `conref` links resolve cleanly.
3. Apply a transformation scenario (**DITA Map HTML5** or **DITA Map PDF - based on HTML5 & CSS**) to generate end-user deliverables.

---

## Technical Writing Standards Applied

* **Active, Imperative Voice:** Every procedural step begins with a direct action verb (*Open*, *Select*, *Enter*, *Confirm*).
* **Functional Short Descriptions:** Each `<shortdesc>` summarizes the topic's scope and outcome for search previews and link summaries.
* **Semantic Inline Elements:** Distinguishes on-screen UI controls (`<uicontrol>`) from system codes, document numbers, and movement types (`<codeph>`).
