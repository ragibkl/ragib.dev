---
title: "An iPhone app without an iPhone"
description: "Bringing simplesolat to the App Store without owning an iPhone or a Mac: what iOS doesn't let a prayer times app do, testing on an old iPad and friends' phones, screenshots on GitHub's Macs, sixteen days waiting for Apple, and what only a real iPhone would have caught."
date: 2026-11-30T05:56:00Z
draft: false
tags: [simplesolat, ios, expo, claude-code]
---

*A follow-up to [the simplesolat series](/writing/why-i-built-a-prayer-times-app/)
and [a website for it](/writing/a-website-for-a-prayer-times-app/).*

For most of its life, [simplesolat](https://simplesolat.com) was an Android
app. When I wrote about [testing it on a real phone](/writing/from-a-crash-email-to-a-real-phone/),
I ended with: "I don't have an iPhone, only an old iPad, and I haven't worked
out how to do the same for iOS yet."

The next day, 3 October, I asked Claude Code a simple question: "Can we port
simplesolat to iOS?"

It had been coming for a while. People had asked for an iPhone version.
Friends and family on iPhones couldn't use it. And I already had an Apple
developer account, from putting GibTalk on the App Store, so the paperwork was
done.

The app is built with Expo, so the screens would mostly just work. The hard
part was everything that happens when the app isn't open. And I still didn't
have an iPhone, or a Mac.

## What iOS won't let you do

On Android, simplesolat works quietly in the background. A job wakes up now
and then, works out your zone, schedules the day's reminders, and redraws the
widget. You rarely need to open the app at all.

iOS doesn't allow that kind of freedom, so each piece needed a different
approach.

**Reminders.** An iOS app can only keep 64 notifications scheduled at a time.
With five prayers a day, that's about twelve days. So the app schedules as
many days ahead as fit, and after the last one, a gentle reminder to open
simplesolat, so it can schedule the next batch.

**Widgets.** An iOS widget doesn't run code when it's shown. The app hands
iOS a timeline of what the widget should show and when, and iOS renders every
entry ahead of time, within a strict CPU budget. Our first widget had 40 days
of entries. On my iPad it stopped updating properly, and the crash report
said it had run out of CPU. Three days of entries fit comfortably, and the app
tops it up whenever it runs.

**Travel.** Android can check your location in the background. iOS can do
something better suited to a prayer times app: a geofence, an invisible circle
around where you are. With the "Always" location permission, iOS wakes the
app when you leave the circle, even if it's closed, and the app updates your
zone, your reminders and the widget. It barely uses any battery.

## Testing without an iPhone

The builds happen in Expo's cloud, so there was no need for a Mac to compile
anything. The test builds go out through TestFlight, Apple's beta app. The one
step that needed me was signing in to Apple the first time, to set up the
app's signing. I did that from my phone, in the workspace's terminal, with an
SMS code.

I tested on an iPad Air. The first real check came overnight: I woke up to a
Fajr reminder on the iPad, on time, with the app closed. Scheduling ahead
worked.

For iPhones, I asked people. My brother-in-law tried an early build. A friend
went through it properly and sent screenshots, which caught things I'd never
have seen on an iPad: text misaligned at the largest font size, and odd
spacing in the times. Each round, Claude Code fixed what they found, built a
new version, and sent it out again. By the time it was ready, it was on its
seventeenth build.

I did ask whether I should buy a second-hand iPhone. The honest answer was
that it would be for me, not for Claude Code. An iPhone has nothing like
Android's wireless debugging. Automating one needs a Mac running Apple's
tools. So Claude Code could test my Android phone itself, but an iPhone would
only ever be something I tapped through by hand.

## Screenshots without a Mac

The App Store wants screenshots at exact sizes, for the largest iPhone and
iPad. Without either device, that meant a simulator, and a simulator needs a
Mac.

GitHub has Macs. For public repositories, its macOS runners are free. They
don't build the releases; those still come from Expo. They're for testing.
Claude Code wrote a workflow that compiles a copy of simplesolat for the
simulator, installs it on a simulated iPhone 17 Pro Max and iPad Pro, sets the location
to Kuala Lumpur and the clock to 9:41, and walks through the app with
[Maestro](https://maestro.dev), taking screenshots in light and dark.

The widget was the awkward one. The widget gallery is invisible to automation
tools, and on the iPad, Maestro hung as soon as it opened. So the workflow
skips the gallery. It writes the home screen's layout file directly, with the
widget already in place, while the simulator is shut down, then starts it up
again.

Each run takes 20 to 40 minutes, so it's slow to iterate on. But it's free,
it's repeatable, and it doubles as an automated test that the app actually
opens on iOS. To get Fajr highlighted in the screenshots, we ran it at Fajr.

## Sixteen days

The first version was submitted to the App Store on 5 October. Apple usually
reviews an app within a day or two.

Then nothing happened. GibTalk's updates went in and out of review in the
meantime. On the eighth day, I asked Apple for an expedited review. Still
nothing.

On 20 October, it was approved. After sixteen days of waiting, the review
itself took a few hours. simplesolat went on sale at 10:35 that night, and
the next version, with a redesigned widget, followed the day after.

## Since then

I shared it on LinkedIn, Facebook and Threads, and people started to download
it, many of them from links passed around on WhatsApp. Someone had asked,
months earlier, under a post about simplesolat, whether it worked on iPhone.
Now there was an answer.

About 150 iPhones have downloaded it since, most in Malaysia, and a growing
number in Brunei. It's been updated about once a week, and each update goes
out to both stores. Among them: whole countries kept offline for travelling,
Bahasa Melayu, and better zone fixes near borders.

## What I couldn't test

Then, in November, the same friends from work told me about two problems.

The widget sometimes showed yesterday's Isha in the morning. Remember the
three days of entries, the most the CPU budget allowed? If the app doesn't
get to run for three days, iOS just keeps showing the last entry. And iOS
rarely lets an app run in the background, so on a phone where nobody opens
simplesolat, three days pass quickly.

The travel geofence wasn't working reliably either. The zone only changed
when the app was opened.

Neither showed up in testing, and I don't think either could have. They only
appear after days of ordinary use, on a phone in someone's pocket. A
simulator on GitHub's Macs can't show you that, and neither can a friend
trying a test build for an afternoon.

The next update had an honest stopgap: when the widget runs out of entries,
it says "Open simplesolat to update the prayer times", instead of showing
yesterday. The real fix is planned, and it needs proper testing on a real
iPhone, over days.

So not having an iPhone is a real gap, and I need to close it. I'm looking
at getting one.

Still, I got much further than I expected without one. Expo's cloud builds
every version, so I never needed a Mac to compile anything. GitHub's free Mac
runners do the rest: they run the app in a simulator, check that it opens,
and take the App Store screenshots. With those, an iPad, friends willing to
test, and a lot of waiting, I could ship an iPhone app without an iPhone. But a simulator can't carry a phone around
for a week. Making simplesolat work as quietly on iOS as it does on Android
will take a real iPhone, used every day.
