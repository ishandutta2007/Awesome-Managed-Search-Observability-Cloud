# Awesome-Managed-Search-Observability-Cloud

## Top Managed Search & Observability Cloud Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Managed Elasticsearch, Unified Telemetry & Self-Hosted Observability Backends*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Managed Search & Observability Clouds**. These platforms run the storage, query, and visualization layer for search indexes and telemetry—so teams can index documents, search logs, correlate traces, and alert on metrics without operating Elasticsearch clusters, ClickHouse nodes, or object-storage pipelines themselves.

**Examples** include Elastic Cloud, Datadog, Splunk Cloud, New Relic, Sumo Logic, Grafana Cloud, Logz.io, Honeycomb, Chronosphere, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the backend and visualization layers**. **OpenSearch** provides an Apache 2.0 search and analytics suite forked from Elasticsearch 7.10.2, with security, alerting, and anomaly detection included free . **Grafana OSS** is the fully free visualization layer beneath Grafana Cloud—closing data residency and egress concerns for teams willing to operate the stack . **SigNoz** and **VictoriaMetrics** provide OpenTelemetry-native APM and metrics-first MELT platforms respectively, both with permissive licensing . The gap versus SaaS is **managed operations and vendor-backed support**—Elastic Cloud Standard starts at **$99/month** with AutoOps monitoring and limited support , while Splunk Cloud requires annual commitments with included capacity packages .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Elastic Cloud](https://www.elastic.co/pricing)**  
  **Managed Elasticsearch, Kibana, and Observability on AWS, Azure, and GCP**—four tiers with published starting prices. **Standard $99/month** includes distributed Elasticsearch Platform, AutoOps monitoring, Security (detection engine, prebuilt rules, CSPM/CNVM), Observability (APM, logs, metrics, synthetics), and **limited support with 3-business-day response** . **Gold $114/month** adds Reporting, Watcher, third-party alert actions, multi-stack monitoring . **Platinum $131/month** adds advanced security, ML anomaly detection, cross-cluster replication, and **99.95% monthly uptime SLA** . **Enterprise $184/month** adds searchable snapshots in cold/frozen tiers, ES|QL data federation to S3 (experimental), Elastic Inference Service GPU inference, Agent Builder, AI chat for dashboards, and SAML SSO . **Synthetics**: browser tests **$0.0123 per test run**; lightweight testing **$28.00 per location/month** . **Best for**: teams wanting managed Elasticsearch with published tier pricing—accepting that advanced security and ML require Platinum or Enterprise .

- **[Datadog](https://www.datadoghq.com/pricing/)**  
  **Full-stack observability with host-based and product-based meters**—**APM Host $31/host/month** includes **1 million Indexed Spans and 150 GB Ingested Spans** . **APM Pro $35/host** adds Data Streams Monitoring; **APM Enterprise $40/host** adds Continuous Profiler (four profiled containers per host included) . **Indexed Spans $1.70/million** beyond included; **Ingested Spans $0.10/GB** beyond included . **Fargate $6/concurrent task** includes 195,000 Indexed Spans and 30 GB Ingested Spans . **Best for**: cloud-native teams wanting the broadest product range and active AI roadmap—accepting many separate meters and term premiums (month-to-month adds 20%, on-demand adds 40%) .

- **[Splunk Cloud](https://www.splunk.com/)**  
  **Enterprise SIEM and observability with three pricing models**—**workload-based (SVC)**, **ingest-based**, and **Activity-Based Pricing (ABP)** . **ABP** measures ingest and search separately against an annual dollar commitment, with included capacity packages: **Machine Data Lake up to 10 TB**, **Federated Search 100 searches/day**, **Ingest Processor 500 GB/day** . **Cloud Flex** allows shifting committed spend across eligible Splunk Cloud products as priorities evolve . **Ingest-based subscriptions** can exceed daily volume **five times per calendar month** before sales intervention . **Best for**: large enterprises with high ingest needing mature SIEM—accepting annual commitments and capacity modeling .

- **[New Relic](https://newrelic.com/pricing)**  
  **Usage-based pricing with no per-host charges**—**100 GB/month free ingest** and **one full platform user free** . **Data**: **$0.40/GB** Original or **$0.60/GB** Data Plus beyond free tier; EU storage adds $0.05/GB . **Users**: Basic **$0**; Core **$49/user**; Full platform **$10/first user, $99/additional on Standard** (max 5), **$349/user annual or $418.80 monthly on Pro** . **Advanced Compute** priced per Compute Capacity Unit (CCU) on Pro/Enterprise . **Savings plans** allow annual or multi-year pool of funds with **automatic rollover of unused funds up to 12 months** . **Best for**: teams wanting one price for all data with a generous free tier—accepting that user fees dominate at low volume and ingest dominates at high volume .

- **[Sumo Logic](https://www.sumologic.com/pricing/)**  
  **Cloud-native SIEM and observability with Cloud Flex Credits**—**list price per credit**: Essentials **$0.15**, Enterprise Operations **$0.2125**, Enterprise Security **$0.225**, Enterprise Suite **$0.25** . **Deployment region uplifts**: Montreal/Dublin/US-Federal **+10%**, Frankfurt/Global/Seoul/Sydney/Tokyo/Zurich **+20%**, European Sovereign Cloud **+40%** . **Payment terms**: annual upfront net 30; alternative terms may add up to **30% uplift** . **Renewal**: net annual fees increase **10%** unless separately agreed . **Best for**: security operations teams wanting credit-based Flex pricing—accepting region uplifts and renewal increases .

- **[Grafana Cloud](https://grafana.com/pricing/)**  
  **Managed LGTM stack with $19/month platform fee**—free tier includes **10k metric series, 50 GB logs, 50 GB traces, 3 users, 14-day retention** . **Pro** adds usage-based billing beyond allowances: **Metrics $6.50/1k series** (as low as **$3/1k** with volume), **Logs $0.050/GB process + $0.400/GB write**, **Kubernetes $0.01/host hour** (max $7.20/host), **Application Observability $0.025/host hour**, **Frontend Observability $0.75/1k sessions + $2/1k replay sessions**, **Database Observability $0.07/host hour** (~$51/host), **Grafana Assistant $2/1M tokens** beyond included 40M/user/month . **Best for**: teams wanting a fully open-source-rooted stack to avoid vendor lock-in—accepting 14-day retention on free tier and usage-based scaling .

- **[Logz.io](https://logz.io/pricing/)**  
  **Managed observability built on open-source tools**—**Log Management $0.92/GB/day** for 7-day hot retention; **30-day retention $1.61/GB/day** . **Retention extensions**: Hot **$0.03/day**, Warm **$0.015/day**, Cold **$0.001/day** . **Infrastructure Monitoring $0.40 per 1,000 unique metrics per day** (new pricing **$0.20** starting Oct 1, 2026 for new consumption plans) . **Distributed Tracing $0.92/GB/day** (new pricing **$0.30** starting Nov 1, 2026 for new consumption plans) . **Monthly plan is 1.2× annual**; **On-Demand overage is 1.4× subscription** . **Data Optimization Hub** removes **32% of data and costs** on average . **Best for**: teams wanting managed open-source-style log management with Lucene-based queries—accepting that it is SaaS-only .

- **[Honeycomb](https://www.honeycomb.io/pricing)**  
  **Event-based observability with 2026 Pro pricing changes**—**Free up to 20M events/month**; **Pro starts at $150/month for 50M events**, topping out at **750M events/month** . **Per-event rate $3.00/million** since July 1, 2026 (legacy plans were **$1.30/million**) . **Metrics data points**: **100M free**, **250M–3.75B on Pro** . **Triggers**: 2 free, 100 on Pro; **SLOs**: none free, 2 on Pro . **Unlimited seats** on all plans . **Every plan includes** distributed tracing, BubbleUp, OpenTelemetry support, Honeycomb Metrics, Canvas, and MCP server . **Legacy Pro customers** can keep legacy pricing until Dec 31, 2026; annual commitment at legacy rate **+20%** locks it for a full year . **Best for**: teams wanting high-cardinality event analysis with unlimited seats—accepting that the 2026 per-event rate is more than double legacy pricing .

- **[Chronosphere](https://chronosphere.io/)**  
  **Cloud-native observability for controlling cost and volume**—**enterprise sales-gated**: no self-serve signup, no published free tier, no trial; pricing pages return 404 . **Pilot typically free for 2–3 weeks**; large/long pilots may be paid . **Quote only**—no defensible public minimum . **Observability priced on retained useful data**; **Telemetry Pipeline priced on raw throughput** . **Acquired by Palo Alto Networks in 2026** . **Best for**: enterprises needing cost and volume control over telemetry at scale—accepting sales-gated onboarding and quote-based pricing .

## Open-Source GitHub Projects

- **[OpenSearch](https://github.com/opensearch-project/OpenSearch)**  
  **Community-driven, Apache 2.0 search and analytics suite**—forked from Elasticsearch 7.10.2 under the Linux Foundation . **Free features**: security, alerting, anomaly detection, cross-cluster replication, and searchable snapshots included at no cost . **Query DSL**: compatible with Elasticsearch Query DSL, with SQL and PPL (Piped Processing Language) support . **Best for**: teams requiring permissive open-source licensing with Elasticsearch-compatible query DSL—accepting slower feature cadence than Elasticsearch .

- **[Grafana OSS](https://github.com/grafana/grafana)**  
  **Fully free and self-hostable visualization layer**—the open-source foundation beneath Grafana Cloud . **Data sources**: 150+ plugins—SQL databases, Loki, Mimir, API, CSV . **Self-hosted stack**: assemble components you need—Prometheus/Mimir for metrics, Loki for logs, Tempo for traces . **Best for**: teams wanting complete control over where telemetry lives—accepting that you assemble and operate the stack .

- **[SigNoz](https://github.com/SigNoz/signoz)**  
  **OpenTelemetry-native APM**—traces, metrics, logs, and exceptions in **one ClickHouse-backed store** . **Unified querying**: PromQL and ClickHouse SQL across all signal types . **OTel Collector is the only ingest path**—no proprietary agents . **Pricing**: self-hosted free via Helm or Docker Compose; Cloud Teams from **$49/month minimum plus $0.30/GB** . **Best for**: teams wanting a unified OTel-native APM on a single backend—accepting ClickHouse operational ownership or managed cloud pricing .

- **[VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics)**  
  **Metrics-first MELT platform**—stateless components (vminsert, vmselect) uniquely suited to **Kubernetes HPA** . **Resource efficiency**: Go-based, **~700 MB total** for the stack . **Stack**: VictoriaMetrics (metrics, GA), VictoriaLogs (logs, pre-GA), VictoriaTraces (traces, pre-GA), vmalert (alerting, GA) . **Best for**: Kubernetes-native teams wanting a metrics-first stack with stateless components—accepting pre-GA logs/traces .

### Additional Strong Open-Source Options

- **Prometheus** — CNCF-graduated metrics collection and alerting—pairs with Grafana for dashboards. **Best for**: Kubernetes and cloud-native metrics—accepting that logs and traces require additional components.
- **Loki / Tempo / Mimir** — Grafana Labs' open-source log, trace, and metrics backends—together form the LGTM stack . **Best for**: teams standardized on Prometheus/OpenTelemetry wanting a fully open-source observability backend.
- **HyperDX** — Developer-friendly observability on ClickHouse and OpenTelemetry—unifies session replays, logs, metrics, and traces . **Best for**: teams wanting a ClickHouse-backed observability platform with session replay.

**Frameworks for building custom systems**: For **managed Elasticsearch with published tier pricing**, **Elastic Cloud** starts at **$99/month** with AutoOps monitoring and Security/Observability features—accepting that advanced security and ML require Platinum or Enterprise . For **unified OTel-native APM on a single backend**, **SigNoz** provides traces, metrics, logs, and exceptions in one ClickHouse store . For **metrics-first MELT with Kubernetes HPA compatibility**, **VictoriaMetrics** delivers stateless components and Go-based resource efficiency . For **strict Apache 2.0 search and analytics**, **OpenSearch** provides Elasticsearch-compatible query DSL with free security and alerting . **No open-source project matches Splunk's mature SIEM content ecosystem** or **Datadog's broad product range and AI roadmap**—those are commercial platform capabilities .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Search vs. observability vs. security suites overlap but are not identical**: **Elastic Cloud** and **OpenSearch** are **search and analytics engines**—they provide query DSL and indexing . **Grafana Cloud**, **SigNoz**, and **VictoriaMetrics** are **observability platforms**—they add dashboards, alerts, and APM on top of storage . **Splunk Cloud** and **Sumo Logic** are **SIEM and observability platforms**—they add security-specific detection content . These solve different problems and are often combined.
- **Elastic Cloud Standard includes limited support**: **2 support contacts**, target response **3 business days** (Elastic Cloud Platform only) . **Platinum** adds **99.95% monthly uptime SLA** and enhanced support . **Enterprise** adds premium support with **30-minute emergency response** . Verify support tiers before committing.
- **Honeycomb's 2026 Pro pricing is more than double legacy**: **$3.00/million events** vs. **$1.30/million** on legacy plans . Existing Pro customers can keep legacy pricing until **Dec 31, 2026**; annual commitment at legacy rate **+20%** locks it for a full year . **Moving infrastructure metrics from events to time series metrics** frees event headroom—Honeycomb itself suggests reviewing this before picking a new tier .
- **Logz.io overage is 1.4× subscription**: Customers who ingest more data than their plan permits are charged **On Demand pricing at 1.4×** the subscription rate . **Monthly plans are 1.2× annual** . **Data Optimization Hub** removes **32% of data and costs** on average .
- **Sumo Logic has region uplifts and renewal increases**: **Frankfurt/Global/Seoul/Sydney/Tokyo/Zurich +20%**, **European Sovereign Cloud +40%** . **Renewal net annual fees increase 10%** unless separately agreed . **Alternative payment terms may add up to 30% uplift** .
- **Chronosphere is enterprise sales-gated**: No self-serve signup, no published free tier, no trial; pricing pages return **404** . **Pilot typically free for 2–3 weeks**; large/long pilots may be paid . **Quote only**—require cardinality, retention, resolution, pipeline, and support terms in one quote .
- **New Relic's free tier stops ingest at 100 GB**: Data ingest **stops** when the 100 GB free limit is exceeded until upgrade or the first day of the following month . **Savings plans** allow annual or multi-year pool of funds with **automatic rollover up to 12 months**—unique among observability vendors .

---

**Made for platform engineers, SREs, and architects evaluating managed search and observability cloud infrastructure.**  
Let's make cloud choices more open, pricing-aware, and honestly scoped.
