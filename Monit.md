##Important Notes
The monit server will send an email to the address specified in the etc/monit/monitrc whenever the tomcat server stops or restarts. The monit server runs on port 2812. It forwards the email to 127.0.0.1 which is again specified in the monitrc file. Sendmail acts as an MTA and listens on this ip and forwards the email to the respective addresses.  
The monit configuration file can be found in /etc/monit/monitrc.
