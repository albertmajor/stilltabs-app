# Data

- **[comparison.csv](comparison.csv)**: StillTabs and 19 other ways to block Reels and Shorts on iPhone, on 29 points, checked 5 December 2026. Every row lists the pages it was checked against in the `sources` column.
- **[stilltabs.json](stilltabs.json)**: StillTabs facts, the reasons it's different (each with a link to the evidence) and its limits. `comingInNextVersion` describes StillTabs 1.3.2, now with Apple for review and expected in the next few days (Instagram's Home or Latest feed, accounts kept separate); everything else describes the App Store version, 1.3.1.
- **[score-checks.json](score-checks.json)**: the 14 checks behind `pro_consumer_score`.

Written by the makers of StillTabs. "Not found" means we couldn't verify it from the app's own App Store page, website, privacy policy or terms, not that the answer is bad. If a cell is wrong, [open an issue](../../../issues) with a link and we'll fix it.

## Pro-consumer score

One point for each check an app passes. Checks we couldn't verify for an app are left out of its total, so missing information never counts against it (that's why some apps are scored out of 13). iPhone Screen Time is built into iOS and isn't scored.

| # | Check | Why it matters |
|---|---|---|
| 1 | Core blocking is free | The thing you installed it for shouldn't be behind a paywall |
| 2 | The strictest mode is free | People who need the most help shouldn't pay the most |
| 3 | No weekly plan | Weekly billing makes a big yearly price look small |
| 4 | No free trial that turns into a charge | Trials that convert are easy to forget |
| 5 | No ads or upsells | An attention app shouldn't sell your attention or keep pitching a paid plan |
| 6 | No "Data Used to Track You" on the App Store | Your data isn't combined with other companies' data for advertising |
| 7 | Analytics off by default, or none | You choose whether anything is sent |
| 8 | No advertising trackers on its website | Visiting the site shouldn't report you to ad networks |
| 9 | Privacy policy in English | You can read what happens to your data |
| 10 | Its own terms of service | You know your rights and the rules |
| 11 | No arbitration clause or class-action waiver | You keep your right to go to court |
| 12 | No account required | Nothing to sign up for, nothing to leak |
| 13 | Updated on the App Store in the last 90 days | Instagram and YouTube change often; an app that isn't maintained stops working |
| 14 | Runs on iOS 16.0 or earlier | Older iPhones aren't left out |

## Scores, 5 December 2026

| App | Score |
|---|---|
| **StillTabs** | **14/14** |
| FeedOff | 13/14 |
| Nope | 12/14 |
| Slowth | 12/14 |
| UNDOOMED | 10/14 |
| Fluid Friction | 10/14 |
| one sec | 9/13 |
| snowscroll | 9/14 |
| minulo | 8/14 |
| ScrollGuard | 8/14 |
| ScreenZen | 8/14 (7/14 from 6 December unless it updates) |
| LoomWeb | 7/14 |
| #blockit | 7/14 |
| Stillfeed | 6/14 |
| Dull | 6/14 |
| Sociano | 6/14 |
| Scroll Less | 5/14 |
| Opal | 4/14 |
| SocialLite | 3/14 |

How check 5 is judged: **No ads or upsells** means the app shows no ads and sells nothing inside it (no in-app purchases or subscriptions, tips included), so it never pitches a paid plan. We judge it from the App Store's In-App Purchases list, plus the app's description, website and privacy label for ads. The age rating's "Advertising" item is not used, because it also covers ads that Instagram and YouTube show themselves. Only StillTabs, FeedOff and Nope pass it. "Updated in the last 90 days" is measured to 5 December 2026.

The score measures how an app treats you, not how well it blocks. StillTabs is the only app that passes all 14. FeedOff, next with 13, has no terms of its own. Nope (12) sends usage statistics by default and needs iOS 17; it also covers only Instagram and YouTube ([StillTabs vs Nope](../compare/stilltabs-vs-nope.md)). Slowth (12) has no terms of its own and sells optional tips in the app, which unlock nothing. StillTabs is also the only app in the table that works as its own app with your DMs kept, Home Screen icons named after each platform (no Screen Time needed), every mode free and up to five accounts per platform.

## Columns

`app`, `how_it_works`, `platforms`, `keeps_dms`, `pro_consumer_score`, `account_required`, `core_blocking_free`, `strictest_mode_free`, `free_trial_converts`, `weekly_plan`, `cheapest_and_priciest_plan`, `ads_or_upsells`, `data_used_to_track_you`, `data_linked_to_you`, `in_app_analytics_default`, `website_ad_trackers`, `privacy_policy_in_english`, `own_terms_of_service`, `arbitration_or_class_waiver`, `refund_terms`, `permissions_needed`, `locks_or_changes_other_apps`, `home_screen_icons_named_after_platform`, `multiple_accounts_per_platform`, `last_app_store_update`, `min_ios`, `us_ratings`, `checked`, `sources`.

License: [CC BY 4.0](../LICENSE).
