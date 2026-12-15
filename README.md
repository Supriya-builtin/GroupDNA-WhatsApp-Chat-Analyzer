# GroupDNA-WhatsApp-Chat-Analyzer
**GroupDNA** is a Python data analytics project that parses an exported WhatsApp group chat (`hostel_bois for minor project 1.txt`) and extracts activity trends, response times, silent streaks, keywords, personality archetypes, and a final summary report.

## Tech Stack & Constraints
* **Language & Library:** Pure Python + `numpy` (no external visualization or NLP libraries)
* **Dataset:** 6 participants across a 60-day window (`01 Apr 2024` – `30 May 2024`, 3,178 raw lines)

## Features Implemented
1. **WhatsApp Chat Parser** — Separates real messages, system notices, omitted media, and deleted messages.
2. **Group Overview** — Date range, total message count, and member rankings/shares.
3. **Most Active Day & Hour** — Identifies peak day and peak hour of group activity.
4. **Activity Heatmap** — 24-hour per-member matrix rendered with ASCII shading (`.`, `:`, `+`, `#`).
5. **Top Words** — Filters stop words and punctuation to rank the top 15 words.
6. **Response Speed & Silent Streaks** — Average reply time (in minutes) and longest consecutive inactive streak (in days).
7. **Personality Archetype Detection** — Scores 8 core archetypes plus the bonus college-life archetype (`THE MESS/CANTEEN PLANNER`), assigning primary and runner-up traits.
8. **Final Summary Report** — Prints and saves `GroupDNA_Final_Report.txt`.
9. **Bonus: Personal Top 3 Words** — Top 3 signature words per participant.

## How to Run
* **Google Colab:** Upload `hostel_bois for minor project 1.txt` to the session files, open the `.ipynb` notebook, and select **Runtime → Run all**.
* **Local Python:** Place `hostel_bois for minor project 1.txt` in the working directory and run the notebook/script in Python 3 with `numpy` installed.
