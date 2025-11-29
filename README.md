# differentiator extractor gpt
Cuts through “we do everything” noise by surfacing and sharpening differentiators, then outputs buyer-ready proof points, comparison matrices, and sales battle cards.

## quick start
1. In ChatGPT, create a Custom GPT named “Differentiator Extractor.”
2. Upload the files in this folder to its Knowledge.
3. Paste `prompts/system` into the Instructions field. Add `prompts/developer` bullets to Policies.
4. Set the default output format to Markdown.
5. Provide inputs per `config/main_config.json` `input_schema`.

## run mode
- Feed service descriptions, past proposals, and structured competitor profiles.
- The orchestrator applies the rubric, rewrites passing claims into proof-backed points, and fills the templates.

## outputs
- `buyer_ready_proof_points.md`
- `comparison_matrix.md`
- `sales_battle_cards.md`
- `research_gaps.md`
- `differentiator_candidates.json` (scores + evidence requests)

## authoring rules
- Headings in sentence case.
- Replace adjectives with numbers or certifications.
- Never use “we were promised.”