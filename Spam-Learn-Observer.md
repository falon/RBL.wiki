Many webmails provide a tool to mark as spam/non spam received messages. When you mark the mail, a pristine copy of that is redirected to an email address.

With this tool you access through IMAP to the trap email address and you collect all marked mails. So you can define rules to list sender originating IP addresses.

The process, to be safe, need to know:
- the MSA used to forward marked mail to the IMAP account, using SMTP-Auth
- your MX servers

Emails contained in the mailbox which aren't forwarded from known MSAs, or which aren't received from our MX will be ignored.

The process collects statistics about IP originating the mails and username marking the mails. Typically usernames are not present in headers. So we look for username in Splunk log starting by the Message-ID. BTW, if the mail doesn't have a Message-ID, it will be ignored.

Well, it's time to list some requisites.

## Requisites
- Webmail or collaboration suite with Spam/Ham marking feature. The procedure must forward the marked email to an IMAP accessible mailbox, in pristine form.
- An IMAP account where to collect marked mails. You can expire oldest mails to prevent overquota.
- A set of MSA servers which forward marked mail to the IMAP mailbox, using SMTP Authentication. These servers log to Splunk. Postfix log have been tested.
- Splunk SDK to access Splunk logs. Please, grant access from RBL manager host to Splunk host.
- You must say to this plugin which are the MX servers receiving the mails.
