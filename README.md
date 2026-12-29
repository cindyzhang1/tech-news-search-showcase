# Tech News Search Engine

A Java-based web application for searching technology news, filtering articles by date, and analyzing topic popularity over time.

Originally developed as a team project at Penn, I independently extended the command-line application into a Spring Boot web application.

## Features

- Keyword search with autocomplete and pagination
- Date-range filtering
- Expandable article details
- Monthly topic trends and rankings

## Tech Stack

- **Backend:** Java 21, Spring Boot
- **Frontend:** HTML, CSS, Tailwind CSS, JavaScript
- **Build and testing:** Maven, JUnit 5, Mockito
- **Continuous integration:** GitHub Actions

## How It Works

The application loads articles from CSV or JSON files and builds in-memory indexes for fast keyword searches, autocomplete, and date filtering.

## Application Preview

### Homepage
![Homepage](screenshots/homepage.png)

### Keyword Search
![Search results](screenshots/search-results.png)

### Autocomplete
![Autocomplete](screenshots/autocomplete.png)

### Topic Analysis
![Topic analysis](screenshots/topic-analysis.png)

## Development

- Integrated the existing search engine with REST API endpoints.
- Implemented interactive search and data visualization features.
- Added automated testing with JUnit 5 and GitHub Actions.

## Source Code

Source code remains private in accordance with university policy.
