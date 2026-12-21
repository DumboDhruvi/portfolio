# portfolio — Freelancer Jekyll Theme Fork

[![CI](https://github.com/DumboDhruvi/portfolio/actions/workflows/ci.yml/badge.svg)](https://github.com/DumboDhruvi/portfolio/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENCE)
[![Live Portfolio](https://img.shields.io/badge/Live%20Portfolio-dumbodhruvi.github.io-0ea5e9.svg)](https://dumbodhruvi.github.io)

A fork of the [Freelancer Jekyll Theme](https://github.com/jeromelachaud/freelancer-theme) (based on Start Bootstrap's Freelancer theme).

> **Looking for my live portfolio website?** Visit **[https://dumbodhruvi.github.io](https://dumbodhruvi.github.io)** ([source repo](https://github.com/DumboDhruvi/DumboDhruvi.github.io)).

---

## Structure

```text
portfolio/
├── _config.yml              # Site metadata, color tokens, social links
├── _includes/               # Header, nav, portfolio grid, modals, contact, footer
├── _layouts/                # Base layout and stylesheet wrapper
├── _posts/                  # Portfolio project entries (YAML frontmatter)
├── img/portfolio/           # Project thumbnail images
├── css/ & js/               # Bootstrap, Font Awesome, and theme assets
├── .github/workflows/ci.yml # Lightweight YAML/frontmatter/asset validation CI
├── Gemfile                  # Ruby/Jekyll dependencies
└── LICENCE                  # MIT License
```

---

## Local Setup

1. **Install Ruby & Bundler**, then install theme dependencies:
   ```bash
   bundle install
   ```
2. **Customize `_config.yml`**:
   - Set `title`, `email`, `url`, `description`, `skills`, and `social` links.
3. **Add projects** under `_posts/`:
   ```yaml
   ---
   layout: default
   modal-id: 1
   date: 2026-01-01
   img: cabin.png
   alt: project-screenshot
   project-date: January 2026
   client: Client Name
   category: Web Development
   description: Brief description of the project.
   ---
   ```
4. **Serve locally**:
   ```bash
   bundle exec jekyll serve
   ```

---

## License

This fork retains the original [MIT License](LICENCE) (`Copyright (c) 2013-2018 Blackrock Digital LLC`).
