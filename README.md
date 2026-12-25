<h1 align="center">Brad Ross</h1>

<p align="center">
  <b>I build AI prototypes, then build the tools that prove whether they work.</b><br>
  Software engineer · Greer, South Carolina
</p>

<p align="center">
  <img alt="Rust" src="https://img.shields.io/badge/Rust-egui-b7410e?style=flat-square&logo=rust&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-agents%20%26%20evals-3776ab?style=flat-square&logo=python&logoColor=white">
  <img alt="Ollama" src="https://img.shields.io/badge/Ollama-local%20models-222222?style=flat-square">
  <img alt="AWS" src="https://img.shields.io/badge/AWS-data%20%26%20analytics-ff9900?style=flat-square">
</p>

---

Most AI demos stop at "it answered". I care about what comes after: 
if the eval can be trusted, whether the right passage
reached the model and which steps can be improved. Everything here runs on a laptop with local
models, and every prototype ships with evals tied to a business outcome.

## The toolkit

Four desktop apps in Rust. A project writes plain event files; the tools
read them. No server, no account.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/bross1207/ai-evals-runboard">
        <img src="https://raw.githubusercontent.com/bross1207/ai-evals-runboard/main/assets/runboard.png" alt="Runboard">
      </a>
      <h3><a href="https://github.com/bross1207/ai-evals-runboard">Runboard</a></h3>
      <b>What happened in this run?</b><br>
      Every step, prompt, cost and eval case of an agent run, with run
      comparison and a prompt lab.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/bross1207/eval-workbench">
        <img src="https://raw.githubusercontent.com/bross1207/eval-workbench/main/docs/matrix.png" alt="Eval Workbench">
      </a>
      <h3><a href="https://github.com/bross1207/eval-workbench">Eval Workbench</a></h3>
      <b>Can I trust the eval?</b><br>
      Which cases are stable, flaky or broken over time, and whether my
      own grades agree with the eval's.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/bross1207/retrieval-inspector">
        <img src="https://raw.githubusercontent.com/bross1207/retrieval-inspector/main/docs/query.png" alt="Retrieval Inspector">
      </a>
      <h3><a href="https://github.com/bross1207/retrieval-inspector">Retrieval Inspector</a></h3>
      <b>Why did the right passage miss?</b><br>
      One question taken apart: keyword ranking, vector ranking, fusion,
      and what reached the model.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/bross1207/ollama-usage-monitor">
        <img src="https://raw.githubusercontent.com/bross1207/ollama-usage-monitor/main/assets/ollama-dash.png" alt="Ollama Usage Monitor">
      </a>
      <h3><a href="https://github.com/bross1207/ollama-usage-monitor">Ollama Usage Monitor</a></h3>
      <b>What is the model costing me?</b><br>
      Near-real-time token throughput and resource use for local models.
    </td>
  </tr>
</table>

## The prototypes they were built for

| Project | The problem | What makes it hard |
|---|---|---|
| **[Quality Investigator Agent](https://github.com/bross1207/quality-investigator-agent)** | Investigate vehicle quality questions from public NHTSA complaints and recalls | Every claim in the brief must cite real records, or the brief is rejected |
| **[Messy Document Retrieval](https://github.com/bross1207/messy-document-retrieval)** | Answer questions from scanned, superseded and access-restricted documents | Knowing when the documents do not contain the answer |
| **[Invoice Extraction Prototype](https://github.com/bross1207/invoice-extraction-prototype)** | Pull structured data out of invoices with a local model | Field-by-field accuracy, not "looks about right" |

## How I work

- **Evals before opinions.** Each prototype defines its business outcomes first, then one eval per outcome.
- **Local first.** If it runs on a laptop with an open model, it can run anywhere.
- **Show the failure.** A tool that only reports a score hides the interesting part.

## Personal Fun

Built because I wanted them.

- **[Wind Turbine Monitor](https://github.com/bross1207/wind-turbine-monitor)**: live sensor charts for a simulated wind turbine in egui, with a sample interval you can change while it runs.
- **[Garmin History Tracker](https://github.com/bross1207/garmin-history-tracker)**: my own health and fitness stats pulled from Garmin into SQLite, on one dashboard.
- **[Iced Widget Demo](https://github.com/bross1207/Iced-widget-demo)**: Iced Rust UI Framework working widget gallery.
- **[Iced Markdown Editor](https://github.com/bross1207/markdown-editor)**: Full Markdown editor with syntax highlighting and preview.
- **[eGUI Gallery App](https://github.com/bross1207/egui-gallery-app)**: Rust desktop app demonstrating eGUI widgets and capabilities.

---

<p align="center">
  <a href="https://www.linkedin.com/in/brad-r-59a1767/">LinkedIn</a> ·
  <a href="mailto:bradsross@icloud.com">Email</a>
</p>
