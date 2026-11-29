# Information Modeling Portfolio

**English** | [العربية](README.ar.md)

Ten database design projects from the Information Modeling Project (Faculty of Computers & Information, Helwan National University). Each one starts from a client's story, models it with the E-R approach, turns it into normalized relational tables, builds it in a database with real test data, and answers the queries the client needs. Every project lives in its own repository with the solution document, the E-R and logical diagrams, the SQL, the sample data, saved query results, the problems faced and an Arabic discussion-preparation file. This repository is the entry point.

## Projects at a glance

| # | Project | Domain | Database built | Repo |
| --- | --- | --- | --- | --- |
| 1 | Recall in Four Hours: A Food Factory's Lot Genealogy | Manufacturing traceability | 23 tables in 3NF, 9 triggers, 2 views, 16 queries | [recall-in-four-hours-lot-genealogy](https://github.com/Ibrahim-Al-Jid/recall-in-four-hours-lot-genealogy) |
| 2 | Wearing Many Hats: A Court Case Registry | Courts and judiciary | 16 tables in 3NF, 10 triggers, 3 views, 12 queries | [wearing-many-hats-court-case-registry](https://github.com/Ibrahim-Al-Jid/wearing-many-hats-court-case-registry) |
| 3 | Legal to Fly: Airline Crew Rostering | Aviation operations | 23 tables in 3NF, 15 triggers, 6 views, 16 queries | [legal-to-fly-crew-rostering](https://github.com/Ibrahim-Al-Jid/legal-to-fly-crew-rostering) |
| 4 | Whose Was It? Museum Provenance | Museums and collections | 10 tables in 3NF, 5 triggers, 2 views, 13 queries | [whose-was-it-museum-provenance](https://github.com/Ibrahim-Al-Jid/whose-was-it-museum-provenance) |
| 5 | The Prerequisite Maze: Curriculum and Timetable | Higher education | 16 tables in 3NF, 10 triggers, 3 views, 12 queries | [prerequisite-maze-curriculum-timetable](https://github.com/Ibrahim-Al-Jid/prerequisite-maze-curriculum-timetable) |
| 6 | Gam'eya: Rotating Savings Circles | Informal finance | 16 tables in 3NF, 16 triggers, 5 views, 14 queries | [gameya-rotating-savings-circles](https://github.com/Ibrahim-Al-Jid/gameya-rotating-savings-circles) |
| 7 | The Plot That Split: Farm Land and Crop History | Agriculture | 15 tables in 3NF, 13 triggers, 3 views, 12 queries | [plot-that-split-farm-land-crop-history](https://github.com/Ibrahim-Al-Jid/plot-that-split-farm-land-crop-history) |
| 8 | Family Tree With Doubt: Genealogy of Conflicting Records | Archival genealogy | 14 tables in 3NF, 15 triggers, 14 views, 17 queries | [family-tree-with-doubt-genealogy](https://github.com/Ibrahim-Al-Jid/family-tree-with-doubt-genealogy) |
| 9 | Scene 42: A Film Production Schedule | Film production | 22 tables in 3NF, 9 triggers, 6 views, 12 queries | [scene-42-film-production-schedule](https://github.com/Ibrahim-Al-Jid/scene-42-film-production-schedule) |
| 10 | Relief Convoy: Disaster Logistics | Humanitarian logistics | 24 tables in 3NF, 13 triggers, 3 views, 14 queries | [relief-convoy-disaster-logistics](https://github.com/Ibrahim-Al-Jid/relief-convoy-disaster-logistics) |

Every finished project runs on SQLite from a build script, and every number above comes from the repository itself, not from a plan.

## The ten projects

### 1. Recall in Four Hours: A Food Factory's Lot Genealogy

**Business problem.** A biscuit factory buys flour, nuts and chocolate in lots, mixes lots into batches, cuts batches into packs and ships pallets to distributors. When a supplier's lot is found contaminated, the factory has four hours to name the finished products and the shops that hold them. The reverse question matters too: what went into the pack a customer complained about.

**What the model covers.** Suppliers, ingredients and ingredient lots, recipes and recipe versions, production batches, rework of leftover dough into a later batch, packs, pallets, shipments, distributors and allergens. The genealogy runs in both directions through the merges and splits.

**Queries it answers.** Every pallet holding flour from lot L; every lot inside pack P; recipes that use an allergen, per version; rework quantity per batch.

**Repository:** [recall-in-four-hours-lot-genealogy](https://github.com/Ibrahim-Al-Jid/recall-in-four-hours-lot-genealogy) - 23 tables in 3NF, 9 triggers, 2 views, 16 queries, traces checked by an independent Python script, 16 bad inserts rejected, and a scale test on 1.5 million packs.

**Diagrams:** [conceptual E-R](https://github.com/Ibrahim-Al-Jid/recall-in-four-hours-lot-genealogy/blob/main/diagrams/conceptual_er.png) - [logical model](https://github.com/Ibrahim-Al-Jid/recall-in-four-hours-lot-genealogy/blob/main/diagrams/logical_model.png)

### 2. Wearing Many Hats: A Court Case Registry

**Business problem.** A court records cases, parties, lawyers, judges, hearings, documents, rulings and appeals. One person can be a plaintiff in one case, a witness in another and a judge in a third. Cases are appealed up to cassation, retried, merged and split; rulings are amended or overturned; some cases are confidential and parts of them must stay hidden from some roles.

**What the model covers.** Persons and organizations as parties, with the role each plays in each case; courts and chambers, judge panels with a presiding judge, hearings and their outcomes, documents with versions, rulings; appeal chains, merges and splits with dates; confidentiality levels and access grants.

**Queries it answers.** People who held more than one role; the complete appeal chain from a case; judges who sat on a panel whose ruling was overturned; cases postponed more than twice.

**Repository:** [wearing-many-hats-court-case-registry](https://github.com/Ibrahim-Al-Jid/wearing-many-hats-court-case-registry) - 16 tables in 3NF, 10 business-rule triggers, 3 views, 12 queries, an independent re-check of the four core queries, 16 bad statements rejected, and a scale test on 8,000 cases and 40,000 hearings.

**Diagrams:** [conceptual E-R](https://github.com/Ibrahim-Al-Jid/wearing-many-hats-court-case-registry/blob/main/diagrams/conceptual_er.png) - [logical model](https://github.com/Ibrahim-Al-Jid/wearing-many-hats-court-case-registry/blob/main/diagrams/logical_model.png)

### 3. Legal to Fly: Airline Crew Rostering

**Business problem.** Every flight needs pilots and cabin crew with the right qualifications and enough rest. Crew swap flights, call in sick and get reassigned during the month, and management wants to know immediately whether a change breaks a duty or rest rule, and who is qualified to replace someone.

**What the model covers.** Crew members, ranks, bases, qualifications with issue and expiry dates, aircraft types; flights and legs with the positions each leg needs; duty periods, assignments, swaps and absences; the rest and duty-hour rules written in business language, with a decision on where each one is enforced.

**Queries it answers.** Crew qualified for aircraft A with 12 hours of rest before leg L; legs with missing positions; crew whose qualification expires within 30 days and who are assigned after that date.

**Repository:** [legal-to-fly-crew-rostering](https://github.com/Ibrahim-Al-Jid/legal-to-fly-crew-rostering) - 23 tables in 3NF, 15 triggers enforcing the duty and rest rules, 6 views, 16 queries, a sample roster of 70 crew and 33 legs, and 16 rule tests that must be refused plus 3 that must be allowed.

**Diagrams:** [conceptual E-R](https://github.com/Ibrahim-Al-Jid/legal-to-fly-crew-rostering/blob/main/diagrams/conceptual_er.png) - [logical model](https://github.com/Ibrahim-Al-Jid/legal-to-fly-crew-rostering/blob/main/diagrams/logical_model.png)

### 4. Whose Was It? Museum Provenance

**Business problem.** A museum holds 80,000 objects whose ownership stories are incomplete: owned by a family until about 1920, sold in 1935 or 1937, confiscated, restored three times, loaned to six exhibitions, with fragments of the same object in other museums. Curators write "probably", give date ranges and cite sources that disagree. The museum must answer ownership questions without pretending to know more than it does.

**What the model covers.** Objects and their parts or fragments, owners as persons and institutions, ownership periods, acquisitions, loans, exhibitions, restorations, conservators and locations; sources and the claims they make, with a degree of confidence; events and how they relate to periods.

**Queries it answers.** Objects with an ownership gap of more than five years between 1933 and 1945; objects whose parts are held by different institutions; pairs of claims that contradict each other about the owner in the same period.

**Repository:** [whose-was-it-museum-provenance](https://github.com/Ibrahim-Al-Jid/whose-was-it-museum-provenance) - 10 tables in 3NF, 5 triggers, 2 views, 13 queries, the five key answers recomputed in independent Python, 12 bad-data tests, and two honest limits written into the problems log.

**Diagrams:** [conceptual E-R](https://github.com/Ibrahim-Al-Jid/whose-was-it-museum-provenance/blob/main/diagrams/conceptual_er.png) - [logical model](https://github.com/Ibrahim-Al-Jid/whose-was-it-museum-provenance/blob/main/diagrams/logical_model.png)

### 5. The Prerequisite Maze: Curriculum and Timetable

**Business problem.** A faculty has courses with prerequisites, co-requisites and equivalents. The curriculum changes every few years but each student stays on the curriculum they entered with. Every term, sections are scheduled into rooms and time slots with instructors and capacity limits, and students register, withdraw and retake courses. Management wants to ask which students can still graduate if a course is cancelled.

**What the model covers.** Courses and course versions, programs and curriculum versions, prerequisite rules with AND/OR logic and minimum grades, terms, sections, rooms, time slots and instructors; students, registrations, grades, retakes and withdrawals; equivalent courses across curriculum versions.

**Queries it answers.** Students blocked from a section by missing prerequisites; courses with no future sections that block someone's graduation; room and time double bookings.

**Repository:** [prerequisite-maze-curriculum-timetable](https://github.com/Ibrahim-Al-Jid/prerequisite-maze-curriculum-timetable) - 16 tables in 3NF, 10 business-rule triggers, 3 views, 12 queries, the three required audits re-checked in independent Python, 16 bad statements rejected, and a scale test on 72,000 registrations.

**Diagrams:** [conceptual E-R](https://github.com/Ibrahim-Al-Jid/prerequisite-maze-curriculum-timetable/blob/main/diagrams/conceptual_er.png) - [logical model](https://github.com/Ibrahim-Al-Jid/prerequisite-maze-curriculum-timetable/blob/main/diagrams/logical_model.png)

### 6. Gam'eya: Rotating Savings Circles

**Business problem.** In a gam'eya, twelve people pay a fixed amount every month and one member takes the whole pot each month in an agreed order. People swap turns, one member holds two shares, someone drops out mid-cycle, a guarantor covers a late payer, and the organizer keeps the book in a notebook. The organizer wants a fair, auditable record and no more disputes about who paid what.

**What the model covers.** Circles, members, shares, cycles and rounds, turn order and turn swaps; instalments, payouts, late payments and penalties; guarantors, the organizer, dropouts and replacements.

**Queries it answers.** Members who received the pot but have not fully paid; total owed by each member in each circle; the turn order after all swaps; late payments per member.

**Repository:** [gameya-rotating-savings-circles](https://github.com/Ibrahim-Al-Jid/gameya-rotating-savings-circles) - 16 tables in 3NF, 16 triggers, 5 views, 14 queries, an independent re-check of the four core queries, 31 bad statements rejected, a scale test on 1,000 circles, and the unsolved gaps written down instead of hidden.

**Diagrams:** [conceptual E-R](https://github.com/Ibrahim-Al-Jid/gameya-rotating-savings-circles/blob/main/diagrams/conceptual_er.png) - [logical model](https://github.com/Ibrahim-Al-Jid/gameya-rotating-savings-circles/blob/main/diagrams/logical_model.png)

### 7. The Plot That Split: Farm Land and Crop History

**Business problem.** A farming cooperative manages thousands of plots. Plots are divided between heirs, merged by buyers, rented per season to different farmers, planted with a different crop each season, irrigated from shared canals on a turn schedule, and tested for soil quality. To advise a farmer, the cooperative needs the history of the exact piece of land, even after its boundaries changed.

**What the model covers.** Plots and plot lineage with splits, merges and area shares; owners and tenants with periods; seasons, crop plans, actual crops, yields, fertilizer lots and inputs; canals, irrigation turns and soil samples.

**Queries it answers.** The crop history of the land that is now plot P, before it was split; plots irrigated from canal C in week W; farmers who rented two plots from the same owner in the same season.

**Repository:** [plot-that-split-farm-land-crop-history](https://github.com/Ibrahim-Al-Jid/plot-that-split-farm-land-crop-history) - 15 tables in 3NF, 13 triggers (rules R1-R10), 3 views, 12 queries, and both diagrams drawn from the live database.

**Diagrams:** [conceptual E-R](https://github.com/Ibrahim-Al-Jid/plot-that-split-farm-land-crop-history/blob/main/diagrams/conceptual_er.png) - [logical model](https://github.com/Ibrahim-Al-Jid/plot-that-split-farm-land-crop-history/blob/main/diagrams/logical_model.png)

### 8. Family Tree With Doubt: Genealogy of Conflicting Records

**Business problem.** A family-history association collects birth, marriage and death records, oral stories and photos from many branches of large families. Sources disagree on names, dates and parents. People marry several times, adopt children, have half-siblings, and the same person may appear twice under different spellings. Members want to ask how two people are related and still see where each claim came from.

**What the model covers.** Persons and name variants, events (birth, marriage, death, adoption), places and photos; parent-child links marked biological or adopted; partnerships with dates; sources and claims with a degree of confidence, and a way to say two records are the same person.

**Queries it answers.** Half-siblings of a person; all ancestors up to four generations; people whose sources give conflicting birth dates; duplicate candidates with the same name variant and birth year.

**Repository:** [family-tree-with-doubt-genealogy](https://github.com/Ibrahim-Al-Jid/family-tree-with-doubt-genealogy) - 14 tables in 3NF, 15 triggers, 14 views, 17 queries, the four core queries re-checked in independent Python, 33 bad statements rejected, and a scale test on 100,000 persons. Five unsolved problems are written down instead of hidden.

**Diagrams:** [conceptual E-R](https://github.com/Ibrahim-Al-Jid/family-tree-with-doubt-genealogy/blob/main/diagrams/conceptual_er.png) - [logical model](https://github.com/Ibrahim-Al-Jid/family-tree-with-doubt-genealogy/blob/main/diagrams/logical_model.png)

### 9. Scene 42: A Film Production Schedule

**Business problem.** A producer must shoot 120 scenes in 40 days. Scenes need actors who are free only on some days, locations with permits and travel time, props and vehicles, crew, and a time of day. Scenes are shot out of order and changes arrive at the last minute, so the schedule has to answer what can still be shot if an actor disappears for two days.

**What the model covers.** Script, scenes, characters, actors and the cast links; locations and permits, shooting days, call sheets, equipment, crew roles and availability; continuity items such as props and costume that must match between scenes.

**Queries it answers.** Scenes that need actor A on day D; days on which the permit of location L has expired; props used in scenes shot on different days.

**Repository:** [scene-42-film-production-schedule](https://github.com/Ibrahim-Al-Jid/scene-42-film-production-schedule) - 22 tables in 3NF, 9 business-rule triggers, 6 views, 12 queries, and both diagrams drawn from the model.

**Diagrams:** [conceptual E-R](https://github.com/Ibrahim-Al-Jid/scene-42-film-production-schedule/blob/main/diagrams/conceptual_er.png) - [logical model](https://github.com/Ibrahim-Al-Jid/scene-42-film-production-schedule/blob/main/diagrams/logical_model.png)

### 10. Relief Convoy: Disaster Logistics

**Business problem.** After an earthquake, donors send items in kind and money, warehouses hold stock, and convoys carry mixed loads to shelters while needs change by the hour. Items come in kits, some items can substitute others at a different ratio, items expire, and convoys are rerouted. Auditors must see where each donation ended up.

**What the model covers.** Donors and donations, items and categories, kits, warehouses and stock with expiry; shelters and their needs, convoys, vehicles, loads, routes and deliveries; substitution rules with ratios.

**Queries it answers.** Unmet needs per shelter and category; tracing a donation to every shelter that received part of it; expired stock in a warehouse; convoys carrying substituted items.

**Repository:** [relief-convoy-disaster-logistics](https://github.com/Ibrahim-Al-Jid/relief-convoy-disaster-logistics) - 24 tables in 3NF, 13 business-rule triggers, 3 views, 14 queries, the four required queries re-checked in independent Python, 30 bad-data rejections plus a positive control, and a volume scale test.

**Diagrams:** [conceptual E-R](https://github.com/Ibrahim-Al-Jid/relief-convoy-disaster-logistics/blob/main/diagrams/conceptual_er.png) - [logical model](https://github.com/Ibrahim-Al-Jid/relief-convoy-disaster-logistics/blob/main/diagrams/logical_model.png)

## How each project is built

- **From the story, not from a template.** The entity classes, the relationships and the awkward cases are pulled out of the client's story first. Every relationship is written as two sentences (must/may, one/one or more), and design decisions carry the alternatives that were rejected.
- **Normalized on paper, then in SQL.** A conceptual E-R diagram, a logical model in relational notation in 3NF with keys marked, and the normalization steps for at least two raw forms.
- **Rules in the database.** Business rules that must always hold are enforced by triggers, not left to the application, and each rule is tested with statements that have to be rejected.
- **Queries proved, not claimed.** The required queries run on real sample data with saved results, and the important ones are re-checked by an independent script that reads only the base tables.
- **Honest about limits.** Problems faced, unsolved gaps and scale-test times are written into each repository.
- **Explainable by every team member.** Each project has an Arabic discussion-preparation file that walks through the entities, the relationships, the rules and the queries.

## About

Maintained by [Ibrahim Hamdy](https://github.com/Ibrahim-Al-Jid). The projects are coursework for the Information Modeling course, Faculty of Computers & Information, Helwan National University.
