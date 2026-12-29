![Reza Abdollahi — Software Engineering and Applied AI, Penn State Behrend, May 2027](cover.svg)

[**Try Roleboard ↗**](https://roleboard-job-desk.simonabdollahi.chatgpt.site/)　 ·　 [LinkedIn](https://www.linkedin.com/in/ahmad-reza-abdollahi-66148828a/)　 ·　 [Email](mailto:apa6323@psu.edu)　 ·　 [Interactive portfolio ↗](https://rezaabdollahi2002.github.io/)

I build software that helps people check the decisions they make with data. At **Erie Insurance**, I turned data quality rules into automated SAS checks and built a Qlik dashboard for tracking business metrics. At **Penn State Behrend**, I study how neural networks learn.

**B.S. Software Engineering, May 2027**　 /　 Schreyer Honors Scholar　 /　 3.98 GPA

## Selected work

### 01　Roleboard　 /　 [Live demo](https://roleboard-job-desk.simonabdollahi.chatgpt.site/) · [Source](https://github.com/RezaAbdollahi2002/Roleboard) · [Scoring logic](https://github.com/RezaAbdollahi2002/Roleboard/blob/main/web/engine.js)

I wanted to know why a job matched my experience. I built a tool that searches employer boards in parallel, identifies requirements and shows which ones have supporting evidence. The language model can suggest edits and generate interview questions. The scoring logic stays deterministic, and the applicant controls submission.

> **One design decision**　If a posting requires Python and SQL and prefers Kafka, Python alone earns 2 of 5 points. Adding evidence of SQL brings coverage to 4 of 5. Repeating a keyword has no effect. This measures evidence coverage, not hiring odds.

`JavaScript`　`Python`　`OpenRouter`　`Ollama`

### 02　ClockIn　 /　 [Source](https://github.com/RezaAbdollahi2002/ClockIn) · [Calendar implementation](https://github.com/RezaAbdollahi2002/ClockIn/blob/main/front-end/src/components/EmployeeSchedule.jsx)

A scheduling platform in progress. The employee calendar maps shifts to events with daily, weekly and monthly views. I built the application around separate employee and employer workflows.

`React`　`FullCalendar`　`FastAPI`

### 03　Perkie　 /　 Team project

I co-developed a mobile app that recommends which card to use at nearby stores. Location alerts bring up the decision at the point of purchase. AWS services deliver card data, and Gemini handles rewards questions.

`Flutter`　`AWS Lambda`　`API Gateway`　`DynamoDB`　`Gemini`

## Research at Penn State

| Question | My contribution |
| --- | --- |
| Can a network learn with indirect feedback? | Implemented reproducible PyTorch training experiments and logging. Co-authored *IFA: A Viable Alternative for DNN Backpropagation*, accepted for presentation at SEET 2026. |
| How much genomic data can we compress? | Trained a sparse autoencoder to select 5% of roughly 54,000 features in a dataset covering more than 170,000 samples. |
| How should developers choose a language model? | Prepared university question-answer datasets for T5, Llama and BERT-style models and built a selection framework comparing speed, accuracy and resource needs. |

## Explore the interactive edition

The [interactive site](https://rezaabdollahi2002.github.io/) includes a live example of evidence scoring. You can also download [index.html](https://github.com/RezaAbdollahi2002/RezaAbdollahi2002.github.io/blob/main/index.html) and open it locally. No installation or API keys are needed.
