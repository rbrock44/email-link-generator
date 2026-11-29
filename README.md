# Email Link Generator

> This project helps create email mail to links with parameters <br/>
> [Live - Email Link Generator](https://email-link-generator.ryan-brock.com/)

![preview](/screenshots/main.png)

---

## Table of Contents

- [What's My Purpose?](#whats-my-purpose)
- [How to Use](#how-to-use)
- [Technologies](#technologies)
- [Getting Started (Local Setup)](#getting-started-local-setup)
  - [Run Locally](#run-locally)
  - [Test](#test)
  - [GitHub Actions](#github-actions)
  - [Build](#build)
  - [Deploy](#deploy)
- [How to Contribute](#how-to-contribute)

---

## What's My Purpose?

This is a prerendered single-page Angular frontend created to assist in creating mail to email links that I needed for another application

---

## How to Use

Fill out fields and hit the generate link button, a link below with a copy button will appear <br/><br/>

- `To` - The to (email) of the email
- `Subject` - The subject line of the email
- `Body` - The body of the email

Screenshots:
![generated](/screenshots/generated.png)

---

## Technologies

- Framework: `Angular 18`
- Testing: `Karma`
- Deployment: `GitHub Pages`

---

## Getting Started (Local Setup)

- Install [Node](https://nodejs.org/en) 22 (the version CI uses)
- Clone the [repo](https://github.com/rbrock44/email-link-generator)

### Run Locally

```
npm install
npm start
```

Opens at `http://localhost:4200`.

### Test

```
npm test
```

Unit tests run with Karma. CI does not run them yet.

### GitHub Actions

- `deploy.yml`
    - Trigger: push to `master`
    - Steps: installs dependencies, builds with `npm run deploy`, adds the `CNAME`, publishes `dist/email-link-generator/browser` to GitHub Pages

### Build

```
npm run build
```

Output goes to `dist/email-link-generator/`.

### Deploy

Pushing to `master` deploys through GitHub Actions. `npm run prod` builds and publishes from your machine with `gh-pages`, but CI is the normal path.

---

## How to Contribute

Found a typo or a small, obvious fix? Open a PR directly.
Want to change behavior or add something bigger? Open an issue first so we can talk it through before you put in the work.
