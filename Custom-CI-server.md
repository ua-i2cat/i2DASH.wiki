# Detailed installation notes

CI server OS: Debian Wheezy

## Compiler
Wheezy provides version 4.7 of gcc but we need version 4.8 as we use C++11. Therefore, we changed to Jessie (testing) repositories only for the gcc packages in the following way:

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

## Doxygen
Same thing happens with Doxygen. We need vesion 1.8.3 but Wheezy provides 1.8.1

We need the following pins

    Package: doxygen*
    Pin: release a=jessie
    Pin-Priority: 910

    Package: libobjc*
    Pin: release a=jessie
    Pin-Priority: 910

    Package: libclang*
    Pin: release a=jessie
    Pin-Priority: 910
