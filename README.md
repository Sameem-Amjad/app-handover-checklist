# The app handover checklist: what to get from a developer before they go

The canonical version of this checklist, with the reasoning behind each check, is at https://thedevorax.tech/insights/app-handover-checklist. This repository holds the same checks and their tests.

Last updated: 2026-11-30

30 checks in 8 groups.

## Code and repository

### Have the repository transferred to a GitHub organisation or account you own, with its whole history.

**Test:** On GitHub, the owner shown before the repository's name should be your organisation or account, and its Settings page should open for you. In a clone, git log --reverse --format='%ad %s' | head -3 should show commits from the start of the project, not only the day it was handed over. Then build it from a fresh clone, as in [the security checklist's repository check](https://thedevorax.tech/insights/vibe-coded-app-security-checklist#item-repo-owned).

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-repo-transfer)

### Get every branch, tag and piece of unfinished work pushed to the repository, not only the main branch.

**Test:** In a fresh clone, run git for-each-ref --sort=-committerdate --format='%(committerdate:short) %(refname:short)' refs/remotes to list every branch with the date of its last commit. Ask about each branch you don't recognise, and check that the newest date matches the last work your developer showed you.

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-all-branches)

### Get a list of every environment variable the app needs and where each value comes from, with no values stored in the repository.

**Test:** Look for a .env.example file in the repository that lists names only. Then list the names the code actually reads: from the repository's root, run grep -rhoE "(process\.env|import\.meta\.env)\.[A-Z0-9_]+" src | sort -u (point it at the folder that holds the source, often src or app). Every name it prints should be on the list, with the service it belongs to.

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-env-names)

### Make sure the database schema is in the repository as migration files, up to the last change your developer made.

**Test:** In the repository, look for a migrations folder (supabase/migrations, prisma/migrations or a drizzle folder) whose newest file is dated near your developer's last change. Ask whoever takes over to build a scratch database from those files and compare its tables with the live ones.

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-migrations)

## Accounts and ownership

### Find out whose card pays for each service the app runs on, and move every bill to your company's card.

**Test:** Start from the [account table in the security checklist](https://thedevorax.tech/insights/vibe-coded-app-security-checklist#item-accounts-owned) and add a column for who pays. In each service's billing page, the card on file should be yours. Search your developer's invoices for any service you didn't know about.

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-who-pays)

### Move the hosting project into a team or account you own.

**Test:** In the host's dashboard, the project should sit under your team, with you in the owner role. Add back any integration the move dropped, then start a new deployment and check that the live site still loads.

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-hosting-project)

### Move the database project into an organisation you own, or get added as its owner.

**Test:** In Supabase, your organisation's page should list the project, with you as Owner. In Firebase, the project's permissions page should list you as Owner, with the invitation accepted rather than pending.

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-database-project)

### If an AI builder made the app, get the project into a builder workspace you own.

**Test:** Open the project from your own account: it should be in your workspace, with you as its owner. Reconnect the project's Git connection to a repository you own, because the move disconnects it, and set up any app connectors again. If the project is already in your workspace, [Lovable's projects page](https://docs.lovable.dev/features/projects/overview) says an owner or admin who removes a member chooses who inherits that member's projects. For Base44, Bolt or Replit, follow the builder's own help on moving a project.

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-builder-workspace)

### Hold the domain in a registrar account in your company's name, and keep a copy of every DNS record.

**Test:** Sign in to the registrar yourself: the domain should be listed in your account, with auto-renew on. Copy every DNS record from the DNS provider's dashboard, and check mail still resolves: dig +short MX yourdomain.com should list your email provider's servers. If the DNS is hosted somewhere else, such as Cloudflare or Vercel, check that account is yours too.

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-domain-dns)

### Take the previous developer off each account only after its transfer is complete.

**Test:** Add two columns to your account table, transfer done and access removed, with dates. When both are filled in, open that service's members page: your developer shouldn't be listed. Then turn on [two-factor sign-in for everyone left](https://thedevorax.tech/insights/vibe-coded-app-security-checklist#item-two-factor).

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-remove-access-last)

## Secrets and access

### Replace every key and password your previous developer could see at the provider that issued it, then update the app to use the new one.

**Test:** Check the Git history first, with [the history check in the security checklist](https://thedevorax.tech/insights/vibe-coded-app-security-checklist#item-git-history). Then, for each environment variable, create a new key at the provider, update it where the app reads it, deploy, and check that the old key fails. For a Stripe secret key, curl -s -o /dev/null -w "%{http_code}" https://api.stripe.com/v1/balance -u YOUR_OLD_SECRET_KEY: should print 401. For Supabase, [its API key docs](https://supabase.com/docs/guides/api/api-keys) describe creating new keys and then turning off the legacy ones.

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-rotate-keys)

### Review the repository's deploy keys, webhooks and Actions secrets, and remove any nobody can account for.

**Test:** In the repository's Settings, open Deploy keys, Webhooks, and Secrets and variables. Name the service each entry belongs to, delete the ones nobody can name, and overwrite the secrets you keep with new values, since a stored secret can be replaced but not read back.

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-repo-settings)

### Move the outside services registered on your developer's email to accounts your company owns.

**Test:** List every outside service the app calls: the environment variables and the packages in package.json are the quickest map. Sign in to each one yourself. Where you can't, open an account in your company's name, issue new keys and switch the app over. For sign-in with Google, the Google Cloud project that holds the sign-in client should list you as an Owner.

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-service-accounts)

### Move every password your developer sent you into a password manager your company controls, changing each one as you go.

**Test:** Search your messages with the developer for password, key, token and login. Every login you find should be in the password manager with a new value, and the old value should no longer sign in.

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-shared-logins)

## Data and backups

### Take your own database backup now, and keep it outside the project and outside your developer's accounts.

**Test:** Have a developer run pg_dump "YOUR_CONNECTION_STRING" --no-owner --no-privileges -f backup.sql, using a pg_dump at least as new as the database's PostgreSQL version, then restore the file into a scratch database and compare the row counts of your main tables. On Lovable's built-in backend, use its export instead: [the restore check in the security checklist](https://thedevorax.tech/insights/vibe-coded-app-security-checklist#item-restore-test) has the steps.

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-own-backup)

### Download the files your users uploaded, because a database backup does not include them.

**Test:** In the storage dashboard, note how many files each bucket holds, download them, and check your copy has the same number. Keep it with your database backup.

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-storage-files)

### Find out where your users' accounts and passwords live, and whether they can move with the app.

**Test:** In the sign-in dashboard, note how many users there are. On a Supabase backend, a developer can count them with the query select count(*) from auth.users, run on the live database and on your restored backup: the two numbers should match.

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-user-accounts)

## Build and release

### Install and build the app from a fresh clone with the exact package versions it was built with.

**Test:** In an empty folder, clone the repository and run npm ci, then npm run build (or the yarn or pnpm equivalents, if the repository uses one of them). Both should finish without errors, and without any file copied in by hand apart from the environment variables.

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-lockfile-build)

### Deploy one small change to the live app yourself, from the repository you now own.

**Test:** Change one line of visible text on a branch, merge it, and watch it go live through your own hosting team. If the release needed anything outside the repository and your accounts, add it to the handover note.

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-deploy-yourself)

### Get a test account for each kind of user, and a test mode for payments, that work without your developer.

**Test:** Sign in with each test account in a private window and reach the main screens. Then make one purchase in Stripe's test mode, or in the store's sandbox for in-app purchase, and check it unlocks what it should.

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-test-setup)

## Payments

### Become the owner of the Stripe account, not only a member of its team.

**Test:** In Stripe's team settings, your name should carry the Owner role. If your developer still holds it, they invite you as a Super Administrator and transfer ownership from there.

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-stripe-owner)

### Check that every Stripe webhook endpoint points at your own app, and roll each signing secret.

**Test:** In Stripe's webhook settings, each endpoint's address should be on your domain or your host, and its recent deliveries should have succeeded. Roll the signing secret, update it where your app reads it, and confirm new events still arrive. [The signature check in the security checklist](https://thedevorax.tech/insights/vibe-coded-app-security-checklist#item-webhook-signature) tests the code side.

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-stripe-webhooks)

### Confirm payouts go to your company's bank account and that the Stripe account's business details are yours.

**Test:** In Stripe's payout settings, the bank account should end in your company account's last four digits, and the business details should carry your company's legal name. If the account was opened for your developer's own business, ask Stripe Support what changing that involves before you move anything.

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-payout-details)

## Store accounts

### Move the iOS app into your own Apple developer account with Apple's app transfer.

**Test:** Before the transfer, check [Apple's criteria](https://developer.apple.com/help/app-store-connect/transfer-an-app/app-transfer-criteria/): at least one released version, nothing in review or waiting for release, and no clashing in-app purchase product IDs. Once your developer starts it, accept it from your account: [Apple's acceptance page](https://developer.apple.com/help/app-store-connect/transfer-an-app/accept-an-app-transfer/) gives you 60 days and says completion can take up to two business days. Afterwards, the app should be listed in your App Store Connect with you or your company as the seller. See also [submitting under your own account](https://thedevorax.tech/insights/vibe-coded-app-security-checklist#item-own-developer-account).

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-apple-app-transfer)

### Before the Apple transfer starts, settle the subscription shared secret, Sign in with Apple and push notification credentials.

**Test:** Ask your developer to confirm each step in writing before they start the transfer. Afterwards, generate your own shared secret and push key, update the servers that use them, and send a test notification to a TestFlight build.

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-apple-transfer-prep)

### Move the Android app into your own Google Play developer account.

**Test:** Before the transfer, download the earnings and bulk export reports from the old account. Afterwards, the app should appear in your own Play Console. Link Firebase, Analytics and Google Cloud to your account again, and set up your test groups again.

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-play-app-transfer)

### Get the Android upload key and its passwords, or plan to request a new upload key.

**Test:** In Play Console, the app's signing settings should show that Google holds the app signing key. Keep the upload keystore file and both passwords in your password manager, then build a release with them and upload it to internal testing to prove they work.

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-android-signing)

## Documentation

### Get a written list of what is finished, what is half-done and what was never started, with the branch or ticket for each.

**Test:** Open the app in a private window and try each item on the list, marking it works, partly works or missing. Everything marked finished should work from start to end without the developer's help.

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-status-list)

### Get a short handover note on how to run, test and deploy the app, how its parts fit together, and its known bugs.

**Test:** Give the note and the environment variables to someone who has never seen the app: they should be able to run it on their own computer and deploy a change using the note alone. Every known bug should have a line saying where it shows up.

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-handover-note)

### Get the design files, brand assets and store listing material into accounts you own.

**Test:** In Figma or your design tool, the files should be in your team, with you as owner. Keep the app icon source, the store screenshots and the listing text in your own drive, and check that your privacy policy address is on your own domain.

[Why it matters, on the checklist page](https://thedevorax.tech/insights/app-handover-checklist#item-design-files)

## Licence

Published under CC BY 4.0 (see LICENSE.md). Credit DevoraX with a link to the checklist page. Passages quoted from platform documentation stay under their owners' terms.
