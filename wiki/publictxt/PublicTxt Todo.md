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

## [PublicTxt-Pages](projects/publictxt-pages/PublicTxt-Pages.md)

### Features
- [x] Sticky Tag
- [ ] [PublicTxt-Pages Community Facets](PublicTxt-Pages%20Community%20Facets.md)
- [ ] [PublicTxt-Pages Process WikiLinks](PublicTxt-Pages%20Process%20WikiLinks.md)

----
## [Obsidian PublicTxt Facets Plugin](projects/obsidian-plugins/publictxt-facets/Obsidian-PublicTxt-Facets.md)

### Features
- [ ] [PublicTxt Facets Community Features](PublicTxt%20Facets%20Community%20Features.md)
	- [ ] [PublicTxt Community Mirrors](PublicTxt%20Community%20Mirrors.md)
	- [ ] [PublicTxt Community Forks](PublicTxt%20Community%20Forks.md)


## [Obsidian PublicTxt Remotes Plugin](projects/obsidian-plugins/publictxt-remotes/Obsidian-PublicTxt-Remotes.md)

### Fixes
- [x] [PublicTxt Remotes Convert and Match Links](PublicTxt%20Remotes%20Convert%20and%20Match%20Links.md) - done but needs fixing (?)
- [x] Handle narrow sidebar better - buttons get squished if anything is selected

### Features
- [ ] Remote Tag features
	- [x] Tag Filters
	- [x] Tag Subscriptions
	- [ ] Tag Ratings 
- [x] Check View - Filter by Forked/Mirrored
- [ ] Check View Update UI/UX
- [ ] Push to Remotes 
	- Push to repos you have access to
	- create a Pull Request if you don't have access
- [x] [PublicTxt Community Mirrors](PublicTxt%20Community%20Mirrors.md)
- [x] [PublicTxt Remotes Local Copies](projects/obsidian-plugins/publictxt-remotes/PublicTxt%20Remotes%20Local%20Copies.md)
- [x] Check view: each remote a collapsible section; show all, scrollable; maybe a folder view
- [x] Fork update: update forks when changed upstream
- [x] Forks modal: allow creating a relative folder


### Refactor
- [ ] `src/ui/check-view.ts` is 324 lines, just over the ~300 guideline.
- [ ] `src/ui/keep-focus.ts` has a general name but only restores focus inside the tag filter.


# Archive

## PublicTxt-Pages
### Features:
- [x] [PublicTxt-Pages Index pages by attribute](../../community/pwiki/01-projects/publictxt/projects/PublicTxt-Pages/PublicTxt-Pages%20Index%20pages%20by%20attribute.md) #task-publictxt 
- [x] Title only to use H1 on first line of body
- [-] Convert pages with images and attachments into [Hugo Content Bundles](Hugo%20Content%20Bundles.md) - will fix Images
- [x] Add Categories
- [x] Sort by Year/Month/Type/Category
### Fixes
- [x] blog dates not working for some where perhaps date in title only and other cases
- [x] Created/Updated dates are wrong
- [x] Change back to .Date and .Lastmod (Hugo defaults)
