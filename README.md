# Prepare an AI feature change

A bike hire team uses an AI feature that drafts replies to customer questions about returning bikes, and staff review each draft on a staff screen before sending it. In this project you test that screen with live replies or the supplied saved replies, fix a fault you can see, update the feature for a late rule change, and hand your lead a recommendation with evidence.

## The files

| File | What it holds |
|---|---|
| `inquiries.md` | Six made-up customer questions about returning a bike, BH-01 to BH-06. |
| `return-rules.md` | The current return rules. Staff review every draft before it is sent. |
| `rule-update.md` | A rule that changes from the next shift. Open it at milestone 3, not before. |
| `return-preview.html` | A preview of the staff screen that opens in your browser. It holds six saved replies, S-01 to S-06, each linked to one customer question. It needs no sign-in and no internet. It starts on S-02 in Compact view. |
| `live-build-prompt.txt` | Text to paste into Google AI Studio Build, for the live route only. It asks the builder to make the same preview with live replies. |
| `measure-worksheet.xlsx` | A **Measure** sheet with blank fields to fill in, and a **Trial data** sheet with 12 made-up return questions from two trial days. |
| `hand-in.md` | The sections you fill in: your files and reply ids, your feature spec, your checks, your measure and your handover. |

## How to start

You do not need to install anything, use a terminal or write code.

1. Unzip the folder you downloaded. On Windows, right-click it and choose **Extract All**. On a Mac, double-click it.
2. Double-click `return-preview.html`. It opens in your web browser.
3. Open the files that end in `.md` in a text editor, such as Notepad or TextEdit. Right-click the file, choose **Open with**, then choose the editor.
4. Open `measure-worksheet.xlsx` in a spreadsheet tool, such as Microsoft Excel, Google Sheets or LibreOffice Calc.

Then choose a route.

**No-sign-in route.** Anyone can use it. If you are under 18, use this route, even if an adult is helping you. Work in `return-preview.html`, which holds six saved replies, S-01 to S-06.

**Live route.** Only if you are 18 or over, have a Google account, and Google AI Studio is available where you live.

1. Open Google AI Studio and choose **Build**.
2. Copy all of the text in `live-build-prompt.txt`, paste it into the Build box and send it.
3. When the preview appears, press **Generate live reply** and check that a real reply comes back.

If you see an error, tell the builder in plain words, such as "The live reply shows an error. Please fix it so it returns a real reply." If it still fails, switch to the no-sign-in route. The work and the hours are the same.

## What you will do

Both routes follow the same four milestones and take the same 6 hours.

1. **Choose one change (1 hour).** Name the one question the staff screen should answer about what staff can read, and scope one change to the screen.
2. **Try replies and fix the screen (2 hours).** Try replies to at least two customer questions. Fix the display fault you find. Then replay the same saved reply, so you have the screen before and after for that one reply.
3. **Apply the rule change and write checks (1.5 hours).** Revise your spec for the rule in `rule-update.md`. Write checks, including one that fails if the screen hides part of a reply again.
4. **Measure, package and hand over (1.5 hours).** Fill in the measure worksheet, download your preview and your evidence, and write your handover.

## What to hand in

Both routes hand in the same things:

- your downloaded browser preview, such as `return-preview-saved.html`
- your evidence file, such as `return-evidence.json`, with the before and after captures of the same saved reply
- `hand-in.md`, filled in
- `measure-worksheet.xlsx`, with the **Measure** sheet filled in
