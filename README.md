# Astro Starter Kit: Basics

```sh
npm create astro@latest -- --template basics
```

> 🧑‍🚀 **Seasoned astronaut?** Delete this file. Have fun!

## 🚀 Project Structure

Inside of your Astro project, you'll see the following folders and files:

```text
/
├── public/
│   └── favicon.svg
├── src
│   ├── assets
│   │   └── astro.svg
│   ├── components
│   │   └── Welcome.astro
│   ├── layouts
│   │   └── Layout.astro
│   └── pages
│       └── index.astro
└── package.json
```

To learn more about the folder structure of an Astro project, refer to [our guide on project structure](https://docs.astro.build/en/basics/project-structure/).

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |

## 🌍 Deployment

Live unter https://seb-horrem.de (Enhance, OpenLiteSpeed). Jeder Push auf `main` wird über die GitHub-Verbindung im Enhance-Panel deployt:

| Einstellung         | Wert                          |
| :------------------ | :---------------------------- |
| Branch              | `main`                        |
| Build-Befehl        | `npm ci && npm run build`     |
| Publish-Verzeichnis | `dist`                        |
| Node                | `>=22.23.4` (siehe `engines`) |

**404-Seite:** Astro erzeugt `dist/404.html`. OpenLiteSpeed liest `ErrorDocument` aus der `.htaccess` nicht, daher muss der Hoster in der vHost-Konfiguration einmalig `errorpage 404 { url /404.html }` setzen. Ohne diese Einstellung erscheint die Standard-Fehlerseite des Servers.

## 👀 Want to learn more?

Feel free to check [our documentation](https://docs.astro.build) or jump into our [Discord server](https://astro.build/chat).
