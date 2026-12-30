<p align="center">
  <picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/jaydeep.png"><img src="./assets/jaydeep.svg" width="100%" alt="Jaydeep Singh Galhotra — Applied AI Engineer and Python Backend Developer"></picture>
</p>

<p align="center">
  <a href="mailto:jaydeepsingh.work@gmail.com"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/still/email.svg"><img src="./assets/email.svg" height="36" alt="Email me"></picture></a>
  <a href="https://www.linkedin.com/in/jaydeep-singh-galhotra/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/still/linkedin.svg"><img src="./assets/linkedin.svg" height="36" alt="LinkedIn"></picture></a>
  <a href="https://github.com/jaydeepsingh2003?tab=repositories"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/still/repos.svg"><img src="./assets/repos.svg" height="36" alt="Repositories"></picture></a>
  <a href="https://leetcode.com/u/jaydeepsg/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/still/leetcode.svg"><img src="./assets/leetcode.svg" height="36" alt="LeetCode"></picture></a>
</p>

I build Python APIs and AI search tools at **Palindrome Labs**. My document assistant finds answers in files you upload, and my search agent looks them up on the web.

**Available immediately** for full-time roles in applied AI, backend engineering, or full-stack development. I’m based in India and open to relocation.

## Selected work

<p>
<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 600px)" srcset="./assets/still/retrieval-mobile.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/still/retrieval.svg">
  <source media="(max-width: 600px)" srcset="./assets/retrieval-mobile.svg">
  <img src="./assets/retrieval.svg" width="100%" alt="Document assistant · Python, LangChain, OpenAI API, Streamlit">
</picture>
</p>

**“When is the application due?”** A summary might skip the one date you need. I built a document assistant that lets you choose between a summary and a question about a specific detail.

For questions, I use **retrieval-augmented generation (RAG)**. The retriever searches the uploaded file for relevant passages. LangChain sends those passages and the question to the OpenAI model, then Streamlit displays the answer in the chat.

<p>
<a href="https://kenova.net/"><picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 600px)" srcset="./assets/still/kenova-mobile.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/still/kenova.svg">
  <source media="(max-width: 600px)" srcset="./assets/kenova-mobile.svg">
  <img src="./assets/kenova.svg" width="100%" alt="Kenova · K-NET · Django, MySQL, Bootstrap">
</picture></a>
</p>

At [Kenova ↗](https://kenova.net/), I built the **Django backend** and designed the MySQL schema for document management, loans, and scholarships. I used role-based permissions to limit access to administrative features.

<p>
<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 600px)" srcset="./assets/still/search-mobile.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/still/search.svg">
  <source media="(max-width: 600px)" srcset="./assets/search-mobile.svg">
  <img src="./assets/search.svg" width="100%" alt="Web search agent · Python, Agno, DuckDuckGo, Streamlit">
</picture>
</p>

What if the answer is on the web? I connected **Agno** to **DuckDuckGo** so the agent can search before it replies. The user asks a question and reads the answer in the same Streamlit chat.

## More web projects

<picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/gallery.png"><img src="./assets/gallery.svg" width="100%" alt="Three miniature scenes representing Wanderlust, LumiPetals, and Cinevexia"></picture>

**Wanderlust** · Property rentals<br>
Guests can search listings and check availability. I built a host dashboard with Node.js, Express, and MySQL so owners can manage their properties.

**[LumiPetals ↗](https://www.lumipetals.com/)** · Interactive invitations · [View code](https://github.com/jaydeepsingh2003/LumiPetals)<br>
I built a site where people can personalize invitations for weddings, birthdays, and other celebrations.

**[Cinevexia ↗](https://cinevexia.vercel.app/)** · Film and TV discovery · [View code](https://github.com/jaydeepsingh2003/cinevexia)<br>
I explored how to help viewers browse films and TV shows through a cinema-inspired interface.

## Can the assistant back up its answer?

My next experiment starts with the same deadline question and two different documents. Here’s how I’d expect the assistant to respond in each case.

<p>
<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 600px)" srcset="./assets/still/test-cases-mobile.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/still/test-cases.svg">
  <source media="(max-width: 600px)" srcset="./assets/test-cases-mobile.svg">
  <img src="./assets/test-cases.svg" width="100%" alt="Planned test with fictional examples. If the document says applications close on 15 July, the answer should be 15 July. If it only explains how to apply, the assistant should say no deadline is given.">
</picture>
</p>

**What I’ll measure** · How often retrieval finds the right passage, how often the passage supports the answer, and how often the assistant recognizes that the answer is missing.

**How I’ll handle access** · I plan to store documents and permissions in PostgreSQL and use FastAPI to restrict searches to passages the signed-in user can read. Each answer will show its supporting passages. If a tool needs to change a record, LangGraph will pause for human approval.

## Experience

<p>
<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 600px)" srcset="./assets/still/experience-mobile.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/still/experience.svg">
  <source media="(max-width: 600px)" srcset="./assets/experience-mobile.svg">
  <img src="./assets/experience.svg" width="100%" alt="Palindrome Labs · Freelance Software Developer, Jun 2026 – Present, remote. I build Django REST APIs, tune MySQL reporting queries, and develop tools for document analysis and web search. Kodnest · Python Full Stack Development Intern, Feb – May 2026, remote. I traced API failures through logs, fixed SQL queries, and wrote unit and integration tests for Python modules. Infotact Solutions · Web Development Intern, Jul – Oct 2025, remote. I built React components and Express APIs, integrated language models, and deployed full-stack applications.">
</picture>
</p>

## Technical toolkit

<p>
<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 600px)" srcset="./assets/still/toolkit-mobile.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/still/toolkit.svg">
  <source media="(max-width: 600px)" srcset="./assets/toolkit-mobile.svg">
  <img src="./assets/toolkit.svg" width="100%" alt="Languages — Python, JavaScript, SQL, Java. Applied AI — LangChain, Agno, OpenAI API, Hugging Face, Streamlit. Backend — FastAPI, Django, Node.js, Express. Frontend — React, HTML, CSS, Bootstrap. Data &amp; tools — MySQL, MongoDB, Git, Docker, Airflow, Vercel">
</picture>
</p>

## Education &amp; recognition

<p>
<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 600px)" srcset="./assets/still/milestones-mobile.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/still/milestones.svg">
  <source media="(max-width: 600px)" srcset="./assets/milestones-mobile.svg">
  <img src="./assets/milestones.svg" width="100%" alt="8.9/10 CGPA, Top 50 at Hack Karnataka, and the LeetCode 100-question badge.">
</picture>
</p>

**B.E. in Computer Science and Engineering** · Class of 2026<br>
Tontadarya College of Engineering, Gadag

I was also selected for the state-level **Manthan Business Plan Competition**.

**Certifications**

- **NVIDIA** via Coursera · AI Infrastructure and Operations Fundamentals
- **Infosys Springboard** · Data Structures and Algorithms

<p>
<a href="mailto:jaydeepsingh.work@gmail.com"><picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 600px)" srcset="./assets/still/contact-mobile.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/still/contact.svg">
  <source media="(max-width: 600px)" srcset="./assets/contact-mobile.svg">
  <img src="./assets/contact.svg" width="100%" alt="Let’s work together. Available immediately in India and open to relocation.">
</picture></a>
</p>

<p align="center">
  <a href="mailto:jaydeepsingh.work@gmail.com"><strong>jaydeepsingh.work@gmail.com</strong></a><br>
  <a href="https://www.linkedin.com/in/jaydeep-singh-galhotra/">LinkedIn ↗</a> &nbsp; · &nbsp;
  <a href="https://leetcode.com/u/jaydeepsg/">LeetCode ↗</a>
</p>

<picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/still/end.svg"><img src="./assets/end.svg" width="100%" alt="Closing code mark"></picture>
