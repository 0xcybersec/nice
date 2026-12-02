---
type:
  - Knowledge
nice_id: K0018
work_role: NICE_DD_WRL-001
domain: Cryptography
status:
  - Learning
proficiency: 1
evidence:
last_reviewed: 2026-12-02
---
#  Knowledge Title

## 1. NICE Definition
官方定义

## 2. Understanding
加密算法本身可能有不同的实现方法,被破解的原因可能就藏在这些具体实现方法上.

## 3. Technical Details
摘抄一下IPA的网络安全读本　[[IPA情報セキュリティ読本七訂版]]
暗号化：暗号文を作ること
復号：暗号文を元の文に戻すこと
平文：元の文のこと

ネットワークで使用されてる暗号技術でも同様で、アルゴリズムに基づき、鍵を使用してデータを暗号化し、鍵を使用して暗号文を復号します。

暗号技術は、==🔴共通鍵暗号方式==と==🔴公開鍵暗号方式==の２つに大きく分けることができます。

==🟠共通鍵暗号方式==は、暗号化と復号に同じ鍵を使用します。この鍵を==🔴共通鍵==といいます。
利用中の共通暗号化方式には、DES、トリプルDES、AES、MISTY1、Camellia、ChaCha20などがあります。

公開鍵暗号方式は、秘密鍵（プライベート鍵）と公開鍵という鍵のペアを使用して暗号化と復号を行います。公開鍵を使用して暗号化します。ペアとなる秘密鍵で復号します。
公開鍵は、公開することができる鍵です。秘密鍵は、その鍵ペアの所有者だけが秘密を持つ鍵です。

---
另外,还可以找一下TAC的SC教材
ALL IN ONE 共通午前I中P214中有记录
共通鍵暗号方式は、==🔴秘密鍵暗号方式==、==🔴対称鍵暗号方式==なども呼ばれる。
代表的な共通暗号規格として、56ビットのブロック暗号DES（Data Encryption Standard）、DESの後継規格であるAES（Advanced Encryption Standard）、ストリーム暗号のRC（RC4、RC5、RC6など）。
==🔴ブロック暗号==：暗号化の対象となるデータを一定長のブロックに区切り、ブロック単位に暗号化する。

==🔴ストリーム暗号==: ビット単位あるいはバイト単位に暗号化する方式。

システム利用者n人相互通信を行う場合、共通鍵数は$\dfrac{n(n-1)}2$
暗号化や復号に要する処理時間が短いため、大量のデータを暗号化する用途には適している。

公開鍵暗号規格の代表的なもには、素因数分解の複雑さを利用した==🔴RSA==、==🔴離散対数暗号==、==🔴楕円（だえん）曲線暗号==などがある。
システム利用者n人に相互通信を行う場合、鍵数は2nとなる。
暗号化や復号に要する処理時間が長いため、大量のデータを暗号化する用途には適さない。

==🔴セッション鍵暗号方式==
共通鍵暗号方式と公開鍵暗号方式を組み合わせた方式を==セッション鍵暗号方式==(==🔴ハイブリッド暗号方式==）という。
公開鍵で共通鍵を暗号化します。
共通鍵は、その通信（セッション）のみで有効なものとして使い捨てしまうためセッション鍵とも呼ばれる。

还有就是ISC2的CBK中找一找相关描述
CISSP的CBK的第225页到242页,有详细的说明.
每种加密算法的数学原理我就不转录了,只把最重要的比较表格放在这里.
Cryptographic Lifecycle involves steps:
1. algorithm selection
2. key management
3. management of encrypted data at rest, in transit, and in use.

First, for algorithm selection, you can check
- The type of cryptography appropriate for the purpose
- The specific algorithm 
- The key length
- The operating mode
根据目的选择对应类型的加密方式
有一张参考表格


| USE CASE                                   | Type of Cryptography                       |
| ------------------------------------------ | ------------------------------------------ |
| Protect confidentiality of stored data     | Symmetric                                  |
| Protect confidentiality of data in transit | Symmetric (possibly aided by asymmetric)   |
| Verify identity                            | PKI                                        |
| Protect integrity (detect tampering)       | Hashing (e.g. Message Authentication Code) |
| Protect Password                           | Hashing (with salt and pepper)             |
| Nonrepudiation                             | Digital signature                          |

- [ ] 这里列举的所有加密算法,还是要整理一下,列出个名单
Cryptography Basics中有一些基本概念的说明
Cryptographic algorithm: A mathematical function that is used in the encryption and decryption process.



## 4. Standards & References
相关 NIST / ISO /RFC
## 5. Practical Application

## 6. Related Tasks
相关NICE Skills
## 7. Related Skills
相关NICE Skills

## 8. Assessment
如何验证自己掌握了该知识

## 9. Evidence
实验，设计文档，项目记录

