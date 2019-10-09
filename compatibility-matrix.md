# GSH Compatibility Matrix

GSH needs an OpenSSH version >= 6.8. This is because GSH uses `AuthorizedPrincipalsCommand` feature.

| Operational System            | OpenSSH version | Compatible?      | Alternative?     |
|-------------------------------|-----------------|------------------|------------------|
| Centos/Red-Hat/Oracle Linux 5 | 4.3             | No               | compile your RPM |
| Centos/Red-Hat/Oracle Linux 6 | 5.3             | No               | compile your RPM |
| Centos/Red-Hat/Oracle Linux 7 | 7.4             | Yes              | -                |
| Centos/Red-Hat/Oracle Linux 8 | 7.8             | Yes              | -                |
| Fedora 29                     | 7.9             | Yes              | -                |
| Fedora 30                     | 8.0             | Yes              | -                |
| Fedora 31                     | 8.0             | Yes              | -                |
| Fedora 32                     | 8.1             | Yes              | -                |
| Debian 10 (buster)            | 7.9             | Yes              | -                |
| Debian 9 (stretch)            | 7.4             | Yes              | -                |
| Debian 8 (jessie)             | 6.7             | No               | compile your DEB |
| Ubuntu 19.04 (disco)          | 7.9             | Yes              | -                |
| Ubuntu 18.04 (bionic)         | 7.6             | Yes              | -                |
| Ubuntu 16.04 (xenial)         | 7.2             | Yes              | -                |
| ArchLinux                     | 8.0             | Yes (since 2015) | -                |
| openSUSE Tumbleweed           | 7.9             | Yes              | -                |
| openSUSE Leap 15.1            | 7.9             | Yes              | -                |
| openSUSE Leap 15.0            | 7.6             | Yes              | -                | 

