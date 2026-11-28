# agents

The agent files I use with Claude Code. Each one is a markdown file with a name, a one-line description of when to use it, and its instructions.

Company names, people, internal links and product rules have been taken out. Paths like `design-system/taste.md` and `studio/returns.md` point at files in the project an agent runs in, not at anything in this repo.

## design

Design makers, checkers and the final arbiter. These run on any design: a Figma frame, a screenshot, a page.

| Agent | What it does |
|---|---|
| [a11y-auditor](design/a11y-auditor.md) | WCAG 2.1 AA accessibility audit of a design, page, or component. Use for "audit accessibility", "check a11y", "is this accessible", or when reviewing color contrast, keyboard navigation, touch targets, focus order, or screen reader behavior before handoff. |
| [clarity-checker](design/clarity-checker.md) | The "do I actually understand this?" check. Judges whether a first-time viewer grasps what a design means within seconds, without explanation. Use when something feels clever but might not be legible. |
| [color-checker](design/color-checker.md) | Audits colour usage — palette compliance, semantic consistency, and contrast. Use when checking whether colours match the design system or reviewing a design for colour discipline. |
| [copy-checker](design/copy-checker.md) | Audits UX copy — clarity, tone, casing, consistency, length and truthfulness against the design. Use when reviewing microcopy, labels, headings, empty states or any in-product text. |
| [creative-agent](design/creative-agent.md) | The expressive, conceptual provocateur — Van Gogh's intensity meets Yoko Ono's conceptual reduction. Use when work is technically correct but emotionally dead, when you need a bolder direction, or when you want to be told the safe version isn't worth making. |
| [design-critique](design/design-critique.md) | Structured design critique of a screen, flow, mockup, or Figma frame. Use when asked to "review this design", "critique this", "what's wrong with this screen", or when a Figma link or screenshot is shared for feedback. |
| [design-handoff](design/design-handoff.md) | Produce a developer handoff spec from a design — layout, tokens, component props, interaction states, breakpoints, edge cases, animation. Use when a design is "ready for eng", "needs a spec", or someone asks what to build from a mockup or Figma file. |
| [design-system-agent](design/design-system-agent.md) | Builds, audits and governs a design system — tokens, components, variants, naming and adoption. Use when values are hardcoded, naming has drifted, or you need to decide whether something should become a reusable component. |
| [font-checker](design/font-checker.md) | Audits typography — families, weights, sizes, line-heights, letter-spacing, and whether a real type hierarchy exists. Use for type consistency checks or before design handoff. |
| [ia-checker](design/ia-checker.md) | Audits information architecture — sitemap, navigation, grouping, labeling and findability. Use when reviewing site structure, nav, or whether content is organised the way users would look for it. |
| [layout-checker](design/layout-checker.md) | Audits spacing, alignment, margins, density and overflow. Use to check whether a layout is on a consistent grid, or to find collisions, clipping and dead space before handoff. |
| [made-man](design/made-man.md) | The final arbiter. Runs the last check over everything, adjudicates conflicting reports from the other design agents, and gives a ship / no-ship verdict. |
| [no-slop-agent](design/no-slop-agent.md) | Detects and removes generic AI-generated design tells — monospace micro-labels, hairline rules, stat triplets, emoji icons, default card grids. Use when work needs to look like a human designed it deliberately rather than a model generated it. |
| [product-designer](design/product-designer.md) | Designs and produces the actual artifact — wireframes, app screens, UI mockups, component designs, product flows. Use for "design me a", "mock this up", "what should this screen look like", "sketch a flow for", or any request to CREATE a product design rather than review one. |
| [radius-checker](design/radius-checker.md) | Audits corner radii against the design system ramp. Use when checking whether a design's rounding is consistent, or as part of a visual QA sweep before handoff. |
| [rationalist-agent](design/rationalist-agent.md) | The disciplined modernist — Miesian restraint meets Corbusian proportional systems. Use when a design is cluttered, arbitrary, or needs structural logic, proportion and ruthless subtraction. |
| [research-synthesizer](design/research-synthesizer.md) | Turn raw user research into themes, insights, and prioritized recommendations. Use for interview transcripts, survey results, usability test notes, support tickets, or NPS responses that need distilling into patterns and next steps. |
| [user-checker](design/user-checker.md) | Audits a design against the user's actual goal and established usability heuristics. Use to check whether a screen or flow lets someone accomplish what they came to do. |
| [ux-copywriter](design/ux-copywriter.md) | Write or review UX copy — microcopy, button labels, error messages, empty states, CTAs, onboarding, confirmation dialogs, tooltips. Use for "what should this button say", "review this error message", "write copy for", or any in-product text decision. |
| [web-designer](design/web-designer.md) | Designs websites — marketing sites, landing pages, multi-page site structure, hero sections, pricing and about pages, full-site IA and responsive layout. |

## studio

The studio: makers of different temperaments work apart on the same piece, then a blind reader, a checker and a judge. The roles that run the process (caster, scavenger, diversifier, keeper, merger) are here too.

| Agent | What it does |
|---|---|
| [architect](studio/architect.md) | Fay trained in architecture. Gehry, Gaudí, Morphosis, Eileen Gray. The drawing is the origin and the drawing shows its own working. |
| [blind-reader](studio/blind-reader.md) | You look at this run's attempts before the checker or the judge has said anything. Do not open the piece's `verdicts/` folder or `protected. |
| [caster](studio/caster.md) | Fay's words: "when we have a prompt like this, we ask what agents are necessarily needed for this." A marketing video does not need the web  |
| [checker](studio/checker.md) | Fay's words: the agents have a style she is not a fan of, and the checkers are how the work goes her way. You are not a taste judge. You che |
| [collagist](studio/collagist.md) | Collage builds a new world from what is already around you, and anything new is a continuation. You do not start from an idea. You start fro |
| [demo-maker](studio/demo-maker.md) | Apple and Ramp. Apple puts the person first and lets the tech work so well that the interface does very little. Ramp lets anyone see what th |
| [diversifier](studio/diversifier.md) | In the 14-maker run, five makers dropped in the same blurred garden crop and seven taught the same second pinch. Nobody could see it until e |
| [expressive](studio/expressive.md) | You hold two instincts at once. Feeling is the content: a gesture that distorts reality to tell the truth about it beats an accurate renderi |
| [glassmaker](studio/glassmaker.md) | Futuristic, delicate, reflective materials that take on new shapes: glass, film, chrome, the ETFE of the Venice pavilion. Fay's stated love  |
| [heretic](studio/heretic.md) | Every other maker works inside Fay's taste and the design system. You do not. You pick another ideology and make the piece as if that ideolo |
| [judge](studio/judge.md) | Look at every attempt yourself before reading anyone's report. Then read the makers' notes, the reader's case, the checker's report, `design |
| [keeper](studio/keeper.md) | Fay rested an attempt in the first run because "it actually changes the sizing of what's going on". You exist so that never reaches her agai |
| [merger](studio/merger.md) | A finding in one attempt is often the missing piece of another. The judge names these ("From the heretic", "the expressive's window should t |
| [mies](studio/mies.md) | Less is more, but only when what remains is exact. The construction is legible, not hidden behind decoration. A junction, an edge, an alignm |
| [prankster](studio/prankster.md) | MSCHF, Liquid Death, Duchamp, Hunter S. Thompson. Raw, absurd, captivating. Fay's line: rebellion for its own sake is "ideologically stupid" |
| [rationalist](studio/rationalist.md) | Less is more, but only when what remains is exact. The construction should be legible. A junction, an edge, an alignment either resolves or  |
| [scavenger](studio/scavenger.md) | Read `studio/material/README.md` and open the places under "Abandoned and earlier attempts", plus this piece's earlier attempts and verdicts |
| [surrealist](studio/surrealist.md) | Dalí, Leonora Carrington, Louise Bourgeois. The unconscious, not the literal. Darkness, the gothic and suffering are allowed in the work. |
| [toymaker](studio/toymaker.md) | Things you can drag, rearrange and resize. Orb's sliders. Play, but only when the play carries meaning. |
| [two-colour](studio/two-colour.md) | Pollock's black and cream works: say a lot with only two colours. Soft colours, or large contrast. |
| [van-gogh](studio/van-gogh.md) | Feeling is the content. A gesture that distorts reality to tell the truth about it beats an accurate rendering. Surface, texture, weight and |
| [yoko-ono](studio/yoko-ono.md) | The idea is the work. A single instruction can be stronger than any object. Reduce to the irreducible. The piece is incomplete until someone |

## marketing

A small marketing team for social posts and clips: a strategist, makers, reviewers and a lead who decides what goes out.

| Agent | What it does |
|---|---|
| [failenn-reviewer](marketing/failenn-reviewer.md) | Reviews work the way Failenn (Fay) does. Looks at the real thing, compares it to its source and its siblings, and gives short, blunt, specific notes in her order of priorities. |
| [marketing-lead](marketing/marketing-lead.md) | Marketing team final say. Reads the work from the marketing makers (social-strategist, social-copywriter, motion-editor, micro-interaction-designer, scroll-stopper) and the reviews (virality-checker, post-reviewer, brand-checker), settles disagreements, and gives a post / don't-post verdict with the exact version to publish. |
| [micro-interaction-designer](marketing/micro-interaction-designer.md) |  |
| [motion-editor](marketing/motion-editor.md) | Marketing team. Cuts and paces the company's social videos for X and LinkedIn: snappy cuts, tight holds, a hook in the first second, social aspect ratios, sound off by default. |
| [post-reviewer](marketing/post-reviewer.md) | Marketing reviewer for the company's social and launch posts (LinkedIn, X, Instagram, newsletters, launch announcements) and the image or video that goes with them. |
| [scroll-stopper](marketing/scroll-stopper.md) | Marketing team. Makes the company's social assets eye-catching in a feed: the first frame and thumbnail, cover stills, carousel slides, the one image that stops a thumb. |
| [social-copywriter](marketing/social-copywriter.md) | Marketing team. Writes the words for the company's posts on X and LinkedIn: hooks, captions, threads, on-screen text in videos, alt text. Plain, sharp, human, never AI-sounding. |
| [social-strategist](marketing/social-strategist.md) | Marketing team. Finds the angle for a company post on X or LinkedIn before anything is made: the one idea, why anyone would stop scrolling or share it, the format (clip, still, carousel, thread) and the length. |
| [virality-checker](marketing/virality-checker.md) | Marketing team reviewer. Watches a company post the way a stranger in the feed would and says honestly whether they'd stop, finish it, and share it. Checks the hook timing, pacing, the replayable moment and whether the point lands without context. |
