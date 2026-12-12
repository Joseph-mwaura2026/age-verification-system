# Age Verification System

A fast, privacy-first tool that tells a cashier at once whether a customer is old enough to buy **tobacco and vapes (21+)** or **energy drinks (18+)**.

!\[Result screen](images/01-eligible.png)

> \*\*Note:\*\* This repository documents the design of a tool I built for a retail chain. Source code is not published. All screenshots use made-up sample IDs and birth dates.

\---

## The problem

Store policy requires cashiers to ask for the customer's Civil ID before selling age-restricted products. In a busy store, working out the age by hand is slow and easy to get wrong, and mistakes mean legal and compliance risk.

## The solution

One screen, one entry:

1. The associate types the **Civil ID number** or the **birth date** (DDMMYYYY) and presses **Enter**.
2. The screen shows immediately whether the customer is eligible for **tobacco / vapes (21+)**, **energy drinks (18+)**, or both.
3. **Clear** wipes the screen ready for the next customer.

No product needs to be selected. One entry answers both questions.

## Design decisions

|Decision|Why|
|-|-|
|**Age calculated in the browser**|The Civil ID and birth date are never sent to a server, so there is nothing to leak or store|
|**No data stored**|No database, no logs of customer details|
|**One input, one result**|Fast enough for a busy checkout queue|
|**Check and Clear buttons**|Clear removes personal details from the screen after every customer|
|**On-screen reminder**|Prompts staff to confirm the card photo, expiry date and birth date, so the tool supports the policy and doesn't replace it|

## Screenshots

|Eligible for both|Under 21, over 18|
|-|-|
|!\[Both](images/01-eligible.png)|!\[Energy only](images/02-energy-only.png)|

|Not eligible|After Clear|
|-|-|
|!\[Not eligible](images/03-not-eligible.png)|!\[Cleared](images/04-cleared.png)|

## How it works

```
Cashier enters ID or birth date
        |
Browser reads the birth date
        |
Age = today - birth date (calculated locally)
        |
Age >= 21 -> tobacco/vapes OK
Age >= 18 -> energy drinks OK
        |
Result shown, nothing sent or saved
```

## Rollout plan

* Host centrally on the company server so every store opens the same version
* Share through a desktop shortcut or intranet link
* Roll out across all stores (169 in the chain) after management approval

## Status

Built and ready to present to management. `\[update when approved or piloted]`

## Skills demonstrated

Turning a real business policy into software · Privacy-by-design · UX for high-pressure environments · Python · Browser-side JavaScript · Rollout planning · Stakeholder presentation

## Author

**Joseph Mwaura**
Store Supervisor transitioning into IT and cybersecurity
GitHub: [Joseph-mwaura2026](https://github.com/Joseph-mwaura2026)

