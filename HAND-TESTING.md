# Hand test a project

Automated tests only check what someone thought to check. A person finds the rest. These five projects are open for anyone to test by hand. You do not need to be an expert, and a fail is as useful as a pass.

They have not all met [the Jetty Standard](STANDARD.md) yet. Your test is part of how they get there.

| Project | What it does | You need |
|---|---|---|
| [FormFill](#formfill) | Fills your own forms from your own records | Node 22.13+ |
| [Reader](#reader) | Turns messy price lists and spreadsheets into clean rows | Node 22.13+ |
| [AgentCoreo](#agentcoreo) | A personal AI assistant on your own computer | Python 3.9+ |
| [OJ Teach](#oj-teach) | Trains a small image model for one job | Python 3.9 to 3.12 |
| [OJ RAG](#oj-rag) | Answers questions from a company's files, with the source | Python 3.9+ |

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
