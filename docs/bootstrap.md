# Bootstrap and runtime setup

ADF is text policy. Its files do not run or authorize agents on their own.

## First-time copy-paste onboarding
Start with the complete [bootstrap + orchestrator and independent reviewer prompts in the README](../README.md#start-here--integrate-adf-into-a-new-project). The coding agent prepares the integration in the product repository, identifies missing inputs, and presents the plan before the owner grants external write/merge/automation authority. Keep the framework repo read-only during adoption.

## Owner setup
1. Choose an immutable ADF revision (resolve the GitHub commit to full SHA). Make the private framework readable to each authorized agent, or copy the reviewed files into your project; do not embed tokens in prompts/repository.
2. Install `AGENTS.md`, `rules/`, `prompts/`, applicable profiles and templates into `.adf/framework/` in the product repository, or use an equivalent read-only checkout. If using Git, clone the framework into a separate directory with normal authorized credentials and checkout the pinned commit. Do not copy its Git metadata. Record the SHA and confirm file contents match it. Keep the product root AGENTS.md pointing to that approved revision.
3. Copy and complete project-config.yaml and project-AGENTS.md. Set exact named repo, allowed role permissions and actual commands. Commit through the product's approved process. Templates default to disabled external writes and merge. A config file or prompt alone cannot confer GitHub privileges; configure actual least-privilege access and protections separately. Leave unavailable capabilities OFF.
4. Set worker count, optional total active-agent cap, per-role provider/model, optional individual worker overrides and cost limits (five implementation slots is the proposed default). See [parallel agent policy](../rules/parallel-agents.md#models-and-concurrency). Explicit unavailable models must be held, not silently replaced. Define scope, requirements, branch names, issue/PR marker, reviewer marker, evidence storage and language. Decide whether local fallback is enabled, without increasing billing.
5. Launch roles through the supported agent provider (Cursor, Codex, other or manual). Feed the pinned rules plus selected prompt and project config. If a provider has no worktree isolation, create separate clones/branches manually or lower concurrency. An existing PR owner retains its slot.

## Session starter
Copy to your chosen orchestrator after filling the placeholders:
```text
Work only in <owner/repo>. Read AGENTS.md and .adf/project.yaml.
Load the pinned ADF revision <full SHA> and follow prompts/orchestrator.md.
Use at most five implementation slots (or approved config), retain active PR
owners, and prioritize existing PR feedback. Give each worker its own issue,
internal branch and isolated workspace. Dispatch only actual supported
agents/models, and verify exclusive assignment. Follow ADF evidence and
independent review gates. Do not authorize yourselves to merge or spend.
```

## Configure review and catch-up
Create a separate independent reviewer with actual read authority and, only if granted, issue/comment/merge permissions. Configure supported PR/review/check event listeners with repository filter and deduplication. Use the reviewer prompt and automation policy. Configure periodic catch-up with separate schedule, default hourly and ten-minute webhook grace, and persist decision state or reconstruct from marked comments. An event should not stop persistent listening. If platform cannot install webhook, disclose limitation and use supported scheduled/active-session polling instead.

Do not reuse an existing product's automation for another product by expanding its repo scope. Each product needs explicit authorization and separate configuration. Prefer least privilege. If independent actor identity cannot be represented safely, hold rather than self-approve.

## First integration
Validate [acceptance scenarios](acceptance-scenarios.md) in a sandbox or controlled test repo without spending extra CI. Confirm issue/PR templates, test artifact access, exact SHA checks and merge rejection on mismatched head before enabling auto-merge. Exercise the workflow on a modest independent issue, then scale workers. For future updates, review and pin a new version explicitly; never silently replace policy.
