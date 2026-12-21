# Changelog

All notable changes to X: Hide Quote Posts are documented here.

## 1.10.1 — 2026-12-21

- Moved to [roko-tech/x-userscripts](https://github.com/roko-tech/x-userscripts), with the other X scripts. Installed copies now check that repository for updates. No change in behavior.

## 1.10.0 — 2026-12-21

- Works again after X's redesign, which removed the page markup the script relied on. Quote posts in For You collapse again, the two icons are back next to the For you / Following tabs, and posts you scrolled past are hidden again.
- J / K now move past hidden quote posts and seen posts in a single press, in both directions. On the redesigned site, X would otherwise get stuck on a hidden post.
- Repeated posts are spotted again: X now loads the timeline with `fetch` and a new data format.
- The "Who to follow" removal is not ported: its detection matches nothing on the redesigned site, and X's new Home feed showed no such block while this release was tested.
- Only X's redesigned layout is supported. 1.9.0 still covers the earlier layout.

## 1.9.0 — 2026-11-05

- With the eye icon on, a post X sends again after you already scrolled past it is hidden right away at its new spot, instead of showing a second time in the same visit. X does this by re-sending the same post in a later page of the For You feed.
- To spot these, the script reads X's Home timeline responses in the page without changing them.

## 1.8.0 — 2026-11-05

- New eye icon (off by default) that hides posts you already scrolled past, on both Home tabs. Posts you scroll past are hidden completely from your next page load, so nothing moves while you scroll. They're remembered for 7 days, up to 5,000 posts.
- J / K and Tab skip the hidden seen posts.
- Both header icons now share one design; the quote icon looks the same as before.

## 1.7.0 — 2026-11-05

- Removes the "Who to follow" block from the Home feed, on both tabs. The sidebar box is unchanged, and the quote icon doesn't affect it.
- J / K and Tab skip the removed block, so it doesn't leave invisible stops.
- J / K also press past a stop X can't focus right after a hidden post, instead of stalling there.

## 1.6.0 — 2026-11-05

- Changed the placeholder to a slim 20 px line in X's own font. It was 52 px and rendered in Times New Roman.
- The toggle now applies to every open X tab, not just the one you clicked in.
- Tab and Shift+Tab now skip hidden posts.
- Fixed hidden posts briefly expanding to full size when X re-rendered them, for example when J / K focused them.
- Fixed a self-quote being hidden when the quoted post itself quotes someone else.

## 1.5.0 — 2026-11-05

Initial public release.

- Hides cross-author quote posts in the For You feed behind a fixed 52 px placeholder.
- Keeps original posts, reposts, self-quotes, and direct video-link embeds visible.
- Adds a toggle icon next to the For you / Following tabs that only appears on For You and remembers its state.
- Makes the J / K keyboard shortcuts skip hidden posts.
