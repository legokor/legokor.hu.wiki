A projektek a `_projects` mappában laknak, minden projekt külön fájlban.

Az oldal tartalma a projekt leírása, ez tartalmazhat tetszőleges formázást. A releváns front matter tagek a következők:

- `layout`: `project`
- `title`: a projekt neve
- `preview`: a gyűjtőoldalon megjelenő kép a projekthez
- `introduction`: a projekt rövid leírása, ami a gyűjtőoldalon jelenik meg
- `complete`: igaz/hamis, befejezett-e a projekt
- `leader`: a projektvezető felhasználóneve
- `members`: lista, ami a projekttagok felhasználóneveit tartalmazza
- `status`:
  - `starting`: the project is just starting up, preparations are in progress
  - `active`: the project is running, the members are working on it
  - `inactive`: there is no active work in the project, but if someone is interested it can be revived (know-how is still here)
  - `finished`: the project has completed
  - `archived`: the project was not completed, and neither can be revived because of the loss of the know-how in the field