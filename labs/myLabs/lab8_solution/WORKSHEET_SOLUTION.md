
# Lab 8 – Agentic RAG with CrewAI

## 1. Run the app and verify a citation

### Question

How is the course grade calculated?

### Citation verification

- Claim: Pending execution.
- Syllabus page:
- Supporting line:
- Is the citation correct?

### When is the vector database built, and what is
### computed again when a new question arrives?

The vector database is built once when the application
starts. When the vector search tool is called for a new
question, a new query vector is computed and compared
with the existing document vectors.


## 2. Follow the task flow

### Which agent runs plan_search, and what does it pass
### to the three retrieval tasks?

The coordinator runs the plan_search task and produces
three focused search briefs, one for each researcher:
vector_researcher, file_researcher, and web_researcher.

### Which setting lets the retrieval tasks run
### at the same time?

The async_execution: true setting allows the three
retrieval tasks to run concurrently.

### Which field tells answer_question to use the results
### from all three retrieval tasks?

The context field:

context: [search_vector, search_file, search_web]

This field tells the final task to wait for and use
the results of all three retrieval tasks.

### Matching each researcher to its tool

| Agent | Tool |
|---|---|
| vector_researcher | vector_search |
| file_researcher | file_search |
| web_researcher | web_search |


## 3. Compare concurrent and sequential retrieval

### Question used in both runs

How is the course grade calculated, what must I submit
for the Agentic RAG assignment, and what is
retrieval-augmented generation?
Cite a source for each part of your answer.

### Execution settings

| Task | Parallel retrieval | Sequential retrieval |
|---|---|---|
| search_vector | true | false |
| search_file | true | false |
| search_web | true | false |

Both runs use Process.sequential in crew.py.
Only the async_execution settings of the three
retrieval tasks are changed.

### Comparison table

| What did you observe? | Parallel retrieval | Sequential retrieval |
|---|---|---|
| Source for the course grade | | |
| Source for the submission requirements | | |
| Source for the RAG explanation | | |

### Explain what changed in the task schedule and
### what the final task still waits for.

In parallel retrieval, the three retrieval tasks
can run concurrently because async_execution is true.

In sequential retrieval, the three retrieval tasks
run one after another because async_execution is false.

In both cases, the final task waits for the results
of all three retrieval tasks before generating
the final answer.

### Did both answers cite evidence for the same facts?

Pending execution.


## 4. Submit your findings

### Parallel retrieval transcript

Pending execution.

### Sequential retrieval transcript

Pending execution.

### Local source verification

- Claim:
- Source:
- Page or section:
- Explanation:

### Web source verification

- Claim:
- Source URL:
- Explanation:

### Restore the original configuration

- [ ] Restore async_execution: true for search_vector.
- [ ] Restore async_execution: true for search_file.
- [ ] Restore async_execution: true for search_web.


## 5. Rephrase the question about grading

### Original question

How is the course grade calculated?

### Rephrased question

What are the components of the final course grade,
and what is the weight of each component?

### Citation comparison

| Question | Syllabus page | Citation supports the answer |
|---|---|---|
| Original question | | |
| Rephrased question | | |

### How might wording affect retrieval?

Different wording may produce different search terms
and query vectors, which can affect the passages
retrieved from the vector database.
