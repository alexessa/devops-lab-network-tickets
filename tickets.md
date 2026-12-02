# Tickets

Fill in one section per ticket. Write the hypothesis BEFORE you run the command that tests it.

## shop.clippy.test

- Symptom: Could not reach host at all
- My hypothesis: shop.clippy.test is probably not listed in hosts
- Command that proved it, and what it showed: ran getent hosts and it showed the whole list of site names but not shop.clippy.test
- Cause: shop.clippy.test was not listed in hosts
- Fix: added shop.clippy.test in hosts

## blog.clippy.test

- Symptom: could not reach upstream of blog.clippy.test
- My hypothesis: probably error in the gateway 
- Command that proved it, and what it showed: using the curl command showed me what was wrong and because I ran sudo ss -ltnp before to see the gateways it was straightfoward
- Cause: misconfigured gateway (port being 9112 instead of 9102)
- Fix: changed line in routes.conf

## reports.clippy.test

- Symptom: After 2 seconds, the request just dies and there is no feedback on it as well
- My hypothesis: Might be due to the reports taking too long to fully be transmitted over
- Command that proved it, and what it showed: After using both the time and grep it showed why the request failed for reports.clippy.test and not the IP.
- Cause: The requests took quite awhile as it came in at slightly after 4 seconds
- Fix (now), and the better long-term fix: changed the timeout to 8 seconds but for my side I think the reports could be cached if it is not a live report(using Redis or HTTP Caching)

## admin.clippy.test

- Symptom: Similar to ticket 2, curl-ing this site does not seem to reach the upstream
- My hypothesis: looking at the ss -ltnp and the routes.conf it's more likely to be a typo once more
- Command that proved it, and what it showed: running the ss -ltn command showed what was the issue
- Cause: it was a typo in the configured IP which is 127.0.0.2
- Fix, and why not 0.0.0.0: changed the IP to 127.0.0.1 and it runs nicely
