One of the biggest problems with Coub is the lack of an up-to-date API documentation. This page is supposed to summarize my experiences with Coub's API, which aren't documented elsewhere.

***

**WORK IN PROGRESS**

***

## Cheatsheet

This list is supposed to give a quick overview over all the API calls you can encounter on Coub's own website.

```
# Channels

https://coub.com/<channel>         -> /api/v2/timeline/channel/<channel>
https://coub.com/<channel>/coubs   -> /api/v2/timeline/channel/<channel>?type=simples
https://coub.com/<channel>/reposts -> /api/v2/timeline/channel/<channel>?type=recoubs
https://coub.com/<channel>/stories -> /api/v2/timeline/channel/<channel>?type=stories

# Channel sorting is done via a dropdown menu and applies to all of the previous URLs (adds order_by)

"Most recent" -> newest (default)
"Most liked"  -> likes_count
"Most viewed" -> views_count
"Oldest"      -> oldest
"Random"      -> random

# Tags

https://coub.com/tags/<tag>           -> /api/v2/timeline/tag/<tag>?order_by=newest_popular
https://coub.com/tags/spiderman/likes -> /api/v2/timeline/tag/<tag>?order_by=likes_count
https://coub.com/tags/spiderman/views -> /api/v2/timeline/tag/<tag>?order_by=views_count
https://coub.com/tags/spiderman/fresh -> /api/v2/timeline/tag/<tag>?order_by=newest
```

## Question of the day

What is the difference between **api/v2/timeline/explore/COMMUNITY** and **api/v2/timeline/community/COMMUNITY**?

## Undocumented

### Stories (completely missing from the documentation)

```
/api/v2/stories/featured -> list of popular stories featured on Coub's start page
/api/v2/stories/<id>     -> response JSON for a single story (lists coubs under story_coubs)
```

### Channels

```
/api/v2/channels/featured_channels -> list of popular channels featured on Coub's start page
# allows up to 30 items per page (the usual cap is 25)
```

### Timeline exploring

Timeline exploring covers coub.com/random and coub.com/community/featured (default sort is recent; also accepts top_of_the_month and undervalued) and coub.com/community/coub_of_the_day (default sort is recent; also accepts top and views_count).

### Coub Picks

Just an official channel that reposts popular coubs.

### Start page

```
/api/v2/timeline/subscriptions/monthly (monthly can be replaced with daily, weekly, quarter or half)
/api/v2/timeline/subscriptions/rising
/api/v2/timeline/subscriptions/fresh
```

### Communities

```
/api/v2/timeline/community/<community>/monthly (monthly can be replaced with daily, weekly, quarter or half)
/api/v2/timeline/community/<community>/rising
/api/v2/timeline/community/<community>/fresh
/api/v2/timeline/community/<community>/fresh?order_by=likes_count
/api/v2/timeline/community/<community>/fresh?order_by=views_count
```

### Misc.

```
/api/v2/weekly_digests/*number*/coubs (number being the number of the week; seems like they started counting at some point and just increase the count)
/api/v2/best (show all available years and the endpoints for their tabs)
```