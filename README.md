# insurance-app-i18n

A sample insurance app (home, car and motorbike products) with a shared i18n package.
Demo repo for a Crowdin GitHub integration. No real customer data.

```
packages/i18n/
├── en/                ← source (English)
│   ├── common.json    ← strings shared by every product
│   └── car.json       ← car product
└── fr/ de/ es/ it/ nl/  ← created by Crowdin pull requests

services/policy-api/locale/      ← backend (Python, gettext)
├── en/LC_MESSAGES/
│   ├── home.po        ← home product, emails
│   └── motorbike.po   ← motorbike product
└── fr/ de/ … /LC_MESSAGES/  ← created by Crowdin pull requests
```

## What the demo strings show

| Case | Keys | What happens in Crowdin |
|---|---|---|
| **Same word, two meanings** | `car.json` → `billing.charge` (monthly fee) vs `ev.charge` (charge the battery) | Same source text "Charge" with different context. FR *Frais mensuels* vs *Charger*, DE *Gebühr* vs *Aufladen* |
| **"Premium" ambiguity** | `common.json` → `policy.premium` (price) vs `car.json` → `plans.premium` (product tier) | DE *Beitrag* vs *Premium*. Fixed in the glossary |
| **Shared strings / translation memory** | `actions.next`, `policy.deductible`, `billing.charge` exist in both files | Translated once, then 100% TM match in the second file |
| **Same key, different text** | `policy.title`: "Your policy" vs "Your car policy" | Fuzzy TM match, the reviewer only adjusts it |
| **Placeholders** | `{date}`, `{percent}` | QA check flags missing or broken placeholders |
| **ICU plurals** | `drivers.count` | Plural forms per language (e.g. more forms in some languages) |

### PO files (backend)

| Case | Where | What happens in Crowdin |
|---|---|---|
| **Context inside the file** | `msgctxt "billing"` vs `msgctxt "battery"` for "Charge" in `motorbike.po` | Two separate strings; the context is imported from the file, no manual work |
| **Translator notes** | `#.` comments | Shown as string context to translators and to AI |
| **Code references** | `#:` lines | Shown next to the string, so reviewers know where it is used |
| **Same text in JSON and PO** | "Next", "Deductible", "This field is required" | TM works across file formats: frontend translation is reused in the backend |
| **Same text inside PO** | `msgctxt "billing"` "Charge" in both PO files | 100% TM match |
| **Plurals** | `msgid_plural` ("room/rooms", "rider/riders") | Crowdin asks for the right number of forms per language |
| **python-format** | `%(amount)s`, `%(date)s`, `%(cc)s` | QA check flags missing or broken placeholders |

## Sync

`crowdin.yml` maps `en/*.json` and `en/LC_MESSAGES/*.po` to the same path with `<two_letters_code>` instead of `en`.
Use it with the Crowdin GitHub integration, or with the CLI in CI:

```bash
export CROWDIN_PROJECT_ID=...
export CROWDIN_PERSONAL_TOKEN=...
crowdin upload sources
crowdin download
```
