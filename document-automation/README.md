# Document Automation

## Objective

Generate editable Word documents using record data, system fields, user answers, and reusable snippets so you can reuse standard wording and layout across matters.

[Watch the Document Automation playlist](https://www.youtube.com/playlist?list=PLtvryzZanUaTfp_oeW-s0XOtQcoN3vDjh).

## Concepts

The template holds the shared wording and layout. Fields, questions, and snippets supply the parts that change, so the same template can be reused across records.

### Templates and fields

A template has a name, a Word file, an Odoo model, categories, and an owner. The model determines which records supply data. Use the **Case** model for matter-specific documents, or select a different model when another record should supply the data.

Use **Open Template** to edit the file in Word. The [Word add-in](../legal-drafting/README.md#word-add-in) can insert placeholders and save changes to Innoverius. Use the template’s **Fields** smart button to find a field’s **Label** and technical **Full Name**. If the field links to a **Related Model**, open it to find fields on that record.

### Questions

A question collects input at generation time, such as a date or signatory. Give it a name and a response type, then associate it with the template. For a conditional question, specify the preceding question and the answer that makes it appear. Answers are available as fields during generation.

### Snippets

A snippet is a reusable Word fragment, such as a clause or signature block. Store it with a name, file, categories, and owner. Reference the snippet from each template that needs it so you can maintain the content in one place.

### Generate a document

1. Check that the template uses the applicable record model so its fields can read the data you need.
2. From an Odoo record, choose **Action → Generate Document** and select the template whose wording and layout you want. If you start from a template in Word, use **Generate Document** and select the record that should supply the data.
3. Answer the template’s questions to supply information the record and system cannot provide. Open the generated Word file and check that populated fields, optional sections, and formatting match the intended document before finalising it.

## Setup

Choose the record model so the template can access the right fields. Prepare a Word template for each type of document so each output uses the intended wording and layout.

1. [Transform a Word template](template-transformation.md) shows how to analyse an existing document and prepare it for automation.
2. [Template Cookbook](template-cookbook.md) explains the building blocks and gives examples for common questions and snippets.
3. [Template Syntax](template-syntax.md) documents expressions, control flow, and Word-specific tags.
