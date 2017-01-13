## Continuous Integration with `wspackager`
Continuous Integration works well with wspackager as it doesn't require any user-input and can be downloaded directly from npm. The following example is the setup I'm using myself. Feel free to change any of these steps, but this is my solution that works.

### Why would I want to automate packaging?
I host my own package update server for my WCF/WSC libraries on [thunderstorm.padarom.io](https://thunderstorm.padarom.io) running my open-source [package-server library](https://github.com/padarom/thunderstorm). As all of my packages are hosted in public or private Git repositories I wanted the version on my update server to update every time I push a new release to GitHub.

## 1. Install the update server on your webspace
Follow the installation procedures of my [Thunderstorm](https://github.com/padarom/thunderstorm) package to set up your update server and create an FTP user with 

## 2. Create a .travis.yml file in your package repo
This is an example .travis.yml that should work the same mine do:
```yaml
language: node_js # We want to run a node.js environment
before_script: npm install -g wspackager
script: wspackager
branches:
  only: master
git:
  depth: 3
env:
  global:
    - IDENTIFIER=com.example.plugin.tar
    - FTP_HOST=ftp://ftp.example.com/path/to/thunderstorm/upload
    - secure: "..." # This is an encrypted version of the ftp username (FTP_USER)
    - secure: "..." # This is an encrypted version of the ftp password (FTP_PASSWORD)

after_success: curl --ftp-create-dirs -T $IDENTIFIER -u $FTP_USER:$FTP_PASSWORD $FTP_HOST
```
Follow [this guide](https://docs.travis-ci.com/user/environment-variables/) to find out how to encrypt sensitive information (like FTP credentials) in your .yml.

## 3. Add your repository to TravisCI
Visit [travis-ci.org](https://travis-ci.org/) and register (if you aren't registered already) with your GitHub user. Give Travis the permission to load your repositories and activate the CI for your package's repository.

## 4. Commit and push changes to your repository
Every push to your repository will now trigger Travis to run `wspackager` on its source code and upload it to your package update server via FTP. Thunderstorm will then detect the package's existance and provide it to any WCF/WSC applications listening to your update server.