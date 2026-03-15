---
name: gemini-code-executor
description: Delegate code generation tasks to Gemini via Vertex AI. Use when Claude has finished requirements and needs implementation code written. Gemini receives the spec plus RAG codebase context, writes the code, and raises a merge request. Claude reviews the output before MR is raised (Layer A) and again as an inline MR comment (Layer B).
origin: REDQ
---

# Gemini code executor

Delegates implementation tasks to Gemini via the bridge service,
then returns the result to Claude for review.

## When to activate

- Requirements and acceptance criteria are finalised
- Feature involves Spring Boot, GKE service, or OMS saga logic
- Need working code and optional MR raised against a target branch

## Complexity scoring

Score the task before routing to select the cheapest capable model:

| Score | Complexity | Gemini model     | Est. cost |
|-------|------------|------------------|-----------|
| 1-3   | simple     | gemini-2.0-flash | ~$0.001   |
| 4-6   | medium     | gemini-2.0-flash | ~$0.003   |
| 7-10  | complex    | gemini-2.5-pro   | ~$0.02    |

Keywords that raise score to complex: saga, compensation, orchestrat,
multi-lob, rollback, distributed, transaction.

## Prompt template for Gemini

You are a senior Java Spring Boot engineer at AirAsia REDQ.

Task: {feature_description}
Acceptance criteria: {acceptance_criteria}
Codebase context from ChromaDB RAG: {rag_context}

Constraints:
- Follow repository layer pattern (no raw SQL)
- JWT validation via Kong gateway RS256, do not bypass
- Use CompletableFuture for parallel LOB calls where applicable
- Saga compensation must target only the failed LOB
- No hardcoded secrets, use environment variables
- All public methods must have Javadoc

Output: Return ONLY valid Java code. No explanation, no markdown fences.

## Layer A review (before MR is raised)

After Gemini returns code, Claude reviews internally against AC.
Score less than 7: fix request back to Gemini (max 2 retries).
Score 7 or above: approved, proceed to raise MR.
Implemented in bridge/orchestrator.py review_code().

## Layer B review (after MR is raised)

When MR is raised the GitHub/GitLab webhook fires automatically.
Claude posts an inline review comment visible to the whole team.
Covers AI-generated AND human-written PRs.
Implemented in bridge/webhook_reviewer.py.
Register webhook: Repo Settings > Webhooks > Add webhook.
Events: pull_request opened, synchronize, reopened.

## Security checklist

- No PII or real credentials in the task payload
- Task payload scanned by LLM Guard before dispatch
- Bridge service JWT short-lived (less than 1h expiry)
- Gemini output scanned by Semgrep OWASP Top 10 and p/secrets

## Integration with other skills

| Next step           | Skill or command           |
|---------------------|----------------------------|
| Code review A       | bridge/orchestrator.py     |
| Code review B       | bridge/webhook_reviewer.py |
| Generate unit tests | springboot-tdd skill       |
| Security scan       | security-scan AgentShield  |
| Log cost            | cost-aware-llm-pipeline    |
| Notify developer    | Telegram or Slack bot      |

## Anti-patterns to avoid

- Sending vague tasks without full AC and RAG context
- Skipping Claude review before MR is raised
- Using Gemini Pro for simple CRUD (wastes budget)
- Raising MR before output firewall passes
- Retrying more than 2 times, escalate to engineer instead
