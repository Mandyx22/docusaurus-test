---
title: Getting started with Psych-DS metadata
description: Generate Psych-DS compliant metadata for your jsPsych experiment data with the metadata tools.
tags:
- Data
- Metadata
- Method
---

# Getting started with Psych-DS metadata

The [jsPsych metadata project](https://github.com/jspsych/metadata) generates [Psych-DS](https://psychds-docs.readthedocs.io/en/latest/) compliant metadata for [jsPsych](https://www.jspsych.org/) experiments. It reads your raw experiment data and produces a `dataset_description.json` that describes your experiment and its variables, so your data is easier to share, archive, and reuse.

There are two ways to use it — both produce the same Psych-DS output. Pick whichever fits how you work.

:::tip
If you collect data with [DataPipe](./datapipe.md), you may not need to run these tools at all — DataPipe can generate this same Psych-DS metadata automatically in your OSF project as sessions are uploaded.
:::

## What is Psych-DS?

[Psych-DS](https://psychds-docs.readthedocs.io/en/latest/) is a community standard for organizing and documenting psychology datasets. A Psych-DS compliant dataset has a predictable folder structure and a machine-readable description file (`dataset_description.json`) that travels with the data, making it easier to share, archive, and reuse — by collaborators, reviewers, or your future self.

The hardest part of meeting the standard is writing that description file by hand. This tool automates it: it reads your jsPsych data files, figures out what each variable means by looking up the plugin that produced it, and writes the `dataset_description.json` for you.

For more background, see [What is Psych-DS?](./metadata-what-is-psych-ds.md).

## Two ways to use it

### Web wizard — point and click

A wizard that runs entirely in your browser. Upload your data, fill in a few fields, and download a ready-to-share Psych-DS project — including in-browser validation. Nothing leaves your computer. The wizard is not hosted online yet; you run it locally from the [jspsych/metadata](https://github.com/jspsych/metadata) repository with a couple of terminal commands.

→ **[Using the web wizard](./metadata-web-wizard.md)**

### Command-line tool — for local folders and automation

A terminal tool that reads a folder of data files and writes a Psych-DS project next to them. Best when your data already lives on your machine, or when you want to script metadata generation as part of a pipeline.

→ **[CLI guide](./metadata-cli-guide.md)** for a step-by-step walkthrough, and the **[CLI reference](./metadata-cli-reference.md)** for flags, exit codes, and non-interactive use.

### Which should I pick?

Use the **web wizard** if you prefer a point-and-click interface. Use the **CLI** if your data is already in a local folder, or you need to run metadata generation unattended (in a script, on a schedule, or on a remote machine).

## What you'll get

Either path produces a self-contained Psych-DS project folder:

```
your-project/
├── data/                       your data files, in Psych-DS compliant CSV form
│   └── raw/                     your original files, untouched
├── dataset_description.json    the generated metadata
├── README.md                   placeholder for a human-readable description
└── CHANGES.md                  placeholder for a changelog
```

Both tools accept jsPsych data as CSV, JSON, or JSON-Lines (`.jsonl`), and convert JSON/JSONL to CSV so the Psych-DS validator can read it. Your originals are always preserved under `data/raw/`.
