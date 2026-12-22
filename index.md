# NICK LANNG

**Engineering Leader · Technology, Process and People**

Basingstoke, Hampshire, UK  
[nicklanng1@gmail.com](mailto:nicklanng1@gmail.com) • [linkedin.com/in/nick-lanng-26b31692](https://www.linkedin.com/in/nick-lanng-26b31692/) • [github.com/nicklanng](https://github.com/nicklanng)

## PROFILE

Engineering leader with almost 20 years of experience, most recently as the technical lead who took Copper from a slow, ten-year-old monolith to a platform that ships customer features in days rather than months. I work closely with CEOs, product leaders and customers. I lay out the options, their costs and their trade-offs so the business can make a good decision, then I help build the systems, practices and team habits that make it stick. I'm a generalist. I care about the technology, the process and the people together, and I pick up whatever a team needs, from architecture and infrastructure to delivery practices and, more recently, making AI coding agents a safe, everyday part of how a team ships. I want to help teams make good decisions and do their best work, not just write the code.

## EXPERIENCE

### Copper, Remote // Feb 2021 – Nov 2026

Staff Engineer

Copper builds CRM software for relationship-driven businesses. Over nearly six years as a Staff Engineer I led three main pieces of work: the Nickel platform for Copper's move into the insurance agency market, the backend for the Wyndy.co CRM, and the wider technical direction of the engineering organisation.

#### Nickel: Technical Lead

I was the technical lead for Nickel. I worked directly with the CEO, the Head of Product, the Head of Engineering and our customers, and led a team of around eight engineers plus product and QA. I had no direct reports, but ran my own one-to-ones with the engineers I worked with, alongside their engineering managers.

*Setting the direction*

- Copper's first attempt to build for the insurance market ran on its ten-year-old Ruby on Rails monolith, where every change took significant effort and delivery was slow.
- I built the case for a new platform with the CEO, the Head of Product, the Head of Engineering and the engineering managers. I set out the options, their trade-offs and estimated timelines, used delivery data and worked technical examples to show where time was going, and mapped every known technical problem to how the new platform would solve it.
- Both options would meet the immediate requirements in similar time. Extending the monolith would leave the next piece of work just as hard, while the new platform would make everything built after it considerably cheaper. The leadership team chose the new platform.
- **The result:** we went from shipping customer features in months to shipping them in days.

*Working with customers*

- Met regularly with leaders of the insurance agencies we served, and with the policy processor who handled underwriting and pushed policies through, to understand the problem space first-hand.
- Fed what we learned straight into what we built, so the team solved the problems customers actually had.
- Delivered products on the platform, including Rally, an agency hub with events, registration, payments and QR check-in.

*Building it and the team around it*

- Designed Nickel as a multi-tenant platform for launching new products on shared foundations: Go services on AWS EKS, Kafka event streams and DynamoDB, with clear ownership boundaries between domains. Shared services included identity and SSO, billing, search, integrations and workflow automation.
- Made fast delivery safe with tooling: monorepo CI/CD that only builds what changed, GitOps deployments with production as a deliberate manual step, and shareable local environments so product could review working changes before code was pushed.
- Made AI coding agents part of the team's normal workflow, held to the same standards as engineers. Agent-ready tickets, documented architecture rules, parallel overnight runs and AI code review cleared a backlog of around 30 bugs in one push, and the team reviewed the results each morning.
- Set up shared observability in Grafana and connected it to AI assistants, so engineers could investigate live incidents faster.

#### Wyndy.co

- Designed and delivered the backend for Wyndy, a lightweight, intelligent CRM for solopreneurs and small relationship-driven businesses. It was built to keep customers' relationships fresh, cost very little to run and scale easily, and to give customers a path up to the main Copper CRM.
- Hired two engineers for the team. One later became my right hand on Nickel.

#### Across Copper: Technical Leadership

- Led the move from Ruby to Go for new services, and presented the architecture and technology choices that shaped it.
- Consolidated scattered observability tooling onto the Grafana stack, and moved deployment to GitOps, first with Argo CD and later with Flux.
- Assessed security, compliance and architecture for new fintech products integrating with Plaid and Stripe.
- Mentored engineers and gave architectural guidance across teams, shaping engineering process and long-term technical strategy.

---

### InfoSum, Basingstoke // Dec 2019 – Jan 2021

Golang Engineer

- Introduced a more collaborative development process that reduced cycle time, clarified requirements and brought stakeholders outside engineering into the work.
- Built product features for privacy-first data collaboration, including the Discovery dataset marketplace and team access management, and rolled out zero-downtime deployments on Kubernetes.

---

### UserReplay, Theale // Jan 2019 – Nov 2019

Golang Engineer

- Helped modernise a high-volume session recording and replay platform into Go services coordinated through Kafka, with search and analytics on Elasticsearch.

---

### Lush Digital, London // May 2018 – Dec 2018

Golang Engineer

- Helped move Lush's ecommerce platform from a PHP monolith to Go microservices on Kubernetes, and fixed security risks in JWT handling and secret management.

---

### NewVoiceMedia, Basingstoke // Sep 2015 – Apr 2018

Senior Software Engineer · Technical Lead

Technical lead of an engineering team of four engineers and a product owner, working on foundational services and APIs. I had no direct reports, but ran one-to-ones with my team.
- Led the company's adoption of an API-first strategy, and the build of an in-house API gateway in Go.
- Set up the company's first DevOps team by embedding operations directly in the development team.
- Delivered a major customer integration in two days, which directly helped win a significant new contract.
- Designed the ContactPad CTI interface, cutting integration effort for customers and partners.

---

## EARLIER CAREER

- **LexisNexis**, Woking (Contract) // May 2014 – Mar 2015 · Designed the AWS networking for moving on-premise systems to the cloud.
- **NewVoiceMedia**, Basingstoke // Sep 2011 – Mar 2014 · Senior Software Engineer. Built backend systems for SaaS contact centre products, and served on the Architecture Guild.
- **Pitney Bowes Software**, Henley-on-Thames // Apr 2010 – Sep 2011 · Product Engineer. Built and re-architected core parts of the Portrait Foundation CRM toolkit.
- **NSC**, Camberley // Nov 2007 – Dec 2009 · Programmer / Analyst. Developed multiplayer simulation training software for defence clients, deployed on exercises in the UK, the Netherlands and Kuwait.

## SKILLS

**Leadership:** Technical Strategy, Stakeholder Management, Customer Discovery, Team Leadership, Mentoring, Hiring, Engineering Process, Agile Delivery

**Architecture:** Software Architecture, Legacy Modernisation, Multi-Tenant SaaS, Microservices, Event-Driven Systems, AI-Enabled Engineering

**Technology:** Go, TypeScript, React, SQL · AWS, Kubernetes, Terraform, GitOps (Flux, Argo CD), Kafka, gRPC · DynamoDB, PostgreSQL, OpenSearch · Grafana, OpenTelemetry · Claude Code, MCP

## EDUCATION

BSc (Hons) Computer Science, University of Exeter // A-Level: Maths, Further Maths, Computing, Music Tech
