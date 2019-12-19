One of the biggest problems with Coub is the lack of an up-to-date API documentation. This page is supposed to summarize my experiences with Coub's API, which aren't documented elsewhere.

***

**WORK IN PROGRESS**

***

## Question of the day

What is the difference between **api/v2/timeline/explore/COMMUNITY** and **api/v2/timeline/community/COMMUNITY**?

## Stories

Completely missing from the official API documentation.

#### Undocumented endpoints

* /api/v2/stories/featured -> list of popular stories featured on Coub's start page
* /api/v2/stories/*id* -> response JSON for a single story

The featured list is similar to timelines (stories -> *index* -> id to get story IDs). Stories themselves list all included coubs in story_coubs.

## Channels

#### Undocumented endpoints

* /api/v2/channels/featured_channels -> list of popular channels featured on Coub's start page

Featured list accepts up to 30 channels per page (which is also the default).

## Timeline exploring

Timeline exploring covers coub.com/random and coub.com/community/featured (default sort is recent; also accepts top_of_the_month and undervalued) and coub.com/community/coub_of_the_day (default sort is recent; also accepts top and views_count).

## Coub Picks

Just an official channel that reposts popular coubs.

## Misc.

#### Undocumented endpoints

* /api/v2/timeline/subscriptions/monthly -> coub.com/hot (monthly can be replaced with daily, weekly, quarter or half)
* /api/v2/timeline/subscriptions/rising -> coub.com/rising
* /api/v2/timeline/subscriptions/fresh -> coub.com/fresh
* /api/v2/timeline/community/*community*/monthly -> coub.com/community/*community*  (monthly can be replaced with daily, weekly, quarter or half)
* /api/v2/timeline/community/*community*/rising -> coub.com/community/*community*/rising
* /api/v2/timeline/community/*community*/fresh -> coub.com/community/*community*/fresh
* /api/v2/timeline/community/*community*/fresh?order_by=likes_count -> coub.com/community/*community*/top
* /api/v2/timeline/community/*community*/fresh?order_by=views_count -> coub.com/community/*community*/views

A few less important endpoints

* /api/v2/weekly_digests/*number*/coubs (number being the number of the week; seems like they started counting at some point and just increase the count)
* /api/v2/best (show all available years and the endpoints for their tabs)