# Givt design rules

This file has two parts: shared rules for all Givt products, and rules for this product (the Givt dashboard). Follow them in this order:

1. Component rules, if the component has one.
2. Product rules (part 2).
3. Shared rules (part 1).
4. If nothing covers it, stop and ask. Don't choose yourself. Camila (design) decides.

Only apply these rules to the code you were asked to write or change. Don't restyle existing screens unless asked.

These rules don't apply to Givt4Kids. It uses the same token names with different colours, so never mix the two.

---

# Part 1: shared rules

Keep this part the same in every Givt product.

## Always

- Use existing components first. They already have the right colours.
- Choose a colour by its job, using the table below.
- Use an existing text style for all text.
- Check contrast against the real background: at least 4.5:1 for normal text, and 3:1 for large text, icons and field borders.
- Show status with an icon or clear wording as well as colour.

## Ask first

- Using a colour for a job that isn't listed in this file.
- Adding a colour, or changing what a colour name points to.
- Creating a new component or variant.

## Never

- Use hex codes, or colours that aren't in the Givt tokens.
- Use link, button or status colours for plain text or decoration.
- Set a custom font size, weight or line height.
- Use general colour names, such as `primary`, `secondary` or `error`. They point to other colours than you'd expect. Use the numbered name, such as primary40.

## Colour by job

| Job | Token | Notes |
| --- | --- | --- |
| Titles and subtitles | primary20 | Make subtitles smaller, not a different colour |
| Labels | primary20 | If a component sets its own label colour, use that |
| Body | neutral30 | Set by the text style |
| Helper text, hints, small details | neutral-variant40 | Not for main content |
| Text button | primary30 | Only for things people can click |
| Link inside a sentence | primary40 | Always underlined. If it stands alone, use a Text button |
| Error text, such as under a field | error40 | Don't use error50 for normal-size text |
| Error icons and field borders | error50 | Not for text |
| Borders | neutral-variant90 | |
| Dark background | secondary20 | |
| Titles and subtitles on dark | white | |
| Body on dark | neutral98 | |
| Helper text on dark | neutral80 | |

Success, info and warning colours come from the component that shows the status. Don't set them on text yourself.

## Colour balance

Most of a screen should be neutral. Green and teal each have their own job.

| Colour | Job | Examples |
| --- | --- | --- |
| Neutrals | Everything that doesn't need attention | Page, cards, body text, borders, hover |
| Green (primary) | What people can do, and titles | Primary button, text buttons, titles |
| Teal (secondary) | What is selected or switched on, and dark areas | Selected option, selected filter, dark banner |

- Use one filled green button per screen or dialog.
- Never use green for large backgrounds or decoration.
- Never use green to show that something is selected. Use teal. Two exceptions: filled-in fields and dropdowns use the Completed colours, and a selected radio button or checkbox in a List Item or dropdown is primary20.

## Text styles by job

| Style | Use it for |
| --- | --- |
| Display, Headline | Page titles and large numbers |
| Title | Card, dialog and section titles |
| Label | Buttons, form labels, table headers, navigation and tags |
| Body | Sentences and descriptions |

- Never use a Label style for sentences, or a Title style just to make text bold.
- The smallest style for a sentence is Body Small. Use it for notes and disclaimers too, in the helper text colour. If it doesn't fit, shorten the text or ask. Don't use Label Small because it's smaller.

## Components

For every component below: use the existing component and its variants. Never build one from scratch, and never override its colours, sizes or corners. The colour tables are only for checking or fixing the component itself, when you're asked to.

### Button

For doing something: saving, sending, deleting or going to the next step.

Use it when:

| Type | Use it for | Example |
| --- | --- | --- |
| Primary | The main action. One per screen or dialog | Save changes |
| Secondary | Another action next to the main one | Save as draft |
| Tertiary | Don't use in new work. Use Text or Secondary instead | None |
| Text | A small action that stands alone, instead of a link | View schedule |
| Destructive | Deleting something, or an action that can't be undone | Delete collection |

| Don't use it when | Use instead |
| --- | --- |
| The words are part of a sentence and open another page | Link inside a sentence |
| People choose from a list, or filter a table or chart | Dropdown |
| People choose between options they need to compare | List Item |
| It's a setting that is on or off | Toggle |
| It only shows a status, and nothing happens when you click it | Tag |

Do:

- Start the label with a verb and keep it short. UK spelling.
- Say what will happen: "Delete collection", not "Yes" or "OK".
- Ask people to confirm before they delete something or do something that can't be undone.
- Use the Default size for the main action of a page or dialog. Use Small inside tables, cards and toolbars.

Don't:

- Never use more than one Primary button on a screen or dialog.
- Never use a Destructive button for a normal "Cancel" or "Close", or only to draw attention.
- Never add a raised bottom edge. That belongs to Givt4Kids.

Colours (background / text):

| Type | Enabled | Hover | Pressed | Disabled |
| --- | --- | --- | --- | --- |
| Primary | primary80 / primary20 | primary90 / primary40 | primary80 / primary30 | neutral90 / neutral-variant60 |
| Secondary | neutral100 / primary30, border primary80 | primary98 / primary40, border primary80 | neutral100 / primary30, border primary80 | neutral100 / neutral-variant60, border neutral90 |
| Tertiary | white 75% / secondary30 | secondary98 / secondary40 | white 75% / secondary30 | neutral90 / neutral-variant60 |
| Text | none / primary30 | none / primary40 | none / primary30 | none / neutral-variant60 |
| Destructive | error50 / error95 | error60 / error98 | error50 / error95 | neutral90 / neutral-variant60 |

### Form fields

For answers people type themselves.

Use it when:

- Only the person knows the answer, such as a name, an email address or an amount.
- There are too many possible answers to list.

| Don't use it when | Use instead |
| --- | --- |
| People pick a known answer from 6 options or more | Dropdown |
| People choose between 2 to 5 options, or need to compare them | List Item |
| It's a setting that is on or off | Toggle |
| People accept terms and conditions | Checkbox |

Do:

- Always show a label above the field.
- Use the placeholder for an example or a hint.
- Show the error under the field and say how to fix it: "Enter a valid email address", not "Invalid".
- Write "(optional)" after the label when people can skip the field.

Don't:

- Never use the placeholder as the label, or for information people need while typing.
- Never change only the border colour to show an error.
- Never show an error before the person has finished filling in the field.

Colours:

| State | Label | Border | Background | Text inside |
| --- | --- | --- | --- | --- |
| Enabled (empty) | neutral40 | neutral-variant80 | white | neutral-variant60 |
| Active | primary60 | primary70 | white | primary40 |
| Completed | primary40 | primary40 | white | primary30 |
| Error | error40 | error50 | white | primary30 |
| Disabled | neutral60 | neutral-variant80 | neutral99 | neutral60 |

The error message uses error40 and the Body Small style.

### Dropdown

For finding an answer people already have in mind.

Use it when:

- People know their answer before they open it (country, language, month) and there are 6 options or more.
- It's a filter above a table or chart, even with only a few options. Filters can allow several choices, with checkboxes.

| Don't use it when | Use instead |
| --- | --- |
| People need to compare the options before choosing, however many there are | List Item |
| An option needs a line of explanation | List Item |
| A form question has 2 to 5 options | List Item |
| It's a setting that is on or off | Toggle |
| It starts an action, such as exporting | Button |
| People can type any answer | Form field |

Saving space is not a reason to use a dropdown in a form.

Do:

- When closed, use the same states, label and error rules as a form field. This applies to filters too.
- Once an option is chosen, use the Completed state. With nothing chosen, or "All", use the Enabled state.
- Point the arrow down when closed and up when open.

Don't:

- Never build a dropdown from the Button component.
- Never use green for the selected option in the open list.

Open list:

- White background, neutral80 border, 12px corners, primary20 options, neutral-variant95 line between options.
- Option on hover, or reached with the keyboard: neutral95 background, primary20 text.
- Selected option: secondary98 background, secondary30 text, with a tick. In a filter, use a checkbox in primary20 with a white tick instead.

### List Item

For rows in a list: options people choose from, things they can open, or information. It can have an icon on the left, a title and explanation, and something on the right.

| On the right | Use it for | What's clickable |
| --- | --- | --- |
| Radio button | Choosing one option | The whole row |
| Checkbox | Choosing several options | The whole row |
| Arrow | Opening something | The whole row |
| Text | Information, such as the amount in a summary | Nothing |
| Text with an arrow | Information that also opens something, such as a donation | The whole row |
| Button | An action for that row, such as Edit. A small Secondary button by default, or a Text button when the design shows one | Only the button |

For choices, there are two versions:

| Version | What it shows | Use it for |
| --- | --- | --- |
| Full | Title and explanation, with an icon if it helps | Important choices, or options that need explaining |
| Compact | Only the title | Small settings with short, clear options, such as the envelope window |

Use it when:

- People need to compare the options before choosing.
- An option needs a line of explanation.
- A form question has 2 to 5 options.
- You're not sure whether to use this or a dropdown.
- You show a summary, or a list of things people can open.

| Don't use it when | Use instead |
| --- | --- |
| People already know their answer and there are 6 options or more | Dropdown |
| It's a filter above a table or chart | Dropdown |
| It's a setting that is on or off | Toggle |
| People accept terms and conditions, or select rows in a table | Checkbox |

Do:

- Use List Item whenever people need to choose with radio buttons.
- Follow the design for what to show. Every row needs a title, an explanation, or both. The icon and the right side are optional.
- When people choose an option, make the whole row clickable, not only the radio button or checkbox.
- Keep the explanation to one line.
- Never make one option look better than another.
- For choices, keep it a real radio group in the code (or a checkbox group for several options), so it works with a keyboard and screen reader.

Don't:

- Don't use radio buttons when people can choose several options, and never mix radio buttons and checkboxes in one list.
- Never show an arrow or a hover effect on a row that only shows information.
- If `ListItem` can't do what you need in the code yet, stop and ask. Don't make your own version, and don't show the chosen row with only a background colour.

Colours: title primary20 (16px SemiBold), explanation neutral50 (14px Regular), text on the right neutral30, radio button outline `opacity/primary50` (the Figma name, not the same as primary50), selected radio button primary20 with a white dot, selected checkbox primary20 with a white tick, line under each row neutral-variant95. On hover, rows people can click get a neutral95 background. Disabled rows use neutral60 for the icon, text and a selected radio button or checkbox, and hide the arrow.

---

# Part 2: Givt dashboard

Mainly used on desktop. Only what you need to know on top of the shared rules.

## Use the existing components

They're in `src/components/ui/`, including `button.tsx`, `input.tsx`, `select.tsx`, `multi-select.tsx` and `ListItem.tsx`.

## Names that are different in code

Most colours use their Figma name with a dash, such as `text-error-40` or `bg-secondary-20`. These are different:

| Figma | In code |
| --- | --- |
| neutral-variant40, for helper text | `text-muted-foreground` |
| neutral-variant90, for borders | `border-border` |
| neutral98, for the page background | `bg-background` |
| neutral100, for dropdowns, menus and tooltips | `bg-popover` |
| neutral-variant95, for a subtle fill | `bg-muted` |
| neutral-variant98, for the sidebar | `bg-sidebar` |

These six are the only general names you can use. Don't use the others, such as `accent`, `destructive` or `success`, or any other `-foreground` version. Don't use default Tailwind colours either, such as `text-gray-500`.

## Watch out for

- Text styles are called `typography-*`, such as `typography-body-medium`. They already set the colour, so don't add a colour class that repeats it.
- If body text isn't neutral30 yet, leave it. It gets fixed once, in the text style itself.
- For error messages under a field, use `typography-body-small text-error-40`. Don't use `FormMessage` from `form.tsx`, because it has the old style.
