Company search
Thank you for applying to FileSure. This is your take-home project: one task, about 3 hours.

FileSure (filesure.in) holds the official records of every Indian company and LLP: master data, directors, financials, filings and the original MCA documents. A small team builds it with the best AI tools available.

Use AI. We expect it. Claude, ChatGPT, Cursor, Copilot, anything you like. We are not testing whether you can work without AI. We are testing how well you work with it: how you prompt it, how you check it, and what you make with it.

There is one task. It takes about 3 hours. Send everything from the Send your work tab by Friday, 1 January at 11:59 pm India time.
The task: build a company search
People rarely type a company’s name the way it’s registered. Build a search page over our list of 600 made-up companies that finds the right one anyway. It should:
- Find companies by name, old name or company number, even with a spelling mistake
- Show enough to tell two similar companies apart
- Filter by state and status
- Make it clear when nothing matches, and what to try next
Download the company list (CSV)

Then put the page online on any free host (GitHub Pages, Vercel, Netlify, …).

How we assess the project. AI steering 35 points, system architecture 20, functionality 20, presentation 15 and design 10. We use automated checks and AI to assess submissions and rank qualified projects for interview slots. Design it as if it were going live on filesure.in tomorrow, for CAs, lawyers and business owners. We will judge:
- How clear and pleasant it is to use, the first time, with no instructions
- Layout, typography, spacing and colour
- How it looks and works on a phone as well as on a laptop
- What it shows when the input is empty, wrong, or very long
What to send
1. Live link to the page. It must open for anyone, without signing in.
2. Code repository. A public GitHub link, with all your code pushed.
3. Your full AI chats. Every conversation you had with AI for this task, unedited. We read them to see how you prompt. For Claude.ai or ChatGPT, share links to the chats, and also save each chat as a Markdown file (.md) in a folder named ai-chats in your repository. Use a chat-export browser extension: it saves the whole chat as Markdown in one click. We need Markdown, not PDF or screenshots. Open the file and check it shows your own messages in full. Don’t ask the AI to write out the chat for you: that is a rewrite, not the chat. We can’t always open share links, and a chat we can’t read counts as not sent. For Claude Code, Cursor or another editor, export the chat history into that same folder.
4. A video where you show us your project, as you would in a live interview. About 5 minutes, 10 at most. How to make it is just below.
Without the AI chats and the video, the project is not reviewed.
The video: show us your project, as you would in a live interview
Imagine we are sitting across from you and we say, “Show us what you built.” Share your screen, turn your camera on, and talk us through it. About 5 minutes is enough, 10 at most.

We’d like to hear the story of your project:
- What you built. Open the page and use it, the way a customer would.
- How the parts connect. Trace one example from input to result. What could go wrong and how would you check it? You can use AI throughout. You don’t need to write or explain individual lines of code.
- The decisions you made. What did you choose, and why? What did you decide against?
- How you steered the AI. What did you ask for, and where did you have to change its direction?
- What the AI got wrong. Show us a real example.
- How you fixed it. How did you notice, and what did you do?
Talk to us, don’t read to us. In an interview you wouldn’t read your answers from a page, so please don’t do it here, and don’t ask AI to write a script. A few points on paper are fine. So are pauses, small mistakes and simple English. You built this, so nobody can explain it better than you.

If you read from a script, we can’t take your project forward, because we can’t tell what you understand.
The next round: live, with your AI tools
If we shortlist you, we meet for 30 minutes on a video call. You share your screen, and we ask you to change something in your own page, live, using whatever AI tools you like, while you talk us through it.
What we look at
- Does it work? We’ll search for misspelt names, old names and near-twins.
- Is it well designed? Would a first-time visitor understand it and enjoy it?
- How do you prompt? Clear asks, good context, steering the AI when it goes wrong, not just accepting its first answer.
- Do you understand what you built? Can you explain it simply?
This is a high-value opportunity, and I recommend we approach it strategically rather than simply building a basic search bar.

FileSure is specifically evaluating how well you use AI, understand the generated code, identify mistakes and improve the final product. So our goal should be to build something that looks like a real, production-quality FileSure feature, not a college mini-project.
My recommended approach
We'll build the project with:
Component	Recommendation
Frontend	HTML, CSS, JavaScript
Data	Provided 600-company CSV
Search	Fuzzy matching + exact matching
Search fields	Company name, previous name, CIN/LLPIN
Filters	State and company status
UI	Professional, responsive dashboard
Hosting	GitHub Pages
Repository	Public GitHub repository
AI documentation	Complete, unedited conversations in ai-chats/
Demo	5-minute screen recording with camera
Features that can make our submission stand out
1. Smart search: Find a company even when the user misspells its name.
2. Previous names: Search using a company's former registered name.
3. Company identification: Display CIN/LLPIN, state, status and other available details.
4. Similar companies: Make it easy to distinguish companies with nearly identical names.
5. Smart empty states: Suggest corrections or alternative search terms when nothing matches.
6. Responsive design: Excellent experience on both desktop and mobile.
7. Professional UI: Clean typography, thoughtful spacing, subtle interactions and a trustworthy business-oriented appearance.
How we'll work
I suggest we complete this in stages:
- Stage 1: Download and understand the CSV structure.
- Stage 2: Design the search architecture and matching logic.
- Stage 3: Build the complete frontend and functionality.
- Stage 4: Test spelling mistakes, old names, similar companies, empty inputs and long queries.
- Stage 5: Deploy through GitHub Pages.
- Stage 6: Prepare the repository, AI chat exports and video demonstration.
One important thing: We should preserve our actual AI conversations from the beginning. FileSure explicitly requires unedited chat exports, so we must not try to recreate them later.

My recommendation is to aim for a submission that scores strongly across all five assessment categories, particularly AI steering (35 points) and architecture (20 points).

Let's build this step by step, starting with the actual CSV file. I'll guide you through each step, provide complete code where appropriate, and explain the important decisions so you can confidently demonstrate the project in the interview.

companies.csvSpreadsheet
This is the csv file. Give steps in one go to complete the tasks
Worked for 34s
We have the CSV. I've inspected its actual structure, so we can now build the project around the real data rather than making assumptions.

CSV verified
 600 companies

1. Understanding the dataset
Your CSV contains these seven columns:
Column	Purpose
company_number	Unique company identification number
name	Current registered company name
old_name	Previously registered name
state	Registered state
incorporated	Incorporation date
status	Company status
paid_up_capital_inr	Paid-up capital in INR
Important findings:
- 600 company records.
- 90 records have an old company name.
- 10 different states.
- 4 company statuses: Active, Amalgamated, Strike Off and Under Liquidation.
- 424 distinct current company names, meaning some names are repeated.
- No duplicate company numbers.
This means we should not use a basic JavaScript includes() search. We need fuzzy matching and a way to distinguish companies sharing similar names.
2. Technology we'll use
I recommend a lightweight frontend application instead of introducing React, a backend or a database. The dataset has only 600 records, so a client-side application is sufficient.
Technology	Purpose
HTML5	Structure
CSS3	Professional responsive design
JavaScript	Search and filtering
PapaParse	Read CSV
Fuse.js	Fuzzy search
GitHub	Code repository
GitHub Pages	Free hosting
Search strategy: Fuse.js will search across current names, old names and company numbers. We'll combine this with state and status filtering.
3. Complete implementation steps
Follow these steps in order.
Step 1 — Create the GitHub repository
1. Open GitHub – Create repository.
2. Repository name: filesure-company-search
3. Description: Smart company search with fuzzy matching, previous names and filters.
4. Select Public.
5. Select Add a README file.
6. Click Create repository.
Your repository structure will eventually look like this:
filesure-company-search/
│
├── index.html
├── companies.csv
├── README.md
│
└── ai-chats/
    └── chat-export.md
Step 2 — Upload the CSV
1. Open your newly created repository.
2. Click Add file → Upload files.
3. Upload the companies.csv file you provided here.
4. Commit changes.
Make sure it is in the root directory, alongside index.html.
Step 3 — Create the application
1. Open the repository.
2. Click Add file → Create new file.
3. Name the file index.html.
4. Paste the complete code below.
5. Commit changes.
This is the complete application, including the design, fuzzy search, filters, loading state, error handling and responsive layout.

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#102b46">
<title>FileSure | Company Search</title>
<meta name="description" content="Find Indian companies by registered name, former name or company identification number.">

<script src="https://cdnjs.cloudflare.com/ajax/libs/PapaParse/5.4.1/papaparse.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/fuse.js/7.0.0/fuse.min.js"></script>

<style>
:root {
  --navy: #102b46;
  --blue: #2463a5;
  --blue-light: #eaf2fc;
  --ink: #172b40;
  --muted: #718096;
  --border: #e2e8f0;
  --surface: #ffffff;
  --background: #f5f7fa;
  --green: #16734b;
  --red: #b43c3c;
}

* { box-sizing: border-box; }

body {
  margin: 0;
  font-family: Inter, -apple-system, BlinkMacSystemFont,
    "Segoe UI", sans-serif;
  background: var(--background);
  color: var(--ink);
  line-height: 1.5;
}

button, input, select { font: inherit; }

header {
  background: var(--navy);
  color: white;
}

.nav {
  max-width: 1120px;
  margin: auto;
  padding: 18px 24px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.brand {
  display: flex;
  align-items: center;
  gap: 11px;
  font-size: 21px;
  font-weight: 750;
  letter-spacing: -.5px;
}

.brand-icon {
  width: 34px;
  height: 34px;
  border-radius: 9px;
  background: #fff;
  color: var(--navy);
  display: grid;
  place-items: center;
  font-weight: 900;
}

.nav-note {
  font-size: 12px;
  color: #cbd8e6;
}

main {
  max-width: 1120px;
  margin: auto;
  padding: 48px 24px 65px;
}

.eyebrow {
  color: var(--blue);
  font-size: 12px;
  font-weight: 750;
  letter-spacing: 1.5px;
  text-transform: uppercase;
}

h1 {
  font-size: clamp(29px, 4vw, 42px);
  line-height: 1.15;
  letter-spacing: -1.5px;
  margin: 10px 0;
  color: var(--navy);
}

.subtitle {
  color: var(--muted);
  max-width: 620px;
  margin: 0;
  font-size: 15px;
}

.search-panel {
  margin-top: 32px;
  background: white;
  border: 1px solid var(--border);
  border-radius: 15px;
  padding: 24px;
  box-shadow: 0 5px 22px rgba(20, 45, 70, .045);
}

.field-label {
  font-size: 13px;
  font-weight: 700;
  display: block;
  margin-bottom: 9px;
}

.search-wrap {
  display: flex;
  align-items: center;
  border: 1px solid #cbd5e1;
  border-radius: 9px;
  padding: 0 13px;
  min-height: 52px;
  transition: border .2s, box-shadow .2s;
}

.search-wrap:focus-within {
  border-color: var(--blue);
  box-shadow: 0 0 0 3px rgba(36, 99, 165, .12);
}

.search-icon {
  color: var(--muted);
  font-size: 19px;
  margin-right: 10px;
}

.search-wrap input {
  width: 100%;
  border: none;
  outline: none;
  font-size: 15px;
  color: var(--ink);
  background: transparent;
  min-width: 0;
}

.search-wrap input::placeholder { color: #9aa6b5; }

.filters {
  display: grid;
  grid-template-columns: 1fr 1fr auto;
  gap: 14px;
  align-items: end;
  margin-top: 19px;
}

.filter-group label {
  display: block;
  font-size: 12px;
  font-weight: 700;
  margin-bottom: 7px;
}

.filter-group select {
  width: 100%;
  padding: 11px;
  border: 1px solid var(--border);
  border-radius: 8px;
  color: var(--ink);
  background: white;
  outline: none;
  min-height: 42px;
}

.filter-group select:focus {
  border-color: var(--blue);
}

.clear-btn {
  border: 1px solid var(--border);
  background: white;
  color: var(--blue);
  border-radius: 8px;
  padding: 10px 17px;
  cursor: pointer;
  font-weight: 650;
  min-height: 42px;
}

.clear-btn:hover { background: var(--blue-light); }

.helper {
  color: var(--muted);
  font-size: 12px;
  margin-top: 13px;
}

.stats {
  display: flex;
  gap: 12px;
  margin: 25px 0;
  flex-wrap: wrap;
}

.stat {
  background: white;
  border: 1px solid var(--border);
  padding: 12px 17px;
  border-radius: 9px;
  min-width: 135px;
}

.stat strong {
  display: block;
  font-size: 20px;
  color: var(--navy);
}

.stat span {
  font-size: 11px;
  color: var(--muted);
}

.results-heading {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 13px;
}

.results-heading h2 {
  font-size: 17px;
  margin: 0;
  color: var(--navy);
}

.results-count {
  color: var(--muted);
  font-size: 12px;
}

.results {
  display: grid;
  gap: 12px;
}

.company-card {
  background: white;
  border: 1px solid var(--border);
  border-radius: 11px;
  padding: 19px 20px;
  transition: border-color .2s, transform .2s, box-shadow .2s;
}

.company-card:hover {
  border-color: #b4c9e2;
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(20, 45, 70, .06);
}

.card-top {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 15px;
}

.company-name {
  color: var(--navy);
  font-size: 16px;
  font-weight: 730;
  margin: 0;
  overflow-wrap: anywhere;
}

.match-label {
  display: inline-block;
  font-size: 10px;
  font-weight: 650;
  color: var(--blue);
  background: var(--blue-light);
  border-radius: 4px;
  padding: 3px 7px;
  margin-top: 7px;
}

.status {
  padding: 5px 10px;
  border-radius: 20px;
  white-space: nowrap;
  font-size: 11px;
  font-weight: 700;
}

.status.active {
  background: #e6f5ed;
  color: #16734b;
}

.status.strike-off {
  background: #fff0ed;
  color: #ad4638;
}

.status.amalgamated {
  background: #f0edff;
  color: #6651a5;
}

.status.under-liquidation {
  background: #fff4dc;
  color: #936515;
}

.company-number {
  font-size: 12px;
  color: var(--muted);
  margin-top: 7px;
  overflow-wrap: anywhere;
}

.card-details {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 14px;
  border-top: 1px solid #edf0f4;
  margin-top: 15px;
  padding-top: 14px;
}

.detail-label {
  display: block;
  font-size: 10px;
  color: var(--muted);
  margin-bottom: 3px;
}

.detail-value {
  font-size: 12px;
  font-weight: 650;
  overflow-wrap: anywhere;
}

.old-name {
  margin-top: 12px;
  padding: 9px 11px;
  background: #f8fafc;
  border-radius: 6px;
  font-size: 12px;
  overflow-wrap: anywhere;
}

.old-name strong { color: #52657a; }

.empty, .loading, .error {
  background: white;
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 40px 20px;
  text-align: center;
}

.empty-icon {
  font-size: 30px;
  margin-bottom: 8px;
}

.empty h3 {
  color: var(--navy);
  margin: 5px 0;
  font-size: 17px;
}

.empty p, .loading p, .error p {
  color: var(--muted);
  font-size: 13px;
  max-width: 440px;
  margin: 8px auto;
}

.suggestions {
  margin: 14px auto 0;
  padding: 0;
  list-style: none;
  max-width: 450px;
}

.suggestions li { margin: 7px 0; }

.suggestion-btn {
  border: 1px solid var(--border);
  border-radius: 6px;
  background: #f8fafc;
  padding: 7px 12px;
  color: var(--blue);
  cursor: pointer;
  font-size: 12px;
}

.footer {
  text-align: center;
  font-size: 11px;
  color: var(--muted);
  padding-top: 35px;
}

@media (max-width: 650px) {
  main { padding: 34px 15px 45px; }
  .nav { padding: 15px; }
  .nav-note { font-size: 10px; }
  .search-panel { padding: 17px; }
  .filters { grid-template-columns: 1fr 1fr; }
  .clear-btn { grid-column: 1 / -1; }
  .card-details { grid-template-columns: 1fr 1fr; }
  .company-card { padding: 15px; }
  .company-name { font-size: 14px; }
  .status { font-size: 10px; }
  .stat { flex: 1; min-width: 110px; }
}
</style>
</head>

<body>

<header>
  <div class="nav">
    <div class="brand">
      <div class="brand-icon">F</div>
      <span>FileSure</span>
    </div>
    <div class="nav-note">Indian Company Intelligence</div>
  </div>
</header>

<main>
  <div class="eyebrow">Company Registry</div>
  <h1>Find the right company.</h1>
  <p class="subtitle">
    Search registered Indian companies by name, previous name
    or company identification number. Even if you don't spell
    it exactly right.
  </p>

  <section class="search-panel">
    <label class="field-label" for="searchInput">
      Search companies
    </label>

    <div class="search-wrap">
      <span class="search-icon" aria-hidden="true">⌕</span>
      <input
        id="searchInput"
        type="search"
        maxlength="200"
        placeholder="Try a company name, old name or CIN..."
        autocomplete="off"
      >
    </div>

    <div class="filters">
      <div class="filter-group">
        <label for="stateFilter">State</label>
        <select id="stateFilter">
          <option value="">All states</option>
        </select>
      </div>

      <div class="filter-group">
        <label for="statusFilter">Company status</label>
        <select id="statusFilter">
          <option value="">All statuses</option>
        </select>
      </div>

      <button class="clear-btn" id="clearBtn" type="button">
        Clear filters
      </button>
    </div>

    <div class="helper">
      Search example: "Bluepeak", "Everline Foods" or a company number.
    </div>
  </section>

  <section class="stats" aria-label="Registry statistics">
    <div class="stat">
      <strong id="totalCompanies">—</strong>
      <span>Companies indexed</span>
    </div>
    <div class="stat">
      <strong id="activeCompanies">—</strong>
      <span>Active companies</span>
    </div>
    <div class="stat">
      <strong id="statesCount">—</strong>
      <span>States covered</span>
    </div>
  </section>

  <section>
    <div class="results-heading">
      <h2 id="resultsTitle">Company directory</h2>
      <span class="results-count" id="resultsCount"></span>
    </div>
    <div class="results" id="results" aria-live="polite">
      <div class="loading">
        <p>Loading company records...</p>
      </div>
    </div>
  </section>

  <div class="footer">
    FileSure Company Search · Company data provided for this project
  </div>
</main>

<script>
const searchInput = document.getElementById("searchInput");
const stateFilter = document.getElementById("stateFilter");
const statusFilter = document.getElementById("statusFilter");
const clearBtn = document.getElementById("clearBtn");
const results = document.getElementById("results");
const resultsTitle = document.getElementById("resultsTitle");
const resultsCount = document.getElementById("resultsCount");

let companies = [];
let fuse;

function escapeHTML(value) {
  return String(value ?? "").replace(/[&<>"']/g, char => ({
    "&": "&amp;",
    "<": "&lt;",
    ">": "&gt;",
    '"': "&quot;",
    "'": "&#039;"
  })[char]);
}

function formatCapital(value) {
  const amount = Number(value);
  if (!Number.isFinite(amount)) return "Not available";

  return "₹" + amount.toLocaleString("en-IN");
}

function formatDate(value) {
  if (!value) return "Not available";
  const parts = value.split("-");
  if (parts.length !== 3) return value;

  return `${parts[2]}-${parts[1]}-${parts[0]}`;
}

function getStatusClass(status) {
  return String(status).toLowerCase().replace(/\s+/g, "-");
}

async function loadCompanies() {
  try {
    const response = await fetch("./companies.csv");

    if (!response.ok) {
      throw new Error("Could not load the company CSV file.");
    }

    const csvText = await response.text();

    const parsed = Papa.parse(csvText, {
      header: true,
      skipEmptyLines: "greedy",
      transformHeader: header => header.trim()
    });

    if (parsed.errors.length) {
      console.warn("CSV parsing warnings:", parsed.errors);
    }

    companies = parsed.data
      .filter(row =>
        row.company_number &&
        row.name &&
        row.state &&
        row.status
      )
      .map(row => ({
        company_number: row.company_number.trim(),
        name: row.name.trim(),
        old_name: (row.old_name || "").trim(),
        state: row.state.trim(),
        incorporated: (row.incorporated || "").trim(),
        status: row.status.trim(),
        paid_up_capital_inr: row.paid_up_capital_inr
      }));

    if (!companies.length) {
      throw new Error("No valid company records were found.");
    }

    fuse = new Fuse(companies, {
      keys: [
        { name: "company_number", weight: 1.5 },
        { name: "name", weight: 1.3 },
        { name: "old_name", weight: 1.1 }
      ],
      threshold: 0.38,
      ignoreLocation: true,
      minMatchCharLength: 2,
      includeScore: true,
      includeMatches: true
    });

    populateFilters();
    updateStatistics();
    renderResults();

  } catch (error) {
    console.error(error);
    results.innerHTML = `
      <div class="error">
        <h3>Unable to load company records</h3>
        <p>${escapeHTML(error.message)}</p>
        <p>Check that companies.csv is in the same folder as index.html.</p>
        <button class="clear-btn" onclick="loadCompanies()">
          Try again
        </button>
      </div>`;
  }
}

function populateFilters() {
  const states = [...new Set(companies.map(c => c.state))].sort();
  const statuses = [...new Set(companies.map(c => c.status))].sort();

  states.forEach(state => {
    const option = document.createElement("option");
    option.value = state;
    option.textContent = state;
    stateFilter.appendChild(option);
  });

  statuses.forEach(status => {
    const option = document.createElement("option");
    option.value = status;
    option.textContent = status;
    statusFilter.appendChild(option);
  });
}

function updateStatistics() {
  document.getElementById("totalCompanies").textContent =
    companies.length;

  document.getElementById("activeCompanies").textContent =
    companies.filter(c => c.status === "Active").length;

  document.getElementById("statesCount").textContent =
    new Set(companies.map(c => c.state)).size;
}

function getMatchLabel(company, query, matches) {
  const q = query.toLowerCase();

  if (company.company_number.toLowerCase().includes(q)) {
    return "Company number match";
  }

  if (company.name.toLowerCase().includes(q)) {
    return "Registered name match";
  }

  if (company.old_name.toLowerCase().includes(q)) {
    return "Previous name match";
  }

  const matchedKey = matches?.[0]?.key;

  if (matchedKey === "old_name") return "Previous name match";
  if (matchedKey === "company_number") return "Company number match";

  return "Similar name match";
}

function getFilteredResults(query) {
  let found;

  if (query.trim()) {
    found = fuse.search(query.trim()).map(result => ({
      company: result.item,
      score: result.score ?? 1,
      matches: result.matches
    }));
  } else {
    found = companies.map(company => ({
      company,
      score: 0,
      matches: []
    }));
  }

  return found.filter(({ company }) => {
    const matchesState =
      !stateFilter.value || company.state === stateFilter.value;

    const matchesStatus =
      !statusFilter.value || company.status === statusFilter.value;

    return matchesState && matchesStatus;
  });
}

function createCard(item, query) {
  const company = item.company;

  const card = document.createElement("article");
  card.className = "company-card";

  const label = query
    ? getMatchLabel(company, query, item.matches)
    : "Company record";

  card.innerHTML = `
    <div class="card-top">
      <div>
        <h3 class="company-name">
          ${escapeHTML(company.name)}
        </h3>
        <span class="match-label">${escapeHTML(label)}</span>
        <div class="company-number">
          CIN / Company No.: ${escapeHTML(company.company_number)}
        </div>
      </div>

      <span class="status ${escapeHTML(getStatusClass(company.status))}">
        ${escapeHTML(company.status)}
      </span>
    </div>

    <div class="card-details">
      <div>
        <span class="detail-label">Registered state</span>
        <span class="detail-value">${escapeHTML(company.state)}</span>
      </div>

      <div>
        <span class="detail-label">Incorporated</span>
        <span class="detail-value">${escapeHTML(formatDate(company.incorporated))}</span>
      </div>

      <div>
        <span class="detail-label">Paid-up capital</span>
        <span class="detail-value">${escapeHTML(formatCapital(company.paid_up_capital_inr))}</span>
      </div>
    </div>

    ${company.old_name ? `
      <div class="old-name">
        <strong>Former name:</strong>
        ${escapeHTML(company.old_name)}
      </div>
    ` : ""}
  `;

  return card;
}

function renderEmpty(query, filteredCount) {
  const empty = document.createElement("div");
  empty.className = "empty";

  let title = "No companies found";
  let message = "Try a different spelling, a shorter company name, a previous name or a company number.";

  if (!query && filteredCount === 0) {
    message = "No records match these filters. Try clearing one or both filters.";
  }

  empty.innerHTML = `
    <div class="empty-icon">⌕</div>
    <h3>${escapeHTML(title)}</h3>
    <p>${escapeHTML(message)}</p>
    <button class="clear-btn" type="button">
      Clear search and filters
    </button>
  `;

  empty.querySelector("button").addEventListener("click", clearAll);
  results.appendChild(empty);

  if (query) {
    const relaxed = new Fuse(companies, {
      keys: ["name", "old_name"],
      threshold: 0.65,
      ignoreLocation: true
    });

    const suggestions = relaxed.search(query).slice(0, 3);

    if (suggestions.length) {
      const list = document.createElement("ul");
      list.className = "suggestions";

      suggestions.forEach(result => {
        const li = document.createElement("li");
        const btn = document.createElement("button");
        btn.className = "suggestion-btn";
        btn.textContent = result.item.name;

        btn.addEventListener("click", () => {
          searchInput.value = result.item.name;
          renderResults();
        });

        li.appendChild(btn);
        list.appendChild(li);
      });

      empty.appendChild(list);
    }
  }
}

function renderResults() {
  if (!fuse) return;

  const query = searchInput.value.trim();
  const found = getFilteredResults(query);

  results.innerHTML = "";

  resultsTitle.textContent = query
    ? "Search results"
    : "Company directory";

  resultsCount.textContent =
    `${found.length} ${found.length === 1 ? "company" : "companies"} found`;

  if (!found.length) {
    renderEmpty(query, found.length);
    return;
  }

  found.slice(0, 100).forEach(item => {
    results.appendChild(createCard(item, query));
  });

  if (found.length > 100) {
    const note = document.createElement("p");
    note.className = "helper";
    note.textContent =
      "Showing the first 100 matches. Refine your search or filters to narrow the results.";
    results.appendChild(note);
  }
}

function clearAll() {
  searchInput.value = "";
  stateFilter.value = "";
  statusFilter.value = "";
  renderResults();
}

searchInput.addEventListener("input", renderResults);
stateFilter.addEventListener("change", renderResults);
statusFilter.addEventListener("change", renderResults);
clearBtn.addEventListener("click", clearAll);

loadCompanies();
</script>
</body>
</html>



Step 4 — Create README.md
Your README should explain the project, its architecture, how to run it and how AI was used.

Create README.md and paste:

# FileSure – Smart Company Search

## Overview
A responsive company search application built using HTML, CSS and JavaScript. It searches 600 Indian company records using registered names, previous names and company identification numbers.

## Features
- Fuzzy search for misspelled company names.
- Search using previous company names.
- Search using company identification numbers.
- State and company-status filters.
- Company details including CIN, incorporation date and paid-up capital.
- Similar-name suggestions when no exact match is found.
- Responsive desktop and mobile interface.
- Clear search and filter functionality.
- Loading and error handling.

## Technology Stack
- HTML5
- CSS3
- JavaScript
- Fuse.js – fuzzy search
- PapaParse – CSV parsing
- GitHub Pages – deployment

## Architecture
1. The application loads companies.csv.
2. PapaParse converts CSV records into JavaScript objects.
3. Fuse.js creates a searchable index using company name, old name and company number.
4. User input is matched against the index.
5. State and status filters narrow the results.
6. Matching company records are displayed with identifying details.

## Dataset
600 synthetic company records containing seven fields:
company_number, name, old_name, state, incorporated, status and paid_up_capital_inr.

## Run Locally
Place index.html and companies.csv in the same directory.
Serve the directory using a local HTTP server and open the page in a browser.

## Deployment
Hosted using GitHub Pages.

## AI Usage
AI tools were used for architecture planning, implementation,
debugging, testing ideas and improving the user interface.

Full, unedited AI conversation exports are available in the ai-chats directory.



Step 5 — Deploy using GitHub Pages
1. Open your repository.
2. Go to Settings.
3. Select Pages from the left sidebar.
4. Under Build and deployment, select:
   - Source: Deploy from a branch
   - Branch: main
   - Folder: / (root)
5. Click Save.
6. Wait for deployment.
Your live link will follow this format:

https://YOUR-GITHUB-USERNAME.github.io/filesure-company-search/

Open the link in an incognito window to verify that anyone can access it without signing in.

Important: Both index.html and companies.csv must be in the repository root. Otherwise, the application won't load the data.
Step 6 — Test all functionality
This is extremely important because FileSure specifically mentions automated checks for misspellings, old names and similar companies.

Use the following test cases based on your actual CSV.
Test	Search input	Expected result
Exact name	Bluepeak Infra India Limited	Correct company
Misspelling	Bluepeak Infra India Limted	Correct company should appear
Previous name	Everline Foods Pvt Ltd	Quillon Agro India Private Limited
Company number	U26441RJ1988PLC100137	Bluepeak Infra India Limited
Similar companies	Aarohan Agro Private Limited	Two records
State filter	Maharashtra	Maharashtra records only
Status filter	Strike Off	Strike Off records only
Combined filters	Maharashtra + Active	Only records satisfying both
Invalid search	xyzqwerty123	Helpful empty state
Empty search	Clear everything	Company directory
Long search	Paste a 200-character query	No crash; helpful results or empty state
Pay particular attention to the similar-company test.

The CSV contains two companies named Aarohan Agro Private Limited:
- One registered in Maharashtra, with Active status.
- One registered in Telangana, with Amalgamated status.
Both must appear when searching that name. The company number and state should make their differences clear.

Also check:
- No horizontal scrolling on mobile.
- Status badges are readable.
- Search results update immediately.
- Clear filters actually clears both filters and the search.
- The application displays an error if the CSV cannot load.
Step 7 — Improve the AI steering score
AI steering carries 35 out of 100 points. Don't just accept the first generated implementation.

After implementing the code, use AI to review it with specific prompts.

Here are the prompts I recommend using as actual follow-up requests in this project conversation:

Prompt 1 – Architecture review
Review this FileSure company search implementation against the original requirements. Identify weaknesses in the search architecture, fuzzy matching, filtering, scalability and error handling. Prioritize improvements that would matter in a production application.

Prompt 2 – Search testing
Act as a QA engineer. Test the search logic conceptually against misspelled company names, previous names, company numbers, duplicate names and long queries. Identify cases where Fuse.js could return incorrect or misleading results. Suggest specific fixes.

Prompt 3 – UI review
Review this interface as a professional product designer building a company intelligence platform for CAs, lawyers and business owners. Identify improvements to typography, visual hierarchy, spacing, mobile responsiveness and empty states.

Prompt 4 – Code review
Perform a security and reliability review of this JavaScript application. Check CSV parsing, XSS protection, error handling, performance and accessibility. Give specific code changes rather than generic recommendations.

Prompt 5 – Final validation
Compare the final implementation against every requirement in the FileSure take-home assignment. Identify missing features and provide a prioritized final testing checklist.

Make sure you actually evaluate the suggestions and implement useful improvements. Keep the full conversation exports, including your own prompts and the AI's responses.
Step 8 — Export your complete AI conversations
Mandatory submission requirement
FileSure explicitly says that projects without AI chats will not be reviewed.
1. Export this ChatGPT conversation using a chat-export browser extension that supports Markdown.
2. Open the exported .md file.
3. Verify that it contains your complete prompts and AI responses.
4. Create an ai-chats folder in your GitHub repository.
5. Upload the Markdown file.
6. If you use another AI tool, export that conversation too.
Example:
ai-chats/
├── chatgpt-company-search.md
├── chatgpt-code-review.md
└── other-ai-conversation.md


These are example filenames; only include conversations you actually had.

Also save your ChatGPT share links for the submission form. Don't edit, summarize or recreate exported conversations.
Step 9 — Prepare your video demonstration
The company wants to see your understanding, not a memorized speech.

Keep your video around 5 minutes.

Suggested demonstration structure
Time	What to demonstrate
0:00–0:40	Introduce the project and its purpose
0:40–1:40	Demonstrate exact search, typo search and previous-name search
1:40–2:30	Demonstrate filters and similar companies
2:30–3:30	Explain how CSV, PapaParse, Fuse.js and JavaScript connect
3:30–4:20	Show a genuine AI mistake and how you corrected it
4:20–5:00	Explain your design and architecture decisions
Don't read a script. Explain naturally while sharing your screen and showing the actual application.

For the AI mistake section, keep track of genuine issues you encounter during implementation. For example, if an AI-generated search implementation only returns one of two companies with the same name, demonstrate the issue and explain how you corrected it.

Don't invent an AI mistake just to satisfy this requirement.

My final recommendations
There are three things I particularly want us to get right:
1. Search quality: Fuzzy matching must find the correct company without hiding legitimate near-twins.
2. Professional appearance: The page should look like a real company-information product, not a student assignment.
3. AI understanding: You should be able to explain why we chose Fuse.js, why we don't need a backend for 600 records, and how the data flows from CSV to results.
One additional improvement I'd prioritize after the first implementation is better match explanations and ranking for company-number searches versus name searches.

Deadline reminder: The assignment says Friday, 1 January, 11:59 PM IST. We should aim to finish deployment, testing, chat exports and video before the final evening.

Let's treat the first version as a working foundation, then improve it through actual testing rather than submitting the first AI-generated code unchanged.

where can we see the live link
You can find your live link on GitHub after enabling GitHub Pages.

Follow these steps:
1. Open your filesure-company-search repository.
2. Click Settings.
3. Select Pages from the left sidebar.
4. Under Build and deployment, select Deploy from a branch.
5. Select branch main and folder / (root).
6. Click Save.
eunilee2.github.io
Where will the link appear?
Return to Settings → Pages.

After successful deployment, GitHub displays:
Your site is live
Your live link will look like:

https://YOUR-USERNAME.github.io/filesure-company-search/

Click Visit site to open it.

If you don't see the link immediately, wait 1–3 minutes and refresh the Pages settings.

Important: Test the link in an incognito window to confirm that it opens without GitHub login.

Tested the link in incognito its working
Excellent! Live deployment successful


Your FileSure project is now publicly accessible.
Next, let's verify these 5 things before submission:
1. Search a company using its exact name.
2. Search with a spelling mistake.
3. Search using its previous name.
4. Apply State and Status filters together.
5. Search for Aarohan Agro Private Limited and confirm both matching records appear.
Then we need to complete the remaining important deliverables:
- [ ] Final functionality and mobile testing
- [ ] Improve UI and search quality
- [ ] Upload complete AI conversations in Markdown
- [ ] Record the project demonstration video
- [ ] Submit GitHub and live links
Don't submit just yet. A working deployment is a great milestone, but we should validate the search behaviour thoroughly before submission.

Ohk
Great! Let's proceed with testing and polishing the project before submission. 😊

Give all steps in one go
Worked for 47s
Since your live link is already working in incognito mode, let's complete everything else systematically. Below is the complete remaining workflow, from testing to final submission. Follow it in order; you don't need to figure out the next step yourself.
FileSure – Final completion plan
Current project status
Website deployed
GitHub Pages deployment verified
Public access verified in incognito
Remaining work
- Functional testing
- Search and UI improvements
- Final code review
- AI conversation exports
- Demo video
- Submission form
PHASE 1 — Test the website
Open your deployed FileSure website.

Perform these tests one by one.

Test 1: Exact company search

Search:

Bluepeak Infra India Limited

Expected: Bluepeak Infra India Limited should appear.

Test 2: Spelling mistake

Search:

Bluepeak Infra India Limted

Expected: The correct company should appear despite the missing letter.

Test 3: Previous company name

Search:

Everline Foods Pvt Ltd

Expected:
- Current name: Quillon Agro India Private Limited
- State: West Bengal
- Status: Active
- Match label: Previous name match
Test 4: Company number

Search:

U26441RJ1988PLC100137

Expected: Bluepeak Infra India Limited.

Test 5: Duplicate company names

Search:

Aarohan Agro Private Limited

Expected: Two results.
State	Status
Maharashtra	Active
Telangana	Amalgamated
Both records must appear.

Test 6: State filter
- Clear search.
- Select Maharashtra.
- Verify that all displayed records belong to Maharashtra.
Test 7: Status filter
- Clear previous filters.
- Select Strike Off.
- Verify that every result has Strike Off status.
Test 8: Combined filters
- Select Maharashtra.
- Select Active.
- Verify both conditions are satisfied for every result.
Test 9: Invalid search

Search:

xyzqwerty123

Expected: No companies found, with suggestions or guidance.

Test 10: Empty and long input
- Clear everything and verify the company directory appears.
- Paste a 200-character query.
- Verify that the page doesn't crash.
PHASE 2 — Check the design on mobile
Open the website in Chrome.
1. Press F12.
2. Click the device toolbar icon.
3. Select an iPhone or Android device.
4. Check the entire page.
Verify:
- Search field fits the screen.
- Filters are readable.
- Company cards don't overflow.
- Status badges remain visible.
- No horizontal scrolling.
- Buttons are easy to tap.
Also test the desktop layout.
PHASE 3 — Final code and quality review
Before submission, we should check a few things that automated evaluators may notice.

The current implementation already has:
- Fuse.js fuzzy matching.
- Previous-name and company-number search.
- State and status filtering.
- HTML escaping for displayed CSV values.
- Loading and error states.
- Responsive CSS.
- Suggestions when searches fail.
Now make these improvements:

1. Improve search ranking

Check that exact company-number matches appear before approximate name matches. Company numbers are unique identifiers, so they should receive priority.

2. Improve duplicate-name handling

Never remove duplicate company records just because their names are identical. Keep the company number, state and status visible.

3. Improve empty-state suggestions

Suggestions should respect selected state and status filters. A suggested company that disappears after clicking it would be confusing.

4. Check external dependencies

PapaParse and Fuse.js are loaded from a CDN. Verify that both load successfully and that the error state is understandable if a dependency fails.

5. Check the directory count

The current implementation displays up to 100 cards at once, while showing the total number of matches. Verify that the message explaining the 100-result display is visible.

These are worthwhile improvements, but don't change working code unnecessarily. Test each change locally and then commit it to GitHub.
PHASE 4 — Update your GitHub repository
Your final repository should look like this:
filesure-company-search/
│
├── index.html
├── companies.csv
├── README.md
│
└── ai-chats/
    ├── chatgpt-company-search.md
    └── [other actual AI chat exports].md
Check the following:
1. All source files are publicly accessible.
2. The CSV is uploaded.
3. README explains the architecture and technologies.
4. AI chat exports are in Markdown format.
5. No unnecessary temporary files or personal credentials are uploaded.
Open your GitHub repository in an incognito window to verify public access.
PHASE 5 — Export AI conversations
This is a compulsory requirement, not an optional extra.

For ChatGPT:
1. Open this complete FileSure project conversation.
2. Install a browser extension that exports ChatGPT conversations to Markdown.
3. Select this conversation.
4. Export it as .md.
5. Open the exported file.
6. Verify that your own messages and the complete AI responses are included.
7. Upload it into the ai-chats folder.
Also copy the conversation's ChatGPT share link.

If you used other AI tools, export those actual conversations too.

Important: Do not ask AI to recreate the conversation. FileSure explicitly prohibits rewritten chat histories.
PHASE 6 — Prepare your 5-minute video
Use OBS Studio to record your screen and webcam together.
OBS Studio

Free screen and webcam recording software.
Download OBS Studio
Video recording steps
1. Install OBS Studio.
2. Add Display Capture as a source.
3. Add Video Capture Device for your webcam.
4. Add Audio Input Capture for your microphone.
5. Position your webcam feed in a corner.
6. Check that your voice is audible.
7. Start recording.
8. Open your live FileSure website and demonstrate it.
Points to cover naturally
Approximate time	Demonstration
0–40 seconds	What you built and why
40–100 seconds	Search functionality
100–160 seconds	Filters and duplicate companies
160–220 seconds	How the architecture works
220–260 seconds	What AI got wrong and how you fixed it
260–300 seconds	Design decisions and conclusion
Don't memorize or read a script. FileSure specifically wants to see your own understanding.

Show the actual issue you encountered with AI, if there was one, and explain your real correction. Don't manufacture an example.
What to explain about the architecture
Be prepared to explain this flow:
companies.csv
600 company records
PapaParse
Converts CSV into JavaScript objects
Fuse.js
Searches names, previous names and company numbers
JavaScript filters
Filters by state and company status
Company search results
Relevant company information displayed to the user
PHASE 7 — Final submission
Open:
FileSure – Send your workYou should prepare these four deliverables:
Requirement	What to provide
1. Live website	Your GitHub Pages URL
2. Code repository	Public GitHub repository URL
3. AI conversations	Chat share links and Markdown exports in GitHub
4. Video	Accessible video link
For the video, upload it to Google Drive or another accessible hosting platform. Check the sharing permissions so the FileSure team can view it without requesting access.

Before clicking Submit, open every link once.
PHASE 8 — Final submission checklist
Final submission tracker
0/14
[ ] All 10 functional tests passed
[ ] Desktop and mobile tests passed
[ ] Search ranking and duplicate handling checked
[ ] Final code committed to GitHub
[ ] README completed
[ ] AI conversations exported as original Markdown
[ ] AI chat files uploaded to ai-chats
[ ] ChatGPT share link copied
[ ] Other AI chat exports added, if applicable
[ ] Video recorded with webcam and screen
[ ] Video uploaded and sharing permissions checked
[ ] Live website opens publicly
[ ] GitHub repository opens publicly
[ ] Submission form completed and submitted
My recommendation: Don't spend too much time adding unnecessary features. The existing application is a good foundation. Focus on search correctness, duplicate handling, design quality, genuine AI collaboration and your video explanation.

The deadline is 1 January 2027, 11:59 PM IST. Aim to submit well before that.

One final thing: Keep your live website accessible until the evaluation is complete.

You've already completed the deployment. Now let's make sure the final submission is strong enough to earn an interview opportunity!

By phase 1 nothing is happening in any test
Worked for 14s
Okay, let's stop here and fix this before proceeding. We shouldn't move to Phase 2 until the search works.

I checked your original CSV again. It contains 600 records, and the test company names and company numbers are present.
First, identify where the problem is.
Open your live website and tell me what you see:

A. Website opens, but it keeps showing Loading company records....

B. Website opens and shows the search bar, but typing anything doesn't change the results.

C. Website shows an error message such as Unable to load company records.

D. Website loads and displays companies, but every search returns No companies found.

E. Something else.
What exactly happens?
A. Stuck on Loading company records
B. Search bar doesn't respond
C. Unable to load company records
D. Always shows No companies found
E. Something else
Submit
Once we identify the issue, I'll give you the exact corrected code and tell you where to replace it in GitHub. No need to rebuild the entire project.

B
Okay. This means the website is loading, but the search functionality isn't responding.

The most likely issue is in the JavaScript execution or the Fuse.js library loading. Let's diagnose it before replacing any code.
Step 1 — Check whether JavaScript is running
1. Open your live FileSure website.
2. Press F12 on your keyboard.
3. Select the Console tab.
4. Refresh the page using Ctrl + R.
5. Look for red error messages.
Step 2 — Check these errors
Look for messages such as:
- Fuse is not defined
- Papa is not defined
- Failed to fetch
- Cannot read properties of undefined
- Uncaught SyntaxError
Step 3 — Send me the result
Please share a screenshot of your Console tab showing the errors, if any.

Don't change or replace any code yet.

I'll identify the exact problem and give you one corrected solution. We'll then retest all search cases before moving forward.

console is empty
That's okay. An empty Console means no JavaScript errors are currently being displayed. Let's check whether the required libraries are loading.
1. Keep the website open and press F12 → Console.
2. Click after the > symbol at the bottom.
3. Type this and press Enter:
typeof Fuse
4. Then type:
typeof Papa
Tell me what each command displays ("function", "undefined", or something else). This will help identify why typing in the search box does nothing.
