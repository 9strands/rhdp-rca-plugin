---
layout: home
title: Home
---

<div class="hero">
  <div class="hero-eyebrow">v1.0.0 · Red Hat ACE Team</div>
  <h1>RHDP RCA Plugin</h1>
  <p class="hero-subtitle">AI-assisted root-cause analysis of infrastructure failures. Investigate failed Ansible jobs by correlating logs, Splunk data, and GitHub configuration — all from Claude Code.</p>
  <div class="hero-actions">
    <a href="#skills" class="btn btn-primary btn-large">Browse Skills</a>
    <a href="#install" class="btn btn-secondary btn-large">Quick Install</a>
  </div>
</div>

<div class="section" id="skills">
  <div class="section-header">
    <h2>Available Skills</h2>
    <p>4 skills for automated log correlation, root cause diagnosis, and feedback capture</p>
  </div>

  <div class="category-grid">
    <div class="category-card">
      <span class="category-icon">🔎</span>
      <h3>Root Cause Analysis</h3>
      <p>Investigate failed jobs by correlating Ansible/AAP logs with Splunk OCP pod logs and GitHub configuration. Identifies root causes with evidence and recommendations.</p>
      <a href="{{ '/skills/root-cause-analysis.html' | relative_url }}">Learn more →</a>
    </div>

    <div class="category-card">
      <span class="category-icon">📋</span>
      <h3>Logs Fetcher</h3>
      <p>Fetch Ansible/AAP logs from remote servers via SSH with flexible time-based or job-number filtering. Supports rsync transfer with minute/second precision time windows.</p>
      <a href="{{ '/skills/logs-fetcher.html' | relative_url }}">Learn more →</a>
    </div>

    <div class="category-card">
      <span class="category-icon">🗂️</span>
      <h3>Context Fetcher</h3>
      <p>Retrieve job configurations and documentation via GitHub and Confluence MCP servers during investigations. Also searches Slack for relevant messages and replies.</p>
      <a href="{{ '/skills/context-fetcher.html' | relative_url }}">Learn more →</a>
    </div>

    <div class="category-card">
      <span class="category-icon">💬</span>
      <h3>Feedback Capture</h3>
      <p>Capture and store structured user feedback at the end of skill invocations, with categorization and session tracking. Appends to <code>~/feedback.txt</code>.</p>
      <a href="{{ '/skills/feedback-capture.html' | relative_url }}">Learn more →</a>
    </div>
  </div>
</div>

<div class="section section-primary" id="install">
  <div class="section-header">
    <h2>Quick Install</h2>
    <p>One command to add the plugin via Claude Code</p>
  </div>

```
/plugin marketplace add redhat-et/rhdp-rca-plugin
```

  <div class="callout callout-warning" style="margin-top: 1.5rem;">
    <span class="callout-icon">⚠️</span>
    <div class="callout-body">
      <strong>Configuration required before use.</strong> SSH access to the remote log server, Splunk credentials, and a GitHub token must be set in <code>.claude/settings.local.json</code>. See the <a href="https://github.com/redhat-et/rhdp-rca-plugin#quick-start">README</a> for the full environment variable reference.
    </div>
  </div>
</div>

<div class="section" id="architecture">
  <div class="section-header">
    <h2>How It Works</h2>
    <p>End-to-end pipeline from user query to root cause summary</p>
  </div>

<pre>
                    ┌─────────────────────┐
                    │   Claude Code UI    │
                    │  (User Interface)   │
                    └──────────┬──────────┘
                               │
         ┌─────────────────────┴─────────────────────┐
         │         RHDP RCA Plugin Marketplace       │
         │                                           │
         │  ┌─────────────────────────────────────┐  │
         │  │  Skills (SKILL.md definitions)      │  │
         │  │                                     │  │
         │  │  • logs-fetcher ──────► SSH         │  │
         │  │  • root-cause-analysis ──► Splunk   │  │
         │  │                      └──► GitHub API│  │
         │  │  • context-fetcher ──► MCP Servers  │  │
         │  │  • feedback-capture ──► Local FS    │  │
         │  └─────────────────────────────────────┘  │
         └───────────────────────────────────────────┘
                               │
         ┌─────────────────────┴─────────────────────┐
         │                                           │
    ┌────▼────┐    ┌────────┐    ┌──────────────┐   │
    │ GitHub  │    │Confluen│    │ External     │   │
    │   MCP   │    │ce MCP  │    │ Systems      │   │
    │         │    │        │    │ (SSH/Splunk) │   │
    └─────────┘    └────────┘    └──────────────┘   │
</pre>

  <div class="section-header" style="margin-top: 2rem;">
    <h3>End-to-End RCA Workflow</h3>
  </div>

  <ol class="steps">
    <li><div class="step-content"><h4>User Query</h4><p>User asks: <em>"Analyze job 1234567 for root cause"</em> — Claude selects the root-cause-analysis skill.</p></div></li>
    <li><div class="step-content"><h4>Parse Job Log</h4><p>[Python] Extracts job ID, GUID, namespace, failed tasks, and time window from the local log file. Auto-fetches from remote via SSH if not found locally.</p></div></li>
    <li><div class="step-content"><h4>Correlate with Splunk</h4><p>[Python] Queries Splunk for OCP pod logs within the job's namespace and time window, then merges AAP and Splunk events into a unified timeline.</p></div></li>
    <li><div class="step-content"><h4>Fetch GitHub Configuration</h4><p>[Python] Retrieves AgnosticV configs and AgnosticD workload code from GitHub repositories using the GitHub API.</p></div></li>
    <li><div class="step-content"><h4>AI Analysis &amp; Summary</h4><p>[Claude] Reads all correlated data and produces a structured root cause summary with evidence, confidence rating, and specific file-level recommendations.</p></div></li>
  </ol>
</div>
