Obtain the latest CMPforOpenSSL sources as usual:
* `git clone https://github.com/mpeylo/cmpossl.git`

Prepare a zip file containing the CMP sources and documentation:
* `cd cmpossl`
* `ln -s man1 doc/apps`
* `ln -s man3 doc/crypto`
* `zip ../CMPforOpenSSL-1.0.2.zip crypto/cmp/{cmp_int.h,cmp_{???,http}.c} crypto/crmf/{crmf_int.h,crmf_???.c} apps/cmp.c include/openssl/{cmp.h,crmf.h} doc/crypto/CMP_*.pod doc/apps/cmp.pod`
* `cd ..

Obtain the OpenSSL 1.0.2 sources you want and unpack it, for instance:
* `tar xzf openssl-1.0.2m.tar.gz`
* `cd openssl-1.0.2m`
* `unzip    ../CMPforOpenSSL-1.0.2.zip`
* `unzip -o ../CMPforOpenSSL-1.0.2-meta.zip`

* `perl -pi~ -e "s/cms /cms cmp crmf /" Makefile.org`
* `perl -pi~ -e "s/cms /cms cmp /" apps/Makefile`
* `./config no-tests shared --debug`       &mdash; (and/or other options)
* `perl -pi~ -e "s/cms.o /cms.o cmp.o /" apps/Makefile`
* `make depend`                            &mdash; (may not be strictly needed)
* `make update`

* `make`
* `make install`                    &mdash; (optional)
