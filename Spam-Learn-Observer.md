Many webmails provide a tool to mark as spam/non spam received messages. When you mark the mail, a pristine copy of that is redirected to an email address.

With this tool you access through IMAP to the trap email account and you collect all marked mails. So you can define rules to list sender originating IP addresses or URI body domains too.

The process, to be safe, needs to know:
- the MSA used to forward marked mail to the IMAP account, using SMTP-Auth
- your MX servers

Emails contained in the mailbox which aren't forwarded from known MSAs, or which aren't received from our MX will be ignored.

The process collects statistics about IP originating the mails, domains in URIs body and username marking the mails. Typically usernames are not present in headers. So we look for username in Splunk log starting by the Message-ID. BTW, if the mail doesn't have a Message-ID, it will be ignored.

The process collects the ham mails first. Then it collects the spam mails. DNSWLs take precedence. IP or domains are added to Spam RBL only if they aren't already listed in dependent Whitelists. If the process classifies an IP or domain to be whitelisted, if the item is already spam listed is first delisted from Spam list and after whitelisted. See at `forcewhite` config option.

Well, it's time to list some requisites.

## Requisites
- Webmail or collaboration suite with Spam/Ham marking feature. The procedure must forward the marked email to an IMAP accessible mailbox, in pristine form.
- An IMAP account where to collect marked mails. You can expire oldest mails to prevent overquota.
- A set of MSA servers which forward marked mail to the IMAP mailbox, using SMTP Authentication. These servers log to Splunk. Postfix log have been tested. So you need Postfix with SMTP-Auth enabled (sasl_username). This is the Splunk Search, check if it conforms to your log:
```
'search (message_id="'. addslashes( $message_id ) . '" OR sasl_username) | transaction message_id queue_id maxspan=3m maxpause=2m | search sasl_username message_id=* | table sasl_username'
```
- Splunk SDK to access Splunk logs. Please, grant access from RBL manager host to Splunk host. Download it from [Splunk site](http://dev.splunk.com/view/python-sdk/SP-CAAAEKC#sdk) and unzip it into Document Root `include`folder, or other location you specified in _splpath_ of `imap.conf`.
- You must tell to this plugin which are the MX servers receiving the mails.

## Quick install by RPM
If you have installed RPM Manager by RPM you will find your environment already configured with Splunk SDK and a web interface at

`http(s)://<host>/spamreport`

where you find all every day learned mails and listed ips.
You can enable the rbl-ipimap.timer to start a daily learn.

## Config

If you don't install by RBL, enter `getip.php` and change the first line
```
$path='/web/RBL/';
```
with the root folder of the main RBL Manager GUI.

The `imap.conf` is quite simple:
```
[imap]
mailhost        = popserver with IMAP access to the collect mailbox
authuser        = administrative access
authpassword    = administrative password
account         = mailbox
folder[spam]    = folder with spam marked email
folder[ham]     = folder with ham marked email
oldestday       = oldest age of the email to consider. USe internaldate

[msa]
msalearn	    = a regex PCRE to identify forwarding MSA

[mx_hostname]
list of your MX names

[listingip]
forcewhite              = FALSE
; In MySQL Language. See at config.php for list names
quantity[spam]          = number
unit[spam]              = DAY|WEEK|MONTH|YEAR
list[spam]              = list name
; Thresholds
; read at least <ip> ip learned by <uid> different uids
threshold[spam]       = number of time the ip has been marked
thresholduid[spam]      = number of usernames marked the same ip
onlyReport[spam]        = TRUE|FALSE

quantity[ham]           = the same valid for [spam]
unit[ham]               = 
list[ham]               = 
;Thresholds (same mean as spam)
threshold[ham]        = 
thresholduid[ham]       = 
onlyReport[spam]        = TRUE|FALSE (to report only, without listing)

[listingdom]
forcewhite              = FALSE
; In MySQL Language. See at config.php for list names
quantity[spam]          = 5
unit[spam]              = DAY
list[spam]              = 'Spam Domain'
; Thresholds
; read at least <dom> domain learned by <uid> different uids
threshold[spam]         = 10
thresholduid[spam]      = 6
onlyReport[spam]        = TRUE

quantity[ham]           = 1
unit[ham]               = WEEK
list[ham]               = 'White Domain'
;Thresholds
threshold[ham]          = 6
thresholduid[ham]       = 3
onlyReport[ham]         = TRUE

[report]
```

It follow template for the web report and the path&config for Splunk SDK.

Pay attentions: if you contact splunkd in localhost, https works because the certificate matches localhost. Otherwise you must:
* change certificate to match your fqdn Splunk server name, or
* downgrade the connection to http. To do this:

1. write `splunkConn[scheme]      = http` in _imap.conf_
2. write
```
[sslConfig]
enableSplunkdSSL = false
```
in your Splunk local _server.conf_.

If you don't install by RPM and you want see the report,  you can write following alias in your apache conf:
```
Alias /spamreport "/usr/local/RBL/contrib/ipImap/report"
<Directory "/usr/local/RBL/contrib/ipImap/report">
        AllowOverride None
        <RequireAll>
                Require all granted
        </RequireAll>
</Directory>
```
You will find bad reports too, with mails non contributing to listing. Many reasons determine this (no message-ID, no auth username found, Received headers malformed, malformed mails).

`forcewhite` helps you to minimize false positive. Let suppose a value is classified to be added in a whitelist. When `forcewhite` is `FALSE`, if the value is listed in a dependent blocklist already, then it isn't listed in the whitelist. When `forcewhite` is `TRUE`, if the value is listed in a dependent blocklist already, then it is delisted from the blocklist and it is listed in the whitelist.

## Running
To run this plugin you finally have to
- switch the `$imapListActive` to **TRUE** in main `config.php`.
- install this crontab or enable and start the `rbl-ipimap.timer`.
```
# Run learn spam tool every day at 8
0 8 * * * root /usr/local/RBL/contrib/ipImap/getip.php
```
Have fun!