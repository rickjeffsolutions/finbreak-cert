# FinBreak Cert
> The last movement certificate you'll ever generate by hand

FinBreak Cert manages biosecurity zone declarations, inter-farm fish movement certificates, and disease event reporting for marine and freshwater aquaculture operations. It integrates directly with your monitoring infrastructure and vet workflows to produce regulator-ready documentation in under two minutes. The aquaculture industry is worth billions and it runs on WhatsApp threads and colour-coded spreadsheets — that ends now.

## Features
- Full biosecurity zone declaration lifecycle management, from initial designation through expiry and renewal
- Generates compliant movement certificates against 14 national aquatic animal health frameworks out of the box
- Native integration with sea lice monitoring logs and water temperature sensor feeds for automatic risk flagging
- Vet sign-off workflows with audit trail, timestamped to the second, court-admissible
- Disease event reporting that files directly to the regulator portal — no copy-pasting, no missed fields

## Supported Integrations
AquaManager, FishTalk Pro, SeaState API, Poseidon LIMS, TempoSense IoT, Salesforce, DocuSign, FishVet Online, AquaTrace NZ, NACA DataBridge, TideWatch Sensors, SpectraLab

## Architecture
FinBreak Cert is a microservices architecture running on containerised Node.js services behind an Nginx reverse proxy, with each domain — certificates, zone management, disease events — isolated and independently deployable. Movement certificate state is persisted in MongoDB for its flexible document model and horizontal scalability across farm-level tenants. Real-time sensor telemetry is buffered through Redis, which handles the long-term storage of environmental baselines without breaking a sweat. The regulator export pipeline is a dead-simple queue worker that knows exactly one job and does it perfectly.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.