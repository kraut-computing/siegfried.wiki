# 
The following things are managed via _Puppet_:
* [Packages](Package-Management-and-synchronisation): `10_packages.pp`
* Users/Groups (inc. sudoers): `90_users.pp` 
* Services/Deamons: `30_users.pp`
* Masage of the Day: the notice that appear when uses look in `99_misc.pp`


# insatalation und einrichten TODO
**TODOD**

* pupetmaster starten: `/etc/init.d/puppetmaster start` und beim boot starten `rc-update add puppetmaster default` auf dem _master node_
* auf allen nodes puppet agent starten: `/etc/init.d/puppet start` und beim boot laden `rc-update add puppet default`

# Information about puppet
## Übersicht
Der puppet _haupt configuartions ortner_ liegt unter `/etc/puppetlabs/`.

Unter `.../puppet/` liegt die `puppet.conf`; die Manifeste und module liegen unter  `.../code/enviroments/production/`
da wir zur Zeit nur ein _puppet enviroment_ haben (_production_).

Die _enviroments_ haben jewails drei unterortner: `files` für alle möglichen datein, die von puppet verwaltet werden, `modules` in dem die _module_ liegen (externe und eigene) und `manifests` in dem die _Manifeste_ liegen.
_Manifeste_ sind die Datein, mit denen man puppet die anweisungen gibt was syncronesiert werden soll (z.B.: welche user angelegt werden sollen, welche datein wo hin gehören, welche Packete instaliert werden, welche services laufen sollen, ...). Die _Manifeste_ greifen dabei auf die _Module_ zurück. Sie behinhalten die anweisungen die zum syncronesieren nötig sind (z.B.: wie beuzer angelegt werden, wie Packete insatliert werden (`emerge`), wie services (NTP, NFS, ssh, ...) zu steurn sind, ...).

Wenn die _Module_ eingerichtet sind, wir die konfiguration der _Module_ nur noch über die _Manifeste_ gemacht. **Änderungen sind also nur unter `manifests` nötig! Alles andere sollte dringend abgesprochen werden!**

Manifeste werden imme in alpfabetischer reinfolge ausgeführt.


## Module
The modules are located at `/etc/puppetlabs/code/environments/production/modules/`

To execute a _module_ you have to add it in the _main manifests_ (`.../manifests/`) `class { '<class_name>' : <Parameters>}` or `include <class_name>`

**Note:** Puppet also creates another module directory: /opt/puppetlabs/puppet/modules. Don’t modify or add anything in this directory, including modules of your own.

### External Modules
These packages are **external**:
* [Whatboc-**portage**](https://github.com/whatbox/PortageGT)
* [puppetlabs-**ntp**](https://forge.puppetlabs.com/puppetlabs/ntp/readme)
* [saz-**sudo**](https://forge.puppetlabs.com/saz/sudo)

**Don't make any changes to them!** They are managed from a _main manifest_.

To install an external module on _puppet master node_: `puppet module install <MODULE NAME>`

### Own Modules
see also [Quick Start Guide](http://docs.puppetlabs.com/puppet/4.3/reference/quick_start_helloworld.html),
[Module Fundamentals](http://docs.puppetlabs.com/puppet/3.8/reference/modules_fundamentals.html) and
[Beginner's Guide to Modules](http://docs.puppetlabs.com/guides/module_guides/bgtm.html)

Each module has a manifests `.../modules/<MODULE_NAME>/manifets/`. the default manifest is `init.pp` but you can add more (`<className>.pp`).
Every manifest in a module contains a single class. The file name and the class name matches:
* `init.pp`: a special case that contains a class named after the module
* `<className>.pp`: a class called `<MODULE_NAME>::<className>`

This modules created by our self:
* **accounts**: manage user accounts and groups 


## Important commands
* `puppet parser validate <MANIFEST>` ensure that there are no syntax errors in the manifest (no massage is good)
* `puppet agent -t` trigger a Puppet run 
* `puppet resource <class> <instance>` show the puppet code to ensure the current state of a _instance_ from _class_ (e.g. `puppet resource user root`)