# Interactive Cybersecurity Site

A static website for learning beginner cybersecurity topics, built in 2023 as a University of Calgary group project (Group 38). It has short written lectures on four topics and a multiple-choice quiz for each, plus a combined quiz. It is plain HTML, CSS and JavaScript with no build step.

It's live at https://interactive-cybersecurity-site.vercel.app.

## Contents

**Lectures** (`Lectures/`), grouped by topic:

- Cryptography: the Caesar cipher, monoalphabetic substitution ciphers, and polyalphabetic ciphers
- Hashing: the basics, hashing in more depth, and hashing in everyday use
- Malware: understanding malware and virus detection
- Privacy: understanding privacy, privacy risks, and protecting your privacy

**Quizzes** (`Challenges/Quizzes/`): one quiz per topic and a comprehensive quiz across all four. Each topic quiz draws 20 random questions from a bank of about 60, and the comprehensive quiz draws 80 from about 240. Submitting scores your answers and shows the results on a separate page.

**About** (`About/`): the project's goals, the team, and a citations page.

## Run it locally

The pages use root-relative links (`/Lectures/...`) and the quizzes load ES modules, so opening `index.html` straight from disk will not work. Serve the repository root with any static server, for example:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Structure

```
index.html            Home page
Home/                 Home page styles
Lectures/             topics.html and one folder per topic with its lecture pages
Challenges/           challenges.html and Quizzes/<topic>/ (quiz page, questions.js, script.js, results page)
About/                about.html and Citations/
images/               Site icon
```

Quiz questions live in each quiz's `questions.js` as an exported array, so adding a question means adding an entry there.

## Team

Abdalla Eldoumani, Abdullah Khan, Abdu Rahmann Ben Issa, Ahmed Ibrahim Mohamed Seifeldin Hassan, Ahmed Elshabasi, and Talha Warraich.
