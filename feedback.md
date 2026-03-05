# TelemetryOS Developer Feedback

## Instructions

**When to fill this out:**
- **Stage 1 (Mockup):** Complete sections as you go.
- **Stage 2 (Final):** Finalize all sections when submitting your production version.

**How to use:**
1. Copy this template to your github repo. `applications/[app-name]/feedback.md`
2. Fill in the YAML fields below progressively during development
3. Finalize before Stage 2 submission (estimated: 5 minutes)

**Privacy:** Your feedback is used internally to improve TelemetryOS. Specific examples may be anonymized and shared with the product team.

---

```yaml
# Application Overview
app_name: "microsoft-power-bi"
developer: "Max"
stage_1_date: "2025-03-05"        # YYYY-MM-DD
stage_1_hours: 0        #(stage 1 only)
stage_2_date: ""        # YYYY-MM-DD
stage_2_hours: 0        #(stage 2 only)
total_hours: 0        #total (stage 1 + stage 2)
complexity: "moderate"          # simple | moderate | complex

# Overall Ratings (1-5, where 1 = Poor, 5 = Excellent)
platform_rating: 0
sdk_rating: 0

# Blocking Issues — list any issues that prevented progress or required workarounds
blocking_issues: []
  # - category: sdk | docs | platform | hardware | other
  #   description: ""

# SDK & API Design
sdk_worked_well: []     # Specific SDK methods or patterns that were intuitive
sdk_frustrating: []     # Confusing or difficult SDK usage
sdk_missing: []         # Methods/features you needed but weren't available

# Documentation
docs_helpful: []        # Docs, sections, or examples that were valuable
docs_missing: []        # Documentation gaps or confusing sections

# AI Tools & Workflow
ai_tools: ["cursor"]            # claude-code | copilot | cursor | chatgpt | other
ai_time_savings: ""     # minimal | moderate | significant | substantial
ai_helped_with: ""      # Specific tasks where AI was most valuable
ai_hindered: ""         # Situations where AI suggestions were incorrect or unhelpful

# Top 3 Improvements — what would most improve TelemetryOS development?
top_improvements:
  - ""
  - ""
  - ""

# Additional Comments (optional)
comments: ""
```
