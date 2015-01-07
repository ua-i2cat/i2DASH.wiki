Welcome to the i2DASH wiki!

Please follow the [[Setup Guide]] to build i2DASH

Our CI server is hosted on a Debian Wheezy distro. Wheezy provides version 4.7 of gcc but we need version 4.8 as we use C++11. Therefore, we changed to Jessie (testing) repositories only for the gcc packages in the following way:

A source to jessie was added to /etc/apt/sources.list:

    deb http://ftp.uk.debian.org/debian/ jessie main non-free contrib

/etc/apt/preferences was edited as such:

    Package: *
    Pin: release a=stable
    Pin-Priority: 900

    Package: gcc*
    Pin: release a=jessie
    Pin-Priority: 910

Then,

    $ sudo aptitude update
    $ sudo aptitude install gcc/jessie

We took the steps from this article: http://stackoverflow.com/questions/16311600/installing-gcc-4-8-on-debian

