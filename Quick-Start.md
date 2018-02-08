## How to obtain

`git clone https://github.com/mpeylo/cmpossl.git`

## How to build

* `cd cmpossl`
* `./config` (add any options wanted/needed, such as `Cygwin-x86 shared no-tests --debug`)
* `make`
* `make install` (optional)

## How to use with the EJBCA test server instance on AWS by PrimeKey

* `unzip test/cmp-test/EJBCA_AWS.zip`  &mdash; get [test configuration and credentials](../blob/cmp/test/cmp-test/EJBCA_AWS.zip)

* `export OPENSSL_CONF=EJBCA_AWS/cmp.cnf` &mdash; prepare to use the given configuration; alternatively, give `-config EJBCA_AWS/cmp.cnf` as CLI argument to each invocation of `openssl cmp`
* `apps/openssl cmp -section ir`    &mdash; initially enroll an ECC certificate
* `apps/openssl cmp -section cr`    &mdash; enroll a further ECC certificate
* `apps/openssl cmp -section kur`   &mdash; update the ECC certificate
* `apps/openssl cmp -section rr`    &mdash; revoke the ECC certificate
* `apps/openssl cmp -section crls`  &mdash; use CRLs for certificate checking in `ir` transaction
* `apps/openssl cmp -section ocsp`  &mdash; use OCSP for certificate checking in `ir` transaction
* `apps/openssl cmp -section tls`   &mdash; use TLS for encrypted channel to server in `ir` transaction
* `apps/openssl cmp -section RSA`   &mdash; initially enroll an RSA certificate

