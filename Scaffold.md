# Scaffold

Scaffold a new vsd project

`vsd -c myapp` (Linux/MAC only).

The command will create a new `vsd-web` project.

It's a simple bash script that clones a base repository, makes some minor replacements, installs npm dependencies and runs the build. It should take about 30 seconds.

You can run these steps yourself if you wish but the scaffold makes it much easier.

There are 6 different boilerplate types. Use the `-t` argument.

E.g. `vsd -c myapp -t api` Will create an `api` project called `myapp`.

1. api
  - Minimal use for simple hapi api service projects
2. web
  - For simple a hapi website
3. gov.uk web
  - For a gov.uk themed hapi website
4. gov.uk flood web
  - For a gov.uk (flood) themed hapi website
5. Admin LTE dashboard
  - For a [dashboard](https://almsaeedstudio.com/themes/AdminLTE/index2.html) website
6. VSD Web (Default)
  - Like number 2. but with a demo DB, mongoose components and a starter routing table.


