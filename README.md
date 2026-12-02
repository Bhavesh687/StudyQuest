# StudyQuest

StudyQuest is a JavaFX desktop study planner and AI learning assistant. It combines quests, XP, academic planning, and AI study tools in one local desktop application.

## Features

- **Study dashboard and quests:** Create and manage study quests, track progress, and earn XP when quests are completed.
- **Academic planner:** Organize semesters, subjects, units, chapters, exam dates, and syllabus progress.
- **AI study chat:** Ask questions and keep chat history in the local StudyQuest database.
- **Quiz generation:** Generate study questions by subject, topic, difficulty, and question count.
- **Flashcards:** Generate flashcards and review saved cards later.
- **PDF Study Room:** Extract text from notes, ask questions about it, or request a structured summary.

## Requirements

- Java Development Kit (JDK) 21
- Apache Maven 3.9 or newer
- Windows, macOS, or Linux with a graphical desktop

## How to run

1. Download `StudyQuest.zip` from this repository and extract it.
2. Install a Java 21 JDK and Apache Maven. Open a new terminal and confirm `java -version` and `mvn -version` work.
3. Open the extracted `StudyQuest` folder in IntelliJ IDEA as a Maven project, or open a terminal in that folder (the folder containing `pom.xml`).
4. Start the app from the project folder:

```shell
mvn javafx:run
```

Maven downloads the dependencies, including JavaFX 21.0.6. In IntelliJ, you can also run `com.studyquest.Main`.

## AI providers

AI setup is optional for the planner and quest features. The AI Trainer supports **OpenAI Cloud**, **Ollama Local**, and **Automatic** mode (OpenAI first, then Ollama if needed).

- For OpenAI, set the `OPENAI_API_KEY` environment variable, then restart IntelliJ or your terminal before launching the app. Never put an API key in source code or commit it to Git.
- For Ollama, install Ollama, download a model such as `llama3.2`, and keep its local service running.
- Optional settings: `STUDYQUEST_OPENAI_MODEL`, `STUDYQUEST_OLLAMA_MODEL`, and `STUDYQUEST_OLLAMA_URL`.

Detailed AI setup instructions are in `StudyQuest/AI_TRAINER_SETUP.md` inside the downloaded ZIP. OpenAI API usage is billed separately from a ChatGPT subscription.

## Local data and privacy

StudyQuest stores its SQLite database on your computer at `~/.studyquest/studyquest.db` (on Windows, `%USERPROFILE%\.studyquest\studyquest.db`). Chat history and saved flashcards are stored locally. Submitted prompts and any included PDF text are sent to the selected AI provider.

## Current limitations

- **Focus, Achievements, and Analytics** are navigation placeholders in this release; those sections are not implemented yet.
- PDF support extracts embedded text only. Scanned or image-only PDFs are not supported because OCR is not included.
- At most the first **50,000 characters** extracted from a PDF are sent in an AI request.
- Generated quizzes are returned as study text rather than an interactive scored quiz.
- AI responses can be inaccurate; check important facts, definitions, and formulas against your source material.
