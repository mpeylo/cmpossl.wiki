## The below contents have become obsolete and are retained only for backward reference purposes.

Please refer instead to the [README of this CMP and HTTP abstraction layer library](https://github.com/mpeylo/cmpossl/#readme).<br> You may also directly use the CMP implementation integrated in [OpenSSL](https://github.com/openssl/openssl), or<br> the more high-level CMP client library called [genCMPClient](https://github.com/siemens/gencmpclient).


## How to obtain

<span style="color: gray;">

`git clone https://github.com/mpeylo/cmpossl.git`

</span>

<span style="color: gray;">

## How to build

### Using the sources integrated with OpenSSL since the [OpenSSL-3.0.0-alpha4](https://www.openssl.org/source/openssl-3.0.0-alpha4.tar.gz) pre-release

CMPforOpenSSL can be built as part of a recent branch of OpenSSL, for instance our [cmp branch](https://github.com/mpeylo/cmpossl). 
Then the procedure is the same as building vanilla OpenSSL. In particular, the usual tools like `make` and a suitable C compiler are needed, plus a Perl 5 installation with the module `Text::Template` for file management scripts. For more detail see the [INSTALL.md](../blob/cmp/INSTALL.md) file.

#### under Linux/Cygwin

In a typical Linux shell (or Cygwin under Windows), issue the following commands.
* `cd cmpossl`
* `./config` (add any options wanted/needed, such as `Cygwin-x86 no-shared no-tests --debug`)
* `make`
* `make install` (optional)

If you don't want to mess up your system's OpenSSL library/application installation, you likely want to make use of the "--prefix" option for ./config, which will lead to the library/binaries/etc being installed under the folder you specify.

#### under Windows

For a Windows native build using the Microsoft Visual C/C++ compiler `cl` and related tools like `nmake` on the command line (`cmd.exe`), some environment variables like PATH need to be set. For instance, for a normal 32-bit build on a regular 32-bit Visual Studio version 14.0 installation, this can be achieved by invoking
* `"C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\vcvarsall.bat" x86`
while for other architectures, replace the option `x86` by any of `amd64`, `arm`, `x86_amd64`, `x86_arm`, `amd64_x86`, or `amd64_arm`.

Optionally the Netwide Assembler [`nasm`](http://www.nasm.us/) may be used for the more efficient crypto algorithm implementations. See also [NOTES-Windows.txt](../blob/cmp/NOTES-Windows.txt).

Apart from that, the build commands are very similar to the ones given above:
* `cd cmpossl` (the folder you cloned the cmpossl repository to) 
* `perl Configure VC-WIN32` (or use `debug-VC-WIN32` or `VC-WIN64A` etc.; add any further options wanted/needed, such as `no-shared`, `no-threads`, and `no-tests`).
* `nmake`
* `nmake install` (optional)


### Using the standalone CMP library (not including the "openssl cmp" application) dynamically linked with OpenSSL v1.1.1

_This option is beneficial if you want/need to use the CMP library functionality with your existing OpenSSL v1.1.x installation._
_Note that this variant of CMPforOpenSSL is not fully updated with recent improvements done on the OpenSSL master for release with OpenSSL 3.0.0._

Create standalone `libcmp` with GNU make and gcc, on Linux and Cygwin:
```
cd cmpossl
git checkout cmp-lib4
OPENSSL_DIR=absolute-or-relative-path-to-OpenSSL make -f Makefile_cmp
```
If no `OPENSSL_DIR` is given then `/usr` is assumed in case it contains `include/openssl/`, else `.` (the current directory).

The specific header files `cmp.h` and `crmf.h` can be found in `include_cmp/openssl/`.

The library can be installed system-wide using
```
make -f Makefile_cmp install
```
which copies it to `/usr/lib` and the header files to `/usr/include/openssl`.

There are also the `make` targets `clean` and `uninstall`.

### How to use the `openssl cmp` CLI application

The latest version of the documentation for the `openssl cmp` is meanwhile [part of the OpenSSL app documentation](https://www.openssl.org/docs/manmaster/man1/openssl-cmp.html).

[Simple examples using the default OpenSSL configuration file](https://www.openssl.org/docs/manmaster/man1/openssl-cmp.html#Simple-examples-using-the-default-OpenSSL-configuration-file) may be found there.







<!--
## with the EJBCA AWS instance test CA by [PrimeKey](https://www.primekey.com/)

The repository contains a zip file that contains a convenient default configuration including the credentials the client needs for accessing the EJBCA test server. This file can also be [downloaded directly](../blob/cmp/test/cmp-test/EJBCA_AWS.zip).

Let's unpack it and enter the directory produced this way:
* `unzip test/cmp-test/EJBCA_AWS.zip`
* `cd EJBCA_AWS`

## Typical use cases

In preparation for conveniently executing the following examples, let's set some shell environment variables:
* `export PATH=YOURPATH/openssl/apps:$PATH`    &mdash; incase the `openssl` CLI is not installed, make it directly usable from the source directory you built it in. Note that you only want to make this an permanent part of your $PATH in case you always want to use this particular binary when you invoke "openssl".
* `export OPENSSL_CONF=cmp.cnf`  &mdash; prepare to use the given configuration; alternatively, give `-config cmp.cnf` as CLI argument to each invocation of `openssl cmp`. See also the information on configuration files in [doc/man1/openssl-cmp.pod](../blob/cmp/doc/man1/openssl-cmp.pod).
* if you are in need of using an HTTP proxy, you can set it in the configuration file or give it using the -proxy option on the command line (proxy not yet supported for TLS-protected HTTP transfer, CRL downloading, or OSCP)

### Initially enroll a certificate

Let's first produce an ECC key:
* `openssl ecparam -genkey -name prime256v1 -out test.ECC256p.pem`

Enroll a certificate for it (where the configuration for accessing the CA is held in suitable sections of `cmp.cnf`, see also the relevant section on configuration file in doc/man1/cmp.pod):
* `openssl cmp -section ECC -newkey test.ECC256p.pem -certout test.ECCcert.pem` 

Now we can inspect the newly enrolled certificate:
* ` openssl x509 -noout -text -in test.ECCcert.pem`

We can also enroll an RSA certificate (for which EJBCA requires using a different CA instance):
* `openssl genrsa -out test.RSA2048.pem 2048`
* `openssl cmp -section RSA -newkey test.RSA2048.pem -certout test.RSAcert.pem`
* `openssl x509 -noout -text -in test.RSAcert.pem`

### Enroll, update, and revoke a further certificate

As specified in the configuration, by default the key input file `test.ECC256p.pem` and certificate output file `test.cert.pem` is used. The configuration file `cmp.cnf` contains pre-defined sections for performing various CMP commands, see also the relevant section on configuration file in doc/man1/cmp.pod.
* `openssl cmp -section cr`    &mdash; enroll a further ECC certificate
* `openssl cmp -section kur`   &mdash; update the ECC certificate
* `openssl cmp -section rr`    &mdash; revoke the ECC certificate

When trying to update or revoke a certificate that already has been revoked, the CA will return an error message, which is displayed by the client.

### Options: use CRLs or OCSP for checking the server certificate

* `openssl cmp -section crls`  &mdash; use CRLs in `ir` transaction
* `openssl cmp -section ocsp`  &mdash; use OCSP in `ir` transaction

Note: HTTP Proxy support not yet available for CRL/OCSP options.

### Option: use TLS for encrypting the channel to the server

* `openssl cmp -section tls`   &mdash; use TLS in `ir` transaction
-->

</span>