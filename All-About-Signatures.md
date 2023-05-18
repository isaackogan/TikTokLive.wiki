![239042593-f52bdeed-4cb6-4e1c-b68a-bf43e151b4be](https://github.com/isaackogan/TikTokLive/assets/65869106/54a74c46-c320-4825-ac45-5b6af34f970f)

## What is a signature?

A signature is a unique digital fingerprint that verifies the authenticity and integrity of requests made to TikTok. Signatures ensure that an app (in our case, TikTok's website) has not been modified/tampered with. These signatures appear as [query parameters](https://en.wikipedia.org/wiki/Query_string) in a URL on TikTok. 

If a signature is incorrectly formatted or not provided, TikTok will reject the request to whatever URL you are trying to read from as they will identify you as malicious website traffic and not an actual customer using their website.

## Why do requests need to be signed?

TikTokLive and its sister libraries [scrape](https://en.wikipedia.org/wiki/Web_scraping) the TikTok website to get the URL of the livestream [websocket](https://en.wikipedia.org/wiki/WebSocket) server. 

Connecting to this server allows us to receive information (Comments, Gifts, etc.) by decoding its messages. In order to do this, we need to generate signatures that identify us **as** the TikTok app and avoid TikTok's automatic spam detection. 

## What is "tiktok.eulerstream.com" (Formerly tiktok.isaackogan.com)?

The `tiktok.eulerstream.com` FQDN hosts the RESTful API responsible for generating signatures, making the initial request to TikTok, and returning the WebSocket URL needed to connect. 

The end-result is that TikTokLive and its sister libraries use this API to do the token/signature generation **for** them, so that they do not have to. This has several benefits and drawbacks:

* If TikTok make a change that breaks the scraping/signature part of the library, you don't need to update your version, we only need to update our own code
* TikTok do not have a 100% knowledge of how we do things, and as such, have a harder time blocking the library (if they chose to, which they are choosing not to)
* 
