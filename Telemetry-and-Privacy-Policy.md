# Telemetry + Privacy Policy

I'll keep this short:

* We are collecting anonymous usage data, specifically how many requests are going to an endpoint, and where they are coming from (country of origin)
  * This is done using the [`actix-analytics`](https://crates.io/crates/actix-analytics) crate.
* The `/telem` endpoint sends data that may be more personal, like playtime, mod count, website/launcher performance etc.
  * This is completely optional, **disabled by default** even.
  * Regions with GDPR or GDPR-adjacent laws are blocked from sending any data via this endpoint. It will bounce back with a `451 Blocked for Legal Reasons` error if tried.
    * To check if your country is on the blocklist, check [`gdpr.rs`](https://github.com/OneDSix/1d6-api/blob/main/api/src/utils/gdpr.rs).
* We will never sell anything. All data is deleted after 30 days.

Really. Thats it.