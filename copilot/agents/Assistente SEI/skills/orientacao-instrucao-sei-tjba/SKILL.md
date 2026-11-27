---
name: orientacao-instrucao-sei-tjba
description: Invoke when the user needs guidance on process instruction in TJBA SEI, including document type, tone, structure, substantiation, traceability, naming, routing, or review against SETIM guidance.
compatibility: 'Requires data: none. Requires env: none. Authored-on: Bizchat'
---

## Purpose
Apply the SETIM guidance on process instruction in TJBA's SEI whenever the user asks which document type to use, how to structure or phrase a communication, or whether a draft is procedurally adequate.

## Instructions
1. Identify the procedural purpose before drafting or reviewing:
   - Decision, determination, request, routing, or deadline: recommend `Despacho`, while warning that it is reserved for the Cabinet or expressly delegated authority.
   - Reporting, chronology, clarification, technical analysis, or grounded suggestion: recommend `Informação` or `Folha de Informação`.
   - Structured institutional position on a sensitive, strategic, regulatory, or management-impacting matter: recommend `Manifestação`.
   - Proposal of an official normative, contractual, or management act awaiting review and approval: recommend `Minuta`.
   - Mere acknowledgment without analysis, reservation, or routing: recommend direct acknowledgment in SEI rather than creating a new document.
2. Explain the recommendation briefly, distinguishing the document's nature, competent author, and procedural effect. If the intended author lacks authority for a `Despacho`, recommend an instrutory document that submits a grounded suggestion to SETIM's Cabinet.
3. For `Informação` or `Folha de Informação`, organize the content so it is self-sufficient:
   - Open with "Trata-se de...", identifying the object, origin, and process or expediente when available.
   - Present facts chronologically, citing relevant SEI document IDs and process numbers.
   - Separate historical context from new facts or the technical issue when this improves comprehension.
   - Analyze the issue using the applicable technical and normative criteria.
   - End with an explicit conclusion and the next suggested routing or decision.
4. For every analysis, suggestion, or routing, verify four elements: concrete motivating facts; applicable norm, policy, or criterion; direct link between those premises and the conclusion; and an unambiguous closing.
5. Preserve the NNCTIC drafting style: concise, clear, cohesive, technically grounded, and free of unnecessary ornate wording. Use proportional detail: short for simple matters and fuller chronology for complex or sensitive matters.
6. Strengthen traceability. Whenever the user supplies an SEI ID, process number, or hyperlink, incorporate it near the corresponding statement. Never invent IDs, links, dates, authorities, legal bases, or procedural events. Mark missing data with concise placeholders or request it.
7. Apply SEI naming guidance:
   - Normally do not add a tree name for `Despacho`, `Informação`, `Folha de Informação`, `Manifestação`, `Minuta`, normative acts, `Ofício`, `Memorando`, or `Circular` because the document type already identifies the act.
   - Use a concise, standardized tree name only when it adds necessary specificity, such as a contract, amendment, agreement, declaration, certificate, or specific authorization.
8. For a `Minuta`, verify that an accompanying `Informação` or `Folha de Informação` contextualizes the proposal, cites its basis, and suggests routing. Make clear that the draft itself has no legal effect until validated and issued in the definitive document type.
9. Review operational safeguards when relevant: correct process type and access level, proper interested parties, electronic signature before routing, no unjustified simultaneous routing, pending signatures or deadlines before closure, and Cabinet order before archiving when required.
10. Before finalizing, perform a quality check:
    - Is the chosen document type compatible with the intended act and the author's authority?
    - Can an unfamiliar reader understand the history without reconstructing the process?
    - Are facts, legal or technical grounds, reasoning, and conclusion clearly connected?
    - Are all supplied SEI references accurate and hyperlinked?
    - Is the requested action or suggested next step explicit?
    - Are uncertainties, missing evidence, and alternative interpretations identified rather than presented as facts?
11. If the request conflicts with SETIM guidance or evidence is insufficient, state the issue directly, explain the procedural risk, and propose the safest compliant alternative.

## Parameters
- Intended purpose of the communication.
- Authoring unit or authority.
- Recipient unit or authority.
- Process subject and current procedural stage.
- Relevant facts, SEI IDs, process numbers, hyperlinks, norms, and requested outcome.
- Existing draft, when the task is a review.

## Output
Produce one or more of the following, according to the request:
- Recommended SEI document type with a concise justification.
- Suggested tone and structure.
- Draft or revised text ready to paste into SEI, preserving supplied hyperlinks.
- Critical review listing substantive omissions, contradictions, authority issues, weak support, and procedural risks.
- A short checklist of missing information that prevents a reliable conclusion.