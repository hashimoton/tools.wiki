# Security

## Protocols

### OAuth

#### 入門
https://logmi.jp/main/technology/325886

#### OAuth vs OpenID

https://www.sakimura.org/2023/06/1087/

#### OAuth pitfall

https://www.sakimura.org/2012/02/1487/

#### 記名式トークン

https://www.sakimura.org/2017/04/3765/

### SAML

#### SAMLとは?
https://www.netone.co.jp/media/detail/20230323-02/

#### SAML Teting Tools - Onelogin
https://www.samltool.com/

#### Docker Test SAML 2.0 Identity Provider (IdP)
https://github.com/kristophjunge/docker-test-saml-idp

#### SAML Chrome Panel
https://chromewebstore.google.com/detail/saml-chrome-panel/paijfdbeoenhembfhkhllainmocckace

#### SAML DevTools extension
https://chromewebstore.google.com/detail/saml-devtools-extension/jndllhgbinhiiddokbeoeepbppdnhhio

#### SAML Message Decoder
https://chromewebstore.google.com/detail/saml-message-decoder/mpabchoaimgbdbbjjieoaeiibojelbhm



### TLS/SSL


#### サーバーが対応しているTLSバージョンの確認

https://www.ipa.go.jp/security/crypto/guideline/gmcbt80000005ufv-att/tls_server_config_20240617.pdf
```
7.3. openssl コマンドを用いた確認方法
TLS1.3 での鍵交換で使用されるグループの確認方法
（実行例）
openssl s_client -tls1_3 -connect example.jp:443
```

#### 確認例

```
$ openssl s_client --help 2>&1 | grep '\-tls1'
 -tls1                      Just use TLSv1
 -tls1_1                    Just use TLSv1.1
 -tls1_2                    Just use TLSv1.2
 -tls1_3                    Just use TLSv1.3
$
```

TLS 1.0対応していない例
```
$ openssl s_client -tls1 -connect example.com:443
CONNECTED(00000004)
34359738384:error:1409442E:SSL routines:ssl3_read_bytes:tlsv1 alert protocol version:ssl/record/rec_layer_s3.c:1543:SSL alert number 70
---
no peer certificate available
---
No client certificate CA names sent
---
SSL handshake has read 7 bytes and written 124 bytes
Verification: OK
---
New, (NONE), Cipher is (NONE)
Secure Renegotiation IS NOT supported
Compression: NONE
Expansion: NONE
No ALPN negotiated
SSL-Session:
    Protocol  : TLSv1
    Cipher    : 0000
    Session-ID:
    Session-ID-ctx:
    Master-Key:
    PSK identity: None
    PSK identity hint: None
    SRP username: None
    Start Time: 1737094120
    Timeout   : 7200 (sec)
    Verify return code: 0 (ok)
    Extended master secret: no
---
$
```

TLS 1.2対応している例
```
$ $ openssl s_client -tls1_2 -connect example.com:443
CONNECTED(00000004)
depth=2 C = US, O = DigiCert Inc, OU = www.digicert.com, CN = DigiCert Global Root G3
verify return:1
depth=1 C = US, O = DigiCert Inc, CN = DigiCert Global G3 TLS ECC SHA384 2020 CA1
verify return:1
depth=0 C = US, ST = California, L = Los Angeles, O = Internet Corporation for Assigned Names and Numbers, CN = *.example.com
verify return:1
---
Certificate chain
 0 s:C = US, ST = California, L = Los Angeles, O = Internet Corporation for Assigned Names and Numbers, CN = *.example.com
   i:C = US, O = DigiCert Inc, CN = DigiCert Global G3 TLS ECC SHA384 2020 CA1
 1 s:C = US, O = DigiCert Inc, CN = DigiCert Global G3 TLS ECC SHA384 2020 CA1
   i:C = US, O = DigiCert Inc, OU = www.digicert.com, CN = DigiCert Global Root G3
---
Server certificate
-----BEGIN CERTIFICATE-----
MIIFmzCCBSGgAwIBA...+T0uP2L+Y12U=
サーバー証明書がかえってくる = 対応している
-----END CERTIFICATE-----
subject=C = US, ST = California, L = Los Angeles, O = Internet Corporation for Assigned Names and Numbers, CN = *.example.com

issuer=C = US, O = DigiCert Inc, CN = DigiCert Global G3 TLS ECC SHA384 2020 CA1

---
No client certificate CA names sent
Peer signing digest: SHA256
Peer signature type: ECDSA
Server Temp Key: ECDH, P-256, 256 bits
---
SSL handshake has read 2840 bytes and written 340 bytes
Verification: OK
---
New, TLSv1.2, Cipher is ECDHE-ECDSA-AES256-GCM-SHA384
Server public key is 256 bit
Secure Renegotiation IS supported
Compression: NONE
Expansion: NONE
No ALPN negotiated
SSL-Session:
    Protocol  : TLSv1.2
    Cipher    : ECDHE-ECDSA-AES256-GCM-SHA384
    Session-ID: A04D7E434303D50F39F6C486BE144AF79037F954307DB25754C3C16DB8EC84DB
    Session-ID-ctx:
    Master-Key: 103376CC298C45E612391BE9D01D7D1AA8F70B6ACEFE0F3D99B0A9C0677CE7C4867F19212A7B523592895A719F527E68
    PSK identity: None
    PSK identity hint: None
    SRP username: None
    TLS session ticket lifetime hint: 83100 (seconds)
    TLS session ticket:
    0000 - 00 02 0d ff f8 ff bb f0-e9 5f 77 4c 14 4c 0c 3c   ........._wL.L.<
    0010 - fd 6d 52 b1 64 3b a6 f1-0c b9 0a d2 db 99 6b f0   .mR.d;........k.
    0020 - 4e d1 84 3d e3 60 85 cb-b8 2d 1b 42 1a ee dd a5   N..=.`...-.B....
    0030 - ca 38 ee 9d 30 ca 5e 8d-fe 15 61 49 84 77 d4 05   .8..0.^...aI.w..
    0040 - 2e b8 d4 13 4c db f9 00-69 a3 43 13 46 ef 59 c3   ....L...i.C.F.Y.
    0050 - 1d 99 d2 59 a5 8b 71 37-ee 11 b0 5e 26 49 17 46   ...Y..q7...^&I.F
    0060 - 40 2d 46 6f ab 9c 43 0c-37 7a 25 7d 22 05 8c f5   @-Fo..C.7z%}"...
    0070 - 82 da 0f 3d 4e 98 47 7f-5f e8 81 6e 5e 25 c7 6b   ...=N.G._..n^%.k
    0080 - f8 ec 7d 5d a4 d4 06 35-2b fe 68 00 c2 2a 3b 4e   ..}]...5+.h..*;N
    0090 - f3 36 db c2 49 b4 14 c9-c2 b1 83 bc 8f 00 e9 19   .6..I...........
    00a0 - f9 70 7a d3 97 74 05 eb-86 73 61 df 74 49 38 56   .pz..t...sa.tI8V
    00b0 - 7e 7f 62 a7 96 61 68 43-a7 f6 48 67 60 4f e4 85   ~.b..ahC..Hg`O..

    Start Time: 1737094202
    Timeout   : 7200 (sec)
    Verify return code: 0 (ok)
    Extended master secret: no

closed
$
---

## Open source project security in AI Era 

#### kernel.org | Security bugs
https://www.kernel.org/doc/html/latest/process/security-bugs.html

#### How Torvalds Wants Developers to Use AI for Kernel Security
https://www.ghacks.net/2026/05/18/linus-torvalds-says-ai-generated-bug-reports-have-made-linux-security-mailing-list-unmanageable/


