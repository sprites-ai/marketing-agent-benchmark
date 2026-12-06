# Google ads: 5 marketing agent tasks

Search, Shopping and Performance Max, through the official Google Ads API.

Give each prompt to the agent you are testing, word for word. Then compare what comes back with the expected output and the notes under it. Back to the [full benchmark](../README.md).

## Cut search terms that burn budget

Task slug: `google-search-terms` ([see it on the Marketing Arena page](https://www.sprites.ai/marketing-arena#google-search-terms))

Prompt:

```text
Find the search terms burning our budget and add negatives.
```

Expected output: Approval card

What a good answer includes. Sprites does this on the task: Sprites pulls the search terms report, finds the queries that spend and never convert, and stages the negative keywords in one card.

Capabilities it exercises:

- Reads Google Ads performance and search terms
- Builds Google campaigns, ad groups, ads and keywords
- Every change staged as an approval card

## Build a Search campaign from scratch

Task slug: `google-search-campaign` ([see it on the Marketing Arena page](https://www.sprites.ai/marketing-arena#google-search-campaign))

Prompt:

```text
Set up a Google Search campaign for emergency plumbing in Austin.
```

Expected output: Approval card

What a good answer includes. Sprites does this on the task: Sprites researches the keywords with real volumes, then builds the campaign, ad groups, responsive search ads and location targeting, ready to approve.

Capabilities it exercises:

- Keyword research with search volumes
- Builds Google campaigns, ad groups, ads and keywords
- Every change staged as an approval card

## Fix Merchant Center and run PMax

Task slug: `google-shopping-pmax` ([see it on the Marketing Arena page](https://www.sprites.ai/marketing-arena#google-shopping-pmax))

Prompt:

```text
Half my products are disapproved. Fix the feed and get Performance Max going.
```

Expected output: Approval card

What a good answer includes. Sprites does this on the task: Sprites ranks the disapproval reasons, fixes the products it can, and builds the Performance Max asset groups around what is approved.

Capabilities it exercises:

- Merchant Center health, product fixes and Performance Max asset groups
- Every change staged as an approval card

## Move budget to what hits target

Task slug: `google-budget-shift` ([see it on the Marketing Arena page](https://www.sprites.ai/marketing-arena#google-budget-shift))

Prompt:

```text
Move budget to the campaigns hitting our $40 CPA.
```

Expected output: Approval card

What a good answer includes. Sprites does this on the task: Sprites ranks every campaign against your target and stages the budget shifts from the laggards to the winners.

Capabilities it exercises:

- Reads Google Ads performance and search terms
- Budgets, pauses and re-enables on every ad platform
- Every change staged as an approval card

## Audit conversion tracking

Task slug: `google-conversions` ([see it on the Marketing Arena page](https://www.sprites.ai/marketing-arena#google-conversions))

Prompt:

```text
Are our Google Ads conversions set up right? The numbers don’t match GA4.
```

Expected output: Approval card

What a good answer includes. Sprites does this on the task: Sprites reads the conversion actions next to GA4, finds where they disagree, and stages the conversion action changes.

Capabilities it exercises:

- Google Ads conversion actions
- Reads Google Analytics 4
- Every change staged as an approval card
