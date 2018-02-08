## How to obtain

`git clone https://github.com/mpeylo/cmpossl.git`

## How to build

* `cd cmpossl`
* `./config` (add any options wanted/needed, such as `Cygwin-x86 shared no-tests --debug`)
* `make`
* `make install` (optional)

## How to use with the EJBCA test server instance on AWS by PrimeKey

Get test configuration and credentials (or download directly from [here](../blob/cmp/test/cmp-test/EJBCA_AWS.zip))
* `unzip test/cmp-test/EJBCA_AWS.zip`
* `export OPENSSL_CONF=EJBCA_AWS/cmp.cnf` (prepare to use the given configuration; alternatively, give `-config EJBCA_AWS/cmp.cnf` as CLI argument to each invocation of `openssl cmp`)
* `apps/openssl cmp -section ir` (initially enroll an ECC certificate)
* `apps/openssl cmp -section cr` (enroll a further ECC certificate)
* `apps/openssl cmp -section kur` (update the ECC certificate)
* `apps/openssl cmp -section rr` (revoke the ECC certificate)
* `apps/openssl cmp -section crls` (use CRLs for certificate checking in ir transaction)
* `apps/openssl cmp -section ocsp` (use OCSP for certificate checking in ir transaction)
* `apps/openssl cmp -section tls` (use TLS for encrypted channel to server in ir transaction)
* `apps/openssl cmp -section RSA` (initially enroll an RSA certificate)

