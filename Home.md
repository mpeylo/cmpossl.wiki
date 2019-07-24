## What is cmpossl?

_CMPforOpenSSL_, or short _cmpossl_, is an implementation of the _Certificate Management Protocol (CMP)_ version 2, defined in [RFC 4210](https://tools.ietf.org/html/rfc4210), [RFC 4211](https://tools.ietf.org/html/rfc4211), and [RFC 6712](https://tools.ietf.org/html/rfc6712). It is a git fork of OpenSSL adding an RFC compliant implementation including a CMP client library with API and a command-line interface (CLI) app.

## What is its current status?

We are on the way to contribute the code to the OpenSSL project:
- 2018-04-10: a [pre-announcement](https://github.com/openssl/openssl/issues/5926) has been done to the upstream OpenSSL GitHub
- 2018-06-30: [high-level review of code by OpenSSL commiters](https://github.com/openssl/openssl/pull/6811) (suggestions implemented)
- 2018-09-28: [detailed review of CRMF API by OpenSSL commiters](https://github.com/openssl/openssl/pull/7328) - finished
- 2018-11-16: [detailed review of CRMF code by OpenSSL commiters](https://github.com/openssl/openssl/pull/7646) - finished
- 2019-03-12: CRMF API and code merged into OpenSSL dev master
- 2019-04-04: [CMP ASN.1 structures](https://github.com/openssl/openssl/pull/8669) - finished
- 2019-06-07: [CMP implementation, incremental PR chunk 4: CMP context/parameters and utilitie](https://github.com/openssl/openssl/pull/9107)
- future: step-by-step review of 
   *  CMP API
   *  CMP library code
   *  CMP application



## How to get started?

See our [quick start guide](Quick-Start).

## How to use?

The latest version of the documentation for the `openssl cmp` CLI app can be found [here](../blob/cmp/doc/man1/cmp.pod).

The API documentation is in the files starting with `CMP_` and `CRMF_` within the [overall OpenSSL API documentation](../tree/cmp/doc/man3).
