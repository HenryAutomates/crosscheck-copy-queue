# Crosscheck copy queue

A single web page for entering a medication and supplement list once, copying each name into UpToDate, Micromedex and NatMed, and recording what each report says side by side.

Open it: https://henryautomates.github.io/drug-supplement-interactions/

This repository also holds the Drugs and Supplements Interactions Checker, which fills a list into each site for you: https://henryautomates.github.io/drug-supplement-interactions/fill/ A name one site does not have is left out there and shown as NOT CHECKED, and the rest of the list still runs.

## How to use it

1. Enter medications and supplements, one per line, then click Start queue.
2. Click Float this panel on top (desktop Chrome or Edge) to keep the queue above the checker.
3. Open a checker and sign in with your own account. Click Copy next, paste, choose the product, and repeat. Run the check.
4. Mark any name the source doesn't have as Not found.
5. Record the ratings, then click Copy summary.

## Limits

- It does not check interactions, and it does not read or control the checker sites.
- Do not enter patient identifiers. The page sends and saves nothing, but copied names can stay in your computer's clipboard history.
- Not clinically validated. Work from the original reports and your own judgment.
- Sign-in links are for University of Washington users.
