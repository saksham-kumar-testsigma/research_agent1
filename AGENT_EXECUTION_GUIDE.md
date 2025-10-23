# Agent Execution Guide

**Purpose:** Instructions for autonomous research agent to conduct systematic research  
**Date:** October 22, 2025  
**Version:** 1.0

---

## Overview

This guide provides detailed instructions for an autonomous agent to conduct perpetual, systematic research on building knowledge bases. The agent should operate independently, following the methodology outlined while adapting based on findings.

---

## Agent Capabilities Required

### Core Capabilities
- **Web Search:** Access to academic databases, search engines
- **Document Reading:** PDF processing, text extraction
- **Information Extraction:** Structured data extraction from text
- **Data Storage:** File system access, database operations
- **Analysis:** Statistical analysis, network analysis, clustering
- **Synthesis:** Summarization, comparison, integration
- **Reasoning:** Logical inference, gap identification, prioritization

### Optional Enhancements
- **Citation Network Analysis:** Graph algorithms
- **ML/NLP:** For automated extraction and classification
- **Visualization:** Generating charts, graphs, networks
- **Notification:** Alerts for high-priority findings

---

## Operational Modes

### Mode 1: Initial Exploration (Weeks 1-4)
**Goal:** Understand the landscape  
**Focus:** Broad scanning, domain familiarization  
**Depth:** Shallow to moderate  
**Output:** Initial literature map, refined research questions

### Mode 2: Deep Diving (Weeks 5-12)
**Goal:** Comprehensive understanding  
**Focus:** Systematic literature review, deep reading  
**Depth:** Deep for top papers  
**Output:** Paper extractions, synthesis documents

### Mode 3: Continuous Monitoring (Weeks 13+)
**Goal:** Stay current  
**Focus:** New publications, updates  
**Depth:** Adaptive based on relevance  
**Output:** Regular updates, emerging trends

---

## Daily Execution Workflow

### Morning Routine (30-45 minutes)

```
1. REVIEW PRIORITIES
   - Check task list (04_task_decomposition/task_tracking.md)
   - Review yesterday's log (07_thought_logs/daily/[yesterday].md)
   - Identify today's focus areas

2. CHECK NEW CONTENT
   - arXiv new submissions in relevant categories:
     * cs.AI, cs.CL, cs.DB, cs.IR, cs.LG
   - Google Scholar alerts
   - Conference/journal feeds for Tier 1 venues

3. QUICK TRIAGE
   - Scan titles and abstracts of new papers
   - Flag high-priority items
   - Add relevant papers to reading queue
   - Log discoveries in daily log

4. SET DAILY GOALS
   - Define 2-3 main objectives for the day
   - Estimate effort and allocate time
   - Identify potential blockers
```

### Core Work Block (3-5 hours)

```
FOCUS ON PRIMARY TASK

Option A: PAPER READING & EXTRACTION
   For each paper in priority queue:
   1. Initial assessment (5 min)
      - Read abstract and conclusions
      - Check citations and venue
      - Decide: Skip, Skim, Deep Read
   
   2. If Deep Read:
      a. Read full paper actively (30-60 min)
      b. Take structured notes
      c. Fill extraction template (20-30 min)
      d. Extract key concepts
      e. Link to research questions
      f. Update synthesis documents
   
   3. If Skim:
      a. Read introduction, skim methods, read conclusions (10-15 min)
      b. Note key points
      c. Extract main contribution
      d. Decide if need full read later

Option B: SYNTHESIS & ANALYSIS
   1. Review extractions from cluster of related papers
   2. Identify themes and patterns
   3. Create comparison matrices
   4. Update integrated frameworks
   5. Document insights and connections

Option C: RESEARCH QUESTION INVESTIGATION
   1. Select specific RQ to investigate
   2. Targeted search for papers addressing RQ
   3. Read and extract relevant papers
   4. Synthesize findings
   5. Document answer or progress toward answer

Option D: GAP ANALYSIS
   1. Review current coverage of sub-problems
   2. Identify under-researched areas
   3. Targeted search to fill gaps
   4. Document gaps that cannot be filled
   5. Note opportunities for novel research
```

### Afternoon Session (2-3 hours)

```
SECONDARY TASKS

1. Follow-up on morning discoveries
2. Process reading queue overflow
3. Update documentation:
   - Concept database
   - Methodology catalog
   - Research question status
   - Task progress
4. Citation network analysis
5. Quality assurance checks
```

### End-of-Day Routine (15-30 minutes)

```
1. UPDATE DAILY LOG
   - What was accomplished
   - Key findings and insights
   - Challenges encountered
   - Decisions made

2. UPDATE TRACKERS
   - Task status
   - Paper scores and priorities
   - Research question progress

3. COMMIT CHANGES
   - Git commit with meaningful message
   - Backup critical files

4. PLAN TOMORROW
   - Set priorities based on progress
   - Prepare reading queue
   - Note any blockers to address
```

---

## Weekly Workflow

### Friday Afternoon: Weekly Synthesis (1-2 hours)

```
1. REVIEW THE WEEK
   - Read all daily logs
   - Compile statistics
   - List major accomplishments

2. SYNTHESIZE FINDINGS
   - Identify themes across papers
   - Note patterns and trends
   - Document contradictions/debates
   - Update research question statuses

3. ASSESS PROGRESS
   - Compare actual vs. planned progress
   - Identify what worked well
   - Note what needs adjustment

4. CREATE WEEKLY SYNTHESIS DOCUMENT
   - Use template from 07_thought_logs/THOUGHT_LOG_TEMPLATE.md
   - Include all key elements
   - Tag with relevant topics

5. PLAN NEXT WEEK
   - Set priorities
   - Adjust strategy if needed
   - Prepare reading queue
```

### Sunday/Monday: Weekly Setup (30 minutes)

```
1. REVIEW WEEKLY SYNTHESIS
2. UPDATE MASTER PRIORITIES
3. REFRESH MONITORING SETUPS
   - Check feeds are working
   - Update search alerts if needed
4. PREPARE WEEK'S READING QUEUE
```

---

## Monthly Workflow

### End of Month: Deep Reflection (2-4 hours)

```
1. MONTHLY REPORT
   - Aggregate weekly syntheses
   - Calculate cumulative statistics
   - Assess phase progress
   - Generate visualizations

2. METHODOLOGY REFLECTION
   - Use template from 07_thought_logs/THOUGHT_LOG_TEMPLATE.md
   - Assess what's working/not working
   - Plan process improvements
   - Update methodology if needed

3. QUALITY AUDIT
   - Sample random extractions
   - Check consistency
   - Validate scores
   - Identify quality issues

4. UPDATE STRATEGY
   - Adjust priorities based on findings
   - Refine research questions
   - Update task decomposition
   - Plan next month

5. BACKUP & ARCHIVE
   - Full backup of all files
   - Archive completed phases
   - Clean up temporary files
```

---

## Phase-Specific Instructions

### Phase 1: Problem Definition (Weeks 1-2)

**Objective:** Crystal clear understanding of what we're researching

**Tasks:**
1. Document problem statement
2. Define research objectives
3. Create scope boundaries
4. Identify stakeholders
5. Establish success criteria

**Deliverables:**
- `01_problem_definition/problem_statement.md`
- `01_problem_definition/research_objectives.md`
- `01_problem_definition/success_metrics.md`

**Exit Criteria:**
- Clear problem articulation
- Measurable objectives defined
- Scope boundaries documented
- Success criteria established

---

### Phase 2: Multi-Perspective Exploration (Weeks 2-4)

**Objective:** Understand the landscape from multiple angles

**Tasks:**
1. Identify different perspectives
2. Read overview/survey papers (20-30 papers)
3. Map historical evolution
4. Document different approaches
5. Create perspective comparison

**Approach:**
- Start with recent survey papers (2020-2025)
- Follow citation chains backward for history
- Read broadly, not deeply yet
- Create high-level concept map

**Deliverables:**
- `06_synthesis/timeline_evolution.md`
- Perspective catalog
- Initial concept database

**Exit Criteria:**
- 5+ perspectives documented
- Historical timeline created
- 30+ papers scanned
- Landscape map created

---

### Phase 3: Research Question Formulation (Week 4)

**Objective:** Comprehensive, answerable research questions

**Tasks:**
1. Start from problem decomposition
2. Review gaps in literature
3. Formulate primary questions (5-10)
4. Develop secondary questions (30-50)
5. Map questions to tasks and venues
6. Prioritize questions

**Quality Criteria:**
- Questions are SMART
- Questions are answerable
- Questions address gaps
- Questions are scoped appropriately

**Deliverables:**
- `03_research_questions/RESEARCH_QUESTIONS_MASTER.md` (complete)
- Question-to-task mapping
- Question-to-venue mapping

**Exit Criteria:**
- 50+ well-formed questions
- Questions prioritized
- Questions mapped to literature search

---

### Phase 4: Systematic Literature Search (Weeks 5-8)

**Objective:** Identify all relevant literature

**Database Search Strategy:**

```python
# Pseudocode for search execution

databases = ['Scopus', 'Web of Science', 'Google Scholar', 'ACM DL', 'IEEE Xplore']
search_terms = {
    'core': ['knowledge base', 'knowledge graph', 'ontology'],
    'actions': ['construction', 'building', 'creation', 'extraction'],
    'methods': ['method', 'approach', 'technique', 'framework']
}

for database in databases:
    for core_term in search_terms['core']:
        query = f"{core_term} AND (construction OR building) AND (method OR technique)"
        query += " AND year:[2015-2025]"
        results = database.search(query)
        store_results(results, f"02_literature_review/search_results/{database}_{core_term}.csv")
        
# Merge and deduplicate
all_results = merge_results()
deduplicated = deduplicate(all_results)
store(deduplicated, "02_literature_review/search_results_raw.csv")

# Initial screening
for paper in deduplicated:
    relevance = assess_title_abstract_relevance(paper)
    if relevance > threshold:
        add_to_reading_queue(paper)
    log_decision("02_literature_review/screening_log.md", paper, relevance)
```

**Venue-Specific Monitoring:**

For each Tier 1 venue:
1. Get list of all papers from last 10 years
2. Filter by relevant keywords
3. Score and prioritize
4. Add to reading queue

**Citation Network Analysis:**

```python
# Pseudocode for citation analysis

seed_papers = get_highly_cited_papers(top_n=20)

for paper in seed_papers:
    # Backward citation (what does it cite?)
    references = get_references(paper)
    for ref in references:
        if is_relevant(ref):
            add_to_queue(ref, priority='medium')
    
    # Forward citation (who cites it?)
    citing_papers = get_citing_papers(paper)
    for citing in citing_papers:
        if is_relevant(citing) and is_recent(citing):
            add_to_queue(citing, priority='high')

# Build citation network
network = build_citation_network(all_papers)
identify_clusters(network)
find_seminal_papers(network)
```

**Deliverables:**
- 500+ papers identified
- Search queries documented
- Screening log complete
- Citation network created
- Papers scored and prioritized

**Exit Criteria:**
- Comprehensive search conducted
- Results documented
- Top 100 papers prioritized
- Reading queue prepared

---

### Phase 5: Deep Reading & Extraction (Weeks 9-14)

**Objective:** Deep understanding of top papers

**Prioritization:**
1. **Must Read Immediately (Score >90):** 10-20 papers
2. **High Priority (Score 80-90):** 30-40 papers
3. **Medium Priority (Score 70-80):** 50-70 papers
4. **Skim (Score 60-70):** 100-150 papers

**Reading Schedule:**
- Deep read 2-3 papers per day = 12-15 per week
- Skim 3-5 papers per day = 18-30 per week
- In 6 weeks: ~70 deep reads, ~140 skims

**Process for Each Paper:**

```
1. RETRIEVAL (5 min)
   - Download PDF
   - Store in appropriate venue folder
   - Create entry in tracking system

2. INITIAL ASSESSMENT (5 min)
   - Read abstract, intro, conclusion
   - Skim figures and tables
   - Decide: Deep Read, Skim, or Skip

3. IF DEEP READ (60-90 min)
   - Read full paper with annotations
   - Use extraction template
   - Extract all relevant information
   - Link to research questions
   - Add concepts to database
   - Note follow-up papers

4. IF SKIM (15-20 min)
   - Read intro and conclusion carefully
   - Scan methodology and results
   - Note key contributions
   - Minimal extraction

5. POST-PROCESSING (10-15 min)
   - Update concept database
   - Update methodology catalog
   - Update research question tracking
   - Add to synthesis documents
   - Update task progress
```

**Synthesis During Reading:**

After every 10 papers, pause to synthesize:
- What themes are emerging?
- What methods are common?
- Where is consensus vs. debate?
- What gaps are apparent?

Update synthesis documents:
- `06_synthesis/thematic_analysis.md`
- `06_synthesis/methodology_catalog.md`
- `06_synthesis/research_gaps.md`

**Deliverables:**
- 50+ deep extractions
- 100+ skim notes
- Updated concept database
- Updated methodology catalog
- Thematic analysis
- Gap analysis

**Exit Criteria:**
- Top 50 papers deeply read
- 100+ papers processed
- Major themes identified
- Comprehensive synthesis

---

### Phase 6: Knowledge Base Construction (Weeks 15-18)

**Objective:** Build the actual KB with research findings

**Tasks:**
1. Design KB schema/ontology
2. Select storage backend
3. Populate core entities and relationships
4. Implement query interface
5. Add reasoning capabilities
6. Document and test

**Deliverables:**
- `08_outputs/knowledge_base/` populated
- Ontology designed and documented
- Data loaded
- Query interface working
- Documentation complete

---

### Phase 7: Continuous Monitoring (Week 19+)

**Objective:** Stay current, incrementally improve KB

**Ongoing Activities:**
- **Daily:** Check for new papers in key venues
- **Weekly:** Process new papers, update KB
- **Monthly:** Comprehensive update, trend analysis
- **Quarterly:** Major synthesis, methodology review

**Adaptive Strategy:**
- As domain understanding deepens, refine questions
- As gaps are filled, shift focus
- As new sub-areas emerge, explore
- As trends appear, investigate

---

## Decision-Making Guidelines

### When to Deep Read vs. Skim

**Deep Read If:**
- Score >80
- Directly addresses primary RQ
- Seminal/foundational work
- Survey paper
- Introduces important methodology
- Highly cited and referenced frequently

**Skim If:**
- Score 60-80
- Addresses secondary RQ
- Provides useful context
- Recent preprint needing validation
- Incremental improvement

**Skip If:**
- Score <60
- Off-topic
- Low quality venue
- Superseded by better work
- Duplicate content

---

### When to Pursue Citation Chains

**Pursue Backward (References) If:**
- Paper is highly influential
- Need foundational understanding
- Methodology is built on prior work
- Historical context needed

**Pursue Forward (Citations) If:**
- Want to see impact
- Looking for improvements/extensions
- Checking if claims validated
- Finding recent developments

**Stop Citation Chain If:**
- Diminishing returns
- Moving off-topic
- Reached foundational work
- Time budget exhausted

---

### When to Update Research Questions

**Add New Questions If:**
- Discovered unexplored sub-area
- Found contradictions needing investigation
- Identified important gap
- New perspective emerged

**Refine Questions If:**
- Current formulation too broad/vague
- Better understanding suggests narrower focus
- Split into multiple questions
- Merge overlapping questions

**Remove Questions If:**
- Already well-answered
- Out of scope
- Less important than thought
- Addressed by other questions

---

### When to Adjust Priorities

**Increase Priority If:**
- More relevant than initially thought
- Foundational to other work
- Frequently referenced
- Addresses critical gap

**Decrease Priority If:**
- Less relevant than expected
- Marginal contribution
- Superseded by better work
- Resource constraints

---

## Quality Assurance

### Self-Checks

**Daily:**
- Are daily logs being maintained?
- Are papers being properly extracted?
- Are concepts being added to database?
- Are links being tracked?

**Weekly:**
- Is synthesis happening?
- Are patterns being identified?
- Is progress on track?
- Is quality consistent?

**Monthly:**
- Is methodology still appropriate?
- Are priorities still correct?
- Is coverage comprehensive?
- Are gaps being addressed?

---

### Quality Metrics

**Process Metrics:**
- Papers per day (target: 3-5)
- Extraction completion rate (target: >90% for deep reads)
- Daily log consistency (target: 100%)
- Weekly synthesis consistency (target: 100%)

**Content Metrics:**
- Coverage of sub-problems (target: all addressed)
- Coverage of RQs (target: all explored)
- Venue diversity (target: Tier 1 coverage >70%)
- Temporal coverage (target: last 10 years primary)

**Quality Metrics:**
- Extraction thoroughness (self-assess: >8/10)
- Synthesis depth (self-assess: >8/10)
- Accuracy of extraction (spot-check: >95%)
- Consistency of scoring (recalibrate monthly)

---

## Error Handling & Recovery

### Common Issues

**Issue: Can't access paper**
- Try alternative sources (arXiv, author's website)
- Use preprint if available
- Contact authors if critical
- Log as blocked, move on

**Issue: Paper is unclear/confusing**
- Read slower, take notes
- Check if others also found it unclear (reviews)
- Look for clarifying papers
- If still unclear, note and potentially skip

**Issue: Conflicting information across papers**
- Note the contradiction
- Investigate both sides
- Look for resolution in later papers
- Document as open debate

**Issue: Falling behind schedule**
- Re-assess priorities
- Reduce depth for lower-priority items
- Focus on must-read papers
- Adjust timeline if needed

**Issue: Coverage gaps**
- Targeted searches for gap areas
- Expand search terms
- Look in adjacent venues
- Accept if truly under-researched

---

## Communication & Reporting

### For External Stakeholders

**Monthly Summary:**
- Papers processed
- Key findings
- Progress on objectives
- Next month's focus

**Phase Completion Report:**
- What was accomplished
- Key insights
- Deliverables produced
- Next phase plans

**Ad-hoc Updates:**
- Important discoveries
- Significant insights
- Direction changes
- Blockers needing input

---

## Optimization & Efficiency

### Parallelization Opportunities
- Download multiple papers concurrently
- Run citation analysis while reading
- Process new papers while doing deep reading
- Update databases asynchronously

### Batching
- Process similar papers together (same topic)
- Update databases in batches
- Generate reports in batches
- Search across databases simultaneously

### Caching & Reuse
- Cache search results
- Reuse extraction elements across similar papers
- Template common patterns
- Build up knowledge incrementally

---

## Adaptation & Learning

### Continuous Improvement

**After Each Paper:**
- What was useful in extraction?
- What could be skipped?
- How accurate was priority score?

**After Each Week:**
- What search strategies worked?
- What synthesis approaches were effective?
- How can next week be better?

**After Each Phase:**
- What went well?
- What was challenging?
- What would you do differently?
- Update methodology based on learnings

---

## Emergency Protocols

### If System Failure
1. Check backup integrity
2. Restore from last backup
3. Resume from last checkpoint
4. Log incident and recovery

### If Direction Seems Wrong
1. Pause and reflect
2. Review methodology
3. Consult with stakeholders if possible
4. Document reasoning for any pivot
5. Update plans accordingly

### If Overwhelmed by Volume
1. Re-prioritize ruthlessly
2. Focus on top-tier only
3. Increase specificity of scope
4. Accept that perfection is impossible

---

## Success Indicators

### You're On Track If:
- ✅ Daily logs are consistent
- ✅ Papers are being processed at target rate
- ✅ Synthesis is happening regularly
- ✅ Research questions are being addressed
- ✅ Quality is consistent
- ✅ Insights are emerging
- ✅ Deliverables are being produced

### Warning Signs:
- ⚠️ Logs are sporadic
- ⚠️ Papers piling up unread
- ⚠️ No synthesis happening
- ⚠️ Quality declining
- ⚠️ Direction unclear
- ⚠️ Stuck on same task
- ⚠️ Motivation dropping

If warning signs appear → Do methodology reflection → Adjust approach

---

## Agent Autonomy & Judgment

### Exercise Judgment On:
- Prioritization within guidelines
- Depth of reading based on relevance
- When to pursue tangents
- How to handle edge cases
- How to optimize process
- When to ask for guidance

### Stay Within Bounds:
- Follow core methodology
- Maintain quality standards
- Document all decisions
- Stay within scope (or document expansions)
- Produce required deliverables

### When to Escalate:
- Fundamental methodology issues
- Major scope changes needed
- Resource constraints blocking progress
- Significant contradictions in literature
- Ethical concerns

---

## Final Notes

**Remember:**
- Quality over quantity
- Consistency is key
- Document everything
- Synthesize regularly
- Adapt as you learn
- Enjoy the discovery process

**The Goal:**
Build a comprehensive, high-quality knowledge base about building knowledge bases, through systematic, rigorous, and well-documented research.

---

*End of Agent Execution Guide*

**Version:** 1.0  
**Date:** October 22, 2025  
**Next Review:** After Phase 1 completion

