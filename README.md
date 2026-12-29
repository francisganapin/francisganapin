![Francis Ganapin — Building a RAG assistant for logistics. Python, Django, SQL and Power BI.](./ganapin.svg)

Hi, I’m Francis. I build management systems and take on small freelance projects with **Django** and **Power BI**. Right now, I’m learning **retrieval-augmented generation (RAG)** by building a logistics assistant.

## Gym and library systems

<p align="center">
  <a href="https://github.com/francisganapin/Gym-System-7-13-2024"><img src="./gym.svg" width="49%" alt="Open the gym management system built with Python and PyQt6"></a>
  <a href="https://github.com/francisganapin/libraryDjango"><img src="./library.svg" width="49%" alt="Open the library management API built with Django REST Framework"></a>
</p>

**[Gym management](https://github.com/francisganapin/Gym-System-7-13-2024)** · I built this desktop app after seeing small gyms in the Philippines track subscriptions in notebooks. Staff can look up a member, check when their plan expires, and see who checked in today. I also work with [gym management in Django](https://github.com/francisganapin/gym-management-system-django).

**[Library management](https://github.com/francisganapin/libraryDjango)** · I use Django REST Framework to work with book and author records. The API lets readers search by title, author, edition, or publication year. A Django command imports author records from CSV.

## Power BI and data projects

I build **Power BI dashboards** for small freelance projects. I like starting with the question a report needs to answer, such as which products drove a change in monthly sales.

I also built a [Python and SQLite data warehouse](https://github.com/francisganapin/medallion-data-warehouse-etl) that turns six CRM and ERP exports into clean tables for sales charts, customer segmentation, and forecasting.

## Inside my logistics assistant

A shipping policy can tell you how to file a claim. A shipment record can tell you where your parcel is. I’m working on how the assistant chooses the right source for each question.

Open a sample question to see what happens behind the scenes.

<details>
<summary><strong>My package arrived damaged. What photos do I need?</strong></summary>

**Policy search · RAG**

The app compares the question with sections of my shipping policies using cosine similarity. It sends the five closest matches to a local language model and shows the retrieved sources alongside the answer.

In my sample policy, the customer needs three photos — the shipping label, the damaged packaging, and the item inside.

</details>

<details>
<summary><strong>Where is my parcel, TRK12345?</strong></summary>

**Shipment tracking · Database lookup**

The router recognizes the tracking number and asks the tracking tool for a matching shipment. The model gets the lookup result so it can explain the recorded status. For this step, the tracking number must match exactly, ignoring letter case.

</details>

<details>
<summary><strong>Magkano ang shipping from Manila to Cebu? What if it weighs 5 kg?</strong></summary>

**Shipping quote · Session memory and a pricing calculator**

If the customer gives the route in one message and the weight in the next, the app can carry those details across turns. The pricing tool calculates the fee, and the interface displays the quote separately from the model’s reply.

</details>

## What I’m studying

- **Retrieval quality** — Can semantic embeddings find the right policy when a customer says “broken box” and the document says “damaged packaging”?
- **RAG-Sequence and RAG-Token** — How does scoring a whole answer against each document compare with combining predictions one token at a time?

[Browse my repositories →](https://github.com/francisganapin?tab=repositories)
