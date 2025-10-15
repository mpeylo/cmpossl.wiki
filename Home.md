## What is cmpossl?

_CMPforOpenSSL_, or short _cmpossl_, is an implementation of the _Certificate Management Protocol (CMP)_ version 2, defined in [RFC 4210](https://tools.ietf.org/html/rfc4210), [RFC 4211](https://tools.ietf.org/html/rfc4211), and [RFC 6712](https://tools.ietf.org/html/rfc6712),
which the updates defined in [CMP Updates](https://www.rfc-editor.org/rfc/rfc9480) and the 
[Lightweight CMP Profile (LCMPP)](https://www.rfc-editor.org/rfc/rfc9483),
based on [OpenSSL](https://github.com/openssl/openssl).

**Since October 2025 this software is no more actively maintained.**

<!--
This project repository started as a fork of OpenSSL and was used to contribute the initial CMP implementation to OpenSSL 3.0, released in 2021.
The fork was replaced by a [CMP and HTTP abstraction layer library based on OpenSSL](https://github.com/mpeylo/cmpossl/#readme),
which was used for obtaining a current CMP implementation while using OpenSSL before version 3.5.
-->

## Scope

The implementation covers all commonly used types of CMP messages. It supports:
```
         ir       [0]  CertReqMessages,        --Initialization Request
         ip       [1]  CertRepMessage,         --Initialization Response
         cr       [2]  CertReqMessages,        --Certification Request
         cp       [3]  CertRepMessage,         --Certification Response
         p10cr    [4]  CertificationRequest,   --imported from [PKCS10]

         kur      [7]  CertReqMessages,        --Key Update Request
         kup      [8]  CertRepMessage,         --Key Update Response

         rr       [11] RevReqContent,          --Revocation Request
         rp       [12] RevRepContent,          --Revocation Response

         pkiconf  [19] PKIConfirmContent,      --Confirmation

         genm     [21] GenMsgContent,          --General Message
         genp     [22] GenRepContent,          --General Response
         error    [23] ErrorMsgContent,        --Error Message
         certConf [24] CertConfirmContent,     --Certificate confirm
         pollReq  [25] PollReqContent,         --Polling request
         pollRep  [26] PollRepContent          --Polling response
```

## Related activity

Development of the core functionality has become part of the [OpenSSL library](https://github.com/openssl/openssl).<br>
There is meanwhile also a more high-level open-source library available, the [genCMPClient](https://github.com/siemens/gencmpclient).

## History

* The repository was set up in early 2017 as a fork of OpenSSL 1.1.1-dev. It added a CMP client implementation consisting of an extension of the crypto library and a command-line interface (CLI) app. The goal was to contribute the implementation upstream to OpenSSL.
* In June 2020 the upstream integration with the [OpenSSL master branch](https://github.com/openssl/openssl) was finished, and it become part of the [OpenSSL-3.0.0-alpha4](https://www.openssl.org/source/openssl-3.0.0-alpha4.tar.gz) pre-release.<br>
OpenSSL 3.0 officially includes this CMP implementation and [has been released in September 2021](https://www.openssl.org/blog/blog/2021/09/07/OpenSSL3.Final/).
<!--By that time there is the opportunity to try out this implementation and provide early feedback that may lead to improvements becoming part of the release.-->
* A [branch of this repository](https://github.com/mpeylo/cmpossl/tree/cmp) was used as an intermediate library for providing implementations of newer CMP features that were not yet part of older OpenSSL library versions.
Since with the release of OpenSSL 3.5 in April 2025 all features of CMP added by [CMP Updates](https://www.rfc-editor.org/rfc/rfc9480) and described in more detail in the [Lightweight CMP Profile (LCMPP)](https://www.rfc-editor.org/rfc/rfc9483) have been made available in upstream OpenSSL, since October 2025 this software is no more actively maintained.

<!--
## How to get started?

See our [quick start guide](Quick-Start).

## How to use?

A rather current version of the documentation for the `openssl cmp` CLI app can be found [online](../blob/cmp/doc/man1/openssl-cmp.pod).

The API documentation is in the files starting with `OSSL_CMP_` and `OSSL_CRMF_` within the [overall OpenSSL API documentation](../tree/cmp-dev/doc/man3).

## What is the current status of the project?

The code is in industrial use since many years and is being extended, improved, and maintained.

We meanwhile have finished contributing the code to the OpenSSL project:
- 2018-04-10: a [pre-announcement](https://github.com/openssl/openssl/issues/5926) has been done to the upstream OpenSSL GitHub
- 2018-06-30: [high-level review of code by OpenSSL commiters](https://github.com/openssl/openssl/pull/6811) (suggestions implemented)
- mid-2018 to mid-2020: actual contribution as a series of incremental pull requests as detailed below,
integrating all code, test, and documentation in OpenSSL version 3.0 (which is [announced by Q4 2020](https://www.openssl.org/blog/blog/2019/11/07/3.0-update/)).

Each chunk including respective portions of `cmp.h` and documentation (`*.pod` files):

|chunk|LoC <br/>(raw/code<br/>estimated)|short description	|affected files	|planned delivery time/current state
| ---:	| ----: | -----------------------------	| ------------------------------	| ------------------------------- |
| 	|	|**CRMF message handling**	|					||
|1	| 140/40|[CRMF API](https://github.com/openssl/openssl/pull/7328)			|crmf.h					|done in Nov 2018|
|2	|1680/420|[CRMF code](https://github.com/openssl/openssl/pull/7646)			|crmf_{asn,lib,pbm}.c, crmf_int.h	|done in Mar 2019,<br>fixup in [PR #9774](https://github.com/openssl/openssl/pull/9774)|
|	|	|**CMP message handling**	|					||
|3	|1410/360|[CMP ASN.1 structures](https://github.com/openssl/openssl/pull/8669)		|cmp_asn.c, cmp_int.h, cmp_asn_test.c	|done in May 2019|
|4	|1950/650|[CMP context/parameters](https://github.com/openssl/openssl/pull/9107)		|cmp_ctx.c, cmp_ctx_test.c		|done in Sep 2019|
|5	|1280/460|[CMP header and status](https://github.com/openssl/openssl/pull/10036) 		|cmp_{hdr,status}.c, cmp_{hdr,status}_test.c	|done in Oct 2019|
|6	|2450/960|[CMP messages](https://github.com/openssl/openssl/pull/10297)|cmp_{protect,msg}.c, cmp_{protect,msg}_test.c	|done in Dec 2019|
|7	|1480/530|[CMP protection verification](https://github.com/openssl/openssl/pull/10620)|cmp_vfy.c, cmp_vfy_test.c		|done in Feb 2020|
|	|	|**CMP client and generic/mock server**	|					|           |
|8	| 1100/424|[CMP server suitable for testing client](https://github.com/openssl/openssl/pull/11142)|cmp_server{,_test}.c, cmp_mock_srv.c	|done in Mar 2020|
|9	|1200/450|[CMP client transaction logic](https://github.com/openssl/openssl/pull/11300)	|cmp_client.c, cmp_client_test.c	|done in Mar 2020|
|10	| 190/50|[CMP client message transport via HTTP](https://github.com/openssl/openssl/pull/11404) |cmp_http.c				|done in Apr 2020|
|	|	|**CMP CLI**			|					|           |
|11	|3300/1300|[CMP client<br>command-line interface (CLI)](https://github.com/openssl/openssl/pull/11470)	|cmp.c					|done in May 2020|
|12	|8000/1050|[CMP CLI-based high-level tests](https://github.com/openssl/openssl/pull/11998)	|81-test_cmp_cli.t and test_*.csv	|done in June 2020|

As of spring 2021, we have further polished the CMP and CRMF implementation along with other improvements of OpenSSL,
for instance regarding general certificate handling, [improved HTTP connections](https://github.com/openssl/openssl/pull/15053), and the new [crypto provider architecture](https://www.openssl.org/docs/OpenSSLStrategicArchitecture.html).
-->