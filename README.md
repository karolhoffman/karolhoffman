# Hi, I'm Karol 👋

**Sales professional with 7 years of experience, moving into tech.**
I sell, and I build small tools that make my own work easier. Right now I'm looking for a sales role (junior and mid level) at a technology company.

*Cześć, jestem Karol. Od 7 lat pracuję w sprzedaży i wchodzę w branżę IT/tech. Poniżej opis projektu, który stworzyłem dla siebie i z którego korzystam na co dzień.*

---

## Job Pilot: a job-search tool I built for myself and use every day

A job search is a sales process: a pipeline of opportunities, each with a status, a decision-maker and a next step. I was tired of checking four job boards by hand, so I built one working panel for it. **It is live, it refreshes itself every day, and I still use it as my main tool for finding and tracking sales roles in tech.**

![Job Pilot: overview with map of Poland](images/hero.jpg)

![Job Pilot: list of offers](images/offers.jpg)

*The screenshots above are a preview of the project (English interface, sample data). The working application runs on real, current offers and has a Polish and an English interface.*

### What it does

**One list instead of four tabs.** It collects sales offers from Rocket Jobs, Just Join IT, No Fluff Jobs and OLX, merges duplicates and keeps only offers from the last 30 days, so nothing stale ever reaches me.

**Focused on tech.** A filter keeps only offers connected to IT, AI, SaaS and similar technology, which are the companies I actually want to work for. Industry, city, work mode and source filters, plus sorting from newest to oldest, narrow it down further.

**A map of Poland.** Every offer is placed on a dotted map of the country. Hovering a city shows how many offers it has, and a click filters the list to that city.

**Pipeline thinking.** Each offer gets a status (to review, check, fits, rejected) and a private note, so I always know what the next step is.

**Research shortcuts.** Under every offer there are one-click searches for the company's LinkedIn page, recruiters, sales leaders and recent news. This is how I find the right person to contact instead of just sending an application into the void.

**Application support.** One-click Excel export, and a "Tailor CV" button that hands the posting to Claude, where my CV lives (the panel itself never sees it). Its only purpose is to make my application as visible as possible when a company screens candidates with an ATS (applicant tracking system).

### Under the hood

Python serverless functions on Vercel, an incremental background crawler that respects the job boards' rate limits (shared cooldowns, adaptive pacing, resumable passes), results stored in Vercel Blob, a daily scheduled refresh, and a vanilla JavaScript frontend with dark and light themes.

I defined what the product should do, how it should work and how it should look. I built it together with [Claude](https://claude.ai) as an AI pair programmer, tested it against real job boards and fixed what broke in production: rate limiting, stale data, slow loading. It taught me how scraping, caching, serverless limits and deployments work in practice.

### Why it is private

Job Pilot is a personal tool, built for my own needs as a hobby project. It reads publicly visible listings from third-party job boards, and publishing the application or its code would mean releasing a tool that collects their data at scale. I don't think that is fair to those platforms, and it was never the goal of this project. That is why:

**The repository is private.** No source code is published.

**The application is not public.** Its address is protected and not linked anywhere. It is a tool for one user, me.

**Only the screenshots are public.** They are there as a preview of a project I designed, built and keep using.

"Job Pilot" is simply the working name of this project. It is not a commercial product or a service.

I'm happy to show it live and walk through the architecture and design decisions in an interview.

### What's next

This is the first of several projects. I plan to keep building small, practical tools for my own workflow. Each one teaches me something new about data, automation and shipping working software.

---

## What I bring

**7 years in sales:** prospecting, discovery, negotiation and closing.

**Product thinking:** I start from a real problem (finding fresh offers fast) and measure whether the result is better.

**Working with AI tools** to turn ideas into shipped, deployed software.

## Let's talk

I'm open to sales roles at tech companies. The quickest way to reach me is a message on [LinkedIn](https://www.linkedin.com/in/karol-hoffman-4a6a292ba/).

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Karol_Hoffman-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/karol-hoffman-4a6a292ba/)

---

## Po polsku

**Job Pilot** to narzędzie do szukania pracy, które zbudowałem dla siebie i z którego korzystam codziennie. Zbiera w jednym panelu oferty sprzedażowe z czterech portali (Rocket Jobs, Just Join IT, No Fluff Jobs, OLX), pokazuje tylko świeże ogłoszenia z ostatnich 30 dni z branży IT i tech, nanosi je na mapę Polski i pozwala prowadzić status i notatkę przy każdej ofercie. Pod każdą ofertą są skróty do wyszukania firmy w sieci (LinkedIn, rekruterzy, szefowie sprzedaży, wiadomości), a przycisk "Dopasuj CV" służy wyłącznie temu, by moje zgłoszenie było jak najlepiej widoczne w systemach ATS.

Aplikacja działa i nadal z niej korzystam. To projekt hobbystyczny, stworzony na własne potrzeby, razem z Claude jako programistą w parze: ja decyduję, co ma robić i jak wyglądać, testuję na prawdziwych portalach i poprawiam.

**Dlaczego jej nie udostępniam:** korzysta z ogłoszeń z cudzych portali, więc nie chcę publikować narzędzia, które masowo pobiera ich dane. Repozytorium jest prywatne, adres aplikacji jest zabezpieczony i nigdzie niepodlinkowany, a publiczne są tylko zrzuty ekranu jako podgląd projektu. "Job Pilot" to robocza nazwa projektu, a nie produkt komercyjny. To pierwszy z kilku projektów, które zamierzam zrobić. Chętnie pokażę go na żywo podczas rozmowy.
