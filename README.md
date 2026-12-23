# AI Customer Complaint Manager

An AI-powered customer feedback analysis and priority-routing workflow built with **n8n**, **Google Gemini**, and **Google Sheets**.

## Overview

Customers submit feedback through an n8n form. Google Gemini analyzes the feedback and returns:
- Urgency: High, Medium, or Low
- Reason for the urgency classification
- Recommended action

An IF node checks whether the response starts with `Urgency: High` and routes the result through the corresponding branch. The workflow displays the analysis in a form completion page and appends the feedback and analysis to Google Sheets.

## Workflow

1. **On form submission** — collects customer feedback.
2. **Message a model** — asks Gemini to classify urgency and recommend an action.
3. **If** — routes high-urgency feedback separately from other feedback.
4. **Form / Form1** — displays the generated analysis.
5. **Google Sheets append nodes** — store the feedback, urgency, analysis, and status.

## Tech stack

- n8n workflow automation
- Google Gemini
- Google Sheets
- Prompt engineering
- Conditional routing

## Setup

1. Import `workflows/ai-feedback-priority-router.json` into your n8n instance.
2. Configure your Google Gemini credential for the **Message a model** node.
3. Configure your Google Sheets credential for both **Append row** nodes.
4. Select your own Google spreadsheet and worksheet in both Google Sheets nodes.
5. Make sure the sheet has these column headers: `Feedback`, `Urgency`, `Reason`, `Status`.
6. Test with high-, medium-, and low-urgency feedback before activating the workflow.

## Example tests

**High urgency**
> My payment was deducted, but my order was not placed. I have not received a refund. Please resolve this immediately.

Expected routing: High-priority branch; status `Urgent`.

**Low urgency**
> I like the application and would love to see a dark mode feature in a future update.

Expected routing: Normal-priority branch; status `Normal`.

## Notes and limitations

- The IF node currently routes only responses beginning with `Urgency: High` to the high-priority branch. Medium and Low are routed through the other branch.
- This is an educational portfolio project. Review AI classifications before using them for real customer support decisions.
- The exported workflow is a sanitized template. Credentials are not included, and the Google Sheet ID is a placeholder. Configure your own accounts after importing.
- Add screenshots to the `screenshots/` folder to document successful tests.

## Security

Never commit API keys, OAuth tokens, credential exports, `.env` files, or private customer data. Keep credentials inside n8n's credential manager.
