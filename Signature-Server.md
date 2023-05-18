![239042593-f52bdeed-4cb6-4e1c-b68a-bf43e151b4be](https://github.com/isaackogan/TikTokLive/assets/65869106/54a74c46-c320-4825-ac45-5b6af34f970f)

## What is the sign server?

The sign server is the RESTful API responsible for generating the WebSocket URL needed for TikTokLive and its sister libraries to connect to livestream rooms and read events.

For more information on signatures and why they're needed, visit the wiki page describing it: https://github.com/isaackogan/TikTokLive/wiki/All-About-Signatures

## Why is the sign server closed source?

The reason we don't just give people the ability to run our sign server is that it generates tokens to TikTok's website to make requests (like making the request to get you the WebSocket URL). The nature of being able to do this means people can choose to spam TikTok with a massive number of requests and not get any sort of captchas. 

If people knew our method, they could scrape *any* part of TikTok, not just the LIVE side. TikTok used to block this library because we gave out tokens like that. In the interest of this library running *forever*, we don't give out tokens anymore, only the websocket URL. 

This means we need the sign API to do all the token stuff behind the scenes so that there are no issues with us getting blocked. Obviously, we can't give out the code to do this, or TikTok will be forced to block it.

Since adopting this method, TikTok have not attempted to block our library since early 2022. When they were fully against it, they did so at one point twice per week.

The sign server **will never** be open source. If you want full control over signature and WebSocket generation, this is totally valid, and you should 100% make your own.