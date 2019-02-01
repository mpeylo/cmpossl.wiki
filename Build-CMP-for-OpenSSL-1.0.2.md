Obtain the latest CMPforOpenSSL sources as usual:
* `git clone https://github.com/mpeylo/cmpossl.git`

Prepare a zip file containing the CMP sources and documentation:

    cd cmpossl
    ln -s ../../include/openssl/cmp.h crypto/cmp/
    ln -s ../../include/openssl/crmf.h crypto/crmf/
    ln -s man1 doc/apps
    ln -s man3 doc/crypto
    zip ../CMPforOpenSSL-1.0.2.zip crypto/cmp/{cmp{,_int}.h,cmp_{???,http}.c} crypto/crmf/{crmf{,_int}.h,crmf_???.c} apps/cmp.c include/openssl/{cmp.h,crmf.h} doc/crypto/CMP_*.pod doc/apps/cmp.pod
    cd ..

Obtain the OpenSSL 1.0.2 sources you want and unpack them, for instance:

    wget https://www.openssl.org/source/openssl-1.0.2m.tar.gz
    tar xzf openssl-1.0.2m.tar.gz
    cd openssl-1.0.2m

Insert the CMP sources, overwrite some meta files, and patch some other ones using [CMPforOpenSSL-1.0.2-meta.zip](https://github.com/openssl/openssl/raw/8478f278372287e6ba035ccf00b09ab24708ee3c/Configurations/CMPforOpenSSL-1.0.2-meta.zip):

    unzip ../CMPforOpenSSL-1.0.2.zip
    unzip -o ../CMPforOpenSSL-1.0.2-meta.zip
    perl -pi~ -e "s/cms /cms cmp crmf /" Makefile.org
    perl -pi~ -e "s/cms /cms cmp /" apps/Makefile

Configure as usual:
* `./config no-tests shared --debug`       &mdash; (and/or other options)

Patch apps/Makefile again, add compatibility decls to openssl/include/{cmp.h,crmf.h} and update various meta files:

    perl -pi~ -e "s/cms.o /cms.o cmp.o /" apps/Makefile
    perl -pi~ -e 's@#endif /\* !defined OSSL_HEADER_CMP_H \*/@/* BEGIN ERROR CODES */\n#endif /* !defined OSSL_HEADER_CMP_H */@' include/openssl/cmp.h
    perl -pi~ -e 's@#endif /\* !defined OSSL_HEADER_CRMF_H \*/@/* BEGIN ERROR CODES */\n#endif /* !defined OSSL_HEADER_CRMF_H */@' include/openssl/crmf.h
    perl -pi -e 's@DEFINE_STACK_OF\(OSSL_CRMF_MSG\)@#define DEFINE_STACK_OF(T)\n#define X509_PUBKEY_get0(x)((x)->pkey)\n#define uint64_t long\n#define ASN1_INTEGER_get_uint64(pvar, a) ((*(pvar)=ASN1_INTEGER_get(a)) != -1)\nDEFINE_STACK_OF(OSSL_CRMF_MSG)@' include/openssl/crmf.h
    touch include/openssl/{cmp,crmf}err.h
    perl util/mkerr.pl -write crypto/{cmp,crmf}/*.c
    touch apps/progs.pl
    make depend  # may not be strictly needed
    make stacks && make errors

Build as usual:
* `make`
* `make install`                    &mdash; (optional)
