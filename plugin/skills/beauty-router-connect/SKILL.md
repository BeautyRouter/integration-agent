---
name: beauty-router-connect
description: Connect salon software to the Beauty Router API. Use for app tokens, br secrets create, user tokens, POST /v1/login, GET /v1/user, logout, deleting a salon location or a user, sandbox and production, salon software admin setup, allowed IPs, firewall hosts, token rotation, error handling, IDs, money, timestamps, paging, partial updates, and a review of a whole integration against the Beauty Router implementation guidelines.
---

# Beauty Router: connect

This skill covers what every Beauty Router integration needs: tokens, login, environments, setup, errors, and the API conventions. Salon software is the software you connect. Each location of a salon is its own salon location in Beauty Router, and one person who works at several locations is one user.

For the other parts, use `beauty-router-embed`, `beauty-router-orders`, `beauty-router-salon-locations`, `beauty-router-catalog`, and `beauty-router-webhooks`.

## Rules

### Tokens

- The app token stays on your server. Never put it in browser or mobile code, and never let it leave your security perimeter. Anyone who has it can log in as any user of your salon software and place orders for any salon location in your client base that has already added a payment card.
- Take the user and the salon location for `POST /v1/login` from your own session, never from what the browser sends, because the app token can log in any user.
- The user token can go to your frontend. It acts for one user only and lasts 24 hours.
- Both environments use one API base URL, `https://api.beautyrouter.com/v1`. The token decides the environment: a sandbox token works in the sandbox, and a live token in production.
- Each token starts with its type and its environment: `br-apptoken-live-`, `br-apptoken-sandbox-`, `br-usertoken-live-`, or `br-usertoken-sandbox-`.
- `POST /v1/login`, the two `DELETE /v1/salon-locations/…` endpoints, `GET /v1/catalog/files`, and `GET /v1/catalog/search` take the app token. Every other endpoint takes the user token, including `GET /v1/catalog/products/{productId}`.
- Send either token as `Authorization: Bearer <token>`.
- The admin area shows each app token once, so store it on your server right away. `br secrets create` writes a new token only to a git-ignored env file or to a secret store's command, and never prints it.
- There is no refresh token. When a request returns `401` with `user_token_expired` or `invalid_user_token`, call `POST /v1/login` again and repeat the request.

### Login

- `POST /v1/login` registers new salon locations and users, and logs in existing ones. There is no separate registration step, no password, and no email confirmation.
- Beauty Router works in the United States for now. For a salon location in another country, make no Beauty Router call (no `BeautyRouter.init`, no user token, no login, no product matching, no catalog search) and show nothing of Beauty Router: no navigation item, cart, verification, orders, product or reorder action, mobile web view, or note about it. A link to a Beauty Router page opens your salon software's home page instead. Read the country from your own data on the server. See Salon locations outside the US in https://docs.beautyrouter.com/guidelines.md.
- Every field of the login but `appSalonChainId` is required: `appUserId`, `firstName`, `lastName`, `email`, `appSalonLocationId`, `salonLocationName` (up to 40 characters), `country` (an uppercase two-letter code, such as `US`), `canOrder`, `canManageSalonLocation`, and `canReceiveOrderEmails`. Send them on every login, including when the token expires. A login without one, or with a `country` that is not such a code, fails with `validation_failed`.
- Send the location's ID as `appSalonLocationId` and its name as `salonLocationName`. A salon with three locations is three salon locations, and each one is verified and orders on its own. The latest `salonLocationName` wins at once, with no review, and `PUT /v1/salon-location` does not take the name.
- When your salon software has salon chains, send your ID for the chain as `appSalonChainId` (up to 128 characters) with every login of its locations, also when there is no gradual rollout, because other features can use it later. For a location without a chain, send an empty string, so a location that left its chain leaves it in Beauty Router too. A login without the field, or with `null`, keeps the chain the location has, so leave it out only when your salon software has no chains at all. The latest value you send wins. Letter case matters. Verification, payment cards, and orders stay separate for each location.
- Always check `marketplaceHidden` in the login response, also when your salon software has no gradual rollout. When it is `true`, the login still succeeds and the user token works, and your salon software hides every marketplace entry for that salon: no navigation item, cart, favorites, verification, orders, product or reorder action, mobile web view, or note about it. A link to a Beauty Router page opens your salon software's home page instead. A missing field means the marketplace is shown. It is `true` for every salon location outside the United States, with or without a gradual rollout, and for a salon the gradual rollout has not reached. Keep the answer together with the user token, and read it again at the next login. See Salons that do not have the marketplace yet in https://docs.beautyrouter.com/guidelines.md.
- With a gradual rollout, a salon software shows the marketplace to a part of its salon chains first, by a percent and a list of IDs in the production admin area. Beauty Router turns it on on request. Only the login checks it, so a change reaches a salon at its next login, up to 24 hours later. A chain that has the marketplace keeps it.
- The sandbox has no gradual rollout, so it returns `marketplaceHidden` only for a salon location outside the United States. To test the hidden state, log in a sandbox location with another `country`, such as `CA`, and set it back before you finish.
- `appUserId` names one person. Send the same `appUserId` for that person at every location where they work: Beauty Router keeps one user, with one name and email, and a changed name or email updates every location. When one person cannot work at several of your locations, make `appUserId` unique across your locations, for example by joining your location ID and user ID. Two people never share an `appUserId`.
- Before you build the login, ask the developer: can one person work at several of your salon locations, with one account in your salon software? The answer decides how `appUserId` is built. Do not guess it from the code alone.
- The token stands for the user at that salon location. `user.id` is the user at this location, so the same person has another `user.id` at another location.
- Send only an email the user has verified. Two users can have the same email. If emails must be unique in your salon software, check that yourself.
- `canOrder`, `canManageSalonLocation`, and `canReceiveOrderEmails` belong to the user at this location. Each login sets them, so the latest value wins.
- Keep `canManageSalonLocation` `true` for at least one user of each salon location. Only those users get the salon location emails.
- Send `canReceiveOrderEmails: true` for the users who handle orders. Order emails go to the location's users who have it and are not deleted.
- When a person leaves a location, call `DELETE /v1/salon-locations/{salonLocationId}/users/{userId}`. When a location leaves your salon software, call `DELETE /v1/salon-locations/{salonLocationId}`. Both take the app token and the IDs from the login, answer `204` also when repeated, and keep orders and history. The next login makes the location or the user active again, so stop logging them in.
- Beauty Router has no roles for the users of your salon software. Your salon software decides who gets which value.
- A login fails with status `400` and `field` set to `email` when the address cannot receive mail: `email_invalid_format`, `email_domain_not_found`, or `email_mailbox_not_found`. Ask the user to check the email or to give another one.
- A login can succeed with a `warnings` list: `email_mailbox_full` or `email_temporary_address`. If your salon software accepts such an address, it must handle users who do not receive the emails they expect. A warning comes only with the login that checked the email.
- In the sandbox, addresses at `example.com` skip the email check.

### Errors

- Match on `code`, never on `message`. `message` can change.
- `not_found` also covers an object of another salon location, so check that the user token belongs to the right salon location.
- `rate_limit_exceeded`: wait a moment and try again, with a longer wait after each failure.
- `internal_error`: try again later. If it keeps happening, send the request ID from the salon software admin area to dev@beautyrouter.com.
- `ip_not_allowed`: the token stays active. Add the address or its range in the admin area, or send the request from an allowed server.
- `origin_not_allowed`: add the origin in the admin area of this environment. A browser may report this as a CORS error instead.
- `salon_location_blocked`: write to dev@beautyrouter.com.
- `app_archived` (`403`): Beauty Router archived your salon software, so every app token and user token of the app fails, in both environments, until Beauty Router restores it. Write to dev@beautyrouter.com.
- A warning comes in a `warnings` list on a successful response. Nothing failed, so the request does not need repeating.

### Conventions

- Request and response bodies are JSON, so send `Content-Type: application/json`. The one exception is document uploads, where the body is the file itself.
- Every Beauty Router ID is `{prefix}-{base62}`, such as `prod-4Fz9QbX2kL`. Treat IDs as opaque strings. Do not parse them or assume their length.
- Your own IDs (`appSalonLocationId`, `appSalonChainId`, `appUserId`, `externalId`) are any string up to 128 characters.
- Send each field of an object once. A field sent twice fails with `validation_failed`.
- Timestamps are ISO 8601 in UTC, such as `2026-10-28T19:03:55Z`. A timestamp with a time zone fails with `validation_failed`. Dates without a time look like `2027-06-30`.
- Amounts are decimal numbers in dollars, with a `currency` field next to them. The currency is always `"usd"`. An amount with more than two decimal places fails with `validation_failed`.
- Never treat a `null` amount as `0`. An amount Beauty Router cannot work out is `null`, so do not show it as free.
- The API does not use `PATCH`. An endpoint accepts a partial update only when its documentation says so, as `PUT /v1/salon-location` does. Every other `PUT` endpoint takes the full value.
- If your servers can reach only listed hosts, allow `api.beautyrouter.com` for the API and `files.beautyrouter.com` for catalog files, product images, and logos, over HTTPS on port 443.
- Only some endpoints support paging, and each endpoint's documentation says whether it does. Those use `limit` (default 50, maximum 200) and `startingAfter` (the ID of the last item on the previous page). A paged list returns `data` and `hasMore`.

## How to do it

### Set up

1. There is no self-serve app registration, and a team gets no access before a call with the Beauty Router team, which checks every team first. A team with no app books a call at https://beautyrouter.com/contacts/#schedule or writes to info@beautyrouter.com. After the call, Beauty Router support registers the app and invites the team's first person to the salon software admin area, at `software.beautyrouter.com`. That person becomes the Owner and invites the rest of the team.
2. Build and test against the sandbox. One account in the admin area works in both environments, with an environment switch, and each environment has its own app tokens, origins, and settings. Only the Owner and users with the Integration role set up the integration and sign in to the MCP server and `br secrets create`.
3. Generate an app token in the admin area, or create it with `br secrets create --env sandbox --app-token dotenv:<a git-ignored env file>`. Add at least one origin, and set your app's name and all four URL templates: `orderUrl`, `productUrl`, `verificationUrl`, and `marketplaceUrl`.
4. Login needs the required settings of its environment, as Get access in https://docs.beautyrouter.com/support.md lists. Until they are set, login fails with `app_setup_incomplete`, and `missing` lists what to set.
5. Whether you need a webhook URL and secret is in Your webhook URL in https://docs.beautyrouter.com/webhooks.md. See `beauty-router-webhooks`.
6. To test in the sandbox, use the sandbox shortcuts (set a salon location's verification status, send a webhook event, list the sandbox emails) and the webhook relay `br listen`. Both are on the support page.
7. A payment card cannot be added in the sandbox yet, so no order can be placed or paid there: a quote reports `payment_card_required`. Test order pages and the webhook route with a draft. Sales tax in the sandbox is always `0`, and its catalog is a copy of production's that Beauty Router refreshes from time to time. See What differs in the sandbox in https://docs.beautyrouter.com/support.md.

### Log in a user

Whenever a user needs Beauty Router, your server makes this call, and your code has one path for new and returning users.

```bash
curl https://api.beautyrouter.com/v1/login \
  -H "Authorization: Bearer $BEAUTY_ROUTER_APP_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "appUserId": "staff-7731",
    "firstName": "Clara",
    "lastName": "Whitfield",
    "email": "clara.whitfield@example.com",
    "appSalonLocationId": "location-2048",
    "appSalonChainId": "chain-310",
    "salonLocationName": "Golden Hour Hair Studio",
    "country": "US",
    "canOrder": true,
    "canManageSalonLocation": true,
    "canReceiveOrderEmails": true
  }'
```

The response has `userToken`, `expiresAt`, `salonLocation.id`, `salonLocation.verificationStatus`, and `user.id`. Use `salonLocation.verificationStatus` to decide what to show the user. When it also has `marketplaceHidden: true`, hide the marketplace for this salon. Each login returns a new token, and the earlier ones keep working. Keep `salonLocation.id` and `user.id` if you will delete the location or the user later.

### Get the logged-in user

Call `GET /v1/user` with the user token, from your frontend or your server. The response has `id`, `canOrder`, and `canManageSalonLocation`. `id` is the same as `user.id` in the login response, and both rights come from the user's latest login at this salon location. Use them only to decide what to show: Beauty Router itself refuses an action the user may not do.

### Log out a user

Call `POST /v1/logout` with the user token, from your frontend or your server, when the user logs out of your salon software. The response is `204` with no body. The user's other tokens keep working.

### Delete a salon location or a user

From your server, with the app token:

```bash
curl -X DELETE https://api.beautyrouter.com/v1/salon-locations/loc-7Hk2pQx9Lm \
  -H "Authorization: Bearer $BEAUTY_ROUTER_APP_TOKEN"

curl -X DELETE https://api.beautyrouter.com/v1/salon-locations/loc-7Hk2pQx9Lm/users/user-3Vb8nWq1Rt \
  -H "Authorization: Bearer $BEAUTY_ROUTER_APP_TOKEN"
```

Deleting a location ends every user token of the location, and its users stay as they are. Deleting a user at a location ends that user's tokens there, and the user's other locations keep working. Both answer `204` with no body, also when repeated, keep orders, carts, and history, and send no webhook. An ID of another salon software fails with `not_found`. Calls with the app token on a deleted location keep working.

### Limit where app tokens work

Add IP addresses or ranges in the admin area. The list is empty by default, which allows every address, and each environment has its own list. Your servers need fixed outgoing addresses for this.

### Rotate an app token

1. Generate a new token in the admin area, with a lifetime that fits your rotation.
2. Put the new token on your server.
3. Limit the lifetime of the old token, so that it expires once all your servers use the new one.

User tokens stay valid when the app token that created them expires. If a token leaks, revoke it in the admin area. It stops working at once, and so does every user token it created.

### Go live

Switch the admin area to production, set up your salon software there, and switch the app token and the webhook secret to production. The API base URL stays the same. Repeat the sandbox setup there, because a change in the sandbox does not reach production.

### Find integration errors

The admin area lists the errors of the last 30 days, and each error links to its section in the errors page. Add a developer email, a Slack webhook, or both to get notified.

## Check against the guidelines

Before you call the work done, read https://docs.beautyrouter.com/guidelines.md and check the integration against its Users and access, Trust and brand, and Launch and upkeep sections. To review a whole integration, check every section. List each Required item the integration misses as a problem to fix, and each Recommended item it skips, with the screen or file where it belongs.

## Read for details

Read these pages for exact fields, codes, and steps. Do not guess them.

- Tokens, login, and environments: https://docs.beautyrouter.com/authentication.md
- IDs, money, timestamps, paging, and error shape: https://docs.beautyrouter.com/conventions.md
- Every error code and how to fix it: https://docs.beautyrouter.com/errors.md
- Admin area setup, sandbox tools, and integration errors: https://docs.beautyrouter.com/support.md
- The integration agent and the MCP server: https://docs.beautyrouter.com/ai-agent.md
- The steps of an integration: https://docs.beautyrouter.com/how-it-works.md
- What each feature offers, embedded or by API: https://docs.beautyrouter.com/features.md
- `POST /v1/login`: https://docs.beautyrouter.com/api/operations/login.md
- `GET /v1/user`: https://docs.beautyrouter.com/api/operations/getuser.md
- `POST /v1/logout`: https://docs.beautyrouter.com/api/operations/logout.md
- `DELETE /v1/salon-locations/{salonLocationId}`: https://docs.beautyrouter.com/api/operations/deletesalonlocation.md
- `DELETE /v1/salon-locations/{salonLocationId}/users/{userId}`: https://docs.beautyrouter.com/api/operations/deletesalonlocationuser.md
- The full API: https://docs.beautyrouter.com/openapi.yaml
