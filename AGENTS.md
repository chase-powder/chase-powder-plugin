# Chase Powder development

- Start with [current status and next steps](docs/STATUS.md). Use the [product brief](docs/PRODUCT-BRIEF.md) for product intent and the [brand guide](docs/brand/CHASE-POWDER-BRAND.md) as the source of truth for branding. Treat examples and proposed defaults as hypotheses until confirmed.
- Work from the root of this independent Git clone. GitHub is the shared source of truth. Keep instructions and examples portable across machines, and keep credentials, personal watch configurations, and local state out of Git.
- Reuse the search workflow across hosts. Verify platform and data-provider claims against primary documentation and test them on the relevant surface before promising support. Record versions, sources, and test results with the work.
- Make reversible implementation choices within the agreed scope. Bring consequential product, architecture, licensing, and distribution decisions to the product owner.
- Keep commits focused on one logical change. Stage individual file paths with `git add -- <file> ...` and use `git add -p` for mixed changes within a file. Review the staged diff before committing.
- At a meaningful checkpoint, update status with what changed, what was verified, blockers, and the next action. Record durable decisions in the governing document or link to the GitHub issue or pull request that explains them. Put transferable work on a GitHub branch or in a draft pull request when authorized.
