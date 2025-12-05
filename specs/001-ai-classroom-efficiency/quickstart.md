# Quickstart: Research Paper Development Workflow

**Feature**: `001-ai-classroom-efficiency`
**Purpose**: Step-by-step guide for writing the research paper

## Phase 1: Literature Review (Days 1-4)

**Tasks**:
1. Run database searches using Boolean queries from [research.md](research.md)
2. Screen abstracts for inclusion criteria (peer-reviewed, 2015-2025, K-12, quantitative)
3. Read full text of 30-40 candidates, select final 20-30 sources
4. Create annotated bibliography in `paper/references/annotated-bibliography.md`
5. Import citations to Zotero/Mendeley for reference management

**Output**: 20-30 peer-reviewed sources identified, BibTeX file generated

---

## Phase 2: Outline & Section Drafting (Days 5-10)

**Writing Order** (NOT paper order):

1. **Literature Review first** (Day 5-6): Establishes evidence base, 1200 words
2. **Analysis sections** (Day 7-8): 3 sections × 500 words = 1500 words total
3. **Discussion** (Day 9): Synthesizes findings, 800 words
4. **Conclusion** (Day 9): Wraps up, 500 words
5. **Introduction last** (Day 10): After knowing full argument, 500 words

**Per-Section Workflow**:
- Draft without worrying about word count (let ideas flow)
- Insert [CITE] placeholders for citations to add later
- After draft complete, trim to word budget using section-template.md guidelines
- Replace [CITE] with proper APA in-text citations
- Verify all quantifiable claims have source attribution

---

## Phase 3: Citation & Formatting (Days 11-12)

**Tasks**:
1. Replace all [CITE] placeholders with APA 7th in-text citations
2. Generate reference list from Zotero/Mendeley (auto-formatted APA 7th)
3. Verify reference list alphabetization and hanging indent
4. Run APA checker tool (Zotero has built-in, or use online checker)
5. Word count verification: `wc -w` on compiled paper (exclude reference list)

**Quality Checks**:
- [ ] All efficiency metrics cited (no "X% improvement" without source)
- [ ] All student outcome metrics cited
- [ ] Reference list matches in-text citations (no orphans)
- [ ] 3000-5000 word count (excluding references)

---

## Phase 4: Revision & Validation (Days 13-14)

**Constitution Compliance Check**:
1. **Scope**: All content fits 3 AI categories, no ethics/vendor comparisons? ✓
2. **Evidence**: All claims cited with peer-reviewed sources 2015-2025? ✓
3. **Transparency**: Limitations disclosed for cited studies? ✓
4. **Quantification**: Vague language ("improved") replaced with numbers? ✓
5. **Context**: Grade-level/subject/setting differentiation present? ✓
6. **Applicability**: ROI framework included with worked examples? ✓

**Readability Check** (Administrator Audience):
- Run Hemingway Editor (target Grade 10-12 reading level)
- Replace jargon: "machine learning algorithms" → "AI systems that learn from data"
- Add brief explanations for technical terms on first use

**Peer Review** (If Available):
- Share with colleague (educator or administrator)
- Ask: Can you explain ROI for one AI application after reading?
- Ask: Are limitations clear, or does paper overpromise?

---

## ROI Framework Usage (For Administrators Reading Paper)

**Step 1: Identify Your Context**
- District size (number of teachers): ___
- Average teacher salary: $___
- Current teacher workload (hours/week on target task): ___

**Step 2: Select AI Application**
- Choose one from paper (Automated Grading, Personalized Learning, or Admin Automation)
- Note evidence strength and context match to your district

**Step 3: Calculate Time Savings Value**
- Use efficiency metric from paper (e.g., "5.2 hours/week savings")
- Annual value = (Hours/week × 36 weeks × Teacher count) × (Avg salary / 1800 hours)

**Step 4: Estimate Costs**
- Licensing: See implementation barriers in paper (e.g., "$10K/school")
- Training: (Training hours × Teacher count) × (Avg salary / 1800 hours)
- Infrastructure: Devices, internet upgrades (district-specific)

**Step 5: Calculate ROI**
- Net benefit = Time savings value - Total costs
- ROI % = (Net benefit / Total costs) × 100
- Break-even = Total costs / (Time savings value per year)

**Example Worked** (from paper Section 6):
- 100 teachers, $60K avg salary, 4 hrs/week saved, $10K licensing, 6hr training
- Time value: (4 × 36 × 100) × ($60K / 1800) = 14,400 hrs × $33.33 = $480K
- Costs: $10K + (6 × 100 × $33.33) = $10K + $20K = $30K
- ROI: ($480K - $30K) / $30K = 1,500% (!!)
- Break-even: $30K / $480K/year = 0.06 years = 3 weeks

**Decision Threshold**:
- Positive ROI + evidence strength "Strong" or "Moderate" → Recommend pilot
- Negative ROI or evidence "Weak" → Wait for more research

---

## File Organization

```
specs/001-ai-classroom-efficiency/
├── spec.md (requirements - reference for success criteria)
├── plan.md (this document's companion - technical context)
├── research.md (literature search results)
├── data-model.md (entity definitions - reference for metrics structure)
├── quickstart.md (this file - workflow guide)
├── contracts/
│   ├── apa-citation.md (formatting examples)
│   └── section-template.md (structure & word budgets)

paper/ (working directory)
├── sections/
│   ├── 01-introduction.md (500w)
│   ├── 02-literature-review.md (1200w)
│   ├── 03-grading-automation.md (500w)
│   ├── 04-personalized-learning.md (500w)
│   ├── 05-admin-automation.md (500w)
│   ├── 06-discussion.md (800w)
│   └── 07-conclusion.md (500w)
├── references/
│   ├── sources.bib (Zotero export)
│   └── annotated-bibliography.md (source summaries)
└── ai-classroom-efficiency-final.md (compiled paper)
```

---

## Next Steps After Planning Phase

**Run `/sp.tasks`** to generate detailed task breakdown with:
- Specific database search tasks (with Boolean queries)
- Per-source reading and annotation tasks
- Section drafting tasks (with acceptance criteria)
- Citation formatting tasks
- Validation checklist tasks

**Estimated Timeline**: 2 weeks (14 days) as specified in original requirements.
