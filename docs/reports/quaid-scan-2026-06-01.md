# quaid-scanner Report: /Users/karstenwade/Projects/AINative-Studio/src/nextjs-zerodb-doc-search

**Score:** 🔴 1.2/10 — CRITICAL risk
**Maturity:** sandbox | **Depth:** standard | **Duration:** 0.2s
**Scanned:** 2026-06-01T21:43:38.122Z

## Pillar Scores

| Pillar | Score | Weight | Findings |
|--------|-------|--------|----------|
| Security | 0.0 | 25% | 0C 45W 1I |
| Governance | 0.0 | 20% | 1C 3W 10I |
| Community | 0.0 | 15% | 0C 4W 9I |
| AI Readiness | 3.5 | 15% | 0C 4W 1I |
| Inclusive Language | 0.0 | 15% | 0C 4W 19I |
| Technical Rigor | 6.5 | 10% | 0C 1W 4I |

## Critical Findings

### vendor-neutrality-critical-concentration
**Pillar:** Governance | **Category:** vendor-neutrality

Project is dominated by ainative.studio (100% of commits)

_(source: computed heuristic)_

**Suggestion:** Diversify contributors across multiple organizations to reduce single-vendor risk

**Reference:** https://chaoss.community/metric-project-sponsorship/

## Warnings

- **[TIMEOUT-binary-artifacts]** Scanner "binary-artifacts" timed out after undefinedms *(Increase scannerTimeout in configuration or check network connectivity)*
- **[TIMEOUT-dep-pinning-docker]** Scanner "dep-pinning-docker" timed out after undefinedms *(Increase scannerTimeout in configuration or check network connectivity)*
- **[dep-pinning-packages-1]** Loosely pinned dependency "@radix-ui/react-dialog": "^1.0.3" uses ^ prefix in dependencies *(Consider pinning "@radix-ui/react-dialog" to an exact version for reproducible builds)*
- **[dep-pinning-packages-2]** Loosely pinned dependency "@radix-ui/react-label": "^2.0.1" uses ^ prefix in dependencies *(Consider pinning "@radix-ui/react-label" to an exact version for reproducible builds)*
- **[dep-pinning-packages-3]** Loosely pinned dependency "ai": "^2.1.3" uses ^ prefix in dependencies *(Consider pinning "ai" to an exact version for reproducible builds)*
- **[dep-pinning-packages-4]** Loosely pinned dependency "class-variance-authority": "^0.4.0" uses ^ prefix in dependencies *(Consider pinning "class-variance-authority" to an exact version for reproducible builds)*
- **[dep-pinning-packages-5]** Loosely pinned dependency "clsx": "^1.2.1" uses ^ prefix in dependencies *(Consider pinning "clsx" to an exact version for reproducible builds)*
- **[dep-pinning-packages-6]** Loosely pinned dependency "cmdk": "^0.2.0" uses ^ prefix in dependencies *(Consider pinning "cmdk" to an exact version for reproducible builds)*
- **[dep-pinning-packages-7]** Loosely pinned dependency "common-tags": "^1.8.2" uses ^ prefix in dependencies *(Consider pinning "common-tags" to an exact version for reproducible builds)*
- **[dep-pinning-packages-8]** Loosely pinned dependency "github-slugger": "^2.0.0" uses ^ prefix in dependencies *(Consider pinning "github-slugger" to an exact version for reproducible builds)*
- **[dep-pinning-packages-9]** Loosely pinned dependency "gpt3-tokenizer": "^1.1.5" uses ^ prefix in dependencies *(Consider pinning "gpt3-tokenizer" to an exact version for reproducible builds)*
- **[dep-pinning-packages-10]** Loosely pinned dependency "lucide-react": "^0.128.0" uses ^ prefix in dependencies *(Consider pinning "lucide-react" to an exact version for reproducible builds)*
- **[dep-pinning-packages-11]** Loosely pinned dependency "mdast": "^3.0.0" uses ^ prefix in dependencies *(Consider pinning "mdast" to an exact version for reproducible builds)*
- **[dep-pinning-packages-12]** Loosely pinned dependency "mdast-util-from-markdown": "^1.2.0" uses ^ prefix in dependencies *(Consider pinning "mdast-util-from-markdown" to an exact version for reproducible builds)*
- **[dep-pinning-packages-13]** Loosely pinned dependency "mdast-util-mdx": "^2.0.0" uses ^ prefix in dependencies *(Consider pinning "mdast-util-mdx" to an exact version for reproducible builds)*
- **[dep-pinning-packages-14]** Loosely pinned dependency "mdast-util-to-markdown": "^1.5.0" uses ^ prefix in dependencies *(Consider pinning "mdast-util-to-markdown" to an exact version for reproducible builds)*
- **[dep-pinning-packages-15]** Loosely pinned dependency "mdast-util-to-string": "^3.1.1" uses ^ prefix in dependencies *(Consider pinning "mdast-util-to-string" to an exact version for reproducible builds)*
- **[dep-pinning-packages-16]** Loosely pinned dependency "micromark-extension-mdxjs": "^1.0.0" uses ^ prefix in dependencies *(Consider pinning "micromark-extension-mdxjs" to an exact version for reproducible builds)*
- **[dep-pinning-packages-17]** Loosely pinned dependency "tailwind-merge": "^1.10.0" uses ^ prefix in dependencies *(Consider pinning "tailwind-merge" to an exact version for reproducible builds)*
- **[dep-pinning-packages-18]** Loosely pinned dependency "tailwindcss-animate": "^1.0.5" uses ^ prefix in dependencies *(Consider pinning "tailwindcss-animate" to an exact version for reproducible builds)*
- **[dep-pinning-packages-19]** Loosely pinned dependency "typescript": "^4.9.5" uses ^ prefix in dependencies *(Consider pinning "typescript" to an exact version for reproducible builds)*
- **[dep-pinning-packages-20]** Loosely pinned dependency "unist-builder": "^3.0.1" uses ^ prefix in dependencies *(Consider pinning "unist-builder" to an exact version for reproducible builds)*
- **[dep-pinning-packages-21]** Loosely pinned dependency "unist-util-filter": "^4.0.1" uses ^ prefix in dependencies *(Consider pinning "unist-util-filter" to an exact version for reproducible builds)*
- **[dep-pinning-packages-22]** Loosely pinned dependency "yargs": "^17.7.2" uses ^ prefix in dependencies *(Consider pinning "yargs" to an exact version for reproducible builds)*
- **[dep-pinning-packages-23]** Loosely pinned dependency "@testing-library/jest-dom": "^6.9.1" uses ^ prefix in devDependencies *(Consider pinning "@testing-library/jest-dom" to an exact version for reproducible builds)*
- **[dep-pinning-packages-24]** Loosely pinned dependency "@testing-library/react": "^16.3.0" uses ^ prefix in devDependencies *(Consider pinning "@testing-library/react" to an exact version for reproducible builds)*
- **[dep-pinning-packages-25]** Loosely pinned dependency "@types/common-tags": "^1.8.1" uses ^ prefix in devDependencies *(Consider pinning "@types/common-tags" to an exact version for reproducible builds)*
- **[dep-pinning-packages-26]** Loosely pinned dependency "@types/estree": "^1.0.0" uses ^ prefix in devDependencies *(Consider pinning "@types/estree" to an exact version for reproducible builds)*
- **[dep-pinning-packages-27]** Loosely pinned dependency "@types/jest": "^30.0.0" uses ^ prefix in devDependencies *(Consider pinning "@types/jest" to an exact version for reproducible builds)*
- **[dep-pinning-packages-28]** Loosely pinned dependency "@types/mdast": "^3.0.11" uses ^ prefix in devDependencies *(Consider pinning "@types/mdast" to an exact version for reproducible builds)*
- **[dep-pinning-packages-29]** Loosely pinned dependency "@types/node-fetch": "^2.6.11" uses ^ prefix in devDependencies *(Consider pinning "@types/node-fetch" to an exact version for reproducible builds)*
- **[dep-pinning-packages-30]** Loosely pinned dependency "@types/yargs": "^17.0.24" uses ^ prefix in devDependencies *(Consider pinning "@types/yargs" to an exact version for reproducible builds)*
- **[dep-pinning-packages-31]** Loosely pinned dependency "autoprefixer": "^10.4.14" uses ^ prefix in devDependencies *(Consider pinning "autoprefixer" to an exact version for reproducible builds)*
- **[dep-pinning-packages-32]** Loosely pinned dependency "dotenv": "^16.0.3" uses ^ prefix in devDependencies *(Consider pinning "dotenv" to an exact version for reproducible builds)*
- **[dep-pinning-packages-33]** Loosely pinned dependency "jest": "^30.2.0" uses ^ prefix in devDependencies *(Consider pinning "jest" to an exact version for reproducible builds)*
- **[dep-pinning-packages-34]** Loosely pinned dependency "jest-environment-node": "^30.2.0" uses ^ prefix in devDependencies *(Consider pinning "jest-environment-node" to an exact version for reproducible builds)*
- **[dep-pinning-packages-35]** Loosely pinned dependency "postcss": "^8.4.31" uses ^ prefix in devDependencies *(Consider pinning "postcss" to an exact version for reproducible builds)*
- **[dep-pinning-packages-36]** Loosely pinned dependency "prettier": "^2.8.7" uses ^ prefix in devDependencies *(Consider pinning "prettier" to an exact version for reproducible builds)*
- **[dep-pinning-packages-37]** Loosely pinned dependency "tailwindcss": "^3.2.7" uses ^ prefix in devDependencies *(Consider pinning "tailwindcss" to an exact version for reproducible builds)*
- **[dep-pinning-packages-38]** Loosely pinned dependency "ts-jest": "^29.4.5" uses ^ prefix in devDependencies *(Consider pinning "ts-jest" to an exact version for reproducible builds)*
- **[dep-pinning-packages-39]** Loosely pinned dependency "tsx": "^3.12.6" uses ^ prefix in devDependencies *(Consider pinning "tsx" to an exact version for reproducible builds)*
- **[dep-pinning-packages-40]** No package-lock.json found. Lock files ensure reproducible installs *(Run "npm install" to generate a package-lock.json)*
- **[TIMEOUT-openssf-local-checks]** Scanner "openssf-local-checks" timed out after undefinedms *(Increase scannerTimeout in configuration or check network connectivity)*
- **[TIMEOUT-openssf-scorecard]** Scanner "openssf-scorecard" timed out after undefinedms *(Increase scannerTimeout in configuration or check network connectivity)*
- **[TIMEOUT-token-permissions]** Scanner "token-permissions" timed out after undefinedms *(Increase scannerTimeout in configuration or check network connectivity)*
- **[TIMEOUT-clearly-defined]** Scanner "clearly-defined" timed out after undefinedms *(Increase scannerTimeout in configuration or check network connectivity)*
- **[governance-classification-1]** Unclear governance model — best guess is "Corporate" with low confidence (38%) *(Document the governance model explicitly in GOVERNANCE.md for clarity)*
- **[TIMEOUT-license-header-scanner]** Scanner "license-header-scanner" timed out after undefinedms *(Increase scannerTimeout in configuration or check network connectivity)*
- **[contributor-data-1]** 1 unique contributor with 15 commits in the last 12 months *(Single contributor detected — consider recruiting additional maintainers)*
- **[contributor-funnel-2]** Conversion rates: casual→regular 0%, regular→core 0% *(Low casual-to-regular conversion suggests contributor onboarding friction)*
- **[psych-safety-1]** No Code of Conduct found *(Add a CODE_OF_CONDUCT.md — see https://www.contributor-covenant.org/)*
- **[support-channels-1]** No SUPPORT.md or .github/SUPPORT.md found *(Add a SUPPORT.md documenting how users can get help)*
- **[TIMEOUT-ai-repo-detection]** Scanner "ai-repo-detection" timed out after undefinedms *(Increase scannerTimeout in configuration or check network connectivity)*
- **[TIMEOUT-dataset-provenance]** Scanner "dataset-provenance" timed out after undefinedms *(Increase scannerTimeout in configuration or check network connectivity)*
- **[TIMEOUT-model-card-detection]** Scanner "model-card-detection" timed out after undefinedms *(Increase scannerTimeout in configuration or check network connectivity)*
- **[TIMEOUT-model-card-scoring]** Scanner "model-card-scoring" timed out after undefinedms *(Increase scannerTimeout in configuration or check network connectivity)*
- **[TIMEOUT-diminishing-language-scanner]** Scanner "diminishing-language-scanner" timed out after undefinedms *(Increase scannerTimeout in configuration or check network connectivity)*
- **[TIMEOUT-inclusive-code-scanner]** Scanner "inclusive-code-scanner" failed: Cannot read properties of undefined (reading 'termListUrl') *(Check scanner implementation for errors)*
- **[TIMEOUT-inclusive-doc-scanner]** Scanner "inclusive-doc-scanner" failed: Cannot read properties of undefined (reading 'termListUrl') *(Check scanner implementation for errors)*
- **[TIMEOUT-inclusive-naming-scanner]** Scanner "inclusive-naming-scanner" failed: Cannot read properties of undefined (reading 'termListUrl') *(Check scanner implementation for errors)*
- **[interaction-templates-1]** No issue templates configured *(Add .github/ISSUE_TEMPLATE/ with bug report and feature request templates)*

## Info

- **[branch-protection-1]** GitHub token not provided. Cannot check branch protection settings.
- **[asset-protection-1]** No trademark policy found (optional)
- **[asset-protection-2]** No export control documentation found (optional)
- **[asset-protection-3]** No CLA or DCO requirement detected
- **[asset-protection-4]** Contributor friction level: Low
- **[bus-factor-1]** Bus factor: 1, Elephant factor: 100% (1 contributors, 15 commits in last 12 months)
- **[dep-license-scanning-1]** package.json found but node_modules not installed — cannot scan dependency licenses
- **[governance-detection-1]** No governance documentation found
- **[license-compatibility-1]** Project license is Apache-2.0 — no installed dependencies to check compatibility
- **[vendor-neutrality-domain-count]** Found 1 unique email domain(s) across 15 commits
- **[vendor-neutrality-no-succession]** No succession planning documentation found
- **[burnout-detection-1]** Burnout detection requires a GitHub token
- **[contributor-data-2]** Contributor emails span 1 domain
- **[contributor-funnel-1]** Contributor funnel: 0 core, 1 regular, 0 casual (1 total)
- **[funding-1]** No funding infrastructure detected
- **[issue-closure-1]** Issue closure analysis requires a GitHub token
- **[response-classification-1]** Response classification requires a GitHub token
- **[response-time-1]** Response time analysis requires a GitHub token
- **[stale-bot-1]** No stale bot configured
- **[support-channels-2]** Support channels detected: discord
- **[agentic-rules-1]** No AI agent configuration files detected
- **[AK-GIT-CLONE-README.md:126]** Assumed knowledge: "clone" operation used without explanation
- **[AK-GIT-CLONE-README.md:129]** Assumed knowledge: "clone" operation used without explanation
- **[AK-GIT-CLONE-README.md:130]** Assumed knowledge: "clone" operation used without explanation
- **[AK-GIT-FORK-README.md:692]** Assumed knowledge: "fork" operation used without explanation
- **[AK-GIT-BRANCH-README.md:693]** Assumed knowledge: "branch" operation used without explanation
- **[AK-ACRONYM-FREE-README.md:26]** Undefined acronym "FREE" may confuse newcomers
- **[AK-ACRONYM-RAG-README.md:58]** Undefined acronym "RAG" may confuse newcomers
- **[AK-ACRONYM-GPT-README.md:64]** Undefined acronym "GPT" may confuse newcomers
- **[AK-ACRONYM-LLM-README.md:124]** Undefined acronym "LLM" may confuse newcomers
- **[AK-ACRONYM-POST-README.md:208]** Undefined acronym "POST" may confuse newcomers
- **[AK-ACRONYM-ONE-README.md:213]** Undefined acronym "ONE" may confuse newcomers
- **[AK-ACRONYM-CALL-README.md:213]** Undefined acronym "CALL" may confuse newcomers
- **[AK-ACRONYM-BAAI-README.md:227]** Undefined acronym "BAAI" may confuse newcomers
- **[AK-ACRONYM-SHA-README.md:306]** Undefined acronym "SHA" may confuse newcomers
- **[AK-ACRONYM-JWT-README.md:336]** Undefined acronym "JWT" may confuse newcomers
- **[AK-ACRONYM-YOUR-README.md:460]** Undefined acronym "YOUR" may confuse newcomers
- **[AK-ACRONYM-COMPANY-README.md:460]** Undefined acronym "COMPANY" may confuse newcomers
- **[AK-ACRONYM-ECS-README.md:522]** Undefined acronym "ECS" may confuse newcomers
- **[AK-ACRONYM-LICENSE-README.md:702]** Undefined acronym "LICENSE" may confuse newcomers
- **[linter-config-2]** Linter config found but no lint step detected in CI workflows
- **[release-cadence-1]** No releases or version tags found
- **[test-coverage-3]** No coverage badge found in README
- **[semver-validation-1]** No git tags found — cannot validate SemVer

## Recommendations

- **[HIGH impact / medium effort]** Diversify contributors across multiple organizations to reduce single-vendor risk
  - https://chaoss.community/metric-project-sponsorship/
- **[MEDIUM impact / low effort]** Increase scannerTimeout in configuration or check network connectivity
- **[MEDIUM impact / low effort]** Consider pinning "@radix-ui/react-dialog" to an exact version for reproducible builds
- **[MEDIUM impact / low effort]** Increase scannerTimeout in configuration or check network connectivity
- **[MEDIUM impact / low effort]** Document the governance model explicitly in GOVERNANCE.md for clarity
- **[MEDIUM impact / low effort]** Single contributor detected — consider recruiting additional maintainers
- **[MEDIUM impact / low effort]** Low casual-to-regular conversion suggests contributor onboarding friction
- **[MEDIUM impact / low effort]** Add a CODE_OF_CONDUCT.md — see https://www.contributor-covenant.org/
- **[MEDIUM impact / low effort]** Add a SUPPORT.md documenting how users can get help
- **[MEDIUM impact / low effort]** Increase scannerTimeout in configuration or check network connectivity
- **[MEDIUM impact / low effort]** Increase scannerTimeout in configuration or check network connectivity
- **[MEDIUM impact / low effort]** Check scanner implementation for errors
- **[MEDIUM impact / low effort]** Add .github/ISSUE_TEMPLATE/ with bug report and feature request templates

## Score Rationale

Overall score is a weighted sum of six pillar scores (each scored 0–10).

| Pillar | Weight | Raw Score | Contribution |
|--------|--------|-----------|-------------|
| Security | 25% | 0.0 | 0.00 |
| Governance | 20% | 0.0 | 0.00 |
| Community | 15% | 0.0 | 0.00 |
| AI Readiness | 15% | 3.5 | 0.53 |
| Inclusive Language | 15% | 0.0 | 0.00 |
| Technical Rigor | 10% | 6.5 | 0.65 |
| **Overall** | **100%** | | **1.20** |

---
*quaid-scanner v0.1.2 | 2026-06-01T21:43:38.122Z*
*Commit: 93129379efc2ad842b2216065b9fe474eae31a03*