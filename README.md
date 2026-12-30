<p align="center">
  <img src="./assets/jaydeep.png" width="100%" alt="Jaydeep Singh Galhotra — Applied AI Engineer and Python Backend Developer">
</p>

<p align="center">
  <a href="mailto:jaydeepsingh.work@gmail.com"><img src="./assets/email.svg" height="36" alt="Email me"></a>
  <a href="https://www.linkedin.com/in/jaydeep-singh-galhotra/"><img src="./assets/linkedin.svg" height="36" alt="LinkedIn"></a>
  <a href="https://github.com/jaydeepsingh2003?tab=repositories"><img src="./assets/repos.svg" height="36" alt="Repositories"></a>
  <a href="https://leetcode.com/u/jaydeepsg/"><img src="./assets/leetcode.svg" height="36" alt="LeetCode"></a>
</p>

I build Python APIs and AI search tools at **Palindrome Labs**. My document assistant finds answers in files you upload, and my search agent looks them up on the web.

**Available immediately** for full-time roles in applied AI, backend engineering, or full-stack development. I’m based in India and open to relocation.

## Selected work

### Document assistant

Ask a question about a file or request a summary. I used retrieval-augmented generation (RAG) for questions because a summary can easily leave out the one detail you need, like an application deadline.

<picture>
  <source media="(max-width: 600px)" srcset="./assets/retrieval-mobile.svg">
  <img src="./assets/retrieval.svg" width="100%" alt="Example with a fictional deadline. When is the application due? The assistant retrieves the passage ‘Applications close on 15 July’ and answers ‘15 July’.">
</picture>

<details>
<summary><strong>How the assistant finds an answer</strong></summary>

1. A user uploads a document and asks a question in Streamlit.
2. The retriever finds relevant passages. For a deadline question, that might be a single sentence in the application instructions.
3. LangChain sends those passages and the question to the OpenAI model. The user sees the answer in the same chat.

</details>

`Python` `LangChain` `OpenAI API` `Streamlit`

### [Kenova · K-NET ↗](https://kenova.net/)

I built the Django backend for document management, loans, and scholarships. I designed the MySQL schema for all three services and used role-based permissions to control who could access administrative features.

`Django` `MySQL` `Bootstrap`

### Web search agent

I connected an Agno agent to DuckDuckGo so it can look up information before answering. Users ask questions and read the model’s replies in a Streamlit chat.

`Python` `Agno` `DuckDuckGo` `Streamlit`

<details>
<summary><strong>More projects</strong> · Wanderlust, LumiPetals, and Cinevexia</summary>

- **Wanderlust** lets guests search listings and check availability. Hosts manage properties through a dashboard I built with Node.js, Express, and MySQL.
- **[LumiPetals ↗](https://www.lumipetals.com/)** lets people personalize interactive invitations for weddings, birthdays, and other celebrations. [Source code](https://github.com/jaydeepsingh2003/LumiPetals)
- **[Cinevexia ↗](https://cinevexia.vercel.app/)** is my experiment in designing a cinema interface for browsing films and TV shows. [Source code](https://github.com/jaydeepsingh2003/cinevexia)

</details>

## What I’m exploring

**Can a reader trace each answer back to the document?** I’m designing a test for my assistant with two sets of questions. One has known answers in the files. The other asks for details the files never mention.

I’ll measure how often the retriever finds the right passage, how often that passage supports the answer, and how often the assistant correctly says it can’t find an answer.

<details>
<summary><strong>My plan for retrieval and permissions</strong></summary>

- Store documents and access permissions in PostgreSQL behind a FastAPI service.
- Limit retrieval to passages the signed-in user can read.
- Show the passages alongside the answer or explain what evidence is missing.
- Use LangGraph to pause for human approval before a tool changes any records.

</details>

## Experience

**Palindrome Labs · Freelance Software Developer**<br>
Jun 2026 – Present · Remote

I build Django REST APIs, optimize MySQL reporting queries, and develop tools for document analysis and web search.

**Kodnest · Python Full Stack Development Intern**<br>
Feb – May 2026 · Remote

I traced API failures through application logs, fixed SQL queries, and wrote unit and integration tests for Python modules.

**Infotact Solutions · Web Development Intern**<br>
Jul – Oct 2025 · Remote

I built reusable React components and Express APIs, connected web applications to language models, and deployed full-stack applications.

## Technical toolkit

| Area | Technologies |
| --- | --- |
| **Languages** | Python, JavaScript, SQL, Java |
| **Applied AI** | LangChain, Agno, OpenAI API, Hugging Face, Streamlit |
| **Backend** | FastAPI, Django, Node.js, Express |
| **Frontend** | React, HTML, CSS, Bootstrap |
| **Data & tools** | MySQL, MongoDB, Git, Docker, Airflow, Vercel |

## Education & recognition

**B.E. in Computer Science and Engineering** · Class of 2026<br>
Tontadarya College of Engineering, Gadag · **8.9/10 CGPA**

- Placed in the **Top 50 at Hack Karnataka** and earned a spot in the state-level **Manthan Business Plan Competition**.
- Earned the [100-question badge on LeetCode](https://leetcode.com/u/jaydeepsg/).
- Completed *AI Infrastructure and Operations Fundamentals* through NVIDIA on Coursera and *Data Structures and Algorithms* through Infosys Springboard.

---

<p align="center">
  <strong>Hiring for an applied AI, Python backend, or full-stack role?</strong><br>
  <a href="mailto:jaydeepsingh.work@gmail.com">jaydeepsingh.work@gmail.com</a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/jaydeep-singh-galhotra/">Connect on LinkedIn ↗</a>
</p>
