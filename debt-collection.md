# Debt Collection

## Objective

Track amounts owed, payments, and the remaining balance on a recovery matter.

[Watch the Debt Collection playlist](https://www.youtube.com/playlist?list=PLtvryzZanUaRMXJGuAMQJFXpxfJzgs2jb).

## Concepts

A collection can be linked to a legal case. It tracks principal, interest, and costs separately so you can calculate interest and see how payments affect the remaining balance.

### Collections and debts

On a collection, enter a **Name**, linked **Case**, **Deadline**, and **Categories**. The deadline records the agreed repayment date and can determine how far interest is calculated. Choose an **Allocation Method** for automatic payment allocation, or leave it blank for manual allocation. Configure these methods and collection categories in the app’s **Configuration** menu.

Link each debt to the collection and attach the supporting **Document**. Use **Categories** for labels such as Invoice, Penalty Clause, or Damage Clause.

| Debt type | Fields to configure |
| --- | --- |
| Principal | Original **Amount**, applicable **Interest** rate, and **Due Date** from which interest accrues. |
| Cost | **Method**, with a **Fixed Cost** or **Percentage** of the total principal. |

### Payments and plans

Record the payment **Amount**, **Payer**, **Date**, and linked **Case**. Allocate it manually or use the collection’s allocation method.

1. Create a payment plan on the collection. Enter its name and check **Total Debt**, which defaults to the current outstanding balance.
2. For fixed monthly instalments, enter the **Amount** and **Start Date**. For a fixed term, enter the **Start Date** and **End Date**.
3. Click **Plan** to simulate the schedule. Review the calculated instalments and adjust the amounts or dates if the agreement requires it.
4. Click **Activate** to put the plan into effect. Only one plan can be active per collection.

Payment allocation still follows the collection’s allocation method while a plan is active. Check the agreement before treating the outstanding balance and accrued interest as immediately due after a plan fails.

## Setup

Configure the rates used to calculate interest and prepare the templates your firm uses to communicate with debtors and clients.

### Configure interest rates

1. Go to **Debt Collection → Configuration → Interest Rates**.
2. For a fixed rate, add one validity entry with the percentage and leave the start and end dates blank.
3. For a variable rate, add an entry for each rate and validity period. A blank start date leaves the entry open at the beginning. A blank end date leaves it open indefinitely.
4. Verify the calculation on a test debt, including across a rate change if applicable.

### Build smart templates

1. In **Document Automation → Templates**, duplicate the examples you need.

   | Template | Use |
   | --- | --- |
   | Example Demand for Payment | Demand letter following a judgment |
   | Example Payment Plan Agreement | Agreement for repayment in instalments |
   | Example Collection Report | Client-facing recovery status report |

2. Adapt the copies to the firm’s requirements. See [Document Automation](document-automation/README.md).
3. Generate a test document and verify its balances, dates, and case details.
