# Business Informatics Coursework

Practice projects and exercises from the 2024–25 software development and informatics courses at HTL Spengergasse in Vienna. Each exercise runs independently. The original assignment material and some interfaces are in German.

## Selected exercises

| Exercise | Stack | What to look at |
| --- | --- | --- |
| [Rail ticket machine](2025-03-18_plf-swp/) | HTML, CSS, JavaScript | DOM events, state, fare calculation and simulated payments. |
| [Deno and Hono web server](2025-03-03__webserver/) | JavaScript, Deno, Hono | Static assets and JSON routes. |
| [SQL exercises](#sql-exercises) | SQL, SQLite coursework | Joins, filters and grouped queries across sample tables. |

## Rail ticket machine

Open [index.html](2025-03-18_plf-swp/index.html) from a local checkout in a browser. Select a destination, enter the number of passengers, insert simulated credit and buy a ticket. The exercise displays the fare, receipt, change and cumulative takings.

![Rail ticket machine displaying a receipt for two passengers, an €80 fare and €20 change](docs/ticket-machine.png)

## Deno and Hono web server

Install [Deno 2](https://docs.deno.com/runtime/getting_started/installation/), then run the server from the exercise directory.

```sh
cd 2025-03-03__webserver
deno run --frozen --allow-net --allow-read=static main.js
```

Open `http://localhost:8000/` for the HTML page. The server also provides JSON responses at `/obj`, `/arr`, `/rnd` and `/rnda`. The last two return a random number and an array of random numbers, respectively.

```sh
curl http://localhost:8000/arr
```

## SQL exercises

The queries target the table schemas from their assignments. Create or load those tables in a scratch SQLite database before running an exercise.

- [Product sales and customer visits](2025-03-018infi/) cover joins and aggregation.
- [Country and customer filters](2025-18-02/bigcountries.sql/) cover conditional filters and missing values.

For example, after creating a `world` table with the `name`, `population` and `area` columns, run the country filter from the repository root:

```sh
sqlite3 scratch.sqlite < 2025-18-02/bigcountries.sql/bigcoutries2.sql
```

## Development checks

Run the existing Deno starter test from the repository root.

```sh
deno test --frozen main_test.ts
```

The optional Node.js and SQLite exercises in [test/](test/) have a separate dependency manifest. Use `npm ci` in that directory to restore the dependencies from its lockfile.
