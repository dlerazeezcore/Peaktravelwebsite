# Staff card pages

Self-contained pages opened by a tap (NFC) or scan (QR) of a printed
Peak Travel staff card. Each person gets one folder here, named by their slug:

    card/<slug>/index.html   the page a tap or scan opens
    card/<slug>/contact.vcf  vCard 3.0, imports natively on iOS and Android

The slug is the URL, so `card/rawezh-qasm/` resolves at
`https://peaktravel.net/card/rawezh-qasm/`.

## Live

| Slug           | Name        | Position            | ID      |
|----------------|-------------|---------------------|---------|
| `rawezh-qasm`  | Rawezh Qasm | Ticketing Supervisor| PT-0429 |

## Rules

- **Never rename a folder.** The slug is printed on the physical card and
  written into its NFC chip, so the URL has to resolve forever. If a slug ever
  must change, leave a permanent redirect from the old one.
- **No listing page at `/card`.** `card/index.html` redirects to the homepage
  on purpose — a listing would expose the whole staff roster. Keep it that way,
  and keep the staff roster out of any file served from this folder.
- **Do not extract assets or bundle.** Each `index.html` is self-contained: the
  portrait is embedded as a data URI and all styles are inline. There is nothing
  to build, compile or install.
- **Keep `<meta name="robots" content="noindex">`.** It is deliberate.

## Adding a person

1. Create `card/<slug>/` and drop in the generated `index.html` and
   `contact.vcf`.
2. Add a row to the table above.
3. Open the URL on a real iPhone and a real Android and confirm
   **Save to contacts** opens the contact sheet. Cards are printed against
   these URLs, so verify before any print run.

## Serving `contact.vcf`

GitHub Pages serves these as `text/x-vcard`, set from the file extension. That
is correct and needs no change — Android's contact importer registers for
`text/x-vcard`, `text/vcard` and `text/directory` alike, and iOS accepts both
vCard types. Verified 2026-09-10.

**Never put a `download` attribute on the vCard link.** It tells the browser to
write the file to storage instead of handing it to the OS, which overrides
content-type handling entirely — Android then saves a dead file instead of
opening the contact importer, and iOS 13+ saves to Files instead of showing the
contact sheet. No amount of server MIME configuration can undo it.

Expect a platform difference when testing: iOS Safari shows an inline contact
preview, while Android has none — it routes the file through Downloads or an
"Open with" chooser into Contacts. That is normal, not a bug, and it is the
ceiling on Android: a web page cannot hand a contact to the Contacts app, only
the OS can, and only once the file is on disk.

Verified on a Galaxy A52 (Samsung Internet), 2026-09-10: download, then tap the
file, then "Open with Contacts" — imports correctly. Samsung Internet reports no
Web Share **file** support, so the page's share-sheet path falls back to a plain
download there; it stays in place for Android browsers that do support it. The
button carries a line telling Android users to tap the downloaded file, so a
saved file does not read as a failure.

To re-check the type after a deploy (PowerShell):

    curl.exe -sI https://peaktravel.net/card/rawezh-qasm/contact.vcf | findstr /i "content-type"

## Staff check pages (`/verify/<id>/`)

`https://peaktravel.net/verify/<id>/` lets a client confirm that someone is current
Peak Travel staff. It shows the photo, name, position, department, employee number
and **Active** or **Expired / Not valid**, and no contact details.
`https://peaktravel.net/verify/` is a lookup box: type the number printed on the card.

    verify/index.html       the lookup box (no listing, never a roster)
    verify/<id>/index.html  one page per card, e.g. verify/PT-0429/
    404.html                any unknown number lands here: "not a current card"

The card's status is stored in its own page, so there is still no roster file:

- `data-status="active"` with `data-valid-through="YYYY-MM"`: the page reads
  **Active** until the end of that month, then switches itself to **Expired**.
- When someone leaves or a card is lost, change the page to the "Not valid"
  status block (or delete the folder, so the number falls through to the 404).
  Do it the same day; a stale page vouches for someone who is no longer staff.
- The photo is a small copy (320 px wide) of the one on the person's card page.
- Keep `noindex, nofollow`.

### Adding a card

Add the person to the card folder as above, then add `verify/<id>/index.html` with
the same name, position, department, number and valid-through date as the printed
card. Open both URLs on a phone before the print run.
