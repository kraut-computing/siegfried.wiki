insatalation und einrichten TODO

## Übersicht
Der puppet _haupt configuartions ortner_ liegt unter `/etc/puppetlabs/`.

Unter `.../puppet/` liegt die `puppet.conf`; die Manifeste und module liegen unter  `.../code/enviroments/production/`
da wir zur Zeit nur ein _puppet enviroment_ haben (_production_).

Die _enviroments_ haben jewails drei unterortner: `files` für alle möglichen datein, die von puppet verwaltet werden, `modules` in dem die _module_ liegen (externe und eigene) und `manifests` in dem die _Manifeste_ liegen.
_Manifeste_ sind die Datein, mit denen man puppet die anweisungen gibt was syncronesiert werden soll (z.B.: welche user angelegt werden sollen, welche datein wo hin gehören, welche Packete instaliert werden, welche services laufen sollen, ...). Die _Manifeste_ greifen dabei auf die _Module_ zurück. Sie behinhalten die anweisungen die zum syncronesieren nötig sind (z.B.: wie beuzer angelegt werden, wie Packete insatliert werden (`emerge`), wie services (NTP, NFS, ssh, ...) zu steurn sind, ...).

Wenn die _Module_ eingerichtet sind, wir die konfiguration der _Module_ nur noch über die _Manifeste_ gemacht. **Änderungen sind also nur unter `manifests` nötig! Alles andere sollte dringend abgesprochen werden!**

## Module
The modules are located at `/etc/puppetlabs/code/environments/production/modules/`

These packages are **external**:
* [Whatboc-**portage**](https://github.com/whatbox/PortageGT)

**Don't make any changes to them!** They are managed from a _manifests_.

To install an external module on _puppet master node_: `puppet module install <MODULE NAME>`

### Write a own module
see also [Quick Start Guide](http://docs.puppetlabs.com/puppet/4.3/reference/quick_start_helloworld.html)

Each module has manifests `.../modules/<MODULE_NAME>/manifets/`. the default manifest is `init.pp` but you can add more (`<className>.pp`).
Every manifest in a module contains a single class. The file name and the class name matches:
* `init.pp`: a special case that contains a class named after the module
* `<className>.pp`: a class called `<MODULE_NAME>::<className>`



**Note:** Puppet also creates another module directory: /opt/puppetlabs/puppet/modules. Don’t modify or add anything in this directory, including modules of your own.

## important commands
* `puppet parser validate <MANIFEST>` ensure that there are no errors in the manifest
* `puppet agent -t` trigger a Puppet run 