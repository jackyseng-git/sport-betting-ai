
---

# `.rules/performance.md`

```markdown
# Performance Rules


## General Principle

Optimize based on measurements.

Never optimize without evidence.


---

# Database Performance


Always consider:

- indexes
- query execution plans
- pagination
- data volume


Avoid:

- N+1 queries
- unnecessary joins
- loading huge datasets


---

# API Performance


Every endpoint returning lists must support:


- pagination
- filtering
- sorting


Never return unlimited data.


---

# Caching


Caching should be introduced only when justified.


Before adding cache:

Explain:

- problem
- expected improvement
- invalidation strategy


---

# Async Processing


Use asynchronous processing for:

- long calculations
- external API calls
- heavy imports


Do not block user requests unnecessarily.


---

# Monitoring


Important operations should provide:

- execution time
- errors
- success/failure metrics


---

# Scalability


Design assuming:

- more users
- more data
- more requests


Avoid solutions that only work for small datasets.