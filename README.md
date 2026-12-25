# Bill Ledger

A single-page monthly bill checklist that keeps a real payment history — one entry
per bill per month, so editing this month never overwrites last month.

- Pick the date each bill was actually paid
- Tag every payment with the account it came from
- Monthly / quarterly / half-yearly / yearly / one-time schedules, so a bill only
  shows up in the months it's genuinely due
- Two currencies side by side with separate totals
- List or tile layout for bills
- Light and dark themes

## The four pages

- **Bills**: what is left to pay this month, a short **Needs you** list (only when
  something does), then what is coming up. Paid bills fold away. The button next to
  the month arrows filters by country or account and switches list or tiles.
- **Accounts**: what you owe, what is in your accounts and what is free on cards.
  Cards you update yourself come first, then the ones that update themselves, bank
  accounts, loans and investments.
- **Activity**: one month or week at a time, one currency at a time. Tap a bar to
  change the period.
- **More**: settings, one line each: sync, backup, reminders, the iPhone shortcuts,
  sources, hidden bills and appearance.

Adding a bill, card, account or loan shows just its form and a **Save** button.

## Privacy

**This repository contains no personal data, and the site never sends any.**

There is no server and no analytics. The app only contacts its own site, to check for
a newer version, and GitHub if *you* turn on sync. Everything
lives in your own browser's `localStorage`, and the only way data leaves the device
is when *you* tap **Back up**, which writes a JSON file you choose the location for.

Note that a GitHub Pages site is publicly reachable by URL even when the repository
is private — which is exactly why the app ships empty. Your bills arrive by
restoring your own backup file on your own phone.

## Use it on an iPhone

1. Open the site in Safari
2. Share → **Add to Home Screen** — it then runs full-screen like an app
3. On an empty app tap **Restore from a file** (later: **More → Backup**) and pick your backup

> Heads-up: a page added to the Home Screen gets its **own** storage, separate from
> Safari's. Set it up in whichever one you plan to use, or restore the same backup
> into both.

## Logging a spend

Tap the big **+** at the bottom. The keypad is already up: type the amount, and
a card is already picked (cards you update yourself come first, the rest are behind
**Another card**), tap what
it was for (Groceries, Dining, Fuel…), optionally type where, and tap **Log**. A
place you've used before fills in its category by itself.

Opening `…/bill-ledger/#add` goes straight to that screen.

Updating a card or account balance no longer deletes the spends logged before
it: they're marked settled, so they stop counting toward the live balance but
stay in **Activity** with their categories.

## Log from anywhere on your iPhone (Back Tap)

Double-tap the back of the phone and a Shortcut asks *which card*, *how much*
and *what for* — no need to open the app. Needs **Sync** (below).

1. On the iPhone open **More → Double-tap to log** (or open
   `Log Spend.shortcut` from this site) and tap **Add Shortcut**. When it asks,
   paste a GitHub token with **Contents: Read and write** on your data repo —
   the same kind of token sync uses.
2. **Settings → Accessibility → Touch → Back Tap → Double Tap → Log Spend**.
3. Open the ledger once after updating, so it publishes your card list for the
   shortcut.

How it works: the shortcut reads your card list from the `quick` block the app
writes into `bill-ledger.json`, then drops one small file per spend into
`inbox/` in the data repo. The next time the app opens (or comes back to the
foreground) it files those as spends, saves the ledger, and only then deletes
the inbox files. Each entry's id comes from its file name, so a retry never
counts a spend twice. An entry naming a card that doesn't exist is left in the
inbox and flagged under **Needs you**.

The token lives inside the shortcut on your phone. `tools/build_shortcut.py`
regenerates the shortcut (then sign it with
`shortcuts sign --mode anyone --input unsigned.shortcut --output "Log Spend.shortcut"`).

## Log Apple Pay taps automatically

`Log Apple Pay.shortcut` runs from a Wallet **Transaction** automation, so every
Apple Pay tap is logged with its card, amount and merchant — no typing. Setup is
under **More → Log Apple Pay**: add the shortcut (paste the
token from **Copy my sync token**), then in Shortcuts create an Automation →
Transaction → your cards → Run Immediately → Run Shortcut *Log Apple Pay* with
*Shortcut Input* as its input.

Taps land in the same `inbox/` as the Back Tap shortcut. A merchant you've used
before gets its category automatically. If Wallet calls a card something the
ledger doesn't recognise ("Gold Card"), the tap waits under **More → Log Apple Pay**
and is flagged on Bills; pick the card once and that name is remembered (`cardAlias` in the
ledger file). Zero-amount taps such as transit are discarded.

## Updating a balance shows what was missed

**Update balance** (on a card or account) and **Update them all at once** show what
the app expected next to what you type. A higher card balance than expected —
or a lower account balance — is spending you didn't log; tick-on by default, it
is filed as an *unlogged* spend (already settled, since the new reading includes
it), optionally with a category. Activity tags those entries, and each card shows
how much went unlogged over the last 90 days — a measure of how far the app
drifts. When updating them all, a card left blank keeps its current reading.

## Pending charges, and things to check

**Bills** and **Accounts** show your pending charges. A charge is pending when you logged it, or the bank shows it as pending,
but the bank's last balance doesn't include it yet. The lines add up: bank balances
+ pending charges − payments on the way + estimated interest = total owed.

**To check** lists anything that needs a look: a card that owes money
while this month's bill is marked *nothing owed*, a card that owes money with no
bill to remind you, and any card, loan or account balance over 14 days old.
Tap **OK** on one you have read and it goes away for 30 days, on that device; a new
reason about the same card still shows. **Later** on *Update card balances* hides
that one for a week.

## Cards that update themselves

If a nightly job reads your banks, it can keep the balances current and file every
purchase, refund, payment and money in for you. It leaves a note beside the ledger,
`simplefin/status.json`, naming the cards, accounts and loans it looks after. The
app then splits your cards in two:

- **Update yourself**: the cards that can't sync, longest since updated first,
  each with one **Update** button.
- **Cards**: nothing to type. Opening one shows its recent transactions; the logging
  buttons are tucked under *Enter something by hand*.

Bills the job can recognise say *ticks itself*. **Banks updated** shows when it
last ran and what it added; tap it to see each account. If an account was missed,
the run failed, or nothing has run for 36 hours, the line changes colour. With no
note, every card is by hand and nothing is split.

A card, account or loan that didn't update is coloured and moves to the top of its
list, with the reason under its name. Opening it says what to do.

| Colour | Says | Meaning |
|---|---|---|
| Red | *Needs login* | The bank wants you to sign in again at SimpleFIN |
| Red | *Didn't sync* | Nothing came back; it tries again the next night |
| Amber | *Bank is running behind* | The bank's own balance is over 4 days old |
| Amber | *Check balance* | The bank's number looked wrong, so yours was kept |

**Investments** come with the same note (`invest`) and are only shown: what each is
worth, how that moved since the end of last month, how much of it you put in, and what
it holds. They never count as money you owe, have in an account or spend. The money you
send there does leave your account, and is filed under *Investing*.

**Update now**, on the bank page, runs the same job on the spot: it saves
`simplefin/run-now.json`, and the workflow starts when that file changes. It waits
10 minutes after a run and stops at 12 runs in a day.
The request is remembered on the phone, so you can leave the app while it runs. If no
answer comes within 4 minutes, the bank page says so and you can try again.

The bank page also has an **Update log**: a small window with the last 30 updates. Each says when
it ran, whether it was nightly (and how late GitHub started it) or asked for, which banks
SimpleFIN had read again, and any problem SimpleFIN reported. A nightly run that hasn't started
is listed too. Below it is when SimpleFIN last read each bank, in amber once that is over
30 hours ago: SimpleFIN's own "OK" only means the login works.

The note's `login` list marks cards you keep by hand that are connected but signed out.

## Bills that go on a card

Choose a card as a bill's source and its payments go on that card instead of leaving an
account. The app then looks 45 days ahead: if the bill won't fit under the card's limit,
counting interest, other bills on it and payments you have planned, it says how much to pay
and by when, four days early so the payment has time to clear. Payments you haven't planned
aren't counted.

With automatic bank updates on, a bill can also hold its **name on the bank statement**. It
ticks itself when the bank shows a payment to that name within a quarter of the usual amount.

## What to pay

**Accounts → What to pay** lists every card's next payment, on the 1st or the 15th, whichever is
the last one still in time.

- Banks don't share the minimum payment or the due date. The nightly job records each statement's
  day, balance and interest, and the minimum is worked out from those with the bank's own rule.
  It is rounded up and marked "about". Tap a card to type what its statement says.
- A due date falls on the same day every month, so it only has to be entered once. Until then
  the app uses the earliest day it can be.
- **For cards each month** is what you can spend on all of them. Every minimum comes first. The
  rest goes to a card you are closing, then to the highest interest really being charged.
- A card that is paid by transfer from another card needs room there, so that one is paid first.
- **Bills** shows the same suggestions in a section of their own. They aren't counted in what is
  left to pay, and nothing here changes a bill or pays anything.

## Which card to use

**Accounts → Which card to use**, or the link at the top of **Log a spend**. Tap where you
are paying and it names the card that pays back the most, with the others below it.

- A rate for a place beats the card's "Anything else" rate. A rate of 0 means the card isn't
  taken there.
- Closed cards, and cards with less than $25 free, are left out. If a bill needs the last
  room on a card, it says so.
- Rates can have dates, so quarterly categories come and go by themselves. If a rate has to
  be switched on at the bank, it reminds you up to a month ahead until you tap **Done**.
- If you owe on the card, it says how long the cashback lasts against the interest.
- **Add an offer** is for the shop offers you switch on in a bank's own app. Banks don't
  share those, so they are typed in, and they go away when they end.

Rates live in your ledger, not in this page. Nothing looks them up, so check them when a
bank writes to say something changed. Points are counted as one cent each.

## Closed cards

Tick **Closed, or closing once paid off** on a card. While money is still owed it says
*Closing once it’s paid off*, then *Closed*. It keeps its balance, interest and place in
the payoff order, but its limit no longer counts toward available credit, and
neither its limit nor its balance counts toward utilisation. It also leaves the
**+** list and the shortcut's card list.

## Reminders

**More → Bill reminders** can add every bill to your calendar as a repeating event with an
alert — 9am on the due date, or 1, 3 or 7 days before. Recurring bills repeat on
their own, so you only redo this when you add or change a bill.

Tick **Also remind me to update each card's balance** and each card with a
statement day also gets a monthly 9am reminder the morning after its statement
closes (cards that update themselves are left out) — when the card app's figure is freshest — pointing you at
**Update balance**, which then shows anything you forgot to log.

It generates a standard `.ics` file, so the OS does the reminding: no notification
permissions, no service worker, and it rides iCloud to your other devices. Events
carry stable UIDs, so re-adding them updates the existing entries rather than
duplicating, provided you keep them in the same calendar.

## Sync (optional)

Connect a **private** GitHub repo and the ledger saves itself back to one file on
every change — no manual backups, and it follows you between devices. Each save is a
commit, so you get version history for free.

Create the token here — this link goes straight to the right page:

<https://github.com/settings/personal-access-tokens/new>

Give it an expiry and set **Repository access → Only select repositories** to your
data repo. Then under **Permissions**, click **Repository permissions** to *expand
it* — it starts collapsed, which makes the setting look missing. The list is
alphabetical: scroll to **Contents** and change the dropdown on its right from *No
access* to **Read and write**. Leave every other row alone.

When two devices (say the Home Screen app and Safari, or phone and Mac) both
change things before syncing, the copies are **merged record by record**, not
replaced. Each device keeps a private fingerprint of every record as of its last
sync, so it can tell something you added from something the other device
deleted, and an edit on one side from an edit on both; only a record edited on
both sides falls back to the newer copy. A balance is merged on its own, by when it
was read: the newest reading wins, so an automatic update and an edit to the same
card never undo each other. A save that finds GitHub changed
underneath it merges and retries instead of overwriting.

That token cannot read your other repos or act on your account, and you can revoke it
at any time.

> Seeing tick-boxes (`repo`, `workflow`, `gist`) instead of dropdowns? That's the
> *classic* token page. Use the link above for the fine-grained one. A classic token
> with `repo` ticked also works, but it grants access to **all** your repositories.

> Looking for it by menu? **Developer settings** is at the very bottom of the sidebar
> under your *profile* settings — it does not appear under a repository's settings,
> and the GitHub **mobile app** doesn't show it at all. Use the link above in a browser.

The token is stored only in your browser, under its own key so it can never end up
inside an exported or synced file, and it is sent only to `api.github.com`.

Sync needs the GitHub Pages version — it makes a cross-origin request, which the
claude.ai artifact build blocks.

## Backups

**More** shows an amber dot whenever there are changes you haven't backed
up yet. Open it, tap **Backup** and choose **Back up to Files / iCloud Drive**.

To make backups land in iCloud automatically:

**Settings → Apps → Safari → Downloads → iCloud Drive**

Every backup then writes to iCloud Drive → Downloads and syncs to your other
devices. Restoring is the same picker in reverse.

## Updates

Each time it opens, the app asks its own site whether the page has changed and, if
so, reloads into the new one (never while a sheet is open or a save is running).
**More** shows the version at the bottom.

## Local development

No build step, no dependencies — `index.html` is the whole application.

```bash
python3 -m http.server 8791
```

Then open <http://localhost:8791>.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The entire app — markup, styles and logic |
| `manifest.webmanifest` | Add-to-Home-Screen metadata |
| `icon.svg`, `icon.png` | App icon |
| `Log Spend.shortcut` | Signed iPhone Shortcut for Back Tap logging |
| `Log Apple Pay.shortcut` | Signed Shortcut for the Wallet transaction automation |
| `tools/build_shortcut.py` | Regenerates either shortcut (`applepay` as 2nd argument) |
| `.nojekyll` | Serve files as-is, skipping Jekyll |
