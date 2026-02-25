# Architecture Decision Record

EXCELLENT ADR EXAMPLE
ADR-003: Use PostgreSQL as Primary Database

Status: Accepted
Date: 2026-02-24

Context

The system must store structured transactional data for orders, payments, and users.

Requirements:

Strong consistency

Complex joins between entities

ACID compliance

Moderate scale (projected < 5M records in first 2 years)

Team familiarity:

4/5 developers have SQL experience

No team member has production MongoDB experience

We evaluated relational vs document-based databases.

Decision

We will use PostgreSQL as the primary production database.

Alternatives Considered
MongoDB

Pros:

Flexible schema

Faster iteration early

Cons:

We require complex joins

Risk of inconsistent data modeling

Limited team experience

MySQL

Pros:

Similar relational model

Widely used

Cons:

Slightly weaker feature set compared to PostgreSQL

Less internal team familiarity

Consequences
Positive

Strong data integrity guarantees

Mature tooling and ecosystem

Team productivity due to familiarity

Negative

Less schema flexibility

Potential migration complexity if scaling demands sharding later

Requires stricter upfront schema design
