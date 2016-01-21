# Pointer Pup

## Overview

Give us a dashboard to measure web platform feature adoption.

### Prior Art

- https://libscore.com/
- https://trends.builtwith.com/
- https://www.chromestatus.com/metrics/feature/popularity

## Primary Goals

- Measure adoption of progressive web apps technologies
- Understand which tools and services are used with progressive web apps

## Input

[Top one million websites ranked by Alexa](http://s3.amazonaws.com/alexa-static/top-1m.csv.zip) (based on the 1 month average Traffic Rank, updated daily)

## Method

1. Fetch index page
2. Static analysis on JavaScript

### Shortcomings

- Deferred loading of additional JavaScript that is not in initial payload

### User Agent

* *Firefox*
* *Fennec*
* Fallback *Mobile Chrome*?

## Probes

* Imports Push service providers (GoRoost, OneSignal, Mobify, etc)?
* Enforces *HTTPS*?
  * Declares *App Manifest*?
  * Registers *Service Worker*?
    * Registers *Push Notification*?
    * Caches index page offline?