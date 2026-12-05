# Transform a Word template

## Objective

Convert an existing Word agreement, pleading, letter, or payment plan into a reusable Innoverius template. Decide where each changing value comes from before editing the document so you can preserve its fixed wording and reuse data already in Innoverius.

## Prerequisites

- An existing Word document with wording and structure you already trust, so you have a baseline for checking the generated output.

## Steps

### Analyse the document

1. Mark the text that stays fixed, the facts that change, the sections that repeat, and the wording that depends on a choice. Use these marks to identify which parts need template expressions.
2. Assign each changing part to the appropriate source or template mechanism so you know how it will be generated.

   | Source | Use it for | Examples |
   | --- | --- | --- |
   | Case data | Facts already recorded on the case or a related record | References, parties, debts, payments, documents, responsible users |
   | System data | Values supplied automatically | Current date and time, active user, company |
   | Questions | Information the author must supply or confirm | Effective date, signatories, recipients, optional clauses |
   | Snippets | Content maintained in one place and reused across templates | Letterheads, party identification, signature blocks, collection overviews |
   | Logic | Content that appears conditionally or repeats | Optional wording, lists of parties or payments, numbered sections |

If you use AI to assist with the review, ask it to identify candidate fields, questions, snippets, and logic. Review its suggestions against the source document.

### Convert the Word template

1. Keep the fixed legal wording and replace matter-specific text with fields from the selected record so each generated document uses the correct case details. For example, use `{{ name }}` for the case name and `{{ reference_number }}` for its reference.
2. Replace values supplied by the system with system fields. For example, replace a fixed agreement date with `This agreement is entered into on {{ system_today }}.` when the agreement should use the generation date.
3. Add questions so the author can supply values that are missing from the record and system fields. Use a yes/no question when the author should decide whether a clause appears.

   ```jinja
   {% if question_confidentiality %}
   The parties agree to keep the terms of this agreement confidential.
   {% endif %}
   ```

4. Extract shared content into snippets so you can update it in one place. For example, insert a shared signature block with `{{p snippet_signature_block}}`.
5. Add loops for repeated content and conditions for optional content so the generated document reflects the record and the author's answers. Use [Template Syntax](template-syntax.md) to check tags and the [Template Cookbook](template-cookbook.md) for examples.

   ```jinja
   {% for debt in collection.debt_ids %}
   {{ debt.name }}
   {% endfor %}
   ```

### Generate and review

1. Generate a Word document from a representative record so you can test the template with realistic data. Use different answers or records as needed to exercise optional clauses and repeated sections.
2. Compare the output with the source document to verify that the fixed wording and formatting are preserved. Check that fields show the expected values, optional clauses follow the answers, and repeated sections include the expected entries. If you change the template or a snippet, generate the document again to verify the change.
3. Review each generated document before final use to confirm its details and clauses fit the matter.
