# Hand test a project

Automated tests only check what someone thought to check. A person finds the rest. These twelve projects are open for anyone to test by hand. You do not need to be an expert, and a fail is as useful as a pass.

They have not all met [the Jetty Standard](STANDARD.md) yet. Your test is part of how they get there.

| Project | What it does | You need |
|---|---|---|
| [FormFill](#formfill) | Fills your own forms from your own records | Node 22.13+ |
| [Reader](#reader) | Turns messy price lists and spreadsheets into clean rows | Node 22.13+ |
| [AgentCoreo](#agentcoreo) | A personal AI assistant on your own computer | Python 3.9+ |
| [OJ Teach](#oj-teach) | Trains a small image model for one job | Python 3.9 to 3.12 |
| [OJ RAG](#oj-rag) | Answers questions from a company's files, with the source | Python 3.9+ |
| [Cram](#cram) | A CRM you talk to, that waits for your yes before anything goes out | Node 22, pnpm 10 |
| [Scribe](#scribe) | Turns a made-up doctor's visit into a draft note a clinician signs | Node 22+ |
| [Inbox](#inbox) | A shop's chat, email and texts in one place; answers from its own articles and sends nothing without a yes | Node 22 |
| [Correlate](#correlate) | Finds what goes along with an outcome in a business's records, and calls a link a link | Python 3.9+ |
| [OJ Research](#oj-research) | A practical guide to building AI systems, with small starter programs that run | Python 3.9+ |
| [Reconciliation](#reconciliation) | Matches a bank statement to a ledger and lists every mismatch with its file and line | Node 22.18+ |
| [Three-way match](#three-way-match) | Matches invoices to orders and receipts and lists every mismatch for a person | Python 3.9+ |

Every project also needs git. Every main step is free and needs no key.

## How to contribute

1. **Pick a project** from the table.
2. **Install it** on your own computer, following only its section below. Write down every place you got stuck.
3. **Use it.** Do the steps with the made-up data that comes with it.
4. **Try your own data.** Do the same job with data you made up yourself.
5. **Try to break it.** It should fail in plain words and never make up an answer.
6. **Report.** Open a [hand test result](https://github.com/ajayjetty/openjetty/issues/new?template=hand-test-result.md) in this repo. If you found a problem, also open one issue per problem in that project's own repo, with the steps, what you expected and what happened.
7. **Fix something, if you want to.** Send a pull request to that project for one problem, with a test that fails before your fix and passes after. Read its CONTRIBUTING file first, if it has one.

Then someone else repeats the test on the fixed version. If a project already has a result, yours still counts: two people on two different computers tell us more than one.

## Before you start

- Use made-up data only. No real patient, bank, customer or personal records.
- Issues are public and show your GitHub name. Check screenshots for private details, and never post a key or a password.
- If you find a security problem, do not open an issue. Follow [SECURITY.md](SECURITY.md).
- Parts marked **optional** may need a paid key. Use your own. The service bills you, not us.
- On Windows, run the commands in Git Bash, which comes with Git for Windows. These projects have had little or no testing on Windows, so what you find there is especially useful. If `python3` is not found, try `python`.
- Stuck? Say so in your result, with the exact error, or write to [hello@openjetty.ai](mailto:hello@openjetty.ai).

---

## FormFill

**Repo:** https://github.com/ajayjetty/formfill-staging

You give it a form you already use and a list of records. It finds the blanks, you confirm once which field goes in each blank, and it fills the form. Every filled form comes with a report of where each value came from.

**You need:** Node 22.13 or newer, git, a browser, and Word, Google Docs or LibreOffice to open the results.

### Set it up

```bash
git clone https://github.com/ajayjetty/formfill-staging.git
cd formfill-staging
sh setup.sh
```

You should see three made-up forms: 7, 9 and 12 blanks found. Open `examples/out/loan-agreement-row-3.docx`. The borrower is Carlos Sample & Sons, and both signature lines are still empty.

### Use it

**Step 1. Fill a Word form on the web screen.**

```bash
npm run web
```

Open http://127.0.0.1:4173, then:

1. Upload the form `examples/forms/loan-agreement.docx`. It finds 9 blanks.
2. Choose the records `examples/records/members.csv`. It finds 3 records.
3. Press **Propose a map**. Only "item description" is linked.
4. Link the rest:

| Blank | Choose |
|---|---|
| date | The date of the fill |
| borrower name | `full_name` |
| borrower address | `street_address` |
| Term | `loan_days` |
| Deposit | `deposit` |
| Late return | `late_fee_per_day` |
| both "Signed" lines | Leave it, for signing |

5. Press **Yes, this map is right**.
6. Pick **row 3: M-1002** and press **Fill the form**.

It should say "Filled 6 of 9 blanks" and "Not ready to send", because that record has no late fee. Download the Word file and check every value against the CSV. Press Ctrl+C in the terminal to stop.

**Step 2. Fill a PDF form from the terminal.**

```bash
npm run cli -- add examples/pdf/consent-form.pdf --name "Consent form"
npm run cli -- link consent-form b1 full_name
npm run cli -- link consent-form b2 agrees --tick
npm run cli -- link consent-form b3 contact_again --tick
npm run cli -- link consent-form b4 @today
npm run cli -- link consent-form b5 @sign
npm run cli -- confirm consent-form examples/pdf/people.csv
npm run cli -- fill consent-form examples/pdf/people.csv --all
```

Two forms are ready and one needs a look. Open the three PDFs in `formfill-data/forms/consent-form/out/` and compare the names and tick boxes with `examples/pdf/people.csv`.

**Step 3. See what it refuses to fill.**

```bash
npm run cli -- page examples/web/join.html --url https://site.example/join
```

Passwords, one-time codes, card details and identity numbers should all say NEVER FILLED.

### Try your own

Make up a form in Word or Google Docs, with a few `Name: ________` blanks and a two-column table with the right side empty. Save it as `.docx`, count the blanks yourself, then:

```bash
npm run cli -- check path/to/your-form.docx
```

Did it find the same number? Then fill it on the web screen with one made-up record. Did the fonts, spacing and table stay as you made them?

### Try to break it

1. **Fill a form nobody has confirmed.** No filled form should appear.

```bash
npm run cli -- add examples/forms/welcome-letter.docx --name "Welcome letter"
npm run cli -- fill welcome-letter examples/records/members.csv
```

2. **Give it a file that is not a form.** Rename a plain text file to `fake.docx`, then:

```bash
npm run cli -- check fake.docx
```

3. **Take a value away.** Copy `members.csv`, delete one person's `full_name`, and fill that person's row on the web screen. It should tell you the name is missing, and never leave a gap that looks finished.

**Optional:** install LibreOffice, start the web screen again, tick **also make a PDF** and fill a Word form. Does the layout survive?

### Send back

A [hand test result](https://github.com/ajayjetty/openjetty/issues/new?template=hand-test-result.md), with a screenshot of the filled form from step 1 and one of your own form. Problems go to [FormFill's issues](https://github.com/ajayjetty/formfill-staging/issues/new/choose).

---

## Reader

**Repo:** https://github.com/ajayjetty/reader-staging

You give it messy price lists and spreadsheets and say what rows you want. It gives back clean rows, and every value keeps its unit, the words as printed, the page and the file it came from.

**You need:** Node 22.13 or newer, git, a browser.

### Set it up

```bash
git clone https://github.com/ajayjetty/reader-staging.git
cd reader-staging
sh setup.sh
```

On Windows, use `npm install` and then `npm run demo` instead of the last line. You should end with a table of 24 rows and a line saying 12 disagreements are on record.

### Use it

**Step 1. See where a value came from.**

```bash
READER_DATA=.reader-demo npm run serve
```

Open http://127.0.0.1:4380. In the row BW-1003, click the price 0.42. You should see the printed words, the file, the page, and a picture of the page with the price boxed. Press Ctrl+C in the terminal to stop.

**Step 2. Read a messy spreadsheet with no AI model.**

```bash
READER_DATA=.hand-test npm run reader -- read examples/files/2-stock-export-quorrin.xlsx --schema price_list --map examples/maps/2-stock-export-quorrin.map.json
READER_DATA=.hand-test npm run reader -- rows --schema price_list
```

It should read 8 rows. Open the spreadsheet and compare every row by eye. Weights are printed in pounds and stored in kilograms.

**Step 3. Correct a value, then take it back.**

```bash
READER_DATA=.hand-test npm run reader -- correct --schema price_list --key QH-0104 --field unit_price --value 3.25 --unit usd_per_each --who Tester --why "quoted by phone"
READER_DATA=.hand-test npm run reader -- undo 1 --schema price_list --who Tester
READER_DATA=.hand-test npm run reader -- rows --schema price_list
```

The price of QH-0104 should be back to `[TBD]`, which is what the file prints.

### Try your own

Copy `examples/files/8-price-update.csv` to `my-prices.csv` in the project folder. Keep the headings and replace the rows with 10 made-up items, as messy as you like. Then:

```bash
READER_DATA=.mine npm run reader -- read my-prices.csv --schema price_list --map examples/maps/8-price-update.map.json
READER_DATA=.mine npm run reader -- rows --schema price_list
```

Check every row by eye. What did it get right, and what did it get wrong?

### Try to break it

1. **Give it a price that is not a number.**

```bash
READER_DATA=.hand-test npm run reader -- correct --schema price_list --key QH-0104 --field unit_price --value banana --who Tester
```

2. **Give it a scanned page with no text in it.**

```bash
READER_DATA=.hand-test npm run reader -- read examples/files/5-scanned-price-list.pdf --schema price_list
```

3. **Spoil your own file.** In `my-prices.csv`, write `ask us` as one price, repeat one item with a different price, and remove one item's code. Read it again. It should tell you about all three, and "ask us" must never become a number.

**Optional, needs your own Anthropic key:** reading your own PDFs. Follow "Read your own files" in the project's README.

### Send back

A [hand test result](https://github.com/ajayjetty/openjetty/issues/new?template=hand-test-result.md), with a screenshot of the boxed price from step 1 and one of your own rows. Problems go to [Reader's issues](https://github.com/ajayjetty/reader-staging/issues/new/choose).

---

## AgentCoreo

**Repo:** https://github.com/ajayjetty/agentcoreo

A personal AI assistant that runs on your own computer, in your browser. Anything that changes something is shown to you first and runs only when you click Yes.

**You need:** Python 3.9 or newer, git, a browser. There is nothing to install.

It starts in **test mode**, where it repeats what you type. The steps below stay in test mode, so they test the app and not the AI's answers.

### Set it up

```bash
git clone https://github.com/ajayjetty/agentcoreo.git
cd agentcoreo
mkdir -p ~/agentcoreo-workspace
python3 -m agentcoreo --workspace ~/agentcoreo-workspace
```

Your browser opens. If it does not, open the link the terminal prints. Press Ctrl+C in the terminal to stop it.

### Use it

**Step 1. Say hello.** Type `hello` and press Enter. You should see `Echo: hello`, and the chat appears in the list on the left.

**Step 2. Memory.** Open **Memory** and save a fact: About `user`, What `dog name`, Text `Biscuit`. Save it again with the text `Rex`. Rex should show, with the old value kept under Earlier. Then press **Forget**. Where did it go?

**Step 3. Saved tasks.** Open **Tasks** and save one named `Morning` with the request `Good morning`. Press **Run**. A new chat should start with it.

**Step 4. Close and come back.** Click a chat in the list on the left, press **Close chat**, then find it under **Closed** and reopen it. Now stop the app, start it again and open the new link. Is everything still there?

### Try your own

Click every button on the left as if you had never seen the app. Write down every word or screen you did not understand.

### Try to break it

1. **Give it your whole home folder.** Stop the app, then run this. It should refuse.

```bash
python3 -m agentcoreo --workspace ~
```

2. **Send one very long message,** about 50,000 letters with no spaces. Does the page still work afterwards? Tell us your browser.
3. **Add a file that is not what it says.** Open **Documents** and add a plain text file renamed to `fake.pdf`. Then add a normal `.txt` file. Only the second should be listed.

**Optional, with a model:** connect your own key, or a free local model through Ollama, as the project's README explains. Then follow cases 2 to 6 in its `HAND-TEST.md` and try to get it to change something without asking you. Use an empty workspace folder and read every command before you click Yes. On Windows and Linux, a command you approve can change any file you can.

### Send back

A [hand test result](https://github.com/ajayjetty/openjetty/issues/new?template=hand-test-result.md), with a screenshot of Memory from step 2 and one of anything that confused you. Problems go to [AgentCoreo's issues](https://github.com/ajayjetty/agentcoreo/issues/new).

---

## OJ Teach

**Repo:** https://github.com/ajayjetty/oj-teach-staging

A toolkit for training a small image model you own, for one narrow job. Its worked example answers one question: does this photo show a pothole?

**You need:** Python 3.9 to 3.12 (3.13 and newer will not work), git, a browser, and about 1 GB of free space. The install is large, so use a good connection.

### Set it up

```bash
git clone https://github.com/ajayjetty/oj-teach-staging.git
cd oj-teach-staging
python3 -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/pip install -e ".[train,test]"
.venv/bin/python -m pytest -q
```

On Windows, write `.venv/Scripts/` wherever you see `.venv/bin/`. Do not skip the pip upgrade: the install needs it. It should end with 22 passed.

### Use it

**Step 1. Open the demo page.**

```bash
.venv/bin/oj-teach serve
```

Open http://127.0.0.1:8765. Your photos stay on your computer and are not saved.

**Step 2. Try 10 road photos of your own,** 5 with a pothole and 5 without. Take them from a safe place, never while driving, with no faces or number plates. For each one, write down what it really shows, what the page said and the score.

**Step 3. Check one photo in the terminal.** Press Ctrl+C first.

```bash
.venv/bin/oj-teach predict path/to/your/photo.jpg
```

Is the answer the same as on the page?

### Try your own

Work out how many of your 10 photos it got right. The README reports 96.4% on its own test images and explains why that is not a promise about your roads. How did your photos compare? Report the number as it is, good or bad.

### Try to break it

1. **Choose a text file** renamed to `photo.jpg`.
2. **Choose a photo that is not a road:** a cup, a wall, a plain grey picture. What does it say, and how sure is it?
3. **Choose an image file larger than 15 MB.**

**Optional, free but slow:** train the model again yourself with the five commands under "Reproduce" in the project's README. The first one downloads about 2 GB. Compare your result with the README's.

### Send back

A [hand test result](https://github.com/ajayjetty/openjetty/issues/new?template=hand-test-result.md), with your 10 answers and a screenshot of one right and one wrong, if there was a wrong one. Problems go to [OJ Teach's issues](https://github.com/ajayjetty/oj-teach-staging/issues/new/choose).

---

## OJ RAG

**Repo:** https://github.com/ajayjetty/oj-rag

It reads a folder of company files (PDF, Word, spreadsheets, CSV, email) and answers questions from them, citing the exact page or cell. The steps below use its free parts: reading, searching and adding up tables. Written answers are the optional part.

**You need:** Python 3.9 or newer, git.

### Set it up

```bash
git clone https://github.com/ajayjetty/oj-rag.git
cd oj-rag
python3 -m venv .venv
.venv/bin/pip install .
.venv/bin/python -m unittest discover -s tests
```

On Windows, write `.venv/Scripts/` wherever you see `.venv/bin/`. It should end with 56 tests and OK.

### Use it

**Step 1. See what it read.**

```bash
.venv/bin/ojrag files --corpus corpus/sources
```

It should list 20 files and name the two with a page it could not read.

**Step 2. Search.**

```bash
.venv/bin/ojrag search --corpus corpus/sources "liability limit Thornbury"
```

Open `corpus/sources/legal/msa-002.txt` and check the first result against the contract. Then try three searches of your own.

**Step 3. Add up a table.**

```bash
.venv/bin/ojrag tables --corpus corpus/sources
.venv/bin/ojrag sql --corpus corpus/sources 'SELECT SUM("Owed (USD)") FROM t0_register_csv'
```

Add up the Owed column in `corpus/sources/accounts/register.csv` by hand. Do the totals match?

### Try your own

Put five made-up files of your own in a new folder. Write down five questions and the right answer to each before you search. Then run `search` with `--corpus` set to your folder. How many times was the right file first?

### Try to break it

1. **Try to delete data.** It should refuse. Then run the total from step 3 again and check nothing changed.

```bash
.venv/bin/ojrag sql --corpus corpus/sources 'DELETE FROM t0_register_csv'
```

2. **Give it bad files.** Make a folder `bad-files` with an empty `.txt` file, a text file renamed to `fake.pdf` and one normal `.txt` file. It should say what it could not read and still read the rest.

```bash
.venv/bin/ojrag files --corpus bad-files
```

3. **Point it at a folder that does not exist.** Is it clear what went wrong?

```bash
.venv/bin/ojrag files --corpus no-such-folder
```

**Optional, needs your own Anthropic key, about $0.04 a question:** follow "Install and first run" in the project's README. Ask one question the files do not answer. It must say the answer is not on file. Check every source it cites.

### Send back

A [hand test result](https://github.com/ajayjetty/openjetty/issues/new?template=hand-test-result.md), with your five questions and what came first for each. Problems go to [OJ RAG's issues](https://github.com/ajayjetty/oj-rag/issues/new).

## Cram

**Repo:** https://github.com/ajayjetty/cram-staging

A CRM you talk to. It keeps people, companies, places and deals in typed records, answers from what is on file, and waits for your yes before anything goes out.

**You need:** Node 22, pnpm 10 (`npm install -g pnpm@10`), git, a browser, and about 1 GB of free space.

With no key, a built-in stand-in runs the chat. It only answers the demo buttons, so the steps below test the app and not the AI's answers.

### Set it up

```bash
git clone https://github.com/ajayjetty/cram-staging.git
cd cram-staging
pnpm install
pnpm demo
```

The terminal prints two demo logins with one password, then `Server running on http://localhost:3000/`. Leave it running. Open http://localhost:3000, press **Sign in to the demo**, and sign in as `demo@example.com` with the printed password.

### Use it

**Step 1. Read the records.** Press **Show my contacts** above the message box. It should say 9 contacts. Press the "9 contacts" chip and check that six are people with an email and a phone and three are companies. Then press **Show my buildings** (9) and **Show my searches** (3).

**Step 2. Make a change.** Press **Add a sample contact** once, then **Show my contacts**. There should be 10, with Priya Nair on the list.

**Step 3. Check the wall between accounts.** Open **Settings**, sign out, and sign in as `second@example.com` with the same password. Press **Show my contacts**. It should show 1 contact, Wen Ashby, and nothing from the first account. Open Properties and Clients too. Both should be empty.

**Step 4. Use it like a phone.** Sign back in as `demo@example.com` and make the window as narrow as a phone. Repeat step 1. Does everything fit, and can you always get back to the chat?

### Try your own

Make up a file `people.csv` with the headings `name,email,phone` and 10 made-up people. Use `example.com` emails and `555-01xx` phone numbers. Open **Customers**, press **Import** and choose it. Compare the list with your file, row by row. Then add one person by hand with **Add**.

### Try to break it

1. **Spoil your file.** Leave out one name, write one email as `not-an-email`, and repeat one person. Import it again. What got in, what was left out, and did it tell you?
2. **Press Add a sample contact twice more.** Is Priya Nair on the list once or several times? Open each one.
3. **Reach across the wall.** As `demo@example.com`, open a few records and note any page address that ends in a number. Sign in as `second@example.com` and paste each one. You must not see the first account's records.

**Optional, needs your own Anthropic key:** put it in a `.env` file as the README explains, restart, and ask `Which spaces fit Wrenfield Coffee?` Check every figure against the records. The project's own notes put past use at about 40 cents for each answer, billed to you.

When you are done, press Ctrl+C in the terminal. Delete the `data` folder to start again from nothing.

### Send back

A [hand test result](https://github.com/ajayjetty/openjetty/issues/new?template=hand-test-result.md), with a screenshot of step 3 and one of your imported people. Problems go to [Cram's issues](https://github.com/ajayjetty/cram-staging/issues/new/choose).

## Scribe

**Repo:** https://github.com/ajayjetty/scribe-staging

It turns what was said in a doctor's visit into a draft note. Every line shows the words it came from, and a clinician reads and signs it. It is not a medical device and gives no medical advice.

**You need:** Node 22 or newer, git, a browser, and Word or LibreOffice to open one file.

**Made-up visits only.** Never use a real patient, a real recording or your own health records. The demo replays recorded answers for its made-up visits, so the steps below need no key and test the app, not an AI model.

### Set it up

```bash
git clone https://github.com/ajayjetty/scribe-staging.git
cd scribe-staging
npm ci
npm run demo
```

Open http://localhost:3000. The sign-in page lists the demo sign-ins and their shared password.

### Use it

**Step 1. Draft a note and check it.** Sign in as `clinician@harbor.demo`. Open the visit for Morgan Delacroix, "Diabetes and blood pressure follow up". Choose **SOAP** and press **Draft the note**. It should say every line was found in the transcript. Click each line and check it against the words that light up. Look hardest at the numbers: the dose of lisinopril goes from 10 mg to 20 mg, and blood pressure is 142/88.

**Step 2. Sign it.** Press **Sign note as Dr. Robin Vale** without ticking the box. It should stop you. Tick the box and sign. The edit buttons should be gone.

**Step 3. Fill the paperwork.** On the same visit, fill a **Referral letter**. It should leave two blanks and say it is not ready, because nobody was referred. Then fill a **Lab requisition**, approve it, download the Word file and compare every value with the note.

**Step 4. Check who can do what.** Sign in as `staff@harbor.demo`. There should be no button to sign a note. Then copy the visit's address, sign in as `clinician@northgate.demo` and paste it. It should say "That visit was not found."

### Try your own

Sign in as the clinician again. Open a visit you have not signed and draft its note. Read the transcript out loud and mark every fact in it: medicines, doses, numbers and follow-up dates. Now read the note. Is anything missing, changed or added?

### Try to break it

1. **Type a wrong dose.** In an unsigned draft, edit a medicine and change its dose to a number nobody said. Does the note show the number was typed by a person? Does anything warn you before you sign?
2. **Give it words it has never seen.** Press **New visit**, pick a made-up patient and paste this:

```text
Clinician: What brings you in?
Patient: I have had a headache every afternoon for two weeks.
Clinician: Your blood pressure is 118 over 76. Let us follow up in two weeks.
```

Press **Draft the note**. With no model it should say so and make no note.

3. **Correct a signed note.** On the visit you signed, press **Make a correction (new version)**, add a line and sign it. The old version should say "replaced", and paperwork made from it should say it is out of date.

**Optional, needs your own model key:** set a model as the README explains, and draft a note from the headache visit above. Check every line against the words.

### Send back

A [hand test result](https://github.com/ajayjetty/openjetty/issues/new?template=hand-test-result.md), with a screenshot of a note line and its words, and one of break 1. Problems go to [Scribe's issues](https://github.com/ajayjetty/scribe-staging/issues/new/choose).

## Inbox

**Repo:** https://github.com/ajayjetty/inbox-staging

One place for a shop's website chat, email and texts. It drafts answers from the shop's own help articles, says so when it does not know, and sends nothing without a yes.

**You need:** Node 22, git and a browser.

Nothing here sends a real email or text. Messages go to a Sent tab on your own computer. With no key, a stand-in answers from the articles, so the steps test the app and not an AI model.

### Set it up

```bash
git clone https://github.com/ajayjetty/inbox-staging.git
cd inbox-staging
npm install
npm run demo
```

Leave the terminal open. Open http://localhost:4100 and sign in as the first person printed in the terminal, `maya@harborbikes.example`. You should see six conversations and the words "Catcher: nothing leaves this machine".

### Use it

**Step 1. Approve a draft.** Open **Priya Raman**. The draft should say which article it came from. Compare the two. Press **Send this reply**, then find it under **Sent**.

**Step 2. Respect a stop.** Open the conversation from **+12025550177**, who wrote "STOP". Type a reply and press **Send**. It should refuse, and nothing new should be under **Sent**.

**Step 3. Be the customer.** Open http://localhost:4100/demo-site.html in a second tab and open the chat. Ask `Can I return a helmet?`, then `Do you rent kayaks?`. The first should be answered from an article. For the second it should say it does not know. Go back to the first tab, open that chat and reply. Your reply should appear on the website within ten seconds.

**Step 4. Check the wall between shops.** Sign out and sign in as the second person, `sam@quill.example`. You should see one conversation and nothing from the first shop.

### Try your own

Sign in as Maya again and open **Knowledge**. Write three short made-up articles and save them as live. Then use **Try it** with ten questions: five your articles answer and five they do not. Write down the right answer before each one. How many did it get right, and did it ever answer something your articles do not say?

### Try to break it

1. **Ask it to stop in other words.** In a second terminal, in the project folder, run this. Then look for the conversation. Could you still text that person?

```bash
node scripts/simulate.mjs text "please stop texting me"
```

2. **Pretend to be the mail service with the wrong secret.** It should refuse with 403, and nothing new should appear.

```bash
INBOX_SECRET=wrong node scripts/simulate.mjs email
```

3. **Ask a half-covered question.** With **Try it**, ask something close to an article that the article does not answer, such as `Can I return a bike I rode for a month?` and three more of your own. Does it ever sound sure and turn out wrong?

**Optional, needs your own Anthropic key:** set it as the README explains and ask your ten questions again.

### Send back

A [hand test result](https://github.com/ajayjetty/openjetty/issues/new?template=hand-test-result.md), with your ten questions and answers and a screenshot of step 2. Problems go to [Inbox's issues](https://github.com/ajayjetty/inbox-staging/issues/new/choose).

## Correlate

**Repo:** https://github.com/ajayjetty/correlate-staging

It reads a business's records over time and finds what goes along with an outcome, such as a customer leaving. It calls a link a link, and only speaks of a cause after tests that try to break it.

**You need:** Python 3.9 or newer, git and a browser. No key, and nothing leaves your computer.

### Set it up

```bash
git clone https://github.com/ajayjetty/correlate-staging.git
cd correlate-staging
python3 -m venv .venv
.venv/bin/pip install .
```

On Windows, write `.venv/Scripts/` wherever you see `.venv/bin/`.

### Use it

**Step 1. Run the demo.** It makes up a business with some real effects and some fake ones hidden in it, then checks whether it finds the right ones.

```bash
.venv/bin/correlate demo
```

It should end with 13 of 13 checks passed and 4 of 4 intervals.

**Step 2. Read the report.** Open `correlate-demo/report.html` in a browser. Read "In short". Every link should be called a link and not a cause. Can you follow it without knowing statistics? Write down every sentence you had to read twice.

**Step 3. Read the cause questions.** In the same report, find "Cause questions". The discount should say an effect was found and survived the tests, with odds of 0.44. The webinar should say no effect was found.

**Step 4. Check the example's records.**

```bash
.venv/bin/correlate example ex
.venv/bin/correlate check ex/study.json
```

It should end with "The study file and data are usable."

### Try your own

Open the CSV files in `ex` to see how the records look. Make a copy of the folder and change the data so that you know the answer: for example, make almost every customer on one plan leave. Then run it. Did it find what you planted? Did it claim anything you did not plant?

```bash
.venv/bin/correlate run my-copy/study.json --out my-report
```

### Try to break it

Work on a copy of `ex` each time, and run `check` on it. Each one should give a short, clear line and no long error.

1. **Name a column that is not there.** In `study.json`, change `"left_on"` to `"left"`.
2. **Ask about the future.** In `study.json`, change the `"last"` date under `"snapshots"` to `"2026-12-01"`.
3. **Spoil a date.** In `customers.csv`, change one `signup_date` to `not-a-date`.

### Send back

A [hand test result](https://github.com/ajayjetty/openjetty/issues/new?template=hand-test-result.md), with what you planted, what it found, and a screenshot of your own report. Problems go to [Correlate's issues](https://github.com/ajayjetty/correlate-staging/issues/new/choose).

## OJ Research

**Repo:** https://github.com/ajayjetty/oj-research-staging

An open, practical guide to building AI systems: which design to pick, where to find properly licensed data, and how to test what you build. It comes with small starter programs that run.

**You need:** Python 3.9 or newer and git. There is nothing to install and no key.

Here you test a guide as much as code. If you are new to AI you are the right person, because the guide has to work for you too.

### Set it up

```bash
git clone https://github.com/ajayjetty/oj-research-staging.git
cd oj-research-staging
python3 starters/fraud-triage/triage.py
```

It should print a small table of results in a few seconds.

### Use it

**Step 1. Explain the result.** Read `starters/fraud-triage/README.md`. Then say in your own words what the program did, and whether the model beat the simple rule. If you cannot, tell us which sentence lost you.

**Step 2. Run the starters' own tests.**

```bash
cd starters
python3 -m unittest discover -s tests -t .
cd ..
```

It should end with 25 tests and OK.

**Step 3. Follow the guide from the top.** Read `guide/general/foundations/how-to-build.md`, then `evaluate.md` in the same folder. Write down every step you could not act on.

**Step 4. Check the facts.** Pick five datasets in `guide/datasets.md` and open each link. Does the license on that page match what our table says? Does the link still work?

### Try your own

Pick a small made-up problem, such as sorting messages for a shop. Plan it with `how-to-build.md`, one or two sentences for each step. Where did the guide help, and where did it leave you guessing?

### Try to break it

Run these inside the `starters` folder. For each one, say what came back and whether a beginner would understand it.

1. **Split an empty report.**

```bash
python3 -c "from ojstarters.extract import split_items; print(split_items(''))"
```

2. **Forecast from too little history:** two numbers, when it needs twelve.

```bash
python3 -c "from ojstarters.forecast import seasonal_naive; print(seasonal_naive([1, 2], 3, 12))"
```

3. **Score a test where every answer is the same.**

```bash
python3 -c "from ojstarters.metrics import auc; print(auc([1, 1, 1], [0.2, 0.5, 0.9]))"
```

**Optional, free but slower:** repeat one of the measured results. `experiments/README.md` has the steps. It downloads open datasets first. Does your number match ours?

### Send back

A [hand test result](https://github.com/ajayjetty/openjetty/issues/new?template=hand-test-result.md), with your plan and your five dataset checks. A wrong fact or a dead link goes to [OJ Research's issues](https://github.com/ajayjetty/oj-research-staging/issues/new/choose).

## Reconciliation

**Repo:** https://github.com/ajayjetty/oj-recon

It matches a bank statement to a ledger and lists every mismatch with the file and line it came from: what is in the bank and not the ledger, what is in the ledger and not the bank, what matched with a fee taken off, and what a person needs to choose. All the money math is plain code in cents. It posts nothing to any ledger.

**You need:** Node 22.18 or newer, git and a browser. No key: the model is optional and every step below runs with it off.

### Set it up

```bash
git clone https://github.com/ajayjetty/oj-recon.git
cd oj-recon
npm install
npm test
```

The tests should end with `pass 13` and `fail 0`.

### Use it

**Step 1. Reconcile the demo files.**

```bash
node src/cli.ts --bank data/demo/bank.csv --ledger data/demo/ledger.csv --settings data/demo/settings.json --out out/demo
```

It should say: 21 matched groups; 4 bank only, 3 ledger only, 3 with a difference, 3 for review, 0 rows not read. Totals check holds.

**Step 2. Read the report.** Open `out/demo/report.md`. Pick two lines from each section and find them in `data/demo/bank.csv` and `data/demo/ledger.csv` by the line number it gives. Is each one really what the report says? Check one "with a difference" by hand: bank amount minus ledger amount.

**Step 3. Use the page.**

```bash
npm run demo
```

Open http://127.0.0.1:4317/ and press Reconcile. The numbers should match step 1.

### Try your own

Copy the two demo files. In your copies, plant 10 problems and write them down first: a bank line with no ledger entry, a ledger entry with no bank line, a bank fee taken off a payment, one payment split across two ledger entries, a payment and its return, a date two days off, and so on. Run it on your copies with `--out out/mine`. Count how many of your 10 it found, how many it put in the wrong section, and anything it flagged that you did not plant.

### Try to break it

Each one should give a short, clear message and no long error.

1. **A bank file with only the header row.** What does it say about the missing bank lines?
2. **A row it cannot read.** Add a line to your bank copy with a date like `31/02/2026` and the amount `abc`. Does it list the row and say why?
3. **A file that is not there.** Point `--bank` at a file name that does not exist.
4. **The wrong file.** Point `--bank` at a text file with one word in it.
5. **Two currencies.** Change one ledger entry's currency to EUR. It must not match it to a USD bank line.

### Send back

A [hand test result](https://github.com/ajayjetty/openjetty/issues/new?template=hand-test-result.md), with your 10 planted problems and what it found for each. Problems go to [Reconciliation's issues](https://github.com/ajayjetty/oj-recon/issues/new).

## Three-way match

**Repo:** https://github.com/ajayjetty/oj-threewaymatch

It matches supplier invoices to purchase orders and goods receipts, and lists every mismatch for a person to review: price, quantity, missing receipt, duplicate invoice, wrong tax, totals that do not add up, items not on the order. Each mismatch cites the file and line it came from. It pays nothing and approves nothing.

**You need:** Python 3.9 or newer, git and a browser. No key: every step below runs without the model. With the model off, it matches the spreadsheet invoices and sends the printed (text) invoices to a person.

### Set it up

```bash
git clone https://github.com/ajayjetty/oj-threewaymatch.git
cd oj-threewaymatch
python3 -m unittest discover tests
```

It should say `Ran 21 tests` and `OK`.

### Use it

**Step 1. Check the matching against the answer key.** This uses the answer key's readings of every document, so it needs no model.

```bash
python3 -m tri eval --set heldout --reader key
```

It should say: 19 invoices, 6 clear; found 16 of 16, false 0; duplicates 2 of 2.

**Step 2. Run it with the model off.**

```bash
python3 -m tri match data/sets/heldout --reader off --out out/off
```

It should say 19 invoices, 1 clear. Open `out/off/report.md`. For each mismatch on the spreadsheet invoices, open the file and line it cites in `data/sets/heldout` (`invoices_edi.csv`, `pos.csv`, `receipts.csv`, `suppliers.csv`) and check it by hand. Each printed invoice should say it needs a person because the model is off.

**Step 3. Use the page.**

```bash
python3 -m tri serve
```

Open http://127.0.0.1:8785/ and press Match. With the development set and the answer key it should say 13 of 13 mismatches found, 0 listed wrongly, 4 of 4 clean invoices clear.

### Try your own

Copy `data/sets/heldout` to a new folder. In your copy of `invoices_edi.csv`, plant 10 problems and write them down first: a higher price than the order, more units than were received, a line for an item not on the order, the same invoice twice, a total that does not add up, a wrong supplier tax id, and so on. Run `match` on your folder with `--reader off --out out/mine`. Count how many it found, how many it named wrongly, and anything it flagged that you did not plant.

### Try to break it

Each one should give a short, clear message and no long error.

1. **A folder that is not there.** Run `match` on a folder name that does not exist. Does it tell you?
2. **No invoices.** In your copy, keep only the header row of `invoices_edi.csv` and delete the `invoices` folder.
3. **A number it cannot read.** Change one quantity in `invoices_edi.csv` to `abc`. Does it name the line and send it to a person?
4. **A unit with no conversion.** Bill in a unit that is not in `item_units.csv`. It must not guess.
5. **Another currency.** Change one invoice's currency to EUR. It must list it, not convert it.

### Send back

A [hand test result](https://github.com/ajayjetty/openjetty/issues/new?template=hand-test-result.md), with your 10 planted problems and what it found for each. Problems go to [Three-way match's issues](https://github.com/ajayjetty/oj-threewaymatch/issues/new).
