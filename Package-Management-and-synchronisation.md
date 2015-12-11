We use the default gentoo package manager **portage**.
To synchronise our nodes we use *robert* as our build node and share binary packages.

Also see [gentoo wiki](https://wiki.gentoo.org/wiki/Binary_package_guide#Creating_binary_packages)

## Setup Server node
* edit `/etc/portage/make.conf` to build binaries
 * `FEATURES="buildpkg"`
* export binaries via *NFS*  
  * `/etc/exports` : `/usr/portage/packages <clients>(ro,no_subtree_check,root_squash)`  
  * `/etc/init.d/NFS restart`  
  * add NFS to runlevel

## Setup Client
* mount binaries 
 * `/etc/fstab` : `robert:/usr/portage/packages      /usr/portage/packages    nfs    defaults    0 0`
 * `mount /usr/portage/packages/`
* edit `/etc/portage/make.conf`
 * `EMERGE_DEFAULT_OPTS="--usepkgonly  --rebuilt-binaries"`

## Usage
### Install package
* Test building package: `emerge -p <package name>`
* build package on *robert*: `emerge -a <package name>`
* install on other nodes: `emerge -a <package name>`
### Update
* TODO
### uninsatall
* on all nodes: `emerge --unmerge <package name>`
### clean old packages
* on one node: `emaint binhost`


