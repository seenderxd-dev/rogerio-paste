# Relic Paste privacy policy

Version of December 14, 2026, for Relic Paste 1.0.0.

This policy explains what Relic Paste does with data: what stays on your computer, what connects to the internet and what can reach the author. It describes what the program does in version 1.0.0.

## Who is responsible

Matheus, the author of Relic Paste (Cult Production), is responsible for the data described here.
Contact: contato@cultproduction.com.br

## What Relic Paste is

A panel for Adobe Premiere Pro and After Effects that pastes what you copied onto the timeline or the composition. It has three parts, all on your computer:
- the panel, inside Premiere Pro or After Effects;
- a helper program (the "ajudante");
- an optional Google Chrome extension.

It has no account, sign-up or advertising.

## What it uses only on your computer (does not go to the author)

- **The clipboard**, when you click PASTE: the image, file or address you copied. The image is saved on your computer, in a folder named after your project inside Documents\Relic Paste (or the folder you chose in the panel), and placed on the timeline or the composition. Temporary files are deleted after use, or within 1 day.
- **The name of the program the image was copied from** (for example, "chrome" or "discord"). It is used only to decide whether the panel asks before fetching the original from the internet. It is not stored or sent.
- **Chrome extension:** when you right-click an image or video and choose "Send to Premiere/After", it receives **only the address (URL) of that image or video**. It hands that address to the helper on your own computer, and the helper passes it to the panel. The extension doesn't read the pages you visit and doesn't send anything to the internet. It asks Chrome for four permissions only: the right-click menu (contextMenus), talking to the helper on your computer (nativeMessaging), showing notices (notifications) and remembering, only in this Chrome, that you clicked "I agree" (storage).

## Internet connections it makes

- **With the image's site:** when needed, the helper downloads the original image, GIF or video straight from the site it came from. The site receives the request like any visit: your IP address and the name "RogerioPaste/<version>". It uses no cookies, login or browser session. For images copied outside the browser (Discord, e-mail), the panel asks first.
- **With GitHub, to check for a new version:** when the panel opens, at most every 3 hours, or when you click "check for a new version". GitHub receives your IP and the program's name. Nothing about you or your projects goes with it. A new version is only installed if you click "Update".
- **With Claude, only if you connect it:** if you connect Relic Paste to Claude (Claude Desktop or Claude Code), Claude receives what it asks for and the answers: the project name, the open sequence or composition, the playhead time, the markers of the timeline, the names of the files in folders it searched, the links or files it asked to paste and the panel's reply. That goes to Anthropic through your own Claude account, under its terms; nothing goes to the author. Relic Paste never connects to Claude by itself.
- **With Sentry, for problem reports:** only if you agree. See below.

## Problem reports

### The question at the first opening
The first time the panel opens, it asks: "Send problem reports to the author?", with the buttons "Yes, send" and "No, thanks".
- **Yes, send:** stored problems are sent by themselves, at most every 6 hours.
- **No, thanks**, or no answer yet: **nothing is sent by itself**.
- You can change your answer at any time on the "problems" screen, with the box "Send problems to the author automatically".
- The "Send now" button, on the same screen, sends right away when you click it, unless you chose "No" (in the question or by unticking the box).
- The "Copy report" button only copies the text for you to send by hand, if you want. Nothing leaves by itself through it.

### What is stored on your computer
When an operation goes wrong, the panel writes to `%LOCALAPPDATA%\ClipboardPaste`:
- the problem code (for example, `conversao_falhou`) and the operation (paste, Chrome, update);
- the date and time, and how long the operation took;
- the versions of Relic Paste, Premiere Pro or After Effects, and Windows;
- a technical detail of the error (at most 160 characters): the error type and where it happened in the program. Before writing, the panel replaces with markers (`<caminho>`, `<arquivo>`, `<endereço>`, `<email>`, `<usuário>`) folder paths, media and project file names, website addresses, e-mails and your Windows user name. **Limitation:** this replacement looks for known patterns and may let part of some text through. For example, in a file name with spaces, the first words may remain;
- **a number for this installation**: 8 letters and digits, drawn at random the first time. It contains neither your name nor data about your computer. But **it is always the same** while the panel is installed, so it links the reports from the same computer over time. That is why the reports **are not anonymous**: they are identified by that number. It appears on the "problems" screen.

The panel also counts how many operations succeeded and how many failed since the last sending.

### What is sent, if you agree
The stored problems (up to 100 at a time), with the items above, and the count of operations that succeeded and failed. Identical problems go together, as one with the number of times, and each kind of problem is sent at most once a day. After a successful sending, the problems sent are removed from the list waiting on your computer. If sending fails (no internet, or the service refused), they stay stored and the panel tries again later.

### What it is for
For the author to find out what goes wrong most and fix it. It is not used for advertising, it is not sold and it is not used for any other purpose.

### Legal basis
Your consent: the "Yes, send" answer, the ticked box, or your click on "Send now". You can withdraw it at any time by unticking the box. Withdrawing does not affect what was already sent; to delete that, see "Your rights" below.

### Where it goes and who has access
- It is sent, over HTTPS, to Sentry (Functional Software, Inc.), an error-tracking service, in the author's account, with the data stored on servers in the European Union (Germany).
- Sentry receives the request like any access, including your IP address. The author's account is set not to store the IP, and Sentry scrubs sensitive data it recognizes before storing.
- The data is stored outside Brazil, in the European Union.
- Who can see the reports: the author, and Sentry as the service provider. They are not shared with anyone else.
- Until the update of December 14, 2026, Relic Paste sent to a Google spreadsheet in the author's account. It still receives from installations that have not updated yet, and is deleted after 12 months.

### How long it is kept
- **On your computer:** the last 300 problems and a log of up to about 1 MB. The oldest goes away by itself. The installation number stays in the panel's settings.
- **At Sentry:** 30 days; after that they are deleted automatically.

## What it does not do

- It has no account, sign-up, advertising or usage analytics for advertising.
- It does not send what you copied or pasted, nor project names or folder paths (with the limitation described above).
- The Chrome extension does not access the content of pages.

## Your rights

Under Brazil's data protection law (LGPD), you can ask for confirmation, access, correction or deletion of the data linked to your installation, and withdraw your consent.
- To ask: write to contato@cultproduction.com.br and give the installation number, which appears on the "problems" screen. Without that number the author cannot find your reports.
- To stop sending: untick "Send problems to the author automatically" on the "problems" screen.
- To delete what is on your computer: uninstall through Windows (Settings > Apps > Relic Paste). The uninstaller asks whether to also delete the local logs.

## Changes to this policy

If this policy changes, the new text comes with the program's update and the date at the top changes.

## Known limitations

- Reports are identified by the installation number: they are not anonymous.
- The cleaning of technical details is pattern-based and may let part of some text through.
- The installation number stays in the panel's settings and may remain there after uninstalling (not checked).
- This text has not been reviewed by a lawyer.
