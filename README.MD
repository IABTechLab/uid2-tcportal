# Overview

TC Portal is the UID2 Transparency and Control Portal. It allows consumers to opt out of targeted advertising via UID2 and EUID.

The UID 2 Project is subject to Tech Lab IPR’s Policy and is managed by the IAB Tech Lab Addressability Working Group and Privacy & Rearc Commit Group. Please review the governance rules [here](https://github.com/IABTechLab/uid2-core/blob/master/Software%20Development%20and%20Release%20Procedures.md)

# Developer guide

## Prerequisites

- Node >=24.20.0
- Yarn 1.x: `npm install --global yarn`
- You will need to have [UID2 Operator](https://github.com/IABTechLab/uid2-operator) running somewhere in order to submit opt-outs.
-- Operator runs on port 8080 by default. If you provide the `port_offset` environment variable, it will add that value to the port it uses (e.g. with `port_offset=1200` it will run on port 9280).

## IDE & i18n

For translation support, use VS Code with the `i18n Ally` extension by Lokalise (it should be recommended when you open the project).

The extension should generally update the right locale (EUID or UID2) when editing template files. **Important Note:** Refactorings in the TypeScript files will only update one locale (EUID or UID2) - the extension doesn't handle the two-locales-for-the-same-file situation we have. Use care when editing strings in TypeScript files.

## Configuration

Create a file called `.env` in this folder. Variables defined in this file will be passed to the web server at startup as environment variables. At a minimum, it should contain the following:

```
OPTOUT_API_KEY=test-optout-key
OPTOUT_API_SECRET=734UijWRaviZ28bulrlO5yGsEUB5oQrTFHyVICWkCXo=
OPTOUT_ENDPOINT_URL=http://localhost:8080/v2/token/logout
RECAPTCHA_PROJECT_ID=
RECAPTCHA_V3_SITE_KEY=
GOOGLE_APPLICATION_CREDENTIALS="./creds.json"
TCP_SYSTEM_SECRET=
TCP_SYSTEM_SALT=
```

You should set the values to match your local test environment. The provided `OPTOUT_` values are taken from the test values in `/src/main/resources/com.uid2.core/test/clients/clients.json` in the UID2 Operator repo. You will need the Operator and Optout services (in other repos) running for opt-out requests to work. If you use the `port_offset` variable to run Operator on a different port, make sure you use a matching port number in `ENDPOINT_URL`.

To get values for the `RECAPTCHA_` settings, you will need to create your own keys. Google requires that reCAPTCHA use Google Cloud Platform (GCP) for managing reCAPTCHA keys.  You will need to create a reCAPTCHA v3 site key with domains set to `localhost` and `127.0.0.1`.  Also create a service account with the proper role (roles/recaptchaenterprise.agent).  Create a key for that service account and add it to a file called creds.json at the root of this project.  

`TCP_SYSTEM_SECRET` and `TCP_SYSTEM_SALT` are required - the server will log an error and exit on startup if either is missing. They're used to derive the key that encrypts identifiers passed through opt-out links, so set them to your own arbitrary values locally and to real secrets in deployed environments.

## Running in developer mode

1. Run `yarn` to install dependencies
2. Run either `yarn uid2` or `yarn euid` to launch the relevant site
3. Visit [localhost:3000](http://localhost:3000/). 

There's no hot reload, but content should be served straight from the repo and so changes should be reflected as soon as you refresh your browser.

If port 3000 is in use and you need to use a different port, and a line to your `.env` file (where `nnnn` is the port you want to run on):
```
PORT=nnnn
```

## Running tests

Run `yarn test`. Tests live next to the code as `src/**/*.test.ts`, and `src/jest.setup.ts` provides the environment variables the app reads on import, so no `.env` is needed. Test files are excluded from `tsconfig.json` so they never land in `build/`; ESLint uses `tsconfig.eslint.json`, which includes them.

## Confirming it works!

The actual deployment will use the two dockerfiles to build images for deployment. Before you request a merge, make sure it works in both! This is a production-like test - the dev experience won't be quite as good. From this folder:

```
docker build --pull --rm -f "Dockerfile_euid" -t euid-tcportal "."
docker run -dp 3000:3000 euid-tcportal
```

You should then be able to visit [localhost:3000](http://localhost:3000/) to see the container running. Replace `Dockerfile_euid` with `Dockerfile_uid2` and `euid-tcportal` with `uid2-tcportal` (both commands) to run UID2 instead.

If port 3000 is in use and you need to run it on a different port, replace the *first* 3000 in the `docker run` command with the port you want to use (ensure the second one is still `3000`).

To shut down the Docker instance, run `docker stop containerID` where `containerID` is the ID returned by the `docker run` command when you launched it.

**Disclaimer**

THE STANDARDS, THE SPECIFICATIONS, THE MEASUREMENT GUIDELINES, AND ANY OTHER MATERIALS OR SERVICES PROVIDED TO OR USED BY YOU HEREUNDER (THE "PRODUCTS AND SERVICES") ARE PROVIDED "AS IS" AND "AS AVAILABLE," AND IAB TECHNOLOGY LABORATORY, INC. ("TECH LAB") MAKES NO WARRANTY WITH RESPECT TO THE SAME AND HEREBY DISCLAIMS ANY AND ALL EXPRESS, IMPLIED, OR STATUTORY WARRANTIES, INCLUDING, WITHOUT LIMITATION, ANY WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, AVAILABILITY, ERROR-FREE OR UNINTERRUPTED OPERATION, AND ANY WARRANTIES ARISING FROM A COURSE OF DEALING, COURSE OF PERFORMANCE, OR USAGE OF TRADE. TO THE EXTENT THAT TECH LAB MAY NOT AS A MATTER OF APPLICABLE LAW DISCLAIM ANY IMPLIED WARRANTY, THE SCOPE AND DURATION OF SUCH WARRANTY WILL BE THE MINIMUM PERMITTED UNDER SUCH LAW. THE PRODUCTS AND SERVICES DO NOT CONSTITUTE BUSINESS OR LEGAL ADVICE. TECH LAB DOES NOT WARRANT THAT THE PRODUCTS AND SERVICES PROVIDED TO OR USED BY YOU HEREUNDER SHALL CAUSE YOU AND/OR YOUR PRODUCTS OR SERVICES TO BE IN COMPLIANCE WITH ANY APPLICABLE LAWS, REGULATIONS, OR SELF-REGULATORY FRAMEWORKS, AND YOU ARE SOLELY RESPONSIBLE FOR COMPLIANCE WITH THE SAME, INCLUDING, BUT NOT LIMITED TO, DATA PROTECTION LAWS, SUCH AS THE PERSONAL INFORMATION PROTECTION AND ELECTRONIC DOCUMENTS ACT (CANADA), THE DATA PROTECTION DIRECTIVE (EU), THE E-PRIVACY DIRECTIVE (EU), THE GENERAL DATA PROTECTION REGULATION (EU), AND THE E-PRIVACY REGULATION (EU) AS AND WHEN THEY BECOME EFFECTIVE
