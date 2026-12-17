<div align="center">

# Elevate Labs DevOps Internship — Task 5: Host a Static Website with GitHub Pages

**Static HTML5 & CSS3 Deployment via GitHub Pages (`main` Branch Root) with HTTPS & Live Verification**

[![GitHub Pages](https://img.shields.io/badge/Hosting-GitHub_Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white)](https://osmanahmedkhan.github.io/elevate-labs-task-5/)
[![HTML5](https://img.shields.io/badge/Markup-HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/Styling-CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![GitHub](https://img.shields.io/badge/Source-GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/OsmanAhmedKhan/elevate-labs-task-5)

</div>

---

## Executive Summary

This repository implements **Task 5** (labelled `TASK 6` on the assignment sheet and tracked as **Task 5** for the cohort) of the **Elevate Labs DevOps Internship**: deploying a custom-styled static HTML5 and CSS3 website to **GitHub Pages** at zero hosting cost.

- **Live Deployment URL:** [`https://osmanahmedkhan.github.io/elevate-labs-task-5/`](https://osmanahmedkhan.github.io/elevate-labs-task-5/)
- **Source Repository:** [`https://github.com/OsmanAhmedKhan/elevate-labs-task-5`](https://github.com/OsmanAhmedKhan/elevate-labs-task-5)
- **Publishing Configuration:** Deployed from the `main` branch and `/ (root)` directory with **Enforce HTTPS** enabled.

---

## Repository Structure

```text
elevate-labs-task-5/
├── .gitignore
├── README.md
├── index.html
├── styles.css
└── screenshots/
    ├── github-pages-live-site.jpeg
    ├── github-pages-settings.jpeg
    └── local-git-and-http-check.jpeg
```

---

## Deployment Workflow

| Step | Action / Configuration | Outcome |
| :--- | :--- | :--- |
| **1. Author Static Assets** | Created `index.html`, `styles.css`, and `.gitignore` locally | Built a responsive dark-mode landing card using semantic HTML5 and CSS3 |
| **2. Push to GitHub** | `git init -b main`, `git add .`, `git commit`, `git push -u origin main` | Published commit `bb8b7ea` to `OsmanAhmedKhan/elevate-labs-task-5` |
| **3. Enable GitHub Pages** | `Settings` → `Pages` → `Deploy from a branch` (`main` / `/ (root)`) → `Save` | Published live site at [`https://osmanahmedkhan.github.io/elevate-labs-task-5/`](https://osmanahmedkhan.github.io/elevate-labs-task-5/) with HTTPS enforced |
| **4. Live Verification** | Checked rendered page in browser and ran `Invoke-WebRequest` | Confirmed visual rendering and `HTTP 200 OK` response |

---

## Verification Evidence

### 1. Live GitHub Pages Website

![Live GitHub Pages Website](screenshots/github-pages-live-site.jpeg)

### 2. GitHub Pages Settings (`main` / `/ (root)` & Enforce HTTPS)

![GitHub Pages Settings](screenshots/github-pages-settings.jpeg)

### 3. Local Git History & `HTTP 200 OK` Verification

![Local Git History and HTTP 200 OK Verification](screenshots/local-git-and-http-check.jpeg)

---

## Key Static Hosting Concepts Applied

- **GitHub Pages:** Free static site hosting directly from a GitHub repository; serves `index.html` by default over HTTPS without managing a server.
- **Static vs. Dynamic Apps:** Hosts static assets (HTML, CSS, client-side JavaScript) only—cannot run server-side backends (Node.js, Python, PHP) or databases directly.
- **Updates & Deletion:** Pushing new commits to `main` automatically rebuilds and updates the live site; deleting the repository permanently takes down the hosted site.
- **Custom Domains:** Supported via `Settings` → `Pages` by configuring DNS (`A`/`AAAA` or `CNAME`) records pointing to GitHub Pages.

---

<div align="center">

<b>O S M A N &nbsp; A H M E D &nbsp; K H A N</b><br />
<sub>Software Development &nbsp;·&nbsp; Cloud Systems &nbsp;·&nbsp; AI &amp; ML</sub>

<p align="center">
  <a href="https://osmankhan.pages.dev"><img src="https://img.shields.io/badge/PORTFOLIO-osmankhan.pages.dev-2563EB?style=for-the-badge&labelColor=0D1117&logo=cloudflare&logoColor=white" alt="Portfolio" /></a>
  <a href="https://github.com/OsmanAhmedKhan"><img src="https://img.shields.io/badge/GITHUB-OsmanAhmedKhan-24292F?style=for-the-badge&labelColor=0D1117&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://linkedin.com/in/osman-ahmedkhan"><img src="https://img.shields.io/badge/LINKEDIN-osman--ahmedkhan-0A66C2?style=for-the-badge&labelColor=0D1117&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://ko-fi.com/osmanahmedkhan"><img src="https://img.shields.io/badge/KO--FI-SUPPORT_MY_WORK-FF5E5B?style=for-the-badge&labelColor=0D1117&logo=ko-fi&logoColor=white" alt="Ko-Fi" /></a>
</p>

<p align="center">
  <sub><a href="https://osmankhan.pages.dev">🌐 Portfolio</a> &nbsp;•&nbsp; <a href="https://linkedin.com/in/osman-ahmedkhan">💼 Experience</a> &nbsp;•&nbsp; <a href="mailto:osmanahkhan@gmail.com">✉️ Contact</a> &nbsp;•&nbsp; <a href="https://ko-fi.com/osmanahmedkhan">☕ Support</a></sub>
</p>

<p align="center">
  <a href="https://osmankhan.pages.dev"><img src="https://img.shields.io/badge/DESIGNED_%26_ENGINEERED_BY-OSMAN_AHMED_KHAN-0D1117?style=flat-square&labelColor=161B22&logo=github&logoColor=white" alt="Author" /></a>
  <img src="https://img.shields.io/badge/RIGHTS-ALL_RIGHTS_RESERVED-0D1117?style=flat-square&labelColor=161B22" alt="Rights" />
</p>

</div>