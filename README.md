<img src="./landscape.svg" width="100%" alt="Suman Das — Machine Learning and Data Analytics" />

<p align="center">
  <a href="https://suman-das01.github.io/portfolio/"><strong>Portfolio ↗</strong></a>　 · 　
  <a href="https://www.linkedin.com/in/suman-das-47b64b30a"><strong>LinkedIn ↗</strong></a>　 · 　
  <a href="https://github.com/suman-das01?tab=repositories"><strong>Repositories ↗</strong></a>
</p>

I’m **Suman Das**, a final-year B.Tech student studying AI and machine learning at **Brainware University**. I build prediction tools and dashboards that help people decide what to do next.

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

## Tools I use and practice

<img src="./toolkit.svg" width="100%" alt="Data tools — Python, pandas and SQL. Backend — Flask, Express and MongoDB. Frontend — React, TypeScript and Recharts." />

**Currently exploring** · How precision and recall change when a classifier’s cutoff moves.

<p align="center"><a href="https://www.linkedin.com/in/suman-das-47b64b30a"><strong>Connect on LinkedIn ↗</strong></a>　 · 　<a href="#selected-projects">Back to projects ↑</a></p>
