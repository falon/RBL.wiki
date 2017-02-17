This is an example how to Splunk can extract alarm from log to inject an action somewhere.

A result from Splunk alarm must save the output result in `$SPLUNK_HOME/bin/scripts/`. The Splunk installation must be in the same RBL Manager's host.

The output result compressed file must contain:
```
# header line (ignored)
Time reference,item,NumMail,TotDest,TriggerThreshold,[others ignored for now]
```
The item is the to be listed item when it exceeds the trigger threshold. You could set a list threshold equal or higher than the trigger threshold.
Usually the item is a from email address or username. Other cases not already tested.

Splunk engages a RBL Manager script placed in $SPLUNK_HOME/bin/scripts/.

* Clone or download RBL Manager to Splunk host.
* Copy `contrib/splunk/template-default` to `contrib/splunk/template`
* Copy all files from the folder `contrib/splunk/*` to `$SPLUNK_HOME/bin/scripts/`
   * You can run `createTar.sh` to make a `splunk.tgz` and unpack it in `$SPLUNK_HOME/bin/scripts/` of Splunk host.
* Other RBL Manager files are useless, you can delete them.

## Blocklist a sender envelope email address
So, a working instance. You want list email sender envelope address which send too many mail during time. See at this Splunk alarm, based on Postfix log:

```
[Abuse sender]
action.email = 1
action.email.cc = abuse@example.com
action.email.include.trigger_time = 1
action.email.include.view_link = 0
action.email.inline = 1
action.email.message.alert = The alert for abuse sending messages was trigged.\
\
Envelope From sending more than 1000 recips and 3 msgs over 5 minutes, goes on  for successive interval of 5 minutes. So it has blocklisted.\
More details following.\
\
    Your RBL Manager\
    http://server.example.com/RBL
action.email.priority = 1
action.email.sendresults = 1
action.email.subject.alert = ALARM: $name$
action.email.to = you@example.com
action.email.useNSSubject = 1
action.script = 1
action.script.filename = listEmail.sh
alert.severity = 5
alert.suppress = 0
alert.track = 1
alert_condition = search FattoreX>1
auto_summarize.dispatch.earliest_time = -1d@h
counttype = custom
cron_schedule = */10 * * * *
description = Envelope From sending more than 1000 recips and 3 msgs over 5 minutes, continuing  for successive interval of 5 minutes.
dispatch.earliest_time = -10m@m
dispatch.latest_time = @m
display.events.maxLines = 10
display.general.timeRangePicker.show = 0
display.general.type = statistics
display.page.search.mode = verbose
display.page.search.tab = statistics
display.visualizations.chartHeight = 466
display.visualizations.charting.chart = line
display.visualizations.show = 0
enableSched = 1
request.ui_dispatch_app = postfix
request.ui_dispatch_view = search
search = | savedsearch "Detailed Statistics" from=* | search TotDestinatari>1000 AND  NumMessaggi>3 AND NOT from=Total AND NOT from=\<\> | streamstats count(from) as FattoreX by from


[Detailed Statistics]
action.email.useNSSubject = 1
alert.track = 0
description = From address count
dispatch.earliest_time = -4h
dispatch.latest_time = now
display.events.maxLines = 10
display.general.timeRangePicker.show = 0
display.general.type = statistics
display.page.search.mode = verbose
display.page.search.tab = statistics
display.visualizations.chartHeight = 652
display.visualizations.charting.chart = line
display.visualizations.show = 0
request.ui_dispatch_app = postfix
request.ui_dispatch_view = search
search = index=decentrati source=/var/log/maillog ((nrcpt AND from=$from$) OR client=*)\
| transaction queue_id client host startswith="client\=" endswith="(queue active)"\
| bucket _time span=5m\
| eval Periodo = strftime(_time,"%d %b %Y - %H:%M")." to ".strftime(_time+300,"%H:%M")\
| stats count(from) AS NumMessaggi sum(nrcpt) AS TotDestinatari by Periodo from | streamstats avg(NumMessaggi) AS\
MEDIAMessaggi by from | addcoltotals label=Total\
labelfield=from NumMessaggi TotDestinatari
```

The `listEmail.conf` is the default which you find in this package. It contains the instruction to list the email returned by Splunk with the trigger threshold higher than the trigger condition:
```
;Threshold value on trigger condition; the same which engage the alert
threshold = 2

;Blacklist name
typedesc  = 'Spam Sender'

;How long to list's parameters in MySQL language ;)
unit = 'DAY'
quantity = 2

;Syslog */
tag      = 'Email'
```
`listEmail.sh` read the arguments from Splunk result and transfers them to `listFromSplunk.php`. See at [this link](http://docs.splunk.com/Documentation/Splunk/6.5.1/Alert/Configuringscriptedalerts) to understand how scripted alerts work.

The `notifyDomains.conf` contains a list of email address where to send a notification when an email address has been just listed. Every unique domain can have an email address to notify.
The `template` folder contains a mail message template for this warning. Fell free to customize it.

**Remember that in whole situations it makes no sense to list envelope from address, unless this value is hardcoded by ALL clients.** In a more general way, we suggest to list usernames from SMTP-Auth.

### Postfix How to
1. Customize your `doc/client_gran.sql` and run it on the MySQL DB.
1. Go to your Postfix server and add the file `mysql-senderrbl.cf`
1. In `main.cf`, `smtpd_sender_restrictions` zone, add `check_sender_access mysql:/etc/postfix/mysql-senderrbl.cf`
1. Reload Postfix and good luck!
