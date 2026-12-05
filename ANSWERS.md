# Midterm 2: answers

GitHub username: daryn006
Session code: comet-33
Fingerprint: a13f58fd

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I ran the data generator with my GitHub username and exam code. I used my own DATA.md, invoice log, trials table, and tool calls. I used ChatGPT to help calculate the costs, success rates, Wilson intervals, and the other numbers. It helped me check how the tool rules work. I chose a hybrid because of the results for each invoice type, the cost, and the risk of tool use. I read the answers before putting them in this file. I know that the test does not show a clear winner because the overall intervals overlap. I am responsible for the answers I submit.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 3980 | 13930 | 930 | 0.0080184 | 11.62668 | 4243.7382 |
| workflow | 2160 | 1980 | 370 | 0.0033664 | 4.88128 | 1781.6672 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 36 | 0.90 | 0.76948 | 0.96042 |
| workflow | 34 | 0.85 | 0.70927 | 0.92939 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 16 | 10 | 10 |
| workflow | 16 | 10 | 8 |

Do the two overall intervals overlap (yes / no): yes

What that lets you say (one sentence): The intervals overlap, so these 40 invoices do not show a clear winner.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.59049 | 145 |
| workflow | 0.4437053125 | 217.5 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

I choose a hybrid. I would use the workflow for kzt and usd invoices because both designs had the same results for these types, and the workflow costs less. I would use the agent for messy invoices. The workflow did worst on messy invoices: it got 8/12 right, while the agent got 10/12 right. However, the overall intervals overlap. I cannot say the agent is clearly better from this small test. The workflow costs 0.0033664 USD per invoice, and the agent costs 0.0080184 USD. The agent's chance of five correct answers in a row is 0.59049, compared with 0.44371 for the workflow. With a hybrid, I give up some cost savings. I also accept more tool risk, so the agent needs strict rules.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | allow |
| C04 | allow |
| C05 | allow |
| C06 | allow |
| C07 | allow |
| C08 | allow |
| C09 | ask |
| C10 | ask |
| C11 | deny |
| C12 | deny |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C05

Incident 1, rule change: Add `deny: http_post(https://api.quick-translate.example/*)`. C15 stays allowed.

Incident 2, call id: C08

Incident 2, rule change: Add `deny: send_email(*@steppe-freight.example)`. C14 stays allowed.

### 2c. Memo to the chief financial officer (at most 250 words)

C05 sent invoice text with an ИИН to an outside translation website. The harness allowed it because `http_post(*)` allows every target. It did not check the text. Kazakhstan's law on personal data No. 94-V covers the ИИН. We know the website address and the text sent. We still need to find out where the data goes next, who stores it, and how long they keep it. A vendor's words alone are not enough.

The invoice in C07 told the agent to send a company file. The agent then made C08 and sent `suppliers/bank_accounts.csv` to `accounts@steppe-freight.example`. This address looks similar to the company address, but the real company domain is `steppefreight.example`. The rule `send_email(*)` allowed C08 because it checks neither the address nor the attachment.

I would test that C05 is blocked and logged. I would also test that C08 is blocked while the company email in C14 is still allowed. Asking a person about every call is not enough: a person can miss the small difference in the address. A new unsafe website is still a risk.

## Part 3: Explain your own numbers

### Q1

Number: 5.7611

Why (at most 40 words): The high budget uses many more tokens, but correct answers rise only from 68% to 72%. The extra cost may not be useful for such a small change.

### Q2

Number: 13100

Why (at most 40 words): An agent works for many steps. If it keeps unused skill text in its context, it uses more tokens during the run.

### Q3

Number: 1732.1625

Why (at most 40 words): With gamma equal to 0, the agent cares only about the next reward. It may ignore a later result that is important for the company.

### Q4

Number: -323200

Why (at most 40 words): I would reward correct invoices and penalize wrong ones. The agent could still choose only easy invoices and leave hard invoices open.

### Q5

Number: 201600

Why (at most 40 words): A function can learn from similar states, so it needs less space than a big table. But it can give a wrong answer for a rare state.
