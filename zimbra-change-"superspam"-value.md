su - zimbra

zmprov mcf zimbraAmavisFinalSpamDestiny D_PASS

zmprov ms <mta server> zimbraAmavisFinalSpamDestiny D_PASS

zmcontrol restart

Choose from these values:

D_PASS -> Deliver all spam regardless of score

D_BOUNCE -> Generate a bounce message

D_REJECT -> Reject the message

D_DISCARD -> Silently discard the message (default)