# Writing a playbook

A playbook is a routine sūveryn follows in a case: it asks for documents, reads them, asks about what it couldn't find, waits for a person to confirm every fact, and writes a result. You write a playbook as one YAML file, the **manifest**, plus its words in each language. This page is the reference for that file. It describes **manifest format 3** as sūveryn reads it today (no other format loads) and is kept up to date with every release that changes the format; the machine-readable version is the JSON Schema in [`suveryn-core/packages/playbooks/schema/`](https://github.com/suveryn/suveryn-core/tree/main/packages/playbooks/schema), which editors use for completion and checking.

Three rules shape everything below. The playbook decides the order of steps; the model only reads documents inside a `read` step and never chooses what comes next. A fact is never confirmed by the model: only a person does that, at a checkpoint. And the model answers in the shape the facts describe, no other: sūveryn derives that shape from the manifest and the model server holds the model to it, so a value is never taken by position or guessed from a stray line.

## A complete example

The official deed-intake playbook, [as shipped](https://github.com/suveryn/suveryn-core/blob/main/packages/playbooks/src/suveryn_playbooks/be_notary/deed-intake.yaml), without its opening comment:

```yaml
manifest: 3
id: playbook/be-notary/deed-intake
pack: pack/be-notary
version: "1.10"
name: Deed intake
case_types: [sale]

facts:
  - id: sellers
    ask: "the sellers, one entry per person or company, as named in the agreement: two people named together as one
      party (spouses, partners) are two entries, each with their own register number"
    kind: list
    of:
      - id: name
        ask: the seller's full name as written (a company's name as written)
      - id: address
        ask: the seller's address as written
      - id: register
        ask: the seller's national register number (a company's enterprise number), as written
        format: [be.ssn, be.vat]
  - id: buyers
    ask: "the buyers, one entry per person or company: two people named together as one party (spouses, partners) are
      two entries, each with their own register number"
    kind: list
    of:
      - id: name
        ask: the buyer's full name as written (a company's name as written)
      - id: address
        ask: the buyer's address as written
      - id: register
        ask: the buyer's national register number (a company's enterprise number), as written
        format: [be.ssn, be.vat]
  - id: property
    ask: "the property sold: its address and description"
  - id: cadastral
    ask: "the cadastral identification of the property: municipality, division, section, number"
    format: cadastral
  - id: price
    ask: the sale price
    kind: amount
  - id: deposit
    ask: the advance or guarantee paid at signing, and to whom it was paid
    kind: amount
    share_of: price
  - id: agreement_date
    ask: "the date the private agreement was signed or drawn up: usually in its closing line, with the place (not a date of birth, of an earlier deed or of a certificate)"
    kind: date
  - id: deed_deadline
    ask: "the date by which the notarial (authentic) deed must be signed or passed, or the term the agreement gives for it (within some months of the signing)"
    kind: date
    counts_from: agreement_date
  - id: conditions
    ask: the suspensive conditions (financing, permits, other), one entry per condition
    kind: list
    of:
      - id: condition
        ask: the condition as written
      - id: term
        ask: the date by which the condition must be met, as the agreement writes it
        kind: date
        counts_from: agreement_date
  - id: title
    ask: "the seller's title: the earlier deed, its date and the notary who passed it"
  - id: epc
    ask: "the energy performance certificate: its reference and result"
  - id: soil
    ask: "the soil certificate: its reference and conclusion"
  - id: occupancy
    ask: "the occupancy at delivery: free, let or occupied, and by whom"

instructions: >-
  You are preparing the intake of a sale for a notarial deed. Read the excerpts and give every fact
  below as the documents write it (names, amounts, dates, references), with the numbers of the
  excerpts the value comes from. A fact the excerpts do not contain is null: never guess, never fill
  in from general knowledge. Answer in the language of the documents.

steps:
  - id: agreement          # the signed sale agreement: the parties, the property, the price, the dates
    kind: request
    expects: sale_agreement
    min: 1
  - id: title_deed         # the seller's title: the earlier deed by which the seller acquired the property
    kind: request
    expects: title_deed
    min: 1
    allow_none: true
  - id: certificates       # the energy performance certificate, the soil certificate
    kind: request
    expects: certificates
    min: 1
    allow_none: true
  - id: agreement_read     # today's sale, from today's agreement only: an earlier deed names other parties
    kind: read
    documents: [sale_agreement]
    facts: [sellers, buyers, property, cadastral, price, deposit, agreement_date, deed_deadline, conditions, occupancy]
  - id: title_read         # the seller's title: the agreement says where it comes from, the title deed in full
    kind: read
    documents: [sale_agreement, title_deed]
    facts: [title]
  - id: certificates_read  # the certificates, or the agreement's lines about them
    kind: read
    documents: [certificates, sale_agreement]
    facts: [epc, soil]
  - id: missing            # one question per fact the documents did not contain
    kind: ask
    facts: all
  - id: a_seller
    kind: check
    rule: "count(sellers) >= 1"
  - id: a_buyer
    kind: check
    rule: "count(buyers) >= 1"
  - id: deposit_within_price
    kind: check
    rule: deposit <= price
  - id: deed_after_agreement
    kind: check
    rule: agreement_date < deed_deadline
  - id: conditions_before_deed
    kind: check
    rule: latest(conditions.term) <= deed_deadline
  - id: confirm
    kind: checkpoint
    by: anyone_in_case
  - id: summary
    kind: produce
    template: summary
```

Read it top to bottom: who the playbook is (`id`, `pack`, `version`), where it fits (`case_types`), what it wants to know (`facts`), what it tells the model (`instructions`), and what it does, in order (`steps`).

## The file

| Key | Required | What it is |
|---|---|---|
| `manifest` | yes | The format version: `3`. A file with another version is refused. |
| `id` | yes | `playbook/<pack>/<name>`, lower case, digits and hyphens. Never changes once published: it ends up in every run's record, in every result document, and in the licence. |
| `pack` | yes | `pack/<profession-jurisdiction>`, for example `pack/be-notary`. The `id` must start with `playbook/<that pack>/`. |
| `version` | yes | `major.minor`, in quotes (`"1.1"`). A change that changes results is a new minor version; a change that makes an old run unreadable is a new major one. Every run records the version it ran under. |
| `name` | yes | The English name, up to 80 characters. The result document is named by the words file's `title` in the run's language ("Deed intake 2026/0417 (1.1)"). |
| `case_types` | yes | The case types the playbook fits, one or more, each once: types the pack declares (*A pack's case types*, below) or core does (`sale`, for deed intake). It shows only in cases of those types; a type nothing declares stops the pack from loading. |
| `facts` | yes | What the playbook wants to know; see below. At most 100. |
| `instructions` | yes | What the model is told before it reads the documents, in English, up to 4 000 characters. Do **not** describe the answer's shape: sūveryn derives it from the facts and appends it. |
| `steps` | yes | The routine; see below. At most 50. |

Any key not listed here is an error. sūveryn refuses a file it doesn't fully understand rather than guess: every error names the file, the step or the field, and what is wrong.

## Facts

A fact is one thing the playbook needs to know. Each has:

| Key | Required | What it is |
|---|---|---|
| `id` | yes | Lower-case letters, digits and underscores, starting with a letter, up to 50 characters (`agreement_date`). Stable: labels, questions and the run's record key on it. |
| `ask` | yes | What the fact is, in the words the model gets, in English, up to 500 characters. Be concrete: "the date by which the notarial (authentic) deed must be signed or passed", not "deadline". |
| `kind` | no | `text` (default), `amount`, `date`, `number`, `choice` or `list`. Decides which checks apply to the value the model reads; `choice` says the value is one of a few options; `list` says the fact has several entries (below). |
| `of` | list only | What one entry is: a list of fields (each with `id`, `ask` and a plain `kind`, never `choice`), or one plain kind (`text`, `amount`, `date`, `number`) when each entry is a single value. |
| `options` | choice only | The option ids, two to twelve, each once, in lower-case letters, digits and underscores (`[cash, in_kind, mixed]`). Each has its words in the labels (`"contribution_kind.cash": "In cash"`). |
| `format` | text only | A number with check digits, or a cadastral reference (below). |
| `counts_from` | date only | The date fact a term counts from (below). |
| `share_of` | amount only | The amount fact a percentage is a share of (below). |

Every fact gets a label in each language in the words file (below); a list's fields too.

### Lists and numbers

A deed's parties don't fit one line. A fact can hold several entries:

```yaml
  - id: founders
    ask: the founders, one entry per founder
    kind: list
    of:
      - id: name
        ask: the founder's full name as written
      - id: shares
        ask: the number of shares this founder takes
        kind: number
      - id: contribution
        ask: this founder's contribution in money
        kind: amount
  - id: conditions
    ask: the conditions attached to the deed, one entry each
    kind: list
    of: text
```

The model gives one entry per founder the documents name, in the order the documents give them, and `[]` when they name none. Each value of an entry is a fact of its own, named by **path**: `founders[1].name`, `founders[2].contribution`, `conditions[1]`. Everything that works on a fact works on a path: the checks by kind, the checkpoint's card, a person's answer, the summary's line, the run's record. The list's own id (`founders`) names the list as a whole; it is what the playbook asks about when the documents name no entries ("The documents name no founders. Who are they?"), and the first entry a person gives answers it.

A list holds records of plain values, or plain values, never lists: a deed has several parties each with a few details and no deeper, and a file an office can still write by hand stays one level deep. At most 20 fields per entry and 50 entries per list.

Put the field that says who an entry is first, usually the name. When a document added later is read again, its entries are matched to the run's by who they are, never by their place: by a number with check digits when the entry has one (`format`, below; not a cadastral reference, whose digits don't tell two parcels apart), else by that first field.

`number` is a figure without currency: a count, a share, a percentage. It is checked by meaning against the cited passage like an amount, short figures included ("3 aandelen"), which the chat's own figure check leaves alone as too ambiguous; in a playbook you asked for a count, so it is checked.

People add entries. At a checkpoint, a list the documents named nothing of shows *Add* instead of *Fill in*, with one field per value of the entry; a list with entries offers one more under *More*. In words, "a third founder, Anna Peeters, 400 shares" adds one. Removing an entry is clearing its values.

### Choices, and steps that depend on them

A `choice` is a fact whose value is one of a few options:

```yaml
  - id: contribution_kind
    ask: "how the founders contribute: cash, in_kind or mixed"
    kind: choice
    options: [cash, in_kind, mixed]
```

A choice that no step turns on is read like any fact: the model reads it when the documents say it (it can only answer with an option); otherwise an `ask` step asks, and the thread offers the options as buttons. An answer in words ("in natura") is mapped to the option by its id or its words in the run's language. A choice is a fact of its own, never a list's field, and a check doesn't compare it. Give it an option for no or none: a document that says something was decided against or not chosen gives that option, and only a document that says nothing leaves the choice empty.

A step may carry `when`, one condition on one choice: `when: contribution_kind != in_kind` or `when: contribution_kind == cash`. The checkpoint and a `produce` step may not: a person always confirms, and what was confirmed is always produced.

**A person decides which steps run, never a document.** The choice a `when` turns on is asked of a person: an `ask` step before it names the choice, and no `read` step reads it. The loader refuses a playbook that reads such a choice. A document can be wrong, written by the other party, or misread; if its words decided which steps run, one line in it could remove a request for documents and the checks that go with it. So write the question for a person (`questions.<step id>`: "How do the founders contribute? In cash, in kind, or both?"), not as something the documents failed to say.

When the step is reached and a person's choice says the condition doesn't hold, the step is skipped and the playbook says why in the thread, naming the step with its words from the words file (`steps.<step id>`): "Bank certificate: not needed, Contribution is In kind." Such a choice can't stay open: when a person answers "not known yet", or leaves it out, the playbook keeps what was given and asks again for the rest, and the run waits there (it can be paused). A skipped `read` makes no facts, so nothing asks about them later; a skipped `check` has no result; a skipped `request` records no documents. A condition is at most 120 characters. No and/or, no conditions on other kinds of fact: the day a routine needs more, it needs a decision, not a longer line.

### What a fact does

A fact is the unit everything else works on. Over a run it goes through states, and every state is kept: nothing is overwritten, so a person can always see what the model read, what someone answered, and what was finally confirmed, and by whom.

1. **Proposed.** A `read` step found it in the documents. The value is copied as the documents write it, with the passage it came from. The `kind` decides the check sūveryn runs on it: an `amount`, `date` or `number` that isn't in the cited passage is flagged for the person to look at.
2. **Not established.** The documents didn't contain it. If an `ask` step covers it, the playbook asks a person; their answer becomes **proposed** too, marked as a person's, not the model's.
3. **Confirmed.** At the checkpoint a person confirms, corrects or clears every fact. Only this makes a fact the case's. A cleared fact stays **not established**, by that person.
4. **Superseded.** Every time a fact gets a new version, the old one is kept and marked superseded, pointing forward. A stopped run supersedes what it only read; a cancelled run supersedes everything it established, confirmed facts included. The rows stay, so the history is whole.

Where a fact shows: in the thread, when the playbook asks about it; at the checkpoint, beside its passage, with the check's warning; in the panel next to the thread, with its state; in the summary, as one line with its sources. When a document a fact was read from is later deleted, the run is marked out of date, but the fact and its passage stay.

**A number with check digits, a cadastral reference.** A text fact or a list's text field that holds a standard number can name it in `format`, by its python-stdnum module name: `be.ssn` (a Belgian national register or BIS number), `be.vat` (an enterprise number), `iban`, `eu.vat`, `fr.siren`, or any other number the library knows. A value that may be one of several gives them as a list: `[be.ssn, be.vat]` for a party that is a person or a company. `format: cadastral` is a form of its own, never one of several: the section is one letter and each parcel number follows the parts of the parcel key (CaPaKey). sūveryn then checks the value by rule; one that can't be right, a typo or a misread scan, is flagged for the person at the checkpoint. Nothing is blocked, and no model is involved. A name the library doesn't know is refused when the playbook loads. In the example above, a party's `register` and the `cadastral` fact are such values.

**A date written as a term, an amount written as a share.** An agreement often writes "within four months of signing" or "ten per cent of the price". A date fact, or a list's date field, can name the date such a term counts from; an amount fact, or a list's amount field, can name the amount such a percentage is a share of. Both name a fact outside a list that isn't itself counted from, or a share of, another. sūveryn then works the value out by arithmetic and flags it for the person at the checkpoint, with how it was worked out. A term is days, weeks, calendar months or years, after or before, in Dutch, French or English, with the number in figures or words; a term in working days is counted only when the pack brings a calendar (below). A share is one percentage and nothing else. Anything else (no date to count from, no direction, two terms or two percentages in one value) stays as written for the person. An amount the document gives as approximate is flagged too. In the example above, `deposit` is a share of `price`, and `deed_deadline` counts from `agreement_date`.

Writing a good `ask`: name the thing exactly as a careful clerk would ("the date by which the notarial (authentic) deed must be signed or passed"), say what form you want ("full names as written"), and keep one fact per line of the deed. Ask for it as documents write it: an agreement is often "drawn up" at a place on a date, at its end, rather than "signed", and an `ask` that names only "signed" can make a model miss it among the other dates; say where the fact usually is when that helps. If a value can't be checked by a person at a glance, split it into two facts.

### The deed-intake facts, as an example

| Fact | Kind | Why it is there |
|---|---|---|
| `sellers`, `buyers` | list | The parties, one entry per person or company, as the agreement names them: two people named together as one party (spouses, partners) are two entries, each with their own register number; the deed must match the agreement exactly |
| `property` | text | Address and description, for the deed's description of the good |
| `cadastral` | text | Municipality, division, section, number; often missing from the agreement, hence usually asked |
| `price` | amount | The check compares it with the cited passage |
| `deposit` | amount | What was paid at signing and to whom, for the settlement |
| `agreement_date` | date | Starts the deadlines |
| `deed_deadline` | date | By when the deed must be passed |
| `conditions` | list | Suspensive conditions with their terms, which decide whether the sale stands |
| `title` | text | The seller's earlier deed: its date and notary, for the chain of title |
| `epc`, `soil` | text | The energy and soil certificates' references and conclusions, which the deed must cite |
| `occupancy` | text | Free, let or occupied, and by whom, at delivery |

Thirteen, not more: every fact is a line the notary has to check, and a checkpoint with forty lines is one nobody reads.

## Steps

A step is one thing the routine does. Steps run in the order they can: a step starts when every step it `needs` is done. By default a step needs the one before it, so a plain list runs top to bottom.

Every step has an `id` (lower-case letters, digits, hyphens or underscores, starting with a letter, up to 50 characters) and a `kind`. The other keys depend on the kind; a key that belongs to another kind is an error.

### `request`: ask for documents

The playbook puts a question in the thread and waits for a person's answer: the documents, attached to it; *Use the documents already in the case*; or, where the step allows it, *There is none*. It asks even when the case already holds documents, so a deed already in the case is never read as the agreement without a word.

| Key | What it is |
|---|---|
| `min` | How many uploaded documents the case needs before the step is done, 1 to 50. Default 1. |
| `allow_none` | `true` lets a person answer that there is no such document (*There is none*); the step is then done without one. Default `false`. |
| `expects` | A name for what is asked (`bank_certificate`), unique among the routine's requests, so a `read` can be aimed at it. When a person answers a named request, the documents that came with the answer are recorded as its; with none attached, the case's uploaded documents no other request has yet. A document that comes later can be added to a named request already answered; only the reads aimed at it are read again. |

The question's words come from the words file (`questions.<step id>`). After uploading, a person presses continue; sūveryn counts the case's uploaded documents.

### `read`: read the documents

The model reads the case's uploaded documents for the facts named and cites the passage each one came from. Facts it finds become **proposed**; facts the documents don't contain become **not established**. Never confirmed.

| Key | What it is |
|---|---|
| `facts` | Which facts to read: a list of ids, or `all`. Required. A fact is read by one `read` step; the loader refuses a second. |
| `documents` | The names (`expects`) of requests this step `needs`, directly or through the steps it needs, whose documents it reads: `[bank_certificate]`. Without it the read is over every document in the case. Aimed only at requests a person said have no document, the read makes no model call: its facts are not established, and an `ask` step can ask about them. |

**Aim each read at the documents that state its facts.** A read over every document in the case is the easy way and the risky one: an earlier deed in the file names other parties and another price, and in a long file it can fill the reading. Documents longer than one reading takes (about twenty pages together) are read by the passages that best match the read's facts; the facts still not found are then looked for in each document alone, in the order `documents` names them, and a fact found is never replaced by a later document. Put today's document first. The thread says when a document was read in part.

Keep one `read` to about fifteen facts (a list counts as one); a routine with more needs several, each aimed at its own documents:

```yaml
steps:
  - id: bank
    kind: request
    expects: bank_certificate
    allow_none: true
  - id: bank_read
    kind: read
    documents: [bank_certificate]
    facts: [bank_certificate, certified_amount]
```

A `read` step is one grounded model call whose answer must have the facts' shape; the model server enforces that shape, and an answer that still can't be read is asked for once more, then the run fails as "unreadable answer" and can be started again.

### `ask`: ask people about what wasn't found, and what is theirs to say

For every fact in `facts` that the documents didn't contain, and for every fact no `read` step reads, the playbook puts one question in the thread. A person answers what they know; an empty answer means "not known yet". Answers become **proposed** facts from a person, still to be confirmed.

| Key | What it is |
|---|---|
| `facts` | Which facts to ask about: a list of ids, or `all`. Required. A fact a `read` step before this one reads is asked about when the documents didn't contain it; a fact no `read` step reads is always asked, as the choice a `when` turns on must be. |

The words come from `questions.<step id>`. When every fact the step asks is a person's to give, the thread shows that question as written, so write it as a sentence of its own, without `{label}` ("How do the founders contribute? In cash, in kind, or both?"); a question with `{label}` is a template for facts the documents lacked, and the thread then puts its own words ("Not read from the documents, yours to answer: …"). For facts the documents lacked, the thread says how many were found and which are missing. If there is nothing to ask, the step is skipped.

### `checkpoint`: a person confirms

The run waits. A person sees every fact beside the passage it was read from, with the check's warning where a figure, date or name isn't in the cited passage, and confirms, corrects or clears each one. Only then are facts **confirmed**.

| Key | What it is |
|---|---|
| `by` | Who may pass it: `anyone_in_case` (anyone who contributes to the case), or `manager` (the case's manager only; in a notarial office the notary, while a clerk prepares and corrects). The case's roles, no other. Others in the case can still correct the facts; only the manager confirms. |

A routine must have a checkpoint, after a `read` or `ask` step and before any `produce`.

### `produce`: write the result

Writes the confirmed facts into the case as a document, named after the playbook, the case and the run's version, in the language the run was started in. It is never used as a source for answers.

| Key | What it is |
|---|---|
| `template` | Only `summary` today: a heading, one line per fact with its sources. Documents from the office's own templates are a later format. |

### `check`: what the notary would add up

The server computes one comparison on the values as they stand and shows the result at the checkpoint and in the summary. A failed check is a point for the notary, never a block; the model never does arithmetic.

| Key | What it is |
|---|---|
| `rule` | One comparison: `sum(founders.shares) == shares`, `certified_amount == contribution`, `count(founders) >= 1`, `plan_date <= deed_date`, `latest(conditions.term) <= deed_deadline`. A side is an amount, number or date fact, the sum of a list's amount or number field, the count of a list's entries, the latest or the earliest date in a list's field (`latest(...)`, `earliest(...)`: "every condition's term falls before the deed" in one line; with no entries the check holds), or a number; both sides are of one kind (amount, number or date). A number alone takes the other side's kind, and two numbers without a fact are refused; a date compares only with a date fact or a latest or earliest. Up to 200 characters. Operators: `==`, `!=`, `<`, `<=`, `>`, `>=`. Nothing else: no arithmetic, no and/or, no text. |

```yaml
  - id: shares_add_up
    kind: check
    rule: sum(founders.shares) == shares
  - id: conditions_before_deed
    kind: check
    rule: latest(conditions.term) <= deed_deadline
```

A result **holds**, **fails** (both sides as computed, so the notary sees 1050 against 1000) or is **open** when a value it needs is missing or gives no amount, number or date as written; it is recomputed whenever a value changes. A check comes after the `read` steps that read its facts. Its sentence per language is in the words file (`checks.<step id>`: "The founders' shares add up to the shares issued"); without one, the checkpoint shows the rule as written.

### `needs`

Any step may name the steps that must be done first: `needs: [read, missing]`. Default: the step before it. The graph is checked when the file loads: every id once, every `needs` a real step, no circle, a checkpoint before any `produce`, an `ask` only about facts a `read` before it reads or that no `read` reads.

## The words file

Beside the manifest, one JSON file per language in `text/` (`en.json`, `nl.json`, `fr.json`; every language is required). Under the playbook's slug (the last part of its id):

```json
{
  "deed-intake": {
    "title": "Deed intake",
    "summary": "Reads the facts for the deed from the documents",
    "labels": { "sellers": "Seller(s)", "price": "Price", "agreement_date": "Agreement signed on" },
    "questions": {
      "agreement": "Upload the signed sale agreement. Then continue.",
      "missing": "The documents don't mention {label}. What is it? Leave empty if you don't know yet."
    }
  }
}
```

The loader refuses a words file without the playbook's `title`, `summary` and `labels`. `labels` needs an entry for every fact and, for a list, for every field as `"<list id>.<field id>"` (`"founders.name": "Name"`); an entry's values are labelled from these: "Founder(s) 2 · Name". A choice's options have theirs as `"<fact id>.<option>"`. `checks` needs a sentence per `check` step, what holds when it holds. `steps` names steps for the line that says one was skipped (`"bank": "Bank certificate"`); a step without a name is called by its id. `questions` needs an entry for every `request` step and every `ask` step (a template with `{label}`, or one entry per fact as `"missing.price": "…"`; for a list, `"missing.founders"` is asked when the documents name no entries). `factsTitle` is the heading of the list of facts beside the conversation ("Facts for the deed"); without it the screen says "All facts". Anything missing is shown by its id, so give every entry. The model never words a question: what people read is what you wrote.

## A pack's working days

A term in working days is counted on the pack's calendar, `calendar.yaml` beside its manifests, which every playbook of the pack uses. Which days are worked differs per country and per law, so sūveryn knows how to count them and nothing about any country. The calendar follows the pack, not the deed, and the note under every date worked out names it.

```yaml
name:
  en: Monday to Friday, Belgian public holidays
  nl: maandag tot vrijdag, Belgische feestdagen
  fr: du lundi au vendredi, jours fériés belges
workdays: [mon, tue, wed, thu, fri]
fixed: ["01-01", "05-01", "07-21", "08-15", "11-01", "11-11", "12-25"]
after_easter: [1, 39, 50]
```

| Key | Required | What it is |
|---|---|---|
| `name` | yes | What the note calls the calendar, in every language. |
| `workdays` | yes | The weekdays worked: `mon` to `sun`. |
| `fixed` | no | Holidays on the same date every year, month-day: `12-25`. |
| `after_easter` | no | Holidays a number of days after Easter Sunday (1 is Easter Monday), from -60 to 70; sūveryn computes Easter. |
| `dates` | no | Single holidays, year-month-day (`2027-05-06`), for feasts the rules above don't express. |

A pack without a calendar leaves a term in working days as written, for a person: never counted on another country's holidays, nor on weekends alone.

## A pack's case types

The case types a pack brings are in `case-types.yaml` beside its manifests: the types an office can open a case as, in the order sūveryn offers them, with or without a playbook that fits. Their words are in the pack's words files, under `caseTypes`: every type needs its word in each language, or the pack doesn't load.

```yaml
pack: pack/be-notary
case_types: [company-formation, estate, gift, marriage-contract, care-mandate]
```

```json
"caseTypes": {
  "company-formation": "Oprichting vennootschap", "estate": "Nalatenschap", "gift": "Schenking",
  "marriage-contract": "Huwelijkscontract", "care-mandate": "Zorgvolmacht"
}
```

| Key | Required | What it is |
|---|---|---|
| `pack` | yes | The pack, as its manifests name it; its folder is named for it. |
| `case_types` | yes | The ids, each once, at most 100: a lower-case letter first, then lower case, digits and hyphens, up to 50 characters. A case stores the id, so a type's word can change at any time. |

A type has one source on an appliance: a type core or another pack already declares stops the pack from loading. Core declares `sale`, which its reference playbook, deed intake, fits.

## What happens when it runs

A run is a conversation with the routine. The playbook asks; people answer, in the case, in the run's language. The case shows that a playbook is running and what it waits for. A run can be paused and resumed by anyone who contributes to the case; stopped (what was confirmed stays, what was only read is dropped) or cancelled (nothing the run established counts any more, confirmed or not, and its result is marked withdrawn) by whoever started it or the case manager. Every fact keeps every version it had (as read, as answered, as confirmed, and by whom), and nothing is rewritten. One run of a playbook at a time per case.

## Checking a file

The loader refuses a wrong file with the place and the reason, for example:

```text
be_notary/mandate.yaml: 2 problem(s):
  steps: step 'summary' (produce): nothing is produced before a checkpoint; it needs one
  facts.3.kind: Input should be 'text', 'amount', 'date', 'number', 'choice' or 'list'
```

Editors that understand JSON Schema (VS Code with the YAML extension, among others) check as you type when pointed at the schema file.

## What is not in the format yet

A step where the model drafts a passage for a person to confirm (`propose`), a model chosen per step, checks on documents that disagree, conditions on anything but a choice, documents from the office's own templates, and lists inside lists (on purpose: see Lists and numbers). They arrive in a later format.
