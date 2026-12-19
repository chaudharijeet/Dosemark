# Dosemark

**Two strips of the same medicine. One batch is recalled. Which strip is it?**

Dosemark gives each purchase a simple mark you can draw on the outer envelope. A recall shows the mark alongside the manufacturer, batch and purchase date. Even a finished packet can trigger a later alert.

[**Open the live demo**](https://chaudharijeet.github.io/Dosemark/) · [Download ZIP (12 MB)](https://github.com/chaudharijeet/Dosemark/raw/refs/heads/main/Dosemark.zip) · [Printable packets](public/assets/classroom-kit.pdf) · [Demo guide](docs/demo.md) · [How the code works](docs/how-it-works.md)

![Dosemark dashboard showing the triangle-and-dot packet for Novacil batch NV-2841 and six medicines](docs/dashboard.png)

## Try it in one minute

1. [Open Dosemark](https://chaudharijeet.github.io/Dosemark/) in a browser. No installation or login is required.
2. Select **Review alert**. The fictional recall covers batch `NV-2841`, marked with a triangle and dot.
3. Compare `NV-3012`. It belongs to another purchase of the same medicine, marked with a cross. A different batch does not guarantee safety.
4. Return to **My medicines** and try **Scan packet → Try sample**. Verify each suggested field before saving.

Use **Demo mode** to record a sale as a pharmacy, draft a notice as the editor, publish it as the reviewer and return to the customer inbox. The [classroom scenarios](docs/demo.md) include a missing batch, a cut strip, a withdrawal and a recall that arrives after treatment ended.

> **Classroom project.** Use fictional data only. Pharmacies, regulatory notices and message deliveries are simulated. Never make treatment decisions using this demo.

**Going offline?** Choose **Save offline copy** in the page footer, or download and unzip **Dosemark.zip**. Open **Dosemark.html** in a current desktop browser. The copy starts with fresh fictional records.

## Two ways to run it

| | GitHub Pages and offline demo | Full Web Technology project |
|---|---|---|
| Runtime | PHP 8.4.29 compiled to WebAssembly | PHP 8.4 on a local web server |
| Data | SQLite in the browser, saved locally when storage is available | MySQL 8.4 in a Docker volume |
| Start | Open the live link or the extracted HTML file | Run `./bin/start` |
| Best for | Trying the experience or presenting offline | Studying PHP requests, sessions, SQL and migrations |

The portable edition uses a [pinned pre-release browser build](browser/README.md) of PHP. Each browser profile and site can have separate records. Clearing browser data may remove them. The ZIP contains a fresh demonstration and does not export anyone’s saved entries.

## Run PHP and MySQL

Install and start [Docker Desktop](https://www.docker.com/products/docker-desktop/). Open Terminal and run the following commands.

```sh
git clone https://github.com/chaudharijeet/Dosemark.git
cd Dosemark
./bin/start
```

Open [localhost:3000](http://localhost:3000). The first build requires internet access. If port 3000 is occupied, use `PORT=3010 ./bin/start` and open [localhost:3010](http://localhost:3010).

`bin/setup` generates a random database password in the ignored `.env` file. Keep it private. A new guest starts with 11 fictional packets. To revisit a server workspace, use **Account & preferences** to create a practice account with a made-up username and a password used only for this exercise.

| Task | Command |
|---|---|
| Check the services | `docker compose ps` |
| Stop and retain data | `docker compose down` |
| Restart | `docker compose up --wait` |
| Rebuild after editing | `./bin/start` |
| Run PHP and database checks | `docker compose exec -T web sh bin/check` |

## Explore the implementation

- [Matching and purchase rules](app/domain.php) handle exact batches, unknown batches, all-batch notices, corrected alerts, earlier sales and one-use receipts.
- [HTTP handling](app/http.php) checks requests and keeps the practice roles separate. [Database migrations](database/) define the relational model.
- [On-device label reading](public/assets/label.js) extracts a candidate from a single English label. Images remain on the device.
- [Browser build instructions](browser/README.md) explain how to reproduce the offline package and verify its runtime.
- [Test workflow](.github/workflows/checks.yml) covers the server and the downloadable ZIP.

For browser tests, install Node.js LTS. With the local server running, run `npm ci --ignore-scripts`, `npx playwright install chromium`, then `npm test`. Run `node tests/offline.cjs` to exercise the ZIP separately.

## Sharing and safety

Share the [live demo](https://chaudharijeet.github.io/Dosemark/), the [project page](https://github.com/chaudharijeet/Dosemark) or the downloadable ZIP. Never distribute a local database, a personal browser profile or a working folder with credentials. The development server is for local demonstrations. Read the [security notes](SECURITY.md) before deployment.

[Asset licenses and credits](docs/licenses/README.md) · [Browser runtime sources](browser/README.md#runtime-provenance)
