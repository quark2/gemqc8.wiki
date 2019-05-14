```
scram p -n dqmdraw CMSSW CMSSW_10_6_0_pre4
cd dqmdraw/src
cmsenv
git cms-init
git clone git@github.com:quark2/gemqc8.git ../tmp/gemqc8
find ../tmp/gemqc8 -type d | grep -v '.git' | sed -r 's/..\/tmp\/gemqc8\///g' | xargs mkdir -p
for name in `find ../tmp/gemqc8 -type f | grep -v '.git'` ; ln $name `echo $name | sed -r 's/..\/tmp\/gemqc8\///g'`
scram b -j 16
```