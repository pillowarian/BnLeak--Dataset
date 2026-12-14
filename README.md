# BnLeak

BnLeak is a benchmark for sensitive-span detection in Bangla, Banglish,
and code-mixed messages.

## Dataset files

- `data/train.csv` — 6,478 messages
- `data/dev.csv` — 719 messages
- `data/test.csv` — 769 messages
- `data/split_manifest.csv` — split and duplicate-group information for
  all 7,966 messages

The test split is the fixed `human_gold` subset. Use the supplied splits
as provided; do not recreate or reshuffle them.

## CSV format

The message files contain these columns:

- `local_id`: message ID
- `source_type`: message provenance category
- `language_form`: language form
- `text`: message
- `domain`: message domain
- `entities`: JSON list of annotated spans; `[]` means no sensitive span

Span offsets are character-based, zero-indexed, and end-exclusive.

## Labels

The eight entity labels are `ADDRESS`, `AUTH_SECRET`, `BANK_ACCOUNT`,
`EMAIL`, `GOVERNMENT_ID`, `OTP_PIN`, `PAYMENT_CARD`, and `PHONE_MFS`.

## Data statement

Messages are constructed examples authored by people or generated
synthetically; they are not collected real conversations. Identifiers
are fictional.

## License

The dataset is released under CC BY 4.0.
Any accompanying code is separately released under the MIT License.
