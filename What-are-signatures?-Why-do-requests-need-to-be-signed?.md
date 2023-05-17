### What is a signature?

A signature is a unique digital fingerprint that verifies the authenticity and integrity of requests made to TikTok. Signatures ensure that an app (in our case, TikTok's website) has not been modified/tampered with. These signatures appear as [query parameters](https://en.wikipedia.org/wiki/Query_string) in a URL on TikTok. 

If a signature is incorrectly formatted, or not provided, TikTok will reject the request to whatever URL you are trying to read from. 

### Why do requests need to be signed?

TikTokLive and its sister libraries [scrape](https://en.wikipedia.org/wiki/Web_scraping) the TikTok website to get the URL of the livestream [websocket](https://en.wikipedia.org/wiki/WebSocket) server. 

Connecting to this server allows us to receive information (Comments, Gifts, etc.) by decoding its messages. In order to do this, we need to generate signatures that identify us **as** the TikTok app. 






Signatures on TikTok are unique digital fingerprints that verify the authenticity and integrity of the app's code and data. They ensure that the app has not been modified or tampered with. When scraping the TikTok site, signatures need to be generated or reverse engineered to mimic the app's behavior. This is because TikTok's server uses signatures to authenticate requests and prevent unauthorized access. By generating or reverse engineering signatures, scrapers can bypass these security measures and retrieve data from the site.