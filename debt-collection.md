# Debt Collection

## Objective

Track amounts owed, payments, and the remaining balance on a recovery matter so you can explain what is still due and monitor repayment.

[Watch the Debt Collection playlist](https://www.youtube.com/playlist?list=PLtvryzZanUaRMXJGuAMQJFXpxfJzgs2jb).

## Concepts

A collection can be linked to a legal case. It tracks principal, interest, and costs separately so you can calculate interest and see how payments affect the remaining balance.

### Collections and debts

On a collection, enter a **Name**, linked **Case**, **Deadline**, and **Categories**. The deadline records the agreed repayment date and can determine how far interest is calculated. Choose an **Allocation Method** for automatic payment allocation, or leave it blank for manual allocation. Configure these methods and collection categories in the app’s **Configuration** menu.

Link each debt to the collection so it contributes to the balance, and attach the supporting **Document** so users can trace the amount to its source. Use **Categories** for labels such as Invoice, Penalty Clause, or Damage Clause.

| Debt type | Fields to configure |
| --- | --- |
| Principal | Original **Amount**, applicable **Interest** rate, and **Due Date** from which interest accrues. |
| Cost | **Method**, with a **Fixed Cost** or **Percentage** of the total principal. |

### Payments and plans

Record the payment **Amount**, **Payer**, **Date**, and linked **Case**. Allocate it manually or use the collection’s allocation method.

1. Create a payment plan on the collection and name it. Check **Total Debt**, which defaults to the current outstanding balance, to confirm the amount the plan should cover.
2. Enter **Amount** and **Start Date** if the agreement fixes the monthly instalment. Enter **Start Date** and **End Date** if the agreement fixes the repayment period.
3. Click **Plan** to simulate the schedule. Review the calculated instalments and adjust the amounts or dates if the agreement requires it.
4. Click **Activate** to put the plan into effect. Only one plan can be active per collection.

Payment allocation still follows the collection’s allocation method while a plan is active. Check the agreement before treating the outstanding balance and accrued interest as immediately due after a plan fails.

## Setup

- [Configure interest rates](#configure-interest-rates) so interest calculations use the applicable percentage for each period.
- [Build smart templates](#build-smart-templates) so demands, payment agreements, and client reports can use data from the collection.

### Configure interest rates

1. In **Debt Collection → Configuration → Interest Rates**, open or create the rate you want to use on debts.
2. For a fixed rate, add one validity entry with the percentage and leave the start and end dates blank so the rate applies throughout the calculation period.
3. For a variable rate, add an entry for each rate and validity period so the calculation can apply the correct percentage on either side of a rate change. A blank start date leaves the entry open at the beginning. A blank end date leaves it open indefinitely.
4. Apply the rate to a test debt and compare the calculated interest with the expected amount for its balance and dates. For a variable rate, include a period that spans a rate change.

### Build smart templates

1. In **Document Automation → Templates**, duplicate the examples you need so you can customise the copies for your firm.

   | Template | Use |
   | --- | --- |
   | Example Demand for Payment | Demand letter following a judgment |
   | Example Payment Plan Agreement | Agreement for repayment in instalments |
   | Example Collection Report | Client-facing recovery status report |

2. Adapt the wording and fields in the copies so they reflect the firm's requirements and pull the intended collection data. See [Document Automation](document-automation/README.md).
3. Generate a test document from each template you adapted to verify its balances, dates, and case details.
