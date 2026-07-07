---
title: What is DataPipe?
description: Born-open data collection — send jsPsych data straight to an OSF project, with no server to maintain.
tags:
- Data
- Method
---

# What is DataPipe?

[DataPipe](https://pipe.jspsych.org) is a **free, open-source service** that sends data from any online experiment directly to the [Open Science Framework](https://osf.io) (OSF). No server setup, no download step. DataPipe is built by the [jsPsych](https://www.jspsych.org) team.

:::tip Full documentation

These pages cover the essentials so DataPipe sits alongside the [Psych-DS metadata](./metadata-what-is-psych-ds.md) tools here. The complete, always-current DataPipe documentation lives at **[pipe.jspsych.org](https://pipe.jspsych.org)**.

:::

## How it works

Three steps to start collecting data:

1. **Create an OSF project** and link your OSF account to DataPipe.
2. **Set up an experiment on DataPipe** and add a few lines of code to your study to send data through the API.
3. **Activate data collection.** Participant data goes straight to your OSF project as files — no downloads, no manual transfers.

Ready to start? Head to the [Getting started guide](./datapipe-getting-started.md).

## Sending data is a few lines of code

Using jsPsych? One trial saves all your data:

```javascript title="experiment.html"
// Save data with the jsPsych pipe plugin
const save_data = {
  type: jsPsychPipe,
  action: "save",
  experiment_id: "your_id",
  filename: filename,
  data_string: () => jsPsych.data.get().csv()
};
```

Not using jsPsych? A single fetch call is all you need:

```javascript title="experiment.js"
// Send data with a fetch request
fetch(url, {
  method: "POST",
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    experimentID: "your_id",
    filename: "subject01.csv",
    data: dataAsString
  })
});
```

## Features

### Born-open data collection

DataPipe sends experiment data directly to a public repository as it is collected, making openness the default rather than an afterthought. Read more about the rationale and design in [*Behavior Research Methods*](https://doi.org/10.3758/s13428-023-02161-x). If you use DataPipe in your research, we'd appreciate a citation!

### Multiple data formats

Send CSV, JSON, or base64-encoded files like audio and video recordings. DataPipe handles decoding and storage automatically.

### Built-in safeguards

Data validation, session limits, and required field checks protect your OSF project from malformed or malicious submissions.

### Condition assignment

Automatically cycle through experimental conditions with balanced assignment, no server-side code required.

### Psych-DS metadata

Optionally generate machine-readable, [Psych-DS](https://psychds-docs.readthedocs.io/en/latest/)-compliant metadata for your dataset, updated automatically as data comes in. See the [DataPipe metadata page](./datapipe-metadata.md) for what DataPipe produces, or [What is Psych-DS?](./metadata-what-is-psych-ds.md) for the standard itself.
