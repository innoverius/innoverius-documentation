# Transform a Word template

Convert an existing Word agreement, pleading, letter, or payment plan into a reusable Innoverius template. Decide where each changing value comes from before editing the document so you can preserve its fixed wording and reuse data already in Innoverius.

## Prerequisites

- An existing Word document whose wording and structure you already trust.

## Steps

### Analyse the document

1. Mark the text that stays fixed, the facts that change, the sections that repeat, and the wording that depends on a choice.
2. Assign each dynamic part to one of these sources.

   | Source | Use it for | Examples |
   | --- | --- | --- |
   | Case data | Facts already recorded on the case or a related record | References, parties, debts, payments, documents, responsible users |
   | System data | Values supplied automatically | Current date and time, active user, company |
   | Questions | Information the author must supply or confirm | Effective date, signatories, recipients, optional clauses |
   | Snippets | Content maintained in one place and reused across templates | Letterheads, party identification, signature blocks, collection overviews |
   | Logic | Content that appears conditionally or repeats | Optional wording, lists of parties or payments, numbered sections |

If you use AI to assist with the review, ask it to identify candidate fields, questions, snippets, and logic. Review its suggestions against the source document.

### Convert the Word template

1. Preserve fixed legal wording. Replace matter-specific text with fields from the selected record, such as `{{ name }}` for the case name or `{{ reference_number }}` for its reference.
2. Replace values supplied by the system with system fields. For example, replace a fixed agreement date with `This agreement is entered into on {{ system_today }}.` when the agreement should use the generation date.
3. Add questions for values the record and system cannot supply. A yes/no question can control an optional clause.

   ```jinja
   {% if question_confidentiality %}
   The parties agree to keep the terms of this agreement confidential.
   {% endif %}
   ```

4. Extract shared content into snippets. For example, insert a shared signature block with `{{p snippet_signature_block}}`.
5. Add loops or other logic where needed. Keep the logic straightforward and use [Template Syntax](template-syntax.md) to check tags. The [Template Cookbook](template-cookbook.md) has examples for each building block.

   ```jinja
   {% for debt in collection.debt_ids %}
   {{ debt.name }}
   {% endfor %}
   ```

### Generate and review

1. Generate a Word document from a representative record.
2. Check that optional clauses appear for the intended answers, repeated sections include the expected entries, and the wording and formatting match the source template. Refine the template or shared snippet where necessary.
3. Review each generated document before final use.
