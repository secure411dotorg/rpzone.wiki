* (We need an RPZ specific page to link to for any free zones)

### Free whitelist data 

A whitelist of "unblockable" well-known domain names can give you peace of mind and the ability to sleep at night. If something goes wrong with your blocklist data gathering and big names creep into it through some parsing error, the whitelist with an RPZ policy of PASSTHRU will save you from getting a black eye.

While the Alexa Top Sites is not perfect for this use, it is a great free foundation on which to base your ultimate layered whitelist. The Alexa Top 1 million websites does include many malicious sites. Try taking the top 5000 of the list as a foundation. 

These [helper scripts](https://github.com/secure411dotorg/rpzone/tree/master/scripts) will update an RPZone for you that is based on the Alexa top 5000. You can adjust the number to your taste. Bear in mind that Alexa is a *slowly changing* data set and that it benefits *you* to add delay into any changes to your whitelist. Delay may help you prevent whitelist gaming. For this reason we select a long period of time between pulling updates from Alexa.

### Benefit by Sharing Whitelist Zones

Sharing your own whitelist refinement zone back will help everyone avoid false positives and could prevent the domains important to you from being accidentally blocked by others. Trusted community members sharing their whitelists holds the potential to quickly fill in any gaps in a "web domains only" type of list such as Alexa.

### Whitelist refinement ideas

Much more can be done with the Alexa data and the data available in your own network and logs. We can take a larger sample of Alexa and do statistical analysis on it, creating a whitelist that also includes domains older than one year, or only those registered through certain registrars, or only those hosting within certain IP address space. Your whitelist can be further expanded by creating rpz-nsdname rules or rpz-nsip rules based on authoritative name server hosts used by certain segments of the Alexa or other Internet popularity databases. There's even the possibility of using rpz-ip rules to whitelist some swaths of IP space based on resolving Alexa DNS records. 

Of course keep in mind that hosting space, registrars, or name servers may be shared with malicious domains, or security may be poor at even the highest popularity domains. Whitelisting opportunities must thus be very judiciously selected, since an RPZ policy of PASSTHRU at the first zone layer results in all other blocks being ignored. You probably would not want to block access to 100% of DNS for high profile sites even on a day they are compromised - and if you choose to, you can simply subtract them temporarily from your whitelist zones.

