---
type:
  - Skill
nice_id: S0657
work_role: NICE_DD_WRL-001
competency_area:
domain:
status:
  - Learning
proficiency:
evidence:
last_reviewed: 2026-12-07
---
#  Knowledge Title

## 1. NICE Definition
官方定义

## 2. Understanding

## 3. Technical Details
相关资料在这里
[TLS Server Certificate Management | NCCoE](https://www.nccoe.nist.gov/tls-server-certificate-management)
[SP 1800-16, Securing Web Transactions: TLS Server Certificate Management | CSRC](https://csrc.nist.gov/pubs/sp/1800/16/final)
https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.1800-16.pdf
## 4. Standards & References
相关 NIST / ISO /RFC
## 5. Practical Application

## 6. Related Knowledge
相关NICE Skills
## 7. Related Tasks
相关NICE Skills

## 8. Assessment
如何验证自己掌握了该知识

## 9. Evidence
实验，设计文档，项目记录

## 学习笔记
TLS提供了安全通信,而它依靠TLS证书,用它来提供Trust可靠性.防止MITM
现状是企业并未认识到证书管理的重要性,证书也被不同的小组管理着,它们是不同服务器或系统的管理员.而安全团队很难把这个事做到统一管理.NIST SP1800-16用于提供以下方面的指导
- defining operational and security policies and identifying roles and responsililitites
- establishing comprehensive certificate inventories and ownership tracking
- conducting continuous monitoring of certificates' operational and security status
- automating certificate management to minimize human error and maximize efficiency on a large scale
- enabling rapid migration to new certificates and keys when certificates authorities or cryptographic mechanisms are found to be weak, compromised, or vulnerable

风险点,已经列进了Risk Ratings
- application outages caused by expired TLS server cert
- hidden intrusion, exfiltration, disclosure of sensitive data, or other attacks  resulting from encrypted threats or server impersonation
- application outages or attacks resulting from delayed replacement of large numbers of cert and private keys in response to either CA compromise or discovery of vulnerabilities in cryptographic algorithms or libraries


Scope
只限定Server端的证书管理,而Client端的不在讨论范围.
组织可以选择实施TLS Traffic Inspection,也可以不这样.主要取决于Tradeoff,在流量安全性和流量可见性之间.
CP的FW有没有这个Inspection呢?
