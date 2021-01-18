App Transport Security (ATS) will be required in the future when shipping iOS applications. For more information about ATS, please refer to the [official documentation](https://developer.apple.com/library/content/documentation/General/Reference/InfoPlistKeyReference/Articles/CocoaKeys.html#//apple_ref/doc/uid/TP40009251-SW33).

For proper use of the SRG SSR data provider library, here is the current HTTPS support matrix for SRG SSR services and the domains which still must be excluded:

| | SRF | RTS | RSI | RTR | SWI |
| --- | --- | --- | --- | --- | --- |
| Status | Not full HTTPS | Not full HTTPS | Not full HTTPS | Not full HTTPS | Not full HTTPS |
| Domains to exclude | srfcdn.ch<br />srf.ch<br />akamaihd.net<br />akamaihd-staging.net<br />akamaized.net<br />swisstxt.ch<br />srgssr.ch<br />srg-ssr.ch | rts.ch<br />akamaihd.net<br />akamaihd-staging.net<br />akamaized.net<br />swisstxt.ch<br />srgssr.ch<br />srg-ssr.ch | rsi.ch<br />akamaihd.net<br />akamaihd-staging.net<br />akamaized.net<br />swisstxt.ch<br />srgssr.ch<br />srg-ssr.ch | rtr.ch<br /> srfcdn.ch<br />srf.ch<br />akamaihd.net<br />akamaihd-staging.net<br />akamaized.net<br />swisstxt.ch<br />srgssr.ch<br />srg-ssr.ch | swissinfo.ch<br />akamaihd.net<br />akamaihd-staging.net<br />akamaized.net<br />srgssr.ch<br />srg-ssr.ch |