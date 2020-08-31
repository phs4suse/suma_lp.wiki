# Welcome to the SUMA LivePatching Kernel wiki!

Here are the instructions to recreate:

These instructions are assuming the working directory to be ```/srv/www/htdocs/pub/lifecycle/``` on the SUSE Manager server


To create the final HTML output

Download the corresponding ```lifecycle-data-sle-module-live-patching-<version>.noarch.rpm``` from SCC.

Examples:

```lifecycle-data-sle-module-live-patching-1-10.67.1.noarch.rpm``` -- for SLE15

```lifecycle-data-sle-module-live-patching-15-4.33.1.noarch.rpm``` -- for SLE12
  
Extract the lifecycle file(s) to be used. 

Example:


```
rpm2cpio lifecycle-data-sle-module-live-patching-15-4.33.1.noarch.rpm | cpio -ivd ./usr/share/lifecycle/data/sle-module-live-patching.lifecycle
```

```
rpm2cpio lifecycle-data-sle-module-live-patching-1-10.67.1.noarch.rpm | cpio -ivd ./var/lib/lifecycle/data/sle-live-patching.lifecycle
```


All four commands need to be ran in this order.  

Following are examples of each command and the required options.  

The file names for the options are only suggestions and can be whatever you prefer, however, the mk_prehtml.sh and mk_html2.sh require the filenames used in the previous commands.

```./mk_lifecycle.sh 12-15clean_live-patching.txt```

```./mk_errata.sh 12-15raw_errata.txt 12-15clean_errata.txt 12-15clean_errata.csv```  

This will prompt for a SUMA login in order to run ```spacewalk-report errata-list-all``` and ```spacecmd errata details``` which is in the script.

```./mk_prehtml.sh 12-15clean_errata.csv 12-15clean_live-patching.txt 12-15clean_pre-html.csv```

```./mk_html2.sh 12-15clean_pre-html.csv 12-15final.csv SLE12-SLE15```

The resulting html page will be ```https:<sumaserver>/pub/lifecycle/<3rd arguement from mk_html2.sh>.LivePatching.html```

Example:  ```http://3.23.52.100/pub/lifecycle/SLE12-SLE15.LivePatching.html```


### For Live Patch kernels and expiration dates only, without the Advisory Names do the following:
```./mk_lifecycle_2.sh 12-15_livepatch-kernels.txt```

```./mk_html.sh 12-15_livepatch-kernels.txt 12-15test3.csv Test3_SLE12-SLE15 ```

This will create a 2 column html page and will not require a SUSE Manager API login.