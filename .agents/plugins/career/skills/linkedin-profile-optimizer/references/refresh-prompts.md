# Refresh ciclico: prompt

Testo dei prompt usati da [refresh-cycle.md](./refresh-cycle.md). Quel file dice quando lanciarli e quali file passare. Qui c'è solo il testo.

Modifiche rispetto agli originali (le uniche):

- Prompt 1: il placeholder delle aziende è diventato `[TARGET_COMPANIES]`.
- Blocco di contesto fisso, da anteporre a ogni prompt.
- Il prompt 5 (piano contenuti) è stato eliminato.

Revisione: a ogni ciclo rileggi i prompt prima di lanciarli. Vocabolario e vincoli invecchiano.

---

## Blocco di contesto (da anteporre a ogni prompt)

```text
Context:
- I am actively looking for a new role.
- My LinkedIn profile must also speak to the audience of my creator brand MODA (Modern Digital Architecture): IT leaders, CTOs and enterprise architects.
- Target roles and companies: [TARGET_ROLES] at [TARGET_COMPANIES].
- Do not invent facts, metrics or employers. If something is missing, flag it.
- Do not include confidential employer data. If a number looks internal, flag it as [CHECK PUBLISHABLE].
```

---

## Prompt 1: Diagnostica

Input: PDF del profilo + 5 JD. Output: nessuna riscrittura.

```text
You are my friend who has been a senior tech recruiter at [TARGET_COMPANIES] for 10 years. You owe me honesty, not politeness. I'd rather hear this from you than from a hiring manager who silently passes.

I'm attaching my LinkedIn profile (PDF) and 5 job descriptions I want to be competitive for.

Do NOT rewrite anything yet. Give me a diagnostic:

1. Identity gap: In one sentence, what identity does my profile currently project? In one sentence, what identity are these JDs hiring for? Where is the mismatch?

2. Keyword gap: Which exact terms appear in 3+ of the JDs that my profile does not mention? List them.

3. Credibility gap: What proof points do these JDs care about (specific tools, scale, metrics, named launches) that my profile buries or omits?

4. Search visibility: If a recruiter typed the 3 most likely LinkedIn search queries for these roles, would my profile show up in the top 10 results? Why or why not?

5. The one line: If my profile had to win on a single sentence, what is it saying today vs what it should be saying?

Quote my actual profile lines back to me. Do not soften.
```

---

## Prompt 2: Headline e About

Input: diagnostica del prompt 1 + PDF del profilo + 5 JD.

```text
Based on the audit above, rewrite my headline and About section.

Headline rules:
- Max 120 characters
- Must include the exact role keyword from at least 3 of the attached JDs
- Lead with the most credibility-dense fact I have (company name, scale of impact, named launch)
- Banned words: passionate, results-driven, transformational, dynamic, seasoned, strategic
- Give me 3 versions, ranked, with one sentence explaining why each one works

About rules:
- Max 2,000 characters
- First line is a HOOK, not "I'm a [title]"
- Paragraph 1: What I build and the scale (with numbers)
- Paragraph 2: 3-sentence origin story (only if it actually differentiates me)
- Paragraph 3: What I'm working on now and what conversations I want to have
- End with ONE specific CTA (not "let's connect")
- Mobile-first formatting: line breaks every 1-2 sentences, no walls of text
- Give me 2 full versions so I can pick
```

---

## Prompt 3: Esperienze

Input: diagnostica + profilo riscritto (output del prompt 2, versioni scelte) + PDF + 5 JD.

```text
For each role in my Experience section, rewrite the bullets using this exact structure:

[Strong verb] + [specific scope or scale] + [measurable outcome] + [business impact]

Rules:
- 3 bullets per role MAX
- Every bullet must contain at least one number (% change, $ amount, user count, time saved, team size). If you do not have my number for a bullet, flag it as [METRIC NEEDED] so I can fill it in.
- Lead with the most impressive bullet, not the most chronological one
- Use the EXACT vocabulary from the 5 attached JDs. If the JDs say "agentic workflows," do NOT write "AI assistants."
- Banned verbs: spearheaded, championed, drove alignment, leveraged synergies, owned the vision, delivered on

For each role, show me:
- Current bullets (so I see the before/after side by side)
- Rewritten bullets
- A list of [METRIC NEEDED] gaps I have to fill in myself
```

---

## Prompt 4: Featured e Skills

Input: diagnostica + profilo riscritto (prompt 2 e 3, versioni scelte) + 5 JD.

```text
Based on my target JDs and my rewritten profile, design my Featured section and Skills section.

Featured (4 slots max):
- What goes in each slot, in what order, optimized for recruiter scan
- For any slot where I don't have content yet, suggest the SPECIFIC piece I should create (a post, a one-page case study, a portfolio link, a Loom)
- For each slot, give me the one-line description that maximizes click-through on mobile

Skills:
- Top 10 skills to pin, ranked by relevance to my target JDs
- Identify which 3 should go in the "Top Skills" slot at the top of my profile (LinkedIn's algorithm uses this to surface me in recruiter searches)
- Call out any skill that appears in 3+ JDs but is MISSING from my current profile
- Suggest 5 people from my network I should ask for skill endorsements, plus the exact 2-line DM template to send each one
```
