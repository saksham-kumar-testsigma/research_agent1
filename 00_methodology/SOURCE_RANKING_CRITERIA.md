# Source Ranking & Evaluation Criteria

**Version:** 1.0  
**Date:** October 22, 2025  
**Purpose:** Comprehensive framework for evaluating and ranking academic sources

---

## Overview

This document provides detailed criteria for evaluating and ranking research sources, with emphasis on identifying high-quality, credible, and relevant publications for knowledge base construction research.

---

## Venue Rankings

### Tier 1: Premier Venues (Score: 90-100)

**Conferences:**

| Conference | Full Name | h5-index | Acceptance Rate | Domain | Notes |
|------------|-----------|----------|----------------|---------|-------|
| **NeurIPS** | Neural Information Processing Systems | ~280 | 20-25% | ML/AI | Top ML conference |
| **ICML** | Int'l Conf on Machine Learning | ~250 | 20-25% | ML | Premier ML venue |
| **ICLR** | Int'l Conf on Learning Representations | ~260 | 25-30% | Deep Learning | Rising star |
| **AAAI** | Association for Advancement of AI | ~180 | 20-25% | AI | Broad AI coverage |
| **ACL** | Association for Computational Linguistics | ~160 | 22-25% | NLP | Top NLP venue |
| **CVPR** | Computer Vision & Pattern Recognition | ~390 | 25-30% | CV | For visual KB work |
| **KDD** | Knowledge Discovery & Data Mining | ~130 | 15-20% | Data Mining | Highly selective |
| **WWW** | The Web Conference | ~100 | 15-18% | Web/KB | Web and KB focus |
| **SIGMOD** | ACM Conf on Management of Data | ~90 | 18-20% | Databases | DB systems |
| **VLDB** | Very Large Data Bases | ~90 | 20-25% | Databases | DB theory/systems |

**Journals:**

| Journal | Impact Factor | h5-index | Domain | Notes |
|---------|---------------|----------|---------|-------|
| **Nature Machine Intelligence** | ~25 | ~120 | AI/ML | Ultra-prestigious |
| **ACM Computing Surveys** | ~14 | ~150 | CS General | Excellent surveys |
| **JMLR** | ~6 | ~180 | ML | Open access, high quality |
| **TPAMI** | ~24 | ~220 | CV/ML | IEEE flagship |
| **TKDE** | ~9 | ~110 | Data Eng | Knowledge & data |
| **Knowledge-Based Systems** | ~8 | ~100 | KB/AI | Domain-specific |
| **AIJ** | ~14 | ~80 | AI | Artificial Intelligence journal |

### Tier 2: High-Quality Venues (Score: 70-89)

**Conferences:**
- **IJCAI** - International Joint Conference on AI (h5: ~90)
- **CIKM** - Conference on Information & Knowledge Management (h5: ~70)
- **ISWC** - International Semantic Web Conference (h5: ~50)
- **EACL, EMNLP, NAACL** - Regional ACL conferences (h5: 80-120)
- **WSDM** - Web Search & Data Mining (h5: ~65)
- **ICDE** - Int'l Conf on Data Engineering (h5: ~70)
- **EDBT** - Extending Database Technology (h5: ~40)
- **ESWC** - Extended Semantic Web Conference (h5: ~35)

**Journals:**
- **Semantic Web Journal** (IF: ~3, h5: ~50)
- **Journal of Web Semantics** (IF: ~3, h5: ~45)
- **Data & Knowledge Engineering** (IF: ~3, h5: ~60)
- **Information Systems** (IF: ~3, h5: ~70)
- **ACM TOIS** - Transactions on Information Systems (IF: ~5, h5: ~65)
- **Journal of Management Information Systems** (IF: ~7, h5: ~70)

### Tier 3: Specialized & Emerging (Score: 50-69)

**Conferences:**
- **K-CAP** - Knowledge Capture Conference
- **EKAW** - Knowledge Engineering and Knowledge Management
- **FOIS** - Formal Ontology in Information Systems
- **DL** - Description Logics Workshop
- **AKBC** - Automated Knowledge Base Construction (new)
- **TextGraphs** - Workshop on Graph-based NLP
- **NLP4KG** - NLP for Knowledge Graphs

**Journals:**
- Domain-specific journals with moderate IF (2-4)
- Emerging open-access venues
- High-quality regional journals

### Tier 4: Supplementary Sources (Score: 20-49)

**Preprint Servers:**
- **arXiv.org** - Use for very recent work, validate quality
  - cs.AI - Artificial Intelligence
  - cs.CL - Computation and Language
  - cs.DB - Databases
  - cs.IR - Information Retrieval
  - cs.LG - Machine Learning

**Other:**
- Technical reports from major labs (Google AI, FAIR, MSR, DeepMind)
- High-quality workshop papers
- PhD dissertations from top institutions
- Industry white papers (with caution)

### Tier 5: Use with Extreme Caution (Score: 0-19)

- Pay-to-publish journals
- Predatory conferences
- Unvetted preprints from unknown authors
- Blog posts and informal writings (unless from recognized experts)
- Non-peer-reviewed sources

---

## Paper Quality Evaluation

### Evaluation Checklist

#### 1. Methodological Rigor (30 points)

**Research Design (10 points):**
- [ ] (10) Excellent: Clear, well-justified design; appropriate for RQ
- [ ] (7) Good: Sound design with minor gaps
- [ ] (5) Fair: Adequate but could be stronger
- [ ] (2) Poor: Weak or unclear design

**Execution (10 points):**
- [ ] (10) Rigorous execution with attention to detail
- [ ] (7) Generally well-executed
- [ ] (5) Some execution issues
- [ ] (2) Significant methodological problems

**Analysis (10 points):**
- [ ] (10) Thorough, appropriate analysis
- [ ] (7) Adequate analysis
- [ ] (5) Limited analysis
- [ ] (2) Insufficient or inappropriate analysis

#### 2. Contribution & Novelty (25 points)

**Originality (15 points):**
- [ ] (15) Highly novel, paradigm-shifting
- [ ] (12) Significant original contribution
- [ ] (9) Moderate novelty, useful contribution
- [ ] (6) Incremental improvement
- [ ] (3) Limited novelty

**Impact Potential (10 points):**
- [ ] (10) High potential for impact
- [ ] (7) Moderate impact expected
- [ ] (5) Limited impact
- [ ] (2) Minimal impact

#### 3. Validity & Reproducibility (20 points)

**Internal Validity (7 points):**
- [ ] (7) Strong controls, valid conclusions
- [ ] (5) Generally valid
- [ ] (3) Some validity concerns
- [ ] (1) Serious validity issues

**External Validity (6 points):**
- [ ] (6) Results generalizable
- [ ] (4) Limited generalizability
- [ ] (2) Very narrow applicability

**Reproducibility (7 points):**
- [ ] (7) Fully reproducible: code/data available
- [ ] (5) Mostly reproducible: detailed description
- [ ] (3) Partially reproducible
- [ ] (1) Not reproducible

#### 4. Clarity & Presentation (15 points)

**Writing Quality (8 points):**
- [ ] (8) Exceptionally clear and well-written
- [ ] (6) Clear and readable
- [ ] (4) Adequate but could improve
- [ ] (2) Difficult to follow

**Organization (7 points):**
- [ ] (7) Excellent structure and flow
- [ ] (5) Well-organized
- [ ] (3) Adequate organization
- [ ] (1) Poorly organized

#### 5. Evidence & Evaluation (10 points)

**Experimental Evaluation (if applicable):**
- [ ] (10) Comprehensive evaluation on multiple benchmarks
- [ ] (7) Solid evaluation
- [ ] (5) Basic evaluation
- [ ] (3) Minimal evaluation
- [ ] (1) No proper evaluation

**Theoretical (if applicable):**
- [ ] (10) Rigorous proofs and analysis
- [ ] (7) Sound theoretical development
- [ ] (5) Adequate theory
- [ ] (3) Weak theoretical grounding

**Total Paper Quality Score: ___ / 100**

---

## Relevance Assessment

### Relevance Scoring Matrix

| Relevance Level | Score | Description | Action |
|-----------------|-------|-------------|--------|
| **Critical** | 100 | Directly addresses primary RQ; essential reading | Deep read immediately |
| **High** | 80 | Major contribution to sub-problem | Deep read soon |
| **Medium** | 60 | Useful context or methodology | Skim and extract key points |
| **Low** | 40 | Tangential relevance | Quick scan only |
| **Minimal** | 20 | Barely relevant | Skip or very quick scan |
| **Not Relevant** | 0 | Off-topic | Exclude |

### Relevance Criteria

**Direct Relevance (+100):**
- Answers one of our primary research questions directly
- Proposes methodology we can adopt
- Provides essential theoretical foundation

**Strong Relevance (+80):**
- Addresses important sub-problem
- Provides key techniques or approaches
- Major empirical findings in our domain

**Moderate Relevance (+60):**
- Related methodology from adjacent domain
- Useful background or context
- Partial answer to research questions

**Weak Relevance (+40):**
- General interest in the field
- May inform broader context
- Historical or foundational (but old)

---

## Citation & Impact Metrics

### Citation-Based Scoring

**Citation Count Adjustment:**
- Highly cited (>500 citations): +25 bonus points
- Very cited (200-500): +20 bonus points
- Well-cited (100-200): +15 bonus points
- Cited (50-100): +10 bonus points
- Moderately cited (20-50): +5 bonus points
- Recent (<2 years, <20 citations): 0 (no penalty)
- Older (>5 years, <10 citations): -5 penalty

**Age-Normalized Citation Score:**
```
Normalized Score = (Total Citations / Years Since Publication) × 10
```
- >50 citations/year: +25 bonus
- 20-50 citations/year: +15 bonus
- 10-20 citations/year: +10 bonus
- 5-10 citations/year: +5 bonus

### Citation Context Analysis

**Quality of Citations:**
- Paper is foundational/seminal work: +15 bonus
- Cited positively by highly-cited papers: +10 bonus
- Multiple citations from Tier 1 venues: +10 bonus
- Mostly negative citations: -10 penalty
- Self-citations only: -5 penalty

---

## Author Reputation

### Author Evaluation

**Indicators of High-Quality Authors:**
- h-index >50 (senior) or >20 (mid-career): +10 bonus
- Best paper awards in Tier 1 venues: +10 bonus
- Fellow of ACM/IEEE/AAAI: +10 bonus
- Affiliated with top institution: +5 bonus
- Multiple highly-cited papers: +5 bonus

**Red Flags:**
- Affiliated with predatory venues: -20 penalty
- Pattern of low-quality publications: -10 penalty
- Unusual publication velocity (>20/year): Caution

---

## Composite Scoring Formula

### Final Score Calculation

```
FINAL SCORE = 
  (Venue Score × 0.25) +
  (Paper Quality Score × 0.35) +
  (Relevance Score × 0.25) +
  (Citation Score × 0.10) +
  (Author Reputation × 0.05)
```

### Score Interpretation

| Score Range | Classification | Action |
|-------------|----------------|--------|
| **90-100** | Essential | Must read deeply, extract thoroughly |
| **80-89** | Very High Priority | Read carefully, detailed extraction |
| **70-79** | High Priority | Read and extract key points |
| **60-69** | Medium Priority | Skim thoroughly, selective extraction |
| **50-59** | Low Priority | Quick skim, note key ideas |
| **40-49** | Very Low Priority | Brief scan only |
| **<40** | Exclude | Skip unless specific need |

---

## Special Considerations

### Bias & Diversity

**Geographic Diversity:**
- Ensure representation from different regions
- Don't over-weight US/European venues
- Consider high-quality Asian, South American venues

**Methodological Diversity:**
- Include theoretical, empirical, applied work
- Balance between ML and symbolic approaches
- Include interdisciplinary perspectives

**Temporal Balance:**
- Foundational papers (even if old)
- Recent advances (even if few citations)
- Historical evolution coverage

### Domain-Specific Adjustments

**For Knowledge Base Research:**
- Database venues (SIGMOD, VLDB) highly relevant
- NLP venues (ACL, EMNLP) crucial for extraction
- Semantic Web venues (ISWC, ESWC) core content
- ML venues (NeurIPS, ICML) for learning approaches

### Quality vs. Relevance Trade-offs

**High Quality but Low Relevance:**
- Useful for methodology
- Good for understanding adjacent domains
- Can inform approach but not core content

**Lower Quality but High Relevance:**
- More scrutiny required
- Validate findings against other sources
- Useful if it's the only source on a topic

---

## Flagging System

### Paper Flags

**Must Read:**
- Score >85 overall
- Critical relevance to primary RQ
- Seminal/foundational work

**High Priority:**
- Score 70-84
- High relevance to sub-problems
- Strong methodology to adopt

**Survey/Review:**
- Excellent for getting overview
- Good for citation mining
- Use to identify research clusters

**Code Available:**
- Bonus for reproducibility
- Useful for practical understanding
- Test and validate claims

**Dataset Introduced:**
- Important for benchmarking
- Useful for understanding evaluation
- May use in our own work

**Caution Required:**
- Low venue quality but cited content
- Conflicting results with other papers
- Potential methodological issues
- Preprint needing validation

**Exclude:**
- Off-topic
- Low quality
- Superseded by better work
- Predatory venue

---

## Practical Application Guide

### Step-by-Step Source Evaluation

1. **Initial Screening (30 seconds)**
   - Check venue (Tier 1-5?)
   - Read title (relevant?)
   - Scan abstract (promising?)
   - Decision: Proceed or Skip

2. **Quick Assessment (2 minutes)**
   - Check author affiliations
   - Look at citation count
   - Read conclusion
   - Score: Initial relevance (0-100)

3. **Venue Score (1 minute)**
   - Look up venue tier
   - Apply venue score (20-100)

4. **Detailed Evaluation (10 minutes if proceeding)**
   - Skim full paper
   - Complete quality checklist
   - Calculate quality score (0-100)
   - Refine relevance score

5. **Final Scoring (2 minutes)**
   - Calculate composite score
   - Apply bonuses/penalties
   - Assign priority
   - Add to appropriate reading queue

### Decision Tree

```
Is venue Tier 1 or 2?
├─ YES: Proceed to detailed evaluation
└─ NO: Is relevance >80?
    ├─ YES: Proceed to detailed evaluation
    └─ NO: Is it a seminal/highly-cited paper?
        ├─ YES: Proceed to detailed evaluation
        └─ NO: Quick scan only or skip
```

---

## Quality Assurance

### Regular Calibration

**Monthly Review:**
- Sample 10 random papers
- Re-evaluate with criteria
- Check for scoring consistency
- Adjust criteria if needed

**Peer Checks:**
- Discuss controversial ratings
- Get second opinions on edge cases
- Document reasoning for unusual scores

**Learning & Adaptation:**
- Track which papers proved most useful
- Identify scoring errors
- Refine criteria based on experience
- Update venue rankings annually

---

## Tools & Resources

### Useful Databases & Tools

**For Impact Metrics:**
- **Scopus** - Comprehensive metrics
- **Web of Science** - Citation data
- **Google Scholar** - Broad coverage, easy access
- **Semantic Scholar** - AI-powered, citation context

**For Venue Ranking:**
- **Google Scholar Metrics** - h5-index by venue
- **CORE Rankings** - Conference rankings (A*, A, B, C)
- **SJR (Scimago Journal Rank)** - Journal rankings
- **Journal Citation Reports** - Impact factors

**For Author Evaluation:**
- **Google Scholar Profiles** - h-index, citations
- **DBLP** - Complete publication lists
- **Semantic Scholar Author Pages** - Impact metrics

**For Citation Analysis:**
- **Connected Papers** - Visual citation networks
- **Citation Gecko** - Citation expansion
- **VOSviewer** - Bibliometric visualization

---

## Examples

### Example 1: High-Quality Paper

**Paper:** "Knowledge Graph Embedding: A Survey of Approaches and Applications"  
**Venue:** TKDE (IEEE Trans on Knowledge and Data Engineering)  
**Year:** 2017  
**Citations:** 3500+

**Scoring:**
- Venue: Tier 1 journal = 95 points
- Quality: Survey paper, comprehensive = 90 points
- Relevance: Directly addresses KB representation = 100 points
- Citations: 3500+ citations, age-normalized excellent = 25 bonus
- Authors: Top researchers in field = 10 bonus

**Composite Score:** (95×0.25) + (90×0.35) + (100×0.25) + (25×0.10) + (10×0.05) = 89.75

**Classification:** Essential (Must Read)

### Example 2: Recent Preprint

**Paper:** "LLMs for Knowledge Base Construction" (hypothetical)  
**Venue:** arXiv preprint  
**Year:** 2025  
**Citations:** 5

**Scoring:**
- Venue: Tier 4 preprint = 30 points
- Quality: Good methodology, but not peer-reviewed = 70 points
- Relevance: Highly relevant to current trends = 90 points
- Citations: Recent, no penalty = 0 adjustment
- Authors: Mid-career researchers from good institution = 5 bonus

**Composite Score:** (30×0.25) + (70×0.35) + (90×0.25) + (0×0.10) + (5×0.05) = 55.3

**Classification:** Medium Priority (Skim thoroughly)  
**Flag:** Caution - validate against peer-reviewed sources

---

## Appendix: Venue Lists

### Complete AI/ML Conference Rankings (by h5-index)

1. NeurIPS (~280)
2. ICML (~250)
3. ICLR (~260)
4. CVPR (~390)
5. ECCV (~240)
6. ACL (~160)
7. AAAI (~180)
8. EMNLP (~120)
9. ICCV (~270)
10. IJCAI (~90)

*(For knowledge base research, prioritize: AAAI, ACL, IJCAI, NeurIPS, ICML)*

### Database Conference Rankings

1. SIGMOD (~90)
2. VLDB (~90)
3. ICDE (~70)
4. EDBT (~40)

### Semantic Web / Knowledge Engineering

1. ISWC (~50)
2. ESWC (~35)
3. K-CAP (~25)
4. EKAW (~20)

---

*End of Source Ranking Criteria*

**Last Updated:** October 22, 2025  
**Next Review:** January 2026

