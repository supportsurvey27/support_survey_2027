# Stakeholder Satisfaction Survey – Support Functions

The survey page is hosted on GitHub Pages, and answers are saved to a Google Sheet through Google Apps Script. The survey wording follows *Support Function Survey – Final Document*.

- `index.html`: the survey page. All the survey text is grouped near the top of the script, under "Survey text".
- `apps-script/Code.gs`: receives answers and writes them to the Sheet.

## What's in this version

- **Division** and **Department** on the first screen after the intro (both required).
- Section 1: pick from the 12 support functions.
- Section 2: for each function picked, 9 statements rated **10 = Excellent to 1 very poor** (plus "Not applicable"), then 2 open questions.
- **Start over** button at the top right. It asks for confirmation, then clears all answers on this device.
- **Update my answers** after sending: the new answers replace the old ones.

## Updating from the previous version

You already have the Sheet, the script and the GitHub repo, so you only need to swap the files.

### 1. Update the script (Apps Script)

1. Open your Sheet, then go to **Extensions → Apps Script**.
2. Select everything in `Code.gs`, delete it, and paste in the new `apps-script/Code.gs`. Save.
3. In the function dropdown, pick **setup** and click **Run**. A new **Final Responses** tab with the new columns appears. The old **Responses** tab is left as it was, so you can delete it once you no longer need it.
4. Publish the new version, keeping the same URL: **Deploy → Manage deployments**, click the **pencil (Edit)**, set **Version: New version**, then **Deploy**.

### 2. Update the page (GitHub)

1. Open `index.html` from this folder and find `const SCRIPT_URL="";` near the top of the script.
2. Paste your existing web app URL (ending in `/exec`) between the quotes, then save.
3. In your GitHub repo, go to **Add file → Upload files**, drag in the new `index.html` and `README.md`, and click **Commit changes**. This replaces the old files.
4. Wait 1–2 minutes, then open your survey link with `?v=3` added to the end to skip the old cached copy.

### 3. Test

Fill in the survey once and check that rows appear in **Final Responses**. Try **Start over** too. Then delete your test rows.

## First-time setup (new Sheet or new repo)

1. Create a Google Sheet, open **Extensions → Apps Script**, paste in `Code.gs` and save. Pick **setup** in the dropdown and click **Run**, then approve access.
2. Go to **Deploy → New deployment → Web app**, with **Execute as: Me** and **Who has access: Anyone**. Copy the URL ending in `/exec`.
3. Paste the URL into `const SCRIPT_URL=""` in `index.html`.
4. Create a **public** GitHub repo, upload `index.html` and `README.md`, then go to **Settings → Pages**, choose **Deploy from a branch**, branch **main**, folder **/ (root)**.

## Reading the results (Final Responses tab)

There is one row per person per function. Rows from one person's submission share the same **SubmissionId**.

| Column | Holds |
| --- | --- |
| Timestamp | When it was sent |
| SubmissionId | Groups one person's rows |
| Division, Department | As typed by the person |
| Function | The function rated, e.g. "Legal (CEO’s Office)" |
| FunctionsSelected | All functions this person picked |
| Q1–Q9 | Ratings from 10 (Excellent) to 1 (very poor); blank = Not applicable |
| Q10 Does well, Q11 Improvements | Open-text answers |

Question key (shown here for the Legal function):
1. The Legal team responds to my queries & requests in a timely manner.
2. The information & guidance provided by Legal team are accurate & reliable
3. The Legal team demonstrates professionalism & customer focused approach
4. The Legal team is approachable & willing to assist when needed
5. The Legal team adds value to my decision making where required
6. Processes & approval workflows are efficient & easy to follow
7. The Legal team demonstrates a good understanding of my department’s operational requirements & challenges (Cross functional understanding)
8. The Legal team acts in the best interest of the organization rather than focusing solely on departmental objectives (Cross functional understanding)
9. Overall, I am satisfied with the support received from the Legal team (Overall Satisfaction)
10. What does the Legal team do particularly well?
11. What improvements would you like to see from the Legal team?

When averaging, leave out the blanks: a blank means Not applicable, not zero. Division and Department are free text, so tidy up spelling variations (e.g. "Comm." vs "Commercial") before grouping by them.

## Running the survey

- **Close the survey:** set `SURVEY_OPEN = false` in Code.gs, save, then deploy a new version (Manage deployments → Edit → New version). The link stays the same.
- **After any change to Code.gs**, deploy a new version, or the change won't take effect.
- **Responses aren't tied to a name.** The page doesn't ask for names, but Division and Department may make some answers identifiable in small teams. Anyone with the link can answer.
