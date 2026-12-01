# Semantic model metadata check

A single static page. No server, no build step, nothing is uploaded: the check runs in the visitor's browser.

Choose or drop a Power BI Project (`.pbip`) folder (or just its `.SemanticModel` folder).
Save a `.pbix` as a `.pbip` project first: File > Save as > Power BI Project (.pbip).

## Where the owner and tags come from
Everything is read from the project files. Power BI has no tags like Databricks, but a model carries
annotations, which work the same way. Add them in Tabular Editor (Model > Annotations) or in
`definition/model.tmdl`:

    model Model
        annotation Owner = priya.nair@company.com
        annotation Steward = data-stewards@company.com
        annotation Domain = Sales
        annotation SensitivityLabel = Internal
        annotation data_product = 1

| Databricks | Power BI |
|---|---|
| tags | annotations on the model (or on every table) |
| `data_product` tag, 1 = thorough, otherwise normal | annotation `data_product = 1`, or `Endorsement` = Certified / Master data |
| owner tag | annotation `Owner` (and `Steward`) |
| comment | the `///` description above each object |
| primary / foreign key | key column flag, relationships |
| view definition | measure DAX |

Nothing is read from the Power BI service. A missing tag is reported as not found, which fails the rule.

## The six checks
- **Standard check** (no `data_product = 1`): table, measure and column descriptions (D1 to D3), Owner tag (O1), required tags (T1).
- **Strict check** (`data_product = 1`): all 13 rules, adding keys and grain (K1, K2), relationships (R1, R2), steward tag (O2), approved tag values (T2) and measure definitions (V1, V2).

Poor, Middle or Good, then the next step: draft, ask the owner, nothing, or blocked (no usable Owner tag).

## Publish with GitHub Pages
1. Create a repository and upload `index.html` to the main branch.
2. Settings > Pages > Build and deployment > Deploy from a branch > main > / (root) > Save.
3. After a minute the page is live at `https://<owner>.github.io/<repo>/`.

## Change the rules
Everything is in `DEFAULT_CFG` at the top of the first script block of `index.html`: the coverage limits (60% and 90%),
per-domain limits, minimum description lengths, the annotation names that count as Owner, Steward, Domain and so on,
the required tags, and the approved values. One function per rule is in `RULE_FUNCS`.
