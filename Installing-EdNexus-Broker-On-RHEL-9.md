# Installing EdNexus Broker On RHEL 9

## Building RHEL

When building the RHEL VM, under Security in the Hyper-V settings for the VM, Enable Secure Boot and set the Template to Microsoft UEFI Certificate Authority.
1. During the RHEL setup process, select Software Selection. Choose Minimal Install in the left column.
2. When the installation is finished, register the system with Red Hat Subscription Management:
```
subscription-manager register --auto-attach
```
3. Enter your Red Hat username and password. When registration has completed, you will see:
```
Installed Product Current Status:
Product Name: Red Hate Enterprise Linux for x86_64
Status:     Subscribed
```
4. Check that you now have the BaseOS and AppStream repos enabled with the following command:
```
dnf repolist
```
You should now see the following results:
```
Updating Subscription Management repositories.
Red Hat Enterprise Linux 9 for x86_64 - AppStream (RPMs)
Red Hat Enterprise Linux 9 for x86_64 - BaseOS (RPMs)
```
5. Register the system with Red Hat Insights:
```
insights-client --register
```
6. Next, update the system by running the command:
```
dnf update
```
7. Prevent RHEL 9.0 from being too verbose printing log messages to the console screen by executing the following commands:
```
echo 'kernel.printk = 2 4 1 7' >> /etc/sysctl.conf
sysctl -p
```
8. When running a RHEL 9.0 VM with a SCSI disk on Hyper-V
```
use_devicesfile = 0
```
9. Remove the devices file since config has been disabled:
```
rm /etc/lvm/devices/system.devices
```

## Configure Monitoring Services:

1. Install required services:
```
dnf install logwatch net-snmp net-snmp-utils
```
2. Configure logwatch, system log analyzer and reporter by editing the file /usr/share/logwatch/default.conf/logwatch.conf and set the directives:
```
MailTo = webmaster@imesd.k12.or.us
Detail = Low
```
3. Add the HTTP and HTTPS ports to the firewall allow list:
```
firewall-cmd --zone=public --permanent --add-service=https
firewall-cmd --zone=public --permanent --add-service=snmp
firewall-cmd --reload
```
4. Edit the snmp config file located at /etc/snmp/snmpd.conf and ensure the following lines appear as:
```
Line 41: com2sec notConfigUser  default       u_mesd
Line 55: view    systemview    included   .1
Line 162: syslocation IMESD
Line 163: syscontact IMESD Helpdesk (541)966-3182
```
5. Start the SNMP service and configure it to start automatically:
```
systemctl start snmpd
systemctl enable snmpd
```

## Install & Configure Sendmail

1. Install Sendmail for emails to be sent from the server:
```
dnf install sendmail sendmail-cf
```
2. Configure a smart host for Sendmail to relay email to by editing the /etc/mail/sendmail.mc file.  Replace the line that appears as:
```
dnl define(`SMART_HOST', `smtp.your.provider')dnl
```
With the following:
```
define(`SMART_HOST', `imesd-k12-or-us.mail.protection.outlook.com')dnl
```
3. Run the following commands to update the Sendmail configuration, restart the Sendmail service, and enable the service to run at boot:
```
/etc/mail/make
systemctl start sendmail
systemctl enable sendmail
```
4. Edit the /etc/aliases file and set the following directive near the end of the file:
```
root:		webmaster@imesd.k12.or.us
```
5. Rebuild the aliases:
```
newaliases
```
6. Check the new configuration by sending a test mail:
```
mail -s "Hello from your new server" you@yourdomain.com <Enter>
Text for body goes here <Enter>
<Ctrl +D>
```

## Configure Automatic Updates

1. Install the automatic updater package with the following command:
```
dnf install dnf-automatic
```
2. Edit the /etc/dnf/automatic.conf file and set the following directives:
```
apply_updates = yes
reboot = when-needed
emit_via = email,stdio
email_from = updates@IMESD-ENBROKER.imesd.local
email_to = webmaster@imesd.k12.or.us
```
Note: email_from and email_to appears twice in the configuration file. Both instances need to be updated.

3. Set the updates to run at 1 AM by modifying the /usr/lib/systemd/system/dnf-automatic.timer file and setting the following directive:
```
OnCalendar=*-*-* 1:00
```
4. Enable and start the automatic update service:
```
systemctl enable dnf-automatic.timer
systemctl start dnf-automatic.timer
```

## Mounting Data Drive (Optional)

1. Ensure your data drive is recognized. It will likely show as /dev/sdb: 
```
lsblk 
```
2. If the drive is unpartioned you’ll need to create a partition first: 
```
sudo fdisk /dev/sdb 
Press “n” to create a new partition.
Press “p” for a primary partition.
Press “1” to select a partition number.
Accept default for first and last sector.
Press “w” to write settings and exit.
```
3. Format the Partition (XFS is default for RHEL): 
```
sudo mkfs.xfs /dev/sdb1 
```
4. Create a mount point: 
```
sudo mkdir /data 
```
5. Mount the Drive: 
```
sudo mount /dev/sdb1 /data 
```
6. Ensure it's mounted: 
```
lsblk 
```
7. Make the mount persistant so that it will auto-mount at boot:

Get the partition UUID: 
```
sudo blkid /dev/sdb1 
```
Add the following entry to /etc/fstab 
```
UUID=your-uuid-here  /data  xfs  defaults  0  2 
```

## Install Postgres 

1. Create a directory for PostgreSQL data (optional): 
```
mkdir /data/postgres 
```
2. Install PostgreSQL:
```
sudo dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-9-x86_64/pgdg-redhat-repo-latest.noarch.rpm 
sudo dnf -qy module disable postgresql 
sudo dnf install -y postgresql17-server 
sudo chown -R postgres:postgres /DATA/PATH 
sudo -u postgres /usr/pgsql-17/bin/initdb -D /DATA/PATH 
sudo -u postgres /usr/pgsql-17/bin/pg_ctl -D /DATA/PATH start 
```
3. Create the database and user for EdNexus:
```
psql -U postgres 
psql 
CREATE DATABASE "nexus";   
CREATE USER "nexus" WITH PASSWORD '<YourPassword>'; 
\c nexus 
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO "nexus"; 
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO "nexus"; 
GRANT ALL PRIVILEGES ON ALL FUNCTIONS IN SCHEMA public TO "nexus";  
ALTER DATABASE "nexus" OWNER TO "nexus"; 
```   
4. Dump the database schema using the provided script and save it as schemadump.sql in your appropriate data path.
5. Run the schema dump SQL script:
```
psql -U postgres -d nexus -f /DATA/PATH/schemadump.sql 
```

## Initial Recommended Application Setup 

1. It is recommended to create a base directory at the root of your drive titled something along the lines of “app” to store the application data in:
```
/app/
```
2. Grab the latest release of the broker-app with your preferred method from https://github.com/ednexusdata/broker-app/releases, you will need the following two assets: 
```
EdNexusData.Broker.Web-v{VERSION.NUMBER}-linux-amd64.tar.gz 
EdNexusData.Broker.Worker-v{VERSION.NUMBER}-linux-amd64.tar.gz 
```
3. After acquiring both of those files, they can be unzipped with a command such as shown below: 
```
tar -xvzf RELEASE-FILE.tar.gz 
```
4. It is recommended to move and rename both folders to match the following naming scheme: 
```
/app/EdNexusData.Broker.Web
/app/EdNexusData.Broker.Worker
```
 
## Generate x509 Certificate for Data Protection Keys

1. Navigate to the directory where you want the certificate to be stored, such as in the root of “/app/”.
2. Generate the certificate:
```
openssl req -nodes -new -x509 -newkey rsa:2048 -keyout <CertName>.key -out <CertName>.cer -days 365 -subj /CN=<CertName>
```
3. Export the certificate as a .pfx file: 
```
openssl pkcs12 -export -out <CertName>.pfx -inkey <CertName>.key -in <CertName>.cer
```
*Current recommendation is no password on the PFX file.*

## Configure appsettings.json Files 

1. Open app/EdNexusData.Broker.Web/appsettings.json. 
2. Update the DatabaseProvider value to either “MsSql” or “PostgreSql” (case-sensitive). 
3. Update the connection string to reflect your chosen database (Database, Uid, & Pwd). 
4. Under FirstUser, set WithPassword to Yes. The broker will generate a password and TOTP code on first launch. Update the remaining fields for “FirstUser.” 
5. In DatabaseSeed, update PfxCertPath and Password to match the certificate you created. 
6. Save the file. 
7. Open app/EdNexusData.Broker.Worker/appsettings.json.\
*NOTE: If this is a test environment, make sure you update the “Environment” variable to “Test” before first run.*
8. Copy the DatabaseProvider and connection string from the Web configuration. 
9. Update BrokerBaseUrl to your intended public-facing URL. 
10. Update the certificate path and password. 
If you are using a reverse proxy, follow these additional steps to revise the “DataProtection” 
11. Enter your SMTP settings in the SmtpClientOptions section. 

## Create Services 

1. Navigate to the systemd services directory: 
```
cd /etc/systemd/system 
```
2. Create two new service files and copy in the configurations from the repository. Modify any relevant paths.
*Ensure this is created with the terminal, WinSCP and potentially other tools can create files that will not function properly.*
 
3. Custom Configuration (Optional)
If you would like your app to run as a service on a custom port, add the line below with the desired ip/port
```
Environment="ASPNETCORE_URLS=http://<serverIP>:<Port>"   
```
If this is a test environment, update (or add) the environment line to the following in the worker service.  
```
Environment=ASPNETCORE_ENVIRONMENT=Test 
```
4. Name the files as follows: 
 
    ednexusdata-broker-web.service 
    ednexusdata-broker-worker.service 
 
5. Enable and start the services: 
 
    sudo systemctl enable --now ednexusdata-broker-web.service 
    sudo systemctl enable --now ednexusdata-broker-worker.service 

 
## First Run 

1. Navigate to app/EdNexusData.Broker.Web
2. Run:
```
dotnet EdNexusData.Broker.Web.dll
```
3. Monitor the Console for the first user password and TOPT secret.