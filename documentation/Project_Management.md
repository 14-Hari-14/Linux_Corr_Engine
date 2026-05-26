PROJECT_STANDARDS.md
Engineering Standards: Linux Correlation Engine

This document defines the strict version control, code quality, and project management standards for the correlation engine codebase.
1. Branching Strategy

We utilize a Trunk-Based Development model. The main branch is treated as production-ready at all times. Direct commits to main are strictly forbidden after the initial skeleton setup.

Branch Naming Convention:
Branches must be created from main and follow the <type>/<issue-number>-<short-description> format.

    Feature: feat/12-ebpf-execve-probe

    Bugfix: fix/15-ring-buffer-leak

    Refactor: refactor/18-sigma-parser-logic

    Docs: docs/20-architecture-readme

2. Commit Conventions

We strictly adhere to Conventional Commits. This makes the git history readable by machines and humans, and allows for automated changelog generation.

Format:
<type>(<optional scope>): <description>

Allowed Types:

    feat: A new feature (e.g., feat: add tcp connection hook)

    fix: A bug fix (e.g., fix: resolve memory leak in temporal state)

    docs: Documentation only changes (e.g., docs: update adr for hyperscan)

    style: Changes that do not affect the meaning of the code (white-space, formatting)

    refactor: A code change that neither fixes a bug nor adds a feature

    perf: A code change that improves performance

    test: Adding missing tests or correcting existing tests

    chore: Changes to the build process or auxiliary tools/libraries (e.g., chore: update tokio to v1.36)

3. The Development Loop

For every new piece of work, execute the following loop:

    Create an Issue: Define the problem or feature in GitHub Issues.

    Branch: Create a branch referencing the issue (e.g., feat/5-base-daemon).

    Draft PR: Open a Draft Pull Request early to track progress.

    Develop & Commit: Write code, using conventional commits.

    Quality Gate: Before marking the PR as ready, you MUST run:

        cargo fmt (No formatting deviations allowed)

        cargo clippy -- -D warnings (Zero warnings permitted)

        cargo test (All tests must pass)

    Merge: Merge the PR into main using "Squash and Merge" to keep the main history clean. Delete the branch after merging.

4. Architecture Decision Records (ADRs)

Significant architectural choices (e.g., choosing an in-memory datastore over Redis, or selecting a specific eBPF abstraction) must be documented in the docs/adr/ directory before implementation.

ADR Format:

    Context: What is the problem?

    Decision: What is the chosen solution?

    Consequences: What are the trade-offs (good and bad) of this decision?

5. Rust Specifics

    Unsafe Code: The use of unsafe blocks must be minimized. Any unsafe block MUST be preceded by a // SAFETY: comment explaining exactly why the block is memory-safe.

    Error Handling: Avoid .unwrap() and .expect() in production code. Use the anyhow crate to propagate errors up the stack gracefully.