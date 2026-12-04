# Lightweight Java REST APIs with Javalin, and SQL vs NoSQL

![Course](https://img.shields.io/badge/course-Team%20Project%20%E2%80%93%20IT-0B7A75)
![Topics](https://img.shields.io/badge/topics-A14%20%2B%20B09-2F6DB5)
![Track](https://img.shields.io/badge/track-basic%20(40%2B%20min)-E0912B)
![Javalin](https://img.shields.io/badge/Javalin-7.3.0-0B4F4A)
![Java](https://img.shields.io/badge/Java-17%2B-C8442F)
![Slides](https://img.shields.io/badge/slides-22-5B6B7A)

Presentation for **Team Project – IT**, Vistula University, Computer Science.
It combines two assigned topics into one coherent talk:

- **A14** – Javalin: Building a Lightweight Java REST Application
- **B09** – SQL vs NoSQL

The talk follows one small domain (tasks that belong to categories) through both halves of a REST API:
the web layer written with Javalin, and the persistence layer, where a relational (SQL) and a document (NoSQL) model are compared and then hidden behind one repository interface.

## Authors and contributions

| Student | Student ID | GitHub username |
|---|---|---|
| Pavlo Budko | 72591 | vistula-team-project-72591 |
| Leonid Bohdanov | 73179 | vistula-team-project-73179 |

Faculty of Computer Science, Vistula University. Track: **basic (grade 3.0)**, one shared presentation and one shared recording per team.

### Individual contributions

| Author | Contribution and relevant Git history |
|---|---|
| Pavlo Budko (72591) | Video: creation and editing of the recording, narration (voice-over), and publication on YouTube. Research and collection of official documentation and sources. Repository setup and README. |
| Leonid Bohdanov (73179) | Full creation of the presentation: slides, structure, diagrams and speaker notes (`presentation.pptx`). |

## Links

| Item | Link |
|---|---|
| GitHub repository | [URL of this repository](https://github.com/vistula-team-project-72591/presentation-javalin-sql-vs-nosql) |
| YouTube recording | [URL of the YouTube video](https://youtu.be/mrX0KrEZTm4) |
| PowerPoint (.pptx) | [presentation.pptx](presentation.pptx), [direct GitHub URL of the file](https://github.com/vistula-team-project-72591/presentation-javalin-sql-vs-nosql/blob/main/presentation.pptx) |
| PDF (optional) | [presentation.pdf](presentation.pdf) |

## Learning objectives

After the presentation the audience can:

1. Explain how Javalin handles routing, requests, JSON, validation and errors.
2. Structure a REST API in layers (controller, service, repository) with manual dependency wiring.
3. Compare the relational and the document data model on one domain.
4. Choose a database for a given API and isolate that choice behind an interface.

## Contents and timestamps

Estimated from the narration script at about 125 words per minute. **Replace with the real times of the final recording.**

- 00:00 Slide 1: Title
- 01:02 Slide 2: What you will learn
- 02:35 Slide 3: The problem: a REST API with storage
- 04:25 Slide 4: Javalin at a glance
- 06:20 Slide 5: Setup and Hello World
- 08:08 Slide 6: Routes and handlers
- 10:17 Slide 7: Request lifecycle and error handling
- 12:19 Slide 8: JSON and validation
- 14:23 Slide 9: Layers with manual wiring
- 16:16 Slide 10: Javalin vs an annotation-driven framework
- 18:20 Slide 11: Testing and packaging
- 20:14 Slide 12: Part 2: SQL vs NoSQL
- 21:34 Slide 13: The relational model
- 23:39 Slide 14: The document model (MongoDB)
- 25:43 Slide 15: The same question in both models
- 27:32 Slide 16: Consistency and transactions
- 29:38 Slide 17: Schema change and scaling
- 31:26 Slide 18: Which one should we choose?
- 33:24 Slide 19: One API, swappable persistence
- 35:31 Slide 20: Common mistakes
- 37:43 Slide 21: Summary
- 39:38 Slide 22: References and questions

## Repository contents

```text
.
├── README.md             this file
├── presentation.pptx     editable slides with complete speaker notes
├── presentation.pdf      optional viewing copy
├── speaker-notes.md      narration script, identical to the notes in the PPTX
└── doc/
    └── architecture.md   Mermaid diagrams (layers, lifecycle, ER, documents, adapters)
```

This is the basic, theoretical track, so there is no runnable application. All code is shown as illustrative snippets in the slides and below.

## Code examples from the slides

Javalin 7 application skeleton (routes are declared inside `create`, none can be added after `start`):

```java
public static void main(String[] args) {
    Javalin.create(config -> {
        config.routes.get("/", ctx -> ctx.result("Hello World"));
    }).start(7070);
}
```

Validation and central error mapping:

```java
CreateTask dto = ctx.bodyValidator(CreateTask.class)
    .check(t -> t.title() != null && !t.title().isBlank(), "title is required")
    .get();

config.routes.exception(NotFoundException.class,
    (e, ctx) -> ctx.status(404).json(new ApiError("NOT_FOUND", e.getMessage())));
```

The same question in SQL and in MongoDB:

```sql
SELECT t.title, c.name
FROM tasks t
JOIN categories c ON c.id = t.category_id
WHERE t.status = 'OPEN'
ORDER BY t.title;
```

```javascript
db.tasks.find({ status: "OPEN" }, { title: 1, "category.name": 1 }).sort({ title: 1 })
```

One repository interface, two possible adapters:

```java
public interface TaskRepository {
    List<Task> findAll(String status);
    Optional<Task> findById(String id);
    Task save(Task task);
    void delete(String id);
}
```

Architecture diagrams are in [`doc/architecture.md`](doc/architecture.md).

## Sources

- Javalin documentation: <https://javalin.io/documentation> (version 7.3.0, Java 17+, Jetty 12; routes defined in `config.routes`; validation; exception and error mapping; `before` and `after` handlers)
- Javalin 7 release notes: <https://javalin.io/news/javalin-7.0.0-stable.html>
- Javalin testing tutorial: <https://javalin.io/tutorials/testing>
- PostgreSQL documentation: <https://www.postgresql.org/docs/>
- MongoDB manual: <https://www.mongodb.com/docs/manual/>
- MongoDB transactions: <https://www.mongodb.com/docs/manual/core/transactions/> (single-document atomicity; multi-document transactions on replica sets from 4.0 and on sharded clusters from 4.2)

Version-specific statements were checked against these pages on 3 December 2026. Versions change, so check the current documentation.

## Notes

- No secrets or personal data other than the required student IDs are included.
- Slides and speaker notes were drafted with AI assistance (Claude) and reviewed by the authors, who are responsible for their accuracy.
- The comparison of Javalin and Spring Boot is conceptual; no performance claims are made.
