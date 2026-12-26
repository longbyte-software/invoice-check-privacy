# PageSafe PDF – Privacy Policy

PageSafe PDF ("PageSafe" inside the app) was called Invoice Check up to version 1.0.1. It is the same app.

**English** · [Deutsch](de.md) · [Español](es.md) · [Français](fr.md) · [Italiano](it.md) · [Nederlands](nl.md) · [Polski](pl.md) · [Português](pt.md) · [Tiếng Việt](vi.md) · [日本語](ja.md)

**Publisher:** LongByte Software
**Last updated:** 26 December 2026
**Contact:** longle.152.work@gmail.com

## Your files

PageSafe opens and changes your PDFs, pictures and invoices on your computer. Files, page text, passwords, file names, folder names, supplier names, amounts, bank details and tax numbers are never sent anywhere. The only exception is the tax numbers in the two online checks below, if you turn them on.

Some data is saved on your computer, in the app's own folders (`com.invoicecheck.app` in `%APPDATA%` and `%LOCALAPPDATA%`):

- bank details you chose to trust, per supplier, and the e-mail domains the supplier's trusted invoices came from;
- supplier names, invoice numbers, dates and totals you checked, to find duplicates;
- your notes about calls to suppliers: date, phone number, person, result and note;
- how many files you checked this month (Free plan), with a short code for each file instead of its name;
- your settings, with the name you typed for reports, if any;
- on how many days the app was useful and when it last asked for a rating;
- the paths of the files you opened last (shown as "Recent"; you can clear the list);
- signatures you made (as pictures, so you can use them again; you can remove each one in the app);
- pages you scanned and did not save as PDF yet, with their order, turns and crops, so that a crash cannot lose them (in the `scans` folder). They are deleted when you save the PDF or delete the scan;
- the scanner and scan settings you used last, and scanners you added by address;
- copies of invoice attachments from e-mails you checked, so they can be shown. They are deleted the next time the app starts;
- an error log (see below).

Uninstalling the app removes these folders. Files you saved yourself, a shared folder and the icon on your desktop stay until you delete them.

## Error log

When something goes wrong, the app writes a line to a small file on your computer (`crash.log`): the time, the app version, the place in the program and the error message. File paths, text in double quotes and e-mail addresses are removed from messages of the app's pages. The app never sends this file. "Copy error log" in Settings copies the last lines, with your Windows version, so that you can paste them into a message to us if you want.

## Desktop icon and clipboard

At its first start, the app from the Microsoft Store puts its icon on your desktop once. You can delete it or switch it off in Settings.

The app copies text to the clipboard only when you choose to copy something. It does not read the clipboard by itself. It does not use the microphone or the camera.

## Scanning

Scanning works between your computer and your scanner only. While the scan view is open, the app asks Windows for installed scanners and asks your local network which scanners are there (a standard mDNS question that devices in the same network can see). It then talks directly to the scanner you choose, to read what it can do, start the scan and receive the pages.

The app connects only to addresses in your local network. It refuses internet addresses. Scanned pages go from the scanner to your computer and nowhere else. Before you open the scan view, the app does not look for scanners.

## Optional online VAT check (off by default)

If you turn on "Check EU VAT numbers online (VIES)" in Settings, the app sends the VAT numbers it finds on an invoice to the European Commission's VIES service to see whether they are registered. Nothing else is sent: no file, no amount, no bank details. See the [VIES privacy statement](https://ec.europa.eu/taxation_customs/vies/).

## Optional online ABN check (off by default)

If you turn on "Check Australian ABNs online (ABN Lookup)" in Settings, the app sends the Australian Business Numbers it finds on an invoice to the Australian Business Register's ABN Lookup service, to see whether they are active and to whom they belong. Nothing else is sent. See the [ABN Lookup privacy information](https://abr.business.gov.au/).

## How invoices look

To warn when an invoice looks different from a supplier's earlier ones, the app saves, per supplier, the name of the program that made each invoice, the font names and the paper size. This stays in the app's folder (or your shared folder) like the rest of the supplier data.

## Command line (Pro)

The command line works like the app: it reads files on your computer and prints or saves the result on your computer. It sends nothing.

## Shared folder (optional)

If you choose a shared folder in Settings, trusted bank details, invoice history and call-back notes are stored in that folder instead of on this computer only. Whoever can open that folder can read them. The app does not upload the folder anywhere; your sync service (for example OneDrive) does, under its own terms.

## Watched folder (optional, Pro)

If you choose a folder to watch in Settings, the app looks there for new invoices while it is open and checks them on your computer.

## Anonymous usage data (optional, off by default)

The app asks before it sends anything. If you agree, it sends anonymous events such as "a check finished", "a check failed", "the preview could not open", "a PDF was opened" (with the number of pages), "a tool was used" (with the name of the tool) or "the app crashed in file X, line Y". They help us find problems and fix them.

Each event can include: the event name, the app version, the Windows language setting, a random session number that changes every time the app starts, and short codes or numbers such as the result colour, the file type (for example `pdf`), the number of files, whether you have Pro, or an error code.

Events never include file contents, file names, paths, names, amounts, bank or tax numbers. The app removes any value that does not look like a short code before sending.

Events are sent to Aptabase ([aptabase.com](https://aptabase.com)), hosted in the EU or the US. Aptabase does not use cookies or device identifiers.

You can turn this off at any time with the switch "Send anonymous usage data" at the bottom left of the app.

## Updates

Updates come from the Microsoft Store. The app may ask the Store whether an update exists. Microsoft's own privacy statement covers that.

## Purchases

Purchases go through the Microsoft Store. The app asks the Store whether you own Pro and how many extra checks you have left. We do not see your payment details.

## Feedback

The "Feedback" button opens your own e-mail app with your message, your star score, the app version and the app language filled in. Nothing is sent until you press Send in your e-mail app. No invoice or file is attached. We use your e-mail only to answer you and to improve the app.

If anonymous usage data is on, the app also records that feedback was given, with only the star score and the topic (for example "idea"), never your message.

The app may ask you for a rating, twice at most. Ratings and reviews go through the Microsoft Store, under Microsoft's terms. If anonymous usage data is on, the app records only whether the Store's rating box was used or closed, never your rating.

## Children

PageSafe is not made for children. We do not knowingly collect data from children.

## Changes

If this policy changes, the new version will be posted at https://github.com/longbyte-software/invoice-check-privacy with a new date. The copy inside the app changes with the next update.

## Contact

Questions? Write to longle.152.work@gmail.com.
