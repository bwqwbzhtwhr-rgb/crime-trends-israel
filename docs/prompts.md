# AI Usage and Main Prompts

Two AI tools were used in this project, for different parts of the work.

| Tool | Used for |
|---|---|
| ChatGPT | Topic and dataset selection, combining and translating the data, initial planning, original sketch |
| Claude | Data validation, review against the guidelines, design decisions, technical plan, dashboard development and testing |

---

# ChatGPT – Data Preparation and Dashboard Planning

**Note:** The work with ChatGPT was a gradual conversation of questions, consultation, and joint decisions. The prompts below are an English **summary of the original prompts, not exact quotations**. They were provided by the student.

**Prompt 1 – Understanding the Assignment**

> Review the assignment guidelines, dashboard design principles, and technical appendix. Explain the assignment requirements, expected deliverables, and recommended workflow step by step.

**Prompt 2 – Dataset Selection**

> Help me find a reliable dataset related to the Israel Police, focusing on crime trends in Israel. Ensure that the dataset meets the assignment requirements of at least 200 records and 7 columns.

**Prompt 3 – Data Preparation and Translation**

> Review and combine the three official Israel Police datasets from 2023, 2024, and 2025 into a single dataset. Translate the relevant column names, police districts, crime categories, and offense types into English. Aggregate the data by year, quarter, police district, crime category, and offense type while preserving the original record totals. Identify data quality issues and verify the accuracy of the aggregated results.

**Prompt 4 – Dashboard Planning**

> Help me define the dashboard's objective, target audience, and key analytical questions. Suggest relevant KPIs, charts, and interactive filters based on the available dataset and the assignment requirements.

**Prompt 5 – Initial Dashboard Sketch**

> Create an initial dashboard sketch in English using the actual dataset. Include four KPI cards, three charts, a ranking table, and three interactive filters. Apply the dashboard design principles provided by the lecturer, including visual hierarchy, consistent colors, readability, meaningful comparisons, and a single-screen layout without scrolling.

**Prompt 6 – Design and Requirements Validation**

> Review the proposed dashboard structure against the assignment guidelines and assess whether the selected data elements, visualization types, and interactive components meet the lecturer's requirements.

---

# Claude Code – Dashboard Development and Implementation

**Note:** The conversation was in Hebrew. The prompts below are English translations; Prompt 1 is condensed. The work took place in a conversation in the Claude app.

**Prompt 1 – Project brief and working rules** (condensed)

> I need to complete an assignment in the BI and Data Visualization course. Guide me gradually, like a private tutor and a work partner. I want to understand the process and be involved in the decisions.
>
> Working rules: one step at a time; do not build the project on your own; do not move to the next step until I explicitly approve; explain each step and its link to the lecturer's requirements; explain your plan before writing code or creating files; present options with advantages and disadvantages; use simple language; summarize each step; mark your own recommendations as such; communicate in Hebrew, with all deliverables in English; publish nothing on GitHub without my approval.
>
> Topic: Crime Trends in Israel, 2023–2025. Audience: district commanders, crime analysts, and senior decision-makers in the Israel Police.
>
> Data rules: use only the attached CSV; do not invent or complete data; sum Record_Count rather than counting rows; distinguish recorded offenses from investigation cases; exclude and document Data entry error records; verify calculations against the source; do not conclude that a district is more dangerous based on counts alone.
>
> For now, perform Step 1 only: read the files and explain what the assignment requires, what I have done, and what is missing.

**Prompt 2 – Starting the work**

> Let's do the work step by step. Attached is the dataset I chose; let's start with Step 1.

*Next, the student supplied the lecturer's three documents and the original sketch.*

**Prompt 3 – Decisions on design and technical structure**

*Claude presented options for each decision, and the student chose among them. The choices are listed in `decisions.md`.*

**Prompt 4 – Number of dashboard elements**

> I went over the lecturer's guidelines again. Since the requirement is for 8 different data elements and not 8 different charts, and each of the four KPI cards presents an independent and different metric, we will continue with the current structure of 8 data elements and 3 interactive filters. There is no need to add elements at this stage, to avoid visual clutter. During the build we will make sure that all elements appear on one screen without scrolling and follow the lecturer's design principles.

**Prompt 5 – Documenting the use of AI** (condensed)

> Add the ChatGPT prompts to the AI usage document under a separate heading, and state that they are summaries, not exact quotations. Document the prompts from our work separately. Distinguish between what was done with ChatGPT and what was done with Claude Code, and keep a reliable record of the actual process.

**Prompt 6 – Layout**

*After approving Step 5, the student received two empty layouts to compare and chose layout B, with the full-height table column.*

**Prompt 7 – KPI cards**

*The student approved Claude's plan for Step 6: embed the CSV in the dashboard, calculate the four KPI cards for 2025, and verify the results with a separate calculation.*

**Prompt 8 – Trend chart**

*The student chose to show only the leading district in the KPI card, and approved building the quarterly trend chart.*

**Prompt 9 – District chart**

*The student chose "largest decrease" for the insight line, and the police district chart was built.*

**Prompt 10 – Category chart**

*The student chose how a selected category outside the top five should appear, and the category chart was built.*

**Prompt 11 – Offense table**

*The student chose the insight line for the table, and the top-10 offense table with flagged exceptions was built.*

**Prompt 12 – Filters and interactivity**

*The student chose that clicking a district should also filter the dashboard, and approved activating the filters, drill-down, and Reset button.*

**Prompt 13 – Design**

*The student chose a dark background for the main card, and approved clearer offense names in the cards and a clearer table title.*

**Prompt 14 – Final checks**

*The student chose to flag changes only when the previous year had at least 100 offenses, and approved the final checks.*

**Prompt 15 – Publishing**

*The student confirmed her manual checks and chose to upload the project to GitHub herself, with step-by-step guidance from Claude.*
