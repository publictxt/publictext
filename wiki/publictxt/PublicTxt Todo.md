---
aliases:
  - PublicText Todo
tags:
  - publictxt
  - sticky
  - tasks
  - "#project"
---
[PublicTxt](PublicTxt.md) Tasks #publictxt #project 

#task-publictxt

## [PublicTxt Pages](projects/publictxt-pages/PublicTxt%20Pages.md)

### Features
- [x] Ratings filter by all rating pills 
- [x] Filter Pages by filename
- [x] Filter Tags by name
- [ ] [Custom schema](docs/schemas/Repo%20Layout%20Schema.md)
- [ ] [Subscribe to Tags via RSS](projects/publictxt-pages/Subscribe%20to%20Tags%20via%20RSS.md)
- [ ] [PublicTxt-Pages Process WikiLinks](PublicTxt-Pages%20Process%20WikiLinks.md)
- [x] Back-links feature
- [x] [PublicTxt-Pages Community Facets](PublicTxt-Pages%20Community%20Facets.md)
- [x] [PublicTxt Content Licensing](PublicTxt%20Content%20Licensing.md) - add License to footer
- [x] Sticky Tag

----
## [Obsidian Plugins for PublicTxt](projects/obsidian-plugins/Obsidian%20Plugins%20for%20PublicTxt.md)
- [x] [Obsidian Plugin Standard](Obsidian%20Plugin%20Standard) and a [Obsidian Plugin Template](../Projects/Obsidian%20Plugins/Obsidian%20Plugin%20Template.md)
- Possible [Obsidian PublicTxt Complete Plugin](projects/obsidian-plugins/Obsidian%20PublicTxt%20Complete%20Plugin.md)
	- can reuse UI in facets for Remote Check view (possibly)

## [Obsidian PublicTxt Facets Plugin](projects/obsidian-plugins/publictxt-facets/Obsidian%20PublicTxt%20Facets%20Plugin.md)

### Features
- [ ] [Facets Search across Remotes](projects/obsidian-plugins/Facets%20Search%20across%20Remotes.md)
- [ ] [Custom schema](docs/schemas/Repo%20Layout%20Schema.md)
- [ ] [PublicTxt Facets Community Features](PublicTxt%20Facets%20Community%20Features.md)
	- [ ] [PublicTxt Community Mirrors](PublicTxt%20Community%20Mirrors.md)
	- [ ] [PublicTxt Community Forks](PublicTxt%20Community%20Forks.md)


## [Obsidian Markdown Remotes Plugin](projects/obsidian-plugins/markdown-remotes/Obsidian%20Markdown%20Remotes%20Plugin.md)

### Fixes
- [x] [PublicTxt Remotes Convert and Match Links](PublicTxt%20Remotes%20Convert%20and%20Match%20Links.md) - done but needs fixing (?)
- [x] Handle narrow sidebar better - buttons get squished if anything is selected
- [x] Upstream font size doesn't match - so harder to compare than required

### Features
- [x] Check View Update UI/UX
- [x] Filter by filename . behind a button, with filter by Tag behind a button too
- [ ] [Custom schema](docs/schemas/Repo%20Layout%20Schema.md)
- [ ] Fork folder per remote
- [ ] Option to exclude remote's community folder
- [ ] Mirror/Fork all pages linked on a page
- [x] Select all changed Forks/Mirrors 
- [x] Collapse Check View Sections
- [x] Proper Diff Compares (?)
- [x] Preview Remote pages
- [x] Fork and Mirrors from local vaults can have [Obsidian](../Computer-Science/Software/Obsidian/Obsidian.md) links to the page in that vault
	- [ ] this will need [PublicTxt Pages](projects/publictxt-pages/PublicTxt%20Pages.md) ignore rule for this attribute - or we'll publish local folder details to web
- [ ] Remote Tag features
	- [x] Tag Filters
	- [x] Tag Subscriptions
	- [ ] Tag Ratings 
- [x] Check View - Filter by Forked/Mirrored
- [x] [PublicTxt Community Mirrors](PublicTxt%20Community%20Mirrors.md)
- [x] [PublicTxt Remotes Local Copies](projects/obsidian-plugins/markdown-remotes/PublicTxt%20Remotes%20Local%20Copies.md)
- [x] Check view: each remote a collapsible section; show all, scrollable; maybe a folder view
- [x] Fork update: update forks when changed upstream
- [x] Forks modal: allow creating a relative folder
- [ ] Push to Remotes 
	- Push to repos you have access to
	- create a Pull Request if you don't have access

### Refactor
- [ ] `src/ui/check-view.ts` is 324 lines, just over the ~300 guideline.
- [ ] `src/ui/keep-focus.ts` has a general name but only restores focus inside the tag filter.


# Archive

## PublicTxt-Pages
### Features:
- [x] PublicTxt-Pages Index pages by attribute
- [x] Title only to use H1 on first line of body
- [-] Convert pages with images and attachments into [Hugo Content Bundles](Hugo%20Content%20Bundles.md) - will fix Images
- [x] Add Categories
- [x] Sort by Year/Month/Type/Category
### Fixes
- [x] blog dates not working for some where perhaps date in title only and other cases
- [x] Created/Updated dates are wrong
- [x] Change back to .Date and .Lastmod (Hugo defaults)
