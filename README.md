# Code-Intent-Verifier

<p>
The <strong>Code Intent Verifier</strong> is a research-focused IDE plugin designed for Java developers to ensure that their code enforces the intended logic. Unlike traditional linters or static analysis tools that focus on syntax and style, this plugin analyzes the semantic alignment between developer intent and code behavior.
</p>

<h3>Key Features:</h3>
<ul>
  <li>Declare intent directly in code using <code>// INTENT: ...</code> comments.</li>
  <li>Real-time verification inside the IDE (VS Code or IntelliJ).</li>
  <li>Highlights violations and provides detailed reasoning.</li>
  <li>Confidence scoring for detected mismatches.</li>
  <li>Focused on authorization, validation, and precondition-related intents.</li>
</ul>

<h3>Use Cases:</h3>
<ul>
  <li>Secure coding checks (e.g., role-based access).</li>
  <li>Prevent subtle logic errors before deployment.</li>
  <li>Support team collaboration with clear intent verification.</li>
</ul>

<h3>Tech Stack:</h3>
<ul>
  <li>JavaParser for AST parsing</li>
  <li>LLM/Rule-based reasoning engine for intent checking</li>
  <li>Visual Studios Code Extension API / IntelliJ Plugin API for IDE integration</li>
  <li>Web-based demo optional</li>
</ul>

<h3>Target Audience:</h3>
<ul>
Software engineers, students, and researchers interested in AI-assisted software quality and intent verification.
</ul>
