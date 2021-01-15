For the purposes of this documentation, the assumed monoRTM NFL release version is v5.4. The steps for a new release are:

1. Push new code to a branch and submit merge/pull request:

```
git clone --recursive git@github.com:AER-RC/monoRTM.git
cd monoRTM
git branch v5.4
git checkout v5.4
... (copy over modified files)
git commit -a -m 'code changes for monoRTM v5.4'
git push origin v5.4
```

Merging and pulling should be done in the [web interface](https://github.com/AER-RC/monoRTM/branches).

Alternatively, commit and push new code to master branch:

```
git clone --recursive git@github.com:AER-RC/monoRTM.git
cd monoRTM
... (copy over modified files)
git commit -a -m 'code changes for monoRTM v5.4'
git push origin master
```

2. Draft a [new release](https://github.com/AER-RC/monoRTM/releases). Tag and Release Title should be `v5.4`, and Target should be `master`. What's New bullets should be added in description.

3. Update Wiki pages (certainly [What's New](https://github.com/AER-RC/monoRTM/wiki/What's-New), possibly others like [References and Publications](https://github.com/AER-RC/monoRTM/wiki/References-and-Publications))

4. update `README.md` files ([Cloning the Latest Release](https://github.com/AER-RC/monoRTM#cloning-the-latest-release-) section and anything else that might refer to previous release)

5. Download Release/Tag into `/nas/project/rc_static/models/aer_monortm` or model of interest

```
mkdir monortm_v5.4
cd monortm_v5.4
wget --output-document monortm_v5.4.tar.gz https://github.com/AER-RC/monoRTM/archive/v5.4.tar.gz
tar xvf monortm_v5.4.tar.gz
mv monoRTM-5.4/ monortm
```

6. Local version update

This procedure is identical to the one for [LBLRTM](https://github.com/AER-RC/LBLRTM/wiki/LBLRTM-New-Release-Procedure).
