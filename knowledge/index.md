---
okf_version: "0.3"
title: community-waste-collection-system knowledge
description: Decisions, constraints and runbooks that explain why community-waste-collection-system is built the way it is.
license: Apache-2.0
---

# Subdirectories

* [decisions](decisions/index.md) - Where a missing foreign key answers 400 and where it answers 404, and why two layers guard the same violation.
* [constraints](constraints/index.md) - The coverage exclusion that has to be stated in two files, because one of them silently reads zero without the other.
* [defects](defects/index.md) - A smoke test that could not fail, and the ordering rule that hid behind it.
* [policies](policies/index.md) - What a document has to hold to survive here, once CI checks the same fact.
