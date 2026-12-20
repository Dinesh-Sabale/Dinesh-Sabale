<h1 align="center">Dinesh Sabale</h1>
<p align="center"><strong>Java Full Stack Developer</strong> · Maharashtra, India</p>

## Professional overview

I’m a 2026 Computer Engineering graduate from Sinhgad Institute of Technology, Lonavala, seeking an **entry-level Java backend or full-stack developer role**. I build REST APIs with **Java and Spring Boot**, connect them to PostgreSQL or MySQL, and use React to build web interfaces.

For my **[Smart AI Interview Coach](https://github.com/Dinesh-Sabale/AI-Powered-Smart-Interview-Coach)**, I integrated the OpenAI API to give candidates feedback on practice answers and used Spring Security with JWT to protect interview sessions. I also built a **[Job Tracker](https://github.com/Dinesh-Sabale/JobTracker)** with Spring Data JPA and Hibernate so users can manage applications and track their progress.

<p align="center">
  <a href="#interview-coach">Interview coach</a> ·
  <a href="#public-code">Public code</a> ·
  <a href="#java-challenge">Java challenge</a> ·
  <a href="https://www.linkedin.com/in/dinesh-sabale-8b25a5257">LinkedIn ↗</a>
</p>

## Interview coach

**[Smart AI Interview Coach](https://github.com/Dinesh-Sabale/AI-Powered-Smart-Interview-Coach)** lets candidates speak or type an answer, get technical feedback and review their speaking pace across practice sessions.

<details>
<summary><strong>🎙️ Follow a spoken answer from the microphone to the database</strong></summary>

1. **React** uses the Web Speech API to turn speech into text. The app uses word count and elapsed time to calculate speaking speed.
2. **Spring Boot** sends the answer to the OpenAI API for feedback on the technical explanation.
3. **PostgreSQL** stores the session so the candidate can revisit it. Spring Security handles authentication with JWTs.

The coach also compares a résumé with a job description to highlight skills worth practising.

</details>

<details>
<summary><strong>🗂️ Explore two more Java projects</strong></summary>

**[Job Tracker](https://github.com/Dinesh-Sabale/JobTracker)** · I built a React dashboard for tracking applications as they move through the hiring process. Spring Boot exposes REST endpoints, and Spring Data JPA saves changes in PostgreSQL.

**[Insurance Claim Management System](https://github.com/Dinesh-Sabale/InsuranceClaimManagement)** · I used Spring MVC to separate claim processing from the JSP views. A Spring JDBC layer reads and writes claim records in MySQL.

</details>

## Public code

| Repository | What to look for |
| --- | --- |
| [Student Management System ↗](https://github.com/Dinesh-Sabale/Student-Management-System) | How a Java console app calculates grades and keeps student records between runs using files. |
| [Simon Game ↗](https://github.com/Dinesh-Sabale/Simon-Game) | How JavaScript checks each move as the sequence grows by one colour per round. |

[Browse all repositories →](https://github.com/Dinesh-Sabale?tab=repositories)

## Java challenge

An interview answer has 75 words and takes 40 seconds. **What does Java print for the speaking speed?**

```java
int words = 75;
int seconds = 40;
double wpm = words * 60 / seconds;
System.out.println(wpm);
```

<details>
<summary><strong>Choose 112.0 or 112.5, then reveal the answer</strong></summary>

**112.0** — Java evaluates the right side first. All three numbers are integers, so division drops the fractional part before Java stores the result as a double.

Use `double wpm = words * 60.0 / seconds;` to keep the decimal and get **112.5**.

</details>

---

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,postgres,mysql,react,js,git,postman&amp;perline=8" alt="Java, Spring, PostgreSQL, MySQL, React, JavaScript, Git and Postman" width="360" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/dinesh-sabale-8b25a5257">Connect on LinkedIn ↗</a>
</p>
