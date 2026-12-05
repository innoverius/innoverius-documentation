# Case Management

## Objective

Open and manage legal cases so everyone working on a matter can find its parties and documents, follow its progress, and share the right files.

[Watch the Case Management playlist](https://youtube.com/playlist?list=PLtvryzZanUaRg80sQg8FZr2d3ff3qYmxD).

## Concepts

A case brings together a legal matter’s parties, documents, progress, and financial arrangements. Open it from **Cases** when work can begin immediately, or from **Sales** when the client must first approve a quotation. A case has a name, an automatically generated reference, categories, an owner, and an optional [sales order](legal-billing.md).

### Parties

A party is a contact acting in a specific capacity on a case. Use **Categories** to record their role and **Represented By** or **Acting By** to link another party acting as their representative or corporate officer. Add existing contacts from the case. Create new contacts in **Contacts** first.

### Documents

Case documents can be files or text records. Both appear on the case so you can find correspondence alongside other documents. Each has a name, a date (upload date for a general document or sent date for an email), a filename where applicable, categories, and a case.

Upload files manually, drag them into the list or kanban view, save them from the [Word add-in](legal-drafting/README.md), or import emails with [mail autosave](legal-communication/configure-mail-autosave.md).

- **Open Document** opens a downloaded file with the configured default application.
- **Extract Attachments** saves email attachments as separate documents.
- **Split PDF**, **Merge PDFs**, and **Rotate PDFs** edit PDF files.
- **Zip Files** and **Unzip Files** create or extract ZIP archives.
- In earlier versions of the [Legal Intelligence](legal-intelligence.md) app, document indexing makes content available for analysis. A new document starts as **Not Indexed**. During processing it shows **Indexing**, followed by **Indexed** or **Failed**. Failed text extraction can prevent indexing.

### Share links

To share case documents externally, select the case, the documents, and the recipient parties. Set an expiration date that matches how long recipients should be able to download the files.

## Setup

Use these procedures to set up case identification and classification. Configure bundles and trust management if your firm uses them.

- [Configure the case reference sequence](#configure-the-case-reference-sequence) so incoming email and trust transactions can match cases.
- [Configure categories](#configure-categories) so users can classify cases, documents, and parties consistently.
- [Configure case bundles](#configure-case-bundles) so generated exhibit bundles follow the firm's layout and numbering.
- [Specify a trust account](#specify-a-trust-account) so case trust balances use the designated account.

### Configure the case reference sequence

1. In **Settings → Technical → Sequences & Identifiers → Sequences**, open **Case Reference Number**. Keep the default prefix, `C/%(year)s%(month)s%(day)s/`, or define your own. Use a prefix and sequence that produce a complete reference of at least 10 characters so automatic matching can use it.
2. Create a test case to check the generated reference. With [mail autosave](legal-communication/configure-mail-autosave.md) configured, test that an incoming email containing the reference in its subject or body is assigned to the case. If you use trust management, check that a transaction with the reference in its description is matched to the case.

### Configure categories

1. In **Cases → Configuration → Categories**, create the categories you need under each type so the appropriate labels are available on each kind of record.

   | Type | Starting categories |
   | --- | --- |
   | Cases | Knowledge, Litigation, Regulatory, Transactional |
   | Documents | Contracts, Correspondence, Legal, Reports |
   | Parties | Advisors, Authorities, Clients, Counterparties |

2. Open a sample case, document, and party to verify that the corresponding categories are available on each record.

### Configure case bundles

1. In **Document Automation → Templates**, duplicate **Example Exhibit Bundle Table of Contents** and **Example Exhibit Bundle Numbering**. The first provides a cover page and table of contents. The second applies a stamp and exhibit numbering.
2. Adapt the copies to your firm's requirements using [Document Automation](document-automation/README.md) so bundles use the firm's wording and layout.
3. In **Cases → Configuration → Settings → Bundle Management**, set **Default Table Template** and **Default Numbering Template** to the adapted copies. Set **Default Sequence Prefix** to give exhibit numbers the intended prefix.
4. Generate a test bundle to verify the cover page, contents, and exhibit numbering.

### Specify a trust account

1. Set up the trust account in **Accounting** and synchronize it with the corresponding bank account so the bank's transactions are available in Innoverius.
2. In **Cases → Configuration → Settings → Trust Management**, select the **Trust Account** to use for cases.
3. If you have opening balances, import one per case from **Cases → Configuration → Trust Balances** so each case starts with the amount already held for it.
4. Check that **Trust Management** shows the intended account. If you imported balances, compare them with the source records to confirm each amount is on the correct case.
