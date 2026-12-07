# Pablo Galeana Bailey

**Data & AI Platform · Cloud Security on AWS** — México (remote)

More than 15 years in tech and 10+ on AWS (banking, stock exchange, fintech). I build data platforms and AI systems as code, and I put the security controls inside the delivery flow, not after it.

- 🗄️ **Data platforms**: built a production datalake from scratch with Terraform (Glue, S3, Athena, Step Functions) and the controls that protect its personal data (Macie, S3 access audit with Athena, TLS-only buckets, raw-read alerts).
- 🤖 **AI with guardrails**: RAG on Amazon Bedrock, LLM agents that never act without human approval, OWASP LLM Top 10 reviews.
- 🔐 **Cloud security**: multi-account governance (Security Hub, GuardDuty, Config, SCPs), IRSA/OIDC instead of static keys, just-in-time production access.

## Featured projects

| Project | What it is |
|---|---|
| [iac-agent-platform](https://github.com/IngMatrix-PGB/iac-agent-platform) | AI agent that turns a natural-language infra request into a reviewed Terraform PR: typed intent, closed allowlist, trusted rendering, `terraform plan`, security analysis, human approval. Never applies. |
| [terraform-aws-glue-jdbc-ingestion](https://github.com/IngMatrix-PGB/terraform-aws-glue-jdbc-ingestion) | Terraform Registry module: JDBC → S3 Parquet with Glue Python shell (~1/10 the cost of the smallest Spark job), incremental watermarks, least-privilege IAM, KMS, failure alerts. Tested in CI against PostgreSQL 16 with TLS. |
| [agentic-learning-platform](https://github.com/IngMatrix-PGB/agentic-learning-platform) | RAG assistant that answers only from course material with page-level citations, or abstains. LangGraph + pgvector + FastAPI, multi-tenant, local or Bedrock mode, with evals. |
| [terraform-aws-bedrock-vector-kb](https://github.com/IngMatrix-PGB/terraform-aws-bedrock-vector-kb) | Bedrock Knowledge Bases on S3 Vectors: hardened documents bucket and least-privilege role, many KBs from one map input. |
| [eks-gitops-platform-project](https://github.com/IngMatrix-PGB/eks-gitops-platform-project) | Argo CD hub reconciling dev/uat/prod EKS spokes, signed images promoted by PR, External Secrets, SLO burn-rate alerts, restore drills. |
| [habla-con-pablo](https://ingmatrix-pgb.github.io/habla-con-pablo/) | Real-time voice agent (WebRTC + OpenAI Realtime) that answers questions about my career. Try it. |

## Stack

`AWS` `Terraform` `Atlantis` `Amazon EKS` `Argo CD` `AWS Glue` `Athena` `Step Functions` `Amazon Bedrock` `LangGraph` `pgvector` `Python` `Go` `GitHub Actions`

## Certifications

AWS Certified DevOps Engineer – Professional · AWS Certified AI Practitioner · Security – Specialty (in progress)

## Contact

[LinkedIn](https://www.linkedin.com/in/pablo-galeana-bailey/)
