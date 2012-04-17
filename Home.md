## Preparing Code from GitHub

To get a workable source tree from the latest code on GitHub, run the following commands on a bash prompt.  (You will need to have _git_ and _libtool_ installed, which should also require _autoconf_ and _automake_ as dependencies.)

    git clone https://github.com/dm0-/window_merge.git
    cd window_merge
    mkdir m4
    autoreconf -fi

The current directory should now have the configure script and be ready to build.

## Building and Installing the Plugin

### Windows

For Microsoft Windows, see [these instructions](https://github.com/dm0-/window_merge/wiki/Compiling-for-Windows) for one way to compile with MinGW.  (This is the method used to create window_merge.dll on the downloads page.)

You could also try the [method recommended by Pidgin developers](http://developer.pidgin.im/wiki/Scripting%20and%20Plugins#HowdoIcompileapluginWindows).  It is fairly straightforward to create a _local.mak_ file and adapt an existing _Makefile.mingw_ from the ticker plugin, for example.

### Unix

Pidgin development files are required to compile this plugin.  Distribution-provided packages will probably be named either _pidgin-devel_ or _pidgin-dev_.  For a sane build environment, the following commands should build and install the plugin for your user account.

    ./configure
    make install plugindir=~/.purple/plugins

The install command can also be run as root without overriding the _plugindir_ variable to install the plugin globally, making it available to all users.  Note _make install_ will also install a libtool archive file, which probably isn't necessary on a modern system.

### GNU/Linux (RPM-based)

A spec file for building RPMs is included in with the source on GitHub.  It was written for Fedora, but should be generally usable.  The following steps will build the RPM on Fedora.

First set up a build tree.

    su -c 'yum -y install redhat-rpm-config rpmdevtools yum-utils' -
    rpmdev-setuptree

Next download the spec file and install its build dependencies.

    pushd $(rpm -E %_specdir)
    curl -LO https://raw.github.com/dm0-/window_merge/master/pidgin-window_merge.spec
    su -c "yum-builddep -y $PWD/pidgin-window_merge.spec" -
    popd

At this point, the spec file can be modified to specify a different version or particular a GitHub commit.  This step will simply download the source for the released version given in the spec.

    pushd $(rpm -E %_sourcedir)
    curl -LO $(sed -n 's/^Source0://p' < $(rpm -E %_specdir)/pidgin-window_merge.spec)
    popd

Finally build and install the RPM.

    rpmbuild -ba $(rpm -E %_specdir)/pidgin-window_merge.spec
    su -c "yum install $(rpm -E %_rpmdir)/$(uname -m)/pidgin-window_merge-[0-9]*.rpm" -

## Translations

The source is currently in a quasi-i18n-ready state because I barely trust myself to produce intelligible English strings, let alone in other languages.  If anyone would like to contribute translations, please create a GitHub issue to that effect, and I will clean up the source to create a usable POT file for translators.