# External Design Skill Integration

This note adapts three public design skill repositories into the BantayGastos mobile design workflow.

## Sources

- [anti-slop](https://github.com/miqdadbadjuber/anti-slop) provides rules for avoiding generic AI-generated UI, copy, and code comments. Its core includes hard gates, reflex checks, finish checks, a liveliness toolkit, and a PASS/FAIL delivery report.
- [Hallmark](https://github.com/Nutlope/hallmark) provides a design floor for crafted interfaces, including tokenized values, visible focus, reduced-motion behavior, factual content, restrained labels, and a review pass.
- [Impeccable](https://github.com/pbakaus/impeccable) provides a design vocabulary and workflows for native Android and iOS screens, including shape, critique, polish, typeset, layout, harden, clarify, and adapt.

## BantayGastos implementation

### Before designing

- Read [[../DESIGN]].
- Define the screen's purpose, audience, primary action, content source, and required states.
- Use the appropriate mode for an operational app screen. Prioritize scanability, consistency, and the real usage scene.
- Name any illustrative numbers, receipts, merchant names, or profile data as sample content.

### During design

- Keep one dominant idea and one primary action per screen.
- Use semantic tokens for every color, font, spacing value, radius, and state.
- Keep the camera and receipt evidence central to Fraud Detection.
- Use one icon family with consistent stroke weight and selected states.
- Preserve comfortable mobile touch targets and safe-area spacing.
- Keep labels short, direct, sentence case, and specific to the user's action.
- Use real product content supplied by the project. Do not invent claims, testimonials, metrics, or verification outcomes.

### Before approval

- Check light and dark surfaces, selected, pressed, disabled, loading, empty, offline, error, and success states.
- Check narrow Android layouts for clipped text, cramped controls, and unreachable actions.
- Check contrast, focus behavior, reduced motion, and touch target size.
- Remove decorative elements that do not support the task.
- Record any intentional exception and its reason in the design decision log.

## Workflow mapping

| Design need | Vault workflow |
| --- | --- |
| New screen or flow | Shape the task, define the screen structure, then apply the visual tokens |
| Visual refinement | Review typography, layout rhythm, surfaces, icons, and color in that order |
| Design critique | Score task clarity, hierarchy, consistency, accessibility, states, and mobile fit |
| Anti-slop audit | Run the checklist in [[Anti-AI-Slop Mobile UI Review]] and record PASS, FAIL, or intentional exception |
| New device size | Adapt using the same hierarchy, tokens, and component variants |
| Final quality pass | Review the rendered frame at Android phone sizes and inspect every state shown |

## Scope

These integrations apply to BantayGastos mobile UI and its Figma design work. The source repositories also contain web, CLI, plugin, and agent-installation material. Those parts are outside this vault's mobile design scope.
