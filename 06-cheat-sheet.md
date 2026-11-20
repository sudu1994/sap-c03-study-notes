# SAP-C03 Cheat Sheet

> 🔰 <b>N</b>ew <b>t</b>o <b>a</b> <b>te</b>rm? <b>Conc</b>epts <b>li</b>nk <b>t</b>o <b>pla</b>in-<b>Engl</b>ish <b>explan</b>ations <b>i</b>n [<b>t</b>he <b>bas</b>ics <b>pa</b>ge](00-architecture-basics.md) <b>o</b>n <b>fir</b>st <b>ment</b>ion, <b>a</b>nd <b>eve</b>ry <b>abbrev</b>iation <b>i</b>s <b>spel</b>led <b>o</b>ut <b>o</b>n <b>fir</b>st <b>u</b>se <b>a</b>nd <b>lis</b>ted <b>i</b>n <b>t</b>he [<b>glos</b>sary](00-abbreviations-glossary.md).

> <b>Rap</b>id <b>rev</b>iew: "<b>i</b>f <b>t</b>he <b>scen</b>ario <b>sa</b>ys <b>X</b> → <b>cho</b>ose <b>Y</b>," <b>tra</b>ps <b>a</b>nd <b>numb</b>ers. 75 <b>quest</b>ions (65 <b>sco</b>red + 10 <b>unsc</b>ored), 180 <b>minu</b>tes, <b>pa</b>ss 720/1000. <b>Doma</b>ins: <b>Archit</b>ecture <b>Des</b>ign 25%, <b>Secu</b>rity/<b>Compl</b>iance/<b>Gover</b>nance 25%, <b>Co</b>st 15%, <b>Resil</b>ience/<b>Migra</b>tion/<b>Conti</b>nuity 15%, <b>Operat</b>ional <b>Excel</b>lence/<b>Autom</b>ation 20%. SAP-C03 <b>i</b>s <b>i</b>n <b>u</b>se <b>fr</b>om <b>Nove</b>mber 17, 2026.

## Keyword → answer decoder

### Architecture design

| <b>I</b>f <b>t</b>he <b>scen</b>ario <b>sa</b>ys… | <b>Cho</b>ose… |
|---|---|
| <b>Orde</b>red <b>p</b>er <b>ent</b>ity, <b>n</b>o <b>dupli</b>cates, <b>hi</b>gh <b>vol</b>ume | **Simple Queue Service (SQS) First-In, First-Out [FIFO] (message group per entity, high-throughput)** <b>o</b>r **Kinesis partition key** + [<b>idempo</b>tency](00-architecture-basics.md#idempotency) |
| <b>Rou</b>te <b>eve</b>nts <b>acr</b>oss 100 <b>acco</b>unts <b>centr</b>ally | **EventBridge cross-account buses** (<b>o</b>rg <b>pol</b>icy) |
| <b>Eve</b>nt <b>inges</b>tion <b>surv</b>ives <b>Reg</b>ion <b>out</b>age | **EventBridge global endpoints** |
| <b>Lo</b>ng, <b>audit</b>able <b>work</b>flow <b>wi</b>th [<b>compen</b>sation](00-architecture-basics.md#saga-and-compensation) | **Step Functions Standard (saga)** |
| <b>Work</b>flow <b>log</b>ic <b>i</b>n <b>co</b>de <b>wi</b>th <b>checkp</b>oints <b>a</b>nd <b>wai</b>ts | **Lambda [durable functions](00-architecture-basics.md#durable-execution)** |
| <b>Mill</b>ions <b>o</b>f <b>sho</b>rt <b>workf</b>lows <b>chea</b>ply | **Step Functions Express** |
| <b>Proc</b>ess <b>mill</b>ions <b>o</b>f <b>Sim</b>ple <b>Stor</b>age <b>Serv</b>ice (S3) <b>obje</b>cts | **Distributed Map** |
| [<b>Microse</b>rvices](00-architecture-basics.md#microservices-and-service-mesh) <b>acr</b>oss VPCs/<b>acco</b>unts <b>wi</b>th <b>Iden</b>tity <b>a</b>nd <b>Acc</b>ess <b>Manag</b>ement (IAM) <b>au</b>th | **Virtual Private Cloud (VPC) Lattice** |
| <b>Elas</b>tic <b>Conta</b>iner <b>Serv</b>ice (ECS) <b>serv</b>ice <b>disco</b>very + <b>metr</b>ics | **ECS Service Connect** |
| <b>Effic</b>ient <b>Elas</b>tic <b>Kuber</b>netes <b>Serv</b>ice (EKS) <b>no</b>de <b>scal</b>ing | **Karpenter**; <b>que</b>ue-<b>dri</b>ven <b>po</b>ds → **Kubernetes Event-Driven Autoscaling (KEDA)** |
| <b>Ma</b>ny K8s <b>serv</b>ices, <b>f</b>ew <b>lo</b>ad <b>balan</b>cers | **Application Load Balancer (ALB) IngressGroup** |
| <b>Sta</b>tic IP <b>addre</b>sses (IPs) + <b>glo</b>bal <b>fail</b>over | **Global Accelerator** |
| <b>Che</b>ap <b>hea</b>der/<b>Unif</b>orm <b>Reso</b>urce <b>Loca</b>tor (URL) <b>log</b>ic <b>a</b>t <b>ed</b>ge | **CloudFront Functions**; <b>netw</b>ork <b>cal</b>ls → **Lambda@Edge** |
| <b>Pu</b>sh <b>t</b>o <b>brow</b>sers | **Application Programming Interface (API) Gateway WebSocket** (+ <b>Dyna</b>moDB <b>connec</b>tions) |
| <b>Regul</b>ated <b>tena</b>nts <b>isol</b>ated, <b>oth</b>ers <b>che</b>ap | **Bridge model** ([<b>si</b>lo](00-architecture-basics.md#multi-tenancy-and-tenant-isolation) + <b>po</b>ol) |
| <b>Ten</b>ant <b>c</b>an <b>on</b>ly <b>re</b>ad <b>o</b>wn <b>ite</b>ms | **[Attribute-Based Access Control [ABAC]](00-architecture-basics.md#least-privilege-abac-and-rbac) + `dynamodb:LeadingKeys`**, <b>ten</b>ant <b>cla</b>ims |
| <b>P</b>er-<b>ten</b>ant <b>encry</b>ption | **Per-tenant Key Management Service (KMS) keys** |
| <b>Gen</b>AI <b>gover</b>nance <b>acr</b>oss <b>tea</b>ms | **Service Control Policy (SCP) model allow-list + guardrail condition + application [inference profiles](00-architecture-basics.md#foundation-models-and-inference)** (<b>o</b>r <b>cent</b>ral <b>gate</b>way) |
| <b>Age</b>nt <b>wi</b>th <b>Op</b>en <b>Authori</b>zation (<b>OAu</b>th) <b>too</b>ls <b>o</b>n <b>beh</b>alf <b>o</b>f <b>use</b>rs | **AgentCore Runtime + Gateway + Identity** |
| <b>Thous</b>ands <b>o</b>f <b>p</b>er-<b>cust</b>omer <b>mod</b>els | **SageMaker Multi-Model Endpoint (MME)** |
| <b>Entitl</b>ement-<b>awa</b>re [<b>Retri</b>eval-<b>Augme</b>nted <b>Gener</b>ation [RAG]](00-architecture-basics.md#rag) | **KB metadata filters** / <b>p</b>er-<b>ten</b>ant KBs |
| <b>Chea</b>pest <b>hu</b>ge <b>vec</b>tor <b>sto</b>re | **S3 Vectors** |
| <b>M</b>ax <b>Dir</b>ect <b>Conn</b>ect (DX) <b>resil</b>iency | **2 locations × 2 devices** |
| <b>Che</b>ap DX <b>bac</b>kup | **Site-to-Site Virtual Private Network (VPN) via Transit Gateway (TGW)** |
| <b>Bra</b>nch <b>Netw</b>ork <b>Fi</b>le <b>Sys</b>tem (NFS) <b>wi</b>th S3 <b>back</b>end | **S3 File Gateway** |
| <b>Nigh</b>tly NAS → S3 <b>wi</b>th <b>verifi</b>cation | **DataSync** |
| SOAP <b>leg</b>acy <b>a</b>s <b>Represen</b>tational <b>Sta</b>te <b>Tran</b>sfer (REST) | **API Gateway mapping templates (+ Lambda)** |
| <b>Exis</b>ting <b>Ja</b>va <b>Mess</b>age <b>Serv</b>ice (JMS) <b>ap</b>ps | **Amazon MQ** |
| <b>O</b>n-<b>pr</b>em <b>reso</b>lves <b>Ama</b>zon <b>W</b>eb <b>Serv</b>ices (AWS) <b>priv</b>ate <b>zon</b>es | **Resolver inbound endpoint** |
| AWS <b>reso</b>lves <b>o</b>n-<b>pr</b>em <b>nam</b>es (<b>ma</b>ny <b>Virt</b>ual <b>Priv</b>ate <b>Clo</b>uds [VPCs]) | **Outbound endpoint + RAM-shared rules / Profiles** |
| <b>Da</b>ta <b>mu</b>st <b>st</b>ay <b>o</b>n-<b>pr</b>em <b>wi</b>th AWS <b>Applic</b>ation <b>Progra</b>mming <b>Inter</b>faces (APIs) | **Outposts** |
| <b>Conta</b>iners <b>o</b>n <b>fact</b>ory <b>serv</b>ers | **ECS Anywhere / EKS Hybrid Nodes** |
| <b>Hund</b>reds <b>o</b>f VPCs + <b>hyb</b>rid | **Transit Gateway / Cloud WAN** |
| <b>Serv</b>ice <b>t</b>o <b>ma</b>ny VPCs, <b>overla</b>pping <b>Class</b>less <b>Int</b>er-<b>Dom</b>ain <b>Rout</b>ing <b>ran</b>ges (CIDRs) | **PrivateLink** |
| <b>N</b>o <b>overla</b>pping CIDRs <b>acr</b>oss <b>o</b>rg | **[IP Address Manager [IPAM]](00-architecture-basics.md#cidr-planning-and-ipam)** |
| <b>Cent</b>ral <b>inspe</b>ction [<b>ea</b>st-<b>we</b>st](00-architecture-basics.md#north-south-vs-east-west-traffic) | **Network Firewall + TGW appliance mode** |
| <b>Thi</b>rd-<b>par</b>ty <b>firew</b>alls | **Gateway Load Balancer (GWLB)** |
| IPv6-<b>on</b>ly <b>t</b>o <b>Inte</b>rnet <b>Prot</b>ocol <b>vers</b>ion 4 (IPv4) <b>serv</b>ices | **DNS IPv6-to-IPv4 synthesis (DNS64) + Network Address Translation IPv6-to-IPv4 (NAT64)** |
| <b>Atomi</b>city, <b>Consis</b>tency, <b>Isola</b>tion, <b>Durab</b>ility (ACID) <b>upda</b>tes <b>i</b>n [<b>da</b>ta <b>la</b>ke](00-architecture-basics.md#data-lake-and-lakehouse) | **Iceberg (S3 Tables)** |
| <b>Col</b>umn-<b>lev</b>el <b>la</b>ke <b>permis</b>sions | **Lake Formation** |
| <b>Mul</b>ti-<b>Reg</b>ion <b>relat</b>ional <b>wri</b>tes, [<b>str</b>ong <b>consis</b>tency](00-architecture-basics.md#consistency-models) | **Aurora DSQL** |
| [<b>Reco</b>very <b>Poi</b>nt <b>Objec</b>tive [RPO]](00-architecture-basics.md#rpo-and-rto) ~1 <b>s</b> <b>relat</b>ional <b>Disa</b>ster <b>Reco</b>very (DR) | **Aurora Global Database** |
| <b>Mul</b>ti-<b>Reg</b>ion <b>k</b>ey-<b>val</b>ue | **DynamoDB global tables** |
| <b>Hi</b>gh-<b>Perfor</b>mance <b>Compu</b>ting (HPC) <b>o</b>n S3 <b>da</b>ta | **FSx for Lustre** |
| <b>Joi</b>nt <b>anal</b>ysis <b>with</b>out <b>shar</b>ing <b>r</b>aw <b>da</b>ta | **Clean Rooms** |

### Security, compliance, governance

| <b>I</b>f <b>t</b>he <b>scen</b>ario <b>sa</b>ys… | <b>Cho</b>ose… |
|---|---|
| <b>Sin</b>gle <b>Si</b>gn-<b>O</b>n (SSO) + <b>autom</b>atic <b>us</b>er <b>lifec</b>ycle | **Identity Center + Security Assertion Markup Language (SAML) + System for Cross-domain Identity Management (SCIM)** |
| <b>Mach</b>ine-<b>t</b>o-<b>mach</b>ine <b>OAu</b>th <b>sco</b>pes | **Cognito client credentials** |
| EKS <b>p</b>od <b>permis</b>sions | **EKS Pod Identity** |
| <b>Ten</b>ant-<b>sco</b>ped <b>tempo</b>rary <b>acc</b>ess | **Token vending machine (session policy/tags)** |
| <b>N</b>o <b>exfilt</b>ration <b>t</b>o <b>n</b>on-<b>o</b>rg <b>buck</b>ets | **SCP + VPC endpoint policy `aws:ResourceOrgID`** |
| <b>N</b>o <b>exte</b>rnal <b>acc</b>ess <b>t</b>o <b>o</b>ur <b>resou</b>rces | **Resource Control Policy (RCP) `aws:PrincipalOrgID`** |
| <b>O</b>n-<b>pr</b>em/<b>oth</b>er-<b>clo</b>ud <b>workl</b>oads | **IAM Roles Anywhere / OpenID Connect (OIDC) federation** |
| <b>Mut</b>ual <b>Trans</b>port <b>Lay</b>er <b>Secu</b>rity (TLS) <b>inte</b>rnal | **Private Certificate Authority (CA)** |
| <b>Dedic</b>ated <b>Hard</b>ware <b>Secu</b>rity <b>Mod</b>ule (HSM) + KMS | **CloudHSM custom key store** |
| <b>Ke</b>ys <b>outs</b>ide AWS | **External Key Store (XKS)** |
| <b>Quan</b>tum-<b>sa</b>fe <b>tran</b>sit | **Hybrid Post-Quantum (PQ) TLS ([ML-KEM](00-architecture-basics.md#post-quantum-cryptography-pqc))** |
| <b>Quan</b>tum-<b>sa</b>fe <b>signa</b>tures | **KMS Module-Lattice Digital Signature Algorithm (ML-DSA) keys** |
| <b>Se</b>lf-<b>serv</b>ice <b>compl</b>iant <b>acco</b>unts | **Control Tower Account Factory** |
| <b>Aud</b>it <b>a</b>ll <b>prom</b>pts, <b>Perso</b>nally <b>Identi</b>fiable <b>Inform</b>ation (PII) <b>mas</b>ked | **Bedrock invocation logging + Logs data protection** |
| <b>Sha</b>re TGW | **RAM** |
| <b>Cen</b>ter <b>f</b>or <b>Inte</b>rnet <b>Secu</b>rity (CIS) <b>compl</b>iance <b>o</b>rg-<b>wi</b>de | **Security Hub Cloud Security Posture Management (CSPM)** |
| <b>O</b>rg <b>patc</b>hing | **Patch Manager patch policies** |
| <b>Ke</b>ys <b>nev</b>er <b>i</b>n AWS / [<b>sovere</b>ignty](00-architecture-basics.md#data-sovereignty-and-residency) | **XKS**, <b>Reg</b>ion <b>de</b>ny, <b>Euro</b>pean <b>Sover</b>eign <b>Clo</b>ud |
| <b>Bedr</b>ock <b>da</b>ta <b>sta</b>ys <b>i</b>n EU | **Geographic (EU) inference profile** |
| <b>AWS</b>'s <b>compl</b>iance <b>repo</b>rts | **Artifact**; <b>o</b>ur <b>evid</b>ence → **Audit Manager** |
| <b>Iden</b>tify <b>thre</b>ats <b>ear</b>ly | **Threat modeling ([Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege [STRIDE]](00-architecture-basics.md#threat-modeling), Threat Composer)** |
| <b>Blo</b>ck <b>top</b>ics/<b>ma</b>sk PII <b>i</b>n <b>Gen</b>AI | **Bedrock [Guardrails](00-architecture-basics.md#guardrails)** |
| <b>Age</b>nt <b>acc</b>ess <b>wi</b>th <b>us</b>er <b>permis</b>sions | **AgentCore Identity** |
| <b>Mana</b>ger <b>appr</b>oves <b>Artif</b>icial <b>Intell</b>igence (AI) <b>act</b>ion | **Step Functions task token** |

### Cost

| <b>I</b>f <b>t</b>he <b>scen</b>ario <b>sa</b>ys… | <b>Cho</b>ose… |
|---|---|
| <b>Comp</b>ute <b>mov</b>ing <b>acr</b>oss EC2/<b>Farg</b>ate/<b>Lam</b>bda | **Compute [Savings Plans](00-architecture-basics.md#pricing-levers)** |
| <b>Ste</b>ady <b>datab</b>ases <b>chan</b>ging <b>engi</b>nes | **Database Savings Plans** |
| <b>Rese</b>rved <b>Grap</b>hics <b>Proce</b>ssing <b>Un</b>it (GPU) <b>capa</b>city <b>f</b>or <b>trai</b>ning | **Capacity Blocks for Machine Learning (ML) / Training Plans** |
| <b>Interru</b>ptible <b>conta</b>iners | **Fargate Spot** |
| <b>Offl</b>ine <b>Lar</b>ge <b>Lang</b>uage <b>Mod</b>el (LLM) <b>proce</b>ssing | **Bedrock batch inference** |
| <b>Repe</b>ated <b>lo</b>ng <b>prom</b>pts | **Prompt [caching](00-architecture-basics.md#caching-patterns)**; <b>simi</b>lar <b>quest</b>ions → **semantic cache** |
| <b>Red</b>uce <b>ori</b>gin <b>fetc</b>hes | **CloudFront Origin Shield** |
| <b>Netw</b>ork <b>Addr</b>ess <b>Transl</b>ation (NAT) <b>cos</b>ts <b>fr</b>om S3 | **Gateway endpoint** |
| <b>Hea</b>vy <b>traf</b>fic <b>betw</b>een 2 VPCs <b>v</b>ia TGW | **Peering** |
| <b>Cro</b>ss-AZ <b>Kaf</b>ka <b>char</b>ges | **Managed Streaming for Apache Kafka (MSK) follower fetching** |
| <b>Bedr</b>ock <b>throt</b>tling <b>with</b>out <b>buy</b>ing <b>capa</b>city | **Cross-Region inference profiles** |
| <b>Sha</b>red EKS <b>co</b>st <b>p</b>er <b>te</b>am | **Split cost allocation data** |
| <b>Sha</b>red <b>cos</b>ts <b>spl</b>it | **Cost Categories split charges** |
| <b>Gen</b>AI [<b>charg</b>eback](00-architecture-basics.md#unit-economics-showback-and-chargeback) | **Application inference profiles + tags** |
| <b>Unexp</b>ected <b>spe</b>nd | **Cost Anomaly Detection** |
| <b>Enfo</b>rce <b>ta</b>gs <b>a</b>t <b>crea</b>tion | **SCP `aws:RequestTag`** + <b>t</b>ag <b>poli</b>cies |
| <b>Unkn</b>own <b>acc</b>ess <b>patt</b>erns | **S3 Intelligent-Tiering** |
| gp2 <b>overs</b>ized <b>f</b>or <b>Inp</b>ut/<b>Out</b>put <b>Opera</b>tions <b>P</b>er <b>Sec</b>ond (IOPS) | **gp3** |
| <b>Aur</b>ora <b>I</b>/<b>O</b> <b>hea</b>vy | **I/O-Optimized** |
| <b>D</b>ev DB <b>f</b>ew <b>hou</b>rs/<b>d</b>ay | **Aurora Serverless v2 auto-pause** |
| <b>Lo</b>gs <b>rar</b>ely <b>re</b>ad | **Retention + S3 archive / IA class** |

### Resilience, migration, continuity

| <b>I</b>f <b>t</b>he <b>scen</b>ario <b>sa</b>ys… | <b>Cho</b>ose… |
|---|---|
| <b>Depen</b>dency <b>mapp</b>ing <b>f</b>or [<b>wav</b>es](00-architecture-basics.md#wave-planning) | **Application Discovery Service agents + Migration Hub / AWS Transform** |
| <b>Busi</b>ness <b>ca</b>se | **Migration Evaluator** |
| [<b>Reh</b>ost](00-architecture-basics.md#migration-strategies-7-rs) <b>hund</b>reds <b>o</b>f <b>serv</b>ers | **AWS Transform MGN** |
| <b>VMw</b>are <b>migra</b>tion <b>wi</b>th AI <b>he</b>lp | **AWS Transform for VMware** |
| <b>Ora</b>cle → <b>Aur</b>ora <b>Postg</b>reSQL | **Schema Conversion + Database Migration Service (DMS) full load + Change Data Capture (CDC)** |
| <b>Struc</b>tured <b>Que</b>ry <b>Lang</b>uage (SQL) <b>Ser</b>ver <b>ap</b>ps <b>o</b>n <b>Postg</b>reSQL | **Babelfish** |
| <b>Hund</b>reds <b>o</b>f TB, <b>sl</b>ow <b>li</b>nk | **Snowball Edge / Data Transfer Terminal** |
| <b>Increm</b>ental <b>moderni</b>zation | **[Strangler fig](00-architecture-basics.md#strangler-fig-pattern)** |
| <b>Com</b>mon <b>Busi</b>ness-<b>Orie</b>nted <b>Lang</b>uage (COBOL) → <b>Ja</b>va | **AWS Transform for mainframe / Blu Age** |
| <b>Ser</b>ver DR, RPO <b>seco</b>nds, <b>l</b>ow <b>co</b>st | **Elastic Disaster Recovery** |
| <b>Vali</b>date <b>Reco</b>very <b>Ti</b>me <b>Objec</b>tive (RTO)/RPO + [<b>runb</b>ooks](00-architecture-basics.md#runbooks-and-automated-remediation) | **Resilience Hub** |
| <b>Sa</b>fe <b>Regi</b>onal <b>fail</b>over <b>swit</b>ches | **Application Recovery Controller (ARC) routing controls**; <b>orches</b>trated → **Region switch** |
| <b>O</b>rg <b>bac</b>kup <b>enforc</b>ement | **AWS Backup org policies** |
| <b>Snaps</b>hots <b>undele</b>table | **Elastic Block Store (EBS) snapshot lock** |
| <b>Immut</b>able <b>back</b>ups | **Vault Lock compliance + air-gapped vault** |
| <b>Surv</b>ive <b>Availa</b>bility <b>Zo</b>ne (AZ) <b>lo</b>ss <b>with</b>out <b>scal</b>ing | **[Static stability](00-architecture-basics.md#resilience-patterns)** |
| <b>Cha</b>os <b>wi</b>th <b>au</b>to <b>st</b>op | **Fault Injection Service (FIS) + stop conditions** |

### Operational excellence

| <b>I</b>f <b>t</b>he <b>scen</b>ario <b>sa</b>ys… | <b>Cho</b>ose… |
|---|---|
| <b>Reus</b>able <b>typ</b>ed <b>inf</b>ra <b>compo</b>nents | **Cloud Development Kit (CDK)** |
| <b>Blo</b>ck <b>n</b>on-<b>compl</b>iant <b>sta</b>cks <b>bef</b>ore <b>cre</b>ate | **CloudFormation Hooks (Guard)** |
| <b>Enfo</b>rce <b>rul</b>es <b>o</b>n <b>a</b>ll CDK <b>const</b>ructs | **CDK Aspects** |
| DB <b>pass</b>word <b>n</b>ot <b>i</b>n <b>temp</b>late | **ManageMasterUserPassword / dynamic reference** |
| <b>Base</b>line <b>t</b>o <b>a</b>ll <b>acco</b>unts <b>in</b>cl. <b>n</b>ew | **Service-managed StackSets** |
| <b>Scan</b>ned + <b>sig</b>ned <b>ima</b>ges <b>on</b>ly | **Inspector + Signer/Notation + admission control** |
| <b>Cro</b>ss-<b>acco</b>unt <b>pr</b>od <b>depl</b>oys | **Tools account pipeline + cross-account roles + KMS artifacts** |
| <b>Pro</b>mpt/<b>mod</b>el <b>qual</b>ity <b>ga</b>te | **Bedrock Evaluations** |
| <b>Can</b>ary <b>wi</b>th <b>au</b>to <b>roll</b>back | **CodeDeploy [canary](00-architecture-basics.md#deployment-strategies) + alarms** |
| <b>Ven</b>dor-<b>neut</b>ral <b>instrume</b>ntation | **AWS Distro for OpenTelemetry (ADOT)** |
| EKS <b>p</b>od <b>metr</b>ics | **Container Insights enhanced** |
| <b>Cent</b>ral <b>lo</b>gs, 7-<b>ye</b>ar <b>reten</b>tion | **Cross-account subscription → Firehose → S3 Glacier** |
| <b>Pa</b>ge <b>o</b>n-<b>ca</b>ll <b>wi</b>th <b>runb</b>ooks | **Incident Manager** |
| <b>Age</b>nt <b>st</b>ep <b>trac</b>ing | **AgentCore Observability** |
| <b>Synth</b>etic <b>us</b>er <b>jour</b>neys | **Synthetics**; <b>re</b>al <b>use</b>rs → **[Real User Monitoring [RUM]](00-architecture-basics.md#synthetic-monitoring-and-rum)** |
| <b>Err</b>or-<b>bud</b>get <b>aler</b>ting | **Application Signals [Service Level Objective [SLO]](00-architecture-basics.md#sli-slo-and-sla) burn-rate** |
| <b>Avo</b>id <b>quo</b>ta <b>lim</b>its <b>a</b>t <b>lau</b>nch | **[Service Quotas](00-architecture-basics.md#service-quotas-and-capacity-planning) alarms/templates** |
| <b>Sa</b>fe <b>fle</b>et <b>remedi</b>ation | **Systems Manager (SSM) rate control + error threshold** |
| <b>Dai</b>ly <b>patt</b>ern + <b>sl</b>ow <b>bo</b>ot | **Predictive scaling + warm pools** |

## Top traps

1. [<b>A</b>t-<b>lea</b>st-<b>on</b>ce](00-architecture-basics.md#delivery-guarantees) <b>b</b>y <b>defa</b>ult → <b>idempo</b>tency.
2. VPC <b>peer</b>ing <b>n</b>ot [<b>trans</b>itive](00-architecture-basics.md#transitive-routing); TGW <b>char</b>ges <b>p</b>er GB.
3. <b>Gate</b>way <b>endpo</b>ints <b>on</b>ly <b>fr</b>om <b>ins</b>ide <b>t</b>he VPC.
4. <b>Serv</b>ice <b>Cont</b>rol <b>Poli</b>cies (SCPs) <b>lim</b>it <b>princ</b>ipals, <b>Reso</b>urce <b>Cont</b>rol <b>Poli</b>cies (RCPs) <b>lim</b>it <b>resou</b>rces; SCPs <b>don</b>'t <b>app</b>ly <b>t</b>o <b>t</b>he <b>manag</b>ement <b>acco</b>unt.
5. <b>Bedr</b>ock <b>invoc</b>ation <b>lo</b>gs <b>o</b>ff <b>b</b>y <b>defa</b>ult.
6. <b>Comp</b>ute SP <b>cov</b>ers <b>Farg</b>ate/<b>Lam</b>bda; <b>Elas</b>tic <b>Comp</b>ute <b>Clo</b>ud (EC2) <b>Inst</b>ance SP <b>does</b>n't.
7. <b>Savi</b>ngs <b>Pla</b>ns <b>don</b>'t <b>rese</b>rve <b>capa</b>city.
8. <b>Glo</b>bal <b>Accele</b>rator <b>avo</b>ids <b>Dom</b>ain <b>Na</b>me <b>Sys</b>tem (DNS) <b>cach</b>ing; <b>Rou</b>te 53 <b>fail</b>over <b>depe</b>nds <b>o</b>n <b>Ti</b>me <b>T</b>o <b>Li</b>ve (TTL).
9. <b>Pil</b>ot <b>lig</b>ht (<b>da</b>ta <b>li</b>ve, <b>comp</b>ute <b>o</b>ff) <b>v</b>s [<b>wa</b>rm <b>stan</b>dby](00-architecture-basics.md#dr-strategies) (<b>sma</b>ll <b>runn</b>ing <b>sta</b>ck).
10. <b>Elas</b>tic <b>Disa</b>ster <b>Reco</b>very ≠ AWS <b>Bac</b>kup (<b>conti</b>nuous <b>blo</b>ck <b>replic</b>ation <b>v</b>s <b>peri</b>odic <b>back</b>ups).
11. <b>Hoo</b>ks <b>prev</b>ent; <b>Con</b>fig <b>dete</b>cts.
12. <b>Bui</b>ld <b>on</b>ce, <b>prom</b>ote <b>t</b>he <b>sa</b>me <b>arti</b>fact.

## Numbers

| <b>It</b>em | <b>Val</b>ue |
|---|---|
| <b>Ex</b>am | 75 <b>quest</b>ions (65 <b>sco</b>red), 180 <b>m</b>in, <b>pa</b>ss 720 |
| <b>St</b>ep <b>Funct</b>ions | <b>Stan</b>dard ≤ 1 <b>ye</b>ar; <b>Expr</b>ess ≤ 5 <b>m</b>in |
| SQS FIFO | 300 <b>Transa</b>ctions <b>P</b>er <b>Sec</b>ond (TPS) <b>p</b>er API (3,000 <b>batc</b>hed); <b>hi</b>gh-<b>throu</b>ghput <b>mo</b>de <b>hig</b>her |
| API <b>Gate</b>way <b>WebSo</b>cket | <b>id</b>le 10 <b>m</b>in, <b>m</b>ax <b>conne</b>ction 2 <b>h</b> |
| <b>Aur</b>ora <b>Glo</b>bal <b>Data</b>base | < 1 <b>s</b> [<b>l</b>ag](00-architecture-basics.md#replication-lag); <b>u</b>p <b>t</b>o 10 <b>secon</b>dary <b>Regi</b>ons |
| DX <b>resil</b>iency | <b>m</b>ax = 2 <b>locat</b>ions <b>×</b> 2 <b>devi</b>ces |
| <b>Sp</b>ot / <b>Comp</b>ute SP / EC2 SP | <b>u</b>p <b>t</b>o 90% / 66% / 72% |
| S3 IA / <b>Glac</b>ier <b>Inst</b>ant <b>Retri</b>eval (<b>Glac</b>ier IR) & <b>Flex</b>ible / <b>De</b>ep <b>Arch</b>ive <b>m</b>in | 30 / 90 / 180 <b>da</b>ys |
| KMS <b>rota</b>tion | 90–2,560 <b>da</b>ys |
| <b>Bac</b>kup <b>co</b>ld <b>stor</b>age | ≥ 90 <b>da</b>ys |
