# Visual Grammar

Use this reference to adapt presentation while preserving the completed Comparison Model.

## Semantic Order

Author every rendering in this meaningful linear sequence:

1. Transformation Summary.
2. Before State or Option A.
3. Intervention or decision goal.
4. After State or Option B.
5. relevance-ordered Deltas.
6. material Trade-offs, Unchanged areas, Assumptions, and Validate next guidance.

Use actual headings, lists, and programmatic structure. State relationships explicitly in words. Treat columns, spacing, arrows, emoji, color, icons, borders, position, and shape as supplementary cues.

## Layout selection

### Paired Panels

Use Paired Panels by default. Establish both sides and the Intervention or selection goal before presenting detailed Deltas. In Markdown, sequential headed sections are the accessible form of the panels; enhanced rendering may align them visually while preserving Semantic Order.

### Delta Ledger

Use Delta Ledger when the reader already understands both sides and needs rapid prioritization across many meaningful Deltas. Lead with relevance-ordered Delta blocks, then retain enough side and qualifier context to keep every claim interpretable.

### Decision Journey

Use Decision Journey only when stages, handoffs, or transition order are central. Label every node and relationship. Include a prose account of the stages, actors, decisions, handoffs, and conclusion.

Changing layout changes presentation only. Preserve every claim, Evidence Status, Confidence, assumption, risk, and decision judgment from the Comparison Model.

## Delta Matrix

Keep each Delta's reader-facing lens, Delta Direction when applicable, Evidence Status, Confidence, and changes-from/changes-to statement together.

Use a simple Markdown table only when cells are short and relationships remain clear in the target renderer. Tables express genuine data relationships, not page layout. Verify header associations in enhanced output. Use repeated headed Delta sections when content is long, narrow-screen reading matters, or header associations are uncertain.

Place a material claim under one primary lens. Cross-reference context instead of repeating the complete claim. Include an Unchanged area only when it protects an important expectation or prevents a misleading impression of total transformation.

## Audience adaptation

Adapt vocabulary, density, and emphasis while preserving every material claim, risk, assumption, Evidence Status, and Confidence:

- **Business reader:** Lead with the decision, operational effect, risk, ownership, and validation need.
- **Technical reader:** Add mechanisms, dependencies, precise qualifiers, and source pointers.
- **Mixed or unknown audience:** Lead with plain language and place technical detail beneath it.

Use descriptive headings, short paragraphs, common words, concise lists, and expanded uncommon acronyms. Adapt expression and ordering, never evidence strength.

## Accessibility

- Preserve complete meaning during linear reading and screen-reader presentation.
- Spell out every Delta Direction, Evidence Status, and Confidence value.
- Express each Delta as “changes from X to Y” or equivalent prose.
- Stack visually paired content in Semantic Order on narrow screens.
- Reflow ordinary content without two-dimensional scrolling at 320 CSS pixels.
- Allow scrolling only for genuinely two-dimensional tables or diagrams, while keeping their content readable.
- Give every material diagram or image an equivalent textual account; mark decorative images to be ignored by assistive technology.

For enhanced rendering, target WCAG 2.2 AA and test the rendered result:

- at least 4.5:1 contrast for ordinary text;
- at least 3:1 for qualifying large text;
- at least 3:1 for essential graphics, controls, icons, and boundaries;
- keyboard-operable controls and logical focus order;
- correct heading and table semantics;
- no loss of meaning without color or styling; and
- no ordinary-content horizontal overflow at 320 CSS pixels.

Do not claim that Markdown source alone establishes WCAG conformance.

## Rendering boundary

Use native Markdown by default. Use Mermaid for a static sequence or relationship only when labeled nodes and edges materially improve comprehension.

Use an installed `visualize` capability only for a user-requested interactive inline visual or when interaction materially improves a complex comparison. Pass the completed Comparison Model to that renderer. Keep evidence and comparison judgment in this skill, presentation in the renderer, and an equivalent textual account in the result.
