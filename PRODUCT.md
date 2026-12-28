# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Two audiences, equally important:

- **Newcomers deciding whether to join.** Students and student-minded people, often with no dance experience and no partner. They need to see what the club is, which course fits, when and where it runs, what it costs, and how to sign up.
- **Current course members.** They return to check upcoming lessons, dances, teachers, breaks, events and payment details.

Courses are aimed primarily at students and members of the Ostrobothnian student nations, but non-students can join too.

Secondary: volunteer board members and content editors who keep the site up to date.

## Product Purpose

The website of Pohjalaisten tanssikerho ry (POT), a non-profit partner dance club in Helsinki. It brings partner dancing to students through season-long weekly courses, short courses, dance parties and excursions. It succeeds when newcomers can confidently sign up for the right course and members can find current information without asking.

## Positioning

All four confirmed by the club:

- **Student community:** rooted in the Ostrobothnian student nations Vasa Nation (VN), Pohjois-Pohjalainen osakunta (PPO) and Etelä-Pohjalainen osakunta (EPO).
- **No partner needed:** partners rotate in lessons, so anyone can come alone. Dancing with your own partner is also possible.
- **Affordable, with professional teachers:** non-profit pricing, with lower prices for students and the lowest for student nation members.
- **Wide range of dances:** the common Finnish social dances, including lavatanssit, rock'n'swing and Latin dances.

## Operating Context

- Season courses run on Tuesdays in autumn and spring at Ostrobotnia ("Botta"), Töölönkatu 3 A, 5th floor, Helsinki.
- Levels: Alkeet (beginners), two Alkeisjatko groups with different dances, and Jatko (advanced). A course has 14 lessons, and the first two are free trials.
- Season sign-up is through a Google Form that changes each season. Payment is by bank transfer with a course-specific reference number.
- Taking a season course makes the participant a club member for that season.
- Members are also reached by email list, Facebook, WhatsApp and Instagram.
- The timetable, sign-up link and front page season text are updated by hand every season.

## Capabilities and Constraints

- Static Hugo site with SCSS, deployed on Netlify from `master`. The Hugo version is pinned in `netlify.toml`.
- Volunteers must be able to update content by editing simple Markdown (`content/`), JSON (`data/`) and YAML (`config/_default/params.yaml`) files, without coding.
- Supported screen widths are 320–1920 px, as stated in `README.md`.
- Keep the Finnish course and dance terms: Alkeet, Alkeisjatko, Jatko, kausikurssi, tiiviskurssi, tauko.
- **Open decision: English content.** The club is interested in offering some information in English. Scope, placement and wording are undecided.
- **Open decision: Swedish content.** `content/ry/kort-pa-svenska.md` is an unpublished draft from 2021 with outdated dates, prices and teachers. Do not publish it as is.

## Brand Commitments

- Names: Pohjalaisten tanssikerho ry, and POT for short.
- Keep the club logo and the student nations' coats of arms (`static/img/logo/`, `static/img/front-page/`).
- Use real photos of the club's own dancers, not stock or generated images.
- Finnish is the primary language.

## Evidence on Hand

- Timetable, dances and teachers: `data/courses.json`
- Prices and reference numbers: `data/prices.json`
- Course times: `data/coursesMeta.json`
- Board members: `data/board.json`
- Club photos: `static/img/picture/` (mobile and desktop versions), `static/img/board/`
- Dance descriptions: `content/blogi/tanssilajit.md`
- History on the front page: founded in the early 1980s, registered as an association in 2015
- No testimonials, ratings or press coverage were found in the repository. Do not invent any.

## Product Principles

1. Serve the newcomer and the returning member equally; neither should have to dig past the other's content.
2. Make it clear that you can come alone and without experience.
3. Keep dates, times, places and prices current and easy to find.
4. Every feature must be maintainable by volunteers who don't code.
5. Show the real club: its people, its community and its facts.
