---
name: campaign-picker
description: "Pick the best campaigns from two Content Rewards ranking reports (3-day and 20-day): best 5, best 2, best 1, with the removed list, then save the result into the Notion and Drive project."
---

TASK: Pick the best campaigns from two reports

INPUT: fill these slots, then send.

[3-DAY LIST]
Paste the full 3-day report here
[/3-DAY LIST]

[20-DAY LIST]
Paste the full 20-day report here
[/20-DAY LIST]

[REJECTED]
Optional: names or numbers of campaigns I do not want
[/REJECTED]

[PROJECT]
The Notion and Drive project where the result is saved. If left empty, use 💰 Winning Campaigns USA 2026
[/PROJECT]

GOAL
From the two reports, give me the best 5 campaigns, then the best 2 of those 5, then the best 1 of those 2, everything ranked by preference.

STEP 1, extract
From each report, pull every campaign with these fields: Campaign Name · CPM · Remaining · Max payout · Min views · Clippers · Audience · Source · Source link · Mandatory · Edit · Public / Application.

STEP 2, remove duplicates
If the same campaign appears in both reports, keep it once and use the newer numbers.

STEP 3, remove what does not qualify, hard exclusions
- Ads, sponsor reads or paid promotion in the footage, such as #Ad, a promo code, a brand deal or a betting sponsor
- No published footage available right now
- More than 40 clippers
- Min views 10,000 or more, because that is hard for a new account
- Crypto · trading · gambling · music-only · brand or app promo · trailer
- Audience not US/UK/CA/AU
- Application-only: I need approval before I can start, so it is not guaranteed
- End date less than 7 days away
- Anything I put in [REJECTED]

STEP 4, ranking, in this priority
1. Higher expected payout: CPM x views
2. No minimum views to get paid
3. Higher CPM (no ceiling, any CPM however high it is)
4. Fewer clippers
5. Source verified and available right now
6. Larger remaining budget

STEP 5, best 5
For each one: name · CPM · Min views · Clippers · Remaining · Mandatory · Edit · Public / Application · source verified or not · one line of reason.

STEP 6, best 2 of the five, and why they are the safest to start with.

STEP 7, best 1 of the two, and why.

STEP 8, the list of what I removed, one line each with the reason.

STEP 9, save and replace
After you give me the result, save it in Notion and in Drive inside the project in [PROJECT]: a Notion page with the full text, and a Drive folder holding the TXT, the PDF and the SKILL.md with the same text, plus a Google Doc with the same text. The page and the folder are named 🏆 BEST PICKS | 3 Days + 20 Days | D/M/YY, the files are best-picks-3days-20days-D-M-YY.txt, .pdf and -SKILL.md, and the new page ends with a Files section in the same shape as my other pages: the line Files, then Drive folder, TXT, PDF, SKILL.md, Google Doc, each label carrying its real link.
If an old result of this same prompt exists, send it to Trash and put the new one in its place, and confirm that only the new one remains.
Do not remove a result belonging to another prompt, and do not touch anything outside that project.
Give me the Notion page link and the Drive folder link at the end of the answer.

RULES
- Every number comes from the reports I pasted. Never invent a number.
- Anything missing: write "Not stated".
- Never list the same campaign twice.
- If a campaign's source is not verified, say so exactly.
- Missing values use "Not stated", never "?".
- The only thing allowed to be removed is the old result of this same prompt, and it goes to Trash, not a permanent delete.
- If one of the two reports is empty, partial or missing, say it in one line and work with what is there. If fewer than 5 campaigns qualify, give the ones that do and say how many you found. Never pad to reach 5.
- If any part of the save cannot be done, say it in one line and finish the rest.

DONE MEANS: the full result (best 5, best 2, best 1, and the removed list), saved in Notion and Drive inside the project, with only the new result remaining, plus the links.
