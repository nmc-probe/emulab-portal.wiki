# Tracking Upstream Emulab Stable

```
git clone git@github.com:nmc-probe/emulab-portal.git
```

Then merge in changes from the upstream stable git repo:

```
cd emulab-nome
git remote add upstream https://gitlab.flux.utah.edu/emulab/emulab-stable.git
git checkout master
git fetch upstream
git merge upstream/master
```

The changes that need to be merged should be confined to the www/ subdirectory.

# Differences from Emulab Stable

## Logos

* www/CMU_logo.jpg
* www/PDL-logo.jpg
* www/fancy-header-portal.png
* www/fancy-sheader-portal.png
* www/irhpitlogo.jpg
* www/lanl.jpg
* www/nmc-logo.jpg


## index-nonmain.html

Added PRObE links

## menu.php3

Added PRObE logo, links to our partners there but commented out because things looked ugly