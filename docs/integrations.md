# Integration and restoration notes

The Python enrichment modules use Apollo, GitHub, Crunchbase, SerpAPI and job-board HTTP interfaces as data sources. Responses are parsed as data; no inspected response-to-exec path was found. These modules remain capable of network requests and local data writes and are not approved for execution by the source review.

The n8n export workflows/leadforge_pipeline.json is temporarily excluded. It was inactive and manually triggered, but 11 embedded JavaScript snippets had unmatched trailing braces, and one node referenced a machine-specific working directory. Before restoration, use an explicit owner-configured absolute project directory, remove malformed braces, retain a manual trigger and inactive state, restrict command execution to reviewed scripts, remove instance identifiers and independently validate every node without importing the historical export into a live instance.

All original CSV datasets, XLSX, PNG assets, logs and data run reports are excluded. Restore only independently reviewed, owner-authorized assets. The frontend does not reference the excluded hero.png in its inspected candidate source, so no replacement image is necessary. Its favicon reference is corrected to the existing reviewed favicon.svg.

Before any branch publication, confirm repository-specific Actions is disabled, inspect webhooks and environments, and inspect all relevant hosting accounts and Render Blueprints including autoSync. Accessible metadata found no LeadForge-linked Render service or Blueprint and no Vercel repository match; this is limited to the connected account/workspace scope.
