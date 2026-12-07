# Hi, I'm Karol 👋

**Sales professional with 7 years of experience, moving into tech.**
I sell, and I build small tools that make my own sales work easier. Right now I'm looking for a sales role (junior and mid level) at a technology company, for example as a Business Development Representative, Sales Development Representative or Business Development Manager.

*Cześć, jestem Karol. Od 7 lat pracuję w sprzedaży i wchodzę w branżę IT/tech. Poniżej opis projektu, który wymyśliłem, zaprojektowałem i z którego korzystam na co dzień.*

---

## Job Pilot: a job-search tool I designed and use every day

A job search is a sales process: a pipeline of opportunities, each with a status, a decision-maker and a next step. I was tired of checking four job boards by hand, so I designed one working panel for it. **It is live, it refreshes itself every day, and I still use it as my main tool for finding and tracking sales roles in tech.**

![Job Pilot: overview with map of Poland](images/hero.jpg)

![Job Pilot: list of offers](images/offers.jpg)

*The screenshots above are a preview of the project (English interface, sample data). The working application runs on real, current offers and has a Polish and an English interface.*

### The idea and the design are mine

The product idea, the way the application works and everything you see in it come from me: what each screen shows, how offers are filtered and ranked, the look and feel (dark and light themes, the dotted map of Poland, the layout), and the small details such as one-click research links under every offer. I specified every feature, reviewed every version and sent it back until it was right. [Claude](https://claude.ai) worked purely as my programmer, turning those decisions into code. I tested the result on real job boards and directed every fix.

### What it does

**One list instead of four tabs.** It collects sales offers from Rocket Jobs, Just Join IT, No Fluff Jobs and OLX, merges duplicates and keeps only offers from the last 30 days, so nothing stale ever reaches me.

**Focused on tech.** A filter keeps only offers connected to IT, AI, SaaS and similar technology, which are the companies I actually want to work for. Industry, city, work mode and source filters, plus sorting from newest to oldest, narrow it down further.

**A map of Poland.** Every offer is placed on a dotted map of the country. Hovering a city shows how many offers it has, and a click filters the list to that city.

**Pipeline thinking.** Each offer gets a status (to review, check, fits, rejected) and a private note, so I always know what the next step is.

**Research shortcuts.** Under every offer there are one-click searches for the company's LinkedIn page, recruiters, sales leaders and recent news. This is how I find the right person to contact instead of just sending an application into the void.

**Application support.** One-click Excel export, and a "Tailor CV" button that hands the posting to Claude, where my CV lives (the panel itself never sees it). Its only purpose is to make my application as visible as possible when a company screens candidates with an ATS (applicant tracking system).

### Under the hood

Python serverless functions on Vercel, an incremental background crawler that respects the job boards' rate limits (shared cooldowns, adaptive pacing, resumable passes), results stored in Vercel Blob, a daily scheduled refresh, and a vanilla JavaScript frontend with dark and light themes. Building and running it taught me how scraping, caching, serverless limits and deployments work in practice.

### Why it is private

Job Pilot is a personal tool, built for my own needs as a hobby project. It reads publicly visible listings from third-party job boards, and publishing the application or its code would mean releasing a tool that collects their data at scale. I don't think that is fair to those platforms, and it was never the goal of this project. That is why:

**The repository is private.** No source code is published.

**The application is not public.** Its address is protected and not linked anywhere. It is a tool for one user, me.

**Only the screenshots are public.** They are there as a preview of a project I designed and keep using.

"Job Pilot" is simply the working name of this project. It is not a commercial product or a service.

I'm happy to show it live and walk through the design decisions and architecture in an interview.

### Tools for sales work, built as a hobby

Building tools like this is my hobby, and they directly make sales work easier: finding and prioritising the right companies, researching decision-makers and keeping a pipeline organised. I can put the same approach to work every day as a **Business Development Manager (BDM)**, **Sales Development Representative (SDR)** or **Business Development Representative (BDR)**. Job Pilot is the first of several projects, and each one teaches me something new about data, automation and shipping working software.

---

## What I bring

**7 years in sales:** prospecting, discovery, negotiation and closing.

**Product thinking:** I start from a real problem (finding fresh offers fast), design the solution myself and measure whether the result is better.

**Working with AI tools** to turn my own ideas into shipped, deployed software.

## Let's talk

I'm open to sales roles at tech companies. The quickest way to reach me is a message on [LinkedIn](https://www.linkedin.com/in/karol-hoffman-4a6a292ba/).

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Karol_Hoffman-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/karol-hoffman-4a6a292ba/)

---

## Po polsku

**Job Pilot** to narzędzie do szukania pracy, które sam wymyśliłem, zaprojektowałem i z którego korzystam codziennie. Zbiera w jednym panelu oferty sprzedażowe z czterech portali (Rocket Jobs, Just Join IT, No Fluff Jobs, OLX), pokazuje tylko świeże ogłoszenia z ostatnich 30 dni z branży IT i tech, nanosi je na mapę Polski i pozwala prowadzić status i notatkę przy każdej ofercie. Pod każdą ofertą są skróty do wyszukania firmy w sieci (LinkedIn, rekruterzy, szefowie sprzedaży, wiadomości), a przycisk "Dopasuj CV" służy wyłącznie temu, by moje zgłoszenie było jak najlepiej widoczne w systemach ATS.

Pomysł, wygląd i sposób działania aplikacji to moja inwencja twórcza: ja decyduję, co ma robić i jak wyglądać, sprawdzam każdą wersję i kieruję poprawkami. Claude pracuje wyłącznie jako programista, który zamienia te decyzje w kod. Aplikacja działa i nadal z niej korzystam.

**Dlaczego jej nie udostępniam:** to projekt hobbystyczny, stworzony na moje prywatne potrzeby, a korzysta z ogłoszeń z cudzych portali, więc nie chcę publikować narzędzia, które masowo pobiera ich dane. Repozytorium jest prywatne, adres aplikacji jest zabezpieczony i nigdzie niepodlinkowany, a publiczne są tylko zrzuty ekranu jako podgląd. "Job Pilot" to robocza nazwa projektu, a nie produkt komercyjny.

Hobbystycznie buduję narzędzia, które ułatwiają pracę w sprzedaży, i chętnie wykorzystam takie podejście na co dzień jako Business Development Manager, Sales Development Representative lub Business Development Representative. To pierwszy z kilku projektów, które zamierzam zrobić. Chętnie pokażę go na żywo podczas rozmowy.
