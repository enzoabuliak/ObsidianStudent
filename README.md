# Student Vault

An opinionated, ready-to-use [Obsidian](https://obsidian.md) vault for high school and college students. Clone it, open it in Obsidian, start taking notes. No plugins required.

---

## What's in here

```
student-vault/
├── Home.md                     ← dashboard / starting point
├── 00_Inbox/                   ← dump captures here, sort later
├── 02_Weekly Reviews/          ← weekly retro & planning
├── 03_School/
│   ├── Classes/                ← one folder per class
│   ├── Assignments/            ← assignment tracker + individual assignments
│   └── Exams/                  ← exam tracker
├── 04_Projects/
│   ├── Active/                 ← things you're working on now
│   ├── Archive/                ← finished or abandoned
│   └── Ideas/                  ← stuff you might build/write someday
├── 05_Sources/                 ← research notes — books, articles, interviews
├── 06_General Notes/           ← anything that doesn't fit elsewhere
│   └── Daily Notes/            ← one note per day
├── Assets/                     ← images, PDFs, attachments
└── Templates/                  ← templates you'll use a lot
```

## Setup

1. **Clone or download** this repo.
2. **Open Obsidian** → "Open folder as vault" → pick the cloned folder.
3. **Enable the Templates core plugin** (Settings → Core plugins → Templates) and set the template folder to `Templates`.
4. **Optional:** Enable the Daily Notes core plugin and set its template to `Templates/Daily Note.md` and its folder to `06_General Notes/Daily Notes`.

That's it. No community plugins required.

## How to use the templates

- **Daily Note** — start your day, log what got done, plan tomorrow.
- **Weekly Review** — Sunday evening, look back and plan forward.
- **Class Overview** — one per class. Duplicate `Templates/Class Overview.md` into `03_School/Classes/NN_ClassName/`.
- **Lecture Note** — one per lecture inside the class folder.
- **Assignment** — one per assignment. Track due dates and progress.
- **Project Note** — one per project (school project, side project, anything).
- **Source Note** — one per book/article/source for research papers.

## Conventions

- **Class folders are numbered** (`01_Math`, `02_English`, ...) so they sort the way you read your schedule, not alphabetically.
- **Each class folder has a `NN_ClassName.md`** at its root — the class overview.
- **Wikilinks (`[[like this]]`) connect everything.** Link your daily note to the lecture you took, the lecture to the class, the source to the project that uses it.
- **Tags are flat and lowercase** — `#school`, `#project`, `#source`, `#daily`, `#weekly`.

## Customizing

This is a starting point, not a religion. Rename folders, delete what you don't need, add what you do. The numbered prefixes are a suggestion — keep them or drop them.

Some likely tweaks:
- Replace `01_Example Class` with your actual classes.
- Edit `Home.md` to fit your week.
- Add an optional "habit" section to the Daily Note (language practice, gym, journaling — whatever).

## License

MIT — do whatever you want with it. See `LICENSE`.
