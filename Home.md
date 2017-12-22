Welcome to the RBL Plugins wiki!

- [RBLDNS Export](RBLDNS-Export)
- [Amavis Export](Amavis-Export)
- [Splunk Alert Subscriber](Splunk-Alert-Subscriber)
- [Spam Learn Observer](Spam-Learn-Observer)
- [miltertab List](miltertab)
- [Security Grant](Security-grant-hints)
- [Mail Classifier](mailclassifier)

## Integration
- [Postfix Usage](Postfix-usage)
- [RBLDNS config](DNS-Config)
- [Spamassassin rules](Spamassassin-Rules)

## Intelligent relisting
The **Splunk Alert Subscriber** and the **Spam Learn Observer** can relist an item previously delisted. The new expiration time is doubled each time starting from the second relist.

For instance, if you set a list time of 1 day, these are the real expiration times for each relisting of the same item:

* first: 1 day
* second: 1 day
* third: 2 days
* fourth: 4 days
* fifth: 8 days
* ...

If a process try to relist an already listed item the follow action happens:
- one day is added to the expiration time.
- the counter of listing times is not updated
- Reason, user or other fields are updated.