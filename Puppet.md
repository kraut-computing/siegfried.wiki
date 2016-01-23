insatalation und einrichten TODO


## Module
The modules are located at `/etc/puppetlabs/code/environments/production/modules/`

These packages are **external**:
* [Whatboc-**portage**](https://github.com/whatbox/PortageGT)

**Don't make any changes to them!** They are managed from a _master_ module.

To install an external module on _puppet master node_: `puppet module install <MODULE NAME>`



**Note:** Puppet also creates another module directory: /opt/puppetlabs/puppet/modules. Don’t modify or add anything in this directory, including modules of your own.