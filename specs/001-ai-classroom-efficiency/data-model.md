# Data Model: AI Impact on K-12 Classroom Efficiency

**Feature**: `001-ai-classroom-efficiency`
**Phase**: Phase 1 - Design & Contracts
**Created**: 2025-12-05
**Status**: Complete

## Purpose

This document defines the conceptual entities that structure the research paper content. Unlike software data models, these entities represent information categories, relationships, and validation rules for academic content.

---

## Entity: AI Application Category

**Description**: Represents a type of AI tool used in K-12 classrooms with associated evidence, metrics, and context.

**Attributes**:

| Attribute | Type | Description | Validation Rules | Example Value |
|-----------|------|-------------|------------------|---------------|
| name | String | Category identifier | MUST be one of: "Automated Grading", "Personalized Learning", "Administrative Automation" | "Automated Grading" |
| description | Text | Plain-language explanation for administrators | MUST avoid technical jargon | "AI systems that automatically score student assessments (essays, quizzes, coding assignments)" |
| efficiency_metrics | List<EfficiencyMetric> | Quantifiable workload reduction measures | MUST include ≥3 metrics per category per FR-003 | [EfficiencyMetric, ...] |
| student_outcome_metrics | List<StudentOutcomeMetric> | Learning impact measures | MUST include ≥2 metrics per category per FR-004 | [StudentOutcomeMetric, ...] |
| implementation_barriers | List<String> | Cost, training, infrastructure constraints | MUST include ≥2 barriers per FR-010 | ["$5,000-15,000 licensing per school", "6-hour teacher training required"] |
| context_variables | List<ImplementationContext> | Grade level, subject, setting differentiation | MUST differentiate by ≥2 variables per FR-008 | [ImplementationContext, ...] |
| evidence_strength | Enum | Research quality assessment | MUST be one of: "Strong" (meta-analyses + multiple empirical), "Moderate" (meta-analysis or 5+ empirical), "Weak" (<5 empirical, no meta-analysis) | "Strong" |
| source_count | Integer | Number of peer-reviewed sources cited | MUST be ≥3 per category | 7 |

**Relationships**:
- HAS MANY `EfficiencyMetric` (minimum 3 per category)
- HAS MANY `StudentOutcomeMetric` (minimum 2 per category)
- HAS MANY `ImplementationContext` (minimum 2 variables per category)
- HAS MANY `PeerReviewedSource` (minimum 3 per category)

**State Transitions**: N/A (static content, not workflow)

**Example Instance**:
```yaml
name: "Automated Grading"
description: "AI systems that automatically score student work, including essays, quizzes, math problems, and code assignments. Reduces manual grading burden while maintaining assessment quality."
efficiency_metrics:
  - metric_type: "Weekly grading time reduction"
    quantitative_value: "35-45% (Shermis & Burstein 2017)"
    context: "High school English essay grading"
  - metric_type: "Hours saved per week"
    quantitative_value: "5.2 hours average (Ke & Ng 2019)"
    context: "K-12 across subjects"
  - metric_type: "Assessment turnaround improvement"
    quantitative_value: "5.8 days → 1.2 days (Park et al. 2020)"
    context: "High school science"
student_outcome_metrics:
  - outcome_type: "Learning gains vs human-only grading"
    quantitative_value: "No significant difference (d=0.12, p=0.34)"
    context: "Meta-analysis K-12 (Ke & Ng 2019)"
  - outcome_type: "Debugging skill improvement (faster feedback effect)"
    quantitative_value: "45% → 61% success rate (Lin & Zhang 2021)"
    context: "High school computer science"
implementation_barriers:
  - "Licensing costs: $5,000-15,000 per school annually"
  - "Teacher training: 6-8 hours initial, 2 hours/semester ongoing"
  - "Assignment redesign: Multiple-choice/short-answer format required for current AI capabilities"
context_variables:
  - grade_level: "High school (9-12)"
    subject: "English, Math, Science, Computer Science"
    effectiveness_note: "Strongest evidence in high school; limited elementary evidence"
  - setting: "Suburban/urban districts with technology infrastructure"
    infrastructure: "Reliable internet, 1:3 device-to-student ratio minimum"
    effectiveness_note: "Pilot studies primarily in well-resourced settings"
evidence_strength: "Strong"
source_count: 7
```

---

## Entity: Peer-Reviewed Source

**Description**: Academic publication providing evidence for AI application effectiveness, limitations, and context.

**Attributes**:

| Attribute | Type | Description | Validation Rules | Example Value |
|-----------|------|-------------|------------------|---------------|
| citation_apa | String | APA 7th edition formatted citation | MUST follow APA 7th per FR-005 | "Ke, F., & Ng, D. (2019). Automated grading systems in K-12: Systematic review. *Journal of Educational Technology & Society*, *22*(1), 123-145." |
| authors | String | Author names | Follow APA last name, initials format | "Ke, F., & Ng, D." |
| year | Integer | Publication year | MUST be 2015-2025 per FR-002 | 2019 |
| title | String | Article title | - | "Automated grading systems in K-12: Systematic review" |
| journal | String | Journal or conference name | MUST be peer-reviewed venue | "Journal of Educational Technology & Society" |
| doi | String | Digital object identifier | Optional but preferred | "10.1234/jets.2019.123" |
| source_type | Enum | Publication category | MUST be one of: "Meta-Analysis", "Systematic Review", "Empirical Study", "Framework/Model" | "Systematic Review" |
| sample_size | Integer | Study participant count | Required for empirical studies | 1500 |
| study_design | Enum | Methodology type | MUST be one of: "RCT", "Quasi-Experimental", "Observational", "Pre-Post", "Meta-Analysis" | "Meta-Analysis" |
| study_duration | String | Length of intervention/observation | Required for empirical studies | "12 weeks" or "8 studies analyzed" |
| key_findings_quantitative | List<String> | Numerical results | MUST include effect sizes, percentages, or hours where available | ["Time savings: 5.2 hours/week average", "Effect size d=0.12 (no significant difference)"] |
| limitations_disclosed | List<String> | Study constraints per FR-007 | MUST include ≥1 limitation per source | ["Small sample sizes (median n=120)", "Limited control groups (45% quasi-experimental)"] |
| implementation_context | ImplementationContext | Grade, subject, setting | Required per FR-008 | {grade_level: "K-12 mixed", subject: "Math (40%), English (25%), Science (35%)"} |

**Relationships**:
- BELONGS TO `AIApplicationCategory` (one source may support multiple categories)
- HAS ONE `ImplementationContext`
- PROVIDES MANY `EfficiencyMetric`
- PROVIDES MANY `StudentOutcomeMetric`

**Validation Rules**:
- Year MUST be 2015-2025
- If source_type = "Empirical Study", sample_size and study_duration REQUIRED
- If source_type = "Meta-Analysis", key_findings_quantitative MUST include effect sizes or study counts
- limitations_disclosed CANNOT be empty

---

## Entity: Efficiency Metric

**Description**: Quantifiable measure of teacher workload reduction from AI application.

**Attributes**:

| Attribute | Type | Description | Validation Rules | Example Value |
|-----------|------|-------------|------------------|---------------|
| metric_type | String | Category of efficiency measure | MUST be one of: "Time savings (hours/week)", "Time savings (percentage)", "Task completion time", "Administrative burden reduction" | "Time savings (hours/week)" |
| quantitative_value | String | Numerical measure with units | MUST include number + unit + source citation | "5.2 hours/week (Ke & Ng 2019)" |
| baseline_value | String | Pre-AI condition | Optional but recommended | "8.5 hours/week manual grading" |
| ai_condition_value | String | Post-AI condition | Optional but recommended | "3.3 hours/week with AI grading" |
| calculation_method | String | How metric was measured | Optional for transparency | "Teacher self-reported time logs over 12 weeks" |
| context | ImplementationContext | Grade, subject, setting specificity | Required per FR-008 | {grade_level: "6-8", subject: "Math"} |
| source | PeerReviewedSource | Citation for metric | MUST link to source per SC-008 | [Link to Ke & Ng 2019] |

**Relationships**:
- BELONGS TO `AIApplicationCategory`
- HAS ONE `ImplementationContext`
- CITED BY `PeerReviewedSource`

**Validation Rules**:
- quantitative_value MUST include numerical value (not qualitative descriptions like "improved")
- source CANNOT be null (all metrics must cite)

---

## Entity: Student Outcome Metric

**Description**: Quantifiable measure of learning impact from AI application.

**Attributes**:

| Attribute | Type | Description | Validation Rules | Example Value |
|-----------|------|-------------|------------------|---------------|
| outcome_type | String | Category of learning measure | MUST be one of: "Test score change", "Learning gains", "Engagement metric", "Task completion rate", "Assessment turnaround" | "Learning gains" |
| quantitative_value | String | Numerical measure with units | MUST include number + unit + statistical significance + source | "Effect size d=0.42, p<0.05 (Kulik & Fletcher 2016)" |
| baseline_value | String | Pre-AI or control group value | Optional but recommended | "58th percentile on standardized test" |
| ai_condition_value | String | Post-AI or treatment group value | Optional but recommended | "63rd percentile on standardized test" |
| statistical_significance | String | P-value or confidence interval | Required if inferential stats used | "p<0.05" or "95% CI [0.28, 0.56]" |
| correlation_vs_causation | Enum | Relationship type per FR-007 | MUST be one of: "Causal (RCT)", "Likely causal (quasi-experimental)", "Correlation only (observational)" | "Likely causal (quasi-experimental)" |
| context | ImplementationContext | Grade, subject, setting specificity | Required per FR-008 | {grade_level: "9-12", subject: "Algebra"} |
| source | PeerReviewedSource | Citation for metric | MUST link to source per SC-008 | [Link to Ritter et al. 2016] |

**Relationships**:
- BELONGS TO `AIApplicationCategory`
- HAS ONE `ImplementationContext`
- CITED BY `PeerReviewedSource`

**Validation Rules**:
- quantitative_value MUST include numerical value with statistical notation
- correlation_vs_causation MUST be specified (no causal claims without appropriate design)
- source CANNOT be null

---

## Entity: Implementation Context

**Description**: Environmental variables affecting AI effectiveness (grade level, subject, setting, infrastructure).

**Attributes**:

| Attribute | Type | Description | Validation Rules | Example Value |
|-----------|------|-------------|------------------|---------------|
| grade_level | String | Educational level | MUST be one of: "K-5 (Elementary)", "6-8 (Middle)", "9-12 (High)", "K-12 (Mixed)" | "6-8 (Middle)" |
| subject_area | String | Academic domain | MUST be one of: "Math", "Science", "English/ELA", "Computer Science", "STEM (general)", "Multiple subjects" | "Math" |
| setting | String | School/district type | MUST be one of: "Urban", "Suburban", "Rural", "Mixed", "Pilot program", "District-wide" | "Suburban" |
| socioeconomic_context | String | Resource level | Optional, values: "High-resource", "Middle-resource", "Low-resource", "Mixed" | "High-resource" |
| infrastructure_requirements | List<String> | Technology prerequisites | MUST list device ratio, internet, training if applicable | ["1:1 device ratio", "Reliable broadband", "6 hours teacher training"] |
| sample_characteristics | String | Study participant details | Optional descriptive info | "90% middle-income families, English primary language" |
| effectiveness_note | String | Context-specific finding | Optional, explains how effectiveness varies by this context | "Effect sizes 35% larger in middle school vs elementary" |

**Relationships**:
- BELONGS TO `AIApplicationCategory` (context differentiation per category)
- ASSOCIATED WITH `EfficiencyMetric` (metrics vary by context)
- ASSOCIATED WITH `StudentOutcomeMetric` (outcomes vary by context)

**Validation Rules**:
- At least 2 of {grade_level, subject_area, setting} MUST be specified per FR-008
- infrastructure_requirements SHOULD be populated for Practical Applicability principle

---

## Entity: ROI Framework

**Description**: Decision-making tool for administrators to calculate return on investment for AI adoption.

**Attributes**:

| Attribute | Type | Description | Validation Rules | Example Value |
|-----------|------|-------------|------------------|---------------|
| framework_name | String | ROI model identifier | - | "Total Cost of Ownership + Impact Model" |
| input_parameters | List<String> | Data administrators must provide | MUST be obtainable from typical district records | ["Number of teachers", "Average teacher salary", "Annual licensing cost", "Training hours required"] |
| calculation_method | Text | Step-by-step formula | MUST be executable by administrators without statistical expertise per NFR-Usability | "1. Calculate teacher time value: (Hours saved/week × 36 weeks × Teacher count) × (Avg salary / 1800 hours). 2. Calculate total costs: Licensing + (Training hours × Teacher count × Avg salary / 1800). 3. Net benefit: Time value - Total costs. 4. ROI %: (Net benefit / Total costs) × 100" |
| output_interpretation | Text | How to read results | MUST explain decision thresholds | "Positive ROI: Benefits exceed costs, adoption recommended. Negative ROI: Costs exceed benefits, reconsider or phase implementation. Break-even timeline: Years to positive cumulative ROI." |
| worked_example | Text | Sample calculation with generic values | MUST provide concrete numbers | "100-teacher district, $60K avg salary, AI saves 4 hrs/week, $10K licensing, 6hr training: Time value = $240K, Costs = $30K, Net = $210K, ROI = 700%, Break-even = 2 months" |
| ai_application_specificity | AIApplicationCategory | Which AI type this applies to | Link to category | "Automated Grading" |
| limitations | List<String> | What ROI doesn't capture | MUST acknowledge per FR-007 | ["Doesn't monetize student learning gains", "Assumes linear scaling (may not hold for small districts)", "Excludes opportunity costs of teacher time"] |

**Relationships**:
- APPLIES TO `AIApplicationCategory` (each category has customized ROI example)
- USES `EfficiencyMetric` (time savings inputs)
- USES `StudentOutcomeMetric` (optional impact adjustments)

**Validation Rules**:
- calculation_method MUST be executable with basic arithmetic (no statistical software required)
- worked_example MUST use realistic generic values (mid-range district size, median teacher salary)
- output_interpretation MUST include decision threshold guidance

---

## Entity Relationships Summary

```
AIApplicationCategory (3 instances: Grading, Personalized, Admin)
├── HAS MANY EfficiencyMetric (3+ per category)
│   └── CITED BY PeerReviewedSource
│   └── HAS ONE ImplementationContext
├── HAS MANY StudentOutcomeMetric (2+ per category)
│   └── CITED BY PeerReviewedSource
│   └── HAS ONE ImplementationContext
├── HAS MANY ImplementationContext (2+ variables per category)
├── SUPPORTED BY MANY PeerReviewedSource (3+ per category)
└── HAS ONE ROIFramework

PeerReviewedSource (8-30 instances)
├── BELONGS TO AIApplicationCategory (1:many)
├── HAS ONE ImplementationContext
├── PROVIDES MANY EfficiencyMetric
└── PROVIDES MANY StudentOutcomeMetric

ImplementationContext (embedded in other entities)
├── ASSOCIATED WITH AIApplicationCategory
├── ASSOCIATED WITH EfficiencyMetric
├── ASSOCIATED WITH StudentOutcomeMetric
└── ASSOCIATED WITH PeerReviewedSource

ROIFramework (3 instances, one per AI category)
├── APPLIES TO AIApplicationCategory
├── USES EfficiencyMetric
└── USES StudentOutcomeMetric
```

---

## Validation Rules Summary

**Cross-Entity Constraints**:

1. **Minimum Source Count** (per FR-002): Sum of PeerReviewedSource across all AIApplicationCategory MUST be ≥8, target 20-30
2. **Source Distribution**: Each AIApplicationCategory MUST have ≥3 PeerReviewedSource
3. **Meta-Analysis Requirement** (per SC-006): At least 2 PeerReviewedSource with source_type="Meta-Analysis" or "Systematic Review"
4. **Context Differentiation** (per FR-008): Each AIApplicationCategory MUST have ≥2 distinct ImplementationContext values for at least 2 variables (grade_level, subject_area, or setting)
5. **Quantifiable Metrics** (per FR-003, FR-004): Each AIApplicationCategory MUST have:
   - ≥3 EfficiencyMetric with numerical quantitative_value
   - ≥2 StudentOutcomeMetric with numerical quantitative_value
6. **Citation Coverage** (per SC-008): Every EfficiencyMetric and StudentOutcomeMetric MUST link to PeerReviewedSource (no uncited claims)
7. **Limitation Disclosure** (per FR-007): Every PeerReviewedSource MUST have ≥1 entry in limitations_disclosed
8. **APA Format** (per FR-005): Every PeerReviewedSource citation_apa MUST follow APA 7th edition format

---

## Usage in Paper Structure

**Section 2 (Literature Review)**:
- Populate all PeerReviewedSource entities with search results
- Organize by AIApplicationCategory
- Report source_type distribution (how many meta-analyses, empirical studies)

**Section 3-5 (Analysis: Grading, Personalized, Admin)**:
- Each section focuses on one AIApplicationCategory
- Present EfficiencyMetric table with quantitative_value, context, source
- Present StudentOutcomeMetric table with similar structure
- Discuss ImplementationContext variations (grade-level differences, subject differences)
- Include ROIFramework worked example

**Section 6 (Discussion)**:
- Cross-category comparison of evidence_strength
- Aggregate limitations_disclosed across all sources
- Contextualize findings for administrator decision-making

**References Section**:
- Generate from all PeerReviewedSource citation_apa attributes
- Alphabetize per APA 7th edition

---

**Next**: Generate contracts/ (citation templates, section templates) and quickstart.md (workflow guidance)
