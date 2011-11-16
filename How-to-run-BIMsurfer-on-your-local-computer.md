# How to run BIMsurfer on your local computer

When BIMsurfer is run on a webserver there should be no problems. However, browsers implement several security measures to ensure that web pages cannot access you local computer when you run an app on your computer.

For this reason, if you wish to run BIMsurfer locally you must choose one of the following approaches...

## If you have python installed...
It is very easy to start a little webserver. 

* In your operating system's terminal, navigate to the folder that contains BIMsurfer (I.e. where the `index.html` file is located)
* Then run this command:

    > python -m SimpleHTTPServer

* Point your web browser to the url `http://localhost:8000` and BIMsurfer should show up!

## If you have NodeJS installed...

TODO

## If you want to disable web security...

Please note that this approach is **not** recommended for general usage because it can lead to your computer being compromised! It is mostly useful for quick tests and code development.

* To disable web security on chrome run it with these flags:

    > google-chrome --enable-webgl --allow-file-access-from-files

* To disable web security on chromium is more-or-less identical:

    > chromium-browser --enable-webgl --allow-file-access-from-files

* To disable web security in firefox:

   TODO

* *Note: to speed things up it might also be useful to create shortcuts like these on ubuntu:*

* For chrome:

    /opt/google/chrome/google-chrome %U --enable-webgl --allow-file-access-from-files --disable-web-security

* For chromium:

    /usr/bin/chromium-browser %U --enable-webgl --allow-file-access-from-files --disable-web-security