# Domain 3: Cost-Optimized Architecture Design (15%)

> 🔰 <b>N</b>ew <b>t</b>o <b>a</b> <b>te</b>rm? <b>Conc</b>epts <b>li</b>nk <b>t</b>o <b>pla</b>in-<b>Engl</b>ish <b>explan</b>ations <b>i</b>n [<b>t</b>he <b>bas</b>ics <b>pa</b>ge](00-architecture-basics.md) <b>o</b>n <b>fir</b>st <b>ment</b>ion, <b>a</b>nd <b>eve</b>ry <b>abbrev</b>iation <b>i</b>s <b>spel</b>led <b>o</b>ut <b>o</b>n <b>fir</b>st <b>u</b>se <b>a</b>nd <b>lis</b>ted <b>i</b>n <b>t</b>he [<b>glos</b>sary](00-abbreviations-glossary.md).

> **About 10 of the 65 scored questions.**
>
> <b>Tes</b>ts <b>whet</b>her <b>y</b>ou <b>c</b>an <b>pi</b>ck <b>pric</b>ing <b>mod</b>els <b>a</b>nd <b>co</b>st-<b>effic</b>ient <b>archite</b>ctures (<b>inclu</b>ding AI/ML), <b>c</b>ut [<b>da</b>ta <b>tran</b>sfer](00-architecture-basics.md#data-transfer-costs) <b>a</b>nd <b>netw</b>ork <b>cos</b>ts, <b>bui</b>ld <b>co</b>st <b>alloc</b>ation/<b>visib</b>ility (<b>tagg</b>ing, <b>repor</b>ting, [<b>charg</b>eback](00-architecture-basics.md#unit-economics-showback-and-chargeback), <b>ale</b>rts), <b>a</b>nd <b>opti</b>mize <b>stor</b>age, <b>data</b>base, <b>bac</b>kup <b>a</b>nd <b>observa</b>bility <b>cos</b>ts.
>
> <b>Ta</b>gs <b>li</b>ke `[also: SAA]` <b>ma</b>rk <b>mate</b>rial <b>cove</b>red <b>i</b>n <b>anot</b>her <b>exa</b>m's <b>not</b>es. <b>I</b>t <b>i</b>s <b>sti</b>ll <b>cove</b>red <b>i</b>n <b>fu</b>ll <b>he</b>re.

## Table of contents

- [<b>Ex</b>am <b>tas</b>ks <b>a</b>nd <b>ski</b>lls](#exam-tasks-and-skills)
- [<b>Ta</b>sk 3.1: <b>Archite</b>ctures <b>bas</b>ed <b>o</b>n <b>pric</b>ing <b>mod</b>els](#task-31-architectures-based-on-pricing-models)
- [<b>Ta</b>sk 3.2: <b>Da</b>ta <b>tran</b>sfer <b>a</b>nd <b>netw</b>ork <b>cos</b>ts](#task-32-data-transfer-and-network-costs)
- [<b>Ta</b>sk 3.3: <b>Co</b>st <b>alloc</b>ation <b>a</b>nd <b>visib</b>ility](#task-33-cost-allocation-and-visibility)
- [<b>Ta</b>sk 3.4: <b>Stor</b>age <b>a</b>nd <b>data</b>base <b>cos</b>ts](#task-34-storage-and-database-costs)
- [<b>Gotc</b>has <b>a</b>nd <b>ex</b>am <b>tra</b>ps](#gotchas-and-exam-traps)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

## Exam tasks and skills

> <b>Summa</b>rized <b>fr</b>om <b>t</b>he <b>offi</b>cial SAP-C03 <b>ex</b>am <b>gui</b>de. <b>Exa</b>ct <b>word</b>ing: https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03.html

**Task 3.1 Pricing models**: 3.1.1 <b>purc</b>hase <b>opti</b>ons (<b>provis</b>ioned <b>capa</b>city, <b>Rese</b>rved <b>Insta</b>nces [RIs], [<b>Savi</b>ngs <b>Pla</b>ns](00-architecture-basics.md#pricing-levers), <b>Sp</b>ot, <b>O</b>n-<b>Dem</b>and) · 3.1.2 <b>co</b>st-<b>optim</b>ized <b>archite</b>ctures (<b>Grav</b>iton, <b>St</b>ep <b>Funct</b>ions <b>Stan</b>dard <b>v</b>s <b>Expr</b>ess, <b>Lam</b>bda) · 3.1.3 <b>rights</b>izing <b>a</b>nd <b>scal</b>ing (<b>Comp</b>ute <b>Optim</b>izer, <b>sched</b>uled/<b>tar</b>get <b>trac</b>king, <b>Farg</b>ate <b>Sp</b>ot) · 3.1.4 AI/ML <b>co</b>st (<b>serv</b>ice <b>tie</b>rs, <b>batc</b>hing, [<b>cach</b>ing](00-architecture-basics.md#caching-patterns); <b>Bedr</b>ock, <b>SageM</b>aker <b>Artif</b>icial <b>Intell</b>igence [AI]).

**Task 3.2 Data transfer and network**: 3.2.1 <b>cont</b>ent <b>deli</b>very, <b>ori</b>gin <b>selec</b>tion, <b>cach</b>ing, <b>fail</b>over (<b>Cloud</b>Front, <b>Ori</b>gin <b>Shi</b>eld) · 3.2.2 <b>priv</b>ate <b>connec</b>tivity, <b>Regi</b>onal <b>patt</b>erns, <b>int</b>er-AZ/<b>Reg</b>ion <b>strat</b>egies (<b>Virt</b>ual <b>Priv</b>ate <b>Clo</b>ud [VPC] <b>endpo</b>ints, <b>Netw</b>ork <b>Addr</b>ess <b>Transl</b>ation [NAT] <b>gate</b>ways, AZ-<b>awa</b>re) · 3.2.3 <b>co</b>st-<b>awa</b>re <b>mul</b>ti-<b>Reg</b>ion <b>replic</b>ation (<b>Sim</b>ple <b>Stor</b>age <b>Serv</b>ice [S3] <b>Cro</b>ss-<b>Reg</b>ion <b>Replic</b>ation [CRR], <b>Dyna</b>moDB <b>glo</b>bal <b>tab</b>les) · 3.2.4 <b>co</b>st-<b>effec</b>tive <b>netw</b>orks (<b>Tran</b>sit <b>Gate</b>way [TGW] <b>proce</b>ssing <b>char</b>ges, <b>Privat</b>eLink <b>pric</b>ing) · 3.2.5 AI/ML <b>da</b>ta <b>tran</b>sfer (<b>cro</b>ss-<b>Reg</b>ion <b>infer</b>ence <b>rout</b>ing).

**Task 3.3 Allocation and visibility**: 3.3.1 <b>tagg</b>ing <b>f</b>or <b>alloc</b>ation · 3.3.2 <b>repor</b>ting (<b>Co</b>st <b>Expl</b>orer, <b>Co</b>st <b>a</b>nd <b>Usa</b>ge <b>Rep</b>ort [CUR]) · 3.3.3 <b>pol</b>icy-<b>bas</b>ed <b>t</b>ag <b>enforc</b>ement (<b>Serv</b>ice <b>Cont</b>rol <b>Poli</b>cies [SCPs], <b>Con</b>fig <b>rul</b>es, <b>t</b>ag <b>poli</b>cies) · 3.3.4 <b>charg</b>eback/<b>show</b>back (<b>co</b>st <b>categ</b>ories, <b>spl</b>it <b>co</b>st <b>alloc</b>ation, <b>Bedr</b>ock <b>tok</b>en <b>usa</b>ge) · 3.3.5 <b>monit</b>oring/<b>aler</b>ting (<b>Budg</b>ets, <b>Co</b>st <b>Anom</b>aly <b>Detec</b>tion).

**Task 3.4 Storage and database**: 3.4.1 <b>tier</b>ing <b>a</b>nd <b>lifec</b>ycle (S3 <b>Intell</b>igent-<b>Tier</b>ing, <b>Lifec</b>ycle, <b>Glac</b>ier, <b>Elas</b>tic <b>Fi</b>le <b>Sys</b>tem [EFS] <b>lifec</b>ycle) · 3.4.2 <b>blo</b>ck <b>stor</b>age (gp3, gp2, <b>Provis</b>ioned <b>Inp</b>ut/<b>Out</b>put <b>Opera</b>tions <b>P</b>er <b>Sec</b>ond [IOPS]) · 3.4.3 <b>data</b>base <b>capa</b>city <b>mod</b>es <b>a</b>nd <b>reserv</b>ations (<b>Dyna</b>moDB <b>mod</b>es, <b>Relat</b>ional <b>Data</b>base <b>Serv</b>ice [RDS] <b>rese</b>rved, <b>Aur</b>ora <b>Serve</b>rless, <b>I</b>/<b>O</b>-<b>Optim</b>ized, <b>Data</b>base <b>Savi</b>ngs <b>Pla</b>ns) · 3.4.4 <b>co</b>st-<b>optim</b>ized <b>bac</b>kup/DR <b>reten</b>tion (<b>Ama</b>zon <b>W</b>eb <b>Serv</b>ices [AWS] <b>Bac</b>kup, <b>Da</b>ta <b>Lifec</b>ycle <b>Mana</b>ger [DLM]) · 3.4.5 <b>co</b>st-<b>effec</b>tive <b>observa</b>bility (<b>l</b>og <b>filte</b>ring, <b>met</b>ric <b>aggreg</b>ation, <b>reten</b>tion).

---

## Task 3.1: Architectures based on pricing models

### Purchase options (skill 3.1.1) `[also: SAA]`

| <b>Opt</b>ion | <b>Disc</b>ount | <b>Commi</b>tment / <b>flexib</b>ility | <b>Be</b>st <b>f</b>or |
|---|---|---|---|
| **On-Demand** | — | <b>No</b>ne | <b>Spi</b>ky, <b>sho</b>rt-<b>te</b>rm, <b>unkn</b>own |
| **Compute Savings Plans** | <b>u</b>p <b>t</b>o ~66% | $/<b>h</b> <b>f</b>or 1 <b>o</b>r 3 <b>yea</b>rs; <b>a</b>ny <b>fam</b>ily/<b>si</b>ze/<b>Reg</b>ion/<b>Opera</b>ting <b>Sys</b>tem (OS), **Fargate, Lambda** | <b>Ste</b>ady <b>spe</b>nd <b>wi</b>th <b>chan</b>ging <b>comp</b>ute |
| **Elastic Compute Cloud (EC2) Instance Savings Plans** | <b>u</b>p <b>t</b>o ~72% | <b>O</b>ne <b>fam</b>ily <b>i</b>n <b>o</b>ne <b>Reg</b>ion | <b>Sta</b>ble <b>fam</b>ily |
| **SageMaker Savings Plans** | <b>u</b>p <b>t</b>o ~64% | <b>SageM</b>aker <b>usa</b>ge (<b>trai</b>ning, <b>infer</b>ence, <b>noteb</b>ooks) | <b>Mach</b>ine <b>Lear</b>ning (ML) <b>platf</b>orms |
| **Database Savings Plans** | <b>Commi</b>tment-<b>bas</b>ed <b>disc</b>ount | $/<b>h</b> <b>commi</b>tment <b>acr</b>oss <b>mana</b>ged <b>data</b>base <b>serv</b>ices | <b>Ste</b>ady <b>data</b>base <b>spe</b>nd <b>wi</b>th <b>eng</b>ine/<b>si</b>ze <b>chan</b>ges |
| **Standard RIs / Convertible RIs** | <b>u</b>p <b>t</b>o 72% / 66% | <b>Spec</b>ific <b>attri</b>butes (<b>Stan</b>dard <b>c</b>an <b>b</b>e <b>so</b>ld <b>o</b>n <b>Market</b>place); <b>Conver</b>tible <b>exchan</b>geable; **zonal RIs reserve capacity** | <b>Fix</b>ed <b>fle</b>ets; <b>capa</b>city <b>nee</b>ds |
| **Reserved DB instances / reserved nodes / reserved capacity** | <b>Lar</b>ge | RDS, <b>Aur</b>ora, <b>Reds</b>hift, <b>Elasti</b>Cache, <b>OpenS</b>earch, <b>Dyna</b>moDB <b>rese</b>rved <b>capa</b>city | <b>Ste</b>ady <b>datab</b>ases |
| **Spot Instances** | <b>u</b>p <b>t</b>o 90% | <b>Interru</b>ptible (2-<b>m</b>in <b>not</b>ice) | [<b>State</b>less](00-architecture-basics.md#stateless-vs-stateful), <b>bat</b>ch, CI, <b>conta</b>iners, <b>b</b>ig <b>da</b>ta |
| **On-Demand Capacity Reservations** / **Capacity Blocks for ML** | — | <b>Rese</b>rve <b>capa</b>city (<b>comb</b>ine <b>wi</b>th <b>Savi</b>ngs <b>Pla</b>ns <b>f</b>or <b>disc</b>ount) | <b>Guara</b>nteed <b>capa</b>city (<b>Disa</b>ster <b>Reco</b>very [DR], <b>eve</b>nts, <b>Grap</b>hics <b>Proce</b>ssing <b>Un</b>it [GPU] <b>trai</b>ning) |
| **Provisioned capacity** (<b>Dyna</b>moDB, <b>Kine</b>sis <b>sha</b>rds, <b>Bedr</b>ock [<b>Provis</b>ioned <b>Throu</b>ghput](00-architecture-basics.md#foundation-models-and-inference), <b>Aur</b>ora <b>provis</b>ioned) | <b>v</b>s <b>o</b>n-<b>dem</b>and | <b>P</b>ay <b>f</b>or <b>s</b>et <b>capa</b>city | <b>Predic</b>table <b>ste</b>ady <b>lo</b>ad |

- **Strategy**: <b>cov</b>er <b>t</b>he **baseline** <b>wi</b>th <b>Savi</b>ngs <b>Pla</b>ns/RIs (<b>u</b>se <b>Co</b>st <b>Expl</b>orer <b>recommen</b>dations, <b>cove</b>rage/<b>utiliz</b>ation <b>repo</b>rts), <b>bur</b>st <b>wi</b>th <b>O</b>n-<b>Dem</b>and, <b>interru</b>ptible <b>par</b>ts <b>o</b>n <b>Sp</b>ot (<b>mix</b>ed <b>insta</b>nces <b>poli</b>cies, <b>Sp</b>ot <b>Fle</b>et/EC2 <b>Fle</b>et, <b>pri</b>ce-<b>capa</b>city-<b>optim</b>ized), <b>rev</b>iew <b>commit</b>ments <b>centr</b>ally <b>i</b>n <b>t</b>he <b>manag</b>ement <b>acco</b>unt (<b>sha</b>red <b>acr</b>oss <b>t</b>he <b>o</b>rg).
- **Exam triggers:** "<b>ste</b>ady <b>comp</b>ute <b>th</b>at <b>wi</b>ll <b>mo</b>ve <b>fr</b>om EC2 <b>t</b>o <b>Farg</b>ate <b>a</b>nd <b>Lam</b>bda" → **Compute Savings Plans**. "<b>Guara</b>nteed GPU <b>capa</b>city <b>f</b>or <b>a</b> 2-<b>we</b>ek <b>trai</b>ning <b>j</b>ob" → **Capacity Blocks for ML**. "<b>Ste</b>ady RDS <b>th</b>at <b>mig</b>ht <b>cha</b>nge <b>engi</b>nes" → **Database Savings Plans** (<b>v</b>s <b>rese</b>rved <b>insta</b>nces <b>ti</b>ed <b>t</b>o <b>eng</b>ine/<b>cla</b>ss).

### Cost-optimized architecture choices (skill 3.1.2) `[also: SAA, DVA]`

- **Graviton** (ARM) EC2, RDS/<b>Aur</b>ora, <b>Elasti</b>Cache, <b>OpenS</b>earch, <b>Lam</b>bda (arm64), <b>Farg</b>ate: ~20–40% <b>bet</b>ter <b>pri</b>ce-<b>perfor</b>mance.
- **Step Functions Standard vs Express**: <b>Stan</b>dard <b>bil</b>led **per state transition** (<b>go</b>od <b>f</b>or <b>lo</b>ng-<b>runn</b>ing, <b>l</b>ow-<b>vol</b>ume, <b>audit</b>able); <b>Expr</b>ess <b>bil</b>led **per request + duration/memory** (<b>mu</b>ch <b>chea</b>per <b>f</b>or <b>hi</b>gh-<b>vol</b>ume, <b>sho</b>rt <b>workf</b>lows). <b>U</b>se <b>Expr</b>ess (<b>o</b>r <b>nes</b>ted <b>Expr</b>ess <b>wit</b>hin <b>Stan</b>dard) <b>f</b>or <b>hi</b>gh-<b>frequ</b>ency <b>proce</b>ssing.
- **Lambda**: <b>rig</b>ht-<b>si</b>ze <b>mem</b>ory (<b>Pow</b>er <b>Tun</b>ing), arm64, <b>avo</b>id <b>id</b>le <b>wai</b>ts (<b>u</b>se <b>St</b>ep <b>Funct</b>ions <b>wai</b>ts <b>o</b>r [<b>dura</b>ble <b>funct</b>ions](00-architecture-basics.md#durable-execution) <b>th</b>at <b>susp</b>end <b>with</b>out <b>comp</b>ute <b>char</b>ges), <b>bat</b>ch <b>eve</b>nt <b>proce</b>ssing, <b>provis</b>ioned <b>concur</b>rency <b>on</b>ly <b>whe</b>re <b>nee</b>ded; <b>f</b>or <b>ste</b>ady <b>ve</b>ry <b>hi</b>gh <b>throu</b>ghput <b>comp</b>are <b>wi</b>th <b>Farg</b>ate/EC2.
- **Serverless vs containers vs EC2**: <b>serve</b>rless <b>f</b>or <b>spi</b>ky/<b>l</b>ow <b>utiliz</b>ation; <b>conta</b>iners/EC2 <b>wi</b>th <b>Savi</b>ngs <b>Pla</b>ns <b>f</b>or <b>ste</b>ady <b>hi</b>gh <b>utiliz</b>ation.
- **Managed services** <b>red</b>uce <b>o</b>ps <b>co</b>st (TCO) <b>ev</b>en <b>i</b>f <b>un</b>it <b>pri</b>ce <b>hig</b>her.
- **Exam triggers:** "<b>mill</b>ions <b>o</b>f <b>sho</b>rt <b>work</b>flow <b>execu</b>tions <b>p</b>er <b>d</b>ay <b>a</b>re <b>expen</b>sive <b>i</b>n <b>Stan</b>dard" → **Express Workflows**. "<b>Red</b>uce <b>comp</b>ute <b>co</b>st <b>wi</b>th <b>n</b>o <b>a</b>pp <b>chan</b>ges <b>o</b>n <b>suppo</b>rted <b>runt</b>imes" → **Graviton/arm64**.

### Rightsizing and scaling (skill 3.1.3) `[also: SOA]`

- **AWS Compute Optimizer** (EC2, <b>Au</b>to <b>Scal</b>ing <b>gro</b>ups [ASGs], <b>Elas</b>tic <b>Blo</b>ck <b>Sto</b>re [EBS], <b>Lam</b>bda, <b>Elas</b>tic <b>Conta</b>iner <b>Serv</b>ice [ECS] <b>o</b>n <b>Farg</b>ate, RDS/<b>Aur</b>ora, <b>lice</b>nses, <b>id</b>le <b>resou</b>rces; <b>o</b>rg-<b>wi</b>de; <b>enha</b>nced <b>metr</b>ics), <b>Co</b>st <b>Expl</b>orer <b>rights</b>izing, <b>Cloud</b>Watch <b>age</b>nt <b>mem</b>ory <b>metr</b>ics.
- **Scaling**: <b>tar</b>get <b>trac</b>king, <b>st</b>ep, **scheduled** (<b>busi</b>ness <b>hou</b>rs; <b>sca</b>le <b>d</b>ev <b>t</b>o <b>ze</b>ro <b>nig</b>hts/<b>week</b>ends), **predictive scaling**, <b>wa</b>rm <b>poo</b>ls; ECS/EKS <b>autosc</b>aling (<b>Karpe</b>nter <b>consoli</b>dation), **Fargate Spot** <b>f</b>or <b>interru</b>ptible <b>tas</b>ks (<b>u</b>p <b>t</b>o ~70% <b>o</b>ff), <b>Sp</b>ot <b>i</b>n ASGs <b>wi</b>th <b>capa</b>city <b>rebala</b>ncing, <b>Inst</b>ance <b>Sched</b>uler <b>f</b>or <b>n</b>on-<b>pr</b>od.
- **Exam triggers:** "<b>d</b>ev <b>enviro</b>nments <b>id</b>le <b>outs</b>ide <b>busi</b>ness <b>hou</b>rs" → **scheduled scaling/stop**. "<b>Interru</b>ptible <b>conta</b>iner <b>bat</b>ch <b>jo</b>bs" → **Fargate Spot**.

### AI/ML cost optimization (skill 3.1.4) `[also: AIP, MLA]`

- **Bedrock service tiers/options**: <b>o</b>n-<b>dem</b>and (<b>p</b>ay <b>p</b>er <b>tok</b>en), **Provisioned Throughput** (<b>ste</b>ady <b>hi</b>gh <b>vol</b>ume/<b>cus</b>tom <b>mod</b>els), **batch inference** (~50% <b>chea</b>per <b>f</b>or <b>asynch</b>ronous <b>jo</b>bs), **latency-optimized** <b>v</b>s <b>stan</b>dard <b>infer</b>ence, **service tiers** <b>f</b>or <b>diffe</b>rent <b>prio</b>rity/<b>pri</b>ce <b>tra</b>de-<b>of</b>fs <b>whe</b>re <b>offe</b>red, <b>smal</b>ler/<b>chea</b>per <b>mod</b>els (**Intelligent Prompt Routing**, <b>mod</b>el <b>distil</b>lation), **prompt caching** (<b>reu</b>se <b>lo</b>ng <b>sta</b>tic <b>cont</b>ext), <b>conc</b>ise <b>prom</b>pts/<b>outp</b>uts (`maxTokens`), <b>reran</b>king <b>t</b>o <b>red</b>uce <b>cont</b>ext, **semantic caching** (<b>Elasti</b>Cache/<b>Memo</b>ryDB/<b>OpenS</b>earch <b>vec</b>tor <b>cac</b>he <b>o</b>f <b>pri</b>or <b>answ</b>ers), <b>applic</b>ation <b>infer</b>ence <b>prof</b>iles <b>f</b>or <b>co</b>st <b>trac</b>king.
- **SageMaker AI**: **Savings Plans**, **Managed Spot Training** (<b>checkp</b>oints), <b>rig</b>ht <b>inst</b>ance <b>fami</b>lies (**Inferentia/Trainium**, <b>Grav</b>iton CPUs), **serverless/async inference with scale to zero**, **multi-model endpoints/inference components** <b>t</b>o <b>sha</b>re <b>hard</b>ware, **batch transform** <b>f</b>or <b>offl</b>ine, <b>au</b>to <b>scal</b>ing, <b>quanti</b>zation/<b>compil</b>ation, <b>st</b>op <b>id</b>le <b>noteb</b>ooks/<b>Stu</b>dio <b>ap</b>ps, <b>Trai</b>ning <b>Pla</b>ns <b>f</b>or <b>rese</b>rved <b>capa</b>city.
- **Batching**: <b>bat</b>ch <b>infer</b>ence <b>jo</b>bs, <b>mic</b>ro-<b>batc</b>hing <b>requ</b>ests, <b>Lam</b>bda <b>eve</b>nt <b>batc</b>hing, <b>embed</b>ding <b>docum</b>ents <b>i</b>n <b>batc</b>hes.
- **Exam triggers:** "<b>nigh</b>tly <b>summari</b>zation <b>o</b>f 2 <b>mill</b>ion <b>docum</b>ents <b>chea</b>ply" → **Bedrock batch inference**. "<b>Ma</b>ny <b>l</b>ow-<b>traf</b>fic <b>cus</b>tom <b>mod</b>els" → **Multi-Model Endpoint (MME)/inference components with scale to zero**. "<b>Repe</b>ated <b>simi</b>lar <b>quest</b>ions" → **semantic caching**.

---

## Task 3.2: Data transfer and network costs

### Content delivery and caching (skill 3.2.1) `[also: SAA]`

- **CloudFront**: S3/ALB <b>orig</b>ins (S3→<b>Cloud</b>Front <b>tran</b>sfer <b>fr</b>ee; <b>Cloud</b>Front <b>egr</b>ess <b>chea</b>per <b>th</b>an <b>dir</b>ect), **cache policies** (<b>mini</b>mal <b>cac</b>he <b>ke</b>ys → <b>hig</b>her <b>h</b>it <b>rat</b>io), <b>lo</b>ng TTLs + <b>versi</b>oned <b>ass</b>ets, <b>compre</b>ssion, **Origin Shield** (<b>cent</b>ral <b>regi</b>onal <b>cac</b>he <b>lay</b>er <b>th</b>at <b>colla</b>pses <b>requ</b>ests <b>t</b>o <b>ori</b>gin: <b>few</b>er <b>ori</b>gin <b>fetc</b>hes/<b>low</b>er <b>ori</b>gin <b>lo</b>ad, <b>espec</b>ially <b>f</b>or <b>mul</b>ti-<b>Reg</b>ion <b>o</b>r <b>li</b>ve <b>vid</b>eo), **origin groups** <b>f</b>or <b>fail</b>over, **price classes** <b>t</b>o <b>excl</b>ude <b>expen</b>sive <b>ed</b>ge <b>regi</b>ons, **CloudFront Security Savings Bundle** (<b>commi</b>tment <b>disc</b>ount), <b>Lam</b>bda@Edge <b>v</b>s <b>Cloud</b>Front <b>Funct</b>ions (<b>co</b>st), VPC <b>orig</b>ins (<b>n</b>o <b>pub</b>lic <b>Applic</b>ation <b>Lo</b>ad <b>Bala</b>ncer [ALB]).
- **Origin selection**: S3 <b>f</b>or <b>sta</b>tic, ALB/API <b>Gate</b>way <b>f</b>or <b>dyna</b>mic, <b>MediaP</b>ackage/<b>Media</b>Store <b>f</b>or <b>vid</b>eo, <b>mul</b>ti-<b>ori</b>gin <b>behav</b>iors.
- **Exam triggers:** "<b>red</b>uce <b>ori</b>gin <b>lo</b>ad <b>fr</b>om <b>ma</b>ny <b>ed</b>ge <b>locat</b>ions" → **Origin Shield**. "<b>C</b>ut <b>egr</b>ess <b>co</b>st <b>o</b>f <b>serv</b>ing S3 <b>ass</b>ets <b>glob</b>ally" → **CloudFront**.

### Private connectivity and AZ/Region traffic patterns (skill 3.2.2) `[also: SAA, ANS]`

- **VPC endpoints**: **gateway endpoints** <b>f</b>or S3/<b>Dyna</b>moDB (<b>fr</b>ee; <b>rem</b>ove NAT <b>proce</b>ssing <b>char</b>ges), **interface endpoints** (<b>hou</b>rly + <b>p</b>er-GB; <b>chea</b>per <b>th</b>an NAT <b>p</b>er GB <b>f</b>or <b>hea</b>vy AWS <b>Applic</b>ation <b>Progra</b>mming <b>Inter</b>face [API] <b>traf</b>fic; <b>centr</b>alize <b>sha</b>red <b>inter</b>face <b>endpo</b>ints <b>i</b>n <b>a</b> [<b>h</b>ub](00-architecture-basics.md#hub-and-spoke) VPC <b>wi</b>th <b>Rou</b>te 53 <b>priv</b>ate <b>zon</b>es <b>t</b>o <b>red</b>uce <b>cou</b>nt—<b>wat</b>ch TGW <b>proce</b>ssing <b>char</b>ges).
- **NAT gateways**: <b>p</b>er-AZ <b>f</b>or <b>Hi</b>gh <b>Availa</b>bility (HA) <b>a</b>nd <b>t</b>o <b>avo</b>id <b>cro</b>ss-AZ <b>char</b>ges; **centralized egress VPC** <b>v</b>ia TGW <b>redu</b>ces NAT <b>cou</b>nt <b>b</b>ut <b>ad</b>ds TGW <b>p</b>er-GB <b>proce</b>ssing; [<b>Inte</b>rnet <b>Prot</b>ocol <b>vers</b>ion 6 [IPv6]](00-architecture-basics.md#dual-stack-and-ipv6) + <b>egr</b>ess-<b>on</b>ly <b>Inte</b>rnet <b>Gate</b>way (IGW) <b>avo</b>ids NAT <b>char</b>ges.
- **AZ-aware architectures**: <b>ke</b>ep <b>cha</b>tty <b>traf</b>fic <b>wit</b>hin <b>t</b>he <b>sa</b>me <b>Availa</b>bility <b>Zo</b>ne [AZ] (AZ-<b>affi</b>nity <b>rout</b>ing: ALB <b>cro</b>ss-<b>zo</b>ne <b>o</b>ff <b>whe</b>re <b>approp</b>riate, <b>Netw</b>ork <b>Lo</b>ad <b>Bala</b>ncer [NLB] <b>cro</b>ss-<b>zo</b>ne <b>o</b>ff <b>b</b>y <b>defa</b>ult (<b>cro</b>ss-<b>zo</b>ne <b>char</b>ged), <b>Kaf</b>ka **rack awareness** / <b>Mana</b>ged <b>Strea</b>ming <b>f</b>or <b>Apa</b>che <b>Kaf</b>ka [MSK] <b>foll</b>ower <b>fetc</b>hing, <b>Elasti</b>Cache <b>rea</b>ds <b>fr</b>om <b>sa</b>me-AZ <b>repl</b>icas, <b>Elas</b>tic <b>Kuber</b>netes <b>Serv</b>ice [EKS] **topology-aware routing**), <b>priv</b>ate IP <b>addre</b>sses (IPs) <b>inst</b>ead <b>o</b>f <b>pub</b>lic/<b>Elas</b>tic IP <b>addre</b>sses (EIPs).
- **Regional patterns**: <b>proc</b>ess <b>da</b>ta <b>i</b>n <b>t</b>he <b>Reg</b>ion <b>whe</b>re <b>i</b>t <b>liv</b>es; <b>avo</b>id <b>unnece</b>ssary <b>cro</b>ss-<b>Reg</b>ion <b>replic</b>ation; <b>u</b>se <b>Dir</b>ect <b>Conn</b>ect <b>f</b>or <b>lar</b>ge <b>o</b>n-<b>pr</b>em <b>trans</b>fers (<b>low</b>er <b>egr</b>ess <b>ra</b>te).
- **Exam triggers:** "NAT <b>gate</b>way <b>cos</b>ts <b>fr</b>om S3 <b>downl</b>oads" → **S3 gateway endpoint**. "<b>Hi</b>gh <b>cro</b>ss-AZ <b>char</b>ges <b>betw</b>een <b>Kaf</b>ka <b>clie</b>nts <b>a</b>nd <b>brok</b>ers" → **MSK follower fetching (rack-aware consumers)**.

### Cost-aware multi-Region replication (skill 3.2.3) `[also: SAA]`

- **S3 CRR**: <b>repli</b>cate <b>on</b>ly <b>nee</b>ded <b>pref</b>ixes/<b>ta</b>gs (<b>filt</b>ers), <b>cho</b>ose <b>chea</b>per <b>destin</b>ation <b>stor</b>age <b>cla</b>ss (<b>e</b>.g., <b>Stan</b>dard-IA/<b>Glac</b>ier <b>f</b>or DR <b>cop</b>ies), <b>Replic</b>ation <b>Ti</b>me <b>Cont</b>rol (RTC) <b>on</b>ly <b>wh</b>en <b>Serv</b>ice <b>Lev</b>el <b>Agree</b>ment (SLA) <b>requ</b>ired (<b>ext</b>ra <b>co</b>st), <b>avo</b>id <b>replic</b>ating <b>del</b>ete <b>mark</b>ers <b>i</b>f <b>n</b>ot <b>nee</b>ded, <b>bat</b>ch <b>replic</b>ation <b>f</b>or <b>exis</b>ting <b>obje</b>cts <b>a</b>s <b>o</b>ne-<b>o</b>ff.
- **DynamoDB global tables**: <b>repli</b>cated <b>wri</b>te <b>capa</b>city (<b>rW</b>CU) <b>i</b>n <b>eve</b>ry <b>repl</b>ica <b>Reg</b>ion → <b>repli</b>cate <b>on</b>ly <b>tab</b>les <b>th</b>at <b>ne</b>ed <b>mul</b>ti-<b>Reg</b>ion; <b>cons</b>ider <b>o</b>n-<b>dem</b>and <b>v</b>s <b>provis</b>ioned <b>p</b>er <b>Reg</b>ion; <b>Ti</b>me <b>T</b>o <b>Li</b>ve (TTL) <b>dele</b>tes <b>repli</b>cate (<b>fr</b>ee <b>dele</b>tes); <b>altern</b>atives: <b>exp</b>ort/<b>bac</b>kup <b>cop</b>ies <b>f</b>or DR (<b>chea</b>per, <b>hig</b>her [<b>Reco</b>very <b>Poi</b>nt <b>Objec</b>tive [RPO]](00-architecture-basics.md#rpo-and-rto)).
- **Aurora Global Database** (<b>repli</b>cated <b>I</b>/<b>O</b> <b>a</b>nd <b>stor</b>age <b>cos</b>ts <b>p</b>er <b>secon</b>dary) <b>v</b>s <b>cro</b>ss-<b>Reg</b>ion <b>snap</b>shot <b>cop</b>ies <b>f</b>or <b>bac</b>kup-<b>a</b>nd-<b>rest</b>ore DR.
- **Exam triggers:** "DR <b>co</b>py <b>o</b>f S3 <b>da</b>ta <b>a</b>t <b>mini</b>mal <b>co</b>st, RPO <b>hou</b>rs" → **CRR to Glacier/IA class or AWS Backup copies** <b>rat</b>her <b>th</b>an RTC <b>t</b>o <b>Stan</b>dard.

### Cost-effective network architectures (skill 3.2.4) `[also: ANS]`

| <b>Compo</b>nent | <b>Pric</b>ing | <b>Co</b>st <b>ti</b>ps |
|---|---|---|
| **Transit Gateway** | <b>P</b>er <b>attac</b>hment-<b>ho</b>ur + **per-GB data processing** | <b>U</b>se **peering** <b>f</b>or <b>hi</b>gh-<b>vol</b>ume VPC <b>pai</b>rs (<b>n</b>o <b>proce</b>ssing <b>f</b>ee), <b>avo</b>id <b>hairpi</b>nning <b>thro</b>ugh TGW, <b>consol</b>idate <b>attach</b>ments (VPC <b>shar</b>ing) |
| **VPC peering** | <b>N</b>o <b>hou</b>rly; <b>da</b>ta <b>tran</b>sfer <b>on</b>ly (<b>sa</b>me-AZ <b>fr</b>ee) | <b>Be</b>st <b>f</b>or <b>f</b>ew <b>hea</b>vy <b>flo</b>ws |
| **PrivateLink** | <b>Inter</b>face <b>endp</b>oint <b>p</b>er AZ-<b>ho</b>ur + <b>p</b>er-GB (<b>prov</b>ider <b>pa</b>ys NLB) | <b>Sha</b>re <b>endpo</b>ints <b>centr</b>ally; <b>pre</b>fer <b>gate</b>way <b>endpo</b>ints <b>f</b>or S3/<b>Dyna</b>moDB |
| **NAT gateway** | <b>P</b>er <b>ho</b>ur + <b>p</b>er-GB <b>proce</b>ssed | <b>Endpo</b>ints, IPv6, <b>p</b>er-AZ <b>place</b>ment |
| **Cloud WAN** | <b>Co</b>re <b>netw</b>ork <b>ed</b>ge <b>hou</b>rs + <b>attach</b>ments + <b>da</b>ta | <b>Glo</b>bal <b>pol</b>icy <b>simpl</b>icity <b>v</b>s <b>co</b>st |
| **Direct Connect** | <b>Po</b>rt <b>hou</b>rs + <b>low</b>er <b>da</b>ta-<b>o</b>ut <b>ra</b>te | <b>Lar</b>ge <b>ste</b>ady <b>tran</b>sfer <b>volu</b>mes |
| **Virtual Private Network (VPN)** | <b>P</b>er <b>conne</b>ction-<b>ho</b>ur + <b>da</b>ta <b>o</b>ut | <b>L</b>ow <b>vol</b>ume/<b>bac</b>kup |
| **Global Accelerator** | <b>Hou</b>rly + <b>da</b>ta <b>tran</b>sfer <b>prem</b>ium | <b>On</b>ly <b>wh</b>en <b>sta</b>tic IPs/<b>fail</b>over <b>nee</b>ded |

- **Exam triggers:** "<b>t</b>wo <b>Virt</b>ual <b>Priv</b>ate <b>Clo</b>uds (VPCs) <b>exch</b>ange 100 TB/<b>mon</b>th <b>thro</b>ugh TGW; <b>red</b>uce <b>co</b>st" → **VPC peering** <b>f</b>or <b>th</b>at <b>pa</b>ir. "<b>Hund</b>reds <b>o</b>f VPCs <b>ne</b>ed S3 <b>priva</b>tely" → **gateway endpoints per VPC (free)**.

### AI/ML data transfer costs (skill 3.2.5)

- **Cross-Region inference routing** (<b>Bedr</b>ock <b>infer</b>ence <b>prof</b>iles) <b>distri</b>butes <b>requ</b>ests <b>acr</b>oss <b>Regi</b>ons <b>wit</b>hin <b>a</b> <b>geogr</b>aphy <b>f</b>or <b>throu</b>ghput **without extra charge for the routing itself** (<b>bil</b>led <b>a</b>t <b>sou</b>rce <b>Reg</b>ion <b>pric</b>ing), <b>avoi</b>ding <b>ov</b>er-<b>provis</b>ioning; <b>ke</b>ep <b>da</b>ta <b>a</b>nd <b>mod</b>els <b>c</b>o-<b>loca</b>ted (<b>trai</b>ning <b>da</b>ta <b>i</b>n <b>t</b>he <b>trai</b>ning <b>Reg</b>ion; <b>vec</b>tor <b>sto</b>res <b>ne</b>ar <b>ap</b>ps), <b>u</b>se <b>Privat</b>eLink <b>endpo</b>ints <b>f</b>or <b>Bedr</b>ock (<b>avo</b>id NAT), <b>comp</b>ress <b>payl</b>oads, <b>cac</b>he <b>embed</b>dings/<b>resu</b>lts, <b>bat</b>ch <b>trans</b>fers, <b>avo</b>id <b>repea</b>tedly <b>downlo</b>ading <b>mod</b>els (<b>SageM</b>aker <b>Fa</b>st <b>Mod</b>el <b>Loa</b>der/<b>conta</b>iner <b>cach</b>ing; <b>Elas</b>tic <b>Conta</b>iner <b>Regi</b>stry [ECR] <b>pu</b>ll-<b>thro</b>ugh <b>a</b>nd <b>sa</b>me-<b>Reg</b>ion <b>replic</b>ation).
- **Exam triggers:** "<b>throt</b>tling <b>a</b>t <b>pe</b>ak; <b>avo</b>id <b>buy</b>ing <b>ext</b>ra <b>provis</b>ioned <b>capa</b>city" → **cross-Region inference profile**. "NAT <b>cos</b>ts <b>fr</b>om <b>Bedr</b>ock <b>cal</b>ls <b>i</b>n <b>priv</b>ate <b>subn</b>ets" → **Bedrock interface endpoint**.

---

## Task 3.3: Cost allocation and visibility

### Tagging strategies (skill 3.3.1) `[also: SCS]`

- <b>Stan</b>dard <b>ke</b>ys: `CostCenter`, `BusinessUnit`, `Project`, `Environment`, `Application`, `Owner`, `Tenant`; **activate** <b>us</b>er-<b>defi</b>ned <b>a</b>nd AWS-<b>gener</b>ated **cost allocation tags** (<b>n</b>ot <b>retroa</b>ctive); <b>t</b>ag <b>a</b>t <b>crea</b>tion <b>v</b>ia [<b>Infrast</b>ructure <b>a</b>s <b>Co</b>de [<b>I</b>aC]](00-architecture-basics.md#infrastructure-as-code-and-policy-as-code) <b>defa</b>ult <b>ta</b>gs; <b>acco</b>unt <b>struc</b>ture <b>a</b>s <b>a</b> <b>prim</b>ary <b>alloc</b>ation <b>dimen</b>sion (<b>o</b>ne <b>work</b>load <b>p</b>er <b>acco</b>unt <b>simpl</b>ifies <b>co</b>st <b>attrib</b>ution).

### Cost reporting and analytics (skill 3.3.2) `[also: SAA]`

- **AWS Cost Explorer** (<b>tre</b>nds, <b>forec</b>asts, <b>filt</b>ers/<b>grou</b>ping <b>b</b>y <b>t</b>ag/<b>acco</b>unt/<b>serv</b>ice/<b>usa</b>ge <b>ty</b>pe, <b>Rese</b>rved <b>Inst</b>ance [RI]/SP <b>recommen</b>dations <b>a</b>nd <b>utiliz</b>ation/<b>cove</b>rage, <b>rights</b>izing), **AWS Cost and Usage Report / CUR 2.0 via Data Exports** (<b>hou</b>rly <b>li</b>ne <b>ite</b>ms, <b>reso</b>urce IDs, <b>ta</b>gs, <b>amort</b>ized <b>cos</b>ts) <b>t</b>o S3 → **Athena**/<b>Quick</b>Sight <b>dashb</b>oards (**Cloud Intelligence Dashboards**), **FinOps Open Cost and Usage Specification (FOCUS)** <b>for</b>mat <b>expo</b>rts, AWS <b>Bill</b>ing <b>Condu</b>ctor (<b>p</b>ro <b>for</b>ma <b>rat</b>es), <b>Co</b>st <b>Optimi</b>zation <b>H</b>ub (<b>consol</b>idated <b>recommen</b>dations).

### Policy-based tag enforcement (skill 3.3.3) `[also: SCS]`

- **Tag policies** (<b>allo</b>wed <b>ke</b>ys/<b>val</b>ues, <b>ca</b>se, <b>enfo</b>rce <b>o</b>n <b>reso</b>urce <b>typ</b>es), **SCPs** <b>deny</b>ing <b>cre</b>ate <b>acti</b>ons <b>with</b>out <b>requ</b>ired <b>ta</b>gs (`aws:RequestTag` + `Null` <b>condi</b>tion) <b>a</b>nd <b>deny</b>ing <b>t</b>ag <b>dele</b>tion, **AWS Config `required-tags`** <b>ru</b>le <b>wi</b>th <b>remedi</b>ation, <b>Serv</b>ice <b>Cata</b>log <b>TagOp</b>tions, <b>CloudFo</b>rmation <b>hoo</b>ks/<b>c</b>fn-<b>gua</b>rd <b>che</b>cks.
- **Exam triggers:** "<b>resou</b>rces <b>mu</b>st <b>n</b>ot <b>b</b>e <b>crea</b>ted <b>with</b>out <b>CostC</b>enter <b>t</b>ag" → **Service Control Policy (SCP) with `aws:RequestTag`** (+ <b>t</b>ag <b>pol</b>icy <b>f</b>or <b>allo</b>wed <b>val</b>ues).

### Chargeback and showback (skill 3.3.4)

- **AWS Cost Categories**: <b>rul</b>es <b>grou</b>ping <b>cos</b>ts <b>b</b>y <b>acco</b>unt, <b>t</b>ag, <b>serv</b>ice, <b>cha</b>rge <b>ty</b>pe <b>in</b>to <b>busi</b>ness-<b>defi</b>ned <b>categ</b>ories (<b>tea</b>ms, <b>prod</b>ucts), <b>wi</b>th **split charge rules** (<b>allo</b>cate <b>sha</b>red <b>cos</b>ts <b>li</b>ke <b>supp</b>ort <b>o</b>r <b>netwo</b>rking <b>proport</b>ionally/<b>fix</b>ed).
- **Split cost allocation data**: <b>allo</b>cate <b>sha</b>red **ECS** <b>a</b>nd **EKS** <b>clus</b>ter <b>cos</b>ts <b>t</b>o <b>indiv</b>idual <b>tas</b>ks/<b>po</b>ds (<b>Cent</b>ral <b>Proce</b>ssing <b>Un</b>it [CPU]/<b>mem</b>ory <b>reserv</b>ations/<b>usa</b>ge) <b>i</b>n CUR, <b>f</b>or <b>p</b>er-<b>te</b>am/<b>names</b>pace <b>charg</b>eback.
- **Bedrock token usage monitoring**: **application inference profiles** <b>wi</b>th <b>ta</b>gs <b>p</b>er <b>te</b>am/<b>a</b>pp (<b>cos</b>ts <b>a</b>nd <b>Cloud</b>Watch <b>metr</b>ics <b>p</b>er <b>prof</b>ile), `InputTokenCount`/`OutputTokenCount` <b>metr</b>ics, <b>invoc</b>ation <b>lo</b>gs <b>aggre</b>gated <b>i</b>n <b>Ath</b>ena <b>b</b>y <b>us</b>er/<b>ten</b>ant <b>f</b>or <b>inte</b>rnal <b>bill</b>ing.
- **Billing Conductor** <b>f</b>or <b>cus</b>tom <b>ra</b>te <b>show</b>back; <b>p</b>er-<b>ten</b>ant <b>co</b>st <b>v</b>ia <b>ta</b>gs/<b>metr</b>ics <b>i</b>n <b>Soft</b>ware <b>a</b>s <b>a</b> <b>Serv</b>ice (<b>Sa</b>aS).
- **Exam triggers:** "<b>cha</b>rge <b>ea</b>ch <b>te</b>am <b>f</b>or <b>i</b>ts <b>sha</b>re <b>o</b>f <b>a</b> <b>sha</b>red EKS <b>clus</b>ter" → **split cost allocation data**. "<b>Allo</b>cate <b>sha</b>red <b>netwo</b>rking <b>cos</b>ts <b>acr</b>oss <b>busi</b>ness <b>uni</b>ts" → **Cost Categories split charges**. "<b>Bi</b>ll <b>inte</b>rnal <b>tea</b>ms <b>f</b>or <b>Gen</b>AI <b>usa</b>ge" → **application inference profiles + tags**.

### Cost monitoring and alerting (skill 3.3.5) `[also: SAA]`

- **AWS Budgets**: <b>co</b>st/<b>usa</b>ge/RI/SP <b>budg</b>ets <b>p</b>er <b>acco</b>unt, <b>t</b>ag, <b>co</b>st <b>cate</b>gory; <b>ale</b>rts <b>o</b>n <b>act</b>ual/<b>fore</b>cast <b>thres</b>holds <b>v</b>ia <b>ema</b>il/SNS/<b>ch</b>at; **Budget actions** (<b>app</b>ly <b>Iden</b>tity <b>a</b>nd <b>Acc</b>ess <b>Manag</b>ement [IAM] <b>pol</b>icy/SCP, <b>st</b>op EC2/RDS) <b>f</b>or <b>autom</b>atic [<b>guard</b>rails](00-architecture-basics.md#guardrails).
- **AWS Cost Anomaly Detection**: ML <b>moni</b>tors (<b>b</b>y <b>serv</b>ice, <b>acco</b>unt, <b>co</b>st <b>cate</b>gory, <b>t</b>ag) <b>aler</b>ting <b>o</b>n <b>unus</b>ual <b>spe</b>nd <b>wi</b>th <b>ro</b>ot <b>cau</b>se <b>hin</b>ts; <b>dai</b>ly/<b>wee</b>kly <b>summa</b>ries <b>o</b>r <b>indiv</b>idual <b>ale</b>rts <b>v</b>ia <b>Sim</b>ple <b>Notifi</b>cation <b>Serv</b>ice (SNS).
- **Exam triggers:** "<b>det</b>ect <b>unexp</b>ected <b>spe</b>nd <b>spi</b>kes <b>automat</b>ically" → **Cost Anomaly Detection**. "<b>St</b>op <b>sand</b>box <b>resou</b>rces <b>wh</b>en <b>bud</b>get <b>exce</b>eded" → **Budget actions**.

---

## Task 3.4: Storage and database costs

### Storage tiering and lifecycle (skill 3.4.1) `[also: SAA]`

- **S3 Intelligent-Tiering** (<b>autom</b>atic <b>tie</b>rs: <b>Freq</b>uent, <b>Infre</b>quent (30 <b>da</b>ys), <b>Arch</b>ive <b>Inst</b>ant (90 <b>da</b>ys), <b>opti</b>onal <b>Arch</b>ive <b>Acc</b>ess/<b>De</b>ep <b>Arch</b>ive <b>Acc</b>ess; <b>monit</b>oring <b>f</b>ee <b>p</b>er <b>obj</b>ect ≥ 128 KB; <b>n</b>o <b>retri</b>eval <b>fe</b>es) <b>f</b>or <b>unkn</b>own/<b>chan</b>ging <b>acc</b>ess; **S3 Lifecycle** <b>transi</b>tions (<b>Stan</b>dard → IA (≥ 30 <b>da</b>ys) → <b>Glac</b>ier <b>Inst</b>ant/<b>Flex</b>ible → <b>De</b>ep <b>Arch</b>ive) <b>a</b>nd <b>expira</b>tions, <b>noncu</b>rrent <b>vers</b>ion <b>expir</b>ation, <b>abo</b>rt <b>incom</b>plete <b>multi</b>part <b>uplo</b>ads; **S3 Glacier classes** (<b>Inst</b>ant <b>Retri</b>eval <b>m</b>s; <b>Flex</b>ible <b>minu</b>tes–<b>hou</b>rs; <b>De</b>ep <b>Arch</b>ive 12–48 <b>h</b>; <b>mini</b>mum <b>durat</b>ions 90/90/180 <b>da</b>ys); **S3 Storage Lens** <b>f</b>or <b>optimi</b>zation <b>insi</b>ghts; **EFS lifecycle** (IA, <b>Arch</b>ive), EFS <b>O</b>ne <b>Zo</b>ne <b>f</b>or <b>n</b>on-<b>crit</b>ical; **FSx** <b>Ha</b>rd <b>Di</b>sk <b>Dri</b>ve (HDD)/<b>ded</b>up/ONTAP <b>tier</b>ing.
- **Exam triggers:** "<b>acc</b>ess <b>patt</b>ern <b>unkn</b>own, <b>mini</b>mize <b>manag</b>ement" → **Intelligent-Tiering**. "<b>Compl</b>iance <b>arch</b>ive <b>rar</b>ely <b>re</b>ad" → **Glacier Deep Archive** <b>v</b>ia <b>lifec</b>ycle.

### Block storage optimization (skill 3.4.2) `[also: SAA, SOA]`

- **gp3** (<b>base</b>line 3,000 IOPS/125 <b>M</b>iB/<b>s</b> <b>incl</b>uded; <b>provi</b>sion IOPS/<b>throu</b>ghput <b>indepen</b>dently; ~20% <b>chea</b>per <b>th</b>an gp2) → <b>migr</b>ate gp2 <b>wi</b>th <b>Elas</b>tic <b>Volu</b>mes; **io2 Block Express** <b>on</b>ly <b>f</b>or <b>ve</b>ry <b>hi</b>gh IOPS/<b>durab</b>ility; **st1/sc1** <b>f</b>or <b>throu</b>ghput/<b>co</b>ld; <b>rig</b>ht-<b>si</b>ze <b>volu</b>mes (<b>p</b>ay <b>f</b>or <b>provis</b>ioned), <b>del</b>ete <b>unatt</b>ached <b>volu</b>mes, <b>snap</b>shot <b>arch</b>ive <b>f</b>or <b>lo</b>ng <b>reten</b>tion, <b>u</b>se <b>inst</b>ance <b>sto</b>re <b>f</b>or <b>scra</b>tch.
- **Exam triggers:** "gp2 <b>volu</b>mes <b>ov</b>er-<b>siz</b>ed <b>t</b>o <b>g</b>et IOPS" → **gp3 with provisioned IOPS at smaller size**.

### Database cost optimization (skill 3.4.3) `[also: SAA]`

- **DynamoDB**: **on-demand** (<b>spi</b>ky/<b>unkn</b>own) <b>v</b>s **provisioned + auto scaling** (<b>ste</b>ady) + **reserved capacity**; **Standard-Infrequent Access (Standard-IA) table class** <b>f</b>or <b>co</b>ld <b>tab</b>les; TTL <b>f</b>or <b>fr</b>ee <b>dele</b>tes; <b>avo</b>id <b>sca</b>ns; <b>Dyna</b>moDB <b>Accele</b>rator (DAX) <b>t</b>o <b>red</b>uce <b>Re</b>ad <b>Capa</b>city <b>Uni</b>ts (RCUs).
- **RDS/Aurora**: **reserved DB instances**, **Database Savings Plans**, <b>Grav</b>iton <b>clas</b>ses, <b>rig</b>ht-<b>si</b>ze (<b>Comp</b>ute <b>Optim</b>izer), **Aurora Serverless v2** (<b>sca</b>le <b>wi</b>th <b>dem</b>and, <b>sca</b>le <b>t</b>o <b>ze</b>ro/<b>au</b>to-<b>pau</b>se <b>f</b>or <b>d</b>ev), **Aurora I/O-Optimized** (<b>n</b>o <b>p</b>er-<b>I</b>/<b>O</b> <b>cha</b>rge; <b>cho</b>ose <b>wh</b>en <b>I</b>/<b>O</b> > ~25% <b>o</b>f <b>Aur</b>ora <b>spe</b>nd) <b>v</b>s <b>Stan</b>dard, <b>re</b>ad <b>repl</b>icas <b>on</b>ly <b>wh</b>en <b>nee</b>ded, <b>st</b>op <b>n</b>on-<b>pr</b>od <b>insta</b>nces, <b>stor</b>age <b>autosc</b>aling <b>ca</b>ps, gp3 <b>stor</b>age <b>f</b>or RDS, <b>op</b>en-<b>sou</b>rce <b>engi</b>nes <b>inst</b>ead <b>o</b>f <b>comme</b>rcial <b>lice</b>nses.
- **Redshift**: <b>Serve</b>rless <b>f</b>or <b>interm</b>ittent; <b>rese</b>rved <b>nod</b>es <b>f</b>or <b>ste</b>ady; <b>pau</b>se/<b>res</b>ume <b>provis</b>ioned; <b>Spec</b>trum <b>f</b>or <b>co</b>ld <b>da</b>ta <b>i</b>n S3.
- **Exam triggers:** "<b>Aur</b>ora <b>bi</b>ll <b>domin</b>ated <b>b</b>y <b>I</b>/<b>O</b> <b>char</b>ges" → **Aurora I/O-Optimized**. "<b>D</b>ev <b>datab</b>ases <b>us</b>ed <b>a</b> <b>f</b>ew <b>hou</b>rs <b>a</b> <b>d</b>ay" → **Aurora Serverless v2 with auto-pause**.

### Cost-optimized backup and DR retention (skill 3.4.4) `[also: SOA]`

- **AWS Backup**: <b>pla</b>ns <b>wi</b>th **lifecycle to cold storage** (≥ 90 <b>da</b>ys <b>i</b>n <b>co</b>ld), <b>reten</b>tion <b>alig</b>ned <b>t</b>o <b>pol</b>icy (<b>n</b>ot "<b>fore</b>ver"), <b>cro</b>ss-<b>Reg</b>ion <b>cop</b>ies <b>on</b>ly <b>f</b>or <b>crit</b>ical <b>da</b>ta, **Backup Audit Manager** <b>t</b>o <b>ver</b>ify; **EBS snapshots** <b>a</b>re <b>increm</b>ental; **Data Lifecycle Manager** <b>reten</b>tion <b>cou</b>nts <b>a</b>nd **snapshot archive** <b>f</b>or <b>lo</b>ng-<b>te</b>rm; RDS <b>autom</b>ated <b>back</b>ups <b>v</b>s <b>man</b>ual <b>snaps</b>hots (<b>del</b>ete <b>o</b>ld), <b>expo</b>rts <b>t</b>o S3 <b>Parq</b>uet <b>f</b>or <b>che</b>ap <b>lo</b>ng <b>reten</b>tion; <b>cho</b>ose <b>chea</b>pest DR <b>stra</b>tegy <b>meet</b>ing <b>Reco</b>very <b>Ti</b>me <b>Objec</b>tive (RTO)/RPO (<b>bac</b>kup & <b>rest</b>ore/<b>pil</b>ot <b>lig</b>ht).
- **Exam triggers:** "<b>ke</b>ep <b>mont</b>hly <b>back</b>ups <b>f</b>or 7 <b>yea</b>rs <b>chea</b>ply" → **AWS Backup lifecycle to cold storage** (<b>o</b>r <b>snap</b>shot <b>arch</b>ive).

### Cost-effective observability (skill 3.4.5) `[also: SOA]`

- **Logs**: <b>s</b>et **retention** <b>p</b>er <b>l</b>og <b>gro</b>up, **log filtering** <b>a</b>t <b>t</b>he <b>sou</b>rce (<b>l</b>og <b>lev</b>els, <b>samp</b>ling, <b>dr</b>op <b>noi</b>sy <b>fie</b>lds; <b>Lam</b>bda <b>l</b>og <b>lev</b>el <b>cont</b>rols; <b>Fire</b>Lens <b>filt</b>ers), **CloudWatch Logs Infrequent Access** <b>cla</b>ss <b>f</b>or <b>rar</b>ely <b>quer</b>ied <b>lo</b>gs, <b>exp</b>ort/<b>arch</b>ive <b>t</b>o S3 (<b>Glac</b>ier <b>tie</b>rs) <b>inst</b>ead <b>o</b>f <b>keep</b>ing <b>i</b>n <b>Cloud</b>Watch, <b>subscr</b>iption <b>filt</b>ers <b>on</b>ly <b>f</b>or <b>nee</b>ded <b>da</b>ta, <b>avo</b>id <b>dupli</b>cate <b>inges</b>tion.
- **Metrics**: **aggregate** (<b>embe</b>dded <b>met</b>ric <b>for</b>mat, <b>few</b>er <b>dimen</b>sions; <b>avo</b>id <b>hi</b>gh-<b>cardin</b>ality <b>cus</b>tom <b>metr</b>ics), <b>Metr</b>ics <b>Insi</b>ghts <b>quer</b>ies <b>inst</b>ead <b>o</b>f <b>ma</b>ny <b>ala</b>rms, <b>stan</b>dard <b>v</b>s <b>hi</b>gh <b>resol</b>ution <b>on</b>ly <b>whe</b>re <b>nee</b>ded, <b>compo</b>site <b>ala</b>rms.
- **Traces**: <b>samp</b>ling <b>rul</b>es (<b>X</b>-<b>R</b>ay/<b>OpenTel</b>emetry), <b>Transa</b>ction <b>Sea</b>rch <b>wi</b>th <b>inde</b>xing <b>rat</b>ios.
- **Exam triggers:** "<b>Cloud</b>Watch <b>Lo</b>gs <b>cos</b>ts <b>grow</b>ing; <b>lo</b>gs <b>rar</b>ely <b>re</b>ad <b>aft</b>er 30 <b>da</b>ys" → **retention + export to S3/IA class**. "<b>Cus</b>tom <b>metr</b>ics <b>bi</b>ll <b>hi</b>gh <b>d</b>ue <b>t</b>o <b>p</b>er-<b>us</b>er <b>dimen</b>sions" → **reduce dimensions/aggregate**.

---

## Gotchas and exam traps

- <b>Comp</b>ute SP <b>cov</b>ers **Fargate and Lambda**; EC2 <b>Inst</b>ance SP <b>does</b>n't.
- <b>Zon</b>al RIs/<b>Capa</b>city <b>Reserv</b>ations <b>rese</b>rve <b>capa</b>city; <b>Savi</b>ngs <b>Pla</b>ns <b>don</b>'t.
- **Express Workflows** <b>f</b>or <b>hi</b>gh-<b>vol</b>ume <b>sho</b>rt <b>flo</b>ws.
- **Gateway endpoints** <b>a</b>re <b>fr</b>ee; <b>inter</b>face <b>endpo</b>ints <b>a</b>nd NAT <b>cha</b>rge <b>p</b>er GB.
- **TGW** <b>h</b>as <b>p</b>er-GB <b>proce</b>ssing; <b>peer</b>ing <b>does</b>n't.
- **Origin Shield** <b>redu</b>ces <b>ori</b>gin <b>fetc</b>hes.
- <b>Intell</b>igent-<b>Tier</b>ing: <b>obje</b>cts < 128 KB <b>are</b>n't <b>monit</b>ored/<b>tie</b>red.
- <b>Aur</b>ora **I/O-Optimized** <b>wh</b>en <b>I</b>/<b>O</b> > ~25% <b>o</b>f <b>spe</b>nd.
- **Split cost allocation data** <b>f</b>or ECS/EKS <b>charg</b>eback; **Cost Categories** <b>f</b>or <b>sha</b>red <b>cos</b>ts.
- **Cost Anomaly Detection** <b>f</b>or <b>unexp</b>ected <b>spi</b>kes; **Budgets actions** <b>f</b>or <b>autom</b>atic <b>cont</b>rols.
- <b>Bedr</b>ock <b>bat</b>ch <b>infer</b>ence ~50% <b>chea</b>per; <b>pro</b>mpt <b>cach</b>ing <b>cu</b>ts <b>repe</b>ated <b>cont</b>ext <b>cos</b>ts.

## Quick-recall summary

- **Pricing**: <b>O</b>n-<b>Dem</b>and/SPs (<b>Comp</b>ute, EC2, <b>SageM</b>aker, <b>Data</b>base)/RIs/<b>Sp</b>ot/<b>Capa</b>city <b>Reserv</b>ations/<b>provis</b>ioned <b>capa</b>city; <b>Grav</b>iton; <b>St</b>ep <b>Funct</b>ions <b>pric</b>ing <b>mod</b>els; <b>Comp</b>ute <b>Optim</b>izer <b>a</b>nd <b>scal</b>ing; AI/ML <b>tie</b>rs, <b>batc</b>hing, <b>cach</b>ing.
- **Network**: <b>Cloud</b>Front + <b>Ori</b>gin <b>Shi</b>eld, <b>endpo</b>ints <b>v</b>s NAT, AZ-<b>awa</b>re <b>traf</b>fic, <b>co</b>st-<b>awa</b>re <b>replic</b>ation, TGW <b>v</b>s <b>peer</b>ing <b>v</b>s <b>Privat</b>eLink <b>pric</b>ing, <b>cro</b>ss-<b>Reg</b>ion <b>infer</b>ence.
- **Visibility**: <b>ta</b>gs, <b>Co</b>st <b>Expl</b>orer/CUR/<b>Da</b>ta <b>Expo</b>rts/<b>Ath</b>ena, <b>t</b>ag <b>enforc</b>ement (<b>t</b>ag <b>poli</b>cies, SCPs, <b>Con</b>fig), <b>Co</b>st <b>Categ</b>ories/<b>spl</b>it <b>co</b>st <b>alloc</b>ation/<b>Bedr</b>ock <b>infer</b>ence <b>prof</b>iles, <b>Budg</b>ets/<b>Anom</b>aly <b>Detec</b>tion.
- **Storage/DB**: <b>Intell</b>igent-<b>Tier</b>ing/<b>Lifec</b>ycle/<b>Glac</b>ier/EFS <b>lifec</b>ycle, gp3, <b>Dyna</b>moDB <b>mod</b>es/<b>rese</b>rved/IA <b>cla</b>ss, RDS <b>rese</b>rved/<b>Data</b>base SPs/<b>Serve</b>rless v2/<b>I</b>/<b>O</b>-<b>Optim</b>ized, <b>Bac</b>kup <b>lifec</b>ycle/DLM, <b>observa</b>bility <b>co</b>st <b>cont</b>rols.
