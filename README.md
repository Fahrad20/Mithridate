<h1 align="center">
  <picture>
    <source media="(max-width: 767px) and (prefers-reduced-motion: reduce)" srcset="assets/still/hero-mobile.svg">
    <source media="(max-width: 767px)" srcset="assets/hero-mobile.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/hero.svg">
    <img src="assets/hero.svg" width="100%" alt="Mithridate, a website security check. What outsiders can see on your site, and what to fix first. A drop falls into an apothecary jar, and thirty cells light up on it: 11 points found, then only 3 left after the repairs.">
  </picture>
</h1>

<p align="center">
  <a href="sample/corner-cafe.example-2026-11-16-en.pdf"><img src="assets/btn-sample.svg" height="40" alt="See a sample report"></a>
  <a href="README.ru.md"><img src="assets/btn-lang.svg" height="40" alt="Русская версия"></a>
</p>

Mithridate looks at a website from outside, as a visitor’s browser does, and checks thirty points. The report shows how urgent each problem is, which part of the site it is in and what it can lead to. It comes in English, Russian or Armenian, and the owner of the site can read it without a programmer.

## What you get

<p align="center">
  <picture>
    <source media="(max-width: 767px) and (prefers-reduced-motion: reduce)" srcset="assets/still/papers-mobile.svg">
    <source media="(max-width: 767px)" srcset="assets/papers-mobile.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/papers.svg">
    <img src="assets/papers.svg" width="100%" alt="Two documents, in English, Russian or Armenian. Charts: two sheets for anyone, how much was found, how urgent it is and where, but not what exactly. Detailed review: for those who repair, what was found, how to fix it and how to make sure.">
  </picture>
</p>

The charts do not say what exactly was found, so you can show them to a partner or a manager without giving away where the site is weak. Every problem is named only in the detailed review, under the same numbers. Whether the review is part of the order is agreed before the start.

Sample charts before and after the repairs, two pages each:

| Language | Before | After |
|---|---|---|
| **English** | [16 November](sample/corner-cafe.example-2026-11-16-en.pdf) | [7 December](sample/corner-cafe.example-2026-12-07-en.pdf) |
| **Russian** | [16 November](sample/corner-cafe.example-2026-11-16-ru.pdf) | [7 December](sample/corner-cafe.example-2026-12-07-ru.pdf) |
| **Armenian** | [16 November](sample/corner-cafe.example-2026-11-16-hy.pdf) | [7 December](sample/corner-cafe.example-2026-12-07-hy.pdf) |

<sub>The site corner-cafe.example is invented, here and in all the pictures.</sub>

## Thirty points, three questions

<p align="center">
  <picture>
    <source media="(max-width: 767px) and (prefers-reduced-motion: reduce)" srcset="assets/still/report-mobile.svg">
    <source media="(max-width: 767px)" srcset="assets/report-mobile.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/report.svg">
    <img src="assets/report.svg" width="100%" alt="The same thirty cells answer three questions. How urgent is it: 2 to fix now, 5 worth fixing, 4 could be better, 17 in order, 2 not checked. Where is it: connection, pages, visitors, server, mail and domain. What can it lead to: intercepted data, lost visitors, foreign code, leaked information, deception in your name.">
  </picture>
</p>

One cell is one point on every sheet. A number marks a point that was found, and the lowest numbers are the most urgent. A tick means that the point is in order. A question mark means that it could not be checked, and the report never counts such a point as fine.

There is no overall score. The big number is a count of what was found, because no source says how many marks a problem should cost.

## From a finding to the proof

<p align="center">
  <picture>
    <source media="(max-width: 767px) and (prefers-reduced-motion: reduce)" srcset="assets/still/review-mobile.svg">
    <source media="(max-width: 767px)" srcset="assets/review-mobile.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/review.svg">
    <img src="assets/review.svg" width="100%" alt="One point of the detailed review: the site opens without encryption. What was found, why it matters, how to fix it and how to make sure. A command is typed, the server answers with a redirect to https, and the point turns green.">
  </picture>
</p>

The detailed review opens with a list of work: what to do, who does it and how to tell that it is done. Then every point has its own card with the finding, the reason, the repair and a way to make sure. A link leads to the source of the rule, such as MDN, an RFC, Let’s Encrypt or OWASP.

## After the repairs

<p align="center">
  <picture>
    <source media="(max-width: 767px) and (prefers-reduced-motion: reduce)" srcset="assets/still/repeat-mobile.svg">
    <source media="(max-width: 767px)" srcset="assets/repeat-mobile.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/repeat.svg">
    <img src="assets/repeat.svg" width="100%" alt="The second check of the sample site. Thirty ribbons run from 16 November to 7 December: 8 points fixed, 0 new, 3 remaining and none of them urgent.">
  </picture>
</p>

The same check runs again and compares itself with the first one. A point counts as fixed only if the same place was read both times. Anything that could not be compared is listed with the reason.

## What is checked

<p align="center">
  <picture>
    <source media="(max-width: 767px) and (prefers-reduced-motion: reduce)" srcset="assets/still/house-mobile.svg">
    <source media="(max-width: 767px)" srcset="assets/house-mobile.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/house.svg">
    <img src="assets/house.svg" width="100%" alt="A site drawn as a corner café, seen from the street. Connection: is the lock on the door sound? Pages: what stands in the windows? Visitors: are the guests at ease outside? Server: what shows in the cellar window? Mail and domain: can others hang out your sign?">
  </picture>
</p>

The check opens the main page, up to four pages linked from it and one address that does not exist, to see the error page. It reads the answers of the server, the scripts of the site itself, the certificate and the DNS records of the domain, and asks the registry of the zone when the registration of the domain ends. The requests go one at a time with a pause between them, and links closed by `robots.txt` are left alone. Then Chrome opens the main page with an empty profile and without a click, because only a browser shows the cookies and scripts that a page adds later and what it was refused. When the site has no working list of allowed scripts (CSP), Chrome opens the same page two more times, to fit such a policy and to try it before anyone installs it. Advertising is not loaded.

<p align="center">
  <picture>
    <source media="(max-width: 767px) and (prefers-reduced-motion: reduce)" srcset="assets/still/checks-mobile.svg">
    <source media="(max-width: 767px)" srcset="assets/checks-mobile.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/checks.svg">
    <img src="assets/checks.svg" width="100%" alt="Thirty painted tiles, one for each point, in five rows: connection, pages, visitors, server, mail and domain. The tiles turn over and show the result of the sample.">
  </picture>
</p>

<details>
<summary><b>All thirty points</b></summary>

- **Connection:** access over HTTPS, the certificate, the move from HTTP to HTTPS, the address with and without www, outdated versions of TLS, the memory of HTTPS in the browser (HSTS).
- **Pages:** secret keys left in pages and scripts, forms that send data unencrypted, parts of a page loaded unencrypted, parts of the main page that the browser refused to load or run, JavaScript libraries and the framework of the site with known vulnerabilities, verification of outside scripts, the source code of scripts left open, the script policy (CSP).
- **Visitors:** protection of session cookies, display inside other people’s pages, guessing of file types, page addresses passed to other sites and, only with the owner’s written consent, pages that another site can read in the name of a visitor.
- **Server:** debug mode and details of errors shown to visitors, version numbers of the software and, only with the owner’s written consent, internal files left open.
- **Mail and domain:** when the registration of the domain ends, whether its signature in DNS is broken (DNSSEC), whether a forgotten name leads to a service that is gone and whether the certificate of the site is revoked (only when asked for), who may send mail from the domain (SPF), the keys that sign its mail (DKIM), whether mail to it has to be encrypted (MTA-STS), what happens to forged mail (DMARC), who may issue certificates (CAA).

</details>

## What the check does not do

- It does not sign in, guess passwords, send forms or try to break in.
- It does not ask for internal files without the written consent of the site’s owner.
- It does not see the admin panel, mistakes in the code or weak passwords. This is not a penetration test, and a report without findings does not prove that a site is secure.
- It does not send the address of the site to online scanners or databases. The registry of the zone hears the name of the domain, which it keeps itself. The point about forgotten names is looked at only when asked for, because [Cert Spotter](https://sslmate.com/certspotter/), a service that reads the open logs of certificates, then hears the name of the domain too. Only the names and versions of JavaScript libraries and of the framework go to [OSV](https://osv.dev/), an open database of vulnerabilities, and for five projects their names go to GitHub, where they publish their own advisories. These two can be switched off.

## How it is built

| Part | Built with |
|---|---|
| **Reading** | Python without third-party packages, no more than 100 requests to a site, and one visit to the main page in Chrome, three when a policy for scripts is fitted |
| **Rules** | 52 possible findings based on 43 primary sources, each due for another reading after 180 days |
| **Report** | SVG charts printed to PDF by Chrome, all texts in three languages |
| **Tests** | 518 automated tests |

The answers of a site are saved first and judged later without a network. So the report can be drawn again in another language, and the site is not asked twice. One of the tests makes sure that the charts give nothing away: two sites with different problems of the same urgency in the same places must get identical charts.

<sub>Counted on 31 December 2026.</sub>

## The name

King Mithridates VI of Pontus is said to have made so many antidotes that it was impossible to poison him. The remedy named after him went out of use only by the end of the 18th century. Pharmacies kept it in [delftware jars](https://wellcomecollection.org/works/sxfdvkmd) like the one at the top of this page.

## Order a check

1. **One check.** The charts and, if we agree on it, the detailed review.
2. **A check with repairs.** You choose the points by their numbers, I repair them, and a second check confirms the result.
3. **Security and search.** The same check together with a [Searchwright](https://github.com/Fahrad20/Searchwright) audit for search engines, which comes in English or Russian.

I check a site only when its owner orders it. We agree on the price and the date before the start.

<p align="center">
  <a href="https://t.me/fahrad_l">
    <picture>
      <source media="(max-width: 767px) and (prefers-reduced-motion: reduce)" srcset="assets/still/cta-mobile.svg">
      <source media="(max-width: 767px)" srcset="assets/cta-mobile.svg">
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/cta.svg">
      <img src="assets/cta.svg" width="100%" alt="What would the check find on your site? Send the address. The answer is a report in the language you choose. Write on Telegram: @fahrad_l.">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://t.me/fahrad_l"><img src="assets/btn-telegram.svg" height="40" alt="Telegram: @fahrad_l"></a>
  <a href="mailto:levonyanfahrad@gmail.com?subject=Mithridate"><img src="assets/btn-email.svg" height="40" alt="Email: levonyanfahrad@gmail.com"></a>
  <a href="https://www.linkedin.com/in/levonyanfahrad"><img src="assets/btn-linkedin.svg" height="40" alt="LinkedIn"></a>
  <a href="https://github.com/Fahrad20/Mithridate/issues/new?template=order.yml"><img src="assets/btn-order.svg" height="40" alt="Fill in a request on GitHub"></a>
</p>

<p align="center"><sub>A request on GitHub is public. For anything private, use Telegram or email.</sub></p>

<details>
<summary>Source code and rights</summary>

Mithridate is closed source, and this repository only shows how it works. Reusing the texts, the images or the sample reports requires written permission.

</details>

<p align="center">
  <a href="LICENSE">License</a>
</p>
