## Features and Benefits

Gatekeeper is designed to integrate into your PHP-based website, running as early as possible to throw out bots before they have the opportunity to attack or vandalize your site, or even to scrape your pages for e-mail addresses and forms to fill out.

Not only does Gatekeeper block actual vandalism to your site, it also blocks many e-mail address harvesters, resulting in less e-mail spam, and many automated website cracking tools, helping to improve your website’s security.

Gatekeeper runs before your software on each request to your website, so if a spam bot does visit, it will receive nothing, and your software never runs. This reduces the amount of server CPU time, database activity and bandwidth spent on processing robots which are just harvesting your site and delivering junk.

Gatekeeper rejects spam bots outright, sending an appropriate 4xx error code. This lets you filter them out of your server’s logs when you do log analysis, making them cleaner and more accurate and giving you better insight into the human beings visiting your site, rather than the spammers.

Gatekeeper is fully compatible with reverse proxies, HTTP accelerators, load balancers and content distribution networks. It is fully Section 508/WAI compliant. And it stores personally identifying information for a maximum of seven days (it is usually not stored at all), making it compatible with virtually any corporate or government privacy requirements.

## How does it work?

Gatekeeper manages to block nearly all link spam without ever looking at the spam. While it might be useful to do so, for performance reasons, Gatekeeper does not analyze received spam. This way lies madness; spammers are constantly buying new domain names, so it’s possible to miss a lot of spam by looking at it.

Instead, Gatekeeper uses an HTTP fingerprinting approach. Instead of looking at the spam, it looks at the spammer. Gatekeeper analyzes the HTTP headers, IP address, and other metadata regarding the request to determine if it is spammy or malicious. This approach has proved, as one user said, “shockingly effective.” After all, spammers write their bots on the cheap, and have little incentive to code very well. If they could code very well, they probably wouldn’t be spammers.

When Gatekeeper looks at a request, it determines if the request matches a profile of known malicious or spammy activity, and falls outside the bounds of a normal human browsing the web. If so, the request is blocked. But a way out is provided for any human beings with unusual configurations or viruses/Trojans on their computer who may be blocked.

From the start, Gatekeeper has had two overriding design requirements. The first is that it must be fast. Users will get annoyed by waiting around for their traffic to be screened for spamminess. Especially since Gatekeeper screens all requests in order to block email harvesters and certain malicious robots, speed is paramount. Gatekeeper’s run time is typically measured in milliseconds, and can be cut to hundreds of microseconds for very high traffic sites.

The second requirement is that it must block as few legitimate users as possible, and when one is blocked, they must be able to unblock themselves through an action simple and fast enough that they can simply hit the browser’s reload button once they’ve completed the action. Gatekeeper provides a technical support key to each blocked request which allows the requester, if it’s a legitimate human being, to get immediate, self-service support to fix the problem (e.g. virus removal, change of browser preference, etc.) and go back to browsing. Out of countless millions of requests served daily, an average of 50 people use the technical support system, and virtually all of those resolve the problem themselves in under five minutes.