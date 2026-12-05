# MN Women's Treatment Tracker

A single-page planner for women in Minnesota who are looking for a treatment program that covers both substance use and mental health, and for the people helping them.

It lists women-only programs across the state, puts the phone numbers one tap away, and gives each person a private place to track who they called, what they were told, and what to do next.

## What it does

- **Programs.** Twenty women-only programs, Twin Cities metro first, then greater Minnesota. Each entry shows the city, the type of program, and main and intake phone numbers. Search by name or city, or filter by type.
- **My list.** Pick the programs you plan to contact. For each one, record a status, who you spoke with, the wait time quoted, a next step, a follow-up date, and notes. Each card includes six questions to ask on the call.
- **Steps.** A twelve-step checklist that runs from confirming county and coverage through planning the ride to intake.
- **Crisis lines.** 988, Hennepin and Ramsey county crisis lines, and a link to the state directory for every other county and Tribal Nation.
- **Backup.** Copy your saved data as text and restore it on another device.
- **Your own entries.** Add a program that is not on the list.

## Privacy

- Everything a person enters is stored in their own browser, using local storage.
- Nothing entered is uploaded, shared, or tracked. The page has no analytics, no cookies, and no server.
- The page loads no fonts, scripts, or images from other sites.
- Clearing browser history or site data erases the saved information. The Backup tab exists for that reason.
- Saved data belongs to one browser on one device. It does not sync.

## Using it

Open the published page in any modern browser. No account or install is needed. It works on a phone, and phone numbers can be tapped to call.

If you are helping someone else, you can use the page on your own device or sit with them and use theirs. Avoid entering another person's details on a shared or public computer.

## Publishing with GitHub Pages

1. In this repository, open **Settings**, then **Pages**.
2. Under **Build and deployment**, set the source to **Deploy from a branch**.
3. Choose the `main` branch and the `/ (root)` folder, then save.
4. After a minute or two, the page is live at `https://scottkroyer.github.io/mn-womens-tx-planner/`.

The page is one file, `index.html`. There is no build step. Any static web host will serve it. Use HTTPS so the Copy backup button works.

## About the program data

- Program details and phone numbers were gathered in December 2026 from Minnesota state licensing records, the state's resource directory, accreditation listings, and the programs' own websites.
- A few numbers came from third-party listings and have not been confirmed by phone.
- Programs open, close, move, and change their intake lines. Always call to confirm beds, coverage, and wait times.
- Most programs listed are licensed for substance use treatment and also provide mental health care. One, Anchor House, is licensed as a mental health program.

For current openings, [FastTrackerMN.org](https://fasttrackermn.org/) shows availability reported by Minnesota providers.

### Updating a program

All program data sits in the `PROGRAMS` array near the bottom of `index.html`. Each entry looks like this:

```js
{id:'wayside', r:'metro', n:"Wayside Women's Treatment Center", loc:'St. Louis Park',
 t:'Residential', main:'651-242-5540', intake:'651-242-5540', note:'...'}
```

| Field | Meaning |
|---|---|
| `id` | Short unique key. Do not change it once published, or saved notes for that program are orphaned. |
| `r` | Region: `metro` or `greater`. |
| `n`, `loc` | Program name and city. |
| `t` | Type: `Residential`, `Mental health IRTS`, or `Outpatient with lodging`. |
| `main`, `intake` | Phone numbers. Leave `intake` out if there is no separate line. |
| `note` | One or two plain sentences. |
| `flag` | Optional short warning label shown on the card. |

The checklist steps, the questions to ask, and the crisis lines are in the `STEPS`, `ASK`, and `CRISIS` arrays in the same file. Update the date in the page footer when you recheck the numbers.

## What this is not

This page is an organizer. It does not give medical advice, it does not make referrals, and it is not affiliated with any program it lists. Listing a program is not an endorsement.

If you or someone near you is in immediate danger, call 911. For a mental health or substance use crisis, call or text 988.

## Corrections

If a number is wrong, a program has changed, or one is missing, any of these works:

- Email [skroyer+mntx@gmail.com](mailto:skroyer+mntx@gmail.com)
- Open an issue in this repository
- Open a pull request with the fix
