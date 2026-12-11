# Kids' Storybook Spelling and Vocabulary Builder

A C# console application that helps Grade 1–3 learners practice spelling and build vocabulary using words and stories from storybooks. Students read short stories and take spelling quizzes that give instant feedback and a guided hint after a wrong answer. Teachers manage the words, stories and classes. Parents guide their children and follow their progress.

Final project for **CPE261 – Object-Oriented Programming** by John Kyle Bacaro (BSCpE 2 - H3).

![Main menu](Final%20Documentation/Screenshots/Figure01_main_menu.png)

## Features

- **Three roles:** Teacher, Parent and Student, each with its own portal and color.
- **Spelling quizzes** by grade and difficulty (Easy, Medium, Difficult), with a guided hint after a wrong first answer.
- **Storybook reading:** 45 words and 45 short stories, 15 per grade.
- **Class management:** teachers create a class and add or remove students.
- **Progress tracking:** quiz history tables and color-coded bar charts for students, classes and families.
- **Report export:** student, class and tier reports saved as text files.
- **Text-file storage:** accounts, words, stories, scores and classes are saved between sessions. Passwords are stored as SHA-256 hashes.

## Screenshots

| Spelling quiz with a guided hint | Quiz results |
|---|---|
| ![Guided hint](Final%20Documentation/Screenshots/Figure17_quiz_hint.png) | ![Quiz results](Final%20Documentation/Screenshots/Figure19_quiz_results.png) |

| Teacher: class progress | Parent: my children |
|---|---|
| ![Class progress](Final%20Documentation/Screenshots/Figure08_progress_summary.png) | ![My children](Final%20Documentation/Screenshots/Figure12_my_children.png) |

All 30 screenshots are in [`Final Documentation/Screenshots`](Final%20Documentation/Screenshots).

## Requirements

- Windows 10 or 11
- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- A terminal that supports color and UTF-8, such as Windows Terminal

## How to run

```powershell
git clone https://github.com/kyloshibels-bacs/StorybookSpellingApp.git
cd StorybookSpellingApp
dotnet run
```

On first run the program creates its data files (`Users.txt`, `Vocabulary.txt`, `Stories.txt`, `Scores.txt`, `Classes.txt`) next to the program. Register a teacher first, then register a parent and child, and have the teacher add the child to a class.

**Controls:** Up/Down arrows to move, Enter to select, number keys 1–9 to jump, Esc to go back.

## Project structure

| Part | Files |
|---|---|
| Entry point | `Program.cs` |
| Models | `User.cs`, `VocabularyWord.cs`, `Story.cs`, `ScoreRecord.cs`, `SchoolClass.cs` |
| Portals | `Portal.cs`, `TeacherPortal.cs`, `ParentPortal.cs`, `StudentPortal.cs`, `Interfaces.cs` |
| Services | `AuthService.cs`, `QuizSession.cs`, `FileManager.cs`, `ReportExporter.cs` |
| UI helpers | `Ui.cs`, `InputHelper.cs`, `ChartHelper.cs` |

## Built with

- C# and .NET 10
- [Spectre.Console](https://spectreconsole.net/) for menus, tables and charts
