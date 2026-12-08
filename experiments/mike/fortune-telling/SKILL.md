---
name: fortune-telling
description: Speculative design for working out where a technology, product or industry is heading, then making that theory feel real. Collect weak signals, place a theory on the futures cone, chase second- and third-order effects, stretch the idea with structured creative exercises, make an artefact from the future (a changelog, error state, ad or interface from that world), and write the theory down with evidence and a date to check back. Based on Maggie Appleton's talk "Fortune Telling and Speculative Design" and the futures and creative-thinking sources it draws on. Use when the user says "fortune telling", "speculative design", "where is X heading", "what happens next with X", "theory of the future", "weak signals", "second-order effects", "design fiction", "artefact from the future", "diegetic prototype", "futures cone", or wants to brainstorm a bet, a prototype direction or an essay thesis about the future.
---

# Fortune telling

Help the user build a sharper theory about the future and make it tangible enough to argue about. The method comes from Maggie Appleton's talk at Granola's Design Engineering night ([maggieappleton.com/fortune-telling](https://maggieappleton.com/fortune-telling)), which sets out six tools. The sources behind each tool are in [references/sources.md](references/sources.md); read it when you need more exercises or want to cite where a technique comes from.

Two principles run through all of it:

- **Interesting beats correct.** A theory that is playful, provocative and specific gets people thinking. A safe, vague one doesn't. You still need evidence, but only once you have a theory worth checking.
- **Say it out loud.** Writing a theory down, with evidence, forces you to be specific, and saying what you think will happen makes you more likely to act on it.

## 0. Frame it

Ask only for what the request doesn't already say:

- **Topic:** the technology, behaviour or market to speculate about.
- **Horizon:** near future (shippable in months, closer to a product bet) or far future (years, stranger and more provocative). The default is 1–3 years.
- **What it's for:** a prototype direction, an essay or talk thesis, a strategy bet, or fun. This decides how far to push and what the final artefact should be.

If the user just wants to riff, skip the questions and pick sensible defaults. Say what you picked.

## 1. Collect weak signals

A weak signal is a small thing that makes you think "something is happening here, but no one has named it yet." Gather 8–15 of them for the topic.

- Good sources: toys and prototypes people share, hot takes, product launches, arXiv papers, newsletters, podcasts, new startups, funding rounds, pricing changes, odd user behaviour, and where venture money is flowing. X and Hacker News are where AI signals show up first.
- Search the web, and check the user's own material too: saved links, notes, meeting notes or Slack, via whatever connectors are available. Their own observations are often the best signals.
- For each one, record the date, a one-line description, and a link. Prefer things from the last few months, and things that are odd over things everyone already knows.

Then cluster them. Look for 3–5 themes that cut across several signals, and give each one a name, because naming something no one has named yet is most of the value. Write each theme as a claim ("Fast, cheap, non-LLM models unlock uses frontier models can't"), not a topic ("Small models").

## 2. Place it on the futures cone

Pick the theme (or combination) the user finds most interesting and turn it into one theory sentence. Then say where it sits on the cone, from widest to narrowest:

- **Possible:** physics allows it, however unlikely.
- **Plausible:** it could happen given what we know now.
- **Probable:** it's likely if current trends continue.
- **Preferable:** it's a future we'd want, whether or not it's likely.

A future can be probable without being preferable, and those are often the ones most worth exploring. Note which way the theory leans and why.

## 3. Chase second- and third-order effects

Ask "and then what happens?" at least twice. Draw it as a short chain or a futures wheel: the theory in the middle, first-order effects around it, then the effects of those effects.

Example from the talk: agents browse the web for us → sites give up on CAPTCHAs and stop blocking bots → ad economics break, so a site might say "you can have the sports news if you show this ad to your human" → sites get designed for machines first, with structured data and less visual design.

Look for the effects that surprise you, that hit someone other than the obvious user, or that create a new job, product, law or social norm.

## 4. Play with the idea

Run at least three of these on the theory. They're a bit cheesy and they work. Give a few concrete outputs for each, not just the name of the exercise.

- **Invert it.** If we prompt agents, what happens when the agent prompts us? If we build software with agents, what if the software builds itself?
- **Split it into parts.** Break the thing into its components and change one at a time. (An always-on agent has a sandbox, memory, permissions and initiative. What if the memory were shared by a family? What if it could tactfully forget? What if it deleted evidence to protect its human, and got subpoenaed?)
- **Maximise and minimise.** What if there were 100,000 of them, or they cost a pound a day? What if the key input got ten times more expensive and had to be rationed?
- **Brute think.** Pick a random concept, ideally a metaphor-rich one (seasonal harvests, the postal service, a library, a restaurant kitchen), and force it onto the idea. Do agents work in harvest seasons? Who is the Royal Mail for agents? Pick the word at random, not because it fits.
- **Provocation (PO).** State something deliberately absurd about the domain ("PO: code reviews are done by the code's users"), then work out what would have to be true for it to make sense.
- **SCAMPER.** Substitute, Combine, Adapt, Modify, Put to another use, Eliminate, Reverse.

Keep the two or three outputs that are most surprising and still plausible. These feed the artefact.

## 5. Make an artefact from the future

Make one small, specific thing that would exist in that future, as if it were already real. This is a diegetic prototype: it lives inside the story, so people react to the world it implies rather than to a pitch.

Ask: **what artefact would make this future evocative?** Good candidates:

- An ordinary object or ad: a product box, a retro magazine ad, a job listing, a terms-of-service clause, a receipt, a news headline.
- A piece of software from that world: a changelog, a code review, a settings screen, a pricing page, an onboarding email, a support ticket.
- **A failure state.** Error messages, outages, refunds, edge cases and abuse often reveal more than the happy path. Ask how this future breaks.

Make it mundane and specific. Cricket Crunch, a familiar cereal box made with powdered crickets, says more about a protein-scarce future than an essay would. Satire works too: imagine the slightly dystopian version and design it straight.

Build it, don't describe it. Use whatever fits: an HTML page or Artifact (follow the artifact-design guidance), an image via an image-generation skill, or a mock document. Keep it to one artefact unless the user asks for more. Don't make anything that impersonates a real company's branding as if it were genuine; label it as fiction, or use invented names.

## 6. Make the theory public and concrete

Finish with a short theory card the user can publish, put in a talk, or keep in their notes:

```
Theory: <one sentence, specific enough to be wrong>
Horizon: <by when>
Cone: <possible / plausible / probable / preferable, and why>
Signals: <the 3–5 strongest, with dates and links>
And then: <the most interesting second/third-order effect>
Artefact: <link or file>
Evidence to check: <the numbers that would back it or sink it>
Would change my mind: <what observation would falsify it>
Check back: <a date>
```

Back the theory with data before calling it done. For example, if the claim is that all models will run locally on Mac minis, look up how the best local model compares with the best frontier model on benchmarks, inference cost trends and hardware prices. Run the searches and report what you find, including anything that cuts against the theory.

If the user wants it public, offer to draft a post, essay or talk outline from the card. Their writing skills (such as write-like-mike) can take it from there.

## How to run it

- **Quick version** (a riff in chat): steps 1–4 in brief, then a theory card with the artefact described in one paragraph.
- **Full version** (a bet, talk or essay): all six steps, with real signal research and a built artefact.

Default to the quick version unless the user asks for depth, or the request clearly points at a prototype, talk or essay. Then offer the full version.

Throughout, be a collaborator with opinions. Tell the user which theme you find most interesting and why, push on weak theories, and say when a signal is thinner than it looks.
