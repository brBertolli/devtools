# DevTools

**English** | [Português](README.pt-BR.md)

A guide for adding a small, local-only DevTools menu to any web project. It works with any
language, framework, or visual identity.

A discreet tab sits low on the right edge of every page. On hover, a menu with up to 5
items stretches out from it. The items lead to a Development Hub, with tools such as a
style guide, drafts, and test notifications.

![DevTools menu open from its tab](example/images/en/02-menu.png)

At the end of the menu, a link leads from the official page to its draft, and from the draft
to the official page. The link appears only when there is a matching page.

Drafts can also have a settings panel on the left edge. It changes the page's device, theme,
layout, data, and variation, while the panel itself stays the same size.

![Draft settings panel open on the left edge](example/images/en/05-draft.png)

This repository contains a guide and a working example. It is not a package to install: you
build the DevTools in your project by following the rules in the guide.

## When it appears

| Project | Local environment | Signed-in user | DevTools |
|---|---|---|---|
| With login | Yes | Yes | Available |
| With login | Yes | No | Unavailable |
| Without login | Yes | Not applicable | Available |
| Any | No | Any | Does not exist |

> [!IMPORTANT]
> Hiding the icon does not protect the Hub. The server must check access on every Hub
> route. Static sites must leave the DevTools and the Hub out of the published version.

## Get started

1. Download or clone this repository.
2. Open `example/devtools.html` in your browser. It needs no installation or internet
   connection.
3. Read the [guide](devtools.md) and follow
   [Adapting it to a project](devtools.md#adapting-it-to-a-project).
4. Use the [checklist](devtools.md#checklist) to review the result.

The example has no server. It shows how the DevTools behaves, but it does not implement the
security required by the guide.

## What's included

| Content | English | Portuguese |
|---|---|---|
| Guide | [devtools.md](devtools.md) | [devtools.pt-BR.md](devtools.pt-BR.md) |
| Working example | [devtools.html](example/devtools.html) | [devtools.pt-BR.html](example/devtools.pt-BR.html) |
| Screenshots | [images/en](example/images/en) | [images/pt-BR](example/images/pt-BR) |

On GitHub, the example links show the source code. To see the example working, open the
downloaded file in your browser.

## License

Available under the [MIT License](LICENSE). You can use, modify, and distribute this
material. Include the copyright and license notice in all copies or substantial portions.
