# StudyQuest

StudyQuest is a JavaFX desktop study planner and AI learning assistant. It combines quests, XP, academic planning, and AI powered study tools in one local desktop application.

## Features

- **Study dashboard and quests:** Create and manage study quests, track progress, and earn XP when quests are completed.
- **Academic planner:** Organize semesters, subjects, units, chapters, exam dates, and syllabus progress.
- **AI study chat:** Ask questions and keep chat history in the local StudyQuest database.
- **Quiz generation:** Generate study questions by subject, topic, difficulty, and question count.
- **Flashcards:** Generate flashcards and review saved cards later.
- **PDF Study Room:** Extract text from notes, ask questions about it, or request a structured summary.

## Requirements

- Java Development Kit (JDK) 21
- Apache Maven
- Windows, macOS, or Linux with a graphical desktop

## Run StudyQuest

1. Download `StudyQuest.zip` from this repository and extract it.
2. Open the extracted `StudyQuest` project folder in IntelliJ IDEA as a Maven project, or open a terminal in that folder.
3. Run the app with:

```shell
mvn javafx:run
```

Maven downloads the required dependencies, including JavaFX 21.0.6. In IntelliJ, you can also run `com.studyquest.Main`.

## AI providers

StudyQuest supports **OpenAI Cloud**, **Ollama Local**, and **Automatic** mode (OpenAI first, then Ollama if needed).

- For OpenAI, set the `OPENAI_API_KEY` environment variable, then restart IntelliJ or your terminal before launching the app. Never place an API key in source code or commit it to Git.
- For Ollama, install Ollama, download a model such as `llama3.2`, and keep its local service running.
- Optional settings: `STUDYQUEST_OPENAI_MODEL`, `STUDYQUEST_OLLAMA_MODEL`, and `STUDYQUEST_OLLAMA_URL`.

See [`AI_TRAINER_SETUP.md`](AI_TRAINER_SETUP.md) for provider setup details. OpenAI API usage is billed separately from a ChatGPT subscription.

## Local data and privacy

StudyQuest stores its SQLite database on your computer at `~/.studyquest/studyquest.db` (on Windows, `%USERPROFILE%\.studyquest\studyquest.db`). Chat history and saved flashcards are stored locally. When you submit a prompt, the selected AI provider receives that prompt and any included study text. PDF text is extracted locally before it is sent.

## Current limitations

- **Focus, Achievements, and Analytics** are navigation placeholders in this release; those sections are not implemented yet.
- PDF support extracts embedded text only. Scanned or image-only PDFs are not supported because OCR is not included.
- At most the first **50,000 characters** extracted from a PDF are sent in an AI request.
- Generated quizzes are returned as study text rather than an interactive scored quiz.
- AI responses can be inaccurate; check important facts, definitions, and formulas against your source material.
