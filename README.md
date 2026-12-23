# AI-Assisted Qualitative Coding  

![Version: v1.0](https://img.shields.io/badge/version-v1.0-blue.svg)
![Status: Published](https://img.shields.io/badge/status-published-brightgreen.svg)

*Accessibility verified: screen-reader friendly, plain-language compliant*

Built as part of the [Applied AI Innovation and Research Enablement (AIRE) program](https://github.com/aire-program).

Qualitative coding is essential for understanding meaning in interviews, focus groups, or open-ended survey responses—but it’s also time-intensive.  
This tutorial shows how artificial intelligence can assist (not replace) human judgment in identifying patterns and themes. Using **Azure AI Studio**, **Excel Copilot**, and **Power BI**, you’ll generate preliminary codes, validate AI-generated categories, and reflect critically on interpretive bias.  
The goal is to integrate AI as a thoughtful research assistant—helping you move from unstructured text to initial insights while maintaining transparency and scholarly integrity.

## What You’ll Learn
- Upload and analyze qualitative text data using **Azure AI Studio**.  
- Generate preliminary codes and categories using prompt-based natural language processing.  
- Compare AI-suggested codes with your own human interpretations.  
- Visualize and refine code frequency or relationships using **Power BI**.  
- Reflect on interpretive differences and potential bias in [`/deliverables/REFLECTION.md`](deliverables/REFLECTION.md).

## Tools You’ll Use
- **Azure AI Studio (Prompt Flow)** – to analyze and extract qualitative codes from text.  
- **Excel Copilot** – to organize, cluster, and summarize coded data.  
- **Power BI** – to visualize relationships and theme frequencies for validation.  

## Prerequisites
- A Microsoft account with access to **Azure AI Studio** and **Power BI (education tier)**.  
- A spreadsheet or `.csv` file containing short qualitative responses or interview excerpts.  
- Familiarity with basic qualitative coding concepts and research ethics.  

## Hands-On Build

### Step 1 – Prepare Your Dataset  
**What:** Create a `.csv` file with two columns: `ResponseID` and `Text`. Include 10–20 sample responses.  
**Why:** Structuring data ensures the AI can process text consistently across samples.  
**Validate:** Each row contains one complete text entry and a unique ID.

### Step 2 – Access Azure AI Studio  
**What:** Log in at [ai.azure.com](https://ai.azure.com) and select **Prompt Flow** or **Playground**.  
**Why:** This interface allows natural-language prompts to generate initial qualitative codes.  
**Validate:** You can open a new project with a text input window visible.

### Step 3 – Upload or Paste Text Data  
**What:** Upload your `.csv` file or paste several responses into the input area.  
**Why:** Providing raw qualitative data gives the AI material to code and summarize.  
**Validate:** The text preview appears correctly formatted with clear sentence boundaries.

### Step 4 – Generate Preliminary Codes  
**What:** Enter a prompt such as:  
> “Read the following responses and suggest 3–5 initial qualitative codes or themes.”  
**Why:** The AI generates candidate categories that summarize meaning across responses.  
**Validate:** The output lists short, descriptive phrases such as “workload stress,” “team communication,” or “policy confusion.”

### Step 5 – Export Results to Excel  
**What:** Copy or export AI-generated codes into **Excel Copilot**. Pair each response with the suggested codes.  
**Why:** Excel allows sorting, grouping, and validation through additional human review.  
**Validate:** Each text entry now has one or more assigned codes in the adjacent cells.

### Step 6 – Conduct Human Validation  
**What:** Review and adjust AI-suggested codes manually. Merge similar themes or re-label vague ones.  
**Why:** Human interpretation ensures context-sensitive accuracy and identifies misclassifications.  
**Validate:** At least 80% of responses have reviewed and confirmed final codes.

### Step 7 – Analyze and Visualize in Power BI  
**What:** Import your validated Excel sheet into **Power BI** and create bar charts showing code frequencies.  
**Why:** Visualization helps identify dominant and overlapping themes across the dataset.  
**Validate:** The chart displays unique code labels and corresponding counts.

### Step 8 – Compare AI vs. Human Coding  
**What:** In Excel, calculate agreement rates by comparing AI-suggested vs. final codes.  
**Why:** Measuring alignment highlights areas where AI performed well and where human context was essential.  
**Validate:** A summary table shows the percentage of codes retained, merged, or changed.

### Step 9 – Reflect on Bias and Interpretation  
**What:** Write a short reflection summarizing insights, disagreements, and interpretive bias.  
**Why:** Reflection ensures transparency about the collaborative role of AI in analysis.  
**Validate:** Save your reflection to `/deliverables/REFLECTION.md` including examples of bias or context loss.

## Responsible AI Checklist
| Principle | Research Question |
|------------|--------------------|
| **Bias** | Did the AI misclassify responses due to cultural or linguistic variation? |
| **Consent** | Were participants informed about AI-assisted data processing? |
| **Provenance** | Can you trace how AI-generated codes were derived and modified? |
| **Accessibility** | Are coded data and visualizations accessible to collaborators? |
| **Contextual Risk** | Could AI interpretation distort participant meaning or confidentiality? |

## Validate & Troubleshoot
- **AI produces repetitive codes?** Rephrase the prompt to limit redundancy (e.g., “unique themes only”).  
- **Unexpected categories?** Check whether ambiguous wording or jargon confused the model.  
- **Power BI import error?** Save Excel as `.xlsx` before connecting.  
- **Low agreement between AI and human codes?** Treat results as exploratory, not definitive, and note rationale in reflection.

## Deliverable Checklist
- [ ] Created structured qualitative dataset.  
- [ ] Generated AI-suggested codes in Azure AI Studio.  
- [ ] Reviewed and refined codes manually.  
- [ ] Visualized results in Power BI.  
- [ ] Documented reflection in `/deliverables/REFLECTION.md`.  

© 2025 Ethan Watrall. Licensed under the MIT License.
