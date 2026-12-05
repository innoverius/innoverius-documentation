# Template Cookbook

Choose a building block based on where the content comes from and how it should change. Use record or system fields for data already available, questions for author input, snippets for shared Word content, and logic to control what appears. See [Transform a Word template](template-transformation.md) for the conversion procedure and [Template Syntax](template-syntax.md) for the expression reference.

## Static text

Type headings, standard clauses, and other fixed wording directly into Word. For example, `PAYMENT PLAN AGREEMENT` appears in every generated copy.

## Case data

Use fields from the template’s active record and its relations to insert data already held in Innoverius. Use the template’s **Fields** smart button to find the available paths.

| Value | Expression |
| --- | --- |
| Record name | `{{ name }}` |
| Case reference | `{{ reference_number }}` |
| Name from a related contact | `{{ partner_id.name }}` |

## System data

System fields supply values such as the current date and active company at generation time, so the template can fill them in automatically. Their names use the `system_` prefix.

| Value | Example |
| --- | --- |
| Current date, formatted for the selected language | `{{ system_today }}` |
| Current date and time | `{{ system_now }}` |
| Active user | `{{ system_user.name }}`, `{{ system_user.email }}` |
| Active company | `{{ system_company.name }}`, `{{ system_company.street }}`, `{{ system_company.trust_journal_id.display_name }}` |

## User input

Add questions to collect information missing from the record or system fields. Innoverius gives template question placeholders the `question_` prefix. For instance, a placeholder for a question called `subject` can be used as `{{ question_subject }}`.

| Question type | Example |
| --- | --- |
| Text | `{{ question_subject }}` |
| Yes/No | Use `question_exclusivity` in an `if` block for an optional clause. |
| Choice | `{{ question_language }}` |
| Date | `{{ question_start_date }}` |
| Event | `{{ question_event.name }}` |
| Signature | `{{ question_signature }}` |
| Party | `{{ question_party.partner_id.name }}` |
| Contact | `{{ question_contact.name }}` |
| Document | `{{ question_document.name }}` |
| User | `{{ question_signatory.name }}` |
| Collection | `{{ question_collection.total_balance }}` |

For multi-selection questions, loop over the selected records.

| Question type | Loop variable and example value |
| --- | --- |
| Parties | `party in question_parties`, `{{ party.partner_id.name }}` |
| Contacts | `contact in question_contacts`, `{{ contact.name }}` |
| Documents | `document in question_documents`, `{{ document.name }}` |
| Users | `user in question_users`, `{{ user.name }}` |
| Collections | `collection in question_collections`, `{{ collection.total_balance }}` |

Use structured questions where possible so answers come in the format the template expects. Ask only for information the document needs to keep generation quick.

## Snippets

Store frequently reused content such as headers, party details, signature blocks, and clauses as snippets. Add the snippet to the template and insert its `snippet_` placeholder on its own paragraph.

```jinja
{{p snippet_letter_header}}
{{p snippet_parties_a_identification}}
```

A snippet can use the same case data, system fields, question answers, and logic as the parent template.

## Logic

Use conditions for optional clauses, loops for lists, and variables for values used within the template.

```jinja
{% if question_exclusivity %}
This clause is included.
{% endif %}

{% for party in question_parties %}
{{ party.partner_id.name }}
{% endfor %}

{% set index = 1 %}
```

## Example templates and snippets

Review the examples available in Document Automation. Example templates include **Agreement**, **Letter**, **Pleadings**, **Demand for Payment**, **Collection Status Report**, and **Payment Plan Agreement**. Example snippets include **Firm Header**, **Letter Header**, **Parties A Identification**, **Parties B Identification**, **Parties A Signature**, **Parties B Signature**, **Collection Overview**, **Debts Overview**, **Payments Overview**, and **Amortisations Overview**.
