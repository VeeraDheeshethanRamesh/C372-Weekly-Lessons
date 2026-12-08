# C372 Weekly Lessons

AY2026 Semester 2 — Payment Technologies.

## Lesson code

Each ZIP contains a separate lesson snapshot. Download and extract the required lesson before opening it in VS Code.

| Archive | Contents |
| --- | --- |
| Lesson01-Source.zip | Original Lesson 1 PetCareApp starter code |
| Lesson05-Source.zip | Completed Lesson 5 MVC app snapshot |
| Lesson06-Source.zip | Local Lesson 6 MVC app snapshot |
| Lesson08-Source.zip | Completed Lesson 8 app snapshot |
| Lesson13-Source.zip | Local Lesson 13 payments app snapshot |

Lesson 14 was supplied as slides and a worksheet; no separate application source was present. Other lessons will be added when their code is available. These snapshots do not assert that every weekly activity has been completed.

## Running a lesson

1. Extract its ZIP and open the extracted lesson folder.
2. Run `npm install`.
3. Configure MySQL and the database settings required by that lesson. Database passwords and payment provider keys are omitted from this public repository; configure your own environment variables. Older lesson snapshots may need their database port adjusted for your local MySQL instance.
4. Review the supplied SQL before using it: some classroom setup scripts drop and recreate tables. Use a separate practice database.
5. Run `node app.js` (or the start script listed in the lesson package.json).

CA and FA projects are maintained in their own separate repositories.
