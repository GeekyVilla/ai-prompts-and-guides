# AI prompts and guides, free

Copy-paste prompts and short setup guides for students and working people: resumes, interviews, studying, Excel, email, coding and first AI projects. No sign-up.

Made by [Synaptova](https://synaptova.com/), an online AI engineering course. The same guides on one page: [synaptova.com/free](https://synaptova.com/free/).

## Longer reads

- [AI engineer roadmap](https://synaptova.com/guides/ai-engineer-roadmap-2026/)
- [LLM interview questions](https://synaptova.com/guides/llm-interview-questions/)
- [AI projects for your resume](https://synaptova.com/guides/ai-projects-for-resume/)
- [RAG explained](https://synaptova.com/guides/rag-explained/)
- [AI engineering glossary](https://synaptova.com/glossary/)

---

## Claude Code for ₹0 with Ollama

1. Download and install Ollama from <https://ollama.com>.
2. Get a model on your laptop: `ollama pull qwen3.5`. It is a large model and needs good RAM; with less RAM, try a smaller model.
3. The easy way: type `ollama launch claude` in a terminal and pick the model.
4. Or set it up by hand: set `ANTHROPIC_BASE_URL=http://localhost:11434`, `ANTHROPIC_AUTH_TOKEN=ollama` and `ANTHROPIC_API_KEY=""`, then run `claude --model qwen3.5`.

Official guide: <https://docs.ollama.com/integrations/claude-code>

Note: this is the Claude Code tool running a free open model, not Anthropic's Claude model. That is why it costs ₹0 and has no daily limit.

## Free faceless videos with Gemini Notebook

1. Open <https://notebook.google.com>, sign in with Gmail and choose "New notebook".
2. "Add source", then YouTube, paste the video link and Insert. Only public videos with captions work. Your own notes, PDFs or web pages also work.
3. In the Studio panel choose "Video Overview", pick Short (about 60 seconds) or Explainer, choose your language and press Generate.

The free plan has a usage limit that refreshes every few hours. Do not repost other people's content as your own.

Help: <https://support.google.com/gemininotebook/answer/16454555>

## VoiceStudio: free voice cloning on your laptop

1. Open <https://github.com/debpalash/VoiceStudio/releases/latest>. Windows: install the .exe. Mac (Apple Silicon): `brew install --cask debpalash/tap/voicestudio`. Linux: use the .deb or AppImage.
2. Open the app. The first run downloads a model. About 8 GB RAM is enough; an NVIDIA GPU is faster.
3. In the Clone tab, add a short clean clip of your own voice, type your text and press Generate.

The app is free and open source (AGPL), but its default voice model is for non-commercial use only. Clone only your own voice, or one you have permission to use.

## Government of India's free AI course

1. Open <https://www.futureskillsprime.in/course/yuva-ai-for-all>.
2. "Sign Up for Free" (name, email, mobile, OTP), log in, "Enrol", then "Start learning".
3. About 4.5 hours, self-paced, works on a phone. Finishing it earns a Government of India certificate.

Official details: <https://indiaai.gov.in/article/yuvaai-for-all-course>. This course teaches AI basics only.

## Paperclip: an open-source "AI company" of agents

1. Install Node.js 24.11 or newer from <https://nodejs.org>.
2. In a terminal run `npx paperclipai@latest onboard --yes`. It opens <http://localhost:3100> in your browser.
3. Create a company, "hire" agents (Claude Code, Codex, Cursor, Gemini CLI, OpenCode and others) and give a goal. Big tasks and new hires wait for your approval, and a budget cap stops an agent.

Paperclip is free and open source (MIT), but the agents need your own Claude or Codex plan or API key, so that cost remains.

Code: <https://github.com/paperclipai/paperclip>

## Your own Android app from a phone

1. In your phone's browser, make an account at <https://github.com>, then "New repository", name it `my-notes-app`, Public, tick "Add a README", Create.
2. Open <https://jules.google>, sign in with Google, connect GitHub (give access to this repository only) and choose `my-notes-app`.
3. Paste this prompt:

> Build a simple notes Android app (Kotlin, Jetpack Compose): add, edit and delete notes, saved on the phone. Build the whole project with the Gradle wrapper. Also add `.github/workflows/build-apk.yml` that runs `./gradlew assembleDebug` on every push and uploads `app/build/outputs/apk/debug/*.apk` as an artifact named `app-debug-apk`.

4. Read the plan Jules shows and Approve it. When it finishes, create the pull request and Merge it on GitHub.
5. In your repository open Actions and wait for "Build APK" to turn green. Open the run, download `app-debug-apk` under Artifacts, unzip it and install the APK (your phone will ask to allow unknown apps).

If the build fails, copy the error from the Actions log and give it to Jules with "Fix this build error". Jules' free plan has a daily task limit. This debug APK is for testing; the Play Store needs a signed release build.

## Make ChatGPT a critic, not a yes-man

Works on ChatGPT, Gemini or Claude, free plans included. Replace the part in square brackets.

**Devil's Advocate**

> Devil's Advocate: do not take my side. Give the 5 strongest arguments against this plan, its biggest risks and weaknesses, and the uncomfortable truth I may be ignoring. No praise. End with what I should test first. Plan: [PLAN]

**Autopsy**

> Autopsy: do not answer my question directly. First say what my real goal seems to be, which assumptions I have made and which could be wrong. Then give a better plan for the real problem (Plan A and Plan B). Question: [QUESTION]

For a big money, health or legal decision, ask an expert as well.

## Cartoon snake videos with ChatGPT and Google Flow

1. Paste this master prompt into ChatGPT:

> You are a Hindi kids-comedy cartoon writer. Give me 10 funny Hindi video topics, numbered, about a cute green snake (big eyes, yellow belly, pink shirt). When I send a number, give me one copy-ready Google Flow video prompt for that topic: in English, 8 seconds, 3D cartoon style, one continuous shot, the character's full look identical every time, scene, camera move, one short Hindi line of dialogue, and a NEGATIVE line (no extra characters, no text, no distorted faces). If I type NEXT, give 10 new topics.

2. Send a number and copy the prompt.
3. Open <https://labs.google/fx/tools/flow>, sign in, "New project", paste the prompt, choose Veo 3.1 Lite and Generate.
4. For a longer story, make one clip per scene and join them in any editor.

Free: 50 Flow credits a day, about 10 per Veo 3.1 Lite clip (roughly 5 clips); credits do not carry over. In India free videos carry a visible watermark, and free generation can pause at peak time. Do not make characters of real people, celebrities or brands.

## 7 free GitHub repos to learn AI, in order

1. [ML for Beginners](https://github.com/microsoft/ML-For-Beginners)
2. [Neural Networks: Zero to Hero](https://github.com/karpathy/nn-zero-to-hero)
3. [LLMs from Scratch](https://github.com/rasbt/LLMs-from-scratch)
4. [Generative AI for Beginners](https://github.com/microsoft/generative-ai-for-beginners)
5. [LLM Course](https://github.com/mlabonne/llm-course)
6. [AI Agents for Beginners](https://github.com/microsoft/ai-agents-for-beginners)
7. [Hugging Face Agents Course](https://github.com/huggingface/agents-course)

## Roadmap, interview questions, projects and test

- [The AI engineer roadmap, step by step](https://synaptova.com/guides/ai-engineer-roadmap-2026/)
- [LLM interview questions with answers](https://synaptova.com/guides/llm-interview-questions/)
- [AI projects for your resume, and what each one proves](https://synaptova.com/guides/ai-projects-for-resume/)
- [Free AI Readiness Test](https://synaptova.com/ai-readiness-test/)

## Get 5 copy-paste prompts that match your resume to a job post

For: Anyone applying for a job or internship.

1. **Find the must-haves**

    > Here is a job post: [PASTE]. List the 8 skills and words it cares most about, in order of importance. Quote the line each one comes from.

2. **Check the gaps**

    > Here is my resume: [PASTE]. Compare it with those 8 points. Show which are proven, which are only claimed and which are missing.

3. **Rewrite one bullet**

    > Rewrite this resume line as action + task + result: [LINE]. Do not invent numbers or tools. If a result is missing, ask me for it.

4. **Write the summary**

    > Write a 3-line resume summary for this job using only facts in my resume. No buzzwords.

5. **Test it**

    > Act as a recruiter with 20 seconds. What would you remember from this resume, and what would make you skip it?

Check every line the AI writes. Keep only what you can explain in an interview.

## Get 5 prompts that turn any chatbot into your mock interviewer

For: Students and job switchers.

1. **Set the interviewer**

    > Act as an interviewer for the role of [ROLE] at fresher or [X years] level. Ask one question at a time and wait for my answer.

2. **Get honest scoring**

    > Score my last answer out of 10 for clarity, correctness and examples. Say the weakest part first. No praise.

3. **Hear a better answer**

    > Rewrite my answer to be shorter and clearer, using only what I told you.

4. **Follow-up pressure**

    > Ask me two tough follow-up questions on that answer, the way a real interviewer would.

5. **Get your plan**

    > End the interview. List my 3 weakest areas and one 20-minute exercise for each.

Answer out loud first, then type what you said.

## Get 5 prompts that make AI teach you and then test you

For: Students and working people.

1. **Start at your level**

    > Teach me [TOPIC]. I already know [WHAT]. Ask me 3 questions first to find my level.

2. **One example first**

    > Explain it with one everyday example first, then the rule, in under 150 words.

3. **Make me explain**

    > Now ask me to explain it back. Point out what I got wrong or skipped.

4. **Quiz me**

    > Ask me 5 questions, one at a time, easy to hard. Wait for each answer.

5. **Plan the revision**

    > Give me three 15-minute revision tasks for day 1, day 3 and day 7.

Check important facts in a textbook or official source.

## Get 5 lines to paste into any prompt to cut made-up answers

For: Anyone who uses ChatGPT, Gemini or Claude.

1. **Allow 'I don't know'**

    > If you are not sure, say "I don't know" instead of guessing.

2. **Ask for sources**

    > For each factual claim, name the source. If you cannot, mark it "unverified".

3. **Use only my text**

    > Answer only from the text I paste below. If it is not there, say so.

4. **Quote the line**

    > Quote the exact sentence that supports your answer.

5. **Check yourself**

    > Before you finish, list anything in your answer that could be wrong and why.

These lower the risk, they do not remove it. Open the source yourself.

## Get 5 prompts that write and explain your formulas

For: Office workers and students.

1. **Describe the sheet**

    > My sheet has columns A: [NAME], B: [NAME], C: [NAME], data from row 2. I want [RESULT]. Give the formula and explain it.

2. **Fix an error**

    > This formula [PASTE] gives [ERROR]. Why, and what is the corrected version?

3. **Clean the data**

    > Names have extra spaces and mixed capitals. Give formulas to clean them in a new column.

4. **Make a summary**

    > I want total [VALUE] by [GROUP]. Give step-by-step pivot table instructions.

5. **Test it**

    > What inputs would break this formula? Give a safer version.

Try every formula on a copy of the sheet first. Never paste private data into a public AI tool.

## Get 5 prompts for follow-ups, leave requests and replies

For: Interns and working professionals.

1. **Follow up politely**

    > Write a polite follow-up to [PERSON] about [TOPIC] sent on [DATE]. Under 80 words, one clear ask.

2. **Say no kindly**

    > Write a reply that says no to [REQUEST], gives one honest reason and offers one alternative.

3. **Ask for time off**

    > Write a leave request for [DATES] because [REASON]. Say how my work will be covered.

4. **Calm the tone**

    > Make this email calm and professional without losing the point: [PASTE].

5. **Shorten it**

    > Cut this to 5 lines. Put the ask in the first line: [PASTE].

Read it once before sending. Remove anything that does not sound like you.

## Get the prompt formula and a ready template

For: Anyone who gets vague AI answers.

1. **Role**

    > You are a [ROLE] helping a [AUDIENCE].

2. **Task**

    > Your task is to [ONE TASK].

3. **Context**

    > Context: [WHO, WHY, WHAT I TRIED, LIMITS].

4. **Format**

    > Answer as [TABLE / 5 BULLETS / STEPS], under [N] words.

5. **Check**

    > If anything is missing, ask me up to 3 questions before answering.

Paste all five lines in order, then fill the brackets.

## Get 5 prompts that turn your notes into a quiz

For: Students.

1. **Paste your notes**

    > Use only these notes: [PASTE]. List the 10 ideas I must know.

2. **Make flashcards**

    > Turn them into 15 flashcards, one idea each, short answers.

3. **Make a quiz**

    > Write 10 questions: 4 easy, 4 medium, 2 hard. Do not show answers yet.

4. **Mark my answers**

    > Here are my answers: [PASTE]. Mark them and explain only what I got wrong.

5. **Repeat the weak ones**

    > Make a new quiz on only the ideas I got wrong.

Close your notes while you answer.

## Get 5 prompts that find the bug and teach you why

For: Anyone learning to code.

1. **Give the full picture**

    > Here is my code, the exact error and what I expected: [PASTE]. Language: [NAME].

2. **Ask for the cause**

    > Do not fix it yet. Explain the most likely cause in plain words and how to confirm it.

3. **Smallest fix**

    > Now give the smallest change that fixes it, and show only the changed lines.

4. **Add a test**

    > Write one test that fails before the fix and passes after.

5. **Learn from it**

    > What one habit would have prevented this bug?

Never paste passwords or API keys into a chat.

## Get 5 prompts that build a realistic week

For: Students and working people.

1. **Share real hours**

    > I have [N] free hours a week, on [DAYS AND TIMES]. My goal in 4 weeks: [GOAL].

2. **Plan one week**

    > Make a one-week plan in blocks of 25 to 45 minutes, each with one output.

3. **Cut it in half**

    > Make a minimum version for a busy week: only what matters most.

4. **Review on Sunday**

    > I finished [DONE] and missed [MISSED]. Adjust next week.

5. **Stay accountable**

    > Each time I report, ask what I built, not how long I studied.

Start with the minimum version.

## Get a 5-step plan for your first RAG project

For: Anyone who knows basic Python.

1. **Pick 20 pages**

    > Choose a small set of documents you understand, such as a college handbook.

2. **Split the text**

    > Cut documents into pieces of a few paragraphs, keeping headings and the page number.

3. **Make embeddings**

    > Turn every piece into an embedding and store it in a vector index.

4. **Retrieve, then answer**

    > Find the closest pieces to the question, give only those to the model and ask it to cite them.

5. **Test 20 questions**

    > Write 20 questions with known answers. Count how often the right piece is found and the answer is right.

Fix retrieval first. A good model cannot answer from the wrong page.

## Get short, clear answers to all 5

For: People applying for AI or tech roles.

1. **What is a token?**

    > A token is a piece of text the model reads and writes, often part of a word. Limits and prices are counted in tokens.

2. **What is an embedding?**

    > A list of numbers that represents meaning, so that similar texts sit close together.

3. **RAG or fine-tuning?**

    > Use RAG when the model needs facts from your documents. Use fine-tuning to change how it behaves or writes.

4. **Why hallucinations?**

    > The model predicts likely text. Likely is not the same as true, so ground it in sources and test it.

5. **How do you evaluate?**

    > Keep a set of questions with known answers, measure retrieval and answer quality separately, and rerun it after every change.

Add one example from your own project to each answer.

## Get a simple picture and your first agent exercise

For: Anyone curious about AI agents.

1. **A goal**

    > Example: "Find three free Python courses and make a comparison table."

2. **Tools**

    > Search, read a page, write a file. An agent can only use the tools you give it.

3. **A loop**

    > The model picks a step, runs a tool, reads the result and chooses the next step.

4. **Limits**

    > Set a step limit and ask for approval before anything that sends, deletes or pays.

5. **Try it**

    > Do the loop yourself on paper once: goal, step, result, next step. Then automate one step.

Start with read-only tools.

## Get the full step-by-step roadmap, free

For: Beginners.

1. **Python basics**

    > Variables, functions, files, calling a web API.

2. **Call a language model**

    > Send prompts from code, get structured output, handle errors and cost.

3. **Add your documents**

    > Embeddings, retrieval, citations.

4. **Test it**

    > A question set with known answers, measured after each change.

5. **Ship it**

    > A small web app, logs, limits and a README that shows your results.

Full roadmap: https://synaptova.com/guides/ai-engineer-roadmap-2026/

---

Text is free to read and share with a link back.
