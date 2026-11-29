<p align="center">
  <a href="https://guitar0.net">
    <img src="https://avatars.githubusercontent.com/u/238940769" alt="Guitar0" width="115" height="115">
  </a>
</p>

<h1 align="center">Guitar0</h1>

<p align="center">
  <b>A free, open-source guitar school for Russian-speaking beginners.</b><br>
  Video lessons, chord songs, a tuner and a metronome. No ads, no sign-up, works offline.
</p>

<p align="center">
  <b>1M+</b> installs on Google Play &nbsp;·&nbsp; <b>★ 4.7</b> from 13K+ reviews &nbsp;·&nbsp; developed since <b>2018</b>
</p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.andreykotlyar.guitar0"><img alt="Get it on Google Play" src="https://img.shields.io/badge/Google_Play-get_it-414141?style=for-the-badge&logo=googleplay&logoColor=white"></a>
  <a href="https://apps.apple.com/app/id6818752464"><img alt="Download on the App Store" src="https://img.shields.io/badge/App_Store-download-0D96F6?style=for-the-badge&logo=appstore&logoColor=white"></a>
  <a href="https://guitar0.net"><img alt="Open guitar0.net" src="https://img.shields.io/badge/guitar0.net-open-2E7D32?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
</p>

---

## What it is

Guitar0 takes a complete beginner from holding a guitar for the first time to playing songs.
The Android app has been in development since December 2018. In 2026 it grew into a cross-platform
product: an Android and iOS app, a website, and a shared REST API.

The lessons are created by the [0guitars](https://www.youtube.com/@0guitars) YouTube channel;
Guitar0 is the free, open-source platform that delivers them.

## Architecture

```mermaid
flowchart LR
    subgraph clients [Clients]
        mobile["<b>mobile</b><br/>Expo · React Native"]
        web["<b>web</b><br/>Next.js · React"]
    end
    metronome["<b>expo-precision-metronome</b><br/>native audio · Kotlin · Swift"]
    api["<b>backend</b><br/>Django REST API"]
    db[("PostgreSQL")]
    infra["<b>infrastructure</b><br/>Ansible · nginx<br/>Prometheus · Grafana · Loki"]

    metronome -. npm package .-> mobile
    mobile -- HTTPS --> api
    web -- HTTPS --> api
    api --> db
    infra -. deploys and monitors .-> api
    infra -. deploys .-> web
```

## Repositories

| Repository | What it is | Stack |
| --- | --- | --- |
| [**mobile**](https://github.com/guitar0-net/mobile) | Android and iOS app | TypeScript, Expo, React Native, SQLite + Drizzle |
| [**web**](https://github.com/guitar0-net/web) | The [guitar0.net](https://guitar0.net) website | TypeScript, Next.js, React, Tailwind CSS |
| [**backend**](https://github.com/guitar0-net/backend) | REST API for web and mobile ([API docs](https://api.guitar0.net/api/v1/docs/redoc/)) | Python, Django, DRF, PostgreSQL |
| [**expo-precision-metronome**](https://github.com/guitar0-net/expo-precision-metronome) | Sample-accurate metronome engine for Expo, [on npm](https://www.npmjs.com/package/expo-precision-metronome) | Kotlin, Swift, TypeScript |
| [**infrastructure**](https://github.com/guitar0-net/infrastructure) | Deployment and observability for staging and production | Ansible, Docker, nginx, Prometheus, Grafana, Loki |

## Engineering

- **Tested on every pull request.** Lint, type checks and tests run in CI, with coverage gates
  of 90% for the backend and 80% for web and mobile, plus Playwright end-to-end tests for the website.
- **Offline-first mobile app.** Lessons and songs live in a local SQLite database and sync with the API,
  so the app keeps working without a connection.
- **Native audio where it matters.** The metronome schedules clicks in native code on Android and iOS
  instead of JavaScript timers, and is published as a standalone npm package.
- **Infrastructure as code.** Separate staging and production environments, deployed with Ansible
  and monitored with Prometheus, Grafana, Loki and Alertmanager.
- **Automated releases and dependencies.** Branch names set PR labels, labels set the sections of
  generated release notes, and Renovate keeps dependencies up to date.
- **Open source, properly licensed.** AGPL-3.0-or-later (MIT for the metronome), with an app store
  exception for the mobile app. Every repository is [REUSE](https://reuse.software) compliant.

## Maintainer

Built and maintained by software engineer [Andrey Kotlyar](https://github.com/kotlyar-andrey) since 2018,
from a first Android release to a cross-platform product with over a million installs.

**Contributing:** read the [contributing guide](https://github.com/guitar0-net/.github/blob/main/CONTRIBUTING.md)
and the [Code of Conduct](https://github.com/guitar0-net/.github/blob/main/CODE_OF_CONDUCT.md).
**Questions:** see [support](https://github.com/guitar0-net/.github/blob/main/SUPPORT.md).
**Security issues:** follow the [security policy](https://github.com/guitar0-net/.github/blob/main/SECURITY.md).
