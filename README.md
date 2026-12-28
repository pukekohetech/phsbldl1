# US 24352 · Safety knowledge

Level 1 Building safety assessment. The repository also includes `questions2.json` and `questionsmat.json`. Check which bank you are editing before changing a question.

## Editing the assessment

Start with [questions.json](questions.json) for the assessment title and question bank. Check [script.js](script.js) for how the page loads and presents the questions. After editing, validate the JSON and try the changed questions with fictional student details.

## Local preview

With Python 3 installed, run this command from the repository root.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [the main page](http://127.0.0.1:8000/index.html) in a browser. Stop the server with Ctrl+C.
