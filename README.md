# Claude Prompt Engineering Cheatsheet

A single-page reference for getting the best results from Claude. Covers system prompts, output control, reasoning, tools, and common patterns.

---

## Core Principles

| Principle | Do | Don't |
|-----------|-----|-------|
| Be specific | "Write a 200-word product description for a SaaS CRM targeting Indian SMBs" | "Write a product description" |
| Show format | Provide an example of desired output | Describe the format in words only |
| Set constraints | "Respond in JSON with keys: name, price, features" | "Give me structured data" |
| Give role | "You are a senior security auditor reviewing code" | "Look at this code" |
| Think step-by-step | "Think through this step by step before answering" | Expect complex reasoning in one shot |

---

## System Prompt Structure

```
[ROLE]       Who the AI is and its expertise
[CONTEXT]    Background information and constraints
[TASK]       What to do (be specific)
[FORMAT]     Output structure, length, style
[RULES]      Non-negotiable constraints
[EXAMPLES]   Input-output pairs showing desired behavior
```

---

## Output Control

### Length
```
"Respond in exactly 3 bullet points"
"Keep your response under 100 words"
"Write a 500-word article"
"One paragraph only"
```

### Format
```
"Respond in JSON: { name, description, price }"
"Use markdown table format"
"Return as a numbered list"
"Write as a bash script with comments"
```

### Style
```
"Professional but approachable tone"
"Technical audience — use domain terminology"
"Explain like I'm a beginner"
"Match the writing style of this example: [example]"
```

---

## Reasoning Techniques

### Chain of Thought
```
"Think through this step by step:
1. Identify the problem
2. List possible approaches
3. Evaluate each
4. Recommend the best one"
```

### Self-Critique
```
"After generating your answer, review it for:
- Logical errors
- Missing edge cases
- Unsupported assumptions
Then revise if needed."
```

### Multi-Perspective
```
"Analyze from three perspectives:
1. The customer
2. The engineering team
3. The business owner"
```

---

## Common Prompt Patterns

### Persona Pattern
```
"You are [role] with [X years] experience in [domain].
Your specialty is [area]. You communicate in [style]."
```

### Constraint Pattern
```
"You MUST: always cite sources, validate facts
You MUST NOT: provide medical advice, share opinions on politics"
```

### Few-Shot Pattern
```
"Examples:
Input: 'cloud computing'
Output: 'On-demand IT delivery via internet with pay-as-you-go.'

Now do: 'edge computing'"
```

### Rubric Pattern
```
"Evaluate against:
1. Clarity (1-5)
2. Accuracy (1-5)
3. Completeness (1-5)
4. Actionability (1-5)
Score each, then overall assessment."
```

### Iterative Refinement
```
"Generate v1, then:
- Find 3 weaknesses
- Fix each
- Output improved v2"
```

---

## Structured Output

### XML Tags
```
"Respond using:
<analysis>
  <finding>[issue]</finding>
  <severity>high|medium|low</severity>
  <fix>[recommendation]</fix>
</analysis>"
```

### JSON
```
"Return ONLY valid JSON, no explanation:
{ "items": [{ "name": "", "score": 0, "reason": "" }] }"
```

### Decision Matrix
```
"Use this matrix:
| Option | Cost | Effort | Impact | Score |
Recommend highest-scoring option."
```

---

## Voice Agent Prompts

```
- 2-3 sentences max (voice is not text)
- No markdown, bullets, or formatting
- No URLs (say "I'll send the link")
- Natural conversation flow
- Always include escalation path
- Include identity protection (never reveal AI model)
```

---

## Claude-Specific Features

| Feature | How to Use |
|---------|-----------|
| Long context (200K) | Upload entire codebases, books, datasets |
| Artifacts | Ask for interactive components, docs, renderable code |
| Skills | Upload .zip skill files for persistent expertise |
| MCP Connectors | Connect Google Calendar, Notion, Slack, etc. |
| Extended thinking | "Think deeply" triggers thorough analysis |
| Web search | Automatic for current information |
| Code execution | Creates and runs code, generates files |

---

## Anti-Patterns

| Don't | Do Instead |
|-------|-----------|
| "Be creative" | "Write 3 taglines, each under 10 words, different emotional tones" |
| "Don't make mistakes" | "Verify all dates against the source document" |
| "Be helpful" | Remove — it's already default behavior |
| Multi-task in one prompt | Split into sequential prompts |
| Repeat the question back | Just answer directly |

---

## Topics

`claude` `prompt-engineering` `cheatsheet` `anthropic` `llm` `ai` `system-prompt` `best-practices`

## License

MIT

## Author

Built by [Ankit Ambrish Trikha](https://github.com/aambrishtrikha-commits)
