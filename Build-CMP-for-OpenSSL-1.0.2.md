### **Note:** OpenSSL version 1.0.2 has reached end of maintenance in December 2019.<br> Please move on to OpenSSL 1.1.1, or even better 3.0, which currently are the officially supported versions.

## The below contents have become obsolete and are retained only for backward reference purposes.<br> Please use instead the general [README](https://github.com/mpeylo/cmpossl/#readme), which is still valid for use with OpenSSL 1.0.2.

**Warning**: despite the bulky compatibility quirks given below, recent CMPforOpenSSL versions likely may not build fully with OpenSSL 1.0.2 using this procedure, and the CLI (`apps/cmp.c`) will not work. Better use the standalone build described in [Simple, fast, and more stable way: dynamically linking with OpenSSL](Quick-Start#simple-fast-and-more-stable-way-dynamically-linking-with-openssl).

Obtain the latest CMPforOpenSSL sources as usual:
* `git clone https://github.com/mpeylo/cmpossl.git`

Prepare a zip file containing the CMP sources and documentation:

    cd cmpossl
    ln -s ../../include/openssl/cmp.h crypto/cmp/
    ln -s ../../include/openssl/crmf.h crypto/crmf/
    ln -s man1 doc/apps
    ln -s man3 doc/crypto
    zip ../CMPforOpenSSL-1.0.2.zip crypto/cmp/{cmp{,_int}.h,cmp_{???,http}.c} crypto/crmf/{crmf{,_int}.h,crmf_???.c} apps/cmp.c include/openssl/{cmp*.h,crmf.h} doc/crypto/CMP_*.pod doc/apps/cmp.pod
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

Configure as usual, but add two compatibility quirks suppressing warnings that must be ignored here:
* `./config no-tests shared --debug -Wno-discarded-qualifiers -Wno-incompatible-pointer-types`    &mdash; (and/or other options)

Patch `apps/Makefile again`, add compatibility decls to `openssl/include/{cmp.h,crmf.h}`, add some dummy header files, update various meta files, and disable `apps/cmp.c`:

    perl -pi~ -e "s/cms.o /cms.o cmp.o /" apps/Makefile
    perl -pi~ -e 's@#endif /\* !defined OSSL_HEADER_CRMF_H \*/@/* BEGIN ERROR CODES */
                    #endif /* !defined OSSL_HEADER_CRMF_H */@' include/openssl/crmf.h
    perl -pi~ -e 's@#endif /\* !defined OSSL_HEADER_CMP_H \*/@/* BEGIN ERROR CODES */
                    #endif /* !defined OSSL_HEADER_CMP_H */@' include/openssl/cmp.h
    perl -pi -e 's@DEFINE_STACK_OF\(OSSL_CRMF_MSG\)@
    #include <limits.h>
    #  define ossl_inline __inline
    #  define OPENSSL_FILE __FILE__
    #  define OPENSSL_LINE __LINE__
    #include <openssl/hmac.h>
    #  define EVP_MAC_CTX HMAC_CTX
    #  define EVP_MAC_CTX_new(n) OPENSSL_malloc(sizeof(HMAC_CTX))
    #  define EVP_MAC_init(mctx) HMAC_Init(mctx, basekey, bklen, m)
    inline int EVP_MAC_ctrl(EVP_MAC_CTX *ctx, int cmd, ...) { return 1; }
    #  define EVP_MAC_CTRL_SET_MD 0
    #  define EVP_MAC_CTRL_SET_KEY 0
    #  define EVP_MAC_update HMAC_Update
    #  define EVP_MAC_final HMAC_Final
    #  define EVP_MAC_CTX_free(mctx) OPENSSL_free(mctx)
    #  define EVP_MD_CTX_new()      EVP_MD_CTX_create()
    #  define EVP_MD_CTX_reset(ctx) EVP_MD_CTX_init((ctx))
    #  define EVP_MD_CTX_free(ctx)  EVP_MD_CTX_destroy((ctx))
    #  define ERR_R_PASSED_INVALID_ARGUMENT CRMF_R_NULL_ARGUMENT
    #  define int64_t long
    #  define ASN1_INTEGER_get_int64(pvar, a) ((*(pvar)=ASN1_INTEGER_get(a)) != -1)
    #  define ASN1_INTEGER_set_int64(a, v) ASN1_INTEGER_set(a, v)
    #  ifndef  DECLARE_ASN1_DUP_FUNCTION
    #   define DECLARE_ASN1_DUP_FUNCTION(type) DECLARE_ASN1_DUP_FUNCTION_name(type, type)
    #   define DECLARE_ASN1_DUP_FUNCTION_name(type, name) type *name##_dup(type *a);
    #   define X509_NAME_set(xn, name) X509_NAME_set((xn), (X509_NAME *)(name))
    #  endif
    #define DEFINE_STACK_OF(type) struct stack_st_##type;
    #define X509_PUBKEY_get0(x)((x)->pkey)
    #define uint64_t long
    #define ASN1_INTEGER_get_uint64(pvar, a) ((*(pvar)=ASN1_INTEGER_get(a)) != -1)
    DEFINE_STACK_OF(OSSL_CRMF_MSG)@' include/openssl/crmf.h

    perl -pi -e 's@#  define OSSL_CMP_PKISTATUS_keyUpdateWarning 6@#  define OSSL_CMP_PKISTATUS_keyUpdateWarning 6
    # ifndef  DECLARE_ASN1_DUP_FUNCTION
    #  define DECLARE_ASN1_DUP_FUNCTION(type) \\
              DECLARE_ASN1_DUP_FUNCTION_name(type, type)
    #  define DECLARE_ASN1_DUP_FUNCTION_name(type, name) \\
              type *name##_dup(type *a);
    #  define X509_NAME_set(xn, name) X509_NAME_set((xn), (X509_NAME *)(name))
    # endif
    # define static_ASN1_ITEM_start(itname) static const ASN1_ITEM itname##_it = {
    # define static_ASN1_SEQUENCE_END(stname) static_ASN1_SEQUENCE_END_name(stname, stname)
    # define static_ASN1_SEQUENCE_END_name(stname, tname) ;\\
      static_ASN1_ITEM_start(tname) \\
      ASN1_ITYPE_SEQUENCE,\\
          V_ASN1_SEQUENCE,\\
          tname##_seq_tt,\\
          sizeof(tname##_seq_tt) / sizeof(ASN1_TEMPLATE),\\
          NULL,\\
          sizeof(stname),\\
                          #stname \\
          ASN1_ITEM_end(tname)
    # define DECIMAL_SIZE(X) (sizeof(X)*3)
    # define OpenSSL_version_num SSLeay
    # define X509_get0_subject_key_id(x) (X509_check_purpose((x),-1,-1),(x)->skid)
    # define X509_STORE_CTX_get1_crls X509_STORE_get1_crls
    # define OPENSSL_strndup strndup
    # define SSL_AD_REASON_OFFSET 1000
    # define TLS1_AD_UNKNOWN_CA     48
    # define EVP_PKEY_up_ref(x)((x)->references++)
    typedef int (*X509_STORE_CTX_check_revocation_fn) (X509_STORE_CTX *ctx);
    # define X509_get0_subject_key_id(x) (X509_check_purpose((x),-1,-1),(x)->skid)
    # define X509_get0_notBefore X509_get_notBefore
    # define X509_get0_notAfter X509_get_notAfter
    # define X509_get_issuer_name(x) ((x)->cert_info->issuer)
    # define X509_get0_serialNumber(x) ((x)->cert_info->serialNumber)
    # define X509_get0_extensions(x) ((x)->cert_info->extensions)
    # define OPENSSL_zalloc(num) CRYPTO_malloc(num, __FILE__, __LINE__)
    # define X509_up_ref(x)((x)->references++)
    # define X509_STORE_up_ref(x)((x)->references++)
    # define ASN1_STRING_get0_data ASN1_STRING_data
    # define X509_OBJECT_get0_X509(obj) ((obj) == NULL || (obj)->type != X509_LU_X509 ? NULL : (obj)->data.x509)
    # define X509_STORE_get0_objects(store) ((store)->objs)
    # define X509_STORE_CTX_get0_untrusted(ctx) ((ctx)->untrusted)
    # define X509_STORE_CTX_get0_chain X509_STORE_CTX_get_chain
    # define X509_STORE_CTX_get_by_subject X509_STORE_get_by_subject
    # define X509_STORE_CTX_set_current_cert(ctx, x) { (ctx)->current_cert = (x); }
    # define X509_STORE_CTX_set_error_depth(ctx, n) { (ctx)->error_depth = (n); }
    typedef int (*X509_STORE_CTX_verify_cb)(int, X509_STORE_CTX *);
    # define X509_STORE_CTX_get_verify_cb(ctx) ((ctx)->verify_cb)
    # define X509_STORE_CTX_set0_verified_chain(ctx, sk) { sk_X509_pop_free((ctx)->chain, X509_free); (ctx)->chain = (sk); }
    # define X509_STORE_CTX_get_check_revocation(ctx) ((ctx)->check_revocation)
    # define X509_STORE_get_verify_cb(store) ((store)->verify_cb)
    # define X509_STORE_get0_param(ctx) ((ctx)->param)
    # define X509_STORE_set_ex_data(ctx, idx, data) CRYPTO_set_ex_data(&(ctx)->ex_data, (idx), (data))
    # define X509_STORE_get_ex_data(ctx, idx) CRYPTO_get_ex_data(&(ctx)->ex_data, (idx))
    # define X509_STORE_get_check_revocation(st)    ((st)->check_revocation)
    # define X509_STORE_set_check_revocation(st, f) {(st)->check_revocation=(f);}
    # if OPENSSL_VERSION_NUMBER < 0x10002090L
    #  define X509_V_ERR_STORE_LOOKUP 70 /* from x509_vfy.h */
    # endif
    # define X509_STORE_set_lookup_crls X509_STORE_set_lookup_crls_cb
    # define X509_VERIFY_PARAM_get_time(param) ((param)->check_time)
    # define X509_V_FLAG_NO_CHECK_TIME 0x200000
    # define X509_set_proxy_flag(x) { (x)->ex_flags |= EXFLAG_PROXY; }
    # define X509_CRL_get0_lastUpdate X509_CRL_get_lastUpdate
    # define X509_CRL_get0_nextUpdate X509_CRL_get_nextUpdate
    # define X509_get_key_usage(x) ((X509_check_purpose((x), -1, -1), \\
             (x)->ex_flags & EXFLAG_KUSAGE) ? (x)->ex_kusage : (unsigned long) ~0)
    # define TLS_client_method SSLv23_client_method@' include/openssl/cmp.h

    mkdir -p include/internal && touch include/internal/cryptlib.h
    rm -f include/openssl/{cmp,crmf}err.h
    touch include/openssl/{cmp,crmf}err.h
    echo "int cmp_main(int argc, char *argv[]) { return 1; }" >apps/cmp.c
    perl util/mkerr.pl -write crypto/{cmp,crmf}/*.c
    touch apps/progs.pl
    make depend  # may not be strictly needed
    make stacks && make errors

Build as usual:
* `make`
* `make install`                    &mdash; (optional)
