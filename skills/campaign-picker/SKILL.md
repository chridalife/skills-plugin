---
name: campaign-picker
description: Pick the best campaigns from two Content Rewards reports (3-day and 20-day): drop duplicates and invalid campaigns, then return the best 5, the best 2 of those 5, and the single best of the 2, ranked, then save the result in Notion and Drive inside the project and replace this prompt's own previous result.
---

# Campaign picker: best 5, best 2, best 1

## When to use it

Rida pastes a full 3-day campaign report and a full 20-day campaign report into the [3-DAY LIST] and [20-DAY LIST] slots, optionally names campaigns he does not want in [REJECTED], optionally names the project where the result should be saved in [PROJECT], and wants the best 5 campaigns, then the best 2 of those 5, then the single best of the 2, all of it ranked, saved in Notion and Drive.

## Input

- [3-DAY LIST]: the full 3-day report.
- [20-DAY LIST]: the full 20-day report.
- [REJECTED]: optional. Names or numbers of campaigns he does not want.
- [PROJECT]: the Notion and Drive project where the result is saved. Empty means 💰 Winning Campaigns USA 2026.

## Steps, in order

1. Extract. From each report pull every campaign with these fields: Campaign Name · CPM · Remaining · Max payout · Min views · Clippers · Audience · Source · Source link.
2. Deduplicate. If the same campaign is in both reports, keep it once and use the newer number.
3. Hard exclusions. Remove a campaign when:
   - the footage carries an ad, a sponsor read or paid promotion, such as #Ad, a promo code, a brand deal or a betting sponsor;
   - no footage is published right now;
   - Clippers is more than 40;
   - Min views is 10,000 or more, because that is hard for a new account;
   - crypto, trading, gambling, music-only, brand or app promo, trailer;
   - the audience is not US/UK/CA/AU;
   - he listed it in [REJECTED].

```
```
4. Rank by this priority, in this order: no minimum views first, then higher CPM, then fewer Clippers, then a source that is verified and available now, then bigger Remaining.
5. Best 5. For each one: name · CPM · Min views · Clippers · Remaining · source verified or not · one-line reason.
6. Best 2 of the 5, and why they are the safest to start with.
7. Best 1 of the 2, and why.
8. Removed list, one line each with its reason.
9. Save and replace. Once the result is ready, save it in Notion and in Drive inside the [PROJECT] project: a Notion page with the full text, and a Drive folder holding a TXT and a PDF with the same text. If an older result from this prompt already exists, send it to Trash and put the new one in its place, then confirm that only the new one is left. Never remove a result that belongs to another prompt, and touch nothing outside that project. Give the Notion page link and the Drive folder link at the end of the answer.

## Hard rules

- Every number comes from the reports he pasted. Invent no number.
- Anything not stated: write "غير مذكور".
- Never list a campaign twice.
- When the source is not verified, say so exactly.
- Darija, with the technical terms kept in English.
- The only thing allowed to be removed is this prompt's own previous result, and it goes to Trash, never a permanent delete.
- If any part of the save cannot be done, say it in one line and finish the rest.

## Done means

The full result (best 5, best 2, best 1, and the removed list) saved in Notion and in Drive inside the project, with only the new result left, plus the links.
