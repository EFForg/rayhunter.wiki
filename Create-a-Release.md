1. Bump the rayhuter version and make a PR like so:
```
git checkout main
git pull
git checkout -b version bump
sed -i "" -E 's/<old version>/<new version>/g' */Cargo.toml
```
2. Go to the actions page and view the latest action https://github.com/EFForg/rayhunter/actions
3. Download the release.tar file 
4. Move the tarball to a subdirectory rayhunter-<version>
5. Untar the file `tar -xv -C rayhunter-<Version> -f release.tar`
6. Zip the release directory `zip -r rayhunter-<version>.zip rayhunter-<version>`
7. Take a sha256 sum `sha256sum rayhunter-<version>.zip > rayhunter-version.zip.sha256`
8. Make a release, Upload the sha256 sum and release zip file 