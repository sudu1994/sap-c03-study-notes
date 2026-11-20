# Domain 1: Architecture Design and Implementation Built for the Cloud (25%)

> 🔰 <b>N</b>ew <b>t</b>o <b>a</b> <b>te</b>rm? <b>Conc</b>epts <b>li</b>nk <b>t</b>o <b>pla</b>in-<b>Engl</b>ish <b>explan</b>ations <b>i</b>n [<b>t</b>he <b>bas</b>ics <b>pa</b>ge](00-architecture-basics.md) <b>o</b>n <b>fir</b>st <b>ment</b>ion, <b>a</b>nd <b>eve</b>ry <b>abbrev</b>iation <b>i</b>s <b>spel</b>led <b>o</b>ut <b>o</b>n <b>fir</b>st <b>u</b>se <b>a</b>nd <b>lis</b>ted <b>i</b>n <b>t</b>he [<b>glos</b>sary](00-abbreviations-glossary.md).

> **About 16 of the 65 scored questions. Tied for the biggest domain.**
>
> <b>Tes</b>ts <b>whet</b>her <b>y</b>ou <b>c</b>an <b>des</b>ign <b>clo</b>ud-<b>nat</b>ive <b>applic</b>ations (<b>eve</b>nts, [<b>state</b>less](00-architecture-basics.md#stateless-vs-stateful) <b>serv</b>ices, <b>serve</b>rless <b>pipel</b>ines, <b>dura</b>ble <b>workf</b>lows, <b>conta</b>iners, <b>mes</b>hes, <b>scal</b>ing, <b>ingr</b>ess, <b>ed</b>ge, <b>re</b>al-<b>ti</b>me, <b>mul</b>ti-<b>tena</b>ncy), <b>integ</b>rate AI/ML (<b>Bedr</b>ock, <b>age</b>nts, [<b>Retri</b>eval-<b>Augme</b>nted <b>Gener</b>ation [RAG]](00-architecture-basics.md#rag), <b>SageM</b>aker <b>infer</b>ence), <b>des</b>ign <b>hyb</b>rid <b>integr</b>ation (<b>connec</b>tivity, <b>da</b>ta <b>sy</b>nc, <b>leg</b>acy <b>integr</b>ation, <b>Dom</b>ain <b>Na</b>me <b>Sys</b>tem [DNS], <b>hyb</b>rid <b>comp</b>ute), <b>netw</b>orks (<b>mul</b>ti-VPC, <b>Inte</b>rnet <b>Prot</b>ocol [IP] <b>plan</b>ning, <b>inspe</b>ction, [<b>Inte</b>rnet <b>Prot</b>ocol <b>vers</b>ion 6 [IPv6]](00-architecture-basics.md#dual-stack-and-ipv6), <b>glo</b>bal <b>rout</b>ing) <b>a</b>nd <b>da</b>ta/<b>stor</b>age/<b>data</b>base <b>archite</b>ctures.
>
> <b>Ta</b>gs <b>li</b>ke `[also: SAA]` <b>ma</b>rk <b>mate</b>rial <b>cove</b>red <b>i</b>n <b>anot</b>her <b>exa</b>m's <b>not</b>es. <b>I</b>t <b>i</b>s <b>sti</b>ll <b>cove</b>red <b>i</b>n <b>fu</b>ll <b>he</b>re.

## Table of contents

- [<b>Ex</b>am <b>tas</b>ks <b>a</b>nd <b>ski</b>lls](#exam-tasks-and-skills)
- [<b>Ta</b>sk 1.1: <b>Clo</b>ud-<b>nat</b>ive <b>archite</b>ctures](#task-11-cloud-native-architectures)
- [<b>Ta</b>sk 1.2: AI <b>a</b>nd ML <b>integr</b>ation](#task-12-ai-and-ml-integration)
- [<b>Ta</b>sk 1.3: <b>Hyb</b>rid <b>clo</b>ud <b>integr</b>ation](#task-13-hybrid-cloud-integration)
- [<b>Ta</b>sk 1.4: <b>Netw</b>ork <b>archite</b>ctures](#task-14-network-architectures)
- [<b>Ta</b>sk 1.5: <b>Da</b>ta, <b>stor</b>age <b>a</b>nd <b>data</b>base <b>archite</b>ctures](#task-15-data-storage-and-database-architectures)
- [<b>Gotc</b>has <b>a</b>nd <b>ex</b>am <b>tra</b>ps](#gotchas-and-exam-traps)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

## Exam tasks and skills

> <b>Summa</b>rized <b>fr</b>om <b>t</b>he <b>offi</b>cial <b>Ama</b>zon <b>W</b>eb <b>Serv</b>ices (AWS) <b>Certi</b>fied <b>Solut</b>ions <b>Archi</b>tect – <b>Profes</b>sional (SAP-C03) <b>ex</b>am <b>gui</b>de (<b>i</b>n <b>u</b>se <b>fr</b>om <b>Nove</b>mber 17, 2026). <b>Exa</b>ct <b>word</b>ing: https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03.html

**Task 1.1 Design architectures built for the cloud**: 1.1.1 [<b>eve</b>nt-<b>dri</b>ven](00-architecture-basics.md#event-driven-architecture) <b>messa</b>ging ([<b>idempo</b>tency](00-architecture-basics.md#idempotency), [<b>orde</b>ring](00-architecture-basics.md#ordering), <b>deli</b>very: <b>EventB</b>ridge, <b>Sim</b>ple <b>Que</b>ue <b>Serv</b>ice [SQS] FIFO/<b>stan</b>dard, <b>Sim</b>ple <b>Notifi</b>cation <b>Serv</b>ice [SNS], <b>Kine</b>sis <b>parti</b>tion <b>ke</b>ys) · 1.1.2 <b>state</b>less <b>ap</b>ps <b>wi</b>th <b>extern</b>alized <b>sta</b>te (<b>Dyna</b>moDB, <b>Sim</b>ple <b>Stor</b>age <b>Serv</b>ice [S3], <b>Elasti</b>Cache) · 1.1.3 <b>serve</b>rless <b>da</b>ta <b>pipel</b>ines (<b>Kine</b>sis, <b>Gl</b>ue, <b>Ath</b>ena, <b>Lam</b>bda) · 1.1.4 <b>dura</b>ble <b>mul</b>ti-<b>st</b>ep <b>workf</b>lows (<b>St</b>ep <b>Funct</b>ions, [<b>dura</b>ble <b>Lam</b>bda <b>funct</b>ions](00-architecture-basics.md#durable-execution)) · 1.1.5 <b>cro</b>ss-<b>acco</b>unt/<b>cro</b>ss-<b>Reg</b>ion <b>eve</b>nt <b>rout</b>ing · 1.1.6 <b>conta</b>iner [<b>orchest</b>ration](00-architecture-basics.md#orchestration-vs-choreography) (<b>Elas</b>tic <b>Kuber</b>netes <b>Serv</b>ice [EKS], <b>Elas</b>tic <b>Conta</b>iner <b>Serv</b>ice [ECS], <b>Farg</b>ate) · 1.1.7 [<b>serv</b>ice <b>me</b>sh](00-architecture-basics.md#microservices-and-service-mesh) (<b>Virt</b>ual <b>Priv</b>ate <b>Clo</b>ud [VPC] <b>Latt</b>ice, ECS <b>Serv</b>ice <b>Conn</b>ect) · 1.1.8 <b>Elas</b>tic <b>Conta</b>iner <b>Regi</b>stry (ECR) <b>scan</b>ning <b>a</b>nd <b>lifec</b>ycle · 1.1.9 <b>au</b>to <b>scal</b>ing <b>f</b>or <b>serve</b>rless/<b>conta</b>iners (<b>Lam</b>bda <b>concur</b>rency, <b>Horiz</b>ontal <b>P</b>od <b>Autos</b>caler [HPA], <b>Clus</b>ter <b>Autos</b>caler, ECS <b>serv</b>ice <b>au</b>to <b>scal</b>ing, <b>Applic</b>ation <b>Au</b>to <b>Scal</b>ing) · 1.1.10 <b>ingr</b>ess <b>patt</b>erns (<b>Applic</b>ation <b>Lo</b>ad <b>Bala</b>ncer [ALB], <b>Netw</b>ork <b>Lo</b>ad <b>Bala</b>ncer [NLB], AWS <b>Lo</b>ad <b>Bala</b>ncer <b>Contr</b>oller, <b>Applic</b>ation <b>Progra</b>mming <b>Inter</b>face [API] <b>Gate</b>way) · 1.1.11 <b>ed</b>ge <b>f</b>or <b>late</b>ncy (<b>Cloud</b>Front <b>Funct</b>ions, <b>Lam</b>bda@Edge) · 1.1.12 <b>re</b>al-<b>ti</b>me <b>WebSo</b>cket <b>a</b>nd <b>p</b>ub/<b>s</b>ub (API <b>Gate</b>way <b>WebSo</b>cket) · 1.1.13 [<b>mul</b>ti-<b>ten</b>ant](00-architecture-basics.md#multi-tenancy-and-tenant-isolation) <b>isola</b>tion (<b>si</b>lo/<b>po</b>ol, <b>Cogn</b>ito <b>ten</b>ant <b>cont</b>ext, <b>r</b>ow-<b>lev</b>el <b>secu</b>rity, <b>ten</b>ant-<b>spec</b>ific <b>encry</b>ption).

**Task 1.2 Integrate Artificial Intelligence (AI) and Machine Learning (ML)**: 1.2.1 <b>gener</b>ative AI <b>integr</b>ations <b>in</b>cl. <b>mul</b>ti-<b>acco</b>unt (<b>Bedr</b>ock) · 1.2.2 [<b>age</b>nt <b>archite</b>ctures](00-architecture-basics.md#ai-agents) <b>wi</b>th <b>too</b>ls (<b>Agent</b>Core, <b>Knowl</b>edge <b>Bas</b>es) · 1.2.3 ML <b>infer</b>ence (<b>SageM</b>aker AI <b>endpo</b>ints) · 1.2.4 RAG <b>inges</b>tion <b>a</b>nd <b>retri</b>eval (<b>Knowl</b>edge <b>Bas</b>es <b>wi</b>th <b>vec</b>tor <b>sto</b>res).

**Task 1.3 Hybrid integration**: 1.3.1 <b>redun</b>dant <b>hyb</b>rid <b>connec</b>tivity (<b>Dir</b>ect <b>Conn</b>ect, <b>Virt</b>ual <b>Priv</b>ate <b>Netw</b>ork [VPN], <b>Tran</b>sit <b>Gate</b>way) · 1.3.2 <b>hyb</b>rid <b>da</b>ta <b>sy</b>nc (<b>Data</b>Sync, <b>Stor</b>age <b>Gate</b>way, <b>Tran</b>sfer <b>Fam</b>ily) · 1.3.3 <b>leg</b>acy <b>moderni</b>zation <b>integr</b>ation <b>wi</b>th <b>transfor</b>mations (API <b>Gate</b>way, <b>Lam</b>bda, <b>Ama</b>zon MQ) · 1.3.4 <b>hyb</b>rid DNS (<b>Reso</b>lver <b>endpo</b>ints, <b>priv</b>ate <b>hos</b>ted <b>zon</b>es, [<b>spl</b>it-<b>hori</b>zon](00-architecture-basics.md#split-horizon-dns), <b>condit</b>ional <b>forwa</b>rding) · 1.3.5 <b>hyb</b>rid <b>comp</b>ute (EKS <b>Anyw</b>here, ECS <b>Anyw</b>here, <b>Outp</b>osts, <b>Loc</b>al <b>Zon</b>es).

**Task 1.4 Networks**: 1.4.1 <b>mul</b>ti-VPC <b>hyb</b>rid/<b>mul</b>ti-<b>acco</b>unt <b>connec</b>tivity (<b>peer</b>ing, <b>Privat</b>eLink) · 1.4.2 <b>subn</b>ets, [IP <b>Addr</b>ess <b>Mana</b>ger [IPAM]](00-architecture-basics.md#cidr-planning-and-ipam), <b>segmen</b>tation · 1.4.3 <b>netw</b>ork <b>secu</b>rity (<b>Netw</b>ork <b>Fire</b>wall, <b>W</b>eb <b>Applic</b>ation <b>Fire</b>wall [WAF], <b>Gate</b>way <b>Lo</b>ad <b>Bala</b>ncer [GWLB], <b>Secu</b>rity <b>Gro</b>ups [SGs], <b>Netw</b>ork <b>Acc</b>ess <b>Cont</b>rol <b>Lis</b>ts [NACLs], <b>Fl</b>ow <b>Lo</b>gs) · 1.4.4 IPv6 <b>a</b>nd <b>du</b>al-<b>sta</b>ck <b>migra</b>tion · 1.4.5 <b>glo</b>bal <b>rout</b>ing (<b>Rou</b>te 53 <b>poli</b>cies, <b>Glo</b>bal <b>Accele</b>rator).

**Task 1.5 Data, storage, databases**: 1.5.1 [<b>da</b>ta <b>la</b>ke](00-architecture-basics.md#data-lake-and-lakehouse)/<b>lakeh</b>ouse (S3, <b>La</b>ke <b>Forma</b>tion, <b>Reds</b>hift <b>Spec</b>trum, <b>Iceb</b>erg) · 1.5.2 <b>re</b>al-<b>ti</b>me <b>a</b>nd <b>bat</b>ch <b>analy</b>tics (<b>Elas</b>tic <b>MapRe</b>duce [EMR], <b>Reds</b>hift, <b>Mana</b>ged <b>Strea</b>ming <b>f</b>or <b>Apa</b>che <b>Kaf</b>ka [MSK], <b>AppF</b>low) · 1.5.3 <b>data</b>base <b>selec</b>tion · 1.5.4 <b>data</b>base <b>Hi</b>gh <b>Availa</b>bility (HA) <b>scal</b>ing (<b>re</b>ad <b>repl</b>icas, <b>Aur</b>ora <b>Glo</b>bal <b>Data</b>base, <b>Dyna</b>moDB <b>glo</b>bal <b>tab</b>les, <b>Mul</b>ti-AZ) · 1.5.5 <b>stor</b>age <b>b</b>y <b>acc</b>ess/<b>perfor</b>mance (S3, <b>Elas</b>tic <b>Blo</b>ck <b>Sto</b>re [EBS], <b>Elas</b>tic <b>Fi</b>le <b>Sys</b>tem [EFS], <b>F</b>Sx) · 1.5.6 [<b>cach</b>ing](00-architecture-basics.md#caching-patterns) (<b>Elasti</b>Cache, <b>Dyna</b>moDB <b>Accele</b>rator [DAX]) · 1.5.7 <b>catal</b>oging <b>a</b>nd <b>cro</b>ss-<b>acco</b>unt <b>da</b>ta <b>shar</b>ing (<b>Gl</b>ue <b>Da</b>ta <b>Cata</b>log, <b>La</b>ke <b>Forma</b>tion, <b>Cle</b>an <b>Roo</b>ms).

---

## Task 1.1: Cloud-native architectures

### Event-driven messaging design (skill 1.1.1) `[also: SAA, DVA]`

| <b>Ne</b>ed | <b>Cho</b>ose | <b>Not</b>es |
|---|---|---|
| <b>Buf</b>fer <b>wo</b>rk, <b>o</b>ne <b>cons</b>umer <b>p</b>er <b>mess</b>age, <b>unlim</b>ited <b>throu</b>ghput | **SQS standard** | [<b>A</b>t-<b>lea</b>st-<b>on</b>ce](00-architecture-basics.md#delivery-guarantees), <b>be</b>st-<b>eff</b>ort <b>ord</b>er → <b>idemp</b>otent <b>consu</b>mers; <b>De</b>ad-<b>Let</b>ter <b>Que</b>ue (DLQ); <b>visib</b>ility <b>time</b>out ≥ <b>proce</b>ssing <b>ti</b>me |
| <b>Str</b>ict <b>ord</b>er <b>p</b>er <b>ent</b>ity, <b>n</b>o <b>dupli</b>cates | **SQS First-In, First-Out [FIFO]** (`MessageGroupId` <b>p</b>er <b>ent</b>ity, <b>ded</b>up ID/<b>cont</b>ent-<b>bas</b>ed) | 300 <b>Transa</b>ctions <b>P</b>er <b>Sec</b>ond (TPS) <b>p</b>er API (3,000 <b>batc</b>hed); **high-throughput mode** <b>sca</b>les <b>p</b>er <b>mess</b>age <b>gro</b>up; <b>parall</b>elism = <b>num</b>ber <b>o</b>f <b>gro</b>ups |
| <b>F</b>an-<b>o</b>ut <b>t</b>o <b>ma</b>ny <b>subscr</b>ibers | **SNS** (+ SQS <b>p</b>er <b>cons</b>umer); **SNS FIFO** → SQS FIFO <b>f</b>or <b>orde</b>red <b>f</b>an-<b>o</b>ut | <b>Fil</b>ter <b>poli</b>cies; DLQ <b>p</b>er <b>subscr</b>iption |
| <b>Cont</b>ent-<b>bas</b>ed <b>rout</b>ing, AWS/<b>Sa</b>aS <b>eve</b>nts, <b>cro</b>ss-<b>acco</b>unt <b>bus</b>es, <b>rep</b>lay | **EventBridge** | <b>A</b>t-<b>lea</b>st-<b>on</b>ce, <b>n</b>o <b>orde</b>ring; <b>arch</b>ive/<b>rep</b>lay; <b>sch</b>ema <b>regi</b>stry; <b>Pip</b>es |
| <b>Orde</b>red <b>repla</b>yable <b>stre</b>ams, <b>ma</b>ny <b>consu</b>mers, <b>hi</b>gh <b>throu</b>ghput | **Kinesis Data Streams** (<b>parti</b>tion <b>k</b>ey → <b>sha</b>rd) / **MSK** (<b>k</b>ey → <b>parti</b>tion) | <b>Reten</b>tion <b>f</b>or <b>rep</b>lay; <b>enha</b>nced <b>f</b>an-<b>o</b>ut; <b>checkpo</b>inting |
| <b>Dura</b>ble <b>workf</b>lows <b>wi</b>th <b>sta</b>te | **Step Functions** | <b>Retr</b>ies, [<b>compen</b>sation](00-architecture-basics.md#saga-and-compensation), <b>hum</b>an <b>appr</b>oval |

- **Idempotency**: <b>idempo</b>tency <b>ke</b>ys (<b>ord</b>er ID) <b>wi</b>th <b>Dyna</b>moDB <b>condit</b>ional <b>wri</b>tes; SQS FIFO <b>ded</b>up (5-<b>m</b>in <b>win</b>dow); <b>St</b>ep <b>Funct</b>ions <b>Stan</b>dard <b>exac</b>tly-<b>on</b>ce <b>p</b>er <b>execu</b>tion <b>na</b>me; <b>Lam</b>bda <b>Power</b>tools <b>idempo</b>tency.
- **Delivery guarantees in practice**: <b>ass</b>ume <b>dupli</b>cates <b>a</b>nd <b>o</b>ut-<b>o</b>f-<b>ord</b>er <b>deli</b>very <b>unl</b>ess FIFO/<b>partit</b>ioned; <b>des</b>ign <b>consu</b>mers <b>t</b>o <b>reor</b>der <b>b</b>y <b>sequ</b>ence <b>numb</b>ers/<b>times</b>tamps <b>i</b>f <b>nee</b>ded.
- **Poison messages**: <b>De</b>ad-<b>Let</b>ter <b>Que</b>ues (DLQs) <b>wi</b>th <b>redr</b>ive, <b>Lam</b>bda <b>part</b>ial <b>bat</b>ch <b>respo</b>nses, <b>bis</b>ect <b>o</b>n <b>str</b>eam <b>err</b>ors.
- **Exam triggers:** "<b>proc</b>ess <b>paym</b>ents <b>i</b>n <b>ord</b>er <b>p</b>er <b>acco</b>unt, <b>n</b>o <b>dupli</b>cates, <b>hi</b>gh <b>vol</b>ume" → **SQS FIFO with message group per account (high-throughput mode)** <b>o</b>r **Kinesis with account partition key + idempotency**. "<b>Rou</b>te <b>eve</b>nts <b>b</b>y <b>attri</b>butes <b>t</b>o <b>diffe</b>rent <b>tea</b>ms' <b>acco</b>unts" → **EventBridge rules + cross-account buses**.

### Stateless applications and externalized state (skill 1.1.2) `[also: SAA]`

- <b>Mo</b>ve <b>sess</b>ions, <b>car</b>ts, <b>us</b>er <b>sta</b>te <b>a</b>nd <b>fil</b>es <b>o</b>ut <b>o</b>f <b>insta</b>nces/<b>conta</b>iners: **DynamoDB** (<b>dura</b>ble <b>k</b>ey-<b>val</b>ue, <b>Ti</b>me <b>T</b>o <b>Li</b>ve [TTL] <b>f</b>or <b>sess</b>ions, <b>glo</b>bal <b>tab</b>les <b>f</b>or <b>mul</b>ti-<b>Reg</b>ion), **ElastiCache (Valkey/Redis OSS)** (<b>s</b>ub-<b>m</b>s <b>sess</b>ion <b>sto</b>re, <b>leader</b>boards; <b>repl</b>icas/<b>Mul</b>ti-AZ; <b>Glo</b>bal <b>Datas</b>tore), **S3** (<b>fil</b>es, <b>lar</b>ge <b>obje</b>cts; <b>presi</b>gned URLs), **EFS** <b>f</b>or <b>sha</b>red <b>fil</b>es <b>wh</b>en <b>unavoi</b>dable; JSON <b>W</b>eb <b>Tok</b>en (JWT) <b>tok</b>ens <b>t</b>o <b>car</b>ry <b>iden</b>tity <b>statel</b>essly.
- <b>Bene</b>fits: <b>horiz</b>ontal <b>scal</b>ing, <b>sp</b>ot/<b>serve</b>rless <b>friend</b>liness, <b>ze</b>ro-<b>down</b>time <b>deploy</b>ments, <b>cro</b>ss-AZ/<b>Reg</b>ion <b>fail</b>over.
- **Exam triggers:** "<b>use</b>rs <b>lo</b>se <b>sess</b>ions <b>wh</b>en <b>insta</b>nces <b>sca</b>le <b>i</b>n" → **externalize sessions (ElastiCache/DynamoDB)** <b>inst</b>ead <b>o</b>f <b>sti</b>cky <b>sess</b>ions.

### Serverless data processing pipelines (skill 1.1.3) `[also: DEA]`

- **Ingest**: <b>Kine</b>sis <b>Da</b>ta <b>Stre</b>ams (<b>o</b>n-<b>dem</b>and), <b>Da</b>ta <b>Fire</b>hose (<b>buf</b>fer, <b>trans</b>form, <b>Parq</b>uet <b>conve</b>rsion, <b>dyna</b>mic <b>partit</b>ioning, <b>Iceb</b>erg <b>deli</b>very), API <b>Gate</b>way → <b>Kine</b>sis/SQS, S3 <b>uplo</b>ads, <b>EventB</b>ridge, MSK <b>Serve</b>rless, <b>AppF</b>low (<b>Sa</b>aS).
- **Process**: <b>Lam</b>bda (<b>eve</b>nt <b>sou</b>rce <b>mapp</b>ings, <b>tumb</b>ling <b>wind</b>ows), **Managed Service for Apache Flink** (<b>stat</b>eful <b>strea</b>ming), **Glue** (<b>serve</b>rless <b>Spa</b>rk <b>Extr</b>act, <b>Trans</b>form, <b>Lo</b>ad [ETL], <b>strea</b>ming ETL, <b>Da</b>ta <b>Qual</b>ity, <b>craw</b>lers), **EMR Serverless**, <b>St</b>ep <b>Funct</b>ions <b>Distri</b>buted <b>M</b>ap (<b>massi</b>vely <b>para</b>llel S3 <b>proce</b>ssing).
- **Store/query**: S3 (<b>Parq</b>uet/<b>Iceb</b>erg, <b>partit</b>ioned), **Athena** (<b>serve</b>rless <b>Struc</b>tured <b>Que</b>ry <b>Lang</b>uage [SQL]; CREATE TABLE AS SELECT [CTAS]; <b>feder</b>ated <b>que</b>ry), <b>Reds</b>hift <b>Serve</b>rless, <b>OpenS</b>earch <b>Serve</b>rless, <b>Dyna</b>moDB.
- **Exam triggers:** "<b>clicks</b>tream <b>t</b>o S3 <b>a</b>s <b>Parq</b>uet, <b>quer</b>ied <b>wi</b>th SQL, <b>n</b>o <b>serv</b>ers" → **Kinesis/Firehose → S3 (Parquet) → Glue Catalog → Athena**. "<b>Proc</b>ess <b>mill</b>ions <b>o</b>f S3 <b>obje</b>cts <b>i</b>n <b>para</b>llel" → **Step Functions Distributed Map**.

### Durable multi-step workflows (skill 1.1.4) `[also: DVA]`

- **AWS Step Functions**: **Standard** (<b>exac</b>tly-<b>on</b>ce, <b>u</b>p <b>t</b>o 1 <b>ye</b>ar, <b>audit</b>able <b>hist</b>ory; <b>lo</b>ng-<b>runn</b>ing <b>ord</b>ers, <b>appro</b>vals) <b>v</b>s **Express** (<b>a</b>t-<b>lea</b>st-<b>on</b>ce, <b>u</b>p <b>t</b>o 5 <b>m</b>in, <b>hi</b>gh <b>vol</b>ume, <b>che</b>ap; <b>eve</b>nt <b>proce</b>ssing); <b>Ret</b>ry/<b>Cat</b>ch, <b>Para</b>llel, <b>M</b>ap/**Distributed Map**, **`.waitForTaskToken`** <b>callb</b>acks (<b>hum</b>an <b>appr</b>oval/<b>exte</b>rnal <b>syst</b>ems), `.sync` <b>j</b>ob <b>integr</b>ation, 200+ <b>Soft</b>ware <b>Develo</b>pment <b>K</b>it (SDK) <b>integr</b>ations, **redrive** <b>fai</b>led <b>execu</b>tions <b>fr</b>om <b>t</b>he <b>fail</b>ure <b>poi</b>nt, <b>sa</b>ga <b>compen</b>sation.
- **Lambda durable functions**: <b>wri</b>te <b>mul</b>ti-<b>st</b>ep <b>workf</b>lows **in Lambda code** <b>wi</b>th <b>autom</b>atic **checkpointing** <b>o</b>f <b>compl</b>eted <b>ste</b>ps; <b>funct</b>ions <b>c</b>an **wait/suspend** (<b>f</b>or <b>ti</b>me <b>o</b>r <b>exte</b>rnal <b>callb</b>acks) <b>with</b>out <b>pay</b>ing <b>f</b>or <b>id</b>le <b>comp</b>ute <b>a</b>nd **resume** <b>aft</b>er <b>fail</b>ures <b>fr</b>om <b>t</b>he <b>la</b>st <b>check</b>point; <b>sui</b>ts <b>devel</b>opers <b>w</b>ho <b>pre</b>fer <b>co</b>de <b>ov</b>er <b>sta</b>te <b>mach</b>ine <b>defini</b>tions.
- **Choosing**: <b>vis</b>ual/<b>audit</b>able <b>orchest</b>ration <b>acr</b>oss <b>ma</b>ny <b>serv</b>ices, <b>hum</b>an <b>appr</b>oval, <b>l</b>ow-<b>co</b>de → **Step Functions**; <b>co</b>de-<b>fir</b>st <b>work</b>flow <b>log</b>ic <b>ins</b>ide <b>Lam</b>bda → **durable functions**; <b>hi</b>gh-<b>vol</b>ume <b>sho</b>rt <b>eve</b>nt <b>flo</b>ws → **Express**.
- **Exam triggers:** "<b>ord</b>er <b>proc</b>ess <b>wi</b>th <b>paym</b>ent, <b>inven</b>tory, <b>ship</b>ping, <b>compen</b>sation <b>o</b>n <b>fail</b>ure, <b>audit</b>able <b>hist</b>ory" → **Step Functions Standard (saga)**. "<b>Work</b>flow <b>wai</b>ts <b>da</b>ys <b>f</b>or <b>mana</b>ger <b>appr</b>oval" → **task token** (<b>o</b>r <b>dura</b>ble <b>func</b>tion <b>wa</b>it). "<b>Rest</b>art <b>a</b> <b>fai</b>led 10-<b>ho</b>ur <b>work</b>flow <b>fr</b>om <b>t</b>he <b>fai</b>led <b>st</b>ep" → **redrive**.

### Cross-account and cross-Region event routing (skill 1.1.5)

- **EventBridge**: <b>rul</b>es <b>c</b>an <b>tar</b>get <b>a</b>n **event bus in another account or Region** (<b>recei</b>ving <b>b</b>us **resource policy** <b>all</b>ows <b>t</b>he <b>sou</b>rce <b>acco</b>unt/<b>o</b>rg <b>v</b>ia `aws:PrincipalOrgID`; <b>Iden</b>tity <b>a</b>nd <b>Acc</b>ess <b>Manag</b>ement [IAM] <b>ro</b>le <b>f</b>or <b>cro</b>ss-<b>Reg</b>ion/<b>cro</b>ss-<b>acco</b>unt <b>targ</b>ets); <b>cent</b>ral **event bus in a [hub](00-architecture-basics.md#hub-and-spoke) account** <b>aggreg</b>ating <b>eve</b>nts <b>fr</b>om <b>work</b>load <b>acco</b>unts; **global endpoints** (<b>act</b>ive/<b>pass</b>ive <b>Regi</b>ons <b>wi</b>th <b>autom</b>atic <b>fail</b>over <b>bas</b>ed <b>o</b>n <b>Rou</b>te 53 <b>hea</b>lth <b>che</b>cks, <b>wi</b>th <b>eve</b>nt <b>replic</b>ation) <b>f</b>or <b>Regi</b>onal <b>resil</b>ience; <b>arch</b>ives/<b>rep</b>lay.
- **SNS → SQS cross-account** (<b>top</b>ic <b>pol</b>icy + <b>que</b>ue <b>pol</b>icy), **SQS cross-account** <b>acc</b>ess <b>poli</b>cies, **Kinesis/Firehose** <b>cro</b>ss-<b>acco</b>unt <b>produ</b>cers, **CloudWatch Logs** <b>cro</b>ss-<b>acco</b>unt <b>destin</b>ations, **S3 events → EventBridge** <b>forwa</b>rding.
- **Exam triggers:** "<b>se</b>nd <b>secu</b>rity <b>eve</b>nts <b>fr</b>om 100 <b>acco</b>unts <b>t</b>o <b>a</b> <b>cent</b>ral <b>acco</b>unt" → **EventBridge cross-account bus with org-wide policy**. "<b>Eve</b>nt <b>inges</b>tion <b>mu</b>st <b>surv</b>ive <b>a</b> <b>Regi</b>onal <b>out</b>age" → **EventBridge global endpoints**.

### Container orchestration for microservices (skill 1.1.6) `[also: SAA, DOP]`

| | **Amazon ECS** | **Amazon EKS** |
|---|---|---|
| <b>Mod</b>el | AWS-<b>nat</b>ive <b>orches</b>trator, <b>simp</b>ler | <b>Mana</b>ged <b>Kuber</b>netes <b>cont</b>rol <b>pla</b>ne, <b>port</b>able, <b>ecosy</b>stem |
| <b>Comp</b>ute | **Fargate**, <b>Elas</b>tic <b>Comp</b>ute <b>Clo</b>ud (EC2) <b>capa</b>city <b>provi</b>ders, ECS <b>Mana</b>ged <b>Insta</b>nces, ECS <b>Anyw</b>here | <b>Mana</b>ged <b>no</b>de <b>gro</b>ups, <b>Karpe</b>nter, **EKS Auto Mode**, <b>Farg</b>ate <b>prof</b>iles, EKS <b>Anyw</b>here, <b>Hyb</b>rid <b>Nod</b>es |
| <b>Iden</b>tity | <b>Ta</b>sk <b>rol</b>es | **EKS Pod Identity**/IAM <b>Rol</b>es <b>f</b>or <b>Serv</b>ice <b>Acco</b>unts (IRSA) |
| <b>Netwo</b>rking | `awsvpc` <b>Elas</b>tic <b>Netw</b>ork <b>Inter</b>face (ENI) <b>p</b>er <b>ta</b>sk, <b>Serv</b>ice <b>Conn</b>ect | VPC CNI (<b>p</b>od IP <b>addre</b>sses [IPs] <b>fr</b>om VPC; <b>pre</b>fix <b>deleg</b>ation), <b>Lo</b>ad <b>Bala</b>ncer <b>Contr</b>oller |
| <b>Cho</b>ose <b>wh</b>en | <b>Simpl</b>icity, AWS-<b>on</b>ly, <b>smal</b>ler <b>tea</b>ms | <b>Kuber</b>netes <b>ski</b>lls/<b>tool</b>ing, <b>mul</b>ti-<b>clo</b>ud/<b>hyb</b>rid <b>portab</b>ility, <b>comp</b>lex <b>sched</b>uling |

- **Fargate**: <b>serve</b>rless <b>conta</b>iners (<b>n</b>o <b>nod</b>es), <b>p</b>er-<b>ta</b>sk <b>bill</b>ing, <b>Farg</b>ate [<b>Sp</b>ot](00-architecture-basics.md#pricing-levers) <b>f</b>or <b>interru</b>ptible <b>tas</b>ks; <b>lim</b>its <b>o</b>n <b>Grap</b>hics <b>Proce</b>ssing <b>Uni</b>ts (GPUs)/<b>daemo</b>nsets (<b>u</b>se EC2 <b>f</b>or <b>tho</b>se).
- **Exam triggers:** "<b>exis</b>ting <b>Kuber</b>netes <b>manif</b>ests <b>a</b>nd <b>He</b>lm <b>cha</b>rts" → **EKS**. "<b>Lea</b>st <b>o</b>ps <b>f</b>or <b>conta</b>iners, <b>n</b>o K8s <b>exper</b>tise" → **ECS on Fargate**.

### Service mesh and service-to-service communication (skill 1.1.7)

- **Amazon VPC Lattice**: <b>applic</b>ation <b>netwo</b>rking <b>acr</b>oss **Virtual Private Clouds (VPCs) and accounts** <b>with</b>out <b>peer</b>ing/TGW: **service networks** (<b>sha</b>red <b>v</b>ia RAM), **services** (<b>targ</b>ets: <b>insta</b>nces, IPs, <b>Lam</b>bda, ALB, EKS <b>po</b>ds, ECS <b>tas</b>ks), **listeners/rules** (<b>pa</b>th/<b>hea</b>der <b>rout</b>ing, <b>weig</b>hted <b>targ</b>ets), **auth policies** (IAM SigV4-<b>bas</b>ed, <b>ze</b>ro-<b>tru</b>st <b>p</b>er <b>requ</b>est), **resource gateways/configurations** <b>f</b>or <b>Transm</b>ission <b>Cont</b>rol <b>Prot</b>ocol (TCP) <b>resou</b>rces (<b>datab</b>ases), <b>acc</b>ess <b>lo</b>gs <b>a</b>nd <b>metr</b>ics. <b>Wor</b>ks <b>wi</b>th <b>overla</b>pping <b>Class</b>less <b>Int</b>er-<b>Dom</b>ain <b>Rout</b>ing <b>ran</b>ges (CIDRs).
- **Amazon ECS Service Connect**: ECS-<b>nat</b>ive <b>serv</b>ice <b>disco</b>very + <b>pro</b>xy (<b>Env</b>oy) <b>f</b>or <b>serv</b>ice-<b>t</b>o-<b>serv</b>ice <b>cal</b>ls <b>wit</b>hin <b>names</b>paces (<b>Clo</b>ud <b>M</b>ap), <b>retr</b>ies/<b>time</b>outs, <b>traf</b>fic <b>metr</b>ics <b>i</b>n <b>Cloud</b>Watch, <b>Trans</b>port <b>Lay</b>er <b>Secu</b>rity (TLS) <b>wi</b>th <b>Priv</b>ate <b>Certif</b>icate <b>Autho</b>rity (CA).
- **Others**: <b>Ist</b>io/<b>Link</b>erd <b>o</b>n EKS <b>f</b>or <b>adva</b>nced <b>me</b>sh, **App Mesh** (<b>bei</b>ng <b>reti</b>red; <b>migr</b>ate <b>t</b>o <b>Serv</b>ice <b>Conn</b>ect <b>o</b>r <b>Latt</b>ice), <b>Clo</b>ud <b>M</b>ap <b>serv</b>ice <b>disco</b>very.
- **Exam triggers:** "<b>microse</b>rvices <b>i</b>n <b>ma</b>ny <b>acco</b>unts/VPCs <b>ne</b>ed <b>sec</b>ure <b>Hyper</b>text <b>Tran</b>sfer <b>Prot</b>ocol (HTTP) <b>connec</b>tivity <b>wi</b>th IAM <b>au</b>th, <b>n</b>o <b>netw</b>ork <b>plum</b>bing" → **VPC Lattice**. "ECS <b>serv</b>ices <b>ne</b>ed <b>disco</b>very, <b>retr</b>ies <b>a</b>nd <b>metr</b>ics <b>wi</b>th <b>mini</b>mal <b>con</b>fig" → **Service Connect**.

### Container image management (skill 1.1.8) `[also: SCS]`

- **Amazon ECR**: **basic scanning** (<b>o</b>n <b>pu</b>sh) <b>o</b>r **enhanced scanning** (<b>Ama</b>zon <b>Inspe</b>ctor, <b>conti</b>nuous, <b>Opera</b>ting <b>Sys</b>tem [OS] + <b>lang</b>uage <b>pack</b>ages), **lifecycle policies** (<b>exp</b>ire <b>unta</b>gged/<b>o</b>ld <b>ima</b>ges <b>b</b>y <b>cou</b>nt/<b>a</b>ge), **tag immutability**, **replication** (<b>cro</b>ss-<b>Reg</b>ion/<b>acco</b>unt), **pull-through cache** (<b>pub</b>lic <b>regis</b>tries), <b>repos</b>itory <b>poli</b>cies (<b>cro</b>ss-<b>acco</b>unt <b>pu</b>ll), <b>K</b>ey <b>Manag</b>ement <b>Serv</b>ice (KMS) <b>encry</b>ption, <b>ima</b>ge <b>sign</b>ing (AWS <b>Sig</b>ner/<b>Nota</b>tion) <b>wi</b>th <b>admis</b>sion <b>verifi</b>cation, **registry policies**.
- **Exam triggers:** "<b>contin</b>uously <b>det</b>ect <b>n</b>ew <b>Com</b>mon <b>Vulnerab</b>ilities <b>a</b>nd <b>Expos</b>ures <b>entr</b>ies (CVEs) <b>i</b>n <b>alre</b>ady-<b>pus</b>hed <b>ima</b>ges" → **enhanced scanning**. "<b>Cont</b>rol <b>ima</b>ge <b>stor</b>age <b>gro</b>wth" → **lifecycle policies**.

### Auto scaling for serverless and containers (skill 1.1.9) `[also: DVA, SOA]`

- **Lambda**: <b>concur</b>rency <b>sca</b>les <b>automat</b>ically (1,000 <b>p</b>er 10 <b>s</b> <b>p</b>er <b>func</b>tion); **reserved concurrency** (<b>c</b>ap/<b>guara</b>ntee), **provisioned concurrency** (<b>n</b>o <b>co</b>ld <b>sta</b>rts; <b>sca</b>le <b>i</b>t <b>wi</b>th **Application Auto Scaling** <b>tar</b>get <b>trac</b>king <b>o</b>r <b>sched</b>ules), SQS ESM <b>maxi</b>mum <b>concur</b>rency.
- **ECS**: **service auto scaling** (<b>Applic</b>ation <b>Au</b>to <b>Scal</b>ing <b>tar</b>get <b>trac</b>king <b>o</b>n CPU/<b>mem</b>ory/ALB <b>requ</b>ests <b>p</b>er <b>tar</b>get, <b>st</b>ep, <b>sched</b>uled), **capacity providers + cluster auto scaling** (<b>sca</b>le EC2 <b>Au</b>to <b>Scal</b>ing <b>gro</b>ups [ASGs] <b>t</b>o <b>f</b>it <b>tas</b>ks), <b>Farg</b>ate <b>nee</b>ds <b>n</b>o <b>no</b>de <b>scal</b>ing.
- **EKS**: **Horizontal Pod Autoscaler** (<b>po</b>ds <b>b</b>y CPU/<b>mem</b>ory/<b>cus</b>tom <b>metr</b>ics), **Vertical Pod Autoscaler**, **Cluster Autoscaler** (<b>sca</b>le <b>no</b>de <b>gro</b>ups <b>wh</b>en <b>po</b>ds <b>pend</b>ing) <b>o</b>r **Karpenter** (<b>fa</b>st, <b>rig</b>ht-<b>siz</b>ed <b>no</b>de <b>provis</b>ioning, <b>consoli</b>dation, <b>Sp</b>ot), **Kubernetes Event-Driven Autoscaling [KEDA]** (<b>eve</b>nt-<b>dri</b>ven <b>scal</b>ing <b>o</b>n <b>que</b>ue <b>dep</b>th), EKS <b>Au</b>to <b>Mo</b>de (<b>mana</b>ged).
- **Application Auto Scaling**: <b>scal</b>ing <b>f</b>or <b>Dyna</b>moDB, <b>Aur</b>ora <b>repl</b>icas, ECS, <b>Lam</b>bda <b>provis</b>ioned <b>concur</b>rency, <b>SageM</b>aker <b>endpo</b>ints, <b>Sp</b>ot <b>Fle</b>et, EMR, MSK <b>stor</b>age, <b>Compr</b>ehend, <b>Elasti</b>Cache.
- **Exam triggers:** "EKS <b>nod</b>es <b>provi</b>sion <b>slo</b>wly/<b>ineffic</b>iently <b>f</b>or <b>var</b>ied <b>p</b>od <b>siz</b>es" → **Karpenter**. "<b>Sca</b>le <b>consu</b>mers <b>o</b>n SQS <b>back</b>log <b>i</b>n <b>Kuber</b>netes" → **KEDA**. "<b>P</b>re-<b>wa</b>rm <b>Lam</b>bda <b>f</b>or <b>dai</b>ly <b>pe</b>ak" → **scheduled provisioned concurrency**.

### Ingress patterns (skill 1.1.10) `[also: SAA]`

| <b>Ingr</b>ess | <b>U</b>se |
|---|---|
| **ALB** | HTTP/<b>Hyper</b>text <b>Tran</b>sfer <b>Prot</b>ocol <b>Sec</b>ure (HTTPS)/<b>gR</b>PC, <b>pa</b>th/<b>ho</b>st/<b>hea</b>der <b>rout</b>ing, <b>Lam</b>bda/IP/<b>conta</b>iner <b>targ</b>ets, <b>Ope</b>nID <b>Conn</b>ect (OIDC)/<b>Cogn</b>ito <b>au</b>th, WAF |
| **NLB** | TCP/<b>Us</b>er <b>Data</b>gram <b>Prot</b>ocol (UDP)/TLS, <b>sta</b>tic/<b>Elas</b>tic IPs, <b>mill</b>ions <b>r</b>ps, <b>cli</b>ent IP <b>preser</b>vation, <b>Privat</b>eLink <b>prov</b>ider |
| **AWS Load Balancer Controller** (EKS) | <b>Kuber</b>netes `Ingress` → ALB, `Service type LoadBalancer` → NLB; **IP mode** <b>targ</b>ets <b>po</b>ds <b>dire</b>ctly; **IngressGroups** <b>sha</b>re <b>o</b>ne ALB <b>acr</b>oss <b>ma</b>ny <b>ingre</b>sses (<b>co</b>st) |
| **API Gateway** | <b>Represen</b>tational <b>Sta</b>te <b>Tran</b>sfer [REST] (<b>usa</b>ge <b>pla</b>ns, <b>cach</b>ing, <b>transfor</b>mations, WAF, <b>priv</b>ate <b>Applic</b>ation <b>Progra</b>mming <b>Inter</b>faces [APIs]), HTTP API (<b>che</b>ap JWT <b>au</b>th), <b>WebSo</b>cket; <b>throt</b>tling; <b>Lam</b>bda/HTTP/AWS <b>integr</b>ations; **VPC Link** <b>t</b>o <b>priv</b>ate ALB/NLB |
| **CloudFront** | <b>Glo</b>bal <b>ed</b>ge <b>ingr</b>ess, <b>cach</b>ing, WAF/<b>Shi</b>eld, VPC <b>orig</b>ins |
| **Global Accelerator** | <b>Sta</b>tic [<b>anyc</b>ast](00-architecture-basics.md#anycast) IPs, TCP/UDP, <b>mul</b>ti-<b>Reg</b>ion <b>fail</b>over |
| **VPC Lattice** | <b>Ea</b>st-<b>we</b>st <b>serv</b>ice <b>ingr</b>ess <b>acr</b>oss VPCs |

- **Resource optimization**: <b>consol</b>idate <b>ma</b>ny <b>serv</b>ices <b>beh</b>ind <b>o</b>ne ALB (<b>rul</b>es) <b>o</b>r <b>Ingres</b>sGroup; HTTP API <b>inst</b>ead <b>o</b>f REST <b>wh</b>en <b>feat</b>ures <b>unnece</b>ssary; NLB <b>f</b>or <b>r</b>aw <b>throu</b>ghput; API <b>Gate</b>way <b>cach</b>ing; <b>Lam</b>bda <b>func</b>tion URLs <b>f</b>or <b>sim</b>ple <b>sin</b>gle-<b>func</b>tion <b>endpo</b>ints.
- **Exam triggers:** "<b>p</b>er-<b>cust</b>omer API <b>ke</b>ys, [<b>quo</b>tas](00-architecture-basics.md#service-quotas-and-capacity-planning) <b>a</b>nd <b>requ</b>est <b>valid</b>ation" → **API Gateway REST**. "100 <b>Kuber</b>netes <b>serv</b>ices, <b>mini</b>mize <b>lo</b>ad <b>balan</b>cers" → **ALB IngressGroup**. "<b>Sta</b>tic IPs <b>whitel</b>isted <b>b</b>y <b>part</b>ners <b>i</b>n <b>fro</b>nt <b>o</b>f ALB" → **Global Accelerator** (<b>o</b>r NLB → ALB <b>tar</b>get).

### Edge architectures for latency (skill 1.1.11) `[also: SAA]`

| | **CloudFront Functions** | **Lambda@Edge** |
|---|---|---|
| <b>Ru</b>ns <b>a</b>t | 600+ <b>ed</b>ge <b>locat</b>ions | <b>Regi</b>onal <b>ed</b>ge <b>cac</b>hes |
| <b>Eve</b>nts | <b>Vie</b>wer <b>requ</b>est/<b>resp</b>onse | <b>Vie</b>wer + **origin** <b>requ</b>est/<b>resp</b>onse |
| <b>Runt</b>ime | <b>JavaS</b>cript, <b>s</b>ub-<b>m</b>s, ≤ 10 KB <b>co</b>de, <b>n</b>o <b>netw</b>ork/<b>fi</b>le <b>acc</b>ess | <b>No</b>de.js/<b>Pyt</b>hon, <b>u</b>p <b>t</b>o 5 <b>s</b> (<b>vie</b>wer) / 30 <b>s</b> (<b>ori</b>gin), <b>netw</b>ork <b>acc</b>ess, <b>mo</b>re <b>mem</b>ory |
| <b>U</b>se | <b>Hea</b>der <b>manipu</b>lation, <b>Unif</b>orm <b>Reso</b>urce <b>Loca</b>tor (URL) <b>rewr</b>ites/<b>redir</b>ects, <b>cac</b>he <b>k</b>ey <b>normali</b>zation, <b>sim</b>ple <b>tok</b>en <b>valid</b>ation (<b>wi</b>th **KeyValueStore** <b>look</b>ups) | <b>Au</b>th <b>wi</b>th <b>exte</b>rnal <b>cal</b>ls, <b>dyna</b>mic <b>ori</b>gin <b>selec</b>tion, <b>cont</b>ent <b>gener</b>ation, <b>ima</b>ge <b>transfo</b>rmation, <b>A</b>/<b>B</b> <b>wi</b>th <b>comp</b>lex <b>log</b>ic |
| <b>Co</b>st | <b>Chea</b>pest | <b>Hig</b>her |

- <b>Al</b>so: <b>Cloud</b>Front <b>cach</b>ing <b>poli</b>cies, <b>Ori</b>gin <b>Shi</b>eld, **Local Zones/Wavelength** <b>f</b>or <b>comp</b>ute <b>ne</b>ar <b>use</b>rs, <b>Glo</b>bal <b>Accele</b>rator, <b>mul</b>ti-<b>Reg</b>ion <b>act</b>ive-<b>act</b>ive <b>wi</b>th <b>late</b>ncy <b>rout</b>ing.
- **Exam triggers:** "<b>rewr</b>ite URLs <b>a</b>nd <b>a</b>dd <b>secu</b>rity <b>head</b>ers <b>a</b>t <b>low</b>est <b>late</b>ncy/<b>co</b>st" → **CloudFront Functions**. "<b>Cho</b>ose <b>ori</b>gin <b>bas</b>ed <b>o</b>n <b>a</b> <b>ca</b>ll <b>t</b>o <b>a</b> <b>us</b>er <b>serv</b>ice" → **Lambda@Edge (origin request)**.

### Real-time WebSocket and pub/sub (skill 1.1.12) `[also: DVA]`

- **API Gateway WebSocket APIs**: <b>persi</b>stent <b>connec</b>tions; <b>rou</b>tes (`$connect` <b>f</b>or <b>au</b>th/<b>regist</b>ration, `$disconnect`, <b>cus</b>tom <b>b</b>y `routeSelectionExpression`, `$default`); <b>sto</b>re **connection IDs** <b>i</b>n <b>Dyna</b>moDB; <b>back</b>end <b>pus</b>hes <b>v</b>ia <b>t</b>he **`@connections` management API** (`PostToConnection`); <b>f</b>an-<b>o</b>ut <b>b</b>y <b>itera</b>ting <b>connec</b>tions (<b>o</b>r <b>thro</b>ugh SNS/<b>EventB</b>ridge → <b>Lam</b>bda); <b>id</b>le <b>time</b>out 10 <b>m</b>in, <b>m</b>ax <b>conne</b>ction 2 <b>h</b> (<b>clie</b>nts <b>recon</b>nect).
- **AWS AppSync** <b>Grap</b>hQL <b>subscri</b>ptions / **AppSync Events** (<b>mana</b>ged <b>serve</b>rless <b>WebSo</b>cket <b>p</b>ub/<b>s</b>ub <b>chan</b>nels) <b>a</b>nd **AWS IoT Core** (<b>Mess</b>age <b>Queu</b>ing <b>Telem</b>etry <b>Trans</b>port [MQTT] <b>ov</b>er <b>WebSo</b>ckets <b>f</b>or <b>mass</b>ive <b>f</b>an-<b>o</b>ut) <b>a</b>re <b>altern</b>atives.
- **Exam triggers:** "<b>ch</b>at <b>a</b>pp <b>push</b>ing <b>mess</b>ages <b>t</b>o <b>conne</b>cted <b>brow</b>sers" → **API Gateway WebSocket + DynamoDB connections + Lambda**. "<b>Li</b>ve <b>dashb</b>oard <b>upda</b>tes <b>t</b>o <b>mill</b>ions <b>o</b>f <b>clie</b>nts" → <b>AppS</b>ync/<b>I</b>oT <b>Co</b>re <b>p</b>ub/<b>s</b>ub.

### Multi-tenant architectures and isolation (skill 1.1.13)

| <b>Mod</b>el | <b>Impleme</b>ntation | <b>Tra</b>de-<b>o</b>ff |
|---|---|---|
| **Silo** (<b>p</b>er <b>ten</b>ant) | <b>Acco</b>unt <b>p</b>er <b>ten</b>ant, VPC <b>p</b>er <b>ten</b>ant, <b>data</b>base/<b>tab</b>le <b>p</b>er <b>ten</b>ant, <b>dedic</b>ated <b>sta</b>cks | <b>Stron</b>gest <b>isola</b>tion, <b>sim</b>ple <b>p</b>er-<b>ten</b>ant <b>co</b>st/<b>compl</b>iance; <b>high</b>est <b>co</b>st <b>a</b>nd <b>o</b>ps |
| **Pool** (<b>sha</b>red) | <b>Sha</b>red <b>tab</b>les <b>wi</b>th **tenant ID partition keys**, <b>sha</b>red <b>comp</b>ute | <b>Chea</b>pest, <b>effic</b>ient; <b>nee</b>ds <b>str</b>ong <b>logi</b>cal <b>isola</b>tion, <b>noi</b>sy-<b>neig</b>hbor <b>cont</b>rols |
| **Bridge/hybrid** | <b>Po</b>ol <b>mo</b>st <b>tie</b>rs, <b>si</b>lo <b>prem</b>ium <b>tena</b>nts/<b>da</b>ta | <b>Bala</b>nced |

- **Isolation mechanisms**: **Cognito** <b>cus</b>tom <b>attri</b>bute/<b>cla</b>im `tenant_id` (<b>p</b>re-<b>tok</b>en <b>gener</b>ation <b>trig</b>ger) <b>propa</b>gated <b>i</b>n JSON <b>W</b>eb <b>Tok</b>ens (JWTs); **[Attribute-Based Access Control [ABAC]](00-architecture-basics.md#least-privilege-abac-and-rbac) IAM policies** <b>wi</b>th <b>sess</b>ion <b>ta</b>gs `tenant` <b>a</b>nd <b>condi</b>tions <b>li</b>ke `dynamodb:LeadingKeys` = `${aws:PrincipalTag/tenant}` <b>o</b>r S3 <b>pref</b>ixes; **token vending machine** (<b>ass</b>ume <b>ro</b>le <b>wi</b>th <b>ten</b>ant-<b>sco</b>ped <b>sess</b>ion <b>pol</b>icy); **row-level security** (<b>Postg</b>reSQL RLS <b>poli</b>cies <b>o</b>n `tenant_id`, <b>Reds</b>hift RLS, <b>La</b>ke <b>Forma</b>tion <b>r</b>ow <b>filt</b>ers); **tenant-specific KMS keys** (<b>p</b>er-<b>ten</b>ant CMKs; <b>encry</b>ption <b>cont</b>ext <b>wi</b>th <b>ten</b>ant ID); <b>p</b>er-<b>ten</b>ant <b>throt</b>tling (API <b>Gate</b>way <b>usa</b>ge <b>pla</b>ns), <b>quo</b>tas <b>a</b>nd <b>mete</b>ring (<b>co</b>st <b>p</b>er <b>ten</b>ant <b>v</b>ia <b>ta</b>gs/<b>metr</b>ics); <b>ten</b>ant-<b>awa</b>re <b>rout</b>ing; <b>sepa</b>rate <b>cel</b>ls.
- **Exam triggers:** "<b>Sa</b>aS <b>wi</b>th <b>str</b>ict <b>isola</b>tion <b>f</b>or <b>regul</b>ated <b>tena</b>nts <b>a</b>nd <b>co</b>st <b>effic</b>iency <b>f</b>or <b>oth</b>ers" → **bridge model** (<b>si</b>lo <b>prem</b>ium, <b>po</b>ol <b>oth</b>ers). "<b>Ens</b>ure <b>tena</b>nts <b>c</b>an <b>on</b>ly <b>re</b>ad <b>the</b>ir <b>o</b>wn <b>Dyna</b>moDB <b>ite</b>ms" → **ABAC with LeadingKeys + tenant claims**. "<b>Ea</b>ch <b>tena</b>nt's <b>da</b>ta <b>encry</b>pted <b>wi</b>th <b>i</b>ts <b>o</b>wn <b>k</b>ey" → **per-tenant KMS keys**.

---

## Task 1.2: AI and ML integration

### Generative AI integration and multi-account patterns (skill 1.2.1) `[also: AIP]`

- **Amazon Bedrock** <b>integr</b>ation: `Converse`/`ConverseStream` (<b>unif</b>ied, <b>to</b>ol <b>u</b>se), `InvokeModel`, **inference profiles** (<b>cro</b>ss-<b>Reg</b>ion, <b>a</b>nd **application inference profiles** <b>f</b>or <b>co</b>st/<b>usa</b>ge <b>tagg</b>ing <b>p</b>er <b>te</b>am/<b>a</b>pp), **[Provisioned Throughput](00-architecture-basics.md#foundation-models-and-inference)**, **batch inference**, **prompt caching**, **Intelligent Prompt Routing**, **[Guardrails](00-architecture-basics.md#guardrails)**, **Prompt Management**, **Flows**, **Knowledge Bases**, <b>Age</b>nts, <b>mod</b>el <b>evalu</b>ation; <b>Privat</b>eLink <b>endpo</b>ints; <b>invoc</b>ation <b>logg</b>ing.
- **Multi-account deployment patterns**:
  - **Centralized AI platform account**: <b>a</b> <b>sha</b>red "<b>Gen</b>AI <b>gate</b>way" (API <b>Gate</b>way + <b>Lam</b>bda <b>o</b>r <b>a</b> <b>pro</b>xy <b>o</b>n ECS) <b>i</b>n <b>a</b> <b>plat</b>form <b>acco</b>unt <b>th</b>at <b>cal</b>ls <b>Bedr</b>ock; <b>work</b>load <b>acco</b>unts <b>ca</b>ll <b>t</b>he <b>gate</b>way (<b>Privat</b>eLink/VPC <b>Latt</b>ice), <b>giv</b>ing <b>cent</b>ral <b>guard</b>rails, <b>logg</b>ing, <b>quo</b>tas, <b>co</b>st <b>attrib</b>ution, <b>mod</b>el <b>all</b>ow-<b>lis</b>ts.
  - **Decentralized**: <b>ea</b>ch <b>work</b>load <b>acco</b>unt <b>cal</b>ls <b>Bedr</b>ock <b>dire</b>ctly <b>wi</b>th <b>o</b>rg-<b>lev</b>el <b>gover</b>nance: **Service Control Policies (SCPs)** <b>allo</b>wing <b>on</b>ly <b>appr</b>oved <b>mod</b>el <b>Ama</b>zon <b>Reso</b>urce <b>Nam</b>es (ARNs)/<b>Regi</b>ons, <b>requ</b>ired **guardrail** <b>condi</b>tion <b>ke</b>ys, **application inference profiles** <b>p</b>er <b>te</b>am, <b>centra</b>lized **invocation logs** (<b>t</b>o <b>a</b> <b>l</b>og <b>arch</b>ive), <b>Bedr</b>ock <b>quo</b>tas <b>p</b>er <b>acco</b>unt.
  - **Cross-account access**: <b>rol</b>es <b>i</b>n <b>t</b>he AI <b>acco</b>unt <b>assu</b>med <b>b</b>y <b>workl</b>oads; RAM-<b>sha</b>red <b>resou</b>rces <b>whe</b>re <b>suppo</b>rted; <b>Organiz</b>ations-<b>wi</b>de **AI services opt-out** <b>pol</b>icy <b>f</b>or <b>oth</b>er AI <b>serv</b>ices.
- **Exam triggers:** "50 <b>tea</b>ms <b>u</b>se <b>Bedr</b>ock; <b>enfo</b>rce <b>appr</b>oved <b>mod</b>els, <b>guard</b>rails <b>a</b>nd <b>p</b>er-<b>te</b>am [<b>charg</b>eback](00-architecture-basics.md#unit-economics-showback-and-chargeback) <b>wi</b>th <b>lea</b>st <b>o</b>ps" → **Service Control Policy (SCP)/IAM model allow-list + guardrail enforcement + application inference profiles** (<b>o</b>r <b>cent</b>ral <b>gate</b>way <b>acco</b>unt). "<b>Avo</b>id <b>throt</b>tling <b>a</b>t <b>pe</b>ak" → **cross-Region inference profiles / Provisioned Throughput**.

### AI agent architectures with tools (skill 1.2.2) `[also: AIP]`

- **Amazon Bedrock AgentCore** (<b>frame</b>work-<b>agno</b>stic <b>age</b>nt <b>plat</b>form): **Runtime** (<b>serve</b>rless <b>sess</b>ion-<b>isol</b>ated <b>host</b>ing, <b>lo</b>ng-<b>runn</b>ing), **Gateway** (APIs/<b>Lam</b>bda/<b>Open</b>API/<b>Smi</b>thy → <b>Mod</b>el <b>Cont</b>ext <b>Prot</b>ocol [MCP] <b>too</b>ls, <b>sema</b>ntic <b>to</b>ol <b>sea</b>rch), **Identity** (<b>inbo</b>und <b>au</b>th, <b>outb</b>ound <b>OAu</b>th/API-<b>k</b>ey <b>vau</b>lt <b>f</b>or <b>too</b>ls <b>o</b>n <b>beh</b>alf <b>o</b>f <b>use</b>rs), **Memory** (<b>sho</b>rt/<b>lo</b>ng-<b>te</b>rm), **Code Interpreter**, **Browser**, **Observability** ([<b>OpenTel</b>emetry](00-architecture-basics.md#observability) → <b>Cloud</b>Watch), **Policy** <b>cont</b>rols <b>o</b>n <b>to</b>ol <b>u</b>se; <b>supp</b>orts **MCP** <b>a</b>nd **Agent-to-Agent protocol (A2A)** <b>proto</b>cols.
- **Amazon Bedrock Agents** (<b>mana</b>ged <b>age</b>nt <b>defin</b>ition): <b>act</b>ion <b>gro</b>ups (<b>Lam</b>bda/<b>ret</b>urn <b>o</b>f <b>cont</b>rol), **Knowledge Bases**, <b>mem</b>ory, <b>guard</b>rails, <b>us</b>er <b>confir</b>mation, **multi-agent collaboration**, <b>vers</b>ions/<b>alia</b>ses.
- **Architecture elements**: <b>too</b>ls <b>a</b>s <b>Lam</b>bda/APIs <b>i</b>n VPCs (<b>v</b>ia <b>Gate</b>way/<b>Privat</b>eLink), <b>knowl</b>edge <b>v</b>ia <b>Knowl</b>edge <b>Bas</b>es, <b>sta</b>te <b>v</b>ia <b>Agent</b>Core <b>Mem</b>ory/<b>Dyna</b>moDB, <b>orchest</b>ration <b>o</b>f <b>lo</b>ng <b>tas</b>ks <b>v</b>ia <b>St</b>ep <b>Funct</b>ions, <b>hum</b>an <b>appro</b>vals (<b>ta</b>sk <b>tok</b>ens/<b>ret</b>urn <b>o</b>f <b>cont</b>rol), <b>guard</b>rails, <b>p</b>er-<b>to</b>ol <b>lea</b>st-<b>privi</b>lege <b>rol</b>es, <b>observa</b>bility.
- **Exam triggers:** "<b>dep</b>loy <b>a</b> <b>LangG</b>raph <b>age</b>nt <b>th</b>at <b>cal</b>ls <b>inte</b>rnal APIs <b>a</b>nd <b>Sa</b>aS <b>o</b>n <b>beh</b>alf <b>o</b>f <b>use</b>rs <b>wi</b>th <b>Op</b>en <b>Authori</b>zation (<b>OAu</b>th)" → **AgentCore Runtime + Gateway + Identity**. "<b>Age</b>nt <b>mu</b>st <b>ans</b>wer <b>fr</b>om <b>comp</b>any <b>do</b>cs <b>a</b>nd <b>upd</b>ate <b>tick</b>ets" → **Knowledge Base + action group/Gateway tool**.

### ML inference architectures (skill 1.2.3) `[also: MLA]`

| <b>Patt</b>ern | <b>SageM</b>aker AI <b>opt</b>ion |
|---|---|
| <b>L</b>ow-<b>late</b>ncy <b>ste</b>ady <b>traf</b>fic | **Real-time endpoint** (<b>au</b>to <b>scal</b>ing, <b>mul</b>ti-AZ ≥ 2 <b>insta</b>nces) |
| <b>Interm</b>ittent <b>traf</b>fic | **Serverless inference** (<b>Cent</b>ral <b>Proce</b>ssing <b>Un</b>it [CPU], <b>co</b>ld <b>sta</b>rts) |
| <b>Lar</b>ge <b>payl</b>oads/<b>lo</b>ng <b>jo</b>bs, <b>sca</b>le <b>t</b>o <b>ze</b>ro | **Asynchronous inference** (S3 <b>i</b>n/<b>o</b>ut, SNS) |
| <b>Offl</b>ine <b>scor</b>ing | **Batch transform** |
| <b>Ma</b>ny <b>mod</b>els, <b>spor</b>adic | **Multi-model endpoints**; **inference components** <b>f</b>or FMs <b>wi</b>th <b>p</b>er-<b>mod</b>el <b>scal</b>ing (<b>t</b>o <b>ze</b>ro) |
| <b>P</b>re/<b>po</b>st-<b>proce</b>ssing | **Inference pipelines** |
| <b>Sa</b>fe <b>roll</b>out | **Deployment guardrails** ([<b>bl</b>ue/<b>gre</b>en](00-architecture-basics.md#deployment-strategies) <b>can</b>ary/<b>lin</b>ear, <b>roll</b>ing), **shadow tests**, <b>produ</b>ction <b>vari</b>ants (<b>A</b>/<b>B</b>) |

- <b>Netwo</b>rking: VPC <b>con</b>fig, **network isolation**, <b>priv</b>ate `sagemaker.runtime` <b>endpo</b>ints; <b>fro</b>nt <b>wi</b>th API <b>Gate</b>way/<b>Lam</b>bda <b>f</b>or <b>au</b>th <b>a</b>nd <b>throt</b>tling; <b>Mod</b>el <b>Moni</b>tor <b>f</b>or [<b>dri</b>ft](00-architecture-basics.md#model-monitoring); <b>Infer</b>entia/<b>Grav</b>iton <b>f</b>or <b>co</b>st.
- **Exam triggers:** "<b>thous</b>ands <b>o</b>f <b>p</b>er-<b>cust</b>omer <b>mod</b>els" → **Multi-Model Endpoint (MME)**. "<b>Vid</b>eo <b>anal</b>ysis <b>requ</b>ests <b>ta</b>ke 10 <b>minu</b>tes" → **async inference**.

### RAG architectures (skill 1.2.4) `[also: AIP, MLA]`

- **Ingestion**: <b>sour</b>ces (S3, <b>Confl</b>uence, <b>Share</b>Point, <b>Sales</b>force, <b>w</b>eb <b>craw</b>ler, <b>cus</b>tom), **parsing** (<b>defa</b>ult, FM-<b>bas</b>ed, <b>Bedr</b>ock <b>Da</b>ta <b>Autom</b>ation <b>f</b>or <b>comp</b>lex <b>do</b>cs), **chunking** (<b>fix</b>ed + <b>over</b>lap, <b>hierar</b>chical, <b>sema</b>ntic, <b>cus</b>tom <b>Lam</b>bda), **embeddings** (<b>Tit</b>an v2, <b>Coh</b>ere, <b>multi</b>modal), **vector store** (<b>OpenS</b>earch <b>Serve</b>rless/<b>mana</b>ged, <b>Aur</b>ora <b>Postg</b>reSQL <b>pgve</b>ctor, **S3 Vectors**, <b>Nept</b>une <b>Analy</b>tics <b>f</b>or <b>Grap</b>hRAG, <b>Mong</b>oDB <b>Atl</b>as, <b>Pine</b>cone), **metadata** <b>f</b>or <b>filte</b>ring, <b>sy</b>nc <b>v</b>ia <b>inges</b>tion <b>jo</b>bs (<b>sched</b>uled/<b>eve</b>nt-<b>dri</b>ven), **structured data** <b>sour</b>ces (<b>Reds</b>hift <b>te</b>xt-<b>t</b>o-SQL).
- **Retrieval**: <b>vec</b>tor <b>o</b>r **hybrid** <b>sea</b>rch, **metadata filters** (<b>ten</b>ant/<b>Acc</b>ess <b>Cont</b>rol <b>Li</b>st [ACL]), **reranking**, **query decomposition**, <b>t</b>op-<b>k</b> <b>tun</b>ing, <b>citat</b>ions; `Retrieve` <b>v</b>s `RetrieveAndGenerate`; <b>guard</b>rails <b>wi</b>th **contextual grounding checks**.
- **Design considerations**: <b>da</b>ta <b>fresh</b>ness, <b>acc</b>ess <b>cont</b>rol <b>p</b>er <b>us</b>er (<b>filt</b>ers, <b>sepa</b>rate KBs <b>p</b>er <b>ten</b>ant), <b>co</b>st (<b>vec</b>tor <b>stor</b>age, <b>embed</b>dings), <b>late</b>ncy, <b>mul</b>ti-<b>Reg</b>ion (<b>repli</b>cate S3 <b>sour</b>ces <b>a</b>nd KBs), <b>evalu</b>ation (RAG <b>evalu</b>ation <b>jo</b>bs).
- **Exam triggers:** "<b>emplo</b>yees <b>mu</b>st <b>on</b>ly <b>retr</b>ieve <b>docum</b>ents <b>they</b>'re <b>enti</b>tled <b>t</b>o" → **metadata filtering by user groups** (<b>o</b>r <b>p</b>er-<b>ten</b>ant KBs). "<b>Low</b>est-<b>co</b>st <b>vec</b>tor <b>sto</b>re <b>f</b>or <b>bill</b>ions <b>o</b>f <b>chu</b>nks" → **S3 Vectors**. "<b>Relati</b>onship-<b>hea</b>vy <b>quest</b>ions" → **GraphRAG (Neptune Analytics)**.

---

## Task 1.3: Hybrid cloud integration

### Redundant hybrid connectivity (skill 1.3.1) `[also: ANS]`

- **Direct Connect resiliency models** (AWS <b>Resil</b>iency <b>Tool</b>kit): **maximum resiliency** (<b>sepa</b>rate <b>connec</b>tions <b>termin</b>ating <b>o</b>n **separate devices in two Direct Connect [DX] locations**, <b>i</b>.e., 4 <b>connec</b>tions) <b>f</b>or <b>crit</b>ical <b>workl</b>oads; **high resiliency** (<b>o</b>ne <b>conne</b>ction <b>a</b>t <b>ea</b>ch <b>o</b>f **two locations**); **development/test** (<b>t</b>wo <b>connec</b>tions <b>a</b>t <b>o</b>ne <b>loca</b>tion <b>o</b>r <b>o</b>ne + VPN).
- **Building blocks**: **Direct Connect gateway** (<b>att</b>ach VGWs/TGWs <b>acr</b>oss <b>Regi</b>ons <b>a</b>nd <b>acco</b>unts), **transit virtual interfaces (VIFs)** <b>t</b>o **Transit Gateway**, <b>priv</b>ate VIFs, <b>pub</b>lic VIFs, **LAGs**, **SiteLink** (<b>si</b>te-<b>t</b>o-<b>si</b>te <b>ov</b>er <b>t</b>he AWS <b>back</b>bone), **Media Access Control Security (MACsec)** <b>encry</b>ption <b>o</b>r **private IP VPN over DX**.
- **VPN as backup**: <b>Si</b>te-<b>t</b>o-<b>Si</b>te VPN <b>t</b>o <b>Tran</b>sit <b>Gate</b>way [TGW] (<b>Equ</b>al-<b>Co</b>st <b>Mul</b>ti-<b>Pa</b>th [ECMP] <b>f</b>or <b>bandw</b>idth, <b>accele</b>rated VPN) <b>wi</b>th [<b>Bor</b>der <b>Gate</b>way <b>Prot</b>ocol [BGP]](00-architecture-basics.md#bgp-asn-and-routing-preference); DX <b>rou</b>tes <b>prefe</b>rred (BGP: <b>long</b>est <b>pre</b>fix/AS-<b>pa</b>th; AWS <b>pref</b>ers DX <b>ov</b>er VPN <b>f</b>or <b>sa</b>me <b>pref</b>ixes).
- **Transit Gateway**: <b>cent</b>ral <b>h</b>ub; <b>rou</b>te <b>tab</b>les <b>f</b>or <b>segmen</b>tation; <b>int</b>er-<b>Reg</b>ion <b>peer</b>ing; **Cloud WAN** <b>f</b>or <b>glo</b>bal <b>pol</b>icy-<b>bas</b>ed <b>netw</b>orks <b>wi</b>th <b>segm</b>ents.
- **Failover testing**: DX <b>fail</b>over <b>test</b>ing <b>feat</b>ure (<b>bri</b>ng <b>do</b>wn BGP <b>sess</b>ions), <b>Rou</b>te 53/<b>hea</b>lth <b>che</b>cks <b>f</b>or <b>a</b>pp-<b>lev</b>el.
- **Exam triggers:** "<b>crit</b>ical <b>work</b>load <b>nee</b>ds <b>maxi</b>mum DX <b>resil</b>iency" → **two locations, two devices each (4 connections)**. "<b>Co</b>st-<b>effec</b>tive DX <b>bac</b>kup" → **Site-to-Site VPN backup over TGW**. "<b>Conn</b>ect 30 VPCs <b>i</b>n 3 <b>Regi</b>ons <b>t</b>o <b>o</b>n-<b>pr</b>em <b>ov</b>er DX" → **DX gateway + transit VIFs + TGWs (inter-Region peering)** <b>o</b>r **Cloud WAN**.

### Hybrid data synchronization (skill 1.3.2) `[also: SAA, DEA]`

| <b>Ne</b>ed | <b>Serv</b>ice |
|---|---|
| <b>Onl</b>ine <b>bu</b>lk/<b>sched</b>uled <b>tran</b>sfer <b>a</b>nd <b>sy</b>nc (<b>Netw</b>ork <b>Fi</b>le <b>Sys</b>tem [NFS]/<b>Ser</b>ver <b>Mess</b>age <b>Blo</b>ck [SMB]/<b>Had</b>oop <b>Distri</b>buted <b>Fi</b>le <b>Sys</b>tem [HDFS]/<b>obj</b>ect/<b>oth</b>er <b>clo</b>uds ↔ S3/EFS/<b>F</b>Sx), <b>verifi</b>cation, <b>bandw</b>idth <b>throt</b>tling | **AWS DataSync** (<b>age</b>nt, <b>enha</b>nced <b>mo</b>de <b>f</b>or <b>lar</b>ge <b>data</b>sets) |
| <b>O</b>n-<b>pr</b>em <b>ap</b>ps <b>ke</b>ep <b>usi</b>ng NFS/SMB/<b>Inte</b>rnet <b>Sma</b>ll <b>Comp</b>uter <b>Syst</b>ems <b>Inter</b>face (<b>iSC</b>SI)/VTL <b>wi</b>th <b>clo</b>ud-<b>bac</b>ked <b>stor</b>age <b>a</b>nd <b>loc</b>al <b>cac</b>he | **AWS Storage Gateway** (S3 <b>Fi</b>le, <b>Vol</b>ume, <b>Ta</b>pe) |
| <b>Part</b>ner/<b>leg</b>acy <b>fi</b>le <b>exch</b>ange <b>v</b>ia SFTP/<b>Fi</b>le <b>Tran</b>sfer <b>Prot</b>ocol <b>Sec</b>ure (FTPS)/<b>Fi</b>le <b>Tran</b>sfer <b>Prot</b>ocol (FTP)/<b>Applica</b>bility <b>State</b>ment 2 (AS2) <b>in</b>to S3/EFS, <b>mana</b>ged <b>workf</b>lows, SSH <b>Fi</b>le <b>Tran</b>sfer <b>Prot</b>ocol (SFTP) <b>conne</b>ctors | **AWS Transfer Family** |
| <b>Offl</b>ine/<b>hu</b>ge <b>volu</b>mes <b>o</b>r <b>n</b>o <b>connec</b>tivity | **Snowball Edge**, **AWS Data Transfer Terminal** (<b>phys</b>ical <b>locat</b>ions <b>whe</b>re <b>y</b>ou <b>bri</b>ng <b>stor</b>age <b>devi</b>ces <b>t</b>o <b>upl</b>oad <b>a</b>t <b>hi</b>gh <b>spe</b>ed <b>t</b>o AWS) |
| <b>Data</b>base <b>Cha</b>nge <b>Da</b>ta <b>Capt</b>ure (CDC) | **Database Migration Service (DMS)** |
| <b>Wind</b>ows <b>fi</b>le <b>sha</b>res <b>i</b>n AWS | **FSx for Windows** (+ <b>Distri</b>buted <b>Fi</b>le <b>Sys</b>tem [DFS] <b>replic</b>ation), <b>F</b>Sx <b>f</b>or <b>Net</b>App ONTAP (<b>SnapM</b>irror <b>fr</b>om <b>o</b>n-<b>pr</b>em <b>Net</b>App) |

- **Exam triggers:** "<b>nigh</b>tly <b>sy</b>nc <b>o</b>f <b>o</b>n-<b>pr</b>em NAS <b>t</b>o S3 <b>wi</b>th <b>integ</b>rity <b>che</b>cks" → **DataSync scheduled task**. "<b>Bra</b>nch <b>offi</b>ces <b>ne</b>ed <b>loc</b>al <b>fi</b>le <b>acc</b>ess <b>wi</b>th <b>cent</b>ral S3 <b>stor</b>age" → **S3 File Gateway**. "<b>Repli</b>cate <b>o</b>n-<b>pr</b>em <b>Net</b>App <b>volu</b>mes" → **FSx for ONTAP SnapMirror**.

### Legacy integration with transformations (skill 1.3.3)

- **Amazon API Gateway** <b>a</b>s <b>a</b> <b>faç</b>ade <b>i</b>n <b>fro</b>nt <b>o</b>f <b>leg</b>acy <b>syst</b>ems: <b>requ</b>est/<b>resp</b>onse **mapping templates** (VTL) <b>t</b>o <b>conv</b>ert <b>form</b>ats (<b>e</b>.g., <b>JavaS</b>cript <b>Obj</b>ect <b>Nota</b>tion [JSON] ↔ XML/SOAP), <b>valid</b>ation, <b>au</b>th, <b>throt</b>tling, <b>cach</b>ing, **VPC Link** <b>t</b>o <b>priv</b>ate <b>o</b>n-<b>pr</b>em-<b>conne</b>cted <b>Netw</b>ork <b>Lo</b>ad <b>Balan</b>cers (NLBs); <b>enab</b>les **[strangler fig](00-architecture-basics.md#strangler-fig-pattern)** <b>rout</b>ing (<b>n</b>ew <b>pat</b>hs <b>t</b>o <b>n</b>ew <b>serv</b>ices, <b>re</b>st <b>t</b>o <b>leg</b>acy).
- **AWS Lambda** <b>a</b>s <b>transfo</b>rmation/<b>integr</b>ation <b>gl</b>ue (<b>for</b>mat <b>conve</b>rsion, <b>prot</b>ocol <b>adapt</b>ation, <b>enric</b>hment), <b>trigg</b>ered <b>b</b>y API <b>Gate</b>way, SQS, <b>EventB</b>ridge.
- **Amazon MQ** (<b>Acti</b>veMQ/<b>Rabb</b>itMQ) <b>t</b>o <b>integ</b>rate <b>ap</b>ps <b>usi</b>ng **Java Message Service (JMS), Advanced Message Queuing Protocol (AMQP), MQTT, Simple Text Oriented Messaging Protocol (STOMP), OpenWire** <b>with</b>out <b>rewri</b>ting; <b>bri</b>dge <b>t</b>o SQS/SNS/<b>EventB</b>ridge <b>v</b>ia <b>Lam</b>bda <b>o</b>r <b>Pip</b>es <b>f</b>or <b>moderni</b>zation; <b>netw</b>ork <b>o</b>f <b>brok</b>ers <b>t</b>o <b>o</b>n-<b>pr</b>em <b>brok</b>ers.
- **Others**: <b>EventB</b>ridge <b>Pip</b>es (<b>sou</b>rce → <b>fil</b>ter → <b>enr</b>ich → <b>tar</b>get), <b>St</b>ep <b>Funct</b>ions <b>f</b>or <b>orchest</b>ration, <b>AppF</b>low <b>f</b>or <b>Sa</b>aS, <b>Tran</b>sfer <b>Fam</b>ily <b>f</b>or <b>fi</b>le-<b>bas</b>ed <b>integr</b>ations, DMS <b>f</b>or <b>da</b>ta <b>sy</b>nc.
- **Exam triggers:** "<b>exp</b>ose <b>a</b> SOAP <b>mainf</b>rame <b>serv</b>ice <b>a</b>s REST JSON <b>with</b>out <b>chan</b>ging <b>i</b>t" → **API Gateway with mapping templates (+ Lambda)**. "<b>Migr</b>ate <b>ap</b>ps <b>usi</b>ng JMS <b>brok</b>ers <b>quic</b>kly" → **Amazon MQ**.

### Hybrid DNS (skill 1.3.4) `[also: ANS]`

- **Route 53 Resolver endpoints**: **inbound** (<b>o</b>n-<b>pr</b>em DNS <b>forw</b>ards <b>quer</b>ies <b>f</b>or AWS <b>priv</b>ate <b>zon</b>es <b>t</b>o <b>the</b>se ENI IPs) <b>a</b>nd **outbound** + **forwarding rules** (VPCs <b>se</b>nd <b>quer</b>ies <b>f</b>or `corp.example.com` <b>t</b>o <b>o</b>n-<b>pr</b>em DNS); <b>sha</b>re <b>rul</b>es <b>v</b>ia **RAM**; <b>centr</b>alize <b>endpo</b>ints <b>i</b>n <b>a</b> <b>sha</b>red-<b>serv</b>ices VPC; **Route 53 Profiles** <b>t</b>o <b>app</b>ly DNS <b>configu</b>ration <b>t</b>o <b>ma</b>ny VPCs/<b>acco</b>unts.
- **Private hosted zones** <b>assoc</b>iated <b>wi</b>th VPCs (<b>cro</b>ss-<b>acco</b>unt <b>associ</b>ations), **split-horizon** (<b>pub</b>lic + <b>priv</b>ate <b>zon</b>es <b>wi</b>th <b>sa</b>me <b>na</b>me), **conditional forwarding** <b>o</b>n-<b>pr</b>em <b>f</b>or AWS <b>doma</b>ins (<b>inclu</b>ding `*.vpce.amazonaws.com`/<b>serv</b>ice <b>endpo</b>ints <b>wh</b>en <b>usi</b>ng <b>inter</b>face <b>endpo</b>ints <b>priva</b>tely).
- **Resolver DNS Firewall** <b>f</b>or <b>filte</b>ring; **query logging**; <b>Dom</b>ain <b>Na</b>me <b>Sys</b>tem <b>Secu</b>rity <b>Exten</b>sions (DNSSEC) <b>valid</b>ation.
- **Exam triggers:** "<b>o</b>n-<b>pr</b>em <b>mu</b>st <b>reso</b>lve AWS <b>priv</b>ate <b>hos</b>ted <b>zo</b>ne <b>nam</b>es" → **inbound endpoint + conditional forwarders**. "<b>Hund</b>reds <b>o</b>f VPCs <b>mu</b>st <b>reso</b>lve <b>o</b>n-<b>pr</b>em <b>nam</b>es" → **outbound endpoint in shared VPC + rules shared via RAM** (<b>o</b>r <b>Prof</b>iles).

### Hybrid compute (skill 1.3.5) `[also: SAA]`

| <b>Opt</b>ion | <b>U</b>se |
|---|---|
| **AWS Outposts** (<b>rac</b>ks/<b>serv</b>ers) | AWS <b>infrast</b>ructure <b>o</b>n-<b>pr</b>em: <b>l</b>ow <b>late</b>ncy <b>t</b>o <b>loc</b>al <b>syst</b>ems, <b>loc</b>al <b>da</b>ta <b>proce</b>ssing/<b>resid</b>ency; EC2, EBS, S3 <b>o</b>n <b>Outp</b>osts, ECS/EKS, <b>Relat</b>ional <b>Data</b>base <b>Serv</b>ice (RDS) <b>o</b>n <b>Outp</b>osts; <b>mana</b>ged <b>b</b>y AWS; <b>nee</b>ds <b>connec</b>tivity <b>t</b>o <b>par</b>ent <b>Reg</b>ion |
| **AWS Local Zones** | AWS <b>comp</b>ute <b>i</b>n <b>met</b>ro <b>are</b>as <b>f</b>or <b>sin</b>gle-<b>dig</b>it-<b>m</b>s <b>late</b>ncy <b>t</b>o <b>e</b>nd <b>use</b>rs (<b>med</b>ia, <b>gam</b>ing, VDI); <b>sub</b>set <b>o</b>f <b>serv</b>ices |
| **Amazon EKS Anywhere** | <b>R</b>un EKS-<b>compa</b>tible <b>Kuber</b>netes <b>o</b>n <b>yo</b>ur <b>o</b>wn <b>infrast</b>ructure (<b>VMw</b>are, <b>ba</b>re <b>met</b>al), <b>se</b>lf-<b>mana</b>ged <b>wi</b>th AWS <b>supp</b>ort |
| **Amazon ECS Anywhere** | <b>Regi</b>ster <b>o</b>n-<b>pr</b>em <b>serv</b>ers <b>i</b>n ECS <b>clus</b>ters (<b>cont</b>rol <b>pla</b>ne <b>i</b>n AWS) |
| **EKS Hybrid Nodes** | <b>O</b>n-<b>pr</b>em <b>nod</b>es <b>joi</b>ned <b>t</b>o <b>a</b> <b>clo</b>ud EKS <b>cont</b>rol <b>pla</b>ne |
| **Wavelength** | 5G <b>ed</b>ge |
| **VMware Cloud on AWS** | <b>Li</b>ft-<b>a</b>nd-<b>shi</b>ft <b>vSph</b>ere |

- **Exam triggers:** "<b>da</b>ta <b>mu</b>st <b>st</b>ay <b>o</b>n-<b>pr</b>em <b>f</b>or <b>regul</b>ation <b>b</b>ut <b>u</b>se AWS APIs/<b>serv</b>ices <b>loca</b>lly" → **Outposts**. "<b>R</b>un <b>conta</b>iners <b>o</b>n <b>fact</b>ory <b>serv</b>ers <b>mana</b>ged <b>fr</b>om AWS" → **ECS Anywhere/EKS Hybrid Nodes**. "<b>Ult</b>ra-<b>l</b>ow <b>late</b>ncy <b>f</b>or <b>use</b>rs <b>i</b>n <b>a</b> <b>ci</b>ty" → **Local Zone**.

---

## Task 1.4: Network architectures

### Multi-VPC and multi-account connectivity (skill 1.4.1) `[also: ANS, SAA]`

| <b>Opt</b>ion | <b>Characte</b>ristics | <b>U</b>se |
|---|---|---|
| **VPC peering** | 1:1, <b>n</b>on-<b>trans</b>itive, <b>n</b>o <b>overla</b>pping CIDRs, <b>n</b>o <b>p</b>er-GB <b>proce</b>ssing <b>cha</b>rge, <b>cro</b>ss-<b>acco</b>unt/<b>Reg</b>ion | <b>F</b>ew VPCs, <b>hi</b>gh <b>bandw</b>idth, <b>l</b>ow <b>co</b>st |
| **Transit Gateway** | <b>H</b>ub, [<b>trans</b>itive](00-architecture-basics.md#transitive-routing), <b>rou</b>te <b>tab</b>les, <b>int</b>er-<b>Reg</b>ion <b>peer</b>ing, VPN/DX <b>attach</b>ments, <b>p</b>er-GB <b>f</b>ee | <b>Ma</b>ny VPCs + <b>hyb</b>rid, <b>segmen</b>tation |
| **AWS Cloud WAN** | <b>Glo</b>bal <b>netw</b>ork <b>wi</b>th **core network policy** (<b>segm</b>ents, <b>attac</b>hment <b>poli</b>cies), <b>bui</b>lt <b>o</b>n TGW <b>conc</b>epts, <b>mana</b>ged <b>mul</b>ti-<b>Reg</b>ion | <b>Glo</b>bal <b>enterp</b>rises, <b>pol</b>icy-<b>dri</b>ven |
| **AWS PrivateLink** | <b>Exp</b>ose <b>o</b>ne <b>serv</b>ice <b>v</b>ia NLB/GWLB <b>endp</b>oint <b>serv</b>ice; <b>consu</b>mers <b>u</b>se <b>inter</b>face <b>endpo</b>ints; <b>overla</b>pping CIDRs OK; <b>o</b>ne-<b>w</b>ay | <b>Sa</b>aS/<b>prov</b>ider-<b>cons</b>umer, <b>cro</b>ss-<b>acco</b>unt <b>serv</b>ice <b>shar</b>ing |
| **VPC Lattice** | <b>Serv</b>ice-<b>lev</b>el <b>connec</b>tivity <b>wi</b>th <b>au</b>th <b>poli</b>cies, <b>cro</b>ss-VPC/<b>acco</b>unt | <b>Microse</b>rvices |
| **VPC sharing (RAM)** | <b>Sha</b>red <b>subn</b>ets <b>fr</b>om <b>a</b> <b>cent</b>ral <b>netw</b>ork <b>acco</b>unt | <b>Few</b>er VPCs, <b>centra</b>lized <b>netw</b>ork <b>o</b>ps |

- **Exam triggers:** "<b>conn</b>ect 500 VPCs <b>a</b>nd <b>o</b>n-<b>pr</b>em <b>wi</b>th <b>segmen</b>tation" → **TGW (or Cloud WAN)**. "<b>Exp</b>ose <b>a</b>n <b>inte</b>rnal <b>serv</b>ice <b>t</b>o <b>oth</b>er <b>tea</b>ms' VPCs <b>wi</b>th <b>overla</b>pping CIDRs" → **PrivateLink**. "<b>T</b>wo VPCs, <b>hea</b>vy <b>traf</b>fic, <b>low</b>est <b>co</b>st" → **peering**.

### VPC design, IPAM and segmentation (skill 1.4.2) `[also: ANS]`

- **Subnet strategy**: <b>p</b>er <b>Availa</b>bility <b>Zo</b>ne [AZ] (≥ 3 <b>Availa</b>bility <b>Zon</b>es [AZs]): <b>pub</b>lic (ALB/NAT), <b>priv</b>ate <b>a</b>pp, <b>priv</b>ate <b>da</b>ta/<b>isol</b>ated, TGW <b>attac</b>hment <b>subn</b>ets (<b>sma</b>ll /28), <b>fire</b>wall <b>subn</b>ets; <b>si</b>ze <b>f</b>or <b>gro</b>wth (EKS <b>po</b>ds <b>cons</b>ume IPs; <b>Lam</b>bda/<b>Elas</b>tic <b>Netw</b>ork <b>Inter</b>faces [ENIs]).
- **Amazon VPC IPAM**: **pools** <b>p</b>er <b>Reg</b>ion/<b>enviro</b>nment, <b>alloc</b>ation <b>rul</b>es, <b>autom</b>atic <b>Class</b>less <b>Int</b>er-<b>Dom</b>ain <b>Rout</b>ing (CIDR) <b>assig</b>nment <b>t</b>o <b>n</b>ew VPCs, <b>over</b>lap <b>detec</b>tion, <b>utiliz</b>ation <b>monit</b>oring, <b>pub</b>lic IP <b>insi</b>ghts, <b>Bri</b>ng <b>Yo</b>ur <b>O</b>wn IP (BYOIP) <b>manag</b>ement; <b>integ</b>rate <b>wi</b>th <b>Organiz</b>ations.
- **Segmentation**: <b>enviro</b>nment <b>a</b>nd <b>da</b>ta-<b>classif</b>ication <b>bound</b>aries <b>v</b>ia <b>sepa</b>rate VPCs/<b>acco</b>unts, TGW <b>rou</b>te <b>tab</b>les, <b>secu</b>rity <b>gro</b>ups, NACLs, <b>isol</b>ated <b>subn</b>ets <b>wi</b>th VPC <b>endpo</b>ints <b>on</b>ly.
- **Exam triggers:** "<b>prev</b>ent <b>overla</b>pping CIDRs <b>acr</b>oss 300 <b>acco</b>unts" → **IPAM pools with allocation rules**.

### Network security architectures (skill 1.4.3) `[also: SCS]`

- **Layers**: <b>ed</b>ge (<b>Cloud</b>Front + **WAF** + <b>Shi</b>eld), <b>ingr</b>ess VPC <b>wi</b>th **Network Firewall** <b>o</b>r **Gateway Load Balancer** + <b>thi</b>rd-<b>par</b>ty <b>appli</b>ances, **centralized egress** (<b>Netw</b>ork <b>Addr</b>ess <b>Transl</b>ation [NAT] + <b>Netw</b>ork <b>Fire</b>wall <b>dom</b>ain <b>filte</b>ring <b>i</b>n <b>a</b>n <b>egr</b>ess VPC <b>v</b>ia TGW), **[east-west](00-architecture-basics.md#north-south-vs-east-west-traffic) inspection** (<b>inspe</b>ction VPC <b>wi</b>th TGW **appliance mode**), <b>secu</b>rity <b>gro</b>ups (<b>mic</b>ro-<b>segmen</b>tation), NACLs (<b>sub</b>net <b>guard</b>rails), **VPC Flow Logs** (<b>visib</b>ility), DNS <b>Fire</b>wall.
- **Exam triggers:** "<b>insp</b>ect <b>a</b>ll <b>traf</b>fic <b>betw</b>een VPCs <b>a</b>nd <b>t</b>o <b>t</b>he <b>inte</b>rnet <b>wi</b>th <b>a</b> <b>mana</b>ged <b>Intru</b>sion <b>Preve</b>ntion <b>Sys</b>tem (IPS)" → **centralized inspection VPC with Network Firewall + TGW appliance mode**. "<b>U</b>se <b>exis</b>ting <b>Pa</b>lo <b>Al</b>to <b>appli</b>ances" → **GWLB**.

### IPv6 adoption and dual stack (skill 1.4.4) `[also: ANS]`

- **Strategy**: <b>ena</b>ble **dual stack** VPCs/<b>subn</b>ets (<b>Ama</b>zon-<b>prov</b>ided /56, <b>o</b>r BYOIPv6 <b>v</b>ia IPAM), <b>upd</b>ate <b>rou</b>te <b>tab</b>les (`::/0` → <b>Inte</b>rnet <b>Gate</b>way [IGW] <b>f</b>or <b>pub</b>lic, **egress-only IGW** <b>f</b>or <b>priv</b>ate <b>outb</b>ound), <b>secu</b>rity <b>gro</b>ups/NACLs <b>f</b>or IPv6 <b>rul</b>es, <b>du</b>al-<b>sta</b>ck ALB/NLB/<b>Cloud</b>Front/API <b>Gate</b>way <b>endpo</b>ints, <b>Rou</b>te 53 **AAAA** <b>reco</b>rds, <b>applic</b>ation <b>readi</b>ness (<b>libra</b>ries, <b>logg</b>ing <b>o</b>f IPv6 <b>addre</b>sses).
- **IPv6-only** <b>subn</b>ets <b>f</b>or <b>n</b>ew <b>workl</b>oads (<b>n</b>o <b>Inte</b>rnet <b>Prot</b>ocol <b>vers</b>ion 4 [IPv4] <b>exhau</b>stion, <b>n</b>o <b>pub</b>lic IPv4 <b>char</b>ges) <b>wi</b>th **Network Address Translation IPv6-to-IPv4 (NAT64) + DNS IPv6-to-IPv4 synthesis [DNS64]** (<b>Rou</b>te 53 <b>Reso</b>lver DNS64 <b>synthe</b>sizes IPv6 <b>addre</b>sses; NAT <b>gate</b>way <b>trans</b>lates <b>t</b>o IPv4) <b>t</b>o <b>rea</b>ch IPv4-<b>on</b>ly <b>serv</b>ices.
- **Benefits**: <b>avo</b>ids IPv4 <b>exhau</b>stion (EKS <b>po</b>ds), <b>redu</b>ces <b>pub</b>lic IPv4 <b>cos</b>ts, <b>simpl</b>ifies <b>overla</b>pping-<b>ran</b>ge <b>prob</b>lems.
- **Exam triggers:** "EKS <b>clus</b>ters <b>runn</b>ing <b>o</b>ut <b>o</b>f IPv4 <b>addre</b>sses" → **IPv6 EKS clusters**. "IPv6-<b>on</b>ly <b>workl</b>oads <b>mu</b>st <b>ca</b>ll IPv4 APIs" → **DNS64 + NAT64**.

### Global traffic routing (skill 1.4.5) `[also: ANS, SAA]`

- **Route 53 routing policies**: <b>late</b>ncy, <b>geoloc</b>ation, <b>geopro</b>ximity (<b>bi</b>as), <b>weig</b>hted, <b>fail</b>over, <b>multi</b>value, IP-<b>bas</b>ed; **health checks** <b>a</b>nd <b>calcu</b>lated <b>che</b>cks; **Application Recovery Controller** <b>rout</b>ing <b>cont</b>rols <b>f</b>or <b>reli</b>able <b>fail</b>over.
- **Global Accelerator**: <b>anyc</b>ast <b>sta</b>tic IPs, <b>endp</b>oint <b>gro</b>ups <b>p</b>er <b>Reg</b>ion <b>wi</b>th **traffic dials** <b>a</b>nd <b>weig</b>hts, <b>fa</b>st <b>hea</b>lth-<b>bas</b>ed <b>fail</b>over (<b>n</b>o DNS <b>cach</b>ing), TCP/UDP, <b>cli</b>ent <b>affi</b>nity.
- **CloudFront** <b>f</b>or HTTP(<b>S</b>) <b>cach</b>ing/<b>accele</b>ration <b>wi</b>th <b>ori</b>gin <b>fail</b>over.
- **Exam triggers:** "<b>fa</b>il <b>ov</b>er <b>betw</b>een <b>Regi</b>ons <b>wit</b>hin <b>seco</b>nds <b>regar</b>dless <b>o</b>f DNS <b>cach</b>ing" → **Global Accelerator**. "<b>Rou</b>te <b>use</b>rs <b>t</b>o <b>near</b>est <b>heal</b>thy <b>Reg</b>ion <b>f</b>or <b>a</b> <b>w</b>eb <b>a</b>pp" → **Route 53 latency + health checks** (<b>o</b>r <b>Glo</b>bal <b>Accele</b>rator). "<b>Shi</b>ft 10% <b>o</b>f <b>traf</b>fic <b>t</b>o <b>a</b> <b>n</b>ew <b>Reg</b>ion" → **weighted records / traffic dials**.

---

## Task 1.5: Data, storage and database architectures

### Data lakes and lakehouses (skill 1.5.1) `[also: DEA]`

- **Amazon S3** <b>stor</b>age <b>zon</b>es (<b>r</b>aw/<b>cura</b>ted/<b>consum</b>ption), **Apache Iceberg** <b>tab</b>les (<b>Atomi</b>city, <b>Consis</b>tency, <b>Isola</b>tion, <b>Durab</b>ility [ACID], <b>sch</b>ema/<b>parti</b>tion <b>evolu</b>tion, <b>ti</b>me <b>tra</b>vel; **S3 Tables** <b>wi</b>th <b>autom</b>atic <b>compa</b>ction/<b>mainte</b>nance), **Glue Data Catalog**, **Lake Formation** (<b>fi</b>ne-<b>grai</b>ned <b>tab</b>le/<b>col</b>umn/<b>r</b>ow/<b>ce</b>ll <b>permis</b>sions, LF-<b>Ta</b>gs, <b>cro</b>ss-<b>acco</b>unt <b>shar</b>ing), **Athena**, **Redshift Spectrum** (<b>que</b>ry S3 <b>fr</b>om <b>Reds</b>hift), EMR/<b>Gl</b>ue <b>f</b>or <b>proce</b>ssing, **SageMaker Lakehouse/Unified Studio** <b>f</b>or <b>unif</b>ied <b>acc</b>ess.
- **Exam triggers:** "<b>upd</b>ate/<b>del</b>ete <b>reco</b>rds <b>i</b>n <b>t</b>he S3 <b>da</b>ta <b>la</b>ke (GDPR) <b>wi</b>th ACID" → **Iceberg**. "<b>Col</b>umn-<b>lev</b>el <b>permis</b>sions <b>acr</b>oss <b>Ath</b>ena <b>a</b>nd <b>Reds</b>hift <b>Spec</b>trum" → **Lake Formation**.

### Real-time and batch analytics (skill 1.5.2) `[also: DEA]`

| <b>Ne</b>ed | <b>Serv</b>ice |
|---|---|
| <b>Kaf</b>ka <b>strea</b>ming <b>plat</b>form | **Amazon MSK** (<b>provis</b>ioned/<b>Serve</b>rless, MSK <b>Conn</b>ect) |
| <b>Nat</b>ive <b>strea</b>ming | <b>Kine</b>sis <b>Da</b>ta <b>Stre</b>ams, <b>Fire</b>hose, <b>Mana</b>ged <b>Fli</b>nk |
| <b>Lar</b>ge-<b>sca</b>le <b>Spa</b>rk/<b>Had</b>oop <b>bat</b>ch | **Amazon EMR** (<b>o</b>n EC2 <b>wi</b>th <b>Sp</b>ot <b>ta</b>sk <b>nod</b>es, <b>Serve</b>rless, <b>o</b>n EKS) |
| <b>Da</b>ta <b>wareh</b>ouse | **Amazon Redshift** (RA3, <b>Serve</b>rless, <b>strea</b>ming <b>inges</b>tion <b>fr</b>om <b>Kine</b>sis <b>Da</b>ta <b>Stre</b>ams [KDS]/MSK, <b>ze</b>ro-ETL <b>fr</b>om <b>Aur</b>ora/RDS/<b>Dyna</b>moDB, <b>da</b>ta <b>shar</b>ing, <b>concur</b>rency <b>scal</b>ing) |
| <b>Sa</b>aS <b>inges</b>tion | **Amazon AppFlow** |
| <b>Busi</b>ness <b>Intell</b>igence (BI) | <b>Ama</b>zon <b>Quick</b>Sight (<b>Qui</b>ck <b>Sui</b>te) |

### Database selection (skill 1.5.3) `[also: SAA]`

| <b>Acc</b>ess <b>patt</b>ern | <b>Data</b>base |
|---|---|
| <b>Relat</b>ional, <b>joi</b>ns, <b>transa</b>ctions | **RDS** / **Aurora** (<b>MyS</b>QL/<b>Postg</b>reSQL <b>compa</b>tible, 15 <b>repl</b>icas, <b>Serve</b>rless v2, <b>Glo</b>bal <b>Data</b>base, <b>I</b>/<b>O</b>-<b>Optim</b>ized, <b>Limit</b>less <b>f</b>or [<b>shar</b>ded](00-architecture-basics.md#shardingpartitioning) <b>Postg</b>reSQL), **Aurora DSQL** (<b>serve</b>rless <b>distri</b>buted SQL, <b>act</b>ive-<b>act</b>ive <b>mul</b>ti-<b>Reg</b>ion) |
| <b>K</b>ey-<b>val</b>ue <b>a</b>t <b>a</b>ny <b>sca</b>le, <b>sin</b>gle-<b>dig</b>it <b>m</b>s | **DynamoDB** (<b>o</b>n-<b>dem</b>and/<b>provis</b>ioned, <b>glo</b>bal <b>tab</b>les, DAX, <b>Stre</b>ams, TTL) |
| <b>Dura</b>ble <b>i</b>n-<b>mem</b>ory <b>prim</b>ary DB | **MemoryDB** |
| <b>Cac</b>he | **ElastiCache** |
| <b>Docu</b>ment (<b>Mong</b>oDB) | **DocumentDB** |
| <b>Gra</b>ph | **Neptune** |
| <b>Wi</b>de-<b>col</b>umn (<b>Cassa</b>ndra) | **Keyspaces** |
| <b>Ti</b>me <b>ser</b>ies | **Timestream** |
| <b>Analy</b>tics | **Redshift** |

- **Exam triggers:** "<b>glo</b>bal <b>a</b>pp <b>nee</b>ds <b>mul</b>ti-<b>Reg</b>ion <b>wri</b>tes <b>wi</b>th [<b>str</b>ong <b>consis</b>tency](00-architecture-basics.md#consistency-models) <b>f</b>or <b>relat</b>ional <b>da</b>ta" → **Aurora DSQL**. "<b>Mul</b>ti-<b>Reg</b>ion <b>act</b>ive-<b>act</b>ive <b>k</b>ey-<b>val</b>ue" → **DynamoDB global tables** (<b>mul</b>ti-<b>Reg</b>ion <b>str</b>ong <b>consis</b>tency <b>opt</b>ion <b>avail</b>able).

### Database HA and scaling (skill 1.5.4) `[also: SAA]`

- **RDS Multi-AZ** (<b>inst</b>ance: <b>sy</b>nc <b>stan</b>dby; **DB cluster**: 2 <b>read</b>able <b>stan</b>dbys, < 35 <b>s</b> <b>fail</b>over), **read replicas** (<b>cro</b>ss-<b>Reg</b>ion, <b>promo</b>table), **RDS Proxy**.
- **Aurora**: 6 <b>cop</b>ies/3 AZs, <b>repl</b>icas <b>wi</b>th <b>fail</b>over <b>tie</b>rs, **Aurora Global Database** (< 1 <b>s</b> [<b>l</b>ag](00-architecture-basics.md#replication-lag), <b>switc</b>hover/<b>fail</b>over, **write forwarding**, <b>u</b>p <b>t</b>o 10 <b>secon</b>dary <b>Regi</b>ons), <b>Serve</b>rless v2, <b>au</b>to <b>scal</b>ing <b>repl</b>icas.
- **DynamoDB global tables** (<b>mul</b>ti-<b>act</b>ive, <b>la</b>st-<b>wri</b>ter-<b>wi</b>ns <b>o</b>r **multi-Region strong consistency**), <b>o</b>n-<b>dem</b>and <b>scal</b>ing, <b>Poi</b>nt-<b>I</b>n-<b>Ti</b>me <b>Reco</b>very (PITR).
- **Exam triggers:** "<b>Reco</b>very <b>Poi</b>nt <b>Objec</b>tive (RPO) ~1 <b>s</b>, [<b>Reco</b>very <b>Ti</b>me <b>Objec</b>tive [RTO]](00-architecture-basics.md#rpo-and-rto) ~1 <b>m</b>in <b>cro</b>ss-<b>Reg</b>ion <b>relat</b>ional" → **Aurora Global Database**. "<b>Rea</b>ds <b>i</b>n <b>eve</b>ry <b>Reg</b>ion <b>loca</b>lly" → <b>glo</b>bal <b>data</b>base <b>second</b>aries / <b>glo</b>bal <b>tab</b>les.

### Storage architectures (skill 1.5.5) `[also: SAA]`

- **S3** (<b>clas</b>ses, <b>Expr</b>ess <b>O</b>ne <b>Zo</b>ne <b>f</b>or <b>l</b>ow <b>late</b>ncy, <b>Mul</b>ti-<b>Reg</b>ion <b>Acc</b>ess <b>Poi</b>nts, <b>Obj</b>ect <b>Lam</b>bda), **EBS** (gp3/io2 <b>Blo</b>ck <b>Expr</b>ess, <b>Mul</b>ti-<b>Att</b>ach, <b>snaps</b>hots), **EFS** (<b>Regi</b>onal/<b>O</b>ne <b>Zo</b>ne, <b>Elas</b>tic <b>throu</b>ghput, <b>lifec</b>ycle), **FSx** (<b>Wind</b>ows SMB/<b>Act</b>ive <b>Direc</b>tory [AD], **Lustre** <b>f</b>or HPC/ML <b>wi</b>th S3 <b>li</b>nk, **NetApp ONTAP** <b>multipr</b>otocol + <b>SnapM</b>irror + <b>tier</b>ing, **OpenZFS**), **S3 Files** (<b>fi</b>le-<b>sys</b>tem <b>acc</b>ess <b>t</b>o S3 <b>da</b>ta), <b>inst</b>ance <b>sto</b>re <b>f</b>or <b>scra</b>tch.
- **Exam triggers:** "<b>Hi</b>gh-<b>Perfor</b>mance <b>Compu</b>ting (HPC) <b>nee</b>ds <b>hund</b>reds <b>o</b>f GB/<b>s</b> <b>o</b>n S3 <b>da</b>ta" → **FSx for Lustre**. "<b>Multipr</b>otocol NFS/SMB <b>migra</b>tion <b>fr</b>om <b>Net</b>App" → **FSx for ONTAP**.

### Caching strategies (skill 1.5.6) `[also: SAA, DVA]`

- **ElastiCache** (<b>Val</b>key/<b>Red</b>is OSS/<b>Memca</b>ched; <b>serve</b>rless <b>o</b>r <b>no</b>de-<b>bas</b>ed; <b>Glo</b>bal <b>Datas</b>tore), **DAX** (<b>Dyna</b>moDB <b>micros</b>econd <b>rea</b>ds; <b>wri</b>te-<b>thro</b>ugh; <b>event</b>ually <b>consi</b>stent <b>on</b>ly), **CloudFront** (<b>ed</b>ge), API <b>Gate</b>way <b>cac</b>he, **Aurora/RDS read replicas**, <b>i</b>n-<b>a</b>pp <b>cac</b>hes, **semantic caching** <b>f</b>or <b>Gen</b>AI (<b>cac</b>he <b>simi</b>lar <b>prom</b>pts).
- **Exam triggers:** "<b>Dyna</b>moDB <b>re</b>ad-<b>hea</b>vy, <b>micros</b>econds, <b>n</b>o <b>co</b>de <b>chan</b>ges" → **DAX**. "<b>Cac</b>he <b>relat</b>ional <b>que</b>ry <b>resu</b>lts" → **ElastiCache lazy loading**.

### Data cataloging and cross-account sharing (skill 1.5.7) `[also: DEA]`

- **AWS Glue Data Catalog** (<b>cent</b>ral <b>meta</b>data; <b>cro</b>ss-<b>acco</b>unt <b>v</b>ia <b>reso</b>urce <b>poli</b>cies <b>o</b>r <b>La</b>ke <b>Forma</b>tion), **Lake Formation** <b>cro</b>ss-<b>acco</b>unt <b>gra</b>nts (LF-<b>Ta</b>gs, <b>v</b>ia RAM; <b>consu</b>mers <b>cre</b>ate <b>reso</b>urce <b>lin</b>ks), **Redshift data sharing** (<b>li</b>ve, <b>n</b>o <b>cop</b>ies, <b>cro</b>ss-<b>acco</b>unt/<b>Reg</b>ion), **Amazon DataZone/SageMaker Catalog** (<b>busi</b>ness <b>cata</b>log, <b>subscri</b>ptions), **AWS Clean Rooms** (<b>collab</b>orate <b>o</b>n <b>comb</b>ined <b>data</b>sets <b>wi</b>th <b>part</b>ners **without sharing raw data**: <b>anal</b>ysis <b>rul</b>es, <b>differ</b>ential <b>priv</b>acy, <b>Cle</b>an <b>Roo</b>ms ML, <b>cryptog</b>raphic <b>compu</b>ting).
- **Exam triggers:** "<b>anal</b>yze <b>overla</b>pping <b>custo</b>mers <b>wi</b>th <b>a</b> <b>part</b>ner <b>with</b>out <b>expo</b>sing <b>r</b>aw <b>da</b>ta" → **Clean Rooms**. "<b>Sha</b>re <b>cura</b>ted <b>tab</b>les <b>wi</b>th 20 <b>acco</b>unts <b>wi</b>th <b>col</b>umn-<b>lev</b>el <b>cont</b>rol" → **Lake Formation cross-account LF-Tags**.

---

## Gotchas and exam traps

- <b>A</b>t-<b>lea</b>st-<b>on</b>ce <b>i</b>s <b>t</b>he <b>defa</b>ult → <b>des</b>ign **idempotency**; FIFO/<b>parti</b>tion <b>ke</b>ys <b>f</b>or <b>orde</b>ring.
- **Standard** <b>St</b>ep <b>Funct</b>ions <b>f</b>or <b>lo</b>ng/<b>audit</b>able; **Express** <b>f</b>or <b>hi</b>gh-<b>vol</b>ume <b>sho</b>rt; <b>redr</b>ive <b>fr</b>om <b>fail</b>ure; <b>ta</b>sk <b>tok</b>ens <b>f</b>or <b>appro</b>vals.
- <b>EventB</b>ridge <b>cro</b>ss-<b>acco</b>unt <b>nee</b>ds **bus resource policies**; <b>glo</b>bal <b>endpo</b>ints <b>f</b>or <b>Regi</b>onal <b>fail</b>over.
- **VPC Lattice** = <b>cro</b>ss-VPC/<b>acco</b>unt <b>serv</b>ice <b>netwo</b>rking <b>wi</b>th IAM <b>au</b>th; <b>Serv</b>ice <b>Conn</b>ect = ECS-<b>nat</b>ive.
- **Karpenter** <b>f</b>or <b>effic</b>ient EKS <b>no</b>de <b>scal</b>ing; KEDA <b>f</b>or <b>eve</b>nt-<b>dri</b>ven <b>po</b>ds.
- <b>Cloud</b>Front <b>Funct</b>ions (<b>vie</b>wer, <b>che</b>ap, JS) <b>v</b>s <b>Lam</b>bda@Edge (<b>ori</b>gin <b>eve</b>nts, <b>netw</b>ork <b>cal</b>ls).
- <b>Mul</b>ti-<b>ten</b>ant: <b>si</b>lo/<b>po</b>ol/<b>bri</b>dge; ABAC + <b>Leadin</b>gKeys; <b>p</b>er-<b>ten</b>ant KMS <b>ke</b>ys; RLS.
- <b>Bedr</b>ock <b>gover</b>nance: <b>mod</b>el <b>all</b>ow-<b>li</b>st SCPs, <b>guard</b>rail <b>condi</b>tions, <b>applic</b>ation <b>infer</b>ence <b>prof</b>iles.
- DX <b>m</b>ax <b>resil</b>iency = **two locations × two devices**; VPN <b>a</b>s <b>che</b>ap <b>bac</b>kup.
- <b>Reso</b>lver **inbound** (<b>o</b>n-<b>pr</b>em → AWS) <b>v</b>s **outbound** (AWS → <b>o</b>n-<b>pr</b>em).
- IPv6-<b>on</b>ly <b>reac</b>hing IPv4 → **DNS64 + NAT64**.
- <b>Glo</b>bal <b>Accele</b>rator <b>avo</b>ids DNS <b>cach</b>ing <b>f</b>or <b>fail</b>over.
- **Clean Rooms** = <b>joi</b>nt <b>anal</b>ysis <b>with</b>out <b>shar</b>ing <b>r</b>aw <b>da</b>ta.

## Quick-recall summary

- **Cloud-native**: <b>messa</b>ging <b>seman</b>tics, <b>exte</b>rnal <b>sta</b>te, <b>serve</b>rless <b>pipel</b>ines, <b>dura</b>ble <b>workf</b>lows (<b>St</b>ep <b>Funct</b>ions, <b>Lam</b>bda <b>dura</b>ble <b>funct</b>ions), <b>cro</b>ss-<b>acco</b>unt/<b>Reg</b>ion <b>eve</b>nts, ECS <b>v</b>s EKS, <b>Latt</b>ice/<b>Serv</b>ice <b>Conn</b>ect, ECR, <b>scal</b>ing (<b>Lam</b>bda, HPA, <b>Karpe</b>nter, <b>A</b>pp <b>Au</b>to <b>Scal</b>ing), <b>ingr</b>ess (ALB/NLB/LBC/API <b>Gate</b>way), <b>ed</b>ge <b>funct</b>ions, <b>WebSo</b>ckets, <b>mul</b>ti-<b>tena</b>ncy.
- **AI/ML**: <b>Bedr</b>ock <b>integr</b>ation <b>a</b>nd <b>mul</b>ti-<b>acco</b>unt <b>gover</b>nance, <b>Agent</b>Core/<b>Age</b>nts, <b>SageM</b>aker <b>infer</b>ence <b>opti</b>ons, RAG <b>inges</b>tion/<b>retri</b>eval <b>a</b>nd <b>vec</b>tor <b>sto</b>res.
- **Hybrid**: DX <b>resil</b>iency + VPN <b>bac</b>kup + TGW/<b>Clo</b>ud WAN, <b>Data</b>Sync/<b>Stor</b>age <b>Gate</b>way/<b>Tran</b>sfer <b>Fam</b>ily/<b>Da</b>ta <b>Tran</b>sfer <b>Term</b>inal, API <b>Gate</b>way/<b>Lam</b>bda/MQ <b>f</b>or <b>leg</b>acy, <b>hyb</b>rid DNS, <b>Outp</b>osts/<b>Loc</b>al <b>Zon</b>es/<b>Anyw</b>here.
- **Network**: <b>peer</b>ing <b>v</b>s TGW <b>v</b>s <b>Clo</b>ud WAN <b>v</b>s <b>Privat</b>eLink <b>v</b>s <b>Latt</b>ice, IPAM <b>a</b>nd <b>segmen</b>tation, <b>inspe</b>ction <b>archite</b>ctures, IPv6/<b>du</b>al <b>sta</b>ck/NAT64, <b>Rou</b>te 53 <b>v</b>s <b>Glo</b>bal <b>Accele</b>rator.
- **Data**: <b>lakeh</b>ouse (S3, <b>Iceb</b>erg, <b>La</b>ke <b>Forma</b>tion), <b>analy</b>tics <b>serv</b>ices, <b>data</b>base <b>selec</b>tion <b>a</b>nd HA, <b>stor</b>age <b>selec</b>tion, <b>cach</b>ing, <b>Cle</b>an <b>Roo</b>ms <b>a</b>nd <b>da</b>ta <b>shar</b>ing.
