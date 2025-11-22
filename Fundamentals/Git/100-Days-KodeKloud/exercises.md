## (Day_02_Temporary_User_Setup_with_Expiry.md)

As part of the temporary assignment to the Nautilus project, a developer named mariyam requires access for a limited duration. To ensure smooth access management, a temporary user account with an expiry date is needed. Here's what you need to do:



Create a user named mariyam on App Server 2 in Stratos Datacenter. Set the expiry date to 2024-02-17, ensuring the user is created in lowercase as per standard protocol.

Note: You can find the infrastructure details by clicking on the Details of all Users and Servers button on the top-right section of the page.

sudo useradd -e 2024-02-17 mariyam
#change passwd
sudo passwd mariyam
#check expiry details
sudo chage -l mariyam 

## day 03 :  Secure Root SSH Access

Following security audits, the xFusionCorp Industries security team has rolled out new protocols, including the restriction of direct root SSH login.

Your task is to disable direct SSH root login on all app servers within the Stratos Datacenter.


1. SSH into each App Server
ssh tony@stapp01

2. Edit the SSH configuration

Open the SSH daemon config file:

sudo vi /etc/ssh/sshd_config


Find the line:

PermitRootLogin yes


Or if it's commented:

#PermitRootLogin yes


Change it to:

PermitRootLogin no


If the line doesn't exist, add it.

3. Restart the SSH service
sudo systemctl restart sshd


Or on some systems:

sudo systemctl restart ssh

4. Verify configuration (optional)
sudo grep PermitRootLogin /etc/ssh/sshd_config


Output should be:

PermitRootLogin no

🔁 Repeat the same steps on stapp02 and stapp03.

Once all three servers have the setting:

PermitRootLogin no


The task is complete.

## Day 4: Script Execution Permissions

In a bid to automate backup processes, the xFusionCorp Industries sysadmin team has developed a new bash script named xfusioncorp.sh. While the script has been distributed to all necessary servers, it lacks executable permissions on App Server 1 within the Stratos Datacenter.

Your task is to grant executable permissions to the /tmp/xfusioncorp.sh script on App Server 1. Additionally, ensure that all users have the capability to execute it.

sudo chmod a+x /tmp/xfusioncorp.sh
sudo chmod 755 /tmp/xfusioncorp.sh (for read access to all)
ls -l /tmp/xfusioncorp.sh

## Day 5: SElinux Installation and Configuration

Following a security audit, the xFusionCorp Industries security team has opted to enhance application and server security with SELinux. To initiate testing, the following requirements have been established for App server 3 in the Stratos Datacenter:

Install the required SELinux packages.

Permanently disable SELinux for the time being; it will be re-enabled after necessary configuration changes.

No need to reboot the server, as a scheduled maintenance reboot is already planned for tonight.

Disregard the current status of SELinux via the command line; the final status after the reboot should be disabled.

✅ 2. Install SELinux packages

On CentOS/RHEL-based systems used in KodeKloud:

sudo yum install -y selinux-policy selinux-policy-targeted policycoreutils


If setools or other utilities are required (depending on the distro):

sudo yum install -y setools setroubleshoot


This completes the package requirement.

✅ 3. Permanently disable SELinux

Edit the SELinux configuration file:

sudo vi /etc/selinux/config


Find the line:

SELINUX=enforcing


Change it to:

SELINUX=disabled


If the line shows permissive or anything else, still change it to:

SELINUX=disabled

Save and exit.

## Day 6: Create a Cron Job
The Nautilus system admins team has prepared scripts to automate several day-to-day tasks. They want them to be deployed on all app servers in Stratos DC on a set schedule. Before that they need to test similar functionality with a sample cron job. Therefore, perform the steps below:

a. Install cronie package on all Nautilus app servers and start crond service.

b. Add a cron */5 * * * * echo hello > /tmp/cron_text for root user.

✅ 1. Install cronie package

SSH into the app server:

ssh tony@stapp01   # example for stapp01


Install cronie:

sudo yum install -y cronie

✅ 2. Start and enable crond service
sudo systemctl start crond
sudo systemctl enable crond


Verify:

systemctl status crond


Should show active (running).

✅ 3. Add cron job for root

Edit the root user’s cron file:

sudo crontab -e


Add this line:

*/5 * * * * echo hello > /tmp/cron_text


Save and exit.

🔎 Verify the cron entry
sudo crontab -l


You should see:

*/5 * * * * echo hello > /tmp/cron_text

✅ Breakdown of the Cron Schedule

A cron job format is:

MIN HOUR DAY MONTH WEEKDAY  command


Your entry:

Field	Value	Meaning
Minute	*/5	Every 5 minutes
Hour	*	Every hour
Day of Month	*	Every day
Month	*	Every month
Day of Week	*	Every day of week
🔎 Meaning of */5

*/5 means:

➡️ Run every 5 units
Here, units = minutes

So it means:

👉 Run at minute 0, 5, 10, 15, 20, 25, 30, 35, 40, 45, 50, 55 of every hour

🟩 Meaning of the full cron line
✔️ Every 5 minutes, run the command:
echo hello > /tmp/cron_text


This means:

It writes the word hello

To the file /tmp/cron_text

Overwriting it every time (because of >)

So the file /tmp/cron_text will always contain:

hello


and it will be refreshed every 5 minutes.

If you want it to append instead of overwrite:

Use:

*/5 * * * * echo hello >> /tmp/cron_text

