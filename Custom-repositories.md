Will be supported in version 4.1+ (to be specified later, now only in alpha version)

Sword repository should contain manifest json file of the following format:

```
{
  name: "AndBible test",
  description: "Test module repository maintained by AndBible development team",
  manifestUrl: "https://andbible.github.io/data/andbible/test/manifest.json",
  type: "sword-https",
  host: "andbible.github.io",
  catalogDirectory: "/data/andbible/test",
  packageDirectory: "/data/andbible/test/zip"
}

```
In this example, repository structure will be found in https://andbible.github.io/data/andbible/test (AndBible will look for mods.d.tar.gz file for module conf files index) and module zip files in https://andbible.github.io/data/andbible/test/zip. Only HTTPS repositories are supported (i.e. type can be only sword-https).