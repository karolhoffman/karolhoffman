# Hi, I'm Karol 👋

**Sales professional with 7 years of experience, moving into tech.**
I sell, and I build small tools that make my own sales work easier. Right now I'm looking for a sales role (junior and mid level) at a technology company, for example as a Business Development Representative (BDR) or Sales Development Representative (SDR).

*Cześć, jestem Karol. Od 7 lat pracuję w sprzedaży i wchodzę w branżę IT/tech. Poniżej opis projektu, który wymyśliłem, zaprojektowałem i z którego korzystam w czasie szukania pracy.*

---

## Job Pilot: a job-search tool I designed and use while I look for my next role

A job search is a sales process: a pipeline of opportunities, each with a status, a decision-maker and a next step. I was tired of checking four job boards by hand, so I designed one working panel for it. **It is live, it refreshes itself every day, and during the period I am between jobs it is the main tool I use to find and track sales roles in tech.**

![Job Pilot: overview with map of Poland](images/hero.jpg)

![Job Pilot: list of offers](images/offers.jpg)

*The screenshots above are a preview of the project (English interface, sample data). The working application runs on real, current offers and has a Polish and an English interface.*

### The idea behind it

Finding the right offer eats time: minutes every time I open a job board, and hours over a week spent scrolling through listings that were never relevant. The idea behind Job Pilot is to stop paying that price. Everything is in one place, already narrowed to my industry (IT, AI, SaaS) and to the roles I am looking for, so I open one page, see only what matters and act on it. The hours I save go into things that actually move me forward: reaching the right people, tailoring my applications and learning, including my university studies. It is the same logic I apply in sales: remove the manual, repetitive work so that time goes to the activities that produce results.

### The idea and the design are mine

The product idea, the way the application works and everything you see in it come from me: what each screen shows, how offers are filtered and ranked, the look and feel (dark and light themes, the dotted map of Poland, the layout), and the small details such as one-click research links under every offer. I specified every feature, reviewed every version and sent it back until it was right. Claude worked purely as my programmer, turning those decisions into code. I tested the result on real job boards and directed every fix.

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

**Only the screenshots are public.** They are there as a preview of a project I designed and use.

"Job Pilot" is simply the working name of this project. It is not a commercial product or a service.

I'm happy to show it live and walk through the design decisions and architecture in an interview.

### Tools for sales work, built as a hobby

Building tools like this is my hobby, and they directly make sales work easier: finding and prioritising the right companies, researching decision-makers and keeping a pipeline organised. I can put the same approach to work in my daily job as a **Business Development Representative (BDR)** or **Sales Development Representative (SDR)**. Job Pilot is the first of several projects, and each one teaches me something new about data, automation and shipping working software.

---

## What I bring

**7 years in sales:** prospecting, discovery, negotiation and closing.

**Product thinking:** I start from a real problem (finding fresh offers fast), design the solution myself and measure whether the result is better.

**Time efficiency:** I spot repetitive work and automate it, so my time goes to conversations and results instead of manual searching.

**Working with AI tools** to turn my own ideas into shipped, deployed software.

## Let's talk

I'm open to sales roles at tech companies. The quickest way to reach me is a message on [LinkedIn](https://www.linkedin.com/in/karol-hoffman-4a6a292ba/).

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Karol_Hoffman-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/karol-hoffman-4a6a292ba/)

---

## Po polsku

**Sprzedawca z 7-letnim doświadczeniem, wchodzący w branżę tech.**
Sprzedaję i buduję małe narzędzia, które ułatwiają mi pracę w sprzedaży. Obecnie szukam roli sprzedażowej (junior i mid) w firmie technologicznej, na przykład jako Business Development Representative (BDR) lub Sales Development Representative (SDR).

### Job Pilot: narzędzie do szukania pracy, które zaprojektowałem i używam w czasie szukania kolejnej roli

Szukanie pracy to proces sprzedażowy: lejek szans, z których każda ma status, decydenta i kolejny krok. Miałem dość ręcznego przeglądania czterech portali z ofertami, więc zaprojektowałem jeden działający panel. **Działa na żywo, odświeża się sam każdego dnia i w okresie, w którym jestem bez pracy, jest moim głównym narzędziem do znajdowania i śledzenia ofert sprzedażowych w branży tech.**

*Zrzuty ekranu na górze strony to podgląd projektu (angielski interfejs, przykładowe dane). Działająca aplikacja pracuje na prawdziwych, aktualnych ofertach i ma interfejs polski oraz angielski.*

#### Zamysł aplikacji

Znalezienie odpowiedniej oferty pochłania czas: minuty przy każdym wejściu na portal z ogłoszeniami i godziny w skali tygodnia, spędzone na przeglądaniu ofert, które nigdy nie były trafne. Zamysłem Job Pilota jest to, żeby przestać płacić tę cenę. Wszystko jest w jednym miejscu, od razu zawężone do mojej branży (IT, AI, SaaS) i do stanowisk, których szukam, więc otwieram jedną stronę, widzę tylko to, co ważne, i od razu działam. Zaoszczędzone godziny przeznaczam na rzeczy, które naprawdę popychają mnie do przodu: docieranie do właściwych osób, dopasowywanie aplikacji i naukę, w tym studia. To ta sama logika, którą stosuję w sprzedaży: usuwam ręczną, powtarzalną pracę, żeby czas szedł na działania, które dają wyniki.

#### Pomysł i projekt są moje

Pomysł na produkt, sposób działania aplikacji i wszystko, co w niej widać, pochodzi ode mnie: co pokazuje każdy ekran, jak oferty są filtrowane i układane, wygląd i charakter (jasny i ciemny motyw, kropkowana mapa Polski, układ strony) oraz drobne szczegóły, takie jak linki do researchu jednym kliknięciem pod każdą ofertą. Określiłem każdą funkcję, sprawdzałem każdą wersję i odsyłałem ją do poprawy, aż była taka, jak trzeba. [Claude](https://claude.ai) pracował wyłącznie jako mój programista, zamieniając te decyzje w kod. Wynik testowałem na prawdziwych portalach z ofertami i kierowałem każdą poprawką.

#### Co robi

**Jedna lista zamiast czterech kart.** Zbiera oferty sprzedażowe z Rocket Jobs, Just Join IT, No Fluff Jobs i OLX, łączy duplikaty i zostawia tylko oferty z ostatnich 30 dni, więc nic przeterminowanego do mnie nie trafia.

**Skupienie na tech.** Filtr zostawia tylko oferty związane z IT, AI, SaaS i podobnymi technologiami, czyli firmami, w których naprawdę chcę pracować. Filtry branży, miasta, trybu pracy i źródła oraz sortowanie od najnowszych do najstarszych zawężają wybór jeszcze bardziej.

**Mapa Polski.** Każda oferta jest naniesiona na kropkowaną mapę kraju. Najechanie na miasto pokazuje, ile ma ofert, a kliknięcie filtruje listę do tego miasta.

**Myślenie lejkiem.** Każda oferta dostaje status (do przejrzenia, sprawdzić, pasuje, odrzucone) i prywatną notatkę, dzięki czemu zawsze wiem, jaki jest następny krok.

**Skróty do researchu.** Pod każdą ofertą są wyszukiwania jednym kliknięciem: strona firmy na LinkedIn, rekruterzy, szefowie sprzedaży i najnowsze wiadomości. W ten sposób znajduję właściwą osobę do kontaktu, zamiast wysyłać zgłoszenie w próżnię.

**Wsparcie aplikowania.** Eksport do Excela jednym kliknięciem oraz przycisk "Dopasuj CV", który przekazuje ogłoszenie do Claude, gdzie jest moje CV (sam panel go nie widzi). Jego jedynym celem jest to, by moje zgłoszenie było jak najlepiej widoczne, gdy firma przesiewa kandydatów systemem ATS (applicant tracking system).

#### Pod maską

Funkcje serverless w Pythonie na Vercel, przyrostowy crawler działający w tle, który respektuje limity zapytań portali (wspólne czasy oczekiwania, adaptacyjne tempo, wznawialne przebiegi), wyniki zapisywane w Vercel Blob, codzienne zaplanowane odświeżanie oraz frontend w czystym JavaScripcie z ciemnym i jasnym motywem. Budowanie i uruchamianie go nauczyło mnie w praktyce, jak działają scraping, cache'owanie, limity serverless i wdrożenia.

#### Dlaczego jest prywatny

Job Pilot to osobiste narzędzie, zbudowane na moje potrzeby jako projekt hobbystyczny. Czyta publicznie widoczne ogłoszenia z zewnętrznych portali z ofertami pracy, a opublikowanie aplikacji lub jej kodu oznaczałoby wypuszczenie narzędzia, które masowo zbiera ich dane. Nie uważam tego za uczciwe wobec tych platform i nigdy nie było to celem tego projektu. Dlatego:

**Repozytorium jest prywatne.** Nie publikuję żadnego kodu źródłowego.

**Aplikacja nie jest publiczna.** Jej adres jest zabezpieczony i nigdzie niepodlinkowany. To narzędzie dla jednego użytkownika, czyli mnie.

**Publiczne są tylko zrzuty ekranu.** Służą jako podgląd projektu, który zaprojektowałem i używam.

"Job Pilot" to po prostu robocza nazwa tego projektu. To nie jest produkt komercyjny ani usługa.

Chętnie pokażę go na żywo i omówię decyzje projektowe oraz architekturę podczas rozmowy.

#### Narzędzia do pracy w sprzedaży, budowane hobbystycznie

Budowanie takich narzędzi to moje hobby i bezpośrednio ułatwiają one pracę w sprzedaży: znajdowanie i priorytetyzowanie właściwych firm, badanie decydentów i utrzymywanie porządku w lejku. To samo podejście mogę wykorzystywać w codziennej pracy jako **Business Development Representative (BDR)** lub **Sales Development Representative (SDR)**. Job Pilot to pierwszy z kilku projektów, a każdy z nich uczy mnie czegoś nowego o danych, automatyzacji i dostarczaniu działającego oprogramowania.

### Co wnoszę

**7 lat w sprzedaży:** poszukiwanie klientów, rozpoznanie potrzeb, negocjacje i domykanie.

**Myślenie produktowe:** zaczynam od prawdziwego problemu (szybkie znajdowanie świeżych ofert), sam projektuję rozwiązanie i sprawdzam, czy wynik jest lepszy.

**Efektywność czasu:** wychwytuję powtarzalną pracę i ją automatyzuję, dzięki czemu mój czas idzie na rozmowy i wyniki, a nie na ręczne szukanie.

**Praca z narzędziami AI**, by zamieniać własne pomysły w działające, wdrożone oprogramowanie.

### Porozmawiajmy

Jestem otwarty na role sprzedażowe w firmach technologicznych. Najszybciej skontaktujesz się ze mną wiadomością na [LinkedIn](https://www.linkedin.com/in/karol-hoffman-4a6a292ba/).
