# CodeAtlas

CodeAtlas turns a source code repository into an explorable project guide. It builds a structured index of the repository, generates an overview and architecture views, and lets users ask questions about the code with file and line citations.

## Product output

For each indexed repository, CodeAtlas provides:

- **Project overview and tech stack** inferred from source files, manifests, and configuration.
- **File tree and key entry points** to help users find the main modules, apps, commands, and APIs.
- **Dependency map** showing relationships between repository files and modules.
- **Main data and request flows** that explain how important operations move through the code.
- **Indexing notes** listing unsupported languages, skipped files, and parse or indexing failures.
- **Repository Q&A** where users can ask questions and receive answers grounded in the indexed code, with clickable file and line citations.

The report and diagrams are generated views of the repository index. Chat is another way to explore that same index; it should not answer from general model knowledge when repository evidence is missing.

## How it works

1. A user submits a repository URL and, optionally, a branch or commit.
2. An ingestion job fetches the repository, records its commit, and filters out ignored, generated, binary, secret, and oversized files.
3. Language-aware parsers extract files, symbols, and imports. The system creates chunks around functions, classes, documentation sections, and configuration sections, retaining paths and line ranges.
4. The index stores source chunks, metadata, embeddings, summaries, and dependency edges.
5. Analysis jobs generate file summaries, identify likely entry points and flows, and synthesize the repository overview and diagrams from indexed evidence.
6. For a question, retrieval combines semantic search, exact-text search, and relevant dependency neighbors. The answer includes citations to the indexed commit.

## Recommended MVP tech stack

| Area | Recommendation | Purpose |
| --- | --- | --- |
| Backend API | Python, FastAPI, Pydantic | Repository, indexing, report, and chat endpoints |
| Repository access | GitPython for public repositories; GitHub API/auth integration as a later step | Fetch a specific branch or commit and record its SHA |
| Parsing | Tree-sitter with language-specific grammars | Extract symbols, imports, and source ranges across selected languages |
| Background jobs | Start with a durable worker and Redis queue (Celery or RQ) | Run cloning, parsing, embedding, and report generation outside API requests |
| Database and vectors | PostgreSQL with pgvector | Store repositories, files, symbols, chunks, summaries, graph edges, and embeddings |
| Search | PostgreSQL full-text search plus pgvector similarity | Combine exact identifier search with semantic retrieval |
| Embeddings and LLM | Provider interface supporting hosted or local models | Embed code and generate summaries, reports, and grounded answers |
| Frontend | React, TypeScript, and a standard component library | Repository dashboard and chat experience |
| Diagrams | Mermaid for generated flow and dependency diagrams | Render diagrams in the browser with links to source files |
| Local development | Docker Compose | Run API, worker, Redis, and PostgreSQL consistently |

Keep model providers behind small interfaces so models can be changed without rewriting ingestion or retrieval. Begin with a small, explicitly supported language set and show coverage in the UI.

## Core data model

- **Repository:** URL, owner, name, default branch, indexed commit, and status.
- **File:** path, language, size, content hash, parse status, and ignore reason if skipped.
- **Symbol:** name, kind, file, line range, docstring, and parent symbol.
- **Chunk:** source text, file and symbol references, line range, metadata, and embedding.
- **Dependency edge:** source file, target file or module, edge type, and resolution status.
- **Summary/report:** generated text or diagram data, source commit, model/prompt version, and supporting references.
- **Index job:** progress, errors, timestamps, and retry information.

## Implementation plan

### Phase 1: Working vertical slice

- Create the FastAPI service, database schema, local Docker Compose setup, and a basic web app.
- Accept a public repository URL and selected branch/commit.
- Clone into an isolated temporary directory, capture the commit SHA, and apply file size, file count, ignore, and secret-file filters.
- Support a small initial language set (for example Python and TypeScript) plus Markdown and common project manifests.
- Store file records and basic chunks; expose ingestion status and skipped-file reasons.

**Milestone:** A user can submit a repository and see its files, detected languages, commit, and indexing status.

### Phase 2: Code structure and search

- Parse functions, classes, imports, and source ranges with Tree-sitter.
- Resolve local imports where possible and store dependency edges, marking unresolved edges explicitly.
- Create symbol-aware chunks, with section or file chunks for documentation, configuration, and code that does not fit cleanly into symbols.
- Generate and store embeddings; add vector and full-text retrieval.
- Add incremental indexing based on commit changes and file content hashes.

**Milestone:** Users can search for code by concept or exact identifier and inspect symbol and dependency metadata.

### Phase 3: Repository report

- Identify likely entry points using manifests, framework conventions, and import structure; show confidence and evidence.
- Generate file summaries, then a project overview and tech stack from those summaries and repository metadata.
- Build dependency and key-flow diagrams from extracted relationships, linking diagram items to source locations.
- Show indexing coverage, unsupported languages, skipped files, and parse failures.

**Milestone:** Each indexed commit has a browsable overview, file tree, entry points, diagrams, and coverage report.

### Phase 4: Grounded repository assistant

- Add a chat endpoint that retrieves semantic matches, exact-text matches, and a limited number of relevant graph neighbors.
- Build answers only from retrieved repository context and require file/line citations.
- Link citations to the correct file and line range in the selected commit.
- Return an explicit “not enough evidence” response when retrieval cannot support an answer.
- Add a small evaluation set of repository questions and measure retrieval and citation accuracy.

**Milestone:** Users can ask questions about the codebase and verify answers directly in source.

### Phase 5: Reliability and deployment

- Add authenticated private-repository access, secure credential handling, and per-user or per-tenant data isolation.
- Add job retries, cancellation, rate limits, repository limits, observability, and retention/deletion controls.
- Harden temporary checkout cleanup and prevent repository content from being treated as instructions to the LLM.
- Deploy API, worker, database, and frontend; add automatic re-indexing for updated commits if needed.

## Quality and design principles

- **Commit-aware:** Every report, embedding, and citation belongs to a specific commit.
- **Evidence-backed:** Overview claims, flow descriptions, and assistant answers should link to supporting files or symbols.
- **Transparent coverage:** Tell users what was parsed, skipped, or unsupported.
- **Safe ingestion:** Repository contents are untrusted input. Filter secrets, constrain resource use, and isolate checkouts and jobs.
- **Incremental by default:** Reprocess only changed files when indexing a new commit.
- **Measured quality:** Evaluate retrieval, citation correctness, and answer support separately from answer fluency.

## Suggested initial scope

Build the first release for public repositories, Python and TypeScript, a single indexed commit at a time, PostgreSQL with pgvector, and a simple dashboard plus chat. Prioritize correct indexing, useful citations, and visible coverage before adding many languages or sophisticated diagrams.
