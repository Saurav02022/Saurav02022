# Saurav Kumar, Applied AI Engineer

Software engineer in Mumbai, India, working on LLM evaluation, RAG and AI agents. I took an AI reviewer from 52% to 81% agreement with teachers, then built the release gate that blocks any change dropping it below 78%.

[Portfolio](https://saurav02022.github.io) | [LinkedIn](https://linkedin.com/in/saurav02022) | [X](https://x.com/saurav02022) | [Email](mailto:sk729584@gmail.com)

## Now: Software Engineer at Shikha Learning Labs

Mumbai, since November 2024. [Shikha](https://shikha.ai) is an EdTech initiative of the Shantilal Shanghvi Foundation. Our products are used across 117 schools, and I'm the only engineer on 4 of the 10.

- **AI reviewer:** takes the first pass on 5,200+ student submissions a month. Agreement with teachers went from 52% to 81% on a 1,400-submission evaluation set, cutting first-pass review work by 64%.
- **Release gate:** any prompt or model change is blocked when agreement falls below 78% or the teacher override rate crosses 18%.
- **Classroom audio feedback:** FastAPI workers and Redis queues handle 430+ recordings a week for 215 teachers. A mentor's review of one class went from about 60 minutes to 5-10.
- **LLM cost:** cut repeat spend by 38% by caching results on the scores, prompt version and model.
- **Platform:** moved nine backend domains onto async PostgreSQL, turning a course import of about 160 sequential calls into one bulk write. Brought the live GCP setup under Terraform with no downtime, then built nine CI/CD pipelines so every service deploys the same way.
- **Access control:** moved user roles and permissions into the login token, which removed a cross-region lookup from every request and closed access gaps found in an audit.
- **One typed frontend:** merged separate apps into one Next.js monorepo with an API client generated from the backend, so a backend change that breaks the frontend fails CI.
- **Faster courses:** cut course loading from 8-12 queries to one, with a test that fails if a second query ever comes back.
- **Deploys:** moved 12 projects to GitHub Actions, so six engineers ship from one paid Vercel seat. That saves about $1,200 a year.
- **Android app:** built the app for Sakhee, our AI teacher coach, on my own in React Native and shipped it to the [Play Store](https://play.google.com/store/apps/details?id=com.sakhee).
- **Offline-safe recording:** built for 50 rural schools, so class audio isn't lost when the internet drops. Also found and fixed a silent bug that deleted recordings on Android before they were ever uploaded.

**Working with people:** I work directly with our founder, CTO, product manager and designer on what to build, and have mentored two interns and a junior engineer.

Colleagues have published two peer-reviewed papers on the platform: [CELDA 2025](https://doi.org/10.33965/celda2025_202509l042) and [Springer CCIS 2026](https://doi.org/10.1007/978-3-032-29791-4_25). They wrote the papers. My part is the engineering.

## Selected projects

| Project | What it does | Worth looking at |
| --- | --- | --- |
| [customer-pulse](https://github.com/Saurav02022/customer-pulse) | Reads a customer's history and says whether anything needs doing now, with every AI statement linked to its source note | Tested on 22 cases, three times each: 63 of 66 runs passed, and [the misses are written up](https://github.com/Saurav02022/customer-pulse/blob/main/docs/AI_EVALUATION_RESULTS.md). It followed none of the instructions I hid in the notes |
| [claims-processing-system](https://github.com/Saurav02022/claims-processing-system) | Decides what each line of a health insurance claim should pay, and why | Payout rules are plain Python, separate from the web framework. 74 tests, 64 of which need no database |
| [rto-shield](https://github.com/Saurav02022/rto-shield) | Confirms a cash-on-delivery order with an AI voice call before it ships | Repeated webhooks for the same call can't ship a second parcel. 33 tests |
| [Compensation-Hub](https://github.com/Saurav02022/Compensation-Hub) | Answers pay questions in plain English over a 10,000-employee dataset | The model writes SQL, but it only runs after a parser checks it, and only read-only |
| [ai-interview](https://github.com/Saurav02022/ai-interview) | Mock interviews over video, with transcripts and written feedback | A repeated payment message never pays the interviewer twice |
| [resume-builder](https://github.com/Saurav02022/resume-builder) | Tailors a resume to one job and shows every change side by side | The model has to fill a fixed schema, or the call fails. Same resume and job, same rewrite |

## Before this

**Full Stack Developer at Nuveb**, May 2023 to September 2024. A video platform for creators.

- Built the creator portal used by 10,000+ creators: upload, publishing, scheduling and earnings.
- Cut load time on key pages from 8.5 to 2.5 seconds for 50,000+ monthly users.

**Open source:** mentored 41 contributors at Social Summer of Code 2026, and had two pull requests merged into AlgoFi during Social Winter of Code 2026.

**Education:** MCA, a joint hybrid programme of IIIT Ranchi and IIT Patna for working professionals (2026-2028, alongside my full-time job). Full stack web development, Masai School (2022-2023). B.Sc. Mathematics (Honours), Munger University (2019-2022).

## Tools I use most

LLM evaluation, structured outputs, prompt engineering, RAG, AI agents, LangChain, LangGraph, OpenAI and Gemini APIs, Python, FastAPI, PostgreSQL, SQLAlchemy, Redis, TypeScript, React, Next.js, React Native, Docker, Terraform, GitHub Actions, GCP
