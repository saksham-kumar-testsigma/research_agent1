# Research Agent Directory Structure

**Project:** Building Knowledge Bases - Systematic Research  
**Created:** October 22, 2025

---

## Overview

This directory structure is designed to support a comprehensive, long-running research project on building knowledge bases. The organization follows research methodology best practices and enables efficient storage and retrieval of all research artifacts.

---

## Directory Tree

```
/Users/saksham.kumar/research_agent/
│
├── 00_methodology/                    # Research methodology and plans
│   ├── MASTER_RESEARCH_PLAN.md       # Comprehensive research plan
│   ├── SOURCE_RANKING_CRITERIA.md    # How to evaluate sources
│   ├── methodology_updates.md         # Changes to methodology over time
│   └── evaluation_criteria.md         # Success metrics
│
├── 01_problem_definition/             # Problem statement and scope
│   ├── problem_statement.md          # Core problem definition
│   ├── research_objectives.md        # Clear, measurable objectives
│   ├── success_metrics.md            # Evaluation criteria
│   ├── scope_boundaries.md           # What's in/out of scope
│   └── stakeholder_analysis.md       # Target users and needs
│
├── 02_literature_review/              # All literature and sources
│   │
│   ├── journals/                      # Organized by journal/conference
│   │   ├── AAAI/                     # Papers from AAAI
│   │   │   ├── 2024/
│   │   │   ├── 2023/
│   │   │   └── metadata.md
│   │   ├── NeurIPS/
│   │   ├── ACL/
│   │   ├── IJCAI/
│   │   ├── ICLR/
│   │   ├── SIGMOD/
│   │   ├── VLDB/
│   │   ├── KDD/
│   │   ├── WWW/
│   │   └── other_reputable/          # Other high-quality venues
│   │
│   ├── conferences/                   # Conference-specific collections
│   │   ├── tier1/                    # Premier conferences
│   │   ├── tier2/                    # High-quality venues
│   │   └── tier3/                    # Specialized venues
│   │
│   ├── preprints/                     # arXiv and other preprints
│   │   ├── arxiv_cs_AI/
│   │   ├── arxiv_cs_CL/
│   │   ├── arxiv_cs_DB/
│   │   └── validation_notes.md       # Quality notes on preprints
│   │
│   ├── source_ranking/                # Source evaluation
│   │   ├── venue_scores.csv          # Scores for all venues
│   │   ├── paper_scores.csv          # Individual paper scores
│   │   ├── priority_reading_list.md  # Top papers to read
│   │   └── must_read_papers.md       # Essential readings
│   │
│   ├── paper_extractions/             # Detailed paper analyses
│   │   ├── by_paper_id/              # One file per paper
│   │   └── EXTRACTION_TEMPLATE.md    # Template for consistency
│   │
│   ├── surveys_and_reviews/           # Survey papers
│   │   └── synthesis_notes.md
│   │
│   ├── citation_networks/             # Network analysis
│   │   ├── network_graphs/           # .gexf, .graphml files
│   │   ├── seminal_papers.md         # Foundational works
│   │   └── research_clusters.md      # Communities identified
│   │
│   ├── LINKS_AND_REFERENCES.md       # Central URL/link tracker
│   ├── search_queries.md             # All searches conducted
│   ├── screening_log.md              # Inclusion/exclusion decisions
│   └── literature_summary.md         # Overall synthesis
│
├── 03_research_questions/             # Research questions
│   ├── RESEARCH_QUESTIONS_MASTER.md  # All research questions
│   ├── primary_questions.md          # Core questions
│   ├── secondary_questions.md        # Detailed sub-questions
│   ├── question_status_tracking.md   # Progress on each question
│   ├── question_to_paper_mapping.md  # Which papers address what
│   └── exploratory_questions.md      # Open-ended explorations
│
├── 04_task_decomposition/             # Task breakdown
│   ├── TASK_BREAKDOWN_FRAMEWORK.md   # Comprehensive task tree
│   ├── task_tracking.md              # Status of each task
│   ├── dependency_graph.md           # Task dependencies
│   ├── priority_matrix.md            # Task prioritization
│   └── effort_estimation.md          # Complexity estimates
│
├── 05_data_collection/                # Collected data and datasets
│   ├── benchmark_datasets/           # Public benchmarks
│   │   ├── FB15k/
│   │   ├── WN18/
│   │   └── dataset_catalog.md
│   │
│   ├── ontologies/                   # Downloaded ontologies
│   │   ├── schema_org/
│   │   ├── dublin_core/
│   │   └── ontology_registry.md
│   │
│   ├── tools_and_software/           # Tools discovered
│   │   ├── tool_evaluations.md
│   │   └── installation_notes.md
│   │
│   └── metadata/                     # Metadata about data
│       └── data_provenance.md
│
├── 06_synthesis/                      # Knowledge synthesis
│   ├── concept_database.md           # All concepts and definitions
│   ├── methodology_catalog.md        # All techniques found
│   ├── thematic_analysis.md          # Themes across papers
│   ├── comparison_matrices/          # Systematic comparisons
│   │   ├── methodology_comparison.xlsx
│   │   ├── system_comparison.xlsx
│   │   └── approach_comparison.md
│   │
│   ├── integrated_frameworks/        # Unified models
│   │   ├── kb_construction_framework.md
│   │   ├── quality_framework.md
│   │   └── architecture_patterns.md
│   │
│   ├── research_gaps.md              # Identified gaps
│   ├── contradictions_and_debates.md # Conflicting findings
│   ├── consensus_areas.md            # What's agreed upon
│   └── timeline_evolution.md         # Historical development
│
├── 07_thought_logs/                   # Process documentation
│   │
│   ├── daily/                        # Daily research logs
│   │   ├── 2025-10-22_daily_log.md
│   │   ├── 2025-10-23_daily_log.md
│   │   └── ...
│   │
│   ├── weekly/                       # Weekly syntheses
│   │   ├── 2025-W43_weekly_synthesis.md
│   │   └── ...
│   │
│   ├── methodology_reflections/      # Process reflections
│   │   ├── 2025-10-22_methodology_reflection.md
│   │   └── ...
│   │
│   ├── THOUGHT_LOG_TEMPLATE.md      # Templates for logs
│   ├── insights_tracker.md          # Key insights over time
│   ├── decisions_log.md             # Major decisions made
│   └── lessons_learned.md           # Accumulated wisdom
│
├── 08_outputs/                        # Generated outputs
│   │
│   ├── reports/                      # Research reports
│   │   ├── phase_completion/        # End of phase reports
│   │   ├── monthly_reports/         # Regular updates
│   │   └── final_report.md          # Comprehensive final report
│   │
│   ├── visualizations/               # Charts, graphs, diagrams
│   │   ├── citation_networks/
│   │   ├── concept_maps/
│   │   ├── timeline_charts/
│   │   └── comparison_tables/
│   │
│   ├── datasets/                     # Generated datasets
│   │   ├── paper_metadata.csv
│   │   ├── extracted_facts.json
│   │   └── research_graph.gexf
│   │
│   ├── knowledge_base/               # The actual KB built
│   │   ├── ontology/                # KB schema
│   │   ├── data/                    # KB facts
│   │   ├── queries/                 # Example queries
│   │   └── documentation/           # KB documentation
│   │
│   └── presentations/                # Slide decks, summaries
│       └── executive_summary.md
│
├── 09_evaluation/                     # Evaluation and validation
│   ├── quality_metrics.md            # KB quality assessment
│   ├── completeness_analysis.md      # Coverage evaluation
│   ├── validation_results.md         # Validation outcomes
│   ├── benchmarking/                 # Benchmark results
│   └── user_feedback/                # Feedback collected
│
├── DIRECTORY_STRUCTURE.md            # This file
├── README.md                          # Project overview
├── AGENT_EXECUTION_GUIDE.md          # Guide for autonomous agent
├── GETTING_STARTED.md                # Quick start guide
└── TODO.md                            # Current task list

```

---

## Directory Descriptions

### 00_methodology/
**Purpose:** Contains all methodology documents that guide the research process  
**Key Files:**
- Master research plan (comprehensive methodology)
- Source ranking criteria (how to evaluate papers)
- Updates and refinements to methodology

**When to Use:** 
- At project start
- When making methodological decisions
- During methodology reviews

---

### 01_problem_definition/
**Purpose:** Clear articulation of what we're researching and why  
**Key Files:**
- Problem statement
- Research objectives
- Scope boundaries

**When to Use:**
- Project initialization
- When scope questions arise
- For alignment checks

---

### 02_literature_review/
**Purpose:** Central repository for all papers, articles, and sources  
**Organization Strategy:**
- Primary organization by venue (journal/conference)
- Secondary organization by year
- Papers scored and prioritized
- Detailed extractions for deep-read papers

**Key Features:**
- Tier-based venue organization (quality levels)
- Comprehensive paper extraction templates
- Citation network analysis
- Links and references tracker

**Best Practices:**
- One PDF per paper, named: `[FirstAuthor][Year]_[ShortTitle].pdf`
- Extraction file for each deeply-read paper
- Update screening log for inclusion/exclusion decisions
- Track all searches in search_queries.md

---

### 03_research_questions/
**Purpose:** Comprehensive set of questions driving the research  
**Organization:**
- Primary questions (broad, strategic)
- Secondary questions (specific, tactical)
- Exploratory questions (open-ended)

**Dynamic Nature:**
- Questions refined as research progresses
- New questions added when gaps found
- Questions linked to papers that address them
- Status tracked (exploring, answered, debated)

---

### 04_task_decomposition/
**Purpose:** Hierarchical breakdown of work to be done  
**Organization:**
- Level 1: Major problem areas
- Level 2: Sub-problems
- Level 3: Specific tasks

**Features:**
- Dependency tracking
- Priority assignment
- Effort estimation
- Status tracking

---

### 05_data_collection/
**Purpose:** Store datasets, ontologies, and tools discovered  
**Contents:**
- Public benchmark datasets
- Ontologies and schemas
- Software tools evaluated
- Metadata and provenance

**Organization:**
- By type (datasets, ontologies, tools)
- Documented with metadata
- Access information included

---

### 06_synthesis/
**Purpose:** Integration and synthesis of research findings  
**Key Outputs:**
- Concept database (unified terminology)
- Methodology catalog (all techniques)
- Thematic analysis
- Comparison matrices
- Integrated frameworks

**This is where understanding is built**

---

### 07_thought_logs/
**Purpose:** Document the research journey - process, insights, decisions  
**Organization:**
- Daily logs (what happened each day)
- Weekly syntheses (patterns and progress)
- Methodology reflections (process improvements)

**Value:**
- Maintains context over long research periods
- Captures insights that emerge
- Documents decision rationale
- Enables process improvement

**Discipline Required:** 
- Log daily, even if brief
- Synthesize weekly
- Reflect monthly

---

### 08_outputs/
**Purpose:** Generated artifacts and deliverables  
**Contents:**
- Research reports (various formats)
- Visualizations (charts, graphs, networks)
- The actual knowledge base being built
- Presentations and summaries

**Audience:**
- Reports: Stakeholders, self
- KB: Applications, users
- Visualizations: Understanding, communication

---

### 09_evaluation/
**Purpose:** Assess quality and completeness of research and KB  
**Contents:**
- Quality metrics
- Validation results
- Completeness analysis
- Benchmark comparisons

**Critical for:**
- Ensuring research quality
- Identifying gaps
- Demonstrating rigor

---

## File Naming Conventions

### Papers
`[FirstAuthorLastName][Year]_[ShortTitle].pdf`  
Example: `Wang2023_KnowledgeGraphEmbedding.pdf`

### Extractions
`[PaperID]_extraction.md`  
Example: `Wang2023_KG_extraction.md`

### Daily Logs
`YYYY-MM-DD_daily_log.md`  
Example: `2025-10-22_daily_log.md`

### Weekly Syntheses
`YYYY-WW_weekly_synthesis.md`  
Example: `2025-W43_weekly_synthesis.md`

### Reports
`YYYY-MM-DD_[report_type].md`  
Example: `2025-10-22_phase1_completion_report.md`

---

## Navigation Tips

### Finding Papers
1. By venue: `02_literature_review/journals/[VENUE]/`
2. By priority: `02_literature_review/source_ranking/priority_reading_list.md`
3. By topic: Search `paper_extractions/` directory
4. By research question: `03_research_questions/question_to_paper_mapping.md`

### Tracking Progress
1. Overall: `README.md` status section
2. Tasks: `04_task_decomposition/task_tracking.md`
3. Questions: `03_research_questions/question_status_tracking.md`
4. Recent activity: `07_thought_logs/daily/[latest].md`

### Understanding Domain
1. Start: `06_synthesis/concept_database.md`
2. Methods: `06_synthesis/methodology_catalog.md`
3. Themes: `06_synthesis/thematic_analysis.md`
4. Evolution: `06_synthesis/timeline_evolution.md`

---

## Maintenance Guidelines

### Daily
- Add new papers discovered to appropriate venue folder
- Update daily thought log
- Update task status if tasks completed
- Add new links to LINKS_AND_REFERENCES.md

### Weekly
- Complete weekly synthesis
- Update priority reading list
- Review and adjust task priorities
- Backup critical files

### Monthly
- Methodology reflection
- Generate monthly report
- Update directory structure if needed
- Archive completed phases
- Quality audit of accumulated materials

### Per Phase
- Phase completion report
- Synthesis of phase findings
- Update to master plan
- Adjustment of future phases

---

## Search and Retrieval

### Using grep/find
```bash
# Find all papers by an author
find . -name "*Wang2023*"

# Search for a concept across all files
grep -r "knowledge graph embedding" .

# Find all daily logs
find ./07_thought_logs/daily -name "*.md"
```

### Using Tags
- Papers tagged in extraction files
- Logs tagged with #hashtags
- Tasks tagged by category

### Index Files
- `02_literature_review/literature_summary.md` - Paper index
- `03_research_questions/question_to_paper_mapping.md` - Question index
- `06_synthesis/concept_database.md` - Concept index

---

## Backup Strategy

### Critical Directories (backup daily)
- `07_thought_logs/` - Irreplaceable process documentation
- `02_literature_review/paper_extractions/` - Significant effort invested
- `06_synthesis/` - Synthesized understanding

### Important Directories (backup weekly)
- `02_literature_review/journals/` - Papers (often available online)
- `08_outputs/` - Can be regenerated but effort-intensive

### Can Regenerate
- `09_evaluation/` - Derived from other data
- Most of `08_outputs/visualizations/` - Can be recreated

### Backup Methods
- Git repository (for text/markdown files)
- Cloud storage (for PDFs and large files)
- Local external drive (full backup)

---

## Growth and Scalability

### Expected Growth
- **Papers:** 500-1000 papers × ~1-5 MB = 0.5-5 GB
- **Extractions:** 100-200 detailed × ~50 KB = 5-10 MB
- **Logs:** Daily for months = 10-50 MB
- **KB Data:** Depends on scale, could be 100MB-10GB

### When to Reorganize
- When a directory exceeds 100 files, consider subdirectories
- When finding things becomes difficult, improve indexing
- When storage is constrained, archive old materials

### Archive Strategy
- After each phase, archive to `archive/[phase_name]/`
- Keep only active/reference materials in main directories
- Maintain index of archived materials

---

## Version Control

### What to Version Control (Git)
- All `.md` markdown files
- Code files (if any)
- Configuration files
- Small data files (<1MB)

### What NOT to Version Control
- Large PDFs (use cloud storage + LFS if needed)
- Generated outputs (can be regenerated)
- Temporary files

### Git Strategy
- Commit daily (at minimum)
- Meaningful commit messages
- Branch for major experiments
- Tag at phase completions

---

## Collaboration Considerations

### If Multiple Researchers
- Assign ownership of directories
- Use branch-per-person workflow
- Regular sync meetings
- Shared standards document

### If Single Researcher
- Still document everything
- Future you will thank present you
- Enable handoff if needed

---

## Template Files

Available templates in root or relevant directories:
- `02_literature_review/paper_extractions/EXTRACTION_TEMPLATE.md`
- `07_thought_logs/THOUGHT_LOG_TEMPLATE.md`
- Various templates in methodology documents

Use templates to ensure consistency!

---

## Integration with Tools

### Reference Managers
- Zotero: Set storage location to `02_literature_review/journals/`
- Export metadata regularly

### Graph Databases
- Point to `08_outputs/knowledge_base/`
- Keep queries in `08_outputs/knowledge_base/queries/`

### Visualization Tools
- VOSviewer: Import from `02_literature_review/citation_networks/`
- Output to `08_outputs/visualizations/`

---

## Quick Reference

### I want to...
- **Add a new paper** → `02_literature_review/journals/[venue]/[year]/`
- **Track a decision** → `07_thought_logs/decisions_log.md`
- **Log today's work** → `07_thought_logs/daily/[today]_daily_log.md`
- **Find a concept** → `06_synthesis/concept_database.md`
- **Check task status** → `04_task_decomposition/task_tracking.md`
- **See what to read next** → `02_literature_review/source_ranking/priority_reading_list.md`
- **Understand the plan** → `00_methodology/MASTER_RESEARCH_PLAN.md`
- **Add a link/URL** → `02_literature_review/LINKS_AND_REFERENCES.md`

---

*End of Directory Structure Guide*

**Last Updated:** October 22, 2025  
**Review Frequency:** Monthly or when structure changes

