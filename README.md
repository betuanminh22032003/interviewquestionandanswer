# Backend & DevOps Interview Roadmap

A production-grade interview preparation repository for Backend and DevOps engineers, structured by skill levels from Beginner to SRE.

## Philosophy

This repository is built on principles that differ from typical interview prep materials:

1. **Understanding over memorization** - Know WHY something exists, not just WHAT it does
2. **Trade-offs over best practices** - Every decision has costs; understand them
3. **Failure modes over success paths** - Production systems fail; know how and why
4. **Real-world over textbook** - Theory is incomplete without operational context

## Who This Is For

- Engineers preparing for mid-level to staff-level backend interviews
- DevOps engineers moving toward SRE roles
- Technical leads who need to interview candidates effectively
- Anyone who wants to understand systems beyond surface-level explanations

## Repository Structure

```
backend-devops-interview-roadmap/
│
├── level-1-crud-beta/          # Foundation: Build working systems
├── level-2-system-optimizer/   # Scale: Make systems performant
├── level-3-microservices/      # Distribute: Break apart monoliths
├── level-4-devops/             # Operate: Automate infrastructure
└── level-5-sre/                # Sustain: Keep systems reliable
```

## Level Progression

### Level 1: CRUD Beta
**Target**: Junior to Mid-level Backend Engineers

You can build features that work. You understand databases, APIs, authentication, and can deploy a basic application. This level ensures your fundamentals are solid.

Topics covered:
- Database fundamentals and SQL vs NoSQL decisions
- Caching basics and when NOT to cache
- API design across REST, GraphQL, gRPC
- Authentication and security foundations
- Basic deployment with NGINX and SSL

### Level 2: System Optimizer
**Target**: Mid to Senior Backend Engineers

You can make systems fast and resilient. You understand why things slow down, how to measure problems, and how to build systems that degrade gracefully.

Topics covered:
- Database optimization and index design
- Application architecture patterns
- Dependency resilience (circuit breakers, retries)
- Monitoring and observability
- Security deep dive (OAuth, encryption, attack vectors)

### Level 3: Microservices
**Target**: Senior Backend Engineers

You can design and operate distributed systems. You understand the complexity cost of microservices and know when they're worth it.

Topics covered:
- Containerization and Docker
- Kubernetes fundamentals
- Service communication patterns
- Distributed systems patterns
- Networking in distributed environments

### Level 4: DevOps
**Target**: DevOps Engineers and Platform Engineers

You can automate infrastructure and deployment pipelines. You understand Infrastructure as Code, GitOps, and security in CI/CD.

Topics covered:
- Linux fundamentals for operations
- Terraform and Infrastructure as Code
- CI/CD pipeline design
- GitOps with ArgoCD
- Secrets management and Cloud IAM

### Level 5: SRE
**Target**: Senior DevOps to SRE transition

You can make reliability decisions with incomplete data. You understand the tension between velocity and stability, and can lead incident response.

Topics covered:
- Reliability engineering thinking
- Incident response and postmortems
- Capacity planning
- Trade-off decisions under uncertainty

## How to Use This Repository

### For Interview Preparation

1. **Assess your current level** - Be honest about what you actually know vs. what you've read about
2. **Start one level below** - Gaps in fundamentals show up in senior interviews
3. **Focus on WHY** - Every concept has a "why this exists" section; understand it
4. **Practice articulation** - Reading is not enough; explain concepts out loud
5. **Study failure modes** - Interviewers love asking "what could go wrong"

### For Interviewers

1. Use the Q&A sections to structure technical interviews
2. Pay attention to the "Red Flags" sections to identify weak candidates
3. Follow-up questions are provided to probe depth of understanding

## Interview Reality Check

What distinguishes senior candidates:

| Junior | Senior |
|--------|--------|
| "Redis is fast because it's in memory" | "Redis is fast but single-threaded; it's not always the right choice for CPU-bound operations" |
| "Microservices are better than monoliths" | "Microservices add operational complexity that's only justified at certain scale and team sizes" |
| "We should use Kubernetes" | "Kubernetes solves specific problems around container orchestration; for small teams, it might be overhead" |
| "Always use indexes" | "Indexes speed up reads but slow down writes; the decision depends on read/write ratio" |

## Contributing

This repository values:
- Real production experience over theoretical knowledge
- Nuanced trade-off discussions over prescriptive best practices
- Concrete failure scenarios over abstract warnings
- Clear, direct writing over comprehensive coverage

## License

MIT License - Use freely for interview preparation, team training, or educational purposes.
