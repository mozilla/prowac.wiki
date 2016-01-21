# Measure Web Platform Feature Adoption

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