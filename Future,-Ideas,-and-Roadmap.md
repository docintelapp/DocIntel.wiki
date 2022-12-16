Better documentation 😄 

## Features

- Notifications
- Gamification and badges
- Export template
- Statistics & trends (at least basic histograms and comparison with past year)
- Improved support of Synapse
  - Display pivot 2 & 3 - allow interactive pivots "à la" optic
  - synpase triggers for CIDR + URLs 
  - STORM Command interface
- Improved Processing Pipeline
  - OCR
  - Videos processing with whisper
  - NLP for extractions (e.g. persons and companies, techniques)
- Improved search experience
  - Saved searches (+ notifications and exports)
  - Personalized search results
  - Recent reports should be considered more relevant than older ones
- Related files
- Cronjob / triggers and automation (full vm)
- Modules/actions
  + add to git, upload to folder/ftp, send by mail
- rewrite tags with rewriting rules
  - remove ordered rule set + make it global
- hierarchical tags
- handling intel requirements
- support for writing reports
- public portals
- private messages/chat
- support for RFI 
- Hierarchical tags

## UI

- pdfjs reader (and readonly mode)
- highlight keyword in PDF when registering document
- better ui for tag filters
- better ui for registering tag
- blazor / signalr
- matrixes

## Backend

- save files on S3 buckets / minio
- encryption at rest
- rename tagfacet to facet
- rename importer/scraper --> feed/collector
- rename importrule --> rewriting rule
- service no longer connect to DB directly (allow for better distribution?)

## Integration & Third parties

- MISP & CEREBRATE Integration
- More importers
- API documentation and python client
- browser extension
- extract scraping to external service (like AIL, luckuloo or OSINTTracker)
- hashlookup, typo squatting
- modules (shodan, greynoise, malpedia, etc.)