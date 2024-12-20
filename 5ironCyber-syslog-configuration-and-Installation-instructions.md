Welcome to the syslog wiki!

# **How to install and set up Rsyslog Server**

**Supported OS:**
    Linux Ubuntu 22.04.1
    Linux Ubuntu 24.04.1

**Step 1:** Install Rsyslog 
Rsyslog is the default syslogd on Debian systems and is usually installed on Ubuntu 20.04 by default. You can verify this by checking the version of installed rsyslog.
       
    apt list -a rsyslog
 
If not installed, you can install it by just running the following command:
 
    sudo apt-get install rsyslog -y or sudo apt install rsyslog -y

![Syslog](https://media.licdn.com/dms/image/v2/D4D12AQGqCsbdQJFHPA/article-inline_image-shrink_400_744/article-inline_image-shrink_400_744/0/1658253089130?e=2147483647&v=beta&t=BINYlUukMvgrvVwP3603DR0qIVblXGqwmOK66Ha3vYs)

**Step 2:** Once the installation is completed, start the Rsyslog service and enable it to start at system reboot:

    sudo systemctl start rsyslog    
    sudo systemctl enable rsyslog

![Start Syslog](https://media.licdn.com/dms/image/v2/D4D12AQGijctjPZpjFw/article-inline_image-shrink_1000_1488/article-inline_image-shrink_1000_1488/0/1658253217707?e=2147483647&v=beta&t=PVu3g36cKA2ENbL7EUue3aRR8poNWOF4eyevb3UdpYU)

**Step 3:** Set Up Rsyslog Server 
Next, you will need to set up the Rsyslog server to run in server mode. You can configure it by editing the file **/etc/rsyslog.conf:** 

    # sudo vi /etc/rsyslog.conf
    Enter Insert mode: Press Key "I"
    Find and uncomment the following lines to make your server listens to the udp and tcp ports in the MODULES section as shown below

    #################
    #### MODULES ####
    #################

    # provides UDP syslog reception
    module(load="imudp")
    input(type="imudp" port="514")

    # provides TCP syslog reception
    module(load="imtcp")
    input(type="imtcp" port="514")

**Step 4:** Next, you will need to add the following line to receive and store incoming syslog messages just under the line input(type="imtcp" port="514"): 

    $template RemInputLogs, "/var/log/remotelogs/%FROMHOST-IP%/%PROGRAMNAME%.log"
    *.* ?RemInputLogs

**Step 5:** Save and close the file, key to be used: Press Esc and >type **:wq! **

![wq](https://media.licdn.com/dms/image/v2/D4D12AQEH00-Ob9n3Dg/article-inline_image-shrink_1000_1488/article-inline_image-shrink_1000_1488/0/1658253362474?e=2147483647&v=beta&t=HgOSmx1qImr68K5b1a0pUXQW7n1wauYwwnBDS7CN0gE) 

**Note:** To set rsyslog to run on a different TCP port, say TCP port, 50514, uncomment the TCP reception lines and change the port as shown below:

    # provides TCP syslog reception
    module(load="imtcp")
    input(type="imtcp" port="50514")

**Step 6:** Then restart Rsyslog to apply the changes: 

    sudo systemctl restart rsyslog

**Step 7:** Verify the Rsyslog status with the following command: 

    sudo systemctl status rsyslog

 ![Rsyslog status](https://media.licdn.com/dms/image/v2/D4D12AQHmp7PYMptImQ/article-inline_image-shrink_1000_1488/article-inline_image-shrink_1000_1488/0/1658253465493?e=2147483647&v=beta&t=jd216PmoPpom4VN5fku-u66sP7xxkrMppKc7BQCRUT8)

**Step 8:** At this point, Rsyslog gets started and is listening on port 514. Validate the same with the following command: 

    ss -antpl | grep 514 or ss -4altunp | grep 514

 ![syslog listening](https://media.licdn.com/dms/image/v2/D4D12AQEenPkEZk5f2w/article-inline_image-shrink_400_744/article-inline_image-shrink_400_744/0/1658253543498?e=2147483647&v=beta&t=sOT0Pyzg4p9q6TfEZi_HLQms_u5Y05zUbusIh9qvoSY)

**Step 9:** If firewall is running, open rsyslog through it:

    sudo ufw allow 514/tcp
    sudo ufw allow 514/udp

**Step 10:** Before you can restart rsyslogd, run a configuration check.
 
    rsyslogd -f /etc/rsyslog.conf -N1

**#OUTPUT:** 
    #rsyslogd: version 8.2001.0, config validation run (level 1), master config /etc/rsyslog.conf
    #rsyslogd: End of config validation run. Bye.    

**If all works fine, proceed to restart rsyslog.**
 
    sudo systemctl restart rsyslog

**Step 11:** Once the syslog is up and running, run the following command to view the pushed logs:
 
    tail -f /var/log/syslog

**Step 12:** Configure log sources - Palo/Fortinet/Zscaler/etc.. (see below)

**Step 13:** Once the log receiver's configuration is completed, you will see the logs as mentioned in Step 11.

![syslog tail output sample](https://media.licdn.com/dms/image/v2/D4D12AQGz2SwtRgFzLQ/article-inline_image-shrink_400_744/article-inline_image-shrink_400_744/0/1658253908523?e=2147483647&v=beta&t=QoAW9rjsAd7jQpSDNwzPVc4EQXcvdfsGZa7dJjGKyZM)

## **Zscaler: NSS Logs instructions. **
**Could be CloudNSS or appliance:**
Now refer the article [Configuring a Log Receiver](https://help.zscaler.com/zpa/configuring-log-receiver) to configure the LSS in the ZPA Admin Portal. NOTE: This will vary from case to case, as in my environment logs generator is LSS (Log streaming service) of the product ZPA(Zscaler Private Access)

