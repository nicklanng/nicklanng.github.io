# NICK LANNG

Basingstoke, Hampshire, UK  
[nicklanng1@gmail.com](mailto:nicklanng1@gmail.com) • [linkedin.com/in/nick-lanng-26b31692](https://www.linkedin.com/in/nick-lanng-26b31692/) • [github.com/nicklanng](https://github.com/nicklanng)

## PROFILE

Staff engineer and technical leader with almost 20 years of experience building platforms that make engineering teams faster. Most recently I architected and led the build of Nickel, Copper's multi-tenant platform for launching new products on shared foundations, and the engineering environment around it: contract-first development, local tooling for working against distributed systems, and an AI-assisted workflow in which coding agents ship production changes to the same standards as engineers. I design cloud-native systems on AWS end to end, from Go services, event streams, and data modelling to Kubernetes, GitOps, CI/CD, and observability. I care most about the foundations that let small teams, and the agents working alongside them, ship quickly and safely: clear domain boundaries, explicit contracts, reusable platform services, and automated verification.

## SKILLS

**Languages:** Go, TypeScript, JavaScript, Node.js, React, SQL

**Cloud & Infrastructure:** Amazon Web Services (AWS: EKS, S3, CloudFront, KMS, SES), Kubernetes, Helm, Kustomize, Terraform, Flux, ArgoCD, Linkerd, Docker, GitHub Actions, gRPC, Protocol Buffers, Apache Kafka, Keycloak, Microservices

**Observability:** OpenTelemetry, Grafana, Prometheus, Loki, Tempo

**Data:** DynamoDB, PostgreSQL, OpenSearch

**AI & Developer Experience:** AI-Assisted Development, Claude Code Skills and CLAUDE.md, Parallel Agent Orchestration (herdr), AI Code Review (CodeRabbit), Model Context Protocol (MCP), Platform Engineering, Monorepo CI/CD, Local Development Tooling, Contract-First Development

**Practices:** Software Architecture, Team Leadership, Test-Driven Development (TDD), Behaviour-Driven Development (BDD), End-to-End Testing (Playwright), Continuous Integration and Delivery (CI/CD), Agile

---

## EXPERIENCE

### Copper, Remote // Feb 2021 – Nov 2026

Staff Engineer

Technical lead and senior individual contributor responsible for designing and delivering cloud-native platform capabilities, modernising legacy systems, and improving developer experience across the organisation.

**Nickel — Platform, Developer Experience, and AI Enablement Lead**

Architected and led the build of Nickel, Copper's multi-tenant platform for launching vertical products on shared foundations, and the engineering environment that let a small team and its AI coding agents ship quickly without lowering the bar.

*Platform architecture*
- Designed the architecture and AWS infrastructure: Go HTTP edge services, a gRPC domain backbone, Kafka event streams, and single-table DynamoDB on EKS, provisioned with Terraform, with strict ownership boundaries between domains.
- Led the design and implementation of reusable platform services: identity and SSO (Keycloak), organisations and membership, billing and entitlements, records and search (OpenSearch), calendar, CMS, integrations with an encrypted credential vault, and a workflow automation engine with its own work-queue runners.
- Delivered products on top of the platform, including Rally, an agency hub with events, registration, payments, and QR check-in for network-marketing organisations.

*Developer experience*
- Built shareable local stacks: each engineer's environment was exposed through sish, a self-hosted SSH tunnel, on a subdomain matching their GitHub username, so remote product owners could review working changes before code was pushed.
- Built the monorepo CI/CD for speed, with change detection so only affected services were built, heavy caching, parallel matrices, and automatic service discovery, feeding a fully automatable Flux and Helm GitOps deployment system with production kept as a deliberate manual step.
- Prototyped per-PR canaries using Linkerd header-based routing: a tagged request passed through the standard services until it reached the one under test, then switched to that PR's version.
- Set up logs, metrics, and traces in Grafana with dashboards and alerting, and connected them to Claude over MCP and to Grafana Assistant, so engineers could investigate live incidents with AI that could see production telemetry.

*AI-enabled engineering*
- Built Claude Code skills for the ticket lifecycle: stakeholders dumped ideas into a Jira ticket's comments, a refinement skill turned them into a structured ticket with instructions for the implementing agent, and an implementation skill fetched it over the Jira MCP, built it test-first, and moved it across the board.
- Documented each domain's responsibilities and the rules of a distributed n-tier design (data flows downwards; backend services never call each other), along with the DynamoDB data layout, as both team documentation and CLAUDE.md and skill guidance, so engineers and agents wrote code that fit the system.
- Ran coding agents in parallel with herdr using supervisor/worker skills: tickets approved with a Jira label were worked through overnight in batches of four, getting through a bug hunt of around 30 tickets with the team reviewing results each morning.
- Set up CodeRabbit with custom instructions targeting known footguns in our architecture, plus a skill that opened the PR, fixed the code in response to CodeRabbit's comments, and replied to each thread, so the review loop could run fully AI-driven when we chose.
- Kept services simple, with clear boundaries and single-purpose actions, so exposing the platform to AI agents was as easy as putting an MCP server where the API server would be.

**Wider Technical Leadership**

- Led the move from Ruby to Go for new microservices, extending the existing Rails monolith with independently deployable services, and presented the architectures and technologies that shaped the transition.
- Consolidated scattered observability tooling onto the Grafana stack.
- Introduced Argo CD for application deployment, and later made the case for moving to Flux for a purer, lighter GitOps model.
- Evaluated security, compliance, and architectural considerations for emerging fintech products integrating with providers such as Plaid and Stripe.
- Mentored engineers and provided architectural guidance across teams, shaping engineering processes and long-term technical strategy.

**Wyndy.co**

Designed and delivered the backend for a new high-performance CRM focused on speed, simplicity, and scalability.
- Built Go microservices over gRPC, with DynamoDB and S3 for storage and Kafka for asynchronous messaging, background jobs, and data synchronisation.
- Developed a custom job execution system on Kubernetes Jobs, deployed to EKS with eksctl, Helm, and Karpenter.
- Added end-to-end observability with logs, metrics, and distributed tracing in Grafana Cloud.

---

### InfoSum, Basingstoke // Dec 2019 – Jan 2021

Golang Engineer

Worked on privacy-first data collaboration products, building new platform capabilities and improving deployment reliability.
- Extended the Discovery marketplace, enabling customers to advertise datasets to other clients.
- Implemented rolling deployments in Kubernetes, eliminating service downtime during releases.
- Designed and built company and team management capabilities, allowing users to share access to datasets and resources.
- Strengthened application security by identifying and fixing issues in the custom session management service.
- Introduced a more collaborative development process that reduced cycle time, clarified requirements, and involved stakeholders outside engineering.

---

### UserReplay, Theale // Jan 2019 – Nov 2019

Golang Engineer

Contributed to the modernisation of a high-volume session recording and replay platform.
- Rebuilt core components as distributed services coordinated through Apache Kafka.
- Implemented search and analytics using Elasticsearch and Kibana.
- Developed services in Go and Node.js, containerised with Docker and deployed to Kubernetes on AWS EKS.

---

### Lush Digital, London // May 2018 – Dec 2018

Golang Engineer

Helped re-architect Lush’s ecommerce platform from a PHP monolith to Go microservices.
- Rebuilt core online store and supporting services in Go.
- Containerised applications with Docker and deployed them to Kubernetes on Google Cloud Platform.
- Identified and mitigated security risks relating to JWT handling and secret management.

---

### NewVoiceMedia, Basingstoke // Sep 2015 – Apr 2018

Senior Software Engineer

Technical lead of a platform team responsible for foundational services and API enablement.
- Built a voicemail microservice in Go, deployed to AWS ECS using Docker.
- Developed a Chrome extension that maintained persistent WebRTC connections across page navigation.
- Led adoption of an API-first strategy and spearheaded development of an in-house API gateway written in Go.
- Established the company’s first DevOps team by embedding operations directly into the development team.
- Designed the ContactPad CTI interface, reducing integration effort for customers and partners.
- Delivered a major customer integration in two days, directly contributing to a significant new contract.

---

### LexisNexis, Woking (Contract) // May 2014 – Mar 2015

Developer

Designed the AWS networking (VPCs and secure connectivity to on-premise Active Directory) for a migration of on-premise systems to the cloud.

---

### NewVoiceMedia, Basingstoke // Sep 2011 – Mar 2014

Senior Software Engineer

Built backend systems for SaaS contact centre products in C#, Java, and MySQL, and served on the Architecture Guild.

---

### Pitney Bowes Software, Henley-on-Thames // Apr 2010 – Sep 2011

Product Engineer

Built and re-architected core components of the Portrait Foundation CRM toolkit in C# and C++.

---

### NSC, Camberley // Nov 2007 – Dec 2009

Programmer / Analyst

Developed multiplayer simulation training software for defence clients, deploying it on exercises in the UK, the Netherlands, and Kuwait.

---

## EDUCATION
BSc (Hons) Computer Science, University of Exeter // A-Level: Maths, Further Maths, Computing, Music Tech
