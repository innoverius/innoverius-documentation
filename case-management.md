# Case Management

## Objective

Open and manage legal cases, record who is involved, and organise and share documents for each matter.

[Watch the Case Management playlist](https://youtube.com/playlist?list=PLtvryzZanUaRg80sQg8FZr2d3ff3qYmxD).

## Concepts

A case brings together a legal matter’s parties, documents, progress, and financial arrangements. Open it from **Cases** when work can begin immediately, or from **Sales** when the client must first approve a quotation. A case has a name, an automatically generated reference, categories, an owner, and an optional [sales order](legal-billing.md).

### Parties

A party is a contact acting in a specific capacity on a case. Use **Categories** to record their role and **Represented By** or **Acting By** to link another party acting as their representative or corporate officer. Add existing contacts from the case. Create new contacts in **Contacts** first.

### Documents

Case documents can be files or text records. Each has a name, a date (upload date for a general document or sent date for an email), a filename where applicable, categories, and a case.

Upload files manually, drag them into the list or kanban view, save them from the [Word add-in](legal-drafting/README.md), or import emails with [mail autosave](legal-communication/configure-mail-autosave.md).

- **Open Document** opens a downloaded file with the configured default application.
- **Extract Attachments** saves email attachments as separate documents.
- **Split PDF**, **Merge PDFs**, and **Rotate PDFs** edit PDF files.
- **Zip Files** and **Unzip Files** create or extract ZIP archives.
- In earlier versions of the [Legal Intelligence](legal-intelligence.md) app, document indexing makes content available for analysis. A new document starts as **Not Indexed**. During processing it shows **Indexing**, followed by **Indexed** or **Failed**. Failed text extraction can prevent indexing.

### Share links

To share case documents externally, select the case, the documents, and the recipient parties. Set an expiration date that matches how long recipients should be able to download the files.

## Setup

Set the case reference sequence and categories for consistent matching and classification. Configure bundle templates and a trust account if your firm uses those features.

### Configure the case reference sequence

1. Go to **Settings → Technical → Sequences & Identifiers → Sequences** and open **Case Reference Number**.
2. Keep the default prefix, `C/%(year)s%(month)s%(day)s/`, or define your own. The complete generated reference must contain at least 10 characters for automatic matching.
3. Create a test case and check the generated reference. Test that an incoming email containing the reference in its subject or body is assigned to the case. Trust transactions can match the reference in their transaction description.

### Configure categories

1. Go to **Cases → Configuration → Categories**.
2. Create the categories you need for each type.

   | Type | Starting categories |
   | --- | --- |
   | Cases | Knowledge, Litigation, Regulatory, Transactional |
   | Documents | Contracts, Correspondence, Legal, Reports |
   | Parties | Advisors, Authorities, Clients, Counterparties |

3. Open a sample case, document, and party. Check that the corresponding categories are available on each record.

### Configure case bundles

1. In **Document Automation → Templates**, duplicate **Example Exhibit Bundle Table of Contents** and **Example Exhibit Bundle Numbering**. The first provides a cover page and table of contents. The second applies a stamp and exhibit numbering.
2. Adapt the copies to your firm's requirements using [Document Automation](document-automation/README.md).
3. In **Cases → Configuration → Settings → Bundle Management**, set **Default Table Template**, **Default Numbering Template**, and **Default Sequence Prefix**.
4. Generate a test bundle and check the cover page, contents, and exhibit numbering.

### Specify a trust account

1. Set up the trust account in **Accounting** and synchronize it with the corresponding bank account.
2. Go to **Cases → Configuration → Settings → Trust Management** and select the **Trust Account**.
3. If you have opening balances, import one per case from **Cases → Configuration → Trust Balances**.
4. Check that **Trust Management** shows the intended account. If you imported balances, compare them with the source records.
