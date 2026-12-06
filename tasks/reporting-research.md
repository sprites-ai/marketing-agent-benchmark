# Reporting and research: 3 marketing agent tasks

Answers from the accounts themselves, and the competitive picture around them.

Give each prompt to the agent you are testing, word for word. Then compare what comes back with the expected output and the notes under it. Back to the [full benchmark](../README.md).

## A Monday report across channels

Task slug: `weekly-report` ([see it on the Marketing Arena page](https://www.sprites.ai/marketing-arena#weekly-report))

Prompt:

```text
Send me a report across Google, Meta and LinkedIn every Monday.
```

Expected output: Running autopilot

What a good answer includes. Sprites does this on the task: Sprites sets up an autopilot that reads every channel each week and sends the report, as a PDF when you want one.

Capabilities it exercises:

- Scheduled autopilots that check the accounts and act
- Reads Google Ads performance and search terms
- Reads Meta campaigns, ad sets and ads
- PDF reports

## Diagnose a drop

Task slug: `diagnose-drop` ([see it on the Marketing Arena page](https://www.sprites.ai/marketing-arena#diagnose-drop))

Prompt:

```text
Why did our leads drop last week?
```

Expected output: Answer with the numbers

What a good answer includes. Sprites does this on the task: Sprites compares the periods across the ad accounts and GA4 and names what moved, with the change that fixes it staged.

Capabilities it exercises:

- Reads Google Ads performance and search terms
- Reads Meta campaigns, ad sets and ads
- Reads Google Analytics 4
- Every change staged as an approval card

## What competitors spend

Task slug: `competitor-spend` ([see it on the Marketing Arena page](https://www.sprites.ai/marketing-arena#competitor-spend))

Prompt:

```text
How much is our biggest competitor spending on ads, and where?
```

Expected output: Report

What a good answer includes. Sprites does this on the task: Sprites reads their live ads and estimates the spend per channel as a range, with what they are pushing right now.

Capabilities it exercises:

- Competitor ads from the platform libraries and the Sprites ads library
- Competitor ad spend estimated as a range
