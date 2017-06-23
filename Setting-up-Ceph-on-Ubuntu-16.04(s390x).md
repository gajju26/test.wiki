The instructions provided below specify the steps to set up Ceph on Ubuntu 16.04.

### Prerequisites:
* 4 nodes with Ubuntu 16.04 server installed and should be on some network.
* Root privileges on all nodes
* Use the following hostname / IP address setup
   
   ceph-admin                   x.x.x.x

   mon1                         x.x.x.x

   osd1                         x.x.x.x

   osd2                         x.x.x.x

## Step 1: Configure All Nodes
_**Note:** Perform the below steps as root user._
1. Add following repository on all the nodes.
```bash
echo "deb http://ftp.de.debian.org/debian stretch main" > /etc/apt/sources.list.d/ceph.list 
apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 8B48AD6246925553 7638D0442B90D01
```
2. Create a new user named 'cephuser' on all nodes.
```bash
useradd -m -s /bin/bash cephuser
passwd cephuser
echo "cephuser ALL = (root) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/cephuser
chmod 0440 /etc/sudoers.d/cephuser
sed -i s'/Defaults requiretty/#Defaults requiretty'/g /etc/sudoers
```

3. Install and Configure NTP
```bash
sudo apt-get install -y ntp ntpdate ntp-doc
ntpdate 0.us.pool.ntp.org
systemctl enable ntp
systemctl start ntp
```
