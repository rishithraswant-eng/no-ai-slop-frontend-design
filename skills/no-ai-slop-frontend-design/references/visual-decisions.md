# From brief to visual decisions

For incomplete briefs, choose the closest task below. Combine a task with a tone. A playful accounting tool still needs aligned totals. A wedding RSVP still needs explicit form labels.

| Primary need | Structure and interaction | First material choice | Type starting point |
| --- | --- | --- | --- |
| Invite, celebrate, tell a story | Scene with a quiet title area, event details, response flow | Warm frosted glass against scenery | Newsreader italic and DM Sans |
| Explore photos, travel, music or fashion | Edge-to-edge art, anchored caption, inspectable gallery | Liquid glass for a compact floating control | Manrope and Figtree |
| Control a device, timer or player | One instrument, nearby controls, persistent state | Neumorphism with a visible selected state | Plus Jakarta Sans and IBM Plex Mono |
| Learn or play | Focused activity, progress, next step, encouraging recovery | Claymorphism for tactile objects | Quicksand and Nunito Sans |
| Compare, manage or purchase | Aligned list, filters, details, clear commit step | Restrained soft relief on controls, solid reading planes | Public Sans or Inter |
| Read, research or browse an archive | Index, readable column, optional sticky editorial rail | Frosted toolbar over a quiet paper surface | Source Serif 4 and Work Sans |

## Shape, light and palette

Prefer soft contours and continuous transitions. Start around 10–14 CSS pixels for compact controls and 18–28 for large floating surfaces. For nested curves subtract the inset from the outer radius. Keep full-bleed media flush with the viewport. Reserve capsules for short standalone controls. Use one light direction, one border logic and a restrained elevation scale. For web implementations adapt [surface examples](../assets/surfaces.css) to project tokens and import only the relevant rules.

- Frosted glass diffuses a detailed background. Use a tinted translucent fill with an opaque fallback and a fine light edge. If text fails over a bright patch, increase opacity or change the crop.
- Liquid glass suggests curved transparent edges. Place a small specular rim around a clear center. Keep refraction behind content, maintain stable labels and test against moving imagery. CSS highlights approximate the effect.
- Neumorphism uses adjacent lighter and darker shadows on a common base. Reverse relief for pressed controls. Distinguish checked, focused and disabled states with shape, labels or icons as well.
- Claymorphism uses a softly inflated silhouette, wide highlight and colored contact shadow. Reserve volume for the object the user manipulates.

Sample a deep anchor, a quiet field and a small accent from the image or subject. Assign semantic tokens for ink, muted text, surface, outline, action, focus and status. Derive hover and press states by changing lightness. Keep alert colors unambiguous. Test normal text at 4.5:1, large text at 3:1 and essential control boundaries against adjacent colors at 3:1. Use a stable backing behind text over motion. Check contrast at the lightest and darkest crop.

## Approved default type collection

Prefer one family with multiple roles or a complementary pair. User requests and existing brand type take precedence. Choose from these groups by the shapes needed.

| Character | Candidates |
| --- | --- |
| Compact utility and forms | Inter, Public Sans, Work Sans |
| Soft contemporary interface | Plus Jakarta Sans, DM Sans, Manrope, Figtree |
| Rounded and friendly | Nunito Sans, Varela Round, Quicksand |
| Ceremonial italic or editorial display | Newsreader, Lora |
| Sustained reading | Source Serif 4, Lora |
| Measurements, timecodes and code | JetBrains Mono, IBM Plex Mono |
| Bold handwritten accent | Permanent Marker, Rock Salt, Walter Turncoat |
| Loose personal signature | Caveat, Kalam, Gochi Hand, Shadows Into Light, Delicious Handrawn |
| Informal notes | Patrick Hand, Architects Daughter, Coming Soon, Gloria Hallelujah |
| Playful caption or short title | Crafty Girls, Indie Flower, Schoolbell, Amatic SC |

Keep handwritten faces to short moments. Use real italics. Verify script coverage with actual names, conjuncts and diacritics. Use a compatible system fallback for missing glyphs. Preserve native shaping. Load only used styles from permitted sources and retain applicable notices when distributing font files.

Use optical sizing where available and check variable font axes against the actual file. For editorial layouts try a 1rem body, 1.25rem lead and fluid 2.5–6rem display. For dense UI keep the range tighter. Tighten large Latin display tracking only after checking collisions. Avoid tracking connected scripts. Use tabular numerals for changing values and compare 111 with 888.

## Layout and interaction

Choose an asymmetric Swiss grid when text and art need different widths. Align captions to the image edge. Use a varied-aspect bento grid when each tile has distinct content and relative importance. Preserve logical reading order as it stacks. Use hairline dividers for secondary grouping and check fractional lines at different pixel densities. Reserve brutalist raw borders for a deliberate graphic brief.

For apps map the user's object, action and result on each screen. Keep frequent controls within reach. Preserve selection across detail views. At compact widths replace split views with a clear return path. Check the software keyboard, safe areas and enlarged text. For forms show required information before submission, keep errors beside fields and preserve entries. Match skeleton geometry to loaded content. Use crisp focus rings and a tactile press state with a stable hit area.
