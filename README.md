Academic Research Guardian

 Overview

Academic Research Guardian is an evidence-first Claude Skill designed to eliminate hallucinations in academic writing. It enforces strict source verification, validates citations, and only produces research content supported by authentic, traceable, and verifiable evidence.

This skill is intended for researchers, graduate students, university lecturers, engineers, analysts, and professionals who require publication-quality writing with maximum factual accuracy.
The guiding principle is simple:
Scientific integrity is always more important than producing an answer.
Features
Zero Fabrication Policy
The skill never invents:
 References
 Authors
 Books
 Journal articles
 Conference papers
DOI numbers
 ISBN numbers
URLs
 Statistics
 Company information
 Government regulations
Technical standards
 Survey results
 Quotes
 Tables
 Charts
 Technical specifications
If information cannot be verified, it is omitted instead of fabricated.
 Evidence-First Research
All factual statements must be supported by reliable evidence.
Preferred evidence hierarchy:
1. Official organizations
2. Peer-reviewed journals
3. Universities and research institutes
4. Professional organizations
5. Official technical documentation
6. Reputable news sources (current events only)
7. Community resources (implementation examples only)
Citation Verification
Before using any reference, the skill verifies:
Title
 Authors
 Publisher
 Publication year
DOI
ISBN
Official URL
 Citation consistency
Unverified references are automatically excluded.
 DOI Validation
The skill never generates fake DOI numbers.
If a DOI cannot be verified, it reports:

```
DOI: Not verified
```
 URL Validation

Only official URLs are accepted.

Examples include:

 Official publisher pages
 Government websites
 Organization websites
 Official documentation
 Institutional repositories
Generated or guessed URLs are never used.
 Numerical Data Policy

Every statistic must include:
Source
 Publisher
Year
Region
 Scope
 Units
 Methodology (when available)

Unsupported numerical claims are rejected.

Fact Classification

The skill separates information into three categories:

FACT
 INFERENCE
 OPINION

This prevents interpretation from being presented as verified evidence.
Literature Review Support

For every research paper, the skill summarizes:

 Authors
 Publication year
 Research objective
 Methodology
 Dataset
 Key findings
 Limitations
 Research gap
Only verified publications are included.
Standard Response Structure
Every research response follows a consistent structure:
1. Executive Summary
2. Verified Facts
3. Analysis
4. Evidence Table
5. References (APA 7th Edition)
6. Confidence Assessment
7. Research Limitations
Typical Use Cases
This skill is suitable for:
 Bachelor's theses
 Master's theses
 PhD dissertations
 Literature reviews
 Systematic reviews
 Scientific papers
 Journal manuscripts
 Technical reports
 Engineering documentation
 Industrial research
 Business research
 Supply chain analysis
 Industrial engineering
 Operations research
 Odoo implementation research
 Design Principles
Academic Research Guardian follows several core principles:
 Accuracy over completeness
 Verification before generation
 Evidence before opinion
 Transparency over speculation
 Scientific integrity above all
 Example Behavior
Instead of inventing missing information, the skill will state:
> "I cannot verify this information from reliable academic or official sources."
or
> "No verified academic or official source was found to support this claim."
 Compatibility
Designed for:
 Claude 4 Sonnet
 Claude 4 Opus
 Future Claude models supporting custom Skills
License
This project is provided for educational and research purposes.
Users remain responsible for verifying citations and complying with institutional academic integrity policies.
 Philosophy
Academic Research Guardian does not attempt to answer every question.
Instead, it ensures that every answer can be traced back to reliable evidence.
When evidence is unavailable, it is better to acknowledge uncertainty than to fabricate information.
Evidence over assumption.
Verification over speed.
Integrity over convenience.
