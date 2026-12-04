# Task 1
https://docs.google.com/spreadsheets/d/12t-Lp0H5jW8npymM9VtJN4Ht3JK3SVx35C1ovu8XLDA/edit?usp=sharing

# Task 2 - JTBDS
## Customer
### Quote:
"Customers would pay more readily if they understood exactly what they owe and could see options."
### JTBD 1
When I find out I have an overdue balance,
I want to see exactly what I owe and what my options are, and act on them without having to phone,
so I can sort it out at a time that suits me and feel in control of the outcome.

## Collections representative:
### Quote:
I cannot tell which customers have already been contacted this month without manually checking three different sheets."
### JTBD 2
When I open an account to work on,
I want to see in one place every contact, outcome and status, from every system,
so I can spend my time on the conversation instead of checking whether someone else already did the work.

## Collections representative
### Quote:
"We lose at least 20% of follow-ups because they fall between shifts and no one owns the handoff."
### JTBD 3
When a customer promises to pay or asks for a callback,
I want the date recorded and the follow-up raised automatically, even across shifts,
so I can keep my commitments without relying on memory, and nothing slips through.

## Operations manager
### Quote:
"Straightforward cases get delayed because they are queued behind complex ones with no priority logic."
### JTBD 4
When new or changed delinquent accounts enter the queue,
I want them sorted automatically by straightforwardness or complexity and urgerncy
so I can keep simple cases moving fast and point my people's judgement at the accounts that need it.

## Finance partner
### Quote:
"The finance team will ask for proof that this is not just shifting cost from operations to lost recovery."
### JTBD 5
When I am asked to back Smart-Recovery investment,
I want hard savings shown apart from revenue uplift and every assumption visible,
so I can defend the numbers under challenge and forecast recoveries with confidence.

## Compliance
### Quote
"The audit trail is scattered across email, spreadsheets, and the legacy database, making compliance reviews a nightmare."
### JTBD 6
When a case is reviewed, complained about or audited,
I want to see a complete, time-stamped trail of every contact, decision and status change in one place,
so I can prove the bank treated the customer fairly and approve automation without taking on new risk.
# Task 3
## All jobs ranking
https://docs.google.com/spreadsheets/d/1AsQyYtHenih04r8_bCzwqYVdxnvifIeQphsoCrGDVtE/edit?usp=sharing


## Top 3 unmet jobs


### 1. JTBD 4

- Why it matters now: Over 100,000 accounts go through one mixed queue with no rules to tell simple cases from complex ones. Straightforward cases, which finance estimates at 38% of volume (FA-03), wait days behind complex ones. Until cases can be sorted, nobody can say which customers the portal is for, and the savings in the ROI model cannot be counted.

#### Evidence

- SN-003: "Simple cases that could be resolved in minutes take days because they get stuck in the wrong queue."
- SN-039: "We do not have a way to identify which cases are straightforward versus which require specialist handling."
- SN-077, SN-078: contact order is random or reactive.
- SN-021, SN-023: the volume cannot be handled manually.


#### Influence on Phase 1 scope

- Phase 1 needs written, agreed eligibility rules for "straightforward" cases, signed off by operations and compliance, before any portal journey is built.
- The portal should open only to the eligible segment at launch. Every other case stays in the rep-led queue.
- FA-03 (38%) must be checked against real case data. It drives every saving in the ROI model.

### JTBD 2

#### Why it matters now
Reps check three or more sheets before every contact and key each status twice. This is the "duplicate effort" Amina needs to evidence, and it is the clearest hard saving finance will accept. If the portal adds another place where activity is recorded, it makes this worse.

#### Evidence

- SN-063: "I cannot tell which customers have already been contacted this month without manually checking three different sheets."
- SN-011: database and email tracker do not sync, so customers already promised a callback are contacted again.
- SN-038: "The biggest win will be when representatives stop checking whether work was already done."
- SN-094, SN-087: more time spent reading notes and hunting for information than calling.
- SN-015, SN-111: statuses disagree between systems, and every update is re-typed


#### Influence on Phase 1 scope

- A single account timeline and status record is a Phase 1 foundation, not a later add-on. Every portal action must write to the same record the representatives use. The saving is measured as handling time per straightforward case: 18 minutes today, 10 minutes target (FA-04, FA-05).

### JTBD 3

#### Why it matters now
This is where missed follow-ups, the main failure in the brief, come from. Promises have no recorded date, callbacks are not enforced, ownership is lost at shift change, and a part payment wipes the case history. It is also one of the few jobs with a direct revenue link in the finance file (FA-08).

#### Evidence

- SN-007: "We have cases sitting in 'awaiting callback' status for months because the promised date was never recorded."
- SN-053, SN-118: callback dates are never enforced
- SN-040: "We lose at least 20% of follow-ups because they fall between shifts and no one owns the handoff."(FA-06 says 14%)
- SN-112, SN-126: payment promises treated the same as payment confirmations.
- SN-044: "If a customer pays even a small amount, the whole case gets reclassified and we lose months of history."


#### Influence on Phase 1 scope

- Online promise-to-pay capture is a strong Phase 1 portal journey: it is simple, rules-based and linked to FA-08. Behind it, Phase 1 needs structured promise and callback records with a due date and an owner, automatic follow-up tasks, and reassignment at shift change. Separate states are needed for promised, part paid, paid, contact attempted and contact made.
