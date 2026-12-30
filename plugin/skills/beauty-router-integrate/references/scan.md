# Step 0: scan and preview

This step changes no code. It writes only `.beauty-router/integration.json`, at its end.

## Scan

Run `git log -30 --format=%s` and `git branch -a` yourself, and give `br-explorer` the project root and their output. It returns:

- the platforms (web, mobile web views, native mobile, desktop) and the stack of each;
- how to install, run, and sign in locally: the commands, the ports, the services it needs, and the seed users or test accounts it finds;
- how a signed-in user and their salon or location are read on the server, and the roles that exist;
- whether one person can work at several salon locations with one account, and where the IDs of the user and the location are read;
- whether the app groups salon locations into chains, companies, or groups, and where that ID is stored;
- where a salon location's country is stored, and whether the app has salons outside the United States;
- the main navigation, the settings pages, the onboarding, and where low stock or reorders show;
- the design system: the theme file, CSS variables, the component library, fonts, and the page layout;
- the database, the ORM, the migration tool, the background jobs, and where settings and secrets are read;
- whether the app has products or inventory, and how a product is stored;
- whether the app sends a Content Security Policy, and runs inside another site's frame;
- the commit and pull request habits, from the history and the repository files.

## Test login

Use a seed user or a documented test account when the scan found one. When it found none, ask the user once for a test account of the app. Keep it for this session only, and never write it to a file.

## Sandbox app token

In the same message as the decisions, ask the user to generate the app's sandbox app token in the salon software admin area, in the sandbox. A team cannot register an app in Beauty Router itself: Beauty Router support registers it and invites the team, so a user whose team has no app yet writes to info@beautyrouter.com. The rest of step 0 goes on while they wait.

Name the local env file from the scan, and check that git ignores it and does not track it, as the rules say. Then ask them to add `BEAUTY_ROUTER_APP_TOKEN=<the token>` to that file themselves, which keeps the token out of this conversation. When they paste a sandbox token here anyway, append it to the file with the shell, and never repeat it.

Then check it without reading it: `grep -q '^BEAUTY_ROUTER_APP_TOKEN=br-apptoken-sandbox-' <file>` must succeed. The development env file holds only sandbox values. When `grep -q 'br-apptoken-live-' <file>` succeeds, a live token is in it: tell the user to remove it from the file and revoke it, and go on only after they did. A live token belongs only in the file or secret store the user chooses for production at Finish.

## United States only

Beauty Router works in the United States for now. The US check is Required, not a decision: step 1 builds it, and every later step uses it. It needs one answer from the scan:

- When the app stores a country for each salon location, the check reads it.
- When the app stores no country, ask the user once whether every salon location is in the United States. On yes, the check is one constant in one place, with a comment that it waits for a country field. On no, ask where the country can be read.

Save the answer in `.beauty-router/integration.json` as `decisions.usCheck`: the field the check reads, or `constant`.

## One person at several locations

The login's `appUserId` names one person, and Beauty Router keeps one user, with one name and email, for each `appUserId`. How the app builds it is not a decision with a default: ask the developer once, in both modes, and do not guess it from the code alone. Tell them what the scan suggests.

Ask: can one person work at several of your salon locations, with one account in your app?

- On yes, `appUserId` is that person's ID in the app, the same at every location.
- On no, the app makes `appUserId` unique per location, for example by joining its location ID and user ID.

Save the answer in `.beauty-router/integration.json` as `decisions.appUserId`: `shared` or `per_location`.

## Salon chains

A salon chain is a company or group in the app that has several salon locations. An app that has chains sends the chain's ID as `appSalonChainId` with every login, also when it has no gradual rollout. It needs one answer from the scan:

- When the app stores a chain, company, or group for its salon locations, the login sends that record's ID, and an empty string for a location without one.
- When the scan finds none, the login leaves the field out. When the scan is unclear, ask the user once whether the app groups salon locations into chains.

Save the answer in `.beauty-router/integration.json` as `decisions.appSalonChainId`: the field the login sends, or `none`.

## Decisions

Propose a default for each decision from the scan and from the guidelines at https://docs.beautyrouter.com/guidelines.md. A Required guideline is not a decision: build it.

1. **Marketplace placement.** A top-level item in the main navigation is Required. Propose its label in the app's own words, and its position.
2. **Cart and favorites.** Recommended: their own entries next to the marketplace, or the cart in the header.
3. **Product details from the app's screens.** Whether a product, a supplier, or the cart opens in a drawer over the app's screen, as Recommended, or on its own page.
4. **Verification.** Where it goes in the salon location's business settings, which is Required. Whether it becomes an onboarding step, and whether a banner shows the status, which are both Recommended.
5. **Who can order, who manages the salon location, and who gets order emails.** Which of the app's roles get `canOrder`, `canManageSalonLocation`, and `canReceiveOrderEmails`. At least one user of each location keeps `canManageSalonLocation`, and at least one who handles orders keeps `canReceiveOrderEmails`.
6. **Orders in the app's database.** Whether the app keeps its own copy of orders, for its reports, inventory, or notifications. Step 4 adds a webhook endpoint when the app keeps orders or matches products (decision 7).
7. **Products.** When the app has products or inventory:
   - whether to match the products salons already typed in, which is Recommended;
   - whether adding a product picks from the Beauty Router catalog;
   - whether low stock opens a reorder.
8. **Mobile.** Which mobile screens open the marketplace in a web view.

Fast mode shows all of them on one screen, with the defaults, and asks the user to change any. Guided mode asks one at a time, with what each choice changes.

## Preview

1. Read the app's colors, font, and corner radius from its theme.
2. Save them as a sandbox design through the MCP server ([design.md](design.md)).
3. Get a preview link with `create_preview_link`, and open it in the user's browser as [loop.md](loop.md#5-hand-over) says. It shows the real marketplace with a verified demo salon location and prices, in the app's colors, before any code changes.
4. Ask the user to look at it while you start step 1.
