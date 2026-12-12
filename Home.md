**Dearth** is a family command center for wall-mounted touchscreens: a shared
calendar, meals and recipes, chores and rewards, a Toybox for toddlers, photos
and weather. It runs on your own network, keeps working offline, and is fast
on an inexpensive Android photo frame.

![Home on a 27-inch landscape wall display](https://github.com/robertzas/dearth/raw/main/docs/images/home-wall-l.png)

This wiki is the guide for setting it up and running it. The
[README](https://github.com/robertzas/dearth#readme) has the overview, and
[releases](https://github.com/robertzas/dearth/releases/latest) has the downloads.

## Start here

| If you want to… | Read |
|---|---|
| See what it does, screen by screen | [Features](Features) |
| Try it on one device: the demo, a kid's offline Toybox, or a whole household with no server | [Try Dearth](Try-Dearth) |
| Run it for the whole house | [Install the Hub](Install-the-Hub), then [Hub configuration](Hub-configuration) |
| Keep the family's data safe | [Backups](Backups) |
| Keep the Hub and the apps up to date | [Updating](Updating) |
| Show Google calendars, tasks and photos | [Google Calendar](Google-Calendar) |
| Pop up the door camera when the doorbell rings | [Home Assistant doorbell](Home-Assistant-doorbell) |
| Turn an Android tablet or photo frame into a wall display | [Wall display](Wall-display) |
| Build it yourself, or fork it | [Building from source](Building-from-source) |

## How it fits together

A small server, the **Hub**, keeps the household's data, syncs every screen
and talks to outside services (weather, Google, recipe sites, Home
Assistant). Each display keeps a full copy of the household, so it renders
from local data and keeps working when the Hub or the internet is down,
catching up when they come back. Nothing goes to a vendor cloud and there is
no subscription.

Without a Hub, a single device can run the Hub inside the app
([on its own](Try-Dearth#on-its-own-no-hub)) and move to a real Hub later with all its data.
