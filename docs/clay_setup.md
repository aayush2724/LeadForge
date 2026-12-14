# Clay integration architecture

Clay can enrich privately supplied, authorized company records using BuiltWith, Crunchbase, hiring and public organization signals. The normalized column contract is documented in ../data/SCHEMA.md.

Historical table exports and screenshots are excluded from the source recovery because they contain or may contain personal contact details. No historical table identifiers or contact rows are required to preserve the architecture.

No remote integration was executed during recovery. Any future import, enrichment or export requires owner approval, verified credentials and a separate privacy review. Never upload the synthetic .invalid fixtures to enrichment providers.
