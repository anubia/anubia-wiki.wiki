I tried to print a QR-code in the reports but I got this error

`ERROR: Can't setFont(Times-Roman) missing the T1 files?`

Ant the solution is:

`cd /usr/lib/python2.7/dist-packages/reportlab/`

`mkdir fonts`

`cd fonts`

`wget http://www.reportlab.com/ftp/fonts/pfbfer.zip`

`unzip pfbfer.zip`