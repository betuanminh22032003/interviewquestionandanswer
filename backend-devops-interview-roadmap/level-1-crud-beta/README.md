# Level 1: CRUD Beta

## What This Level Represents

You can build working software. Given a feature request, you can design a database schema, write an API, implement authentication, and deploy it somewhere accessible. This is the foundation everything else builds upon.

## The Problem This Level Solves

Most engineers can write code that works on their laptop. Fewer can write code that works in production. This level bridges that gap by ensuring you understand not just HOW to build features, but WHY certain approaches exist and WHEN they fail.

## Why Engineers Struggle Here

The danger at this level is false confidence. You've built CRUD apps, so you think you understand databases. You've used JWT, so you think you understand authentication. But interview questions probe the edges:

- "What happens to your JWT strategy when a user's account is compromised?"
- "Why did you choose PostgreSQL over MongoDB for this use case?"
- "Your cache returns stale data. Walk me through debugging this."

If your answer starts with "I've always done it this way," you're not ready.

## Topics in This Level

| Topic | Core Question It Answers |
|-------|-------------------------|
| [Database Fundamentals](database.md) | When do I use SQL vs NoSQL, and what are the real trade-offs? |
| [Caching](caching.md) | When does caching help, and when does it make things worse? |
| [API Design](api-design.md) | REST vs GraphQL vs gRPC - which problems does each solve? |
| [Auth & Security](auth-security.md) | How do authentication systems actually work and fail? |
| [Basic Deployment](deployment-basic.md) | How do I get code from my laptop to production safely? |
| [Interview Q&A](interview-qna.md) | Common questions and how to answer them well |

## Progression Checklist

Before moving to Level 2, you should be able to:

- [ ] Explain when you'd choose PostgreSQL over MongoDB with specific trade-offs
- [ ] Describe cache invalidation strategies and their failure modes
- [ ] Design a REST API that handles pagination, filtering, and error states properly
- [ ] Explain JWT flow and articulate its security limitations
- [ ] Deploy an application with NGINX, SSL, and basic monitoring
- [ ] Debug a slow query using EXPLAIN and understand what indexes would help

## Common Mistakes at This Level

### Mistake 1: Treating databases as interchangeable
"We used MongoDB because it's modern" is not engineering thinking. Every database has specific strengths and costs.

### Mistake 2: Caching without understanding invalidation
Adding Redis doesn't automatically make things faster. It adds a data consistency problem you now have to manage.

### Mistake 3: Copying JWT patterns without understanding them
JWT stored in localStorage is a security decision with trade-offs. Know what you're trading.

### Mistake 4: Deploying without understanding what can fail
"It works on my machine" is the beginning of production incidents. Understand the deployment pipeline.

## Interview Signal at This Level

**Strong candidates:**
- Explain trade-offs without being asked
- Mention failure modes proactively
- Ask clarifying questions about requirements before answering
- Acknowledge what they don't know

**Weak candidates:**
- Give textbook definitions
- Claim one technology is "better" without context
- Can't explain why they made specific choices
- Become defensive when probed on edge cases

## Time Investment

If you're actively interviewing, spend 2-3 weeks on this level. Don't rush. Gaps here show up in every subsequent level.

## Next Level Preview

Level 2 assumes you can build working systems. It focuses on making those systems fast, resilient, and observable. You'll move from "it works" to "it works well under load and fails gracefully."
