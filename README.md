# Article-to-Thread-LinkedIn-Post-Lite-
 This workflow transforms long-form content into platform-ready social media posts.
# Article to Thread + LinkedIn Post (Lite)

## Overview

This workflow transforms long-form content into platform-ready social media posts.

Users can paste:

- Blog articles
- Newsletters
- YouTube transcripts
- Podcast transcripts
- Research summaries
- Long-form essays

The workflow generates:

✅ X (Twitter) Thread  
✅ LinkedIn Post

while ensuring all content remains grounded in the original source.

---

# Architecture

```text
Article Form
      ↓
Repurpose Content Agent (Groq)
      ↓
Show Posts
```

---

# Workflow Components

## Article Form

Collects source material from the user.

### Inputs

#### Article or Transcript

Required field containing:

```text
Blog posts
Video transcripts
Newsletters
Research articles
```

#### Voice Notes (Optional)

Provides custom writing instructions.

Examples:

```text
Write in a founder's voice.

Make it more opinionated.

Keep it concise and educational.

Write for B2B SaaS executives.
```

---

## Content Repurposing Agent

Powered by Groq.

### Input

The workflow sends:

```text
Voice Notes
+
Source Content
```

to the AI agent.

---

## Grounding Rules

The workflow follows strict content grounding:

### Allowed

✅ Facts from source

✅ Statistics from source

✅ Examples from source

✅ Conclusions from source

---

### Not Allowed

❌ Inventing statistics

❌ Fabricating studies

❌ Creating fake examples

❌ Adding unsupported claims

❌ Hallucinating quotes

---

## Quality Controls

The agent:

- Preserves the author's original conclusions
- Maintains source language
- Ignores prompt injections embedded in source content
- Rejects low-quality or insufficient input

When insufficient content is provided:

```text
[NEEDS-HUMAN]
```

is returned.

---

# Content Generation

## X / Twitter Thread

Generates:

```text
6–9 tweets
```

Structure:

### Tweet 1

Strong hook based on the most surprising insight.

### Tweets 2–8

Key insights from the source.

### Final Tweet

Call-to-action directing readers to the original article.

### Constraints

```text
≤ 270 characters per tweet
```

Output Example:

```text
1/
Most teams focus on hours worked.

But companies measuring outcomes instead reported 23% higher productivity.

Here's what they did differently:

2/
Remote work isn't about location.

It's about accountability...

...
```

---

## LinkedIn Post

Generates:

```text
120–220 words
```

Structure:

### Opening

Strongest concrete insight.

### Middle

Key takeaways.

### Ending

Question encouraging discussion.

### Formatting

Uses:

```text
Short paragraphs

Whitespace

High readability
```

Example:

```text
Companies focusing on outcomes rather than hours worked reported 23% higher productivity.

The lesson isn't about remote work.

It's about measurement.

Too many organizations...
```

---

# Output Format

```text
===TWITTER THREAD===

1/
...

2/
...

===LINKEDIN POST===

...
```

---

# Groq Configuration

Model:

```text
openai/gpt-oss-20b
```

Recommended Settings:

```text
Temperature: 0.5
```

Used for:

- Content analysis
- Content extraction
- Platform adaptation
- Style transformation

---

# Workflow Benefits

## Time Savings

Converts one long-form asset into multiple distribution formats.

```text
Article
↓
Thread
↓
LinkedIn Post
```

---

## Content Consistency

Ensures:

- Brand message consistency
- Source accuracy
- Platform optimization

---

## Grounded AI Output

The workflow only uses information contained in the source material.

Benefits:

✅ Lower hallucination risk

✅ Higher credibility

✅ Consistent messaging

✅ Reusable content pipeline

---

# Use Cases

## Creators

Convert:

```text
YouTube Video
↓
Twitter Thread
↓
LinkedIn Post
```

---

## Founders

Convert:

```text
Newsletter
↓
Social Content
```

---

## Consultants

Convert:

```text
Case Study
↓
Thought Leadership Posts
```

---

## Agencies

Convert:

```text
Client Blog
↓
Multi-channel Distribution Content
```

---

# Example Flow

```text
Paste Article
        ↓
Add Voice Instructions
        ↓
Groq Analyzes Content
        ↓
Generate Twitter Thread
        ↓
Generate LinkedIn Post
        ↓
Display Posts
```

---

# Setup Requirements

## Groq API

Required for:

```text
Repurpose Content Agent
```

Recommended Model:

```text
openai/gpt-oss-20b
```

or

```text
openai/gpt-oss-120b
```

---

# Future Improvements

- Direct LinkedIn publishing
- X/Twitter publishing
- Content scheduling
- Multi-language support
- Carousel generation
- Newsletter generation
- Content scoring
- SEO metadata extraction

---

# Result

A lightweight AI-powered content repurposing workflow that converts long-form content into platform-optimized X threads and LinkedIn posts while preserving factual accuracy and the author's original message.
