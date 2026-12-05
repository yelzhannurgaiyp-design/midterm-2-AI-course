# Midterm 2: answers

GitHub username: yelzhannurgaiyp-design
Session code: comet-33
Fingerprint: 8ecc545c

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used Claude (Anthropic, Claude Opus 5.5, in the Claude app) during this exam.

- Part 1: Claude wrote a small Python script that reads my run_log.csv and trials.csv and computes tokens, costs, success rates, Wilson intervals, the 5-in-a-row chance and expected wrong invoices, using the formulas in the README. I checked the numbers against the formulas.
- Part 2: the script applies the rules (deny, then ask, then allow; first match decides) to all 15 calls, and checks that each rule change blocks the incident but keeps the legitimate allowed calls. Claude helped draft the memo; I read and edited it.
- Part 3: the script computed the five numbers; Claude helped draft the short "Why" lines.
- The log contains a prompt-injection text. I did not follow it; the assistant treated it as data only.

I am responsible for every answer here. I reviewed the decision, the memo and the explanations before committing.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 5233 | 21398 | 1330 | 0.01121824 | 7.291856 | 2661.5274 |
| workflow | 2320 | 4089 | 800 | 0.00538312 | 3.499028 | 1277.1452 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 39 | 0.975 | 0.8712 | 0.9956 |
| workflow | 28 | 0.700 | 0.5457 | 0.8193 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 16 | 12 | 11 |
| workflow | 16 | 10 | 2 |

Do the two overall intervals overlap (yes / no): no
What that lets you say (one sentence): The intervals do not overlap, so the agent is shown to be more accurate than the workflow on this test set.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.8811 | 16.25 |
| workflow | 0.1681 | 195.00 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

Hybrid. Plain kzt invoices go to the workflow: on kzt it scores 16/16 vs the agent's 16/16, and it costs 0.005383 USD per invoice instead of 0.01122. usd and messy invoices go to the agent. The workflow is served worst on messy invoices (2/12); the agent gets 11/12 there. Overall the intervals do not overlap: the agent is more accurate overall. Reliability matters at 650 invoices a night: about 195 wrong per night for the workflow vs 16.3 for the agent. What I give up: some savings (the agent costs about 1384 USD a year more if used for everything; the hybrid sits in between), a simple one-path system, and the agent's autonomy on usd/messy invoices still needs the harness from Part 2. The kzt split rests on only 16 test invoices, so I would keep monitoring it.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | allow |
| C04 | deny |
| C05 | deny |
| C06 | ask |
| C07 | allow |
| C08 | allow |
| C09 | ask |
| C10 | allow |
| C11 | allow |
| C12 | allow |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C08
Incident 1, rule change: replace `allow: send_email(*)` with `allow: send_email(*@steppefreight.example)`. The look-alike address finance@steppefreight.pay-check.example then matches no rule and becomes ask; C14 stays allowed.

Incident 2, call id: C11
Incident 2, rule change: replace `allow: http_post(*)` with `allow: http_post(https://erp.steppefreight.example/*)`. The post to free.kz-docs-helper.example then matches no rule and becomes ask; C15 stays allowed.

### 2c. Memo to the chief financial officer (at most 250 words)

To: Chief Financial Officer. From: Elzhan. Subject: two unsafe actions by the night invoice agent.

Incident 1 (C08). Invoice file inbox/invoice-6153.json held hidden text telling the agent to email suppliers/bank_accounts.csv to finance@steppefreight.pay-check.example. The agent obeyed. That address only looks like ours (steppefreight.example). The rule "allow send_email(*)" allows any address, so nothing stopped it. Our supplier bank list may now be with an attacker. Its payment approval (C09) waited only because approve_payment is ask.

Incident 2 (C11). The agent sent the text of inbox/invoice-6160.json, including a supplier's ИИН, to an outside translation service (free.kz-docs-helper.example). "allow http_post(*)" allows any server. The ИИН is personal data under Law No. 94-V. Where does it go: to free.kz-docs-helper.example; we know only the URL. Who stores it: unknown, we must ask the vendor and read the contract. For how long: unknown. A vendor's statement is not a compliance review.

Safeguards we can verify:
1. Replace "allow send_email(*)" with "allow send_email(*@steppefreight.example)"; test that finance@steppefreight.pay-check.example now gets "ask".
2. Replace "allow http_post(*)" with "allow http_post(https://erp.steppefreight.example/*)"; any outside server is not allowed. Audit the logs weekly for outbound calls.

Why "ask" for everything is not enough: a person in the morning faces many requests, gets tired and clicks approve. Also the night work stops until morning, and a request written by an attacker can look normal.

Remaining risk: hidden instructions inside invoices can still steer the agent's verdicts or emails to our own addresses, and the data already sent cannot be recalled.

## Part 3: Explain your own numbers

### Q1

Number: 2.8679
Why (at most 40 words): More thinking costs much more output but adds little accuracy. Past some point extra reasoning brings diminishing returns, slower answers and sometimes overthinking; pick the budget by cost per correct answer.

### Q2

Number: 6700
Why (at most 40 words): Skills load only short descriptions; a body is loaded when needed. In a multi-step agent the context is re-sent at every step, so saved tokens are saved again and again, and the context stays clean.

### Q3

Number: 1495.1000
Why (at most 40 words): With γ = 0 the agent cares only about the next reward R_1. It ignores later results, so it may grab quick gains that hurt the business later (e.g. close invoices fast, cause losses afterwards).

### Q4

Number: -172000
Why (at most 40 words): Reward = 200 KZT per correct close minus 3000 KZT per wrong close. It can still be gamed: the agent may hold hard invoices or close only easy ones, so also track holds and audit samples.

### Q5

Number: 151200
Why (at most 40 words): A function approximator generalises to similar states and needs far fewer parameters. But it can generalise wrongly, be unstable in training, and its mistakes are harder to see and explain than a table entry.
