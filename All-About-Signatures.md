![239042593-f52bdeed-4cb6-4e1c-b68a-bf43e151b4be](https://github.com/isaackogan/TikTokLive/assets/65869106/54a74c46-c320-4825-ac45-5b6af34f970f)

## What is a signature?

A signature is a unique digital fingerprint that verifies the authenticity and integrity of requests made to TikTok. Signatures ensure that an app (in our case, TikTok's website) has not been modified/tampered with. These signatures appear as [query parameters](https://en.wikipedia.org/wiki/Query_string) in a URL on TikTok. 

If a signature is incorrectly formatted or not provided, TikTok will reject the request to whatever URL you are trying to read from as they will identify you as malicious website traffic and not an actual customer using their website.
<br/><br/>
## Why do requests need to be signed?

TikTokLive and its sister libraries [scrape](https://en.wikipedia.org/wiki/Web_scraping) the TikTok website to get the URL of the livestream [websocket](https://en.wikipedia.org/wiki/WebSocket) server. 

Connecting to this server allows us to receive information (Comments, Gifts, etc.) by decoding its messages. In order to do this, we need to generate signatures that identify us **as** the TikTok app and avoid TikTok's automatic spam detection. 
<br/><br/>
## What is "tiktok.eulerstream.com" (Formerly tiktok.isaackogan.com)?

The `tiktok.eulerstream.com` domain is the RESTful API responsible for generating signatures, making the initial request to TikTok, and returning the WebSocket url necessary to connect to TikTok. We handle the signatures for you, scrape the site for you, and only return the necessary WebSocket url. 


## How do we produce signatures?





Signatures on TikTok are unique digital fingerprints that verify the authenticity and integrity of the app's code and data. They ensure that the app has not been modified or tampered with. When scraping the TikTok site, signatures need to be generated or reverse engineered to mimic the app's behavior. This is because TikTok's server uses signatures to authenticate requests and prevent unauthorized access. By generating or reverse engineering signatures, scrapers can bypass these security measures and retrieve data from the site.