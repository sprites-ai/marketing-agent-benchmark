# Meta ads: 5 marketing agent tasks

Facebook and Instagram, read and run through the official Meta API.

Give each prompt to the agent you are testing, word for word. Then compare what comes back with the expected output and the notes under it. Back to the [full benchmark](../README.md).

## Find the wasted Meta spend

Task slug: `meta-audit` ([see it on the Marketing Arena page](https://www.sprites.ai/marketing-arena#meta-audit))

Prompt:

```text
Audit my Meta account and tell me where I’m wasting money.
```

Expected output: Approval card

What a good answer includes. Sprites does this on the task: Sprites reads every campaign, ad set and ad, finds the spend that buys nothing, and stages the pauses and budget moves that fix it.

Capabilities it exercises:

- Reads Meta campaigns, ad sets and ads
- Budgets, pauses and re-enables on every ad platform
- Every change staged as an approval card

## Launch a lead-gen campaign

Task slug: `meta-lead-campaign` ([see it on the Marketing Arena page](https://www.sprites.ai/marketing-arena#meta-lead-campaign))

Prompt:

```text
Launch a Meta lead-gen campaign for our spring offer at $50 a day.
```

Expected output: Approval card

What a good answer includes. Sprites does this on the task: Sprites builds the campaign, ad set, ads and instant form in one pass, with creative in your brand, and holds it all for your yes.

Capabilities it exercises:

- Builds Meta campaigns, ad sets and ads
- Meta instant lead forms
- Image ads from the brand kit, sized per placement
- Every change staged as an approval card

## Test a lookalike audience

Task slug: `meta-lookalike` ([see it on the Marketing Arena page](https://www.sprites.ai/marketing-arena#meta-lookalike))

Prompt:

```text
Build a lookalike from our customer list and test it against our best ad set.
```

Expected output: Approval card

What a good answer includes. Sprites does this on the task: Sprites turns the list into a custom audience, builds the lookalike from it and sets up the test ad set beside your winner.

Capabilities it exercises:

- Custom and lookalike audiences on Meta
- Builds Meta campaigns, ad sets and ads
- Every change staged as an approval card

## Refresh fatigued creative

Task slug: `meta-creative-refresh` ([see it on the Marketing Arena page](https://www.sprites.ai/marketing-arena#meta-creative-refresh))

Prompt:

```text
My Meta ads are getting tired. Refresh the creative.
```

Expected output: Ad creative set

What a good answer includes. Sprites does this on the task: Sprites spots the ads that are wearing out, makes new versions in your brand kit and swaps them in without losing what worked.

Capabilities it exercises:

- Reads Meta campaigns, ad sets and ads
- Image ads from the brand kit, sized per placement
- Builds Meta campaigns, ad sets and ads
- Every change staged as an approval card

## Check the pixel and CAPI

Task slug: `meta-pixel-health` ([see it on the Marketing Arena page](https://www.sprites.ai/marketing-arena#meta-pixel-health))

Prompt:

```text
Is my Meta pixel actually tracking purchases?
```

Expected output: Answer with the numbers

What a good answer includes. Sprites does this on the task: Sprites checks the pixel and Conversions API event by event, including deduplication and match quality, and tells you exactly what to fix.

Capabilities it exercises:

- Meta pixel and Conversions API health
