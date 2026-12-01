# DevTools

**English** | [Português](devtools.pt-BR.md)

A guide for adding DevTools to any web project. It defines when the DevTools appears, how
it behaves, and which tools it can offer. It does not depend on a language, framework, or
visual identity.

To see the result, open the [working example](example/devtools.html) in your browser. It
needs no installation or internet connection.

## How to use this guide

1. Copy this guide, the `example/` folder, and the `LICENSE` file into the same folder in
   your project's documentation. This keeps the example links and images working. If you
   copy only one language, remove the link to the other one at the top of the guide.
2. Follow the steps in [Adapting it to a project](#adapting-it-to-a-project).
3. Record your project's choices in another file and keep this guide generic.

Each rule has one of these levels:

- **Required:** part of the DevTools in every project.
- **Recommended:** the default. A project can change it if it records the reason.
- **Optional:** depends on the project's needs.

## Overview

The DevTools gives quick access to development resources without getting in the way of the
page. It has three parts:

| Part | What it does |
|---|---|
| **Icon** | A discreet tab low on the right edge |
| **Menu** | A panel that stretches out from the tab on hover and has up to 5 items |
| **Development Hub** | A page that brings the tools together |

![Discreet icon low on the right edge of an ordinary page](example/images/en/01-icon.png)

## When the DevTools appears

The conditions below are **required**:

1. The project is in the local environment.
2. The user is signed in, **if the project has login**.

In projects with login, both conditions apply together. In projects without login, such as
a company website, the local environment is enough.

| Project | Local environment | Signed-in user | Icon | Hub routes |
|---|---|---|---|---|
| With login | Yes | Yes | Appears | Open |
| With login | Yes | No | Does not appear | Do not open |
| Without login | Yes | Not applicable | Appears | Open |
| Any | No | Any | Does not exist | Do not exist |

| Rule | Level |
|---|---|
| In projects with login, any signed-in user has access, with no permission checks | Required |
| Access continues when a user enters another user's account, if the project has this feature | Required |
| The icon appears on every page, including public pages, drafts, and the Hub | Required |
| Only an explicit server setting identifies the local environment | Recommended |
| If that setting is missing or invalid, the DevTools is unavailable | Recommended |

If the project has login, public pages also require the user to be signed in to show the
icon.

### How to identify the local environment

Use a server setting, such as `APP_ENV=local`. Do not rely only on the address in the
browser: a project may use `localhost`, `127.0.0.1`, a subdomain, or a development domain,
and all of them may point to the local environment.

Do not rely only on the build type either. A production build can run on a local machine,
and a development build can be published by mistake.

### What counts as a project with login

If any part of the project has login, it is a **project with login**. For example, a public
website with an admin area requires the user to be signed in to show the DevTools on any
page. **(Recommended)**

The project type is a fixed setting. Do not treat a missing session as proof that the
project has no login, because that would give access to people who have not signed in yet.
**(Recommended)**

## Security

Because there are no permission checks, the local environment and authentication are the
only barriers. In projects without login, **the local environment is the only barrier**.
Hiding the icon in the browser **does not protect** the routes.

A static site has no application server to check access. In this case, include the DevTools
and the Hub only in the development server and leave both out of the published version.
These files must not be sent to the public server, even if they are hidden.

| Rule | Level |
|---|---|
| The server checks the project's conditions on every Hub route, including routes that perform actions | Required, except for static sites |
| For static sites, the published version does not include the DevTools or the Hub | Required |
| The server tells the page whether the DevTools is available, and the browser does not decide on its own | Required, except for static sites |
| Hub routes are registered only in the local environment; elsewhere, the address returns 404 | Recommended |
| In projects with login, a Hub page takes users who are not signed in to the sign-in page | Recommended |
| Deployment fails if the target server is configured as local | Recommended, especially for projects without login |
| In projects without login, the local server accepts connections only from the same machine | Recommended |
| No tool shows passwords, tokens, keys, or environment variables | Recommended |
| The local environment uses fictional data, with no copies of real data | Recommended |
| Supporting services, such as the test mailbox, accept connections only from the local machine | Recommended |

In projects with login, a tool that lets someone sign in as another user without a password
works before authentication. It goes against the second condition and is not part of this
guide.

## Icon

| Rule | Level |
|---|---|
| Sits discreetly on the right edge of the page | Required |
| Sits in the lower part of the screen, not halfway down | Required |
| Has a name that screen readers can announce | Recommended |
| Uses the `</>` symbol | Recommended |
| Its bottom sits 20% above the bottom edge, or 4/5 of the way down the screen | Recommended |
| It is a 32 × 24 px tab against the edge, with rounded left corners | Recommended |
| Uses neutral colors and 50% opacity at rest | Recommended |
| Is fully visible on focus or when the menu is open | Recommended |
| Sits below modals and drawers | Recommended |
| Does not cover buttons or important content | Recommended |
| Does not appear in print | Recommended |

If the icon covers something important, adjust its height but keep it in the lower part of
the screen. On narrow screens, you can also increase the side margin of the content.

## Menu

![Menu open from the tab, with four items](example/images/en/02-menu.png)

### Content

| Rule | Level |
|---|---|
| Has up to 5 items | Required |
| Leads to the Development Hub and its tools | Required |
| The Hub's Home page takes the first position | Recommended |
| An item appears only when its page exists | Recommended |
| The item for the current page is highlighted | Recommended |
| When there are 5 items, a new tool goes only in the Hub or replaces a menu item | Recommended |

Suggested list, which changes according to the project's tools:

| Position | Item | Suggested route |
|---|---|---|
| 1 | Home | `/dev` |
| 2 | Style Guide | `/dev/styleguide` |
| 3 | Drafts | `/dev/drafts` |
| 4 | Communication | `/dev/communication` |
| 5 | Open | Defined by the project |

Adapt the names and routes to the project's language and conventions.

### Current page link

The menu ends with a link between the official page and its draft. Its text is the official
page's route, such as `/orders`, followed by an icon.

| Open page | Where the link leads | Icon |
|---|---|---|
| Official, with a draft | Draft of the same page | Pencil |
| Draft, with an official page | Official page | Arrow |
| No matching page | The link does not appear | — |

| Rule | Level |
|---|---|
| The link sits at the end of the menu, after the items | Required |
| Its text is the official page's route in both directions | Recommended |
| The screen reader name and tooltip say whether the link opens the draft or the official page | Recommended |
| The server provides the matching page, and the browser does not guess the address | Recommended |
| The link keeps route parameters, such as the number in `/orders/123`, but not the query string or fragment | Recommended |
| A long route is cut off with an ellipsis | Recommended |

This link changes with the page and **does not count** toward the 5-item limit. In projects
with login, it also appears only to signed-in users. This means that someone who has not
signed in yet does not see the link on the sign-in page.

### Behavior

Opening on hover is **required**. The other behaviors are **recommended**:

| Action | Result |
|---|---|
| Hover over the icon | Opens the menu, and the tab slides with it |
| Move the pointer from the icon to the items | Keeps the menu open |
| Move the pointer away from the DevTools | Closes after 200 ms, unless the menu is pinned or one of its items has focus |
| Click the icon | Pins the menu open; if it is already pinned, closes it |
| Click the panel while it is opening | Pins the menu open without triggering any item |
| Tap the icon | Works like a click, without relying on hover |
| Press Enter or Space on the icon | Works like a click |
| Press Tab while the menu is open | Moves through the items in order |
| Move focus out of the DevTools | Closes the menu |
| Press Esc | Closes the menu; if focus was in the DevTools, it returns to the icon |
| Click or tap outside | Closes the menu |
| Choose an item | Opens the page and closes the menu |

### Opening and closing

The tab and the panel work as a single piece. These rules are **recommended**:

1. **Closed:** the panel is clipped behind the tab. It is not visible, cannot receive
   clicks or focus, and does not block the page.
2. **Opening:** the clip stretches left and up over 320 ms. The bottom and right edges of
   the panel stay in place.
3. **Tab:** slides left with the panel over 280 ms. It stops just outside the bottom-left
   corner, which is square so that the tab and the panel look like a single block.
4. **Content:** starts to appear after 200 ms. The title enters first, and the list follows
   50 ms later.
5. **Closing:** the content disappears first, over 100 ms. Then the panel goes back behind
   the tab over 200 ms. The tab starts moving back after 60 ms and takes 280 ms.

Opening uses the `cubic-bezier(0.2, 0.8, 0.2, 1)` curve, which starts fast and ends gently.

![Opening stages: tab at rest, panel stretching, and content appearing](example/images/en/08-opening.png)

**Prevent accidental clicks.** The tab moves as the menu opens, so a menu item can end up
under the pointer. For this reason, items accept clicks only after 320 ms, when the panel
finishes opening. This wait applies even without animation and does not affect the
keyboard.

### Appearance

All the rules in this table are **recommended**:

| Feature | Default |
|---|---|
| Position | Against the right edge and aligned with the tab's initial bottom; grows upward |
| Panel width | 224 px, or less if the screen is narrow |
| Height | Follows the content and leaves at least 16 px free at the top of the screen; scrolls internally if it does not fit |
| Corners | Only the top-left corner is rounded |
| Items | At least 32 px high, with a neutral 16 px icon |
| Animation | Follows the stages above; turned off for people who prefer reduced motion |
| Themes | Follows the project's themes |
| Focus | Always visible |

![Menu open in the dark theme](example/images/en/03-menu-dark.png)

On narrow screens, the menu opens with a tap and stays within the screen width:

![Menu open on a phone screen](example/images/en/07-phone.png)

### Accessibility

These rules are **recommended**:

- The icon is a `<button>` with `aria-expanded` and `aria-controls`.
- The menu is a list of links inside a `<nav>`. Do not use `role="menu"`, which requires
  different keyboard behavior.
- When the menu is closed, its items cannot receive focus.
- The item for the current page uses `aria-current="page"`.
- Text has a contrast ratio of at least 4.5:1.

## Development Hub

![Hub with one card for each tool](example/images/en/04-hub.png)

| Rule | Level |
|---|---|
| Brings the project's development tools together | Required |
| Shows one card per tool, with its name and a sentence about what it does | Recommended |
| Each tool opens on its own page | Recommended |
| Services outside the project open in a new tab | Recommended |

### Tools

| Tool | Purpose | Level |
|---|---|---|
| Style Guide | Look up colors, components, and page patterns | Recommended |
| Drafts | Review pages before building them | Recommended |
| Error pages | See each error without having to cause it | Recommended |
| Test mailbox | Read emails sent during development | Recommended, if the project sends emails |
| Communication | Send test notifications | Optional |

The test mailbox can use a service such as Mailpit. The project can have other tools, as
long as each one has a [tool sheet](#tool-sheet).

### Style Guide

- Shows the project's real components, with their variants and states. **(Recommended)**
- Every new reusable component is added to the guide. **(Recommended)**

### Drafts

![Draft with the settings panel open high on the left and the DevTools collapsed low on the right](example/images/en/05-draft.png)

If the project has configurable drafts:

| Rule | Level |
|---|---|
| Draft settings are in a separate panel, with a different format from the DevTools | Required |
| The panel's icon sits high on the left edge | Required |
| The panel closes when you leave it | Required |
| Option lists have a maximum height and scroll internally | Required |
| The panel is always the same size; gray slots fill the places without an option | Required |
| On narrow screens, the desktop view is not available | Required |
| The DevTools icon remains visible in the draft | Required |
| The two panels have different symbols and positions and do not cover each other | Recommended |
| The draft uses fictional data and saves nothing to the system | Recommended |

#### Draft panel

The panel opens from a second icon that appears only in drafts. Sitting
high on the left edge and closing when you leave it are **required**. The exact height and
the other rules in this table are **recommended**:

| Feature | DevTools | Draft panel |
|---|---|---|
| Purpose | Go to the tools | Configure the open draft |
| Where it appears | On every page | Only in drafts |
| Side | Right | Left |
| Height | Low, with its bottom 20% above the bottom edge | High, with its top 20% below the top edge |
| Symbol | `</>` | Adjustment controls |
| How it opens | Hover, click, tap, or keyboard | Click, tap, or keyboard, but not hover |
| Opening direction | Left and up | Right and down |
| How it closes | When you leave it, unless it is pinned, or through the other actions in [Behavior](#behavior) | When you leave it or through the other actions below; it cannot be pinned |

The draft panel closes when:

- the pointer leaves it, after 200 ms; if the pointer comes back sooner, it stays open;
- the user clicks or taps outside it;
- keyboard focus moves outside it;
- the user clicks the icon, presses Esc, opens the DevTools, or leaves the draft.

Other behaviors:

- Clicking an option does not close the panel. Choices stay in effect after it closes.
- If the last action was on the keyboard and focus is in the panel, it stays open even if
  the pointer leaves. This keeps it from closing while someone types. If the last action
  was with the mouse, it closes on leave.
- Keep track of the last action. Do not rely only on `:focus-visible`: a text field has
  that state even when it is clicked with the mouse.
- If Esc closes the panel while focus is inside it, focus returns to the icon.
- Only one of the two panels is open at a time.
- Animation, width, and protection from accidental clicks follow the DevTools rules.

The open panel can cover the title or the start of the content. That area is visible again
when the panel closes.

#### Panel options

Groups appear in this order. The order and controls are **recommended**:

| Group | What it changes | Control |
|---|---|---|
| Device | Draft width: desktop or phone | Icons |
| Theme | Light or dark theme, only in the draft | Icons |
| Layout | Page structure | Searchable combobox |
| Data | Fictional content, such as a full, empty, loading, or failed list | Searchable combobox |
| Variations | Visual versions of the page | Vertical list |

Device and Theme sit side by side. Each icon has a tooltip and a screen reader name. The
project can add other groups. **(Optional)**

#### Fixed size and lists

The panel is the same size in all of the project's drafts, no matter how many options there
are. The height limit, internal scrolling, and gray slots are **required**. The measurements
and other details are **recommended**:

- The variations list has **5 slots** of 32 px, 4 px apart. The project can use 4, as long as
  every draft uses the same number.
- If there are too few options, gray slots complete the list. For example, 3 variations
  leave 2 gray slots. They cannot be clicked or focused, and screen readers ignore them.
- If there are more options than slots, the list scrolls internally. A number next to the
  group name shows the total number of options.
- When the panel opens, the list shows the chosen option.
- A long name is cut off with an ellipsis, and the tooltip shows the full name.
- A group without options stays in the panel. The combobox is disabled, with the text "No
  options in this draft", and the list shows only gray slots.
- The combobox list opens over the other groups without changing the panel's size. It shows
  up to 5 items at a time and scrolls internally.

With the measurements in this guide and one row of helpers, the panel is about 224 × 500 px.
Without helpers, it is about 468 px high. If the screen is too
short for it, the whole panel scrolls internally.

#### Combobox

![Data combobox filtering options while typing](example/images/en/09-draft-search.png)

These rules are **recommended**:

- The list is filtered with each letter. The search ignores case and accents.
- With no results, "No options found" appears, and the current choice does not change.
- The up and down arrow keys move through the list, and Enter chooses the highlighted item.
- The first Esc closes only the list. The second closes the panel.
- If the user leaves without choosing, the field shows the current option again.
- The list stays inside the panel. Do not use the browser's `<select>`: its list can open
  outside the panel and make it close during the choice.
- The field uses `role="combobox"`, and the list uses `role="listbox"` with `role="option"`
  items. `aria-expanded`, `aria-controls`, and `aria-activedescendant` keep screen readers
  informed.
- On touch screens, the field's text is at least 16 px. This prevents some browsers from
  zooming in when it is tapped.

#### Narrow screens

![Panel on a phone, with a gray slot in place of the desktop icon](example/images/en/10-draft-phone.png)

A phone is not wide enough to show the desktop view. Not offering this option on narrow
screens is **required**. The other details are **recommended**:

- Below **768 px** wide, the Desktop option does not appear, and the draft uses the phone
  view.
- The rule is based on the available width, not the type of device. This means it also
  applies to a narrow window on a computer.
- A gray slot takes the icon's place, and the panel keeps its size.
- The previous choice is kept. If there is enough width again, the option reappears with
  that choice. This also applies when the device is rotated or the window is resized.

#### Helpers

Helpers are custom shortcuts for testing the draft. They are **optional**: each system
defines its own, based on what its environment needs. A system can have none. In that case,
the helper row does not appear.

If there are helpers, these rules are **recommended**:

- They sit in a row at the **end of the panel**, after all the groups, **aligned to the
  right**.
- Each one is only a 16 px icon in a 28 × 28 px area, with no text, border, or background.
- Icons use a neutral color and stand out only on hover or focus.
- Each icon has a tooltip and a screen reader name, such as "Show toast".
- Helpers save nothing to the system.
- All of the project's drafts use the same helpers, to keep the panel's size.

The example has two helpers, only as an illustration:

- **Show toast:** shows a short test message on the screen.
- **Reset options:** returns to the draft's initial options.

Tests for emails, bell notifications, and other full notices belong in the Communication
tool.

### Error pages

- Shows the project's real error pages, such as 403, 404, 500, and 503. **(Recommended)**
- Showing a page does not require causing a system failure. **(Recommended)**

### Communication

![Communication after sending a global test notice](example/images/en/06-communication.png)

The tool sends test notifications immediately, without waiting for the real event. For
example, it shows an expiration notice even though nothing has expired. Include only the
types the project uses, such as on-screen messages, global notices, bell notifications,
emails, or phone notifications.

If the project adopts this tool, these rules are **recommended**:

- The notice appears only to the person who sent it.
- Emails always go to the test mailbox, never to a real address.
- Phone notifications go only to a test device.
- The content is fictional and labeled as a test.
- Sending a test does not change the data that would cause the real notice.

### Tool sheet

Before building a new tool, fill in this sheet in the project's file. **(Recommended)**

| Field | What to include |
|---|---|
| Name and goal | What the tool solves |
| Route | Where it opens |
| Data | Which data it uses and where it comes from |
| Actions | Whether it only reads or also changes something |
| Risks | What could go wrong and how to prevent it |
| Menu | Whether it takes one of the 5 positions |

Access is not part of the sheet, because every tool follows the same rule.

## Adapting it to a project

### 1. Connect the access conditions

Create a single check on the server and use the same result for the icon and the routes.
The logic is the same in any language:

```text
Project with login:     available = environment set to "local" AND user signed in
Project without login:  available = environment set to "local"
```

Use only the line that matches the project. If a project without login is going to add
login, change the check before publishing the new feature.

| Technology | Local environment | Authentication, if there is login |
|---|---|---|
| Laravel | `app()->environment('local')` | `auth` middleware |
| Next.js | A variable read only on the server, such as `APP_ENV === "local"` | Session checked on the server |
| Static site | DevTools included only in the development server | Not applicable |
| Other | An equivalent setting, read on the server | The project's session check |

In Next.js, do not rely only on `NODE_ENV`, because it describes the type of run or build.
Do not use a `NEXT_PUBLIC_` variable either, because it is available in the browser.

### 2. Register the Hub routes

Protect every route, including routes that receive actions. Check that the routes do not
exist outside the local environment. For a static site, also check that the DevTools and
Hub files are not in the published version.

### 3. Mount the DevTools only once

Place the component in the layout shared by every page. If there is more than one layout,
such as a public area and an admin area, include the DevTools in all of them without
repeating the icon. If the project has login, remove the icon when the user signs out,
without waiting for the page to reload.

### 4. Define the tools and the menu

Choose the Hub tools and up to 5 menu items. Use this structure as a reference:

```json
{
  "title": "Development",
  "maxItems": 5,
  "closeDelay": 200,
  "readyDelay": 320,
  "items": [
    { "label": "Home", "href": "/dev", "icon": "home" },
    { "label": "Style Guide", "href": "/dev/styleguide", "icon": "styles" },
    { "label": "Drafts", "href": "/dev/drafts", "icon": "drafts" },
    { "label": "Communication", "href": "/dev/communication", "icon": "message" }
  ],
  "pages": [
    { "path": "/orders", "official": "/orders", "draft": "/dev/drafts/orders" }
  ]
}
```

`closeDelay` is the wait before closing. `readyDelay` is the wait before items accept
clicks, and it must match `--dt-open`. Both values are in milliseconds.
`pages` connects each official page to its draft; send only the current page to the browser.

In the example, the draft panel settings are in `DRAFT`. `slots` sets the list slots,
`groups` sets the groups and options, `minWidth` sets an option's minimum width, and
`helpers` sets the helpers. If
`helpers` is empty, the helper row does not appear.

### 5. Apply the project's identity

In the example, the appearance uses `--dt-*` tokens. Connect each one to the equivalent
token in the project, for both the light and dark themes:

| Token | What it controls |
|---|---|
| `--dt-surface` | Icon and menu background |
| `--dt-text` | Main text |
| `--dt-muted` | Icon at rest and item icons |
| `--dt-border` | Borders |
| `--dt-hover` | Hover background |
| `--dt-focus` | Focus outline |
| `--dt-radius` | Corner radius |
| `--dt-font` | Font |
| `--dt-z` | DevTools layer, below modals and drawers |
| `--dt-bottom` | Distance from the bottom of the icon to the bottom edge of the screen |
| `--dt-tab-width` and `--dt-tab-height` | Icon size |
| `--dt-menu-width` | Menu panel width |
| `--dt-open` and `--dt-close` | Panel opening and closing duration |
| `--dt-ease` | Animation curve |

Reuse the project's components when they meet the rules in this guide.

### 6. Record the project's choices

Create another file, such as `devtools-project-name.md`, with:

- whether the project has login and the access conditions used in the code;
- the routes and menu items;
- the chosen tools and their sheets;
- the recommendations that changed and the reasons;
- open questions and the decision history.

## Checklist

### Required

- [ ] In projects with login, in the local environment, the icon appears on every page for
      any signed-in user.
- [ ] In projects with login, in the local environment, the icon does not appear and the
      Hub routes do not open for anyone who is not signed in.
- [ ] In projects without login, in the local environment, the icon appears on every page
      and the Hub routes open.
- [ ] Outside the local environment, the icon and the Hub routes do not exist.
- [ ] The server protects every Hub route, including routes that perform actions. For
      static sites, the published version does not include the DevTools or the Hub.
- [ ] If the project lets someone enter another user's account, the DevTools remains
      available.
- [ ] Hovering over the icon opens a menu with up to 5 items that leads to the Hub.
- [ ] The icon sits low on the right edge, not halfway down the screen.
- [ ] The menu ends with the link between the official page and its draft. Without a
      matching page, the link does not appear.
- [ ] If there are configurable drafts, their panel is separate, has a different format,
      opens from an icon high on the left edge, and closes when you leave it.
- [ ] The draft panel is always the same size, with few or many options.
- [ ] Lists have a maximum height and scroll internally, and gray slots fill any gaps.
- [ ] On narrow screens, the desktop view is not available.

### Recommended

- [ ] Automated tests cover the access combinations that apply to the project.
- [ ] Without the environment setting, the DevTools is unavailable.
- [ ] Deployment fails if the target server is configured as local.
- [ ] The menu works with a mouse, touch, and a keyboard.
- [ ] The tab and the panel open and close as a single piece.
- [ ] A quick click on the tab does not trigger a menu item.
- [ ] The closed panel does not block clicks on the page.
- [ ] The pointer can move from the icon to the items without closing the menu.
- [ ] If there are helpers, they are discreet icons, aligned right, at the end of the panel.
- [ ] The combobox filters while typing and works with a mouse, touch, and a keyboard.
- [ ] Clicking the combobox with the mouse does not stop the panel from closing on leave.
- [ ] The icon does not cover important content, including on phones.
- [ ] Themes, visible focus, and the reduced motion preference work.
- [ ] No test notification reaches real people.

## About the example

The [working example](example/devtools.html) shows the DevTools in a fictional application.
Everything is in a single file, and nothing is sent outside the page.

- **Demo controls:** the checkboxes at the top simulate the environment, the project type,
  and authentication. The lists next to them change the theme and the number of
  draft variations. These controls are not part of the DevTools and were hidden in the screenshots.
- **What to reuse:** the blocks marked **1. DEVTOOLS**, in the CSS and the JavaScript, are a
  reference for the component. The **2. DRAFT PANEL** blocks, plus the panel's HTML, are
  optional. The `--dt-*` colors for the dark theme are in block 3. Everything else is only
  for the demo.
- **Limitation:** the example has no server. It shows the behavior but **does not implement
  the security** required by this guide. It also uses addresses with `#` instead of real
  routes.
- **Test mailbox:** in the example, it is a simulated page that opens in the same tab.

The example and screenshots are also available in Portuguese. If the example changes,
update both versions and retake the screenshots in `example/images/`. If the example and
the text differ, follow the text.
