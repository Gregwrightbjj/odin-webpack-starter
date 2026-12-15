# Odin Webpack Starter

A reusable browser project with Webpack, ESLint, and Prettier configured. The sample page shows **Odin Webpack Starter** and **JavaScript is running.** on a white card against a dark navy background. Use it to check that the HTML, JavaScript, and CSS are connected before replacing the sample with your own app.

See the [captured starter preview in Full_Stack](https://github.com/Gregwrightbjj/Full_Stack/blob/main/README.md#reusable-starter). Compare the title, the navy background with its white card, and the message the script writes after it loads.

For the full fresh-clone sequence, including how to check the copied npm scripts and confirm the production build created `dist/index.html`, see the [Webpack starter setup walkthrough](https://github.com/Gregwrightbjj/Full_Stack/blob/main/GIT_CHEAT_SHEET.md#reuse-a-webpack-starter-with-a-github-template).

## Starter preview

| Script unavailable | Script loaded |
| --- | --- |
| ![Webpack starter card showing Waiting for JavaScript](docs/screenshots/webpack-starter-broken-browser.png) | ![Same starter card showing JavaScript is running](docs/screenshots/webpack-starter-browser.png) |

**How to read it.** Compare the line under the heading. The heading comes from HTML and the card and background come from CSS. **Waiting for JavaScript…** is the original HTML text. **JavaScript is running.** appears once the script finds the status paragraph and changes it.

The left capture deliberately makes the built script, `index.mjs`, return **404** while the built HTML and CSS still load. If you see that message unexpectedly, open **F12 → Console** and **Network**, refresh, and check for the first script error or failed request. In your source, the script tag in `src/index.html` points to `./index.js`. In the production preview, Webpack rewrites that tag and the server needs to serve all the files from `dist/` together. If the script loads successfully, check for a runtime error and confirm that the script and the paragraph use the same `status` ID.

## Quick navigation

- [Starter preview](#starter-preview)
- [Create a project from this template](#create-a-project-from-this-template)
- [Run the local preview](#run-the-local-preview)
- [Live reload in WSL](#live-reload-in-wsl)
- [Check JavaScript with ESLint](#check-javascript-with-eslint)
- [Run Prettier](#run-prettier)
- [Build the production files](#build-the-production-files)
- [Know what goes where](#know-what-goes-where)
- [Troubleshooting](#troubleshooting)

## Create a project from this template

Use this template for a new Webpack browser project, such as [Project 12 · Weather App](https://github.com/Gregwrightbjj/odin-weather-app). A plain GitHub repo fits terminal scripts such as Recursion, and a small Jest setup fits Testing Practice. [Setup choices for the Odin projects](https://github.com/Gregwrightbjj/Full_Stack/blob/main/README.md#reusable-starter)

1. On this GitHub repository, choose **Use this template → Create a new repository**. Give your app its own repo name.
2. In the new repo, open **Code → SSH** and copy its clone URL.
3. Use the commands below in Ubuntu WSL. This example uses `odin-weather-app`. For a different app, use its SSH URL and folder name. If you already cloned it, skip the clone command and enter the existing folder.

```bash
# Go to the folder that holds your Odin project repositories.
cd /mnt/c/Users/lilti/Full_Stack/repos

# Download the new project from GitHub over SSH.
git clone git@github.com:Gregwrightbjj/odin-weather-app.git

# Enter the new project so npm will read its package.json.
cd odin-weather-app

# Confirm the path ends in /repos/odin-weather-app.
pwd

# Confirm fetch and push both point to the new project's GitHub repo.
git remote -v

# Check the Node version in this WSL terminal.
node --version

# Confirm package.json defines the four shortcuts before running them.
npm pkg get scripts.dev scripts.build scripts.lint scripts.format:check

# Install the exact tool versions listed in package-lock.json into node_modules/.
npm ci

# Build the starter and list the generated homepage if the build succeeds.
npm run build && ls -l -- dist/index.html

# Open the project folder in VS Code so Explorer shows its files.
code .
```

**What these commands do.** Git downloads the repository and its history into `odin-weather-app`. The folder changes put the following project commands inside the clone. VS Code opens the named files or folder for editing. npm installs the versions recorded in the lockfile into node_modules. npm prints the project’s saved script definitions so you can check the setup. Webpack builds the browser-ready files in dist and the file listing checks that dist/index.html exists. The version command prints what this terminal is actually running. Git shows the configured remote address for this checkout.

For the tool versions in this lockfile, use **Node v22.15.0 or newer within Node 22**, or **Node v24 or newer**. The template provides the npm commands, config files, and sample page. `npm ci` downloads the packages those commands run. When sharing changes to dependencies, commit the updated `package.json` and `package-lock.json` together. [GitHub template repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-template-repository) · [npm ci](https://docs.npmjs.com/cli/v11/commands/npm-ci/)

Expect four script names and a file named `dist/index.html`. The file confirms that Webpack wrote a production homepage. Next, open the preview to confirm the page also works in the browser before editing `src/`.

## Run the local preview

```bash
# Start the server and open the URL it prints. Expect a white card on navy
# with the title Odin Webpack Starter and the text JavaScript is running.
npm run dev
```

**What these commands do.** Webpack starts the local development preview.

Open the address Webpack prints, usually [http://localhost:8080/](http://localhost:8080/). Look for the title, **JavaScript is running.**, and the dark navy background. Those are your checks that HTML loaded, the script ran, and the CSS was applied. Saving a source file triggers an update. Use **Ctrl+C** in the terminal running Webpack when you want to stop it.

## Live reload in WSL

If refreshing still shows the old page, check whether Webpack compiles again after a save. WSL can miss file-change notifications for projects on the Windows drive under `/mnt/c`. Polling checks for saved changes every second. The settings are in [`webpack.config.js`](webpack.config.js). `watchOptions.poll` sets the one-second interval in development, `ignored` skips installed packages, and `devServer.watchFiles` watches the HTML for browser reloads.

Here’s the config to look for beneath `devtool` in the object Webpack reads. New repos created from the updated template already have it. In an older clone with the same config structure, add `watchOptions` above the existing `devServer` block.

```javascript
    // Check source edits every 1000 milliseconds in development.
    watchOptions: {
        poll: mode === "development" ? 1000 : false,
        ignored: /node_modules/,
    },

    // Watch the source HTML for the browser reload signal.
    devServer: {
        watchFiles: ["./src/index.html"],
    },
```

**What this code does.** Webpack polls for changed files once per second during development when the mode check is true. Restarting the preview makes it read the updated configuration.

After updating the config, stop the running server once with **Ctrl+C**. Then start it again in Ubuntu WSL.

```bash
# Enter this project's repository.
cd /mnt/c/Users/lilti/Full_Stack/repos/odin-webpack-starter

# Start the development preview with polling enabled.
npm run dev
```

**What these commands do.** The shell changes the working folder to `/mnt/c/Users/lilti/Full_Stack/repos/odin-webpack-starter`. Webpack starts the local development preview.

Open the address Webpack prints. Change the `Odin Webpack Starter` heading in `src/index.html` and save. Look for a successful rebuild in the terminal and the new heading in Chrome. Restore the original heading and save again. If the terminal compiled and manual refresh shows the edit, check the browser’s reload connection separately.

**Red overlay on every reload?** If the trace starts with `chrome-extension://…/injectScript.js`, test the same URL in Incognito with the extension off. In your regular window, open `chrome://extensions/`, enable **Developer mode**, and match the ID in the stack trace to the extension’s card. Temporarily switch that extension off and retest. [Chrome extension settings](https://support.google.com/chrome/answer/2664769) · [Exact config, one-session test, and troubleshooting](https://github.com/Gregwrightbjj/Full_Stack/blob/main/JAVASCRIPT_CHEAT_SHEET.md#fix-stale-webpack-previews-and-live-reload-in-wsl)

## Check JavaScript with ESLint

```bash
# Check JavaScript under src/ using the rules in eslint.config.js.
npm run lint
```

**What these commands do.** ESLint checks the JavaScript and reports the file and line for any rule violations.

Success may be quiet after npm prints `eslint src/`. If you see a report, look at the filename, line, and rule name. For example, misspelling a variable can trigger `no-undef`. The config tells ESLint that the JavaScript in `src/` runs in a browser, where names such as `document` are already available. The VS Code ESLint extension is optional and can show the project's lint reports in the editor. [ESLint CLI](https://eslint.org/docs/latest/use/command-line-interface)

## Run Prettier

Prettier standardizes the layout of your code, such as indentation and line breaks. This project’s `.prettierrc` contains `{}`, which uses Prettier’s defaults. Run these commands from the project root after `npm ci`.

```bash
# Check formatting across src/. This reports differences without editing files.
npm run format:check

# Format just one file and save the changes to it.
npx prettier src/index.js --write

# Or format all supported source files under src/, including HTML, JS, and CSS.
npx prettier src/ --write

# Review the changed source lines before you commit. A clean diff is quiet.
git diff -- src/

# Check formatting again. Expect all matched files to use Prettier code style.
npm run format:check
```

**What these commands do.** Prettier checks the formatting and lists files that need changes. Prettier rewrites the named files in the project’s formatting style. Git shows the requested file changes so you can inspect them before saving a commit.

Choose the one-file or whole-folder command based on what you want to fix. A failed check lists the files Prettier would change. A passing check prints that all matched files use Prettier code style. Prettier can clean up a messy line while leaving a misspelled variable in place. Use `npm run lint` for the JavaScript rule check.

**Run Prettier inside VS Code.** In your **WSL: Ubuntu** window, open **View → Extensions**, search for `@id:esbenp.prettier-vscode`, and install **Prettier - Code formatter** if needed. With a source file open, use **Ctrl+Shift+P → Format Document With… → Prettier**. Save, and run `npm run format:check` in the terminal to check all of `src/`. The extension gives you the editor command. The project already has its own package version and config for the shared terminal check. [Prettier CLI](https://prettier.io/docs/cli) · [Prettier editor integration](https://prettier.io/docs/editors)

## Build the production files

```bash
# Write the production HTML, JavaScript, and CSS into dist/.
# Run ls only if Webpack reports a successful build.
npm run build && ls -l dist/index.html
```

**What these commands do.** Webpack builds the browser-ready files in dist and the file listing checks that dist/index.html exists.

Development preview output can stay in memory. The build writes actual files you can serve or publish. Edit the source in `src/`, then build again to update `dist/`.

To see the production files locally, use a second WSL terminal and run:

```bash
# Serve only the built folder on local port 8000. Requires Python 3.
python3 -m http.server --bind 127.0.0.1 --directory dist 8000
```

**What these commands do.** Python serves the built files in dist on localhost port 8000 while the terminal process runs.

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) and look for the same title, JavaScript message, and dark navy background. Press **Ctrl+C** to stop the server.

**What you just did.** You built a browser-ready copy of the starter. Webpack read the project files and wrote `dist/index.html` with its built assets. That file is the entry page for the version you can publish.

## Know what goes where

| File or folder              | What it does                                                                               |
| --------------------------- | ------------------------------------------------------------------------------------------ |
| `src/index.html`            | Provides the page structure and loads the JavaScript entry with a module script tag.       |
| `src/index.js`              | Imports the CSS and changes the status text when JavaScript runs.                          |
| `src/styles.css`            | Sets the card layout and colors.                                                           |
| `webpack.config.js`         | Starts at the HTML entry, follows its imports, and writes the production build to `dist/`. |
| `eslint.config.js`          | Applies the recommended JavaScript rules and recognizes browser names in `src/`.           |
| `.prettierrc`               | Chooses the project's formatting settings. An empty object uses defaults.                  |
| `package.json`              | Lists the dev dependencies and names the npm shortcuts.                                    |
| `package-lock.json`         | Records the exact package versions npm should restore.                                     |
| `node_modules/` and `dist/` | Hold installed packages and generated files. Git ignores these folders.                    |

**Follow one example.** If the terminal says `Missing script: "dev"`, npm stopped while looking for the shortcut in `package.json`. If Chrome shows the starter title and **Waiting for JavaScript…**, the browser has already opened the HTML. Start with the terminal's project folder in the first case. Open **Network** and look for the script request in the second.

## Troubleshooting

| What you see | What it means | What to check first |
| --- | --- | --- |
| The terminal says `Missing script: "dev"` or `"build"`. | npm could not find that shortcut in the current project's `package.json`. Webpack never started. | Check the terminal folder and the saved shortcuts using the commands below. |
| The terminal finds the shortcut, then says it can't find Webpack. | npm found the instructions, but the tool those instructions call may be missing from this clone. | From the project root, use the install step under **Create a project from this template** to restore the packages from the lockfile. |
| The page shows **Waiting for JavaScript…**, or the deployed app is blank. | The HTML may have loaded while its JavaScript failed to load or run. | In Chrome, open **F12 → Network** and refresh. Look for the app's script, such as `index.mjs` in the production build. A `404` means the server couldn't find it at that address. If it loaded, check **Console** for the first error from the app. |
| The title and JavaScript message show, but the styling is missing. | The page and script ran. The stylesheet may be missing from the build or the server. | Check that `src/index.js` imports `./styles.css` and that the file is saved beside it. In a deployed build, look for the CSS request in **Network**. |
| `dist/index.html` is missing. | The preview server can show a page without writing a production build to disk. | Run the steps under **Build the production files**. Read the first error if the build fails. |
| Prettier lists files. | Those files differ from the project's formatting rules. | Follow **Run Prettier** to format them and rerun the check. |

**How to read it.** Start with where the symptom appears. A missing shortcut is a terminal problem. A `404` for the built script is a browser request problem. On GitHub Pages, click the failed request to see the exact URL the browser asked for, then compare it with the files in the published branch. The built HTML and its script and stylesheet need to be published together.

```bash
# Show where npm is looking. Expect the path to end in your project's folder.
pwd

# Show the saved shortcuts. Expect dev and build inside the scripts object.
npm pkg get scripts
```

**What these commands do.** npm prints the project’s saved script definitions so you can check the setup. The printed path confirms which folder the following commands use.

## What you just did

You copied a working browser-project setup and verified each tool’s job. The development server shows the starter page while you edit, the production build writes `dist/index.html`, and ESLint and Prettier check the saved files. Those checks give you a known starting point before you add project code.
