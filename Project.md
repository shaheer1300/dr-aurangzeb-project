# Project details

## Objective:
A platform where academics can post news articles of two types:
1. Articles they have written themselves
2. Articles they have found online

#### The Feel of the Product
This is purely for academics who are posting content from a unbiased prespective. Hence, a more academic feel to the product is vital. 

For now I am creating a simple list of what possbily 

There are two avenues for individuals to upload articles:
1. Manually, the upload a tex or pdf document
2. Automatic, the code will automatically ingest articles online. 

## Onboarding Process: 
To maintain the unbiased, professional integrity of the platform, the onboarding process includes a verification layer to ensure all contributors are active members of the academic community.

- Credential Verification: Integration with ORCID or institutional email (.edu, .ac.uk, etc.) to verify academic standing.

- Field of Expertise: Users select their primary and secondary research disciplines (e.g., Computational Physics, Behavioral Economics) to categorize their contributions.

- Public Profile: A minimalist, CV-like display showing the user's verified publications and a history of their curated "Found Online" articles.

- Location

- Political Views

- Their own religion

## Technical Implementation: Article Ingestion
The platform handles content through two distinct pipelines to ensure metadata accuracy and formatting consistency.

#### 1. Manual Upload (Author-Authored)

Designed for original research summaries and academic news written by the user.

- File Support: Supports .tex (LaTeX) and .pdf formats.
- Parsing Engine: Uses a Pandoc-based backend to convert LaTeX math and citations into web-friendly formats while preserving scholarly notation.
- Metadata Extraction: Automatically pulls Title, Abstract, and References from the uploaded document to pre-fill article details.

#### 2. Automatic Ingestion (Curated Content)
A tool for academics to share and contextualize existing online findings.

- Web Scraping & RSS: Monitors pre-approved scholarly journals and news outlets (e.g., Nature, ScienceDaily, arXiv).

- URL Ingestion: Users can paste a DOI or URL; the system fetches the metadata, Open Graph images, and a summary.

- Bias Check: A peer-tagging system where other academics can flag articles for sensationalism or lack of empirical backing to maintain the "Unbiased" objective.

Note: Since there will be categories you need to be a way to handle that as well.

## The Academic Interface (UX/UI)
The "feel" of the product prioritizes readability and information density over social media engagement metrics (like "likes" or "viral" trending).

- Typography: Utilizes serif fonts (e.g., Computer Modern or Charter) for long-form reading to mimic journal aesthetics.

- Distraction-Free Layout: A clean, "Paper-White" UI with high contrast and no intrusive advertisements or sidebar clutter.

- Citation Integration: Every article, whether manual or automatic, includes a generated citation block in APA, MLA, and BibTeX formats.

- Annotated Discussions: Instead of a standard comment section, the platform utilizes a "Peer Review" style thread where responses must be backed by evidence or citations.

## The News Feed (Grid System)

The primary landing page must display articles in a structured box/card format, similar to the Coursera course catalog, to allow for quick scanning of diverse topics.Card Specifications:Layout: A responsive $3 \times N$ or $4 \times N$ grid.Content per Box:Header: A small "Category Tag" (e.g., Quantum Chemistry) and a "Type Badge" (Original vs. Curated).Visual: A clean, high-resolution thumbnail or a generated "Graphical Abstract."Body: Bolded Title (max 2 lines) followed by a 3-line truncated abstract.Footer: Author/Curator name with an ORCID icon and a "Date Published" timestamp.Hover State: Subtle elevation or border-color shift to indicate interactivity without breaking the flat academic design.

## Taxonomy & Category Handling
To maintain organization, the platform uses a Dual-Layer Taxonomy to handle content distribution.

1. The Disciplinary Hierarchy
Content must be tagged according to a standardized academic tree (e.g., based on the Fields of Science and Technology classification).

    - Primary Category: Broad fields (e.g., Natural Sciences, Social Sciences).

    - Secondary Category: Specific sub-fields (e.g., Organic Chemistry, Macroeconomics).

2. Implementation Logic

    - Filtering: The UI must provide a "Category Sidebar" with a multi-select checkbox system, allowing users to cross-reference fields (e.g., viewing articles that sit at the intersection of Computer Science and Biology).

    - Automatic Tagging: For manual uploads, the system should use NLP to suggest categories based on the extracted Abstract. For automatic ingestion, use the DOI metadata or RSS source category.