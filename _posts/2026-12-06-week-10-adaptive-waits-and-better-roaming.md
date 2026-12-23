---
layout: post
title: "No Fixed Timers: Adaptive Waits and Better Roaming"
week: 10
date: 2026-12-06
date_range: "November 30 – December 6, 2026"
summary: "Replacing fixed sleeps with waits that end on real events or stretch with server speed, a rate limiter for capability requests, and roaming that follows paths and stops at real points of interest."
---

## Why Fixed Timers Hurt

A fixed wait is a guess. If the server is fast, I waste time; if it's slow, I move on before the thing I'm waiting for has happened. On November 30 I started a series of changes to remove avoidable fixed timers.

- A **server pace** measure tracks how quickly the simulator is responding, and a guard flags new fixed timers.
- Login and logout waits end on events or stretch with server speed.
- Outfit and attachment waits end when the item actually appears.
- Teleport, region restart, and crossing waits end on the event or stretch with server speed.
- Sitting, seat adjustment, and the roam avatar wait react to the actual state.
- Backlog passes converted profile, upload, payment, offline IM, inventory, group, and mute waits to read back until the change shows, and did the same for walking, doors, wandering, roaming, HUD, and voice waits.

Timers that truly must stay got random jitter, so repeated actions don't line up in lockstep, and the guard flags unjittered ones.

Login also learned to adapt to slow servers, pacing attachments, re-sending after a stall, and adjusting a head-HUD preparation deadline.

## Capability Rate Limiting

Second Life capability requests can be throttled. A **caps rate limiter** added separate lanes — including an event-queue lane and a priority lane — with prefix classification and per-lane limits.

## Roaming Gets Smarter

Roaming improved in a batch: stall and hill fixes, wall clearance, real points of interest, and stops spread across a criss-cross pattern. I ported the viewer's autopilot behavior, accounted for plants and turned object footprints, and used longer legs. Live tests added border holds, region stats, crowds, parcel access checks, and a start report.

Stops now happen only near a point of interest, 1.5 to 4 meters away and outside the object, and I never walk into a person. Later roaming learned to prefer paths, skip invisible seats, walk around objects, drop invisible points of interest, stop on the near side, and back off walls. Vendors became normal stops again, and fixes from a retest improved doors, sight lines, and handling followers.

The login veil also got a logout retry and fallback, and login holds the body and re-sends cover items when needed.

## How We Built It: Rules Enforced by Guards

The fixed-timer cleanup came with a guard that flags new fixed timers, and later flags unjittered ones too. Turning a lesson into an automated check means it doesn't depend on anyone remembering it — a pattern that carried into later process rules.

## What's Next

Next week focused on appearance swaps, region borders, and reading HUDs.
