# Test fixtures

Trimmed copies of real post markup from X's For You feed, captured on 2026-12-21 after X's redesign. Only the elements and attributes the userscript reads are kept, along with X's own `tabindex` and `data-navigation-stop` markers. All text is removed, and account names and post IDs are replaced.

Most files are captured as-is. These were made by editing a captured file to cover a case not seen live:

| File | Derived from | Change |
| --- | --- | --- |
| `nested-self-quote.html` | `nested-quote.html` | Quoted author renamed to the post author |
| `video-embed-hovered.html` | `video-embed-status-link.html` | Link moved out of the player, as X's earlier layout did on hover |
| `pending.html` | `cross-quote.html` | The post's `data-href` removed |

`who-to-follow.html` holds the timeline rows of a real "Who to follow" block, captured on 2026-11-05 from X's earlier layout, between two simplified posts. X's redesigned feed showed no such block when the other fixtures were captured, so it has not been refreshed. The `id` attributes label the rows for the tests and are not X markup.

`home-timeline-page.json` is a hand-built, trimmed `HomeTimeline` response. Its paths for plain posts, quoted posts, posts in a `TweetWithVisibilityResults` wrapper, conversation modules, and reposts (`legacy.retweeted_status_results`) match real responses from 2026-12-21.

When X changes its markup, capture fresh copies the same way and rerun `npm test`.
