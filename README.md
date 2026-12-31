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
