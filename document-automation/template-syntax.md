# Template Syntax

Use Jinja expressions to insert values and control which content appears in a generated Word document. Use Word-specific tags when the template needs to insert a formatted snippet or repeat an entire table row.

## Expressions and context

Wrap an expression in `{{ … }}` to insert its result. For example, `{{ name }}` can render as `Collection File 2026/001`. For an optional field, provide a fallback or test whether the variable is defined before using it.

| Source | Examples |
| --- | --- |
| Active record and related records | `{{ name }}`, `{{ reference_number }}`, `{{ partner_id.street }}` |
| System fields | `{{ system_today }}`, `{{ system_company.name }}` |
| Question answers | `{{ question_subject }}`, `{{ question_signatory.name }}` |
| Local variables | `{{ index }}` |
| Snippets | `{{p snippet_letter_header}}` |

Use dots to reach related fields, including across several levels, as in `{{ system_company.trust_journal_id.display_name }}`. String methods include `{{ name.upper() }}`, `{{ name.lower() }}`, and `{{ name.strip() }}`. You can combine field access and a method, as in `{{ partner_id.name.upper() }}`.

## Operators and fallback values

| Purpose | Examples |
| --- | --- |
| Arithmetic | `{{ amount + vat }}`, `{{ total_debts - total_payments }}`, `{{ amount * 1.21 }}`, `{{ total_balance / 12 }}` |
| Grouping | `{{ (amount + vat) * quantity }}` |
| Comparison | `amount == 100`, `amount != 100`, `amount > 100`, `amount >= 100`, `amount < 100`, `amount <= 100` |
| Boolean logic | `party and party.name`, `street or city`, `not loop.last` |
| Fallback when a value evaluates to false | `{{ amount or 0 }}`, `{{ partner.street or '' }}` |

## Local variables and namespaces

Use `set` to assign a value. A namespace lets you update a value inside a loop and use it outside that block.

```jinja
{% set index = 1 %}
{{ index }}
{% set index = index + 1 %}

{% set ns = namespace(index=0) %}
{% for party in parties %}
  {% set ns.index = ns.index + 1 %}
  {{ ns.index }}. {{ party.partner_id.name }}
{% endfor %}
```

## Conditions

Use `if` for optional content, `else` for a fallback branch, and `elif` for additional tests. Conditions can be nested.

```jinja
{% if question_exclusivity %}
This clause is included.
{% endif %}

{% if amount > 10000 %}
Large Claim
{% elif amount > 1000 %}
Medium Claim
{% else %}
Small Claim
{% endif %}
```

## Loops

Use `for` to repeat content. Filter items inline when only part of a collection is relevant, or nest a loop to traverse related records.

```jinja
{% for party in parties %}
{{ party.partner_id.name }}{% if not loop.last %}, {% endif %}
{% endfor %}

{% for debt in collection.debt_ids if debt.debt_type == 'principal' %}
{{ debt.name }}
{% endfor %}

{% for payment in payments %}
  {% for allocation in payment.allocation_ids %}
    {{ allocation.amount }}
  {% endfor %}
{% endfor %}
```

| Loop property | Value |
| --- | --- |
| `loop.first` and `loop.last` | Whether the iteration is the first or the last |
| `loop.index` and `loop.index0` | Current position, starting at 1 or 0 respectively |
| `loop.revindex` | Reverse position, with 1 on the final iteration |
| `loop.length` | Number of items in the loop |

## Filters and tests

Use a pipe to apply a filter to a value, for example to format text before it appears in the document. Chain filters to apply them in order, as in `{{ name|upper|replace(' ', '_') }}`.

| Operation | Examples |
| --- | --- |
| Change text case | `{{ name\|lower }}`, `{{ name\|upper }}`, `{{ name\|title }}`, `{{ name\|capitalize }}` |
| Replace text | `{{ name\|replace('Ltd', 'Limited') }}` |
| Count items | `{{ parties\|length }}` |
| Convert or round a number | `{{ amount\|float }}`, `{{ amount\|int }}`, `{{ amount\|round(2) }}` |
| Join values | `{{ references\|join(', ') }}` |

Use `is` in a condition to test a value, for example `{% if value is defined %}`. Available tests include `defined`, `undefined`, `none`, `string`, `iterable`, `number`, and `boolean`.

## Comments, whitespace, and macros

Use `{# Internal note #}` for a comment that is excluded from output. Add a hyphen inside an opening or closing tag to trim adjacent whitespace, for example `{%- if condition -%}`. Check the generated Word file for unwanted blank lines.

Use a macro for reusable logic within a template. Use a snippet for shared Word content.

```jinja
{% macro display_party(party) %}
{{ party.partner_id.name }}
{% endmacro %}
{{ display_party(party) }}
```

## Word-specific tags

### Snippets

Insert a snippet in its own paragraph using the `{{p …}}` tag.

```jinja
{{p snippet_letter_header}}
{{p snippet_parties_a_identification}}
```

### Table row loops

Put the opening and closing `tr` tags in separate table rows so each tag can control the loop without appearing in the generated table. Put the fields that repeat in the row between them so the template generates one row per item.

| Row | Contents |
| --- | --- |
| Start | `{%tr for debt in collection.debt_ids %}` |
| Repeat for each debt | `{{ debt.name }}` and any other columns |
| End | `{%tr endfor %}` |

Use this pattern for debt overviews, payment overviews, and instalment schedules.
