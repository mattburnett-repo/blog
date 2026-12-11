# From One Prompt to a Pipeline: What My Job Search Repo Taught Me About Project Growth

It started with one question to ChatGPT: *can you give me a list of employers worth contacting?*

I was job hunting as a senior full-stack developer in Washington, DC. Like many people, I tried handing part of the work to an LLM. The first version of this project was one prompt saved as a rich-text file. It asked for DC-area employers that were hiring web developers, or that accepted resumes "for general consideration." It wanted the results as tab-separated rows I could paste straight into a spreadsheet:

```
Company Name <TAB><TAB> ChatGPT <TAB> URL
```

It had a reference-organization step ("give me a URL, find more like this"), a few screening rules, and a restart option. That was the whole thing. It was an experiment, and it filled one gap: finding employers without doing hours of manual searching.

## It grew as the uses showed up

Within a day I'd committed a cover letter prompt next to the search prompt. Within a week I'd added a nationwide version of the search, LaTeX formatting for letters, and moved everything from ChatGPT into Cursor as slash commands working on local files.

From there the pattern repeated. I'd use the tool, notice something it could also do, and add it:

- **Better vetting.** Bare company domains weren't useful, so results had to link to real careers pages. Then they had to link to specific job postings.
- **Memory.** An exclusion list so the same employers and postings never came back twice.
- **Job boards.** Separate searches scoped to curated lists of civic tech, general, and cooperative/progressive boards.
- **Screening.** A job description evaluation prompt that sorts each posting into PASS, MAYBE, APPLY, or REJECT.
- **Tailoring.** A resume rewording command that adjusts a canonical LaTeX resume to fit a specific job description.
- **Orchestration.** Cursor skills that chain steps together, such as one job description producing a reworded resume, then a cover letter behind an approval gate, then the finished LaTeX.

Each addition made sense when I made it, and each one solved a real problem I'd run into.

## The spin-off: [Aptitude Search](https://aptitude-search.vercel.app/)

A few weeks into the process, I added an "aptitude-broad" search. Instead of matching my resume to a job title, it analyzed the resume for underlying aptitude and searched broadly for roles that fit. I didn't expect it to point me toward anything new, but it did.

That idea was strong enough to become its own product. **[Aptitude Search](https://aptitude-search.vercel.app/)** is an AI-powered career discovery platform. It analyzes resumes, generates aptitude profiles, and finds high-fit job opportunities. It runs a multi-stage LLM pipeline built on Python, React, TypeScript, PostgreSQL, and semantic embeddings. It uses schema-driven prompt workflows that produce structured JSON, and it matches candidates against O\*NET occupational data with vector search.

So a prompt experiment for my own job hunt led to a full-stack application I designed, built, and deployed. [Aptitude Search](https://aptitude-search.vercel.app/) now appears on my resume as a project, and the prompt repo it came from is the tool I use to send that resume out.

## Then it got heavy

Nine months in, the repo looks very different from that first RTF file:

- **Nine search types**, plus an `all` mode that runs every one of them: DC employers, US employers, civic boards, general boards, co-op boards, two generations of aptitude search, nontraditional part-time work in the DC metro, and in-house web teams at organizations whose main business isn't software.
- **A shared Scout→Vet→Format engine** behind all of them, with a 250-line skill file and a separate reference file that only loads for some types.
- **Wrapper commands, a resume rule, a workspace permissions file** so agent tool calls stop pausing for approval, four archived rewrite drafts, and a growing set of board lists and exclusion files.

Recently it has come close to being unmanageable. Nothing is broken, but changing something has become expensive. Tweaking one search type means checking how the change reaches the shared engine. Several rules exist mostly to stop the model from skipping steps that other rules depend on. Some decisions, such as result quotas, geographic scope, and which files load when, were made one at a time and never looked at together.

## Gap filling vs. detail work

I think this is a normal arc, and it's worth naming.

The first phase was **foundational gap filling**. I had a concrete need, found the smallest thing that worked, and kept going. That phase was the right approach, and it's why the project exists and why [Aptitude Search](https://aptitude-search.vercel.app/) exists.

The second phase was **accretion**. Features arrived because they were useful, not because they fit a design. Every one was justified, but together they added complexity that nobody designed on purpose.

The phase I'm in now is **detail work**. It means stepping back and revisiting what accumulated:

- Which search types are actually different, and which are variations that could share more?
- Which rules are core, and which are patches for model behavior that might not be needed anymore?
- Where should configuration live, and where should behavior live?
- What can be deleted?

None of this is as exciting as adding the next search type. But it's what keeps a useful tool from turning into a tool I'm afraid to touch.

## Takeaway

Starting small worked. One prompt that answered one question made everything after it possible, including a separate product. What I'd do differently is notice sooner that "one more feature" had turned into "time to rework the foundation." That's the threshold I've just reached, and the next chapter of this project is cleaning it up.
