This is valid for the `0.7.0` release, will be updated for later releases.

1. Check if the tests in Jenkins are passing.
2. Tag in git, also create a release branch and a new `-pre` tag in `develop`.
3. Build C/R/Python package on Jenkins, so that the packages are uploaded to the web server.
4. Submit the R package to CRAN. Wait until it goes through.
5. Create and upload the homepage:

  ```
  cd www
  make deploy
  ```
6. Write release notes as a Jekyll post, separate notes for R/C/Python, with a future date, so that it is not shown yet.
7. Upload the Python source package to Pypi

  ```
  cd interfaces/python
  python setup.py sdist register upload
  ```
  (or something like that, untested yet, will check)
8. Build the Python binary packages for Mac OS X and Windows

  For Mac OS X, simply run scripts/release-osx.sh to compile everything and create a disk image 
  in dist. For Windows, you have to do it manually :(
9. Check the download links on the homepage.
10. Send an email about the release to the `igraph-announce` mailing list
11. Send an email about the release to the R-packages mailing list, but don't forget that 
  there is a limit of one announcement per year, so only announce major new versions here.
12. Re-target every open bug targeted at the released version (i.e. those we were too 
  lazy to fix :)) to the next milestone.
13. Make a cappuccino and drink it slowly while sitting in an armchair.
