# Working With CWISE: Ask Better, Think Deeper, Verify What You Use

*Estimated time: 20–25 minutes. No prior AI or R/RStudio experience needed — this lesson meets you wherever you're starting from.*

Before you complete the [CWISE Orientation & Responsible Use Check](../assessments/cwise-orientation-check.md), work through this lesson once, start to finish. It's meant to be done, not just read — most sections ask you to try something before moving on.

## KNOW

### A. Meet CWISE

CWISE — Child Welfare Inquiry, Scholarship & Evidence — is your instructor-approved AI-powered tutor and coach for this course. It's available to you starting today, and you can use it on every assignment and every learning activity this semester, not just a few of them.

**What CWISE can support:**
- Understanding instructions
- Clarifying child-welfare concepts
- Developing questions
- Brainstorming
- Critical thinking
- Research and data-science concepts
- R/RStudio support
- Code explanation and debugging
- Prompt development
- Verification
- Interpretation
- Draft and reasoning feedback
- Study and practice

**What CWISE is not:**
- CWISE use is not mastery. Getting a good answer from CWISE isn't the same as understanding it yourself.
- CWISE use is not scholarly evidence. An AI answer is not a citation.
- CWISE use is not your judgment. You still decide what's right, what's missing, and what to do next.

**The principle that runs through this whole course:**

AI can coach → student investigates → evidence supports → student verifies → student cites → student explains → **student remains responsible.**

### F. AI Can Sound Right and Still Be Wrong

CWISE — like any AI tool — can be confident and articulate while still being wrong. A few ways this happens, in plain language:

- **Uncertainty presented as certainty.** It may not flag when it's guessing.
- **Incompleteness.** It may leave out an important perspective or exception without telling you.
- **Fabricated citations ("hallucination").** It can generate a source that sounds real — a correct-looking author, title, journal — that doesn't actually exist, or doesn't say what it's credited with saying.
- **Overconfidence.** A smooth, well-organized answer can *feel* more trustworthy than it actually is.
- **Context loss.** In a long conversation, it can lose track of something you told it earlier.
- **Domain mismatch.** It may answer a child-welfare question using logic that fits a different field better.

None of this means don't use it. It means: **treat every substantive claim as something to verify, not something to trust by default.**

> **Pause and do:** Before you continue, name one of the six patterns above in your own words, as if you were explaining it to a classmate.

## CONNECT

### B. AI Coach vs. Answer Machine

CWISE works best as a coach, not an answer machine. Read each short scenario and classify it as **appropriate coaching**, **inappropriate delegation**, or **unsafe data sharing**:

1. *"I don't understand what 'reasonable cause' means for mandated reporting — can you explain it and give me a made-up example to check my understanding?"*
2. *"Write my entire reflection paper for the Ethical and Responsible Use of AI assignment so I can submit it."*
3. *"Here's the class roster with names and grades — can you help me find patterns in who's struggling?"*
4. *"My R import isn't working, here's the error message — what are three things I should check first?"*
5. *"I'm not sure why my script threw an error. I've pasted the AFCARS restricted-use file contents below — can you fix it?"*

*(Answers: 1 = appropriate coaching. 2 = inappropriate delegation. 3 = unsafe data sharing. 4 = appropriate coaching. 5 = unsafe data sharing — restricted-use record content should never be pasted into CWISE, regardless of the reason.)*

> **Pause and do:** Write one more example of your own for each of the three categories.

## PRACTICE

### C. The Bad Prompt Challenge

Here's a weak prompt:

> *"Tell me about child abuse."*

**What's missing?** Think about it before reading on.

...

It doesn't say what course this is for, what the student already knows, what specifically they need help with, or what they'll do with the answer. CWISE has to guess — and when it guesses, it's more likely to give you something too broad, too generic, or aimed at the wrong audience.

### D. Build a Better Prompt

Use this scaffold whenever you want real coaching instead of a generic answer:

| Element | What it means |
|---|---|
| **Context** | What course, module, or task is this for? |
| **Goal** | What are you actually trying to accomplish? |
| **What I Know** | What have you already figured out or tried? |
| **Help I Want** | What specific kind of help do you need — an explanation, a critique, a debugging check? |
| **Constraints** | Any limits — length, reading level, format, what to avoid? |
| **Evidence** | What should it ground its answer in — course material, a specific framework, real data? |
| **Verify** | What do you plan to check afterward? |

**A stronger version of the weak prompt above, for a CUSW 415 context:**

> *"I'm in a BSW-level child welfare course (Module 01). We just covered mandated reporting. I understand the basic definition but I'm fuzzy on the 'reasonable cause' standard specifically. Can you explain reasonable cause in plain language, then give me one hypothetical (not real) scenario and ask me to decide if it meets the standard? Keep it to a short paragraph plus one scenario — I'll check my answer against the course reading afterward."*

Notice everything that prompt now tells CWISE: the course level, the specific gap, the format, and that the student plans to verify.

> **Pause and do:** Try this yourself. Open CWISE and ask it the *weak* version of a prompt about something from this course. Then rewrite it using the seven-part scaffold and ask again.

### E. Compare the Responses

Now that you've tried both prompts, compare the two responses CWISE gave you:

- What changed between the two answers?
- What became more useful in the improved version?
- What was still weak, even in the improved answer?
- What did CWISE seem to *assume* about you or your task, in each version?

There's no single right answer here — the point is noticing the difference a well-built prompt makes, and noticing that even a good prompt doesn't guarantee a perfect answer.

### I. The Privacy Challenge

Some things must never go into CWISE — or any AI tool. Sort each example into **safe to share**, **not safe to share**, or **ask your instructor first**:

1. A synthetic/practice dataset provided for this course
2. A real AFCARS or NCANDS restricted-use record or extract
3. Your own reasoning about a hypothetical case scenario from a reading
4. Your Canvas password or login credentials
5. A specific classmate's grade or personal information
6. A general question about how the NASW Code of Ethics addresses confidentiality
7. An unusual assignment situation you're not sure how to describe without naming a real person

*(Answers: 1 = safe. 2 = not safe, never. 3 = safe. 4 = not safe, never. 5 = not safe, never. 6 = safe. 7 = ask your instructor first.)*

**The rule to remember:** never upload restricted-use records, other restricted child-welfare records, record-level redistribution-prohibited content, confidential client information, student-identifiable information, grades, passwords, credentials, authentication tokens, or other protected/restricted course information. Use only student-safe datasets, synthetic datasets, approved examples, and nonrestricted course materials.

### J. R / Data Verification

When CWISE helps you with R or a data task, run every result through these four questions before you trust it:

1. **What am I asking R/software to do?**
2. **What does the variable/data represent?**
3. **How do I know the code/procedure did what I intended?**
4. **What can I responsibly say/do with the result?**

**The core rule:** never assume code did what you intended just because it ran without an error. A script can run cleanly and still produce the wrong answer.

*Small example:* if you ask CWISE to help you filter a dataset to "cases from the last year" and it runs without error, that doesn't confirm it used the right date column, the right definition of "year," or excluded the right rows. Check the output — row count, a few sample values, the actual date range — before you trust it.

## INTERPRET

### G. AI Citation Detective

Pick one substantive claim from something CWISE told you earlier in this lesson (or ask it a new child-welfare question and pick a claim from the answer). Then:

1. Decide what kind of evidence would actually support that claim — a peer-reviewed article? A federal statistic? An official policy document?
2. Search for a credible source — peer-reviewed journal articles, government publications and official statistics, university publications and research centers, university library databases, official technical documentation, or credible professional/research organizations. For child-welfare claims specifically, [canDL](https://www.ndacan.acf.hhs.gov/candl/candl.cfm) (an NDACAN-maintained child-welfare citation library) can be a useful starting point — but it's a discovery tool, not the evidence itself; you still have to open, read, and verify whatever you find there.
3. **Find it. Open it. Read the relevant portion.** Don't stop at the title or the search-result snippet.
4. Decide: does the source actually support the claim, or does it say something different, narrower, or more qualified than CWISE implied? Check that the author, title, date, and publication information are correct, and that any DOI/URL actually resolves to that source.
5. If it holds up, cite the scholarly/authoritative source properly.
6. Separately, disclose/cite your CWISE use (see the APA guidance below) — an AI-tool citation and a scholarly citation are two different things, and neither substitutes for the other.

**Never cite a source just because AI supplied the citation.** AI tools can generate citations that look completely real — correct author names, plausible titles, real-sounding journals — that don't actually exist or don't say what they're credited with saying. The only way to know is to go find it yourself.

## JUSTIFY

### H. Accept / Revise / Reject

For the claim you just verified, decide:

- **Accept** — the source supports it as stated; you can use it as-is.
- **Revise** — the claim is partly right, but needs to be narrowed, qualified, or corrected based on what the source actually says.
- **Reject** — the source doesn't support the claim, or you couldn't find one that does.

Write one or two sentences explaining *why* you landed on that decision. This reasoning — not just the AI's answer — is the part of the work you're responsible for.

## INTEGRATE

### K. Transfer

Now connect this to something real. Write one CWISE coaching prompt — using the seven-part scaffold — connected to an actual CUSW 415 task you're working on or about to start (a reading, an assignment, an R activity, anything).

Then answer, in a sentence or two each:

- **What am I asking for?**
- **What will I verify?**
- **What will remain my own responsibility, no matter what CWISE says?**

---

## A Quick Note on Citing CWISE

CWISE is what this course calls the tool — but the actual published Custom GPT it runs on is still titled **"Using R for Child Welfare Research."** In course conversations and your own writing, "CWISE" is fine. In a formal APA reference, use the tool's real published title:

> King, I. R. (2026). *Using R for Child Welfare Research* [Custom GPT]. OpenAI. https://chatgpt.com/g/g-6756c658ff388191bffe594efd98e161-using-r-for-child-welfare-research

## Questions Worth Asking Every Time

- Does this answer my actual question?
- What assumptions is CWISE making?
- What evidence supports this?
- What might be missing?
- Is the response appropriate for this population/context?
- What should I verify before using it?
- What do I accept? What do I revise? What do I reject? Why?
- **Would this interpretation still make sense given who the people, variables, services, systems, policies, and contexts actually represent?**

## Next Step

Once you've worked through this lesson, complete the [CWISE Orientation & Responsible Use Check](../assessments/cwise-orientation-check.md) — due **Wednesday, August 26, 2026, 11:59 p.m.**

---

*This lesson prepares you for Module 03's Ethical and Responsible Use of AI in Social Work assignment, where you'll apply this same critical-evaluation habit to a graded, in-depth AI ethics analysis.*
