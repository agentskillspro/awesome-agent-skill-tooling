# Awesome Agent Skill Tooling

A curated list of open source tools, specifications and research for building, checking, securing, distributing and evaluating Agent Skills (SKILL.md)..

An Agent Skill is a folder with a `SKILL.md` file: a short description that tells an AI agent when the skill applies, followed by instructions, and optionally scripts and reference files the agent can use. Coding agents such as Claude Code, Codex, Gemini CLI and OpenCode load skills on demand, so a team can teach an agent a task once and reuse it. Many lists already collect skills themselves. This list is about the tooling around them: the specification, the agents that load skills, installers and registries, linters and debuggers that check a skill before it ships, scanners that look for unsafe skills, and benchmarks that measure whether a skill actually helps.

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" are projects by the maintainers of this list, and entries marked "(maintained by the list authors' affiliates)" come from organisations run by the same people; see [Disclosure](#disclosure).

## Contents

- [Specification and guides](#specification-and-guides)
- [Agents and frameworks that load skills](#agents-and-frameworks-that-load-skills)
- [Installers, loaders and package managers](#installers-loaders-and-package-managers)
- [Authoring and optimisation](#authoring-and-optimisation)
- [Validation, linting and debugging](#validation-linting-and-debugging)
- [Security scanning](#security-scanning)
- [Evaluation and benchmarks](#evaluation-and-benchmarks)
- [Registries and reference collections](#registries-and-reference-collections)
- [Research](#research)
- [Related lists](#related-lists)

## Specification and guides

- [Agent Skills client showcase](https://agentskills.io/clients) - Directory of agent products that support the Agent Skills format, with links to their skills documentation.
- [Agent Skills specification](https://github.com/agentskills/agentskills) - Open specification and documentation for the Agent Skills format, maintained as a cross-vendor standard.
- [Equipping agents for the real world with Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills) - Anthropic engineering article that introduces Agent Skills and the progressive disclosure design behind them.
- [skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) - Apache-2.0 skill from Anthropic's skills repository that guides an agent through writing, testing and improving a new skill.

## Agents and frameworks that load skills

- [Codex](https://github.com/openai/codex) - OpenAI's terminal coding agent, which discovers and loads Agent Skills from the repository and user folders.
- [fast-agent](https://github.com/evalstate/fast-agent) - Python framework for building and evaluating agents with support for Agent Skills, MCP, ACP and A2A.
- [Gemini CLI](https://github.com/google-gemini/gemini-cli) - Google's open source terminal agent for Gemini models, with Agent Skills support.
- [goose](https://github.com/aaif-goose/goose) - Extensible open source AI agent for the desktop and terminal that can load Agent Skills.
- [Letta Code](https://github.com/letta-ai/letta-code) - Stateful coding agent harness from Letta with persistent memory that loads global, project-scoped and agent-scoped skills.
- [Mistral Vibe](https://github.com/mistralai/mistral-vibe) - Minimal command-line coding agent from Mistral AI with Agent Skills support.
- [nanobot](https://github.com/HKUDS/nanobot) - Lightweight open source personal agent from HKUDS that supports the Agent Skills format.
- [OpenCode](https://github.com/anomalyco/opencode) - Open source terminal coding agent that supports many model providers and loads Agent Skills.
- [OpenHands](https://github.com/OpenHands/OpenHands) - Open source platform for AI software development agents, with support for the Agent Skills format.
- [pi](https://github.com/earendil-works/pi) - Agent toolkit with a unified LLM API, an agent loop and a coding agent CLI that loads Agent Skills.
- [Spring AI Agent Utils](https://github.com/spring-ai-community/spring-ai-agent-utils) - Spring AI library that brings Claude Code-style tools and Agent Skills to Java applications.
- [VT Code](https://github.com/vinhnx/VTCode) - Open-source terminal coding agent harness that loads skills, MCP servers and plugins on demand.

## Installers, loaders and package managers

- [asp](https://github.com/agentskillspro/asp) - Command-line tool for installing and verifying Agent Skills, and for buying them from the AgentSkillsPro marketplace (maintained by the list authors).
- [OpenSkills](https://github.com/numman-ali/openskills) - Universal skills loader that makes Agent Skills available to coding agents other than Claude Code.
- [SkillPort](https://github.com/gotalab/skillport) - Toolkit for validating, managing and delivering Agent Skills to any agent through a CLI or an MCP server.
- [skills](https://github.com/vercel-labs/skills) - Command-line tool (`npx skills`) from Vercel Labs for finding, adding and managing Agent Skills across coding agents.
- [skillterm](https://github.com/agentskillspro/skillterm) - Generates and installs Agent Skills for command-line tools using the LLM you already have (maintained by the list authors).
- [Skillz](https://github.com/intellectronica/skillz) - MCP server that loads Agent Skills for clients without native skills support.

## Authoring and optimisation

- [Skill Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) - Converts documentation websites, GitHub repositories and PDFs into Agent Skills.
- [SkillOpt](https://github.com/microsoft/SkillOpt) - Microsoft research code for optimising natural-language skills for frozen LLM agents in text space.

## Validation, linting and debugging

- [blogus](https://github.com/agentskillspro/blogus) - Locks the prompts, SKILL.md files, AGENTS.md and LLM calls a repository ships and flags changes to them in CI (maintained by the list authors).
- [harness-eval](https://github.com/redhat-community-ai-tools/harness-eval) - Lints, reviews and security-audits a coding agent harness, including its skills, hooks and MCP configuration.
- [pruf](https://github.com/agentskillspro/pruf) - Checks every Agent Skill in a project offline, explains why a skill does not trigger and blocks broken skills in CI (maintained by the list authors).
- [skills-ref](https://github.com/agentskills/agentskills/tree/main/skills-ref) - Reference Python library and CLI from the specification repository for parsing and validating SKILL.md files.
- [skillsdbg](https://github.com/agentskillspro/skillsdbg) - Renders a SKILL.md the way Claude Code loads it, checks it with safe auto-fixes, and ships a language server, debugger and MCP server (maintained by the list authors).

## Security scanning

- [agent-scan](https://github.com/snyk/agent-scan) - Snyk security scanner for AI agents, MCP servers and Agent Skills.
- [agent-skill-audit](https://github.com/kally-xy/agent-skill-audit) - Read-only Python CLI that audits Agent Skill folders for risky scripts, leaked secrets and structural problems before installation.
- [kungfu](https://github.com/agentskillspro/kungfu) - Self-hosted single-binary server that scans, sandboxes and serves Agent Skills for a team (maintained by the list authors).
- [Nova-Proximity](https://github.com/Nova-Hunting/nova-proximity) - Security scanner for MCP servers and Agent Skills built on NOVA detection rules.
- [Skill Scanner](https://github.com/cisco-ai-defense/skill-scanner) - Cisco AI Defense scanner that detects prompt injection, data exfiltration and malicious code patterns in Agent Skills.
- [SkillHawk](https://github.com/Berserk-hub150/skillhawk) - Zero-dependency static scanner for Agent Skills, SKILL.md files and MCP configuration that never runs the target.

## Evaluation and benchmarks

- [agent-skills-eval](https://github.com/darkrishabh/agent-skills-eval) - Test runner for Agent Skills that runs evals to measure whether a skill improves a model's results on a task.
- [Sample agent skill eval](https://github.com/aws-samples/sample-agent-skill-eval) - AWS sample evaluation framework that audits an Agent Skill for safety, quality, reliability and cost efficiency.
- [skillsarena](https://github.com/agentskillspro/skillsarena) - Self-hosted platform for real-task skill challenges, leaderboards and head-to-head comparisons of Agent Skills (maintained by the list authors).
- [SkillsBench](https://github.com/benchflow-ai/skillsbench) - Benchmark that measures how well skills work and how effectively agents use them across diverse tasks.

## Registries and reference collections

- [Awesome Copilot](https://github.com/github/awesome-copilot) - GitHub's community collection of instructions, agents and skills for GitHub Copilot.
- [Cloudflare skills](https://github.com/cloudflare/skills) - Cloudflare's Agent Skills for building on Workers, Wrangler and its other developer products.
- [Gemini skills](https://github.com/google-gemini/gemini-skills) - Google's skills for working with the Gemini API, SDKs and agent interactions.
- [Hugging Face skills](https://github.com/huggingface/skills) - Hugging Face's Agent Skills for working with the Hub, datasets and model training.
- [kungfu-registry](https://github.com/agentskillspro/kungfu-registry) - Public skill registry for kungfu in which every skill is security-scanned before it is served (maintained by the list authors).
- [Microsoft skills](https://github.com/microsoft/skills) - Microsoft's skills, custom agents and AGENTS.md files that ground coding agents in its SDKs.
- [pruf-registry](https://github.com/agentskillspro/pruf-registry) - Registry of free Agent Skills, each checked by pruf before merge (maintained by the list authors).
- [Sentry skills](https://github.com/getsentry/skills) - Agent Skills the Sentry team uses for its own development work.
- [Superpowers](https://github.com/obra/superpowers) - Skills library and software development method for coding agents, with skills for planning, testing and debugging.
- [Trail of Bits skills](https://github.com/trailofbits/skills) - Trail of Bits skills for security research, vulnerability detection and audit workflows.

## Research

- [Authoring Agent Skills: A Software-Engineering Approach](https://arxiv.org/abs/2607.25032) - Paper (2026) that applies software engineering practice to writing and maintaining Agent Skills.
- [GitSkills: A Dataset of Agent Skills on GitHub](https://arxiv.org/abs/2608.10906) - Paper (2026) that collects and analyses Agent Skills published in public GitHub repositories.
- [MalSkillBench: A Runtime-Verified Benchmark of Malicious Agent Skills](https://arxiv.org/abs/2606.07131) - Paper (2026) introducing a benchmark of malicious skills whose behaviour is confirmed at run time, for testing skill scanners.
- [Report: Progressive Disclosure of Agent Skills](https://arxiv.org/abs/2609.35692) - Report (2026) on how agents load skill metadata first and full instructions only when needed.
- [SkillReducer: Optimizing LLM Agent Skills for Token Efficiency](https://arxiv.org/abs/2603.29919) - Paper (2026) on shortening skills to reduce token use while keeping their effect.
- [SkillsBench: Benchmarking How Well Agent Skills Work Across Diverse Tasks](https://arxiv.org/abs/2602.12670) - Paper (2026) introducing the SkillsBench benchmark for measuring the effect of skills on agent tasks.
- [SkillTester: Benchmarking Utility and Security of Agent Skills](https://arxiv.org/abs/2603.28815) - Paper (2026) that benchmarks both the usefulness and the security of Agent Skills.

## Related lists

- [awesome-agent-instructions](https://github.com/agentskillspro/awesome-agent-instructions) - Formats, tools and research for AGENTS.md, CLAUDE.md and other agent instruction files (maintained by the list authors).
- [awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) - Tutorials, guides and directories of Agent Skills.
- [awesome-agent-skills-security](https://github.com/LLMSecurity/awesome-agent-skills-security) - Research on attacks against and defences for Agent Skills.
- [awesome-claude-skills (ComposioHQ)](https://github.com/ComposioHQ/awesome-claude-skills) - Claude Skills, resources and tools.
- [awesome-claude-skills (travisvn)](https://github.com/travisvn/awesome-claude-skills) - Claude Skills and resources, with a focus on Claude Code.
- [awesome-llm-testing](https://github.com/goodput-dev/awesome-llm-testing) - Tools for testing LLM applications (maintained by the list authors' affiliates).
- [awesome-prompt-languages](https://github.com/agentskillspro/awesome-prompt-languages) - Prompt languages, file formats and structured generation tools (maintained by the list authors).

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by agentskillspro, which also maintains this list. Entries marked "(maintained by the list authors' affiliates)" are maintained by other organisations run by the same people. All of them are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
