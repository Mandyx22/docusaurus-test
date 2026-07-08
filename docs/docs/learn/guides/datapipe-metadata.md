---
title: DataPipe and Psych-DS metadata
description: How DataPipe automatically generates Psych-DS metadata for your dataset on OSF.
tags:
- Data
- Metadata
---

# DataPipe and Psych-DS metadata

DataPipe can automatically generate machine-readable metadata that describes your dataset according to the [Psych-DS specification](https://psychds-docs.readthedocs.io/en/latest/). Psych-DS is a community standard for organizing and documenting behavioral datasets so they are easier to understand, share, and reuse. For background on the standard, see [What is Psych-DS?](./metadata-what-is-psych-ds.md)

## How it works

When metadata production is enabled, DataPipe generates a `dataset_description.json` file in your OSF project that describes your dataset and its variables according to the Psych-DS specification. The file is updated automatically as new sessions are uploaded. For each variable, DataPipe records its data type and, when available, a human-readable description from the relevant jsPsych plugin documentation. It also combines information across sessions, such as observed numeric ranges and categorical values.

:::warning Generated, not validated
DataPipe **generates** these files directly from your incoming data using the [@jspsych/metadata](https://github.com/jspsych/metadata) library — the same code the [jsPsych metadata CLI](./metadata-cli-guide.md) uses. It does **not** run a Psych-DS validator on the result. If you need to confirm the dataset passes validation, run the [Psych-DS validator](https://psych-ds.github.io/validator/) on the files in your OSF project separately.
:::

## What DataPipe writes to your OSF project

Each submission produces a Psych-DS-compliant layout in your OSF data component:

- `dataset_description.json` — the dataset-level metadata file, updated after every session.
- `data/raw/<original filename>` — your original submission, stored byte-for-byte as sent. This is the critical upload; every other file is derived from it.
- `data/<name>_data.csv` — the main data table in CSV form. CSV submissions keep their exact original bytes; JSON submissions are converted to a CSV table.
- `data/<name>_measure-<column>_data.csv` — one sidecar CSV for each column that contains nested arrays-of-objects or plain objects (common in rich jsPsych trial data), so nested measures stay analyzable as flat tables.
- `.psychds-ignore` — placed at the component root so Psych-DS validators skip the `data/raw/` folder.

## Why enable it?

Metadata production is **strongly recommended** when you plan to share or publish your data. A Psych-DS-compliant dataset documents every variable (types, ranges, category levels), carries human-readable descriptions pulled from jsPsych plugin documentation, and can be checked with the Psych-DS validator. Validate two ways:

- **In the browser** via the [Psych-DS web validator](https://psych-ds.github.io/validator/) — runs client-side, no upload.
- **From the command line** with the [`psychds-validator`](https://github.com/psych-ds/psychds-validator) npm package: `npm install -g psychds-validator`, then `validate path/to/your/dataset`.

If you want to enrich the generated metadata — add authors, a study description, or custom variable descriptions — the [metadata options format](./metadata-options.md) and [CLI](./metadata-cli-guide.md) work on the same `dataset_description.json` files.

## Troubleshooting

Metadata-related failures surface as API error codes: `INVALID_METADATA_ERROR`, `OSF_METADATA_UPLOAD_ERROR`, and `METADATA_ERROR`. See the [API reference](./datapipe-api-reference.md#responses) for the full list of error codes.
