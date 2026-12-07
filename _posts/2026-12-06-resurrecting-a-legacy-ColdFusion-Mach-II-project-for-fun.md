# Reviving a 2008 ColdFusion App: What Legacy Code Still Teaches Us

I recently opened a project that hadn’t been touched in years: a ColdFusion metadata application (META) built as a proof of concept around 2007–2008.

This project was built as a proof-of-concept for an ISO/IEC 11179 (Information technology — Metadata registries (MDR)) compliant software, for the Nuclear Regulatory Commission.

Repo is [here](https://github.com/mattburnett-repo/NRC-META).

And when it finally comes up in a browser? It’s pretty — in a web 1.0 kind of way. Tables, forms, no SPA chrome. Just a late-2000s intranet UI doing its job.

It wasn’t abandoned trash — it was a complete, intentional system. Mach-II for request flow. ColdSpring for dependency wiring. Illudium-generated model layers. SQL Server DDL and seed data still sitting next to the app. Even the old developer working notes were in the tree.

What it *didn’t* have was a usable history. It came from a Subversion working copy whose server is long gone. No dump. No remote. Just a frozen snapshot and a lot of `.svn` folders.

So the first useful move wasn’t “make it run.” It was: **put a clean baseline under Git**, ignore the dead VCS metadata, and treat the checkout as the source of truth going forward.

That framing matters. With legacy systems, people often jump straight to rewrites or “can we Dockerize this by Friday?” The better first questions are usually:

- What stack is actually here?
- What dependencies are hard (database, mappings, frameworks)?
- What history is recoverable — and what isn’t?
- What’s the smallest honest next step?

In this case, getting it under modern source control was that step. After that comes the real archaeology: ColdFusion runtime, SQL Server, path fixes, and whether a nearly 20-year-old Mach-II app will still stand up.

The app still expects ordinary Microsoft SQL Server — same product family it was written against. What’s different is *how* we stand that database up for local work: a durable Docker Compose service with a named volume, started when needed and stopped when not. To META, it’s just another SQL Server instance behind a datasource. Docker wasn’t part of the toolkit when this POC was built; bolting it on now is modern scaffolding around an unchanged dependency, not a redesign of the application.

Standing the database up under these conditions is its own little dig site. The original create script still tries to chain everything through `xp_cmdshell` and hard-coded Windows `osql` paths — useless on a Mac laptop in 2026. What *did* survive is the real payload: a schema script plus a stack of seed SQL files (ref tables, users, orgs, data elements, and so on). So the modern sequence is prosaic but exact: start the container, create an empty `META` database, run the schema, then run the seed scripts in order. Until that load finishes, the app can look “up” and still fail at login with a JDBC error about not opening `META` — because a running SQL Server isn’t the same thing as a restored application database. Once the seed lands (including the old demo `admin`/`admin` user), that same web 1.0 UI comes back and you can actually click around.

The ColdFusion side got the same treatment: instead of hunting down a full Adobe installer like it’s 2008, **CommandBox** handles the engine standup. A small `server.json` pins Adobe CF 2018, mappings, and port; `.cfconfig.json` wires the `META_DSN` datasource from env vars; `box server start` brings it up. That’s not rewriting META in ColdBox (the MVC framework) — Mach-II and ColdSpring stay put. CommandBox is just modern scaffolding for “give me a CF server pointed at this folder,” another piece of tooling that didn’t exist when the app was written.

I’m documenting the revival as I go — not because every old app should be resurrected, but because **reading and recovering legacy systems is a skill**. It forces clarity about architecture, risk, and what “done” means before you change anything.

If you’ve ever inherited a folder that “used to run on someone’s laptop,” you know the feeling.
