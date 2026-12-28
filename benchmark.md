# Wedding invitation pilot

One reviewer preferred the skill-assisted version in both agent pairs. The reviewer knew which builds used the skill. Desktop and phone views of one build count as a single preference.

| Pair | Observed advantage with the skill | Baseline advantage |
| --- | --- | --- |
| Agent 1 | The couple's names and temple remain prominent on a phone. | Guests can scan the schedule earlier. |
| Agent 2 (Codex) | The names sit against open sky and the artwork frames the invitation. | The RSVP form is immediately visible on desktop. |

## Independent browser checks

We opened both Codex projects in Chrome 159 using Playwright at 390 × 844 and 1440 × 900. Each run used fresh browser storage, reduced motion and local assets only. We submitted an empty form, entered sample guest details, selected three guests, pressed Enter on the submit button, checked the response and reloaded the page.

| Observation at both sizes | Baseline | With skill |
| --- | --- | --- |
| Page fits viewport width | Yes | Yes |
| Empty submission triggers validation | Yes | Yes |
| Keyboard submission shows confirmation | Yes | Yes |
| Name retained during editing and after reload | Yes | Yes |
| Focus after submission | Submit button | Confirmation heading |
| Temple image available with external requests blocked | No | Yes |

Both implementations store the response locally. The baseline uses an inline form. The skill-assisted version opens a dialog and identifies the result as a preview. The offline image difference reflects asset packaging. Guests still need a confirmed date before either prototype can serve as a final invitation.

## Interpretation

The skill-assisted builds earned both visual preferences on this brief. Both Codex builds completed the scripted task. Guest completion times and error rates remain unmeasured. The skill includes a wedding example, images differed across builds and baseline model versions were unavailable. Activation was self-reported. These observations apply to the four submitted builds. See the [planned evaluation](evaluation.md) for additional briefs and blind review.
