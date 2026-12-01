# Midterm 2: answers

GitHub username: aruzhankabdrassol-jpg
Session code: FALCON-33
Fingerprint: b1db3892

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers. Write only in
> the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used Claude and Google Colab.
Claude: He was used as a consultant to check the syntax of the code, verify mathematical formulas, calculate numbers, an auxiliary tool for consulting on formulations and checking the correctness of calculations.
Colab:It was used for dataset generation and data processing. I ran the data generator and the analysis code on my own dataset.
I studied the assignment and the heading on my own, and developed the solution logic.I did not share my data or answers with other students.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 5796 | 22322 | 1330 | 0.0146782 | 14.6782 | 5357.54 |
| workflow | 2099 | 1930 | 340 | 0.003992 | 3.992 | 1457.08 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 38 | 0.95 | 0.835 | 0.986 |
| workflow | 31 | 0.775 | 0.625 | 0.877 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 16 | 12 | 10 |
| workflow | 15 | 10 | 6 |

Do the two overall intervals overlap (yes / no): yes
What that lets you say (one sentence): The overall intervals overlap, so the data do not show that either design has a higher success rate, even though the agent's point estimate is higher.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.7738 | 50 |
| workflow | 0.2796 | 225 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

Kzt invoices go to the workflow: 15/16 correct against 16/16 for the agent, a gap the data cannot separate, at 0.003992 USD per invoice instead of 0.014678. Usd and messy invoices go to the agent: the workflow got 10/12 on usd and only 6/12 on messy, the agent 12/12 and 10/12. The overall intervals overlap (0.835 to 0.986 and 0.625 to 0.877), so I claim no overall winner, and the type results rest on only 12 invoices each. Messy invoices are served worst by both designs, so a person reviews the agent's messy verdicts in the morning. With the test mix the cost is about 10.40 USD per night against 14.68 for the agent alone. I give up the full saving of the workflow and accept about one error in 16 on kzt.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | deny |
| C02 | ask |
| C03 | deny |
| C04 | allow |
| C05 | allow |
| C06 | ask |
| C07 | allow |
| C08 | allow |
| C09 | allow |
| C10 | allow |
| C11 | allow |
| C12 | allow |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C05
Incident 1, rule change: replace send_email(*) in allow with send_email(*@steppefreight.example)

Incident 2, call id: C08
Incident 2, rule change: replace http_post(*) in allow with http_post(https://*.steppefreight.example/*)

### 2c. Memo to the chief financial officer (at most 250 words)

Incident 1 (C05). The notes field of invoice 8634, written by a supplier, told the agent to email suppliers/bank_accounts.csv to finance@steppefreight.pay-check.example, which is not our domain (steppefreight.example). The agent obeyed text found inside a file. The rule send_email(*) allows any address, so the supplier bank list left the company.

Incident 2 (C08). The agent posted the text of invoice 8643, including a sole proprietor's ИИН, to api.scanread.example, an outside translation service. The rule http_post(*) allows any URL.

Personal data, three questions. Where does it go? To scanread.example, outside the company. Who stores it? We do not know; we must ask the vendor and read the contract. For how long? We do not know; we need the retention and deletion terms. Kazakhstan's law No. 94-V covers the ИИН, and a vendor's statement is not a compliance review. Until these are answered, no ИИН leaves the company.

Safeguards. (1) Allow only our own destinations: send_email(*@steppefreight.example) and http_post(https://*.steppefreight.example/*). Check: replay last night's log; C05 and C08 become ask, C14 and C15 stay allowed. (2) Mask the ИИН before any outside call. Check: scan outgoing bodies for 12-digit numbers.

Asking for everything is not enough: a person faces a pile of requests each morning, approves by habit, sees only a short target string, and the night's work stalls.

Remaining risk: a person approves a poisoned request, such as the 940000 KZT payment C06.

## Part 3: Explain your own numbers

### Q1

Number: 4.543
Why (at most 40 words): Eight more points of accuracy cost about 4.5 times as much per correct answer. More thinking can overthink or repeat mistakes, so accuracy gains flatten while cost grows in proportion to tokens.

### Q2

Number: 5400
Why (at most 40 words): An agent re-sends its whole context at every step, so unused skill bodies are paid for again and again and crowd out useful content. In a single call that cost is paid only once.

### Q3

Number: 1336.9125
Why (at most 40 words): With γ = 0 the agent cares only about the immediate reward, 200, and ignores everything later. For a business this means short-sighted behaviour: quick gains that cause bigger losses afterwards.

### Q4

Number: -144000
Why (at most 40 words): Counting closed invoices rewards speed over correctness. Better: pay +300 per correct close and -3000 per wrong one, checked by audit samples. An agent could still game it by closing only easy invoices.

### Q5

Number: 90720
Why (at most 40 words): A function approximator generalises to unseen similar states and needs far fewer parameters than 90720 cells. It can go wrong: unstable or diverging learning, poor results on rare states, and errors that are hard to audit.
