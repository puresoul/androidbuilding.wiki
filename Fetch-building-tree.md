
**Get and install repo**

`curl http://commondatastorage.googleapis.com/git-repo-downloads/repo > /usr/local/bin/repo`

`chmod 777 /usr/local/bin/repo`

**Install dependencies**


`apt-get install git-core gnupg flex bison gperf libsdl1.2-dev libesd0-dev libwxgtk2.8-dev squashfs-tools build-essential zip curl libncurses5-dev zlib1g-dev openjdk-6-jre openjdk-6-jdk pngcrush schedtool libxml2 libxml2-utils xsltproc lzop libc6-dev schedtool g++-multilib lib32z1-dev lib32ncurses5-dev lib32readline gplv2-dev gcc-multilib`

**Init git repo**

`repo init -u git://github.com/CyanogenMod/android.git -b cm-11.0`

`repo init -u https://github.com/omnirom/android.git -b android-4.4`

**Sync repo**

`repo sync`