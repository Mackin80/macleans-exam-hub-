# Maclean's Exam Hub

BECE and WASSCE practice website. 14 subjects, each with 3 different tests. Each test has 40 objective questions and 6 theory questions (answer any 5).
The site gives each student the next test they have not taken, so no question is repeated (1,680 objectives and 252 theory questions in total).
Objectives are marked automatically; theory is self-marked with the marking scheme; the site gives a WAEC-style grade.

## Files
- `index.html` – the whole website
- `papers.json` – all mock-test questions, answers and marking schemes
- `pastq.json` – the "Questions by year" page (core subjects, 2012–2025)
- `render.yaml` – settings for hosting on Render (static site)

## Host on Render
1. Upload these files to a new GitHub repository.
2. On render.com choose **New → Static Site** and pick the repository.
3. Leave **Build Command** empty and set **Publish Directory** to `.`
4. Click **Create Static Site**. Your link will look like `https://macleans-exam-hub.onrender.com`.

## Adding or changing questions
Edit `papers.json`. Each objective has `q` (question), `o` (four options) and `a` (index of the correct option, 0 = A).
Each theory question has `q`, `marks` and `points` (each with `p` = marking point and `m` = marks).
Every question also has `t`, its test number. To add Test 4, add 40 objectives and 6 theory questions with `"t": 4` and set `tests` to 4.

## Questions by year
`pastq.json` holds the core-subject questions grouped by year. Each question has `q`, `o` (four options), `a` (index of the correct option) and `e` (explanation shown with the answer).
These are practice questions in WAEC style, not official WAEC papers. Only add questions you wrote or have permission to use.
