## The quickest and easiest way to send a message

Just type in the host name or the IP of the SMTP server, choose a From and To address and hit **Send**.
If the server is available the message will be delivered immediately. You get some feedback about the status in the log in the bottom.

## Attachments

Use the buttons the add and remove attachments. Alternatively you can also drag&drop a file into this tab and it will be automatically added as attachment.

## Multiple messages
To send the message multiple times simply increase the number of messages counter.

If you want to put a heavier load on the server you can increase the number of threads as well.
The message will then be sent multiple times concurrently in multiple threads. 
A number of messages of 10 and number of threads of 10 will result in 100 messages being sent out to the server.

## Server availability

If you are not sure the host name or the IP are correct just hit the Ping server button. As long ICMP is enabled on the server it will quickly tell you if there is a server on the other side or not. To get a closer insight of the actual service availability on an SMTP level use the command line in the [SMTP Session Tab](https://github.com/georgjf/SMTPtool/wiki/SMTP-Session-Tab)

## Save message for later

To keep a composed message as template for later use tick the checkbox Save in Outbox. When hitting sent the message will also be saved on the hard disk in the Outbox mailbox and is available for editing or remailing in the [Remail Tab](https://github.com/georgjf/SMTPtool/wiki/Remail-Tab).

## Preview

![Simple Mail Tab](https://raw.githubusercontent.com/georgjf/SMTPtool/master/assets/simpleMailTab.PNG)

