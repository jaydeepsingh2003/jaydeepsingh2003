Jaydeep Singh Galhotra

Applied AI Engineer   ·   Python Backend Developer 

Email me   ·   LinkedIn   ·   Repositories   ·   LeetCode 

I build Python backends and AI search tools at Palindrome Labs. My document assistant looks for answers in files people provide. My search agent looks for them on the web.
Open to full-time roles in applied AI, backend engineering, and full-stack development. Based in India, available immediately, and open to relocation.
Selected work
Document assistant
Users can ask a question about a document or request a summary. For questions, I used retrieval-augmented generation (RAG) to give the model relevant passages from the document.
Python LangChain OpenAI Streamlit
How the assistant answers a question
A user asks a question in Streamlit. The retrieval step finds relevant passages, and LangChain passes them to the model alongside the question. The answer appears in the same chat.
For example, if someone asks “When is the application due?”, the useful context is the section on deadlines. A summary of the entire document serves a different purpose and can leave out that one date.

Kenova · K-NET ↗
I built a Django backend for document management, loans, and scholarships. I designed the MySQL schema around those services and used role-based permissions to control access to administrative features.
Django MySQL Bootstrap
Web search agent
I connected an Agno agent to DuckDuckGo so it can search the web before answering a question. Users ask questions and read the model’s response in Streamlit.
Python Agno DuckDuckGo Streamlit
More projects · Wanderlust, LumiPetals, and Cinevexia
Wanderlust lets guests search listings and check availability. Hosts manage properties through a dashboard backed by Node.js, Express, and MySQL.
LumiPetals ↗ is a site for personalized, interactive invitations for weddings, birthdays, and other celebrations.
Cinevexia ↗ is a cinema-themed web project where I explored interface design for entertainment sites.

Experience
Palindrome Labs · Freelance Software Developer
Jun 2026 - Present · Remote
I build Django REST APIs, optimize MySQL reporting queries, and develop AI tools for document analysis and web search.
Kodnest · Python Full Stack Development Intern
Feb 2026 - May 2026 · Remote
I traced API failures through application logs, fixed SQL queries, and wrote unit and integration tests for Python modules.
Infotact Solutions · Web Development Intern
Jul 2025 - Oct 2025 · Remote
I built reusable React components and Express APIs, connected web applications to language models, and deployed full-stack applications.
Technical toolkit
Area
Technologies
Languages
Python, JavaScript, SQL, Java
Applied AI
LangChain, Agno, OpenAI API, Hugging Face, Streamlit
Backend
FastAPI, Django, Node.js, Express
Frontend
React, HTML, CSS, Bootstrap
Data and tools
MySQL, MongoDB, Git, Docker, Airflow, Vercel
What I’m learning
I’m exploring how to evaluate a document assistant. Can a reader trace each answer back to the source? My next project will test this with two sets of questions, one with known answers and one the documents can’t answer.
My plan for retrieval and evaluation
Store documents and access permissions in PostgreSQL behind a FastAPI service.
Search only the passages the signed-in user can access.
Return the answer with supporting passages, or say when the evidence is missing.
Measure how often retrieval finds the right passage and how often the answer matches it.
Use LangGraph to pause for human approval before a tool changes any records.

Education and recognition
B.E. in Computer Science and Engineering · Class of 2026
Tontadarya College of Engineering, Gadag · CGPA 8.9/10
I finished in the Top 50 at Hack Karnataka and was selected for the state-level Manthan Business Plan Competition.
Certifications and problem solving
I completed AI Infrastructure and Operations Fundamentals through NVIDIA on Coursera.
I completed Data Structures and Algorithms through Infosys Springboard.
I earned the 100-question badge on LeetCode.

Hiring for a Python or applied AI role?
jaydeepsingh.work@gmail.com   ·   Connect on LinkedIn ↗ 
