Lest I forget...

* Update assembly versions
* Update changelog
* Publish .zip on lechnology.com website
* Create news post for release
  * Don't forget `KeeAgent News` tag
* Update debian package changelog

        gbp dch -R

* Publish package on dlech/keepass2-plugins[-beta] ppa (launchpad)

        gbp buildpackage -S --git-tag
        dput ppa:dlech/keepass2-plugins-beta ../keepass2-plugin-keeagent_*.changes

* Update update.lechnology.com version file