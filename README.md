# FileSure – Smart Company Search

## Overview

FileSure is a responsive company search application designed to help users quickly find Indian company records using registered company names, previous names and Company Identification Numbers (CIN).

Built with HTML, CSS and JavaScript, the application uses fuzzy search to handle spelling mistakes and provides relevant results with state and company-status filtering.

The application works with a dataset of 600 synthetic Indian company records.

## Key Features

- **Fuzzy Search:** Finds relevant companies even when search queries contain spelling mistakes.
- **Previous Name Search:** Allows users to find companies using their former registered names.
- **CIN Search:** Supports searching using unique company identification numbers.
- **Smart Matching:** Uses Fuse.js to identify relevant matches across multiple fields.
- **State Filtering:** Narrows search results by company state.
- **Status Filtering:** Filters companies by their registration status.
- **Duplicate Name Handling:** Displays separate records when multiple companies have the same name.
- **Company Details:** Displays CIN, current name, previous name, state, incorporation date, status and paid-up capital.
- **Empty States:** Provides helpful feedback when no matching records are found.
- **Similar Name Suggestions:** Helps users discover relevant companies when an exact match is unavailable.
- **Responsive Interface:** Supports desktop and mobile screens.
- **Clear Functionality:** Allows users to reset search queries and filters.
- **Error Handling:** Includes loading and error feedback for data-loading issues.

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and responsive design |
| JavaScript | Search logic, filtering and rendering |
| Fuse.js | Fuzzy search and matching |
| PapaParse | CSV parsing |
| GitHub Pages | Application hosting and deployment |

## System Architecture

The application follows a lightweight client-side architecture.

1. The application fetches the `companies.csv` dataset.
2. PapaParse parses the CSV file and converts records into JavaScript objects.
3. Fuse.js builds a searchable index using company number, current name and previous name.
4. User queries are processed against the searchable index.
5. State and company-status filters narrow down the matching records.
6. The application displays relevant company information and handles empty or unsuccessful searches.

## Search and Matching Logic

The search functionality uses Fuse.js to support flexible matching across:

- Company Identification Number
- Registered company name
- Previous company name

Fuzzy matching helps retrieve relevant results even when users enter incomplete or misspelled search terms.

Company records are maintained separately so that companies with identical names can still be distinguished using their CIN, state and registration status.

## Dataset

The application uses a synthetic dataset containing **600 Indian company records** with the following seven fields:

| Field | Description |
|---|---|
| company_number | Unique company identification number |
| name | Current registered company name |
| old_name | Previous company name, where available |
| state | Registered state |
| incorporated | Date of incorporation |
| status | Company registration status |
| paid_up_capital_inr | Paid-up capital in INR |

The dataset contains multiple states, registration statuses and previous company names for testing different search scenarios.

## Project Structure

```text
filesure-company-search/
│
├── index.html
├── companies.csv
├── README.md
│
└── ai-chats/
    └── chat-export.md
```

## Running Locally

1. Clone or download this repository.
2. Keep `index.html` and `companies.csv` in the same directory.
3. Start a local HTTP server from the project directory.
4. Open the local server URL in a browser.

The application uses external CDN libraries for Fuse.js and PapaParse, so an internet connection is required when loading those libraries.

## Deployment

The application is deployed using GitHub Pages.

**Live Application:** https://anushka-c05.github.io/filesure-company-search/

**GitHub Repository:** https://github.com/Anushka-C05/filesure-company-search

## AI-Assisted Development

AI tools were used during development for:

- Architecture planning and implementation guidance.
- Improving search functionality and user interface design.
- Debugging and resolving implementation issues.
- Identifying edge cases and preparing test scenarios.
- Reviewing and refining the application.

AI-generated suggestions were evaluated, tested and refined during development. The actual development conversations and AI interaction history are included in the `ai-chats/` directory.

## Future Improvements

- Add backend-based search for larger datasets.
- Improve relevance ranking for ambiguous company names.
- Introduce pagination for large search result sets.
- Add automated unit and integration tests.
- Support additional company data sources.

## Conclusion

FileSure demonstrates how client-side technologies and fuzzy-search techniques can be combined to build a responsive and user-friendly company discovery application. It provides flexible company lookup, filtering and record identification through a simple interface.
