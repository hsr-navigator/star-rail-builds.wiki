# Local Setup and Testing

This guide covers installing Node.js, checking that npm is available, installing project dependencies, and running the main local test commands.

| Table Of Contents |
|:-|
| 1. [Install Node.js](#install-Node-js)
| 2. [Check Node.js and npm](#Check-node-js-and-npm)
| 3. [Install Project Dependencies](#install-project-dependencies)
| 4. [Validate Content](#validate-content)
| 5. [Test the Production Build](#test-the-production-build)
| 6. [Run the Development Server](run-the-development-server)
| 7. [Recommended Check Before Submitting](recommended-check-before-submitting)
| * [Quick Reference](#quick-reference)
***



1. ## Install Node js

Download and install the current **LTS** version of Node.js from the official Node.js [website](https://nodejs.org/en/download). 

> [!tip]
> After installation, close and reopen your terminal or VS Code so the new commands are available.

> [!note]
> Node.js includes **npm**, so you normally do not need to install npm separately.

2. ## Check Node js and npm

Open a terminal and run:

```bash
node --version
```

Then check npm:

```bash
npm --version
```

If both commands print version numbers, Node.js and npm are installed correctly.

> [!tip]
> If either command says it is not recognized or not found, restart your terminal first. If it still fails, reinstall Node.js and make sure it is added to your system PATH.

3. ## Install Project Dependencies

Open the project folder in VS Code, then open a terminal in the repository root.

The terminal should be in the folder containing:

```text
package.json
package-lock.json
src/
```

Install the dependencies with:

```bash
npm install
```

For a clean install using the exact versions in `package-lock.json`, you can instead use:

```bash
npm ci
```

`npm ci` is especially useful when checking that the repository builds correctly from a clean state.

4. ## Validate Content

Run:

```bash
npm run validate
```

This checks the project's content files for problems such as invalid JSON, incorrect references, invalid IDs, or other supported content-validation errors.

> [!important]
> If validation succeeds, the command should finish without an error. Fix any reported validation errors before submitting your changes.

5. ## Test the Production Build

Run:

```bash
npm run build
```

This performs the full production build. Use this before submitting changes to make sure the website can build successfully.

> [!note]
> A successful build should complete without errors.

6. ## Run the Development Server

To starts the local development version of the site, run: 

```bash
npm run dev
```

The terminal will print a local address, usually similar to `http://localhost:4321/`. Open that address in your browser to preview your changes.

> [!tip]
> Keep the terminal running while using the development site. To stop the development server, press <kbd>Ctrl</kbd> + <kbd>C</kbd>

7. ## Recommended Check Before Submitting

Before submitting or pushing content changes, run:

```bash
npm run validate
npm run build
```

If both commands succeed, you can also use:

```bash
npm run dev
```

to visually check that your changes display correctly on the site.

## Quick Reference

```bash
node --version
npm --version

npm install

npm run validate
npm run build
npm run dev
```

[top](#local-setup-and-testing)