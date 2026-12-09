# Software Quality Engineering Labs

Python files organized from the seven supplied lab PDFs, with complete added
solutions for code-based tasks whose manuals provide instructions only.

**Contents: 7 labs, 27 task folders, and 39 Python files.** The 39 files include
13 supplied example programs and 26 added solutions or manual-workflow support
scripts. There are no prompt-only Python starter files.

## Folder layout

| Path | Contents |
| --- | --- |
| `Lab-01/` through `Lab-07/` | One folder for each supplied manual |
| `Lab-XX/Tasks/Task-NN/*.py` | One Python file for each numbered practical activity or final task |
| `Lab-XX/Output/screenshots/` | Screenshots captured when you run the scripts |
| `Lab-XX/Output/results/` | Generated reports, timings, logs, and manual observations |
| `Lab-XX/README.md` | Exact source mapping, commands, and lab-specific notes |
| `Lab-XX/Exercises/Exercise-NN/` | Separately numbered examples or supplementary exercises where the manual distinguishes them from final tasks |
| `Lab-02/Templates/` | Blank CSV worksheets and a conclusion prompt for the manual reporting lab |
| `Lab-07/Resources/` | A local password-confirmation practice form for the source's otherwise unspecified target |
| `TASK_INDEX.csv` | Complete list of the 39 scripts, their source activities, pages, and provenance |
| `VALIDATION.md` | What was checked and the limits of those checks |

Output folders are initially empty except for directory markers. Screenshots and
execution results are generated from your own runs; no classroom evidence has
been invented.

## Lab inventory

| Lab | Topic | Files in Tasks | Additional files in Exercises | Total Python files |
| --- | --- | ---: | ---: | ---: |
| 01 | Browser launch, navigation, history, refresh | 6 | 0 | 6 |
| 02 | Defect life cycle, bug reporting, severity and priority | 4 | 2 | 6 |
| 03 | Text fields, checkboxes, radio buttons, dropdowns | 6 | 0 | 6 |
| 04 | JavaScript alerts, confirmation and prompt dialogs | 3 | 3 | 6 |
| 05 | Implicit and explicit waits | 2 | 2 | 4 |
| 06 | Browser/element screenshots and failure evidence | 3 | 3 | 6 |
| 07 | Required fields, phone validation, password confirmation | 3 | 2 | 5 |
| **Total** | | **27** | **12** | **39** |

Labs 01 and 03 number their two examples and four exercises as one sequence,
so all six appear under `Tasks`. Labs 04-07 have separate exercise and final-task
lists; both are included. Lab 07 prints its final tasks as **19, 20, and 21**;
these map to **Task-01, Task-02, and Task-03** here. Each file records the original
number and source page.

## How to run

1. Extract the ZIP completely. Keep the whole folder together.
2. Install Python 3.10 or newer and Google Chrome.
3. Open a terminal in the extracted project folder, alongside this README.
4. Install the dependency and run one file at a time:

```bash
python -m pip install --upgrade -r requirements.txt
python Lab-01/Tasks/Task-03/task_03_three_websites.py
```

If Windows recognizes `py` instead of `python`, use `py` in those commands.
You can also open the entire project folder in VS Code and run an individual
file using the same Python interpreter where Selenium is installed.

For an isolated Windows environment, the following does not require activating
a PowerShell script:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade -r requirements.txt
.\.venv\Scripts\python.exe Lab-01\Tasks\Task-03\task_03_three_websites.py
```

Most scripts open a visible Chrome window. Use normal Python execution, without
`-O`, so the educational assertions remain enabled. Modern Selenium normally
manages its compatible browser driver automatically; the first run may need
internet access to download it. The live website tasks also need internet.
See [Selenium's official Python setup documentation](https://www.selenium.dev/selenium/docs/api/py/).

Run files individually rather than running every test at once: Lab 02 asks for
terminal input, and the Lab 06 failure-capture demonstration deliberately fails.

## What was extracted and what was added

Each Python module starts with a source/provenance docstring.

- **Supplied code:** The manual's complete examples are retained. PDF page
  breaks and indentation artifacts were repaired. Lab 04 Exercises 2-3 were
  fragments that depended on an earlier browser; documented imports, session
  setup, and cleanup make them independently executable.
- **Added solutions:** The PDF's instruction-only programming tasks now have
  implementations, assertions or checks, browser cleanup, and useful output
  where applicable. Added code is explicitly labeled, never presented as text
  that was printed in the manual.
- **Manual Lab 02:** Its scripts assist evidence collection, classification,
  reporting, triage, and metric calculation. You still perform exploration and
  enter your real findings and judgments. Blank templates are included.

The original PDFs are not duplicated inside this code archive. Their exact
filenames and page references are included throughout for comparison with the
seven files you supplied.

## Notes before running particular labs

### Lab 02 - manual reporting workflow

The supplied Lab 02 is a Software Testing and Quality Assurance manual about
defects, using SauceDemo. It is not the element-location Lab 02 referenced by
Lab 03. This package follows the actual attached manual.

Run Tasks 1-4 in order. Task 2 prompts you to explore the browser and enter
observations. Continue an existing observation file with its `--resume` option.
Tasks 3-4 accept `--input` to choose a specific preceding CSV. Screenshots in
observation/report files are referenced relative to `Lab-02`.

The scripts do not invent the required eight observations or five defect
reports. The supplemental challenge script labels hypothetical reports
separately, as permitted by that challenge. The README also lists the peer
triage and conclusion requirements.

### Lab 06 - screenshot locations and expected failures

The added task solutions save pictures under `Lab-06/Output/screenshots` and
reports under `Lab-06/Output/results`, regardless of the current terminal folder.
The original extracted exercises retain relative screenshot filenames; the lab
README shows how to run them from the intended screenshot directory.

Task 3 intentionally contains **one pass, one assertion failure, and one error**
to demonstrate screenshots before browser cleanup. Its expected default exit
code is 1. Use `--pass-only` for the passing demonstration alone. The original
Exercise 2 retains the PDF's Google `hplogo` selector, which may require updating
after inspecting the current Google page.

### Lab 07 - test interpretation and local password form

The phone task reports two distinct behaviors: whether letters are prevented
from entering the field and whether invalid submission is rejected. Its strict
input-filtering assertion fails if letters remain, even when form validation
rejects them. The inspected DemoQA source uses a text field with a numeric
pattern, so the README explains why a strict failure is expected and what it
means. Numeric input is checked as a positive control.

The supplied DemoQA student form has no password-confirmation field. Task 3
therefore uses the clearly labeled local form included under `Resources`. It
tests mismatch rejection and matching-password acceptance without sending any
data. It is an adaptation for the exercise, not a claim that DemoQA offers that
field. You can run this local form test with:

```bash
python Lab-07/Tasks/Task-03/task_03_password_confirmation.py
```

## Validation status

All 39 Python files were checked for valid syntax. The CSV reporting workflow
was exercised with synthetic inputs kept outside this archive. Additional
simulated-driver checks covered observation preservation/resume and screenshot
capture before test cleanup. The local form's JavaScript passed a syntax check.

**Live Selenium browser runs were not performed during preparation.** A usable
Selenium/browser/driver combination was unavailable in that environment.
Run the scripts locally to produce actual screenshots and results. Websites,
consent dialogs, advertisements, and element locators can change; inspect the
actual page if a live interaction fails. See `VALIDATION.md` for details.
