# Awesome AI Systems & Product Taste

A reading list for engineers who build AI products and have to decide what to ship, how to measure it and what to do when it breaks.

[Start here](#start-here) · [Product judgment and interface design](#product-judgment-and-interface-design) · [Models and inference](#models-and-inference) · [Retrieval and search](#retrieval-and-search) · [Agents and tool design](#agents-and-tool-design) · [Evaluation and debugging](#evaluation-and-debugging) · [Systems and reliability](#systems-and-reliability) · [Software design and engineering practice](#software-design-and-engineering-practice)

## Start here

Three readings, in order, for an engineer taking an AI feature from idea to first release.

1. [Working Backwards PR/FAQ](https://workingbackwards.com/resources/working-backwards-pr-faq/) — Draft the announcement a customer would care about. The FAQ makes you spell out who has the problem and what the product must do for them.
2. [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) — Anthropic diagrams the choice between a single model call, a fixed workflow and an agent that chooses its own next step.
3. [Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/index.html) — Hamel Husain starts with real interactions and human judgments. Follow his process to turn a vague complaint like “the answers got worse” into a repeatable test.

## Product judgment and interface design

How do you tell whether a technically impressive feature is worth keeping?

- [Do Things that Don’t Scale](https://www.paulgraham.com/ds.html) — Paul Graham describes recruiting users by hand and doing parts of the work yourself to learn what a product should automate.
- [Why Figma Wins](https://kwokchain.com/2020/06/19/why-figma-wins/) — Kevin Kwok traces how sharing a design file changed who could participate in design. A case study in how an interface decision can shape adoption.
- [10 Usability Heuristics for User Interface Design](https://www.nngroup.com/articles/ten-usability-heuristics/) — Use Jakob Nielsen’s examples to review a feature’s feedback, error messages and escape routes.
- [Taste for Makers](https://www.paulgraham.com/taste.html) — Paul Graham draws on mathematics, architecture and painting to ask what makes one solution feel better than another.
- [How to Get Startup Ideas](https://www.paulgraham.com/startupideas.html) — Paul Graham describes noticing problems in your own work and finding the small group of people who need a solution now.
- [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/) — Look up a familiar interaction such as offering feedback or asking permission, then compare your design with the conventions users already know.
- [Material Design 3](https://m3.material.io/) — Use the component guidance to work through choices such as when to interrupt someone with a dialog and when a snackbar is enough.

## Models and inference

What happens between a prompt arriving and the first token appearing on screen?

- [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) — Jay Alammar follows a sentence through attention with diagrams that show what each representation contains.
- [Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html) — Andrej Karpathy builds from scalar gradients to a GPT language model in code you can work through alongside the lectures.
- [LoRA](https://arxiv.org/abs/2106.09685) — The original paper shows how freezing a model and training low-rank updates changes the number of parameters you need to tune.
- [PagedAttention](https://arxiv.org/abs/2309.06180) — The vLLM paper explains why the key–value cache becomes a serving bottleneck and how paging lets more requests share GPU memory.
- [The Annotated Transformer](https://nlp.seas.harvard.edu/annotated-transformer/) — Follow a transformer through PyTorch code, tensor shapes and training steps. Open it alongside the illustrated guide when you want to implement the diagrams.
- [Deep Learning Systems](https://dlsyscourse.org/) — The course builds up a neural network framework through assignments on automatic differentiation, operators and hardware acceleration.
- [QLoRA](https://arxiv.org/abs/2305.14314) — The authors fine-tune adapters on a frozen 4-bit model. Read the memory breakdown to see which parts of training still need higher precision.
- [vLLM documentation](https://docs.vllm.ai/en/stable/) — Use the serving and benchmarking guides to measure how request concurrency changes throughput and latency for your model.

## Retrieval and search

When an answer leaves out a crucial fact, first inspect what the model was given.

- [RAG is More Than Just Embedding Search](https://jxnl.co/writing/2023/09/17/rag-is-more-than-embeddings/) — Jason Liu shows how to turn a user’s question into retrieval steps, including extracting filters and breaking a query into parts.
- [Chunking Strategies for LLM Applications](https://www.pinecone.io/learn/chunking-strategies/) — Pinecone walks through ways to split source documents. Use it when the right passage keeps getting cut off at a chunk boundary.
- [Hybrid Search and Reranking](https://qdrant.tech/documentation/tutorials-basics/reranking-hybrid-search/) — Qdrant’s worked example combines dense and sparse retrieval, then reranks candidates before returning results.
- [pgvector](https://github.com/pgvector/pgvector) — The project’s examples let you compare exact and approximate nearest-neighbor search in Postgres and see how filters affect the results.
- [Matching Queries to Items](https://eugeneyan.com/writing/search-query-matching/) — Eugene Yan follows a search query from the words someone types to the vocabulary a catalog uses, drawing on examples from e-commerce.
- [ColBERTv2](https://arxiv.org/abs/2112.01488) — See how a retriever scores individual query and document tokens, then compresses the stored representations to make that approach practical.
- [System Design for Recommendations and Search](https://eugeneyan.com/writing/system-design-for-discovery/) — Eugene Yan separates candidate generation from ranking and shows where each stage spends its latency budget.

## Agents and tool design

Once a model can take actions, the tool interface becomes part of the system you’re designing.

- [How to Build an Agent](https://ampcode.com/notes/how-to-build-an-agent) — Thorsten Ball builds a coding agent one tool at a time. The short implementation makes the loop between model, tool and environment visible.
- [Aider’s repository map](https://aider.chat/docs/repomap.html) — Aider explains how it ranks symbols and fits a map of a codebase into a token budget. A concrete design for choosing what a coding assistant gets to see.
- [How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system) — Anthropic describes delegating searches to parallel agents, deciding how much effort to spend and debugging coordination failures.
- [Designing robust and predictable APIs with idempotency](https://stripe.com/blog/idempotency) — Stripe uses a lost response to explain a subtle failure mode. An agent retrying a state-changing tool faces the same risk of doing the work twice.
- [ReAct](https://arxiv.org/abs/2210.03629) — Worked trajectories show how a model interleaves reasoning with actions and uses an observation to decide what to do next.
- [Writing effective tools for agents](https://www.anthropic.com/research/writing-tools-for-agents) — Anthropic uses tool names, response formats and evaluation tasks to show how seemingly small API choices affect task completion.
- [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) — Work through the choices behind keeping a long-running task coherent, including when to retrieve details, compact history and save notes.
- [SWE-agent](https://arxiv.org/abs/2405.15793) — The paper studies how tools for navigating files, editing code and running tests influence an agent’s ability to resolve real repository issues.
- [LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence) — Follow a run through its checkpoints to see what state survives an interruption and how execution can resume.

## Evaluation and debugging

How do you tell whether a change helped, and where do you look when it didn’t?

- [Inspect AI tutorial](https://inspect.aisi.org.uk/tutorial) — Build an evaluation from a dataset, a solver and a scorer. Each part can change independently when you compare model behavior.
- [τ-bench](https://github.com/sierra-research/tau-bench) — A benchmark for agents that interact with a user and tools under domain policies. Its repeated trials expose the difference between succeeding once and succeeding reliably.
- [What We’ve Learned From a Year of Building with LLMs](https://applied-llms.org/) — Six practitioners connect evaluation to the production decisions around it, from collecting feedback to deciding which failures deserve attention.
- [A debugging manifesto](https://jvns.ca/blog/2022/12/08/a-debugging-manifesto/) — Julia Evans sets out habits for investigating surprising behavior, including reproducing the problem and testing assumptions about how the system works.
- [Promptfoo](https://www.promptfoo.dev/docs/intro/) — Turn example inputs and assertions into a repeatable comparison across prompts or models. The results help you find which individual cases regressed.
- [A statistical approach to model evaluations](https://www.anthropic.com/research/statistical-approach-to-model-evals) — Anthropic explains how to put uncertainty bounds on scores and compare two models using their results on the same questions.
- [G-Eval](https://arxiv.org/abs/2303.16634) — The paper uses a rubric and an LLM judge to score generated text, then checks how well those judgments agree with human ratings.
- [Phoenix](https://github.com/Arize-ai/phoenix) — Inspect a trace across retrieval, model calls and tool use to identify which step introduced a bad answer.
- [SWE-bench](https://www.swebench.com/) — Study how a real GitHub issue becomes a task scored by tests. The benchmark ties model output to an observable change in repository behavior.

## Systems and reliability

What will you measure when the service slows down or fails under load?

- [The USE Method](https://www.brendangregg.com/usemethod.html) — Brendan Gregg checks utilization, saturation and errors for each resource. It gives a slow-service investigation a concrete first pass.
- [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/) — An open textbook organized around virtualization, concurrency and persistence. Read the scheduling or memory chapters when a performance trace stops making sense.
- [Postmortem Culture: Learning from Failure](https://sre.google/sre-book/postmortem-culture/) — Google SRE explains when to write a postmortem and how to turn an incident timeline into changes the team can act on.
- [How Complex Systems Fail](https://how.complexsystems.fail/) — Richard Cook’s short essay explains how several individually manageable faults can combine into an outage and why the last human action attracts too much attention.
- [Flame Graphs](https://www.brendangregg.com/flamegraphs.html) — Brendan Gregg explains how to read stack width in a profile and find the code paths consuming the most CPU time.
- [MIT Distributed Systems](https://pdos.csail.mit.edu/6.824/) — Use the lectures and labs to study replication, consensus and what happens to a service when machines stop responding.
- [Saga pattern](https://microservices.io/patterns/data/saga.html) — Trace a transaction across services and identify the compensating action each completed step needs if a later step fails.
- [Transactional outbox](https://microservices.io/patterns/data/transactional-outbox) — See how writing an event alongside a database update closes the gap where a service commits a change but crashes before publishing it.
- [gVisor documentation](https://gvisor.dev/docs/) — The architecture guide explains which system calls a sandbox intercepts and the compatibility and performance costs of that boundary.

## Software design and engineering practice

How do you explain a design, review its implementation and understand the layers it depends on?

- [Design Docs at Google](https://www.industrialempathy.com/posts/design-docs-at-google/) — Malte Ubl walks through goals, alternatives and tradeoffs in a design doc. Use the outline to explain a technical choice before implementation.
- [Google’s code review guidelines](https://google.github.io/eng-practices/review/) — Separate the author’s job from the reviewer’s and use the review criteria to decide which comments should hold up a change.
- [Software Engineering at Google](https://abseil.io/resources/swe-book) — Read the chapters on testing, ownership and deprecation when a prototype becomes software other people have to maintain.
- [Beej’s Guide to Network Programming](https://beej.us/guide/bgnet/) — Build a socket client and server in C to see what a connection, a partial read and a closed socket look like below the HTTP layer.
- [Crafting Interpreters](https://www.craftinginterpreters.com/contents.html) — Implement one language twice, first with a tree-walk interpreter and then with a bytecode virtual machine, to see how representation changes execution.
