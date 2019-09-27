## What is cmpossl?

_CMPforOpenSSL_, or short _cmpossl_, is an implementation of the _Certificate Management Protocol (CMP)_ version 2, defined in [RFC 4210](https://tools.ietf.org/html/rfc4210), [RFC 4211](https://tools.ietf.org/html/rfc4211), and [RFC 6712](https://tools.ietf.org/html/rfc6712). It is a git fork of OpenSSL adding an RFC compliant implementation including a CMP client library with API and a command-line interface (CLI) app.

## How to get started?

See our [quick start guide](Quick-Start).

## How to use?

The latest version of the documentation for the `openssl cmp` CLI app can be found [here](../blob/cmp/doc/man1/cmp.pod).

The API documentation is in the files starting with `OSSL_CMP_` and `OSSL_CRMF_` within the [overall OpenSSL API documentation](../tree/cmp/doc/man3).

## What is the current status of the project?

The code is in industrial use since many years and is being extended, improved, and maintained.

We are on the way to contribute the code to the OpenSSL project:
- 2018-04-10: a [pre-announcement](https://github.com/openssl/openssl/issues/5926) has been done to the upstream OpenSSL GitHub
- 2018-06-30: [high-level review of code by OpenSSL commiters](https://github.com/openssl/openssl/pull/6811) (suggestions implemented)
- 2018-09-28: [detailed review of CRMF API by OpenSSL commiters](https://github.com/openssl/openssl/pull/7328) - finished
- 2018-11-16: [detailed review of CRMF code by OpenSSL commiters](https://github.com/openssl/openssl/pull/7646) - finished
- 2019-03-12: CRMF API and code merged into OpenSSL dev master
- 2019-04-04: [CMP ASN.1 structures](https://github.com/openssl/openssl/pull/8669) - finished
- 2019-06-07: [chunk 4: CMP context/parameters and utilities](https://github.com/openssl/openssl/pull/9107)

### Planning of the contribution chunks

Each chunk including respective portions of cmp.h and documentation (*.pod files):

|chunk|LoC <br/>(raw/code<br/>estimated)|short description	|affected files	|planned delivery time/current state
| ---:	| ----: | -----------------------------	| ------------------------------	| ------------------------------- |
| 	|	|**CRMF message handling**	|					||
|1	| 140/40|CRMF API			|crmf.h					|done in Mar 2019 as https://github.com/openssl/openssl/pull/7328|
|2	|1680/420|CRMF code			|crmf_{asn,lib,pbm}.c, crmf_int.h	|done in Mar 2019 as https://github.com/openssl/openssl/pull/7646<br/>fixed in https://github.com/openssl/openssl/pull/9774|
|	|	|**CMP message handling**	|					||
|3	|1410/360|CMP ASN.1 structures		|cmp_asn.c, cmp_int.h, cmp_asn_test.c	|done in May 2019 as https://github.com/openssl/openssl/pull/8669|
|4	|1950/650|CMP context/parameters		|cmp_ctx.c, cmp_ctx_test.c		|by mid-Aug 2019/<br/> submitted on June 7 as https://github.com/openssl/openssl/pull/9107<br/> done end of Sep 2019|
|5	|1280/460|CMP header and status 		|cmp_{hdr,status}.c, cmp_{hdr,status}_test.c	|by mid-Sep 2019/<br/>submitted on Sep 27 as https://github.com/openssl/openssl/pull/10036|
|6	|2450/960|CMP messages			|cmp_{protect,msg}.c, cmp_{protect,msg}_test.c	|by Sep 2019|
|7	|1480/530|CMP protection verification   	|cmp_vfy.c, cmp_vfy_test.c		|by mid-Oct 2019|
|	|	|**CMP client**			|					||
|8	| 600/210|CMP message transport via HTTP	|cmp_http.c				|by Oct 2019|
|9	|1200/440|CMP client transaction logic 	|cmp_client.c, cmp_client_test.c	|by mid-Nov 2019|
|10	|4330/1610|CMP CLI basic functionality	|cmp.c					|by Nov 2019|
|	|	|**CLI-based tests with mock server**|					||
|11	| 680/280|CMP mock server for testing	|cmp_server.c			|by mid-Dec 2019|
|12	| 200	|CMP CLI-based high-level tests	|81-test_cmp_cli.t and test_*.csv	|by Dec 2019|

