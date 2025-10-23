# Getting Started with the Research Agent

**Welcome!** This guide will help you quickly understand and start using the research agent system.

---

## What Is This?

This is a **systematic research methodology system** for investigating **"Building Knowledge Bases"**. It's designed to enable comprehensive, rigorous, perpetual research through:

- **Structured methodology** based on academic best practices
- **Organized storage** of all research materials
- **Systematic processes** for literature review and synthesis
- **Quality standards** for source evaluation
- **Autonomous execution** capability for research agents

---

## 5-Minute Quick Start

### 1. Understand the Goal
We're systematically researching how to build knowledge bases by:
- Finding and evaluating relevant academic papers
- Extracting knowledge from high-quality sources
- Synthesizing findings into integrated understanding
- Building an actual knowledge base about KB construction

### 2. Know the Structure
```
00_methodology/     ← The plan and criteria
02_literature_review/ ← Papers go here
07_thought_logs/    ← Process documentation
08_outputs/         ← Final products
```

### 3. Key Documents
- **`README.md`** - Project overview (start here!)
- **`MASTER_RESEARCH_PLAN.md`** - Detailed methodology
- **`AGENT_EXECUTION_GUIDE.md`** - How to execute research
- **`DIRECTORY_STRUCTURE.md`** - Where everything goes

### 4. Start Point for Different Users

**If you're a human researcher:**
- Read `README.md` first
- Then `MASTER_RESEARCH_PLAN.md`
- Explore `02_literature_review/` for papers
- Check `06_synthesis/` for integrated knowledge

**If you're an autonomous agent:**
- Read `AGENT_EXECUTION_GUIDE.md`
- Start with Phase 1 in the guide
- Follow daily workflow religiously
- Maintain logs in `07_thought_logs/`

**If you're learning about research methodology:**
- Study `MASTER_RESEARCH_PLAN.md`
- Read `SOURCE_RANKING_CRITERIA.md`
- Review paper extractions to see analysis
- Follow thought logs to understand process

---

## 30-Minute Deep Dive

### Step 1: Understand the Methodology (10 minutes)

Read `00_methodology/MASTER_RESEARCH_PLAN.md` focusing on:
- **Phase 1-3:** Problem definition through question formulation
- **Phase 4:** How systematic search works
- **Phase 5:** Paper reading and extraction process
- **Phases 6-7:** KB construction and continuous monitoring

**Key Insight:** This follows proven systematic review methodology (PRISMA, SLR) adapted for KB research.

### Step 2: Understand Quality Standards (5 minutes)

Read `00_methodology/SOURCE_RANKING_CRITERIA.md` focusing on:
- **Tier 1 Venues:** AAAI, NeurIPS, ACL, SIGMOD, VLDB (these are premier)
- **Scoring System:** How papers get evaluated (0-100 scale)
- **Decision Rules:** When to deep read vs. skim vs. skip

**Key Insight:** Quality matters. We prioritize top venues and highly-cited papers.

### Step 3: See the Research Questions (5 minutes)

Scan `03_research_questions/RESEARCH_QUESTIONS_MASTER.md`:
- **10 Primary Questions** - Broad, strategic questions
- **40+ Secondary Questions** - Specific, tactical questions
- **Question Mapping** - Links to tasks and venues

**Key Insight:** Questions guide the entire research process.

### Step 4: Understand the Process (10 minutes)

Read the daily workflow in `AGENT_EXECUTION_GUIDE.md`:
- **Morning:** Check new papers, triage, set goals
- **Core Work:** Read papers, extract knowledge, synthesize
- **End of Day:** Log, update trackers, plan tomorrow

**Key Insight:** Consistency and documentation are crucial.

---

## Key Concepts

### Systematic Literature Review (SLR)
A rigorous method for finding, evaluating, and synthesizing research literature. Steps:
1. Define research questions
2. Systematic search across databases
3. Quality assessment
4. Data extraction
5. Synthesis

Our methodology implements all these steps.

### Source Quality Tiers

**Tier 1** - Premier venues (~100 point score)
- Examples: AAAI, NeurIPS, ACL, SIGMOD
- Acceptance rate: 15-25%
- h5-index: 90-280

**Tier 2** - High quality (~75 point score)
- Examples: IJCAI, CIKM, ISWC
- h5-index: 35-90

**Tier 3** - Specialized (~50 point score)
- Domain-specific conferences
- Workshops at premier venues

**Tier 4** - Preprints (~30 point score)
- arXiv, bioRxiv
- Need validation before trusting

### Paper Extraction
Systematic process of reading a paper and extracting:
- Metadata (authors, venue, citations)
- Problem and motivation
- Methodology
- Results and findings
- Strengths and limitations
- Relevance to our research
- Concepts and terminology

Template: `02_literature_review/paper_extractions/EXTRACTION_TEMPLATE.md`

### Thought Logs
Documentation of:
- What you did (activities)
- What you found (findings)
- What you learned (insights)
- What you decided (decisions)
- What you're thinking (reflections)

Templates: `07_thought_logs/THOUGHT_LOG_TEMPLATE.md`

### Synthesis
Integration of findings across papers to identify:
- **Themes** - Common topics across papers
- **Patterns** - Recurring approaches or findings
- **Consensus** - What everyone agrees on
- **Debates** - What's disputed
- **Gaps** - What's missing

Output: Files in `06_synthesis/`

---

## Common Questions

### Q: Where do I start?
**A:** 
1. Read `README.md` for overview
2. Read `MASTER_RESEARCH_PLAN.md` for methodology
3. If agent: Follow `AGENT_EXECUTION_GUIDE.md`
4. If human: Start exploring `02_literature_review/`

### Q: How do I find papers?
**A:** Multiple strategies:
- Search academic databases (Scopus, Google Scholar, ACM DL)
- Monitor Tier 1 conference proceedings
- Follow citation chains from key papers
- Check arXiv daily for new submissions
- Use tools like Connected Papers for exploration

See Phase 4 in Master Research Plan for details.

### Q: How do I know if a paper is good?
**A:** Use the scoring system in `SOURCE_RANKING_CRITERIA.md`:
- Check venue quality (Tier 1-4)
- Assess paper quality (methodological rigor, novelty)
- Evaluate relevance (does it address our RQs?)
- Consider citations (adjusted for age)
- Composite score = weighted combination

### Q: How much should I read?
**A:** Depends on score and relevance:
- **Score >85:** Deep read (60-90 min)
- **Score 70-84:** Careful read (30-45 min)
- **Score 60-69:** Skim (15-20 min)
- **Score <60:** Quick scan or skip

### Q: What if I find something important not in the plan?
**A:** Adapt!
- Document the discovery
- Assess its importance
- Update research questions if needed
- Adjust priorities accordingly
- Log the decision and rationale

The methodology is flexible. Adapt based on findings.

### Q: How do I maintain logs?
**A:** 
- **Daily:** Use daily log template, fill incrementally
- **Weekly:** Write synthesis on Friday
- **Monthly:** Do methodology reflection
- Be honest, specific, and consistent

### Q: What if I fall behind?
**A:**
- Re-prioritize: Focus on must-read papers
- Reduce depth: Skim more, deep read less
- Adjust timeline: Be realistic
- Don't sacrifice quality: Better to slow down

### Q: How do I know if I'm doing well?
**A:** Check these indicators:
- ✅ Logs are consistent
- ✅ Papers processed at reasonable rate (3-5/day)
- ✅ Synthesis happening (weekly)
- ✅ Research questions being addressed
- ✅ Insights emerging
- ✅ Quality maintained

---

## Typical First Week

### Day 1: Setup & Orientation
- Read README, Master Plan, this guide
- Understand directory structure
- Set up reference manager (Zotero/Mendeley)
- Set up monitoring (arXiv alerts, Google Scholar)
- Initialize first daily log

### Day 2-3: Problem Definition
- Write problem statement
- Define research objectives
- Establish success metrics
- Refine scope boundaries

### Day 4-5: Initial Exploration
- Find and read 3-5 survey papers
- Get overview of the field
- Identify major themes
- Note key researchers and venues

### Day 6-7: Question Refinement
- Review provided research questions
- Refine based on initial reading
- Prioritize questions
- Map questions to literature search

**By End of Week 1:** Should have clear problem definition and refined questions.

---

## Typical Workflow Example

### Morning (9:00 AM)
```
1. Review yesterday's log [5 min]
2. Check arXiv new submissions [10 min]
   - cs.AI: 15 new papers → 2 relevant
   - cs.CL: 20 new papers → 3 relevant
3. Check Google Scholar alerts [5 min]
   - 5 new papers matched alerts → 2 relevant
4. Set today's goals [5 min]
   - Deep read 2 papers from priority queue
   - Skim 3 more papers
   - Update synthesis document
```

### Core Work (10:00 AM - 3:00 PM)
```
Paper 1: "Knowledge Graph Embedding Survey" [90 min]
- Read full paper
- Complete extraction template
- Add 15 concepts to database
- Note 8 follow-up papers
- Link to RQ-P1 and RQ-P8

Paper 2: "Entity Linking Methods" [60 min]
- Read full paper
- Complete extraction template
- Add 8 concepts to database
- Compare with previous paper on similar topic

Lunch Break [60 min]

Paper 3-5: Quick skim [45 min total]
- Skim 3 papers from queue
- Note key contributions
- Decide 1 needs full read later, 2 can skip
```

### Afternoon (3:00 PM - 5:00 PM)
```
Synthesis work [90 min]
- Review 10 extractions on similar topic
- Identify 3 major themes
- Update thematic analysis document
- Create comparison matrix

Daily wrap-up [30 min]
- Update daily log
- Update task status
- Plan tomorrow
- Git commit
```

**Daily Output:**
- 2 deep extractions
- 3 skim notes
- Updated synthesis
- Daily log entry
- Progress on tasks

---

## Tools & Resources

### Essential Tools

**Reference Manager:**
- Zotero (recommended) - https://www.zotero.org/
- Mendeley - https://www.mendeley.com/

**Citation Analysis:**
- Connected Papers - https://www.connectedpapers.com/
- Semantic Scholar - https://www.semanticscholar.org/

**Databases:**
- Google Scholar - https://scholar.google.com/
- Scopus - https://www.scopus.com/ (needs access)
- ACM Digital Library - https://dl.acm.org/

**Note-Taking:**
- Use provided templates
- Markdown editor (Typora, Obsidian, VS Code)

### Optional Enhancements

**Visualization:**
- VOSviewer - Citation network visualization
- Gephi - Graph visualization

**Productivity:**
- Pomodoro timer for focused work
- Task tracker (we provide TODO in methodology)

---

## Best Practices

### For Quality
1. **Use templates** - Ensures consistency
2. **Be thorough** - Complete all sections
3. **Link everything** - Connect papers, concepts, RQs
4. **Validate** - Cross-check facts, verify citations
5. **Review** - Re-read extractions before finalizing

### For Efficiency
1. **Batch similar work** - Process similar papers together
2. **Set time limits** - Don't get stuck on one paper
3. **Prioritize ruthlessly** - Focus on best sources
4. **Reuse patterns** - Build up knowledge incrementally
5. **Take breaks** - Maintain focus and quality

### For Consistency
1. **Daily logs** - Non-negotiable
2. **Weekly synthesis** - Every week, no exceptions
3. **Monthly reflection** - Review and improve
4. **Follow templates** - Don't reinvent
5. **Version control** - Commit daily

---

## Warning Signs & Fixes

### Warning: Logs are sporadic
**Fix:** Set specific time for logging, make it routine

### Warning: Papers piling up unread
**Fix:** Re-prioritize, focus on top papers only

### Warning: No synthesis happening
**Fix:** Schedule dedicated synthesis time weekly

### Warning: Quality declining
**Fix:** Slow down, review standards, take break

### Warning: Lost direction
**Fix:** Review research questions, read master plan, reflect

---

## Success Stories

### What Good Research Looks Like

**Week 1:** Clear problem definition, 5 survey papers read, landscape understood

**Week 4:** 50 papers identified and scored, top 20 in queue, questions refined

**Week 8:** 30 papers deeply read, themes emerging, gaps identified

**Week 12:** 60+ extractions, comprehensive synthesis, clear understanding

**Week 16:** Knowledge base populated, insights documented, gaps clear

---

## Next Steps

Now that you understand the system:

1. **If you're starting fresh:**
   - Follow Day 1 tasks above
   - Read first survey paper today
   - Start daily log

2. **If you're continuing:**
   - Check current phase in README
   - Review task list
   - Continue where left off

3. **If you're an agent:**
   - Go to `AGENT_EXECUTION_GUIDE.md`
   - Start daily workflow
   - Execute autonomously

---

## Need Help?

### Check These First
- **README.md** - Project overview
- **MASTER_RESEARCH_PLAN.md** - Detailed methodology
- **DIRECTORY_STRUCTURE.md** - Where things go
- **Thought logs** - Context and history

### Still Stuck?
- Review similar past work in logs
- Check if methodology addresses it
- Document the issue
- Make best judgment call
- Log your reasoning

---

## Remember

**Quality > Quantity**
Better to read 50 papers deeply than 200 superficially.

**Consistency > Intensity**
Better to work steadily than in bursts.

**Documentation > Memory**
Write everything down. Future you will thank you.

**Adaptation > Rigidity**
Follow the methodology, but adapt when needed.

**Understanding > Coverage**
Goal is deep understanding, not reading everything.

---

## You're Ready!

You now have everything you need to start systematic research on building knowledge bases.

**Next Action:**
- Go to `README.md` to check current status
- Or go to `AGENT_EXECUTION_GUIDE.md` to start executing
- Or start exploring `02_literature_review/` for papers

**Good luck! 🚀**

---

*Last Updated: October 22, 2025*  
*Version: 1.0*

