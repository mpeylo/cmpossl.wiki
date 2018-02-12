## What is cmpossl?

_CMPforOpenSSL_, or _cmpossl _for short, is an implementation of the _Certificate Management Protocol (CMP)_ version 2, defined in [RFC 4210](https://tools.ietf.org/html/rfc4210), [RFC 4211](https://tools.ietf.org/html/rfc4211), and [RFC 6712](https://tools.ietf.org/html/rfc6712). It is a git branch of [OpenSSL](https://github.com/mpeylo/cmpossl/issues) providing an RFC compliant implementation including a CMP client with API and command-line interface (CLI).

## What is its current status?

We are currently polishing the code and adding test cases. For details see the [next milestone in our issue tracker](https://github.com/mpeylo/cmpossl/milestone/2).
Next step is to provide it as contribution to the OpenSSL project. 

## How to get started?

See our [quick start guide](Quick-Start).

## How to use?

The latest version of the documentation for the `openssl cmp` CLI app can be found [here](../blob/cmp/doc/man1/cmp.pod).

The API documentation is in the files starting with `CMP_` and `CRMF_` within the [overall OpenSSL API documentation](../tree/cmp/doc/man3).
