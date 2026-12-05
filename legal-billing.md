# Legal Billing

## Objective

Link client engagements to cases so you can invoice services, time, and costs under the agreed terms and trace each charge back to the work.

[Watch the Legal Billing playlist](https://www.youtube.com/playlist?list=PLtvryzZanUaRqpr22tO_-mKNiF0b7LKdK).

## Concepts

The sales order connects the terms agreed with the client to the work recorded on each case. This lets several matters share one engagement while keeping their time and costs traceable.

### Products

A product is something you can quote and invoice. Use **Service** for legal work and **Goods** for physical items. For services, **Create on Order** determines how delivered quantities are tracked.

| Create on Order | Delivered quantity | Example |
| --- | --- | --- |
| None | Entered manually | Fixed-fee work |
| Timesheets | Billable time recorded | Hourly advice |
| Costsheets | Billable cost or expense units | Travel or document preparation |
| Surcharge | Calculated as a percentage of another service or product | Administrative charge |

Set the invoicing policy to **Ordered Quantities** to invoice the agreed quantity, as for retainers or prepaid services. Use **Delivered Quantities** to invoice based on work or costs recorded.

### Engagements and invoices

1. Create a quotation from a template to start with the firm's standard services. Use the quotation builder to include the firm's information and terms for the client to review.
2. Send the quotation by email so the client can review and sign it online. Approval converts the quotation to a sales order.
3. Click **Create Case** from the sales order to open a matter with the client details and agreed rates, or click **Create Order** from a case to create a quotation or select an existing order. You can link several matters to one order when they share the same commercial terms.
4. On the sales order, click **Create Invoice** and specify the billable period if needed. Review the invoice for uninvoiced services and expenses included in the selected period.

The sales order controls which columns appear in the timesheet and costsheet reports that can accompany invoices.

| Report | Grouping | Available columns |
| --- | --- | --- |
| Timesheets | Case, optionally employee | Date, employee, description, total time, billable time, non-billable time, rate |
| Costsheets | Case and employee | Date, employee, description, total quantity, billable quantity, non-billable quantity, unit price |

### Performance events and rules

A performance event records the event type, user, case, description, and timestamp. **Not Tracked**, **Tracked**, and **Auto-Tracked** indicate whether it produced billing entries and how they were created.

A performance rule specifies a name, event type, target (timesheet, costsheet, or both), amount, and description for the generated entry. Use rules to record recurring work such as sending an email, generating a document, or creating a meeting. Review and adjust generated entries as needed.

### Timesheets and costsheets

Create an entry in the **Timesheets** or **Costsheets** app, from the corresponding smart button on a case, or from a performance event. Rules can also create entries automatically.

- A timesheet records the description, total time, billable time, sales order line, case, employee, and date. The billable time increases the delivered quantity on the order line. Rates can be set per employee, per role, or per matter and adjusted on individual cases.
- A costsheet records the description, total quantity, billable quantity, sales order line, case, employee, and date. The billable quantity increases the delivered quantity on the order line. Automatic costsheets require a service product linked to the event type so Innoverius can find the order line.

## Setup

[Configure billing](#configure-billing) to define what you sell, how recorded work is priced, and which events create billing entries for a linked [case](case-management.md).

### Configure billing

1. In **Sales → Products**, create your services and set **Create on Order** to control how delivered quantities are tracked. Set **Invoicing Policy** to determine whether you invoice ordered or delivered quantities. Examples include hourly legal advice, paralegal support, document preparation, exhibit bundles, and per-unit travel expenses.
2. In **Sales → Sales Orders → Quotation Templates**, create a template listing the services and linking to your terms so new quotations start with the same information. You can attach the terms as a PDF through the quotation builder so the client receives them with the quotation.
3. In **Configuration → Employee Rates**, map services to the employees who deliver them so recorded time can be matched to the appropriate sales order line. An employee-specific mapping takes precedence over a default mapping without an employee. When there is no applicable mapping, select the sales order line manually. You can override the assignment on a case.
4. In **Configuration → Service Event Types**, map cost products to events so automatic costsheets can find the appropriate sales order line. For example, link exhibit-bundle preparation to **Case Bundle Generated** and legal-document preparation to **Document Generated**.
5. In **Performances → Rules**, create a rule for each event type to record recurring work automatically. Set the target to timesheets, costsheets, or both, and specify the amount and description for the generated entry.
6. On a test case with a linked sales order, trigger a configured event to verify that it creates the expected entry on the correct sales order line. Check that the delivered quantity and resulting draft invoice reflect the entry.
