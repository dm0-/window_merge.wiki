This page outlines how to build the Pidgin Window Merge plugin with MinGW to be used on Microsoft Windows.

These instructions are written for the GNU/Linux distribution Fedora.  If you do not have Fedora installed, the least intrusive way to build this plugin would be to [download a Fedora Live CD image](https://get.fedoraproject.org).  Note the ISO can be burned to a disc, installed to a USB stick, or run virtually.  (The instructions are confirmed to work with Fedora 16 running in a diskless virtual machine given 1GB of memory.)  A Live CD will allow you to run the following steps without installing anything to your hard drives.

The commands given here are all to be copied and pasted into a terminal displaying a bash prompt.  You can open a terminal by navigating the _Applications_/_System Tools_ menus or by pressing Alt+F2 and entering _gnome-terminal_.

**Only run this if you are using a Live CD.  It will disable system updates.**  The reason to disable system updates is that a while after a Fedora release, enough package updates could be downloaded as dependencies to use all the available storage/memory and freeze the Live CD.  If you have Fedora installed on a hard drive, this will not happen to you so _don't run this step_.

    su -c 'sed -i -e s/enabled=1/enabled=0/ /etc/yum.repos.d/fedora-updates.repo' -

## Building GtkSpell for MinGW
One of the libraries needed by the Pidgin build process for Windows, GtkSpell, is not packaged in Fedora.  We will build an RPM for it in the next few steps.  First, install some packages for RPM development.

    su -c 'yum -y install redhat-rpm-config rpmdevtools yum-utils' -

You can download a pre-built source RPM for it here.

    curl -LO https://sites.google.com/site/dm0uploads/pwm/mingw32-gtkspell-2.0.16-1.fc16.src.rpm

Next, retrieve the libraries and tools required to build GtkSpell.

    su -c "yum-builddep -y '$PWD/mingw32-gtkspell-2.0.16-1.fc16.src.rpm'" -

Now build the package.

    rpmbuild --rebuild mingw32-gtkspell-2.0.16-1.fc16.src.rpm

Finally, install the RPM that was just created.

    su -c "yum --nogpgcheck -y install '$(rpm -E %_rpmdir/noarch)'/mingw32-gtkspell-2.0.16-*.rpm" -

## Building Window Merge with Pidgin

With GtkSpell and its dependencies installed, there is one more library needed to build Pidgin.

    su -c 'yum -y install mingw32-libxml2' -

Now we are ready to download and get into the Pidgin source.

    curl -L https://downloads.sourceforge.net/pidgin/pidgin-2.10.1.tar.bz2 | tar -xj
    cd pidgin-2.10.1

The build process needs to know the locations of some MinGW tools.  This file download into the top Pidgin directory will define everything necessary.

    curl -LO https://sites.google.com/site/dm0uploads/pwm/local.mak

Pidgin still specifies a compiler flag that was obsoleted and removed, and it now causes errors.  Get rid of it, then move to the Pidgin plugins directory.

    sed -i -e 's/ -mno-cygwin//' libpurple/win32/global.mak
    cd pidgin/plugins

**Please do not use this step until a release for 0.2 is available...** If you want to build a released version of the plugin, enter the following commands (specifying the version).  **Only run either this or the following step.**

    curl -L https://github.com/downloads/dm0-/window_merge/window_merge-0.2.tar.gz | tar -xz
    cd window_merge-0.2

If you want to build the latest code on GitHub, run the following to download and prepare everything.  **Only run either this or the previous step.**

    su -c 'yum -y install git libtool' -
    git clone https://github.com/dm0-/window_merge.git
    cd window_merge
    mkdir m4
    autoreconf -fi

Download the file defining the build process for Windows.

    curl -LO https://sites.google.com/site/dm0uploads/pwm/Makefile.mingw

Compile the plugin.

    ./configure
    make -f Makefile.mingw clean all

## Installing Window Merge in Windows

The finished plugin should now be the file _window_merge.dll_ in the current directory.  How to get that file to your Windows installation will depend on how you are running Fedora.  You could enter the following command to open the file browser.

    nautilus .

It should display hard drives on the side bar, which you could use to access your Windows installation.  The file _window_merge.dll_ can simply be dragged into the appropriate disk.  If all else fails, the file can be uploaded to the web from Fedora and later downloaded to Windows.

Once _window_merge.dll_ is available on your Windows installation, it should be placed in your _Application Data\\.purple\\plugins_ or _AppData\\.purple\\plugins_ folder in your home directory, depending on which version of Windows you are using.  You also may need to create the _plugins_ folder if it doesn't exist.

If everything went successfully, you should now see _Window Merge_ in your Pidgin plugin list.