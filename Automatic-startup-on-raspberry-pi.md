Create a service file for pyaprstracker using the following command: 

_**sudo nano /etc/systemd/system/pyaprstracker.service**_

Paste the following: 

***


``[`Unit]``

``Description=PyAprsTracker``

``After=direwolf.service``

``Reaquires=direwolf.service``

``[Service]``

``Type=forking``

``ExecStartPre=screen -S direwolf -dm bash -c "direwolf -t0 -c /home/<YOUR_USER>/direwolf.conf"``

``ExecStart=screen -S aprstracker -dm bash -c "/home/<YOUR_USER>/PyAprsTracker/.venv/bin/python /home/<YOUR_USER>/PyAprsTracker/aprstracker.py"``

``Restart=always``

``User=<YOUR_USER>``

``Group=<YOUR_USER>``

``[Install]``

``WantedBy=default.target``


***



Make sure to replace all instances of “<YOUR_USER>” with your username without the  brackets. 

Save the file, and issue the following commands:
 

_**sudo systemctl --user daemon-reload**_

_**sudo systemctl enable pyaprstracker.service**_

_**sudo systemctl start pyaprstracker.service**_

Now direwolf will be running in a “screen” session under the conext of our user. At any given time  you can attach yourself to the direwolf instance with: _**screen -r direwolf**_ or to the aprstracker instance with: _**screen -r aprstracker**_

To detach from the instance, press _**CTRL + A**_, and then press your “_**d**_” key.
