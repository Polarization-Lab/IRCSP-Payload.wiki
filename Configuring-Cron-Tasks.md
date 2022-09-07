Cron is a system that helps Linux users to schedule any task. However, a cron job is any defined task to run in a given time period. It can be a shell script or a simple bash command. Cron job helps us automate our routine tasks, it can be hourly, daily, monthly, etc.

Meanwhile, the crontab stands for cron table. It is a Linux system file that contains a list of the cron job. We define our task — bash command, shell script, Python script, etc scheduled in crontab. Learn more [here](https://towardsdatascience.com/create-your-first-cronjob-on-the-linux-server-74e2fdc76e78)

To make sure the IRCSP-MAIN function is always running when the IRCSP is on, and restarts in the case of a crash, its execution is scheduled in the crontab.

## Run Function on Reboot 
If the instrument crashes during deployment, the payload function must be restarted without user intervention. To accomplish this, cron can be used to always initiate the IRCSP-MAIN function on reboot by following the steps below:

1. open crontab (editor is set to [vim](https://vim.rtorr.com/))
> ~$ crontab -e
2. type i to be able to edit and add entry to  initialize on reboot.  Add the following line at the end of the comment block and save and exit by clicking Esc and then typing :wq
> ~$ @reboot /path/to/script/IRCSP-MAIN
3. reboot to set changes 
4. check that crontask is active by running the following
> ~$ sudo systemctl status cron.service

Note that cron will run this process in the background. 
