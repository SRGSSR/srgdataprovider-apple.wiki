Channel information retrieval conforms to a simple general rule valid for all business units, but is still somewhat tricky since RSI and RTS provide additional non-standard rules which can be misleading.

## General rule

Channel information is retrieved using the following data provider methods:

* For TV channels: `-[SRGDataProvider tvChannelWithUid:completionBlock:]`.
* For radio channels: `-[SRGDataProvider radioChannelWithUid:livestreamUid:completionBlock:]`.

**As a general rule working for all business units, you should request main channel information using the channel uid**, which is available from the `SRGChannel` objects of an `SRGMedia` or `SRGMediaComposition`.

For SRF regional radios, use the media uid as livestream uid to get the correct regional channel information (this also works if the media is actually a main channel). For all other business units, simply set the livestream uid to `nil`.

#### Remark

Because of an RSI service bug, the channel information is currently missing from the media composition. A similar fix for RTS is available in test (hopefully soon in production).

## Non-standard rules for RTS and RSI (best avoided)

For RTS and RSI, you can unfortunately retrieve channel information using media uids as well. SRF and RTR implementations behave correctly and require a channel uid to be provided in all cases. **You should avoid using those non-standard rules, though.**

