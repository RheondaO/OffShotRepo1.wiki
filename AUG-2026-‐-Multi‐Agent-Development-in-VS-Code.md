# Multi-Agent Development Guide for Visual Studio Code

Multi-agent development in Visual Studio Code enables parallel task execution by running multiple specialized AI agents simultaneously. Agents can operate across independent chat threads, dedicated workspace windows, or through automated parent-to-subagent delegation.

---

## Core Workflows

* **Parallel Sessions:** Run independent agent threads in side-by-side editor panels. For example, use one session for interactive feature development while running a background session to generate unit tests or documentation.
* **Dedicated Agents Window:** Manage agent tasks across multiple repositories from a single dashboard by running `code --agents` in the terminal or selecting **Open in Agents** from the VS Code title bar.
* **Subagent Delegation:** A primary coordinator agent can spawn specialized subagents to run background tasks concurrently (e.g., security profiling, linting, or accessibility checks).
* **Model Mixing:** Assign different AI models or providers to specific agent tasks based on specialization (e.g., using fast light models for formatting and heavy reasoning models for architectural design).

---

## Managing Agents

### Adding Agents

1. **Install Extension Agents:**
* Open the Extensions panel (`Ctrl+Shift+X` / `Cmd+Shift+X`).
* Search for and install agent-enabled extensions (such as GitHub Copilot Chat or external agent harnesses).


2. **Configure Custom Workspace Agents:**
* Create a `.github/agents/` folder in your project root.
* Add a Markdown configuration file (e.g., `code-reviewer.agent.md`) defining the agent's role, instructions, and tool access:
```markdown
---
name: CodeReviewer
description: Reviews pull requests for security and style compliance.
user-invocable: true
---
You are a senior code reviewer. Analyze staged changes for performance bottlenecks and security risks.

```




3. **Enable Subagents:**
* Open Settings (`Ctrl+,` / `Cmd+,`) and search for `chat.subagents`.
* Toggle subagent execution to **Enabled** so primary agents can spawn background sub-tasks automatically.



### Removing or Disabling Agents

1. **Remove Custom Agents:**
* Delete or relocate the targeted `.agent.md` file from your `.github/agents/` repository folder. VS Code will immediately unregister the agent.


2. **Disable Extension Agents:**
* Open the Extensions panel (`Ctrl+Shift+X` / `Cmd+Shift+X`).
* Locate the agent extension, click the **Gear** icon, and select **Disable** (Workspace or Global) or **Uninstall**.


3. **Terminate Active Sessions:**
* Open the **Agent Sessions** sidebar.
* Hover over the active session you want to close and click **Delete / Terminate Session** to free memory and halt execution.


4. **Restrict Invocations:**
* To keep an agent active for background sub-tasks only while hiding it from manual chat selection, set `user-invocable: false` in its `.agent.md` header.



---

## Best Practices

* **Use [Git Worktrees](https://code.visualstudio.com/docs/agents/run/sessions/manage-sessions) for File Safety:** Assign concurrent coding agents to separate [Git Worktrees](https://code.visualstudio.com/docs/agents/run/sessions/manage-sessions) to prevent two agents from modifying the same files simultaneously.
* **Define Atomic Scopes:** Keep each agent focused on a single responsibility (e.g., refactoring, testing, or API integration) to avoid context contamination.
* **Review Automated Changes:** Require manual review approvals before allowing background subagents to execute destructive terminal commands or commit file changes.