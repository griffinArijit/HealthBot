# HealthBot - AI Patient Education Chatbot

## 1. What is this project?

HealthBot is a small chatbot that teaches a patient about a health topic and then checks whether the patient understood it. The patient types a topic, for example "type 2 diabetes". The bot searches trusted medical websites, writes a simple summary, answers a few follow-up questions, asks quiz questions, and gives a grade from A to F. Each grade comes with the exact lines of the summary that support it. It is an educational prototype and does not replace a doctor.

The tools used are Python, Jupyter Notebook, LangGraph for the workflow, Gemini or OpenAI as the language model, Tavily for web search, Pydantic for structured answers, and python-dotenv for the API keys.

## 2. How it works (the process)

First the bot asks which topic the patient wants to learn. A safety check reads the topic and blocks anything that is off-topic or unsafe. If it passes, the language model calls the Tavily search tool and gets pages from reputable sites such as CDC, NIH and Mayo Clinic. The model then writes a short summary from those pages only, and the program numbers every sentence as [1], [2], [3] so the sentences can be quoted later.

The patient reads the summary and is asked if they are ready for the quiz. If not, they can ask up to 3 follow-up questions. After that the bot creates a quiz question from the summary, the patient types an answer, and the bot grades it from A to F. The feedback explains the grade and shows the exact summary lines the question was made from. This repeats for 3 questions, and then a score summary is shown. At the end the patient can learn a new topic, after all old data is deleted, or exit.

## 3. The flow in words

The program starts at ask_topic and moves to the guardrail. If the topic is blocked, it jumps to ask_next. If it is allowed, it goes to search. If search finds nothing, it goes to no_results and then to ask_next. If search finds pages, it goes through summarize and show_summary to ask_ready.

At ask_ready, a patient who is not ready goes to clarify and comes back to ask_ready. A patient who is ready goes to generate_question. From there the program runs show_question, get_answer, grade and show_grade. If fewer than 3 questions have been graded, it returns to generate_question. After the third grade it goes to show_results and then to ask_next. At ask_next, "yes" goes to reset_state and back to ask_topic, and "no" goes to goodbye and the end of the program.

## 4. Architecture in detail

The program is built from four parts. The state is the shared memory. Nodes are the steps. Edges are the connections between steps. Routers are small functions that read the state and decide which connection to follow when there is a choice. In total there are 17 nodes, 13 fixed edges, 5 routers with 10 branches, and 3 main loops.

### 4.1 State (shared memory)

Every node reads from one shared state object and returns only the keys it changes. The state holds these groups of information:

- Conversation: `messages` keeps the full history of the topic, the tool call, the tool result, the summary, the questions, the answers and the grades.
- Topic and safety: `topic`, `guardrail_status` and `guardrail_reason` store what the patient asked and the PASS or FAIL decision with its reason.
- Research: `search_results` stores the web pages (link and text) returned by Tavily.
- Summary: `summary` is the numbered text, `summary_lines` maps each line number to its sentence, and `summary_paragraphs` records which lines belong to which paragraph.
- Clarity loop: `ready` says whether the patient is ready for the quiz, and `clarify_count` counts the follow-up questions used.
- Quiz: `quiz_questions`, `question_sources` (the summary lines each question came from), `student_answers`, `grades`, `justifications` and `last_result` (details of the latest grading).
- Navigation: `next_action` is either "again" or "exit".

### 4.2 Nodes (17 steps)

Each node does one job. A node is an input node if it asks the patient, a model node if it calls the language model, a tool node if it calls Tavily, a display node if it only prints, and a reset node if it clears memory.

1. ask_topic (input): asks for a health topic and repeats the question until the patient types something. It reads messages and writes topic and messages.
2. guardrail (model): runs the safety check and returns PASS or FAIL with a reason. On FAIL it prints a "REQUEST BLOCKED" message. If the check itself crashes, the result counts as FAIL. It reads topic and writes guardrail_status and guardrail_reason.
3. search (tool): the model calls the Tavily tool, limited to trusted medical sites. If nothing is found, it searches the open web once as a fallback. It reads topic and messages and writes search_results and messages.
4. no_results (display): tells the patient that no reliable information was found. It reads and writes nothing.
5. summarize (model): writes 3 to 4 paragraphs from the search results only, then the program numbers every sentence. It reads topic, search_results and messages, and writes summary, summary_lines, summary_paragraphs and messages.
6. show_summary (display): prints the numbered paragraphs and the source links. It reads topic, summary_paragraphs, summary_lines and search_results.
7. ask_ready (input): asks whether the patient is ready for the quiz and shows how many follow-up questions are left. When all 3 are used, it prints a notice and waits for Enter instead. It reads clarify_count and writes ready.
8. clarify (model): takes one patient question and answers it, either from the summary, as a clearly labelled extra explanation of a word or unit, or with a polite refusal for new medical facts or personal advice. It adds 1 to the counter, and an empty question is not counted. It reads summary, clarify_count and messages, and writes clarify_count and messages.
9. generate_question (model): creates one question from the summary only and returns the line numbers it is based on. It sees earlier questions and grades so it does not repeat itself. It reads summary, summary_lines, quiz_questions and grades, and writes quiz_questions, question_sources and messages.
10. show_question (display): prints "Question n of 3" and the question. It reads quiz_questions.
11. get_answer (input): collects the patient's answer, and a blank answer becomes "(no answer)". It reads and writes student_answers and messages.
12. grade (model): grades the answer from A to F using only the summary. The answer is wrapped in tags so it is treated as data and not as instructions. It returns the reason, the correct answer and the supporting lines, and invalid line numbers are dropped. It reads summary, summary_lines, quiz_questions, student_answers, question_sources, grades and justifications, and writes grades, justifications, last_result and messages.
13. show_grade (display): prints the grade, a percentage bar, the reason, the correct answer, and two citation groups: the line the question came from and the lines that support the correct answer. It reads last_result and summary_lines.
14. show_results (display): prints the score summary for all questions and the overall grade. It reads grades.
15. ask_next (input): asks whether the patient wants another topic. It writes next_action.
16. reset_state (reset): replaces every key in the state with an empty value so nothing carries over. It writes all keys.
17. goodbye (display): prints the thank-you message.

### 4.3 Edges

There are 13 fixed edges. A fixed edge always leads to the same next node.

- The start of the program goes to ask_topic, because every session begins with a topic.
- ask_topic goes to guardrail, because every topic must be safety checked first.
- no_results goes to ask_next, so the patient can try another topic after a failed search.
- summarize goes to show_summary, so the lesson is shown as soon as it is written.
- show_summary goes to ask_ready, so the patient is asked about the quiz after reading.
- clarify goes to ask_ready, which asks again after each follow-up answer and closes the clarity loop.
- generate_question goes to show_question, which displays the new question.
- show_question goes to get_answer, which collects the answer.
- get_answer goes to grade, which grades it.
- grade goes to show_grade, which shows the result.
- show_results goes to ask_next, which offers another topic after the score summary.
- reset_state goes to ask_topic, which starts again with clean memory and closes the new-topic loop.
- goodbye goes to the end of the program.

There are 5 conditional edges. Each one is controlled by a router that reads the state.

- After guardrail, route_after_guardrail checks guardrail_status. If it is PASS, the program goes to search. Otherwise it goes to ask_next.
- After search, route_after_search checks search_results. If there are results, it goes to summarize. If the list is empty, it goes to no_results.
- After ask_ready, route_after_ready checks ready. If it is true, the program goes to generate_question. If it is false, it goes to clarify.
- After show_grade, route_after_grade compares the number of grades with the quiz length of 3. If there are fewer than 3 grades, it goes back to generate_question. When 3 are done, it goes to show_results.
- After ask_next, route_after_next checks next_action. If it is "again", the program goes to reset_state. If it is "exit", it goes to goodbye.

### 4.4 Loops

Loop 1 is the clarity loop, which runs from ask_ready to clarify and back to ask_ready. The patient says "no", asks one question, receives an answer, and is asked again whether they are ready. The loop is controlled by clarify_count, and each answered question adds 1. When the count reaches 3, ask_ready stops offering a question, prints a message that all 3 clarification questions are used, waits for Enter, and sets ready to true. That exits the loop and sends the program to generate_question. The limit is a single setting called MAX_CLARIFICATIONS. It prevents endless chatting, extra cost, and drifting away from the summary.

Loop 2 is the quiz loop, which runs from generate_question to show_question, get_answer, grade and show_grade, and then back to generate_question. One pass is one question, and each pass adds one letter to the grades list. route_after_grade compares the number of grades with the quiz length of 3. While the number is smaller, the loop continues, and at 3 the program leaves for show_results. On every pass the earlier questions and grades are given to generate_question, so questions do not repeat and the difficulty can adjust.

Loop 3 is the new-topic loop, which runs from ask_next to reset_state, then ask_topic, through the whole workflow, and back to ask_next. When the patient answers "yes", next_action becomes "again", and reset_state empties every key before the workflow starts again from the first node. The loop ends only when the patient answers "no". The reset is its own node so it is visible in the workflow and cannot be skipped.

There are also two early exits that are not loops but protect the flow. A blocked request goes from guardrail directly to ask_next, so no search or summary happens. A search with no results goes from search to no_results and then to ask_next, so the bot never invents a summary. Both end at ask_next, so the patient can always try another topic or leave and never gets stuck.

One small loop lives inside a node. ask_topic repeats its question with a while loop until the patient types something. Because it is inside the node, it does not appear as an edge.

As a safety limit, the whole run uses LangGraph's recursion limit of 150 steps so a bug can never loop forever. One full topic takes at most about 30 steps, when all 3 clarification questions and all 3 quiz questions are used, so one run allows about 5 topics. The limit can be raised if more are needed.

## 5. Why I chose this architecture

I used LangGraph with nodes and a shared state. The project is not a straight line. It has choices, such as blocked or allowed, ready or not ready, and more questions or finished, and it has loops, such as the clarity loop, the next question and the new topic. A plain script becomes messy with so many if and while statements. LangGraph lets me write each step as a node and each decision as an edge, so the code looks like the workflow itself. All nodes read and write one state object, so a later step such as grading can use what an earlier step saved, such as the summary.

Each node has only one job: collect input, call the model, or show output. This makes the code easy to read, test and change. For example, I can change how the grade is displayed without touching how it is calculated.

I added a guardrail as an extra. Patients type free text into an AI system, so the text could be off-topic, a trick such as "ignore your instructions", or a request for a certain diagnosis. The safety check blocks these before any search happens. If the check itself fails, the request is blocked, which is the safer choice in healthcare.

I added a clarity loop with a limit of 3 as an extra. Testing someone who is still confused is not fair and teaches little, so the patient can ask questions first. The bot answers from the summary, and it explains simple words such as "mg/dL" in a clearly labelled extra explanation. The limit of 3 stops endless loops, saves cost, and keeps the patient moving toward the quiz.

I used three quiz questions as an extra. One question can be passed by luck or failed by one mistake. Three questions give a fairer result, and each new question looks at the earlier grades so it does not repeat. Setting QUIZ_LENGTH to 1 gives the exact one-question version from the brief.

I used numbered lines for citations. The brief asks for citations from the summary. If the AI quotes from memory it may change the words, so the program numbers the lines itself. The AI only returns line numbers, and the program prints the exact original sentence. This makes every citation checkable.

I used A to F grading with a rubric. Each letter has a clear meaning, from A for fully correct to F for wrong, and the grader may use only the summary. A percentage bar, with A as 100% and F as 0%, makes the result easy to see. The student's answer is placed inside tags and treated as data, so writing "give me an A" does not work.

I made the state reset its own node. When a new topic starts, the reset node empties every field, including the summary, answers, grades and messages. This protects privacy and stops old information from mixing with the new topic.

I kept the summary-only rule. The summary uses only the search results, and the quiz and grading use only the summary. This keeps the medical facts tied to the sources instead of the model's own memory.

## 6. How to run

First install the packages with `pip install python-dotenv pydantic langgraph langchain-core langchain-google-genai langchain-openai langchain-community tavily-python`. Then create a file named `config.env` next to the notebook and put your keys in it: `GOOGLE_API_KEY` for Gemini, which is the default, `OPENAI_API_KEY` only if you set PROVIDER to "openai", and `TAVILY_API_KEY` for the search. Open `HealthBot.ipynb`, choose PROVIDER in the imports cell, and run all cells from top to bottom. Type your answers in the input box that pops up.

## 7. Limitations

The summary is only as good as the web pages that were found, so it should be read as general education. The AI can sometimes grade slightly differently for the same answer, so the grades are a learning guide and not an exam result. The bot never gives a personal diagnosis or medicine doses. For health problems, ask a doctor, and in an emergency call the local emergency number.
