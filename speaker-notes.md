# Speaker notes (narration script)

The same text is stored in the speaker notes of `presentation.pptx`, slide by slide.

## Slide 1 - Title

Hello everyone, and welcome. We are Pavlo Budko, student ID 72591, and Leonid Bohdanov, student ID 73179, from the Computer Science faculty at Vistula University. This presentation is our submission for the Team Project IT course. It combines two of the proposed topics: A14, building a lightweight Java REST application with Javalin, and B09, SQL versus NoSQL. The idea is simple. A REST API has a front half, the web framework that talks HTTP, and a back half, the database that keeps the data. We will look at one example of each, and then at how to choose and swap the back half without rewriting the front half. This is the basic, theoretical track, so everything we show is explained with diagrams and short code snippets, and the full material is in our GitHub repository.

## Slide 2 - What you will learn

Let us start with the goals and the plan. After this presentation you should be able to do four things. First, explain how Javalin handles routing, requests, JSON and errors. Second, structure a small REST API in clean layers, with the wiring done by hand and no hidden framework magic. Third, compare the relational model and the document model using the same example domain, so that the comparison is fair. And fourth, decide which kind of database fits a given API, and then isolate that decision behind an interface so that it can be changed later.

The plan has four parts. We begin with a short introduction of about five minutes, where we recap what a REST API is and why this combination of topics makes sense. Then roughly sixteen minutes on Javalin: what it is, how to set it up, routing, the request lifecycle, JSON and validation, architecture, how it compares with an annotation-driven framework, and testing. After that about fourteen minutes on SQL versus NoSQL, using one running example of tasks and categories. And we finish with about seven minutes on putting the two halves together, the most common mistakes, and a summary with references. Altogether that is a little over forty minutes.

## Slide 3 - The problem: a REST API with storage

Before we go into details, a quick recap of the problem. A modern web or mobile application usually talks to a backend through a REST API. The client sends an HTTP request, for example GET on slash api slash tasks, and the server answers with a status code and a JSON body. Behind that answer there are always three concerns: handling the HTTP protocol, applying the business rules, and storing the data.

On the Java side there are many ways to build such a backend. Spring Boot is the best known, and it gives you a big ecosystem with annotations and automatic configuration. At the other end of the spectrum are minimal frameworks, where you write the routes and the wiring explicitly. Javalin belongs to the second group, and that is exactly why it is a good learning tool. You can see every step of a request in your own code.

On the data side, the first big decision is the data model. Do you store data in related tables, or in self-contained documents? That is the SQL versus NoSQL question. It is not a matter of fashion. It changes how you write queries, how you validate data, and what guarantees you get when something goes wrong.

So our central question for the rest of the talk is: how do we build a small, honest REST API in Javalin, and how do we choose and isolate its persistence? We use a tiny domain, tasks that belong to categories, because everybody understands it and it has exactly one relationship, which is enough to show the difference between the two data models.

## Slide 4 - Javalin at a glance

So, what is Javalin? It is a lightweight web framework for Java and Kotlin. The first version appeared in 2017, and the main goals have stayed the same: simplicity, a small API surface, and good interoperability between Java and Kotlin. According to the official documentation, the current version is 7.3.0. Javalin 7 requires Java 17 or newer, and it runs on top of the Jetty 12 web server. That is worth remembering, because many tutorials on the internet were written for older versions. In Javalin 6, for example, the minimum was Java 11 and the server was Jetty 11. In Javalin 7, the setup moved fully into the configuration block, and routes are registered there. You can no longer add routes after the server has started.

What does lightweight mean in practice? There are no annotations to learn, no component scanning, no XML, and no application container. You create an object, you describe the routes with lambdas or method references, and you call start. A request handler is simply a function that receives a Context object. By default the handlers are blocking, which means one request is handled by one thread from the Jetty pool, and that makes the code easy to read and to debug.

The flip side is that Javalin is only a web layer. It does not come with a database layer, dependency injection or a security framework. You choose these yourself. For a course project, and for small services, that is an advantage, because you really understand what is running. For a large enterprise system, you might prefer a framework that provides more of these parts out of the box. We will compare the two approaches in a moment.

## Slide 5 - Setup and Hello World

Let us see how little code a Javalin application needs. The project is an ordinary Maven or Gradle project. You add the Javalin dependency, here version 7.3.0, and you need a JSON library and a logger. The simplest way is the javalin-bundle artifact, which includes Jackson for JSON and a logging implementation. Alternatively you add Jackson and SLF4J yourself. You also need a JDK 17 or newer.

The code is on the right. We call Javalin dot create and give it a configuration lambda. Inside the lambda we declare a route: a GET on the root path, with a handler that sets the response text to Hello World. Then we call start with port 7070, and that is the whole server. There is no main class hidden in a framework, no application properties file. If you run this and open localhost on port 7070, you see the text.

Notice the shape of the code, because it will stay the same all the way through the talk. Everything is configured in one place, the create call. Routes, error handling and plugins all go inside that lambda in Javalin 7. This is a deliberate design decision: the server is fully described before it starts, which avoids a category of bugs where a route is added too late, or from another thread.

To keep this simple application readable as it grows, we will not put all the routes in one giant lambda. Later we will move the handlers into a controller class and wire the objects by hand. But the principle is exactly the same as in this Hello World.

## Slide 6 - Routes and handlers

Now routing. A route is a combination of an HTTP method, a path and a handler. Javalin provides one method for each HTTP verb: get, post, put, patch and delete. Path parameters are written in curly braces, so slash api slash tasks slash open brace id close brace matches any single path segment, and you read it with ctx dot pathParam. There is also a variant with angle brackets which allows slashes inside the value.

On the slide you can see the four core endpoints of our task API. The first returns the whole list as JSON. The second reads the id from the path, and notice that we use pathParamAsClass with Long: Javalin converts the value and, if it is not a number, produces a validation error, so we do not have to write the parsing code ourselves. The third endpoint creates a task: bodyAsClass reads the JSON body into a Java object, we call the service, and we answer with status 201 Created and the new object as JSON. The last one deletes a task and answers with 204 No Content, which means success without a body.

On the right is a small cheat sheet of the Context object, because Context is the heart of Javalin. It represents both the request and the response. You read data from it, such as path parameters, query parameters, headers and the body. You write to it, with status, header, result and json. And you can pass data between handlers with attributes. Using the correct status codes is part of good REST design: 200 for success, 201 for created, 204 for no content, 400 for a bad request, 404 for not found. Javalin does not enforce this, so it is our responsibility.

## Slide 7 - Request lifecycle and error handling

Next, the lifecycle of a request, because this is where a lot of real-world behaviour lives. When a request arrives, Javalin processes it in a fixed order. First the before handlers run. These are handlers that run before the matching endpoint, and they are the natural place for logging, authentication checks or adding headers. Then the endpoint handler that matches the method and the path runs. After that, the after handlers run, and according to the documentation they run after every request, even if an exception occurred. There are also variants, beforeMatched and afterMatched, that run only when a route was actually matched.

What happens when something goes wrong? Instead of putting try and catch in every handler, Javalin lets you map exceptions to responses. In the code you see that we register an exception handler for our own NotFoundException. Whenever any handler throws it, for example when the service cannot find a task with the given id, the mapper sets status 404 and returns a small JSON error object. The handlers stay clean: they simply throw, and the translation to HTTP happens in one central place.

There is a second mechanism, error mapping, which works on status codes instead of exceptions. If no route matches, the result is a 404, and with an error handler for 404 we can return a consistent JSON body instead of a default page. The same can be done for 500.

The benefit of this design is consistency. All clients of the API get the same error format, and we avoid leaking stack traces. A common mistake is to let unexpected exceptions reach the user as raw server pages. A central error mapping solves that with a few lines.

## Slide 8 - JSON and validation

A REST API lives on JSON, so let us look at how Javalin deals with it. The default JSON mapper is Jackson. When you call ctx dot json with an object, Javalin serializes it to JSON and sets the content type. When you call bodyAsClass, it deserializes the request body into a Java class. If you need to customize the mapper, for example to skip null fields, the documentation shows how to plug in a configured Jackson mapper. In modern Java the request and response types can be simple records, which are compact, immutable and a good fit for data transfer objects.

Now validation, which is essential, because the body of a request is untrusted input. Javalin has built-in validators. For path and query parameters you use methods like queryParamAsClass, which convert the value to a type and let you provide a default, as in the page parameter on the slide. For the body there is bodyValidator. You chain check calls, each with a rule and an error message, and then call get. If any rule fails, Javalin throws a ValidationException, and by default this is turned into a 400 Bad Request response. In our example the title must be present, not blank, and not longer than two hundred characters.

Two good practices follow from this. First, validate at the edge: invalid data should never reach the service or the database. Second, do not expose your internal model directly. The object that arrives in the request, the object that the service uses, and the object that is stored can be different. A DTO, a data transfer object, lets the API stay stable even if the database changes. That idea will be very useful in the second half, when we replace the database but keep the API.

## Slide 9 - Layers with manual wiring

Now the architecture. If we put the SQL, the validation and the business rules directly in the route lambdas, the code quickly becomes impossible to test and to change. The usual answer is layers, and with Javalin we build them by hand.

Look at the diagram from left to right. The client sends an HTTP request. The first layer is the controller, which in Javalin simply means the handlers we registered in the routes. Its job is small: read the request, call the service, and write the response. The second layer is the service. It contains the business rules, for example that a task title cannot be empty, or that you cannot complete a task twice. It knows nothing about HTTP. The third layer is the repository, which hides how data is stored. It is declared as an interface, and it is the only place that knows about SQL or about MongoDB. Below it is the database itself.

The important part is the wiring. In Spring this is done by a container, using dependency injection. In Javalin we do it explicitly in the main method, by constructor injection: we create the repository, pass it to the service, pass the service to the controller, and register the controller methods as routes. That is only a few lines, and it has real advantages: it is easy to follow, there is nothing to configure, and a test can create the same objects with a fake repository.

This is the manual dependency injection that the topic description asks about, and it is the point at which a lightweight framework teaches you the most. You see exactly what a bigger framework would do for you, and you can decide later whether you need that automation.

## Slide 10 - Javalin vs an annotation-driven framework

How does this compare with an annotation-driven framework such as Spring Boot? The table summarizes the differences in the programming model. We should say clearly that we compare concepts, not performance. Claims such as which framework starts faster or uses less memory depend very much on the setup, and we do not present any ranking here.

In the first row, the programming model. Javalin uses explicit routes and handler functions. Spring Boot uses annotations such as RestController and GetMapping, and the framework discovers your classes. In the second row, wiring: in Javalin you create and pass objects by hand, while Spring Boot has an inversion of control container which injects dependencies for you. Third, configuration: Javalin is configured in Java code in the create block, Spring Boot uses starters, auto-configuration and properties files. Fourth, the surface: Javalin is a small library with a handful of concepts, Spring is a large ecosystem with modules for data access, security, messaging and more.

What does this mean in practice? Javalin is a good fit for learning how HTTP and REST really work, for small services and for prototypes. You get a very short path from an empty project to a running endpoint. Spring Boot is a better fit when a team needs a lot of ready-made infrastructure, such as security, transactions across components and a big community of libraries. The cost of the lightweight approach is that you assemble more yourself, and in a larger system that discipline matters. Neither is better in general. The right choice depends on the size of the system and the experience of the team.

## Slide 11 - Testing and packaging

Two practical topics to finish the Javalin part: testing and packaging. Because Javalin is just a library, testing it is straightforward. There are two levels. At the first level you test the service class on its own, with a fake in-memory repository. These tests are fast and do not need a server or a database. At the second level you test the API: start the application in your test on a free port, send real HTTP requests with a client, and check the status code and the JSON. The official documentation points to a testing tutorial, and the javalin-bundle artifact includes helper tools for this. We recommend checking that tutorial for the exact helper API in the version you use. The goal is to verify the contract: a valid request returns 201, an invalid one returns 400, and an unknown id returns 404.

Packaging is equally simple. Javalin applications are normal Java programs, so the usual way is to build a single runnable jar, a so-called fat jar, using the Maven Shade plugin or the assembly plugin, and run it with java dash jar. That jar can be copied to a server or placed inside a container image. Configuration such as the database URL and credentials should come from environment variables and never from the source code or the repository. This also follows the course rule that secrets must not be committed.

With this we have what we need from the web layer: routes, a lifecycle with central error handling, JSON with validation, a layered structure and tests. Now we turn to the other half, the data.

## Slide 12 - Part 2: SQL vs NoSQL

Now we move to the second part, SQL versus NoSQL. To keep the comparison fair we use one small domain throughout this part: tasks and categories. A category has a name, such as Study or Home. A task has a title, a status, which is OPEN or DONE, and it belongs to exactly one category. That is a one-to-many relationship, one category has many tasks, and it is the simplest relationship that makes the difference between the two models visible.

The same API from the first part will sit on top of both. The endpoints do not change: we still list tasks, filter by status, create, update and delete. What changes is how the data is shaped in the database and what that means for queries, for integrity and for change. Keep in mind one question while we go through the slides: where does the knowledge about the structure of the data live? Is it inside the database, enforced by the schema, or inside the application code? That is the real difference, and everything else follows from it.

## Slide 13 - The relational model

Let us begin with the relational model. Data is stored in tables with rows and typed columns. Every row has a primary key that identifies it, and a relationship between tables is expressed with a foreign key. In our example there are two tables. The categories table has an id and a unique name. The tasks table has an id, a title, a status, and a category id column, which is a foreign key that references categories.

Why is this powerful? First, the database enforces the rules. A task cannot reference a category that does not exist, because the foreign key forbids it. The title cannot be null, because the column is declared not null. The status can be restricted with a check constraint. These are guarantees that hold no matter which application writes the data. Second, each fact is stored once. The name of a category lives in one row, so renaming it is a single update, and every task sees the new name. This is called normalization. Third, SQL is a standard, expressive language. With a JOIN we can combine the two tables, as you see on the slide, and ask for open tasks together with their category names in one query.

What are the costs? The schema has to be designed in advance, and changing it requires a migration, for example an ALTER TABLE statement. Reading an object that spans several tables needs joins, and in Java we need mapping code from rows to objects, either by hand with JDBC or through an ORM like Hibernate. Joins on well-indexed columns are fast, but a badly designed query or a missing index can become slow, so an index on the foreign key column is a good habit.

## Slide 14 - The document model (MongoDB)

Now the document model, using MongoDB as the example. Instead of tables, data lives in collections of documents, and a document is a JSON-like structure, stored internally in a format called BSON. Documents in the same collection do not have to have the same fields. There is no join in the basic model, because the idea is to keep data that is used together inside one document.

On the slide, the task is a single document. The category is embedded as a nested object, and we added a tags array, which in the relational world would need a separate table. To read a task with everything we need, the database returns one document in one read. That is the main strength: the shape of the data matches the shape of the objects in the application, and reads that need a whole aggregate are simple and fast.

The central design decision is embedding versus referencing. Embedding means copying the data into the parent document, as with the category name. This is great when the data is read together and rarely changes. Referencing means storing only an identifier, like a foreign key, and looking up the related document separately, which is better when the related data is shared by many documents, changes often or can grow without limit. If we embed the category name into every task, renaming a category means updating many documents. This is the price of duplication, and it moves the responsibility for consistency from the database to the application.

Note also that the flexible schema is not the same as no schema. The application still expects certain fields. MongoDB can enforce rules with schema validation, but it is optional, and without it a typo in a field name is silently stored.

## Slide 15 - The same question in both models

Let us put the two models side by side with the same question: give me all open tasks, with the name of their category, sorted by title.

On the left is SQL. We select from tasks, join categories on the foreign key, filter on the status and order by title. The result is a flat table with two columns. The query describes what we want, and the database decides how to execute it, using indexes if they exist.

On the right are two MongoDB versions. If the category is embedded in the task, the query is very simple. We call find with a filter on status, project the fields we want, and sort. There is no join at all, because the data is already in the document. If the category is stored in a separate collection and referenced by its id, we need the aggregation pipeline with a lookup stage, which performs a left outer join. It works, but it is more verbose, and it is generally a sign that we might be modelling data relationally inside a document database, and might get more from a relational one.

The lesson is that the query depends on the model, not only on the database product. Embedded documents make the common read trivial, but they make other questions harder. For example, listing all categories with the number of their tasks, or renaming a category, is natural in SQL and requires more work with duplicated data. So think about your access patterns first: which queries will be most frequent, and which operations must be fast. The model should be designed around those.

## Slide 16 - Consistency and transactions

Next, consistency and transactions, which is often the deciding factor. A transaction groups several operations so that they either all succeed or none do. In relational databases this is a core feature, summarized as ACID: atomicity, consistency, isolation and durability. In JDBC you switch off auto commit, run your statements, and then commit, or roll back if an error occurs, as in the snippet. A typical example is moving a task from one category to another while updating a counter. Both changes must be applied together.

What about MongoDB? According to its documentation, an operation on a single document is atomic. Because a document can contain embedded data and arrays, many updates that would need a transaction in SQL are a single atomic operation in MongoDB. And since version 4.0 for replica sets, and 4.2 for sharded clusters, MongoDB also supports multi-document ACID transactions. The documentation notes, however, that a distributed transaction usually costs more than a single-document write, and that transactions are not a replacement for good schema design. So the answer is not that NoSQL has no transactions, but that the data model is meant to reduce the need for them.

Finally, a word on the CAP theorem. In a distributed system, when a network partition happens, you must choose between consistency and availability. Different databases and different configurations make different choices, so it is more accurate to talk about the specific system and its settings than to say that SQL is consistent and NoSQL is available. For our small task API, which runs on one database server, this is not a concern, but it is important when you scale out.

## Slide 17 - Schema change and scaling

Two more points where the models differ: how the structure evolves, and how the system scales.

For change, a relational database has an explicit schema. If we want to add a priority to each task, we write a migration, for example ALTER TABLE tasks ADD COLUMN priority, and tools like Flyway or Liquibase keep these migrations versioned in the repository. The change is deliberate and checked, and existing rows get a default value. In a document database, we can start writing documents with a new field immediately, and old documents simply do not have it. That is convenient for fast iteration. But the application must now handle both shapes of data, and old documents might stay in the old shape for years. So flexibility moves the migration work into the code, rather than eliminating it.

For scaling, the classic approach for relational systems is vertical scaling, a bigger server, plus read replicas to spread the read load. Sharding is possible, but it usually takes more effort, especially when queries use joins across shards. MongoDB has sharding built in, and a document that contains everything it needs is easy to place on one shard, which makes horizontal scaling more natural.

We want to be careful here. Most course projects, and most small and medium applications, never reach the size where scaling is the main factor. A single PostgreSQL server can handle a great deal of traffic. So scaling should be a reason to choose NoSQL only when you have a concrete need, not as a default assumption.

## Slide 18 - Which one should we choose?

So how do we decide? The table summarizes the criteria, and the lean column shows which model is the natural fit for each one. No criterion is absolute.

If your data is naturally tabular with many relationships between entities, for example orders, customers and products, a relational database is the natural fit. If your data is hierarchical and read as a whole, such as a product catalogue with different attributes for each product, or notes with tags, a document database fits well. If integrity is critical, for example in financial or inventory data, the strict schema and the transactions of SQL are valuable. If you need flexible reporting with ad hoc queries across entities, SQL again. If the structure changes often and the records are independent, documents are attractive. And if you expect a very large write volume that must be spread across many machines, built-in sharding is a strong argument for a document store.

For the task API that we use as our example, the decision is quite clear. We have two entities with a clear relationship, a small amount of data, and a need to filter and report. The relational model is the safe default. But notice what we did in the architecture: because of the repository interface, the decision is not final. This leads us to the last technical part, where the two halves are brought together.

One more remark about the choice. It is often not either or. Many systems use both: a relational database for the core transactional data, and a document or search store for a specific feature. This is sometimes called polyglot persistence, and it works best when each store has a clear responsibility.

## Slide 19 - One API, swappable persistence

Now let us bring the two halves together. In the architecture slide, we said that the repository is an interface. This is where it pays off. The service depends on the interface TaskRepository, with methods like findAll, findById, save and delete. It does not know whether the data comes from PostgreSQL or from MongoDB.

Below the interface there can be two adapters. The JdbcTaskRepository executes SQL with prepared statements through a connection pool, and maps rows to task objects. The MongoTaskRepository uses the MongoDB driver, builds filters and maps documents to task objects. At startup, the main method chooses which one to create, for example based on an environment variable, and passes it to the service. The routes, the validation, the error handling and the JSON format do not change at all. For the client it is the same API.

This gives us three benefits. We can test the service with a third implementation, an in-memory fake. We can compare the two databases honestly, using the same contract and the same requests. And we can change our minds later without rewriting the web layer.

There are limits to this abstraction, and it is better to be honest about them. The interface is the lowest common denominator. For example, we used a string as the identifier, because MongoDB ids are not auto-incremented numbers. Features that are specific to one database, such as a complex SQL report or a MongoDB aggregation, are hard to hide behind a generic interface, and sometimes the right decision is to add a specific method for them. So the abstraction is useful, but it is not magic, and it does not remove the differences we discussed. It only keeps them in one place.

## Slide 20 - Common mistakes

Let us review the most common mistakes, since the assignment asks us to explain them. We split them into two groups.

On the Javalin side, the first mistake is putting everything into the route lambdas. The result is code that cannot be tested and that mixes HTTP, business rules and SQL. Use layers. Second, trusting the input: skipping validation, or returning internal entities directly to the client. Validate at the edge and use DTOs. Third, inconsistent error handling, where some endpoints return a raw exception page and others a JSON message. Use central exception and error mapping. Fourth, creating a new database connection for every request without a pool, which is slow and exhausts the database. Use a connection pool. Fifth, hard-coding secrets such as database passwords in the code or committing them to the repository. And sixth, using an old tutorial. Javalin 7 changed how routes are registered, so check the version.

On the database side, the first mistake is choosing NoSQL only because it sounds modern, for a problem that is clearly relational. The reverse is also a mistake: forcing deeply nested, variable data into rigid tables. Second, in SQL, building queries by concatenating strings, which leads to SQL injection. Always use prepared statements. Third, forgetting indexes, for example on a foreign key or on a field that you filter by. Fourth, in document databases, embedding an array that grows without limit, or duplicating data without a plan for updating it. Fifth, assuming that a flexible schema means no schema, and skipping validation. And last, ignoring transactions and failure cases in code that updates more than one thing.

## Slide 21 - Summary

Let us summarize the main points of this presentation.

First, Javalin is a lightweight way to build a REST API in Java. In version 7.3.0 it requires Java 17 and runs on Jetty 12, and the server is described in one configuration block. Routes are simple handlers that work with a Context object. The framework gives you the lifecycle, JSON through Jackson and validation, and leaves the architecture to you.

Second, a good structure is a layered one: controller, service and repository, with the dependencies passed in by hand. This is easy to understand and easy to test, and it shows what bigger frameworks automate.

Third, SQL and NoSQL are two ways to model data, each with strengths. Relational databases offer a strict schema, relationships, joins and strong transactions. Document databases offer flexible structure, embedded data that matches the objects in the application, and straightforward horizontal scaling. The model should follow the data and the access patterns, not fashion.

Fourth, when you hide persistence behind an interface, the choice becomes reversible. You can implement the same contract with both databases, test it, and compare them. For our task API, we would start with the relational model.

If you want to try it yourself, a good exercise is to build the four endpoints from the contract, first with an in-memory repository, then with PostgreSQL, and then with MongoDB, keeping the same tests green. That is the best way to feel the differences. All materials, including the slides, notes and the diagrams, are in the repository linked in the README.

## Slide 22 - References and questions

This is the last slide. The sources we used are the official documentation. For Javalin, the documentation page at javalin.io slash documentation and the release announcement of Javalin 7. For the data side, the PostgreSQL documentation and the MongoDB manual, including the page about transactions, which we used for the statements about atomicity and multi-document transactions. The exact links are on the slide and in the README of our repository, so you can check each claim yourself, and that is something we encourage. Technical claims should always be verified against the primary source, and versions change.

Thank you very much for watching. This presentation was prepared by Pavlo Budko, student ID 72591, and Leonid Bohdanov, student ID 73179. If you have any questions, please contact us or open an issue in the repository. Thank you.

