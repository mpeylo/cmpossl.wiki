# How to obtain

`git clone https://github.com/mpeylo/cmpossl.git`

# How to build

In the following we assume using a typical Linux shell (or Cygwin under Windows). 
* `cd cmpossl`
* `./config` (add any options wanted/needed, such as `Cygwin-x86 shared no-tests --debug`)
* `make`
* `make install` (optional)

# How to use with the EJBCA AWS instance test CA by PrimeKey

There is a zip file that contains a convenient default configuration for the client accessing the EJBCA test server.
Let's unpack it:
* `unzip test/cmp-test/EJBCA_AWS.zip`  &mdash; get [test configuration and credentials](../blob/cmp/test/cmp-test/EJBCA_AWS.zip)
* `cd EJBCA_AWS`

## Typical use cases

In preparation for conveniently executing the following examples, let's set some shell environment variables:
* `export PATH=../apps:$PATH`    &mdash; make the `openssl` CLI binary directly usable from the current directory
* `export OPENSSL_CONF=cmp.cnf`  &mdash; prepare to use the given configuration; alternatively, give `-config cmp.cnf` as CLI argument to each invocation of `openssl cmp`

### initially enroll a certificate

Let's first produce an ECC key and get an initial certificate for it:
* `openssl ecparam -genkey -name prime256v1 -out test.ECC256p.pem`
* `openssl cmp -section ir -newkey test.ECC256p.pem -certout test.ECCcert.pem` 

Now we can inspect the newly enrolled certificate:
* ` openssl x509 -noout -text -in test.ECCcert.pem`

We can also enroll an RSA certificate (for which EJBCA requires using a different CA instance):
* `openssl genrsa -out test.RSA2048.pem 2048`
* `openssl cmp -section RSA -newkey test.RSA2048.pem -certout test.RSAcert.pem`
* `openssl x509 -noout -text -in test.RSAcert.pem`

### enroll, update, and revoke a further certificate

As specified in the configuration, by default the key input file `test.ECC256p.pem` and certificate output file `test.cert.pem` is used. The configuration contains pre-defined sections for performing various CMP commands.
* `openssl cmp -section cr`    &mdash; enroll a further ECC certificate
* `openssl cmp -section kur`   &mdash; update the ECC certificate
* `openssl cmp -section rr`    &mdash; revoke the ECC certificate

### options: use CRLs or OCSP for checking the server certificate

* `openssl cmp -section crls`  &mdash; use CRLs in `ir` transaction
* `openssl cmp -section ocsp`  &mdash; use OCSP in `ir` transaction

### option: use TLS for encrypting the channel to the server

* `openssl cmp -section tls`   &mdash; use TLS in `ir` transaction

