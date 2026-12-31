<img src="./landscape.svg" width="100%" alt="Suman Das — Machine Learning and Data Analytics" />

<p align="center">
  <a href="https://suman-das01.github.io/portfolio/"><strong>Portfolio ↗</strong></a>　 · 　
  <a href="https://www.linkedin.com/in/suman-das-47b64b30a"><strong>LinkedIn ↗</strong></a>　 · 　
  <a href="https://github.com/suman-das01?tab=repositories"><strong>Repositories ↗</strong></a>
</p>

I’m **Suman Das**, a final-year B.Tech student studying AI and machine learning at **Brainware University**. I build prediction tools and dashboards that help people decide what to do next.

[ML & analytics](#selected-projects)　·　[Vision & recommendations](#vision-and-recommendations)　·　[Software engineering](#software-engineering)　·　[Toolkit](#tools-i-use-and-practice)

## Selected projects

<a href="https://github.com/suman-das01/Customer_Churn_Prediction"><img src="./churn.svg" width="100%" alt="Customer Churn Prediction — predictive modeling for customer retention" /></a>

[**Customer Churn Prediction**](https://github.com/suman-das01/Customer_Churn_Prediction) estimates how likely a telecom customer is to leave.

<details>
<summary><strong>Why does a score of 0.50 trigger a churn flag?</strong></summary>

The Flask app uses logistic regression to turn customer details into a probability. Its `/predict` endpoint returns both the probability and a label. A score of **0.49** gets a label of **0**, while **0.50** gets **1**.

That cutoff is a design choice. Lowering it can catch more customers at risk, but it can also give the retention team more false alarms.

[Read the Flask code](https://github.com/suman-das01/Customer_Churn_Prediction/blob/main/app.py) · [Explore the notebook](https://github.com/suman-das01/Customer_Churn_Prediction/blob/main/churn_analysis.ipynb)

</details>


<a href="https://github.com/suman-das01/neurocloud-analytics"><img src="./cloud.svg" width="100%" alt="NeuroCloud Analytics — real-time dashboard built with React, Express and MongoDB" /></a>

[**NeuroCloud Analytics**](https://github.com/suman-das01/neurocloud-analytics) combines live metrics with Gemini-generated summaries.

<details>
<summary><strong>How does a dashboard stay up to date?</strong></summary>

The dashboard can request a 30-day visitor trend with `GET /analytics/trends?metric=visitors&range=30d`. Socket.IO then lets the server notify connected clients when records change.

The API separates events such as `analytics:updated` and `revenue:created` from a general `dashboard:refresh` notification.

[Explore the API and real-time events](https://github.com/suman-das01/neurocloud-analytics/blob/main/docs/API.md)

</details>


<a href="https://github.com/animesh6532/AGRINEXUS-AI"><img src="./agri.svg" width="100%" alt="AgriNexus AI — team project using React and TypeScript" /></a>

[**AgriNexus AI**](https://github.com/animesh6532/AGRINEXUS-AI) is our team’s project for crop selection, yield estimates and irrigation planning.

<details>
<summary><strong>How can a farmer compare crop suggestions?</strong></summary>

In manual mode, the crop page sends soil nutrients, pH, temperature, humidity and rainfall to the prediction service. The React interface shows a featured recommendation alongside alternatives and lets the farmer compare options.

[Explore the crop interface](https://github.com/animesh6532/AGRINEXUS-AI/blob/main/frontend/src/pages/CropPage.tsx) · [Read the team’s model notes](https://github.com/animesh6532/AGRINEXUS-AI#readme)

</details>

## Vision and recommendations

<a href="https://github.com/suman-das01/ElectroVision-AI"><img src="./vision.svg" width="100%" alt="04 · ElectroVision AI — computer vision with CLIP, BLIP and Flask" /></a>

[**ElectroVision AI**](https://github.com/suman-das01/ElectroVision-AI) turns a product photo into a draft catalog entry with a category, description and search keywords.

<details>
<summary><strong>What can a photo tell us about a product?</strong></summary>

Imagine uploading a photo of headphones. CLIP ranks the available electronics categories. BLIP writes a caption from the image, and the app looks up keywords for the selected category.

The distinction matters when two models look alike. The confidence score refers to the category. Brand and model identification use a separate, optional Gemini request.

[Trace an upload through the Flask endpoint](https://github.com/suman-das01/ElectroVision-AI/blob/main/ElectroVision-AI/backend/app.py)

</details>

<a href="https://github.com/suman-das01/CineAI"><img src="./cinema.svg" width="100%" alt="05 · CineAI — movie discovery with TypeScript, Gemini and TMDB" /></a>

[**CineAI**](https://github.com/suman-das01/CineAI) helps people find a film when they know the mood they want but have no title in mind.

> Try a prompt like “A Bengali mystery for a rainy evening, with a little humour and no horror.”

<details>
<summary><strong>How does the app remember a recommendation?</strong></summary>

The recommendation route passes the prompt, mood, preferred genres and language to Gemini. It extracts movie IDs from the suggestions and stores them with the prompt and a timestamp.

MongoDB keeps the history across sessions. When the app uses its in-memory fallback, restarting the server clears that history.

[Read the recommendation route](https://github.com/suman-das01/CineAI/blob/main/src/server/routes.ts) · [Explore the movie interface](https://github.com/suman-das01/CineAI/blob/main/src/components/movies/AIMatchModal.tsx)

</details>

## Software engineering

<a href="https://github.com/suman-das01/ledger-replay"><img src="./ledger.svg" width="100%" alt="06 · Ledger Replay — simulated transfers using Node.js and SQLite" /></a>

[**Ledger Replay**](https://github.com/suman-das01/ledger-replay) simulates a lost payment confirmation. The customer presses retry. Should the wallet be debited again?

**One test, 20 simultaneous requests.** Each request asks to transfer ₹25 with the same payment key.

| Starting balance | Transfers recorded | Final balance |
| ---: | ---: | ---: |
| ₹1,000 | 1 | ₹975 |

<details>
<summary><strong>How does the server distinguish a retry from a new purchase?</strong></summary>

The client sends an <code>Idempotency-Key</code> with each transfer. The first request creates the transaction and gets HTTP 201. The other 19 receive HTTP 200 for the existing payment. A second purchase uses a new key, even if the amount is identical.

The six tests also cover conflicting requests, reversals, invalid input, competing debits and a retry after a restart.

[Inspect the server](https://github.com/suman-das01/ledger-replay/blob/main/server.js) · [Read the concurrency test](https://github.com/suman-das01/ledger-replay/blob/main/ledger.test.js)

</details>

<a href="https://github.com/suman-das01/patchproof"><img src="./patch.svg" width="100%" alt="07 · PatchProof — changed-line test coverage with Git diff and LCOV" /></a>

[**PatchProof**](https://github.com/suman-das01/patchproof) compares a Git diff with a coverage report to find new lines the tests never ran.

**The ₹99 bug.** Standard shipping becomes free at ₹500. Express shipping should always cost ₹99. What happens if a change accidentally makes express delivery free?

| Demo test suite | Changed lines exercised | Caught the bug? |
| --- | ---: | --- |
| Standard delivery only | 2/3 · 66.7% | No |
| With an express test | 3/3 · 100% | Yes |

<details>
<summary><strong>Does 100% coverage prove the shipping rule works?</strong></summary>

Coverage tells us which lines ran. To check the assertion itself, the demo changes the fee to zero in a temporary copy. The original tests still pass. The new express test fails, catching the change.

[See the regression test](https://github.com/suman-das01/patchproof/blob/main/example/regression.mjs) · [Inspect the mutation check](https://github.com/suman-das01/patchproof/blob/main/example/mutation.mjs)

</details>

## Tools I use and practice

<img src="./toolkit.svg" width="100%" alt="Data tools — Python, pandas and SQL. Backend — Flask, Express and MongoDB. Frontend — React, TypeScript and Recharts." />

**Currently exploring** · How precision and recall change when a classifier’s cutoff moves.

<p align="center"><a href="https://www.linkedin.com/in/suman-das-47b64b30a"><strong>Connect on LinkedIn ↗</strong></a>　 · 　<a href="#selected-projects">Back to projects ↑</a></p>
