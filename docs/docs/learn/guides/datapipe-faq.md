---
title: DataPipe — FAQ
description: Common questions about DataPipe — cost, data storage, upload failures, validation, limits, and citation.
tags:
- Data
- Method
---

# DataPipe FAQ

## How do I use DataPipe?

Follow our [getting started guide](./datapipe-getting-started.md). In short: create an OSF project, link your OSF account to DataPipe, set up an experiment, and add a few lines of code to your study to send data through DataPipe to the OSF. The easiest way to get started is to sign in to DataPipe with your OSF account, which automatically authorizes DataPipe to write data on your behalf.

## Will DataPipe host my experiment?

No. You need a separate service to host your experiment online (e.g., GitHub Pages, Netlify, or university hosting). DataPipe only handles sending data to the OSF, so you do not need to configure any backend or server components yourself.

[GitHub Pages](https://pages.github.com/) is a free option. Select "project site" and "start from scratch" in their guide.

## Will DataPipe store my data?

Under normal operation, no. DataPipe routes your data to the Open Science Framework but does not keep a copy. Data passes through DataPipe for optional validation and is then sent directly to your OSF project.

The one exception is when an upload to the OSF fails (for example, due to a temporary OSF outage or rate limit). In that case, DataPipe temporarily caches the data so it can retry the upload automatically. Cached data is encrypted at rest, stored for up to one week, and deleted as soon as the upload succeeds. See the question below for details.

## What happens if an upload to the OSF fails?

If the OSF is temporarily unavailable or returns an error, DataPipe will not lose your data. Failed uploads are automatically cached and retried with increasing intervals (starting at one hour, up to 24 hours) for up to five attempts over approximately one week.

Your experiment dashboard will show an orange badge for pending retries or a red badge if all retries have been exhausted. You can expand the queued files panel to see the status of each file, including the reason for failure and the number of retry attempts.

You can also download any cached file directly from the dashboard at any time, so you always have a way to recover your data even if the automatic retries do not succeed.

## How much does it cost?

DataPipe is free to use.

## Why is DataPipe free?

The expensive parts of running an online experiment — hosting files and storing data — are handled by free services like GitHub Pages and the OSF. DataPipe is a lightweight bridge between them, which makes it inexpensive to operate.

## How expensive is it to run DataPipe?

DataPipe is hosted on Google Firebase. Current resource consumption is less than $1 per month. The [jsPsych Open Collective account](https://opencollective.com/jspsych#category-BUDGET) has funding reserves to sustain the service, and we aim to keep costs and available funds transparent so you can judge the service's long-term viability. If you [donate a few dollars](https://opencollective.com/jspsych#category-CONTRIBUTE), you will likely cover the lifetime cost of providing DataPipe to you.

## Who can see the data I collect?

DataPipe does not store or log your data. Once data reaches your OSF project, visibility depends on your OSF settings. If the receiving component is private, only you and your collaborators can see the data. If it is public, anyone can.

## What are the risks of using DataPipe?

There are a few risks to be aware of:

1. **Authorization tokens.** DataPipe needs permission to write to your OSF account. All tokens are stored encrypted. If you sign in with your OSF account, tokens are managed and refreshed automatically. If you use a personal access token instead, create one specifically for DataPipe and revoke it when you are done collecting data.

2. **Fake or spam data.** As with any online experiment, a technically savvy user could submit fabricated data or spam files to your OSF project. DataPipe provides validation rules and session limits to reduce this risk.

3. **Support availability.** DataPipe is not a commercial product with a dedicated support team. However, the [source code is open](https://github.com/jspsych/datapipe) and thoroughly tested, and the service runs on Google Cloud infrastructure.

## How does data validation work?

When enabled, DataPipe checks incoming data before sending it to the OSF. You can validate that files are well-formed JSON or CSV, and you can specify a list of required columns or fields that must be present. For JSON arrays (like jsPsych output), DataPipe checks whether the required fields appear in at least one object across the array.

:::warning

Invalid files are rejected and not sent to the OSF. Rejected data cannot be recovered. This feature is designed to block malicious submissions, not to catch errors in legitimate data.

:::

## How does base64 data collection work?

Base64 data collection lets you send binary files — like audio recordings, video, or images — encoded as base64 strings. DataPipe decodes the string and stores the resulting file in your OSF project. Each request sends one file at a time.

Validation is not currently supported for base64 data, so enabling this feature carries additional risk. We recommend keeping it active only while you are collecting data.

## Is there a limit on how much data I can send?

Yes. DataPipe has a **32 MB limit** on the size of a single request. This limit is enforced by the server infrastructure and cannot be increased. Most experiment data is well under this limit — a typical jsPsych dataset is 50 KB to 5 MB.

If you are using version 0.6.0 or later of the [@jspsych-contrib/plugin-pipe](https://github.com/jspsych/jspsych-contrib/tree/main/packages/plugin-pipe) plugin, request bodies are automatically compressed with gzip before sending. Text data (JSON, CSV) typically compresses by 2–10x, which effectively raises the upload limit to roughly 60–300 MB for most experiment data. Compression is enabled by default and requires no configuration.

Compression is less effective for binary data sent via the base64 endpoint (e.g., video or audio recordings), because binary data does not compress as well as text. If you need to send individual files larger than about 25 MB through the base64 endpoint, they may still exceed the limit even after compression.

If you are sending data without the plugin (e.g., using fetch directly), you can compress the request body yourself using the browser's [CompressionStream API](https://developer.mozilla.org/en-US/docs/Web/API/CompressionStream) and setting the `Content-Encoding: gzip` header. The server will decompress the body automatically.

## How does condition assignment work?

When enabled, DataPipe assigns condition numbers sequentially. It returns a number from 0 to n−1, where n is the number of conditions you configure. For example, with 3 conditions the sequence is 0, 1, 2, 0, 1, 2, and so on. If your design has multiple factors, set n to the total number of unique cells and map each number to the appropriate factor levels in your experiment code.

## How does metadata production work?

When enabled, DataPipe generates a `dataset_description.json` file in your OSF project that describes your dataset and its variables according to the Psych-DS specification, updated automatically as new sessions are uploaded. See the [DataPipe metadata page](./datapipe-metadata.md) for a full description of what is generated and why.

## What is one-click authentication?

One-click authentication lets you sign in to DataPipe with your OSF account. DataPipe then manages your authorization tokens automatically, including refreshing them when they expire. This is the recommended approach for most users.

The alternative is a personal access token, which you create on the OSF and paste into DataPipe. This gives you direct control but requires you to manage the token yourself. Both methods store tokens encrypted.

## How should I cite DataPipe?

If you use DataPipe to collect data, please cite the following paper:

> de Leeuw, J. R. (2024). DataPipe: Born-open data collection for online experiments. *Behavior Research Methods*, 56(3), 2499–2506. [https://doi.org/10.3758/s13428-023-02161-x](https://doi.org/10.3758/s13428-023-02161-x)
