# Job Application Tracker

A self-contained, single-file job application tracker that lets you manage your job search, apply directly to postings, and download tailored resumes — all from one HTML file with zero dependencies.

![Demo](https://img.shields.io/badge/type-Single%20HTML%20File-1A1A2E?style=flat-square) ![License](https://img.shields.io/badge/license-MIT-0F6E56?style=flat-square)

---

## What It Does

- **Tiered job list** — organize roles by priority (Tier 1 / 2 / 3) with match scores and salary ranges
- **One-click apply** — each row links directly to the job posting
- **Embedded resume downloads** — each role has its own tailored resume baked directly into the file as a Base64-encoded DOCX, no external files needed
- **Status tracking** — mark each application as Not Started / Applied / Interview / Offer / Pass, saved automatically to localStorage
- **Live counters** — applied, interview, and offer counts update in real time
- **Fully portable** — one `.html` file, open in any browser, works offline

---

## How to Use

### Demo Version
Open `index.html` in any browser. Everything works out of the box with placeholder data.

### Your Own Version

**Step 1 — Prepare your resumes**

Create a tailored `.docx` resume for each role. Convert each to Base64:

```python
import base64

with open("your_resume.docx", "rb") as f:
    encoded = base64.b64encode(f.read()).decode("utf-8")

print(encoded)
```

**Step 2 — Update the jobs array in index.html**

Find the `const jobs = [...]` block and replace each entry:

```javascript
{
  tier: 1,                          // 1, 2, or 3
  company: 'Company Name',
  role: 'Senior QA Engineer',
  score: '9/10',
  salary: '$100k–$120k',
  applyUrl: 'https://careers.company.com/job/123',
  highlights: 'Remote • Manual testing • API validation'
}
```

**Step 3 — Embed your resumes**

For each job, replace the shared placeholder Base64 string with your specific resume's Base64 string. The download link looks like this:

```html
<a href="data:application/vnd.openxmlformats-officedocument.wordprocessingml.document;base64,YOUR_BASE64_HERE"
   download="YourName_CompanyName.docx"
   class="btn btn-r">↓ Resume</a>
```

**Step 4 — Open and go**

Save the file, open in your browser, and start applying.

---

## Tech Stack

| Layer | What |
|-------|------|
| Structure | Vanilla HTML |
| Styling | Inline CSS (zero dependencies) |
| Logic | Vanilla JavaScript |
| Storage | localStorage (browser-native) |
| Resume embed | Base64 data URIs |
| Resume format | DOCX (generated via docx.js) |

---

## File Size

Each embedded DOCX adds roughly 15–20KB (Base64 encoded). A tracker with 10 roles and 10 unique resumes will be approximately 200–250KB — loads instantly in any browser.

---

## Customization

| What | Where |
|------|-------|
| Tier colors | CSS variables `.tier-lbl`, `tc`, `tb` objects |
| Status options | `<select>` elements in each row |
| Column layout | `<thead>` row and `td` cells |
| Banner text | `.demo-banner` div |
| Counter logic | `counts()` function in the script block |

---

## Why Single-File?

No build tools. No npm. No server. No cloud sync needed. One file you can email to yourself, put on a USB drive, or host on GitHub Pages. Everything — the UI, the logic, the resumes — lives in one place.

---

## License

MIT — use it, fork it, customize it however you want.
