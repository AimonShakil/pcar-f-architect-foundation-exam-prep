# Data Privacy and Compliance by Design

Study lesson on building privacy and regulatory compliance into an architecture
from the start. Roughly a 10-minute read.

## Why It Matters

Privacy and compliance are architectural concerns. Retrofitting them is costly
because they affect data models, storage locations, logging, backups and
integrations.

- **Privacy:** limiting what personal data is collected and how it is used.
- **Compliance:** demonstrating that required controls exist and work.
- **Security vs privacy:** security protects data from unauthorised access;
  privacy also asks whether you should hold or use the data at all.

## Core Principles

- **Data minimisation:** collect only what a defined purpose needs.
- **Purpose limitation:** use data only for the purpose it was collected for.
- **Storage limitation:** delete or anonymise data when it is no longer needed.
- **Transparency:** users can learn what is held and why.
- **Accountability:** you can show evidence of the controls you claim.
- **Privacy by default:** the most protective settings apply unless the user
  chooses otherwise.

## Know Your Data First

You cannot protect what you have not found. Start with a data inventory.

| Step | Question |
|------|----------|
| Discover | Where does personal data enter, live and leave? |
| Classify | Is it public, internal, confidential or regulated? |
| Map flows | Which services, vendors and regions touch it? |
| Assign owners | Who is accountable for each data set? |

Often-forgotten locations: logs, analytics events, backups, caches, search
indexes, test environments and data sent to third parties.

## Architectural Techniques

- **Encryption:** in transit and at rest; manage keys separately from data.
- **Pseudonymisation:** replace identifiers with tokens; keep the mapping in a
  separate, tightly controlled store.
- **Anonymisation:** remove identifiability irreversibly. Be cautious, as
  combining data sets can re-identify people.
- **Tokenisation:** keep sensitive values (e.g. card numbers) in a small,
  isolated component so most systems never see them.
- **Access control:** least privilege, with audit logs of who read what.
- **Data segregation:** separate regulated data from general data to shrink the
  scope of audits.
- **Masking:** hide or redact fields in logs, UIs and non-production copies.

## Data Residency and Sovereignty

Some rules restrict where data may be stored or processed.

- Decide region placement early; moving data later is hard.
- Check where backups, replicas and support tooling copy data.
- Consider regional deployments or partitioning by user location.
- Trade-off: more regions add cost, latency management and operational
  complexity.

## Handling Individual Rights Requests

Many privacy regimes let people access, correct or delete their data. The
architecture must make this feasible.

- Keep a way to **find all data** for one person across services.
- Plan **deletion** across backups, event logs and downstream copies.
- Immutable stores (event logs, ledgers) conflict with deletion. Options:
  store personal data outside the log and reference it by ID, or encrypt per
  user and discard the key ("crypto-shredding").
- Define **retention schedules** and automate enforcement.

## Compliance as an Engineering Practice

- **Controls as code:** express policies in version-controlled, automated
  checks (see the Infrastructure as Code lesson).
- **Continuous evidence:** collect audit evidence automatically rather than
  assembling it before an audit.
- **Shared responsibility:** cloud providers secure the platform; you remain
  responsible for your data, configuration and access.
- **Vendor review:** third parties that process your data extend your risk.
- **Breach readiness:** have a tested incident response and notification plan.

## Trade-offs

| Choice | Benefit | Cost |
|--------|---------|------|
| Collect less data | Smaller risk surface | Fewer analytics options |
| Strict retention | Lower exposure | Lost history for debugging or ML |
| Regional isolation | Meets residency rules | Duplicated infrastructure |
| Per-user encryption | Enables erasure | Key-management complexity |

## Common Pitfalls

- Treating compliance as a one-off checklist rather than ongoing practice.
- Logging personal data "just in case".
- Copying production data into test environments unmasked.
- Forgetting backups when honouring deletion.
- Assuming "anonymised" data cannot be re-identified.

## Quick Review Questions

1. How does privacy differ from security?
2. Why is a data inventory the first step?
3. What is the difference between pseudonymisation and anonymisation?
4. How can an append-only event log support a deletion request?
5. What does the shared responsibility model leave with you in the cloud?
