# Architecture Basics for SAP (the 101 layer)

> <b>Pla</b>in-<b>Engl</b>ish <b>explan</b>ations <b>o</b>f <b>t</b>he <b>ide</b>as <b>t</b>he SAP-C03 <b>not</b>es <b>re</b>ly <b>o</b>n. <b>Ea</b>ch <b>ent</b>ry <b>sa</b>ys **what it is**, <b>giv</b>es **an everyday example**, <b>a</b>nd <b>nam</b>es **where it shows up in AWS**. <b>T</b>he <b>dom</b>ain <b>fil</b>es <b>expl</b>ain <b>the</b>se <b>aga</b>in <b>whe</b>re <b>th</b>ey're <b>us</b>ed, <b>s</b>o <b>th</b>is <b>pa</b>ge <b>i</b>s <b>f</b>or <b>a</b> <b>fir</b>st <b>re</b>ad-<b>thro</b>ugh <b>o</b>r <b>a</b> <b>qui</b>ck <b>refre</b>sher. <b>Abbrevi</b>ations: [00-<b>abbrevi</b>ations-<b>glos</b>sary.<b>m</b>d](00-abbreviations-glossary.md).

## Table of contents

- [<b>H</b>ow SAP <b>quest</b>ions <b>thi</b>nk](#how-sap-questions-think)
- [<b>Distri</b>buted <b>syst</b>ems <b>a</b>nd <b>applic</b>ation <b>patt</b>erns](#distributed-systems-and-application-patterns)
- [<b>Netwo</b>rking <b>conc</b>epts](#networking-concepts)
- [<b>Da</b>ta <b>conc</b>epts](#data-concepts)
- [<b>Secu</b>rity <b>conc</b>epts](#security-concepts)
- [<b>Co</b>st <b>conc</b>epts](#cost-concepts)
- [<b>Migra</b>tion <b>a</b>nd <b>conti</b>nuity <b>conc</b>epts](#migration-and-continuity-concepts)
- [<b>Opera</b>tions <b>conc</b>epts](#operations-concepts)
- [AI <b>archit</b>ecture <b>conc</b>epts](#ai-architecture-concepts)

---

## How SAP questions think

SAP <b>quest</b>ions <b>a</b>re <b>lo</b>ng <b>scena</b>rios <b>wi</b>th <b>fo</b>ur <b>answ</b>ers <b>th</b>at <b>wou</b>ld <b>a</b>ll *<b>techni</b>cally <b>wo</b>rk*. <b>On</b>ly <b>o</b>ne <b>mee</b>ts **every** <b>sta</b>ted <b>requir</b>ement. <b>A</b> <b>reli</b>able <b>met</b>hod:

1. **List the hard requirements**: <b>compl</b>iance, RTO/RPO, <b>sca</b>le, <b>late</b>ncy, "<b>n</b>o <b>co</b>de <b>chan</b>ges".
2. **Find the tie-breaker phrase** (<b>usua</b>lly <b>t</b>he <b>la</b>st <b>sent</b>ence).
3. **Eliminate** <b>answ</b>ers <b>th</b>at <b>bre</b>ak <b>a</b>ny <b>requir</b>ement: <b>a</b> <b>man</b>ual <b>st</b>ep, <b>a</b> <b>sin</b>gle <b>poi</b>nt <b>o</b>f <b>fail</b>ure, <b>a</b>n <b>unencr</b>ypted <b>pa</b>th, <b>a</b> <b>feat</b>ure <b>th</b>at <b>doe</b>sn't <b>exi</b>st, <b>t</b>he <b>wro</b>ng <b>acco</b>unt.
4. <b>Amo</b>ng <b>wh</b>at's <b>le</b>ft, <b>cho</b>ose <b>t</b>he <b>o</b>ne <b>wi</b>th **the most managed, automated, multi-account-friendly** <b>des</b>ign.

| <b>Phr</b>ase | <b>Usua</b>lly <b>mea</b>ns |
|---|---|
| "<b>lea</b>st <b>operat</b>ional <b>over</b>head" | <b>Mana</b>ged/<b>serve</b>rless, <b>nat</b>ive <b>integr</b>ations, <b>n</b>o <b>cus</b>tom <b>co</b>de <b>t</b>o <b>main</b>tain |
| "<b>mo</b>st <b>co</b>st-<b>effec</b>tive" | <b>Chea</b>pest <b>opt</b>ion <b>meet</b>ing **all** <b>requir</b>ements (<b>wat</b>ch <b>da</b>ta <b>tran</b>sfer, NAT, <b>licen</b>sing) |
| "<b>mini</b>mal <b>chan</b>ges <b>t</b>o <b>t</b>he <b>applic</b>ation" | <b>Reh</b>ost/<b>repla</b>tform; <b>avo</b>id <b>rewr</b>ites |
| "<b>acr</b>oss <b>ma</b>ny <b>acco</b>unts / <b>t</b>he <b>organi</b>zation" | <b>Organiz</b>ations, <b>Cont</b>rol <b>Tow</b>er, StackSets, RAM, <b>deleg</b>ated <b>adm</b>ins, SCPs/RCPs |
| "<b>mul</b>ti-<b>Reg</b>ion <b>act</b>ive-<b>act</b>ive" | DynamoDB <b>glo</b>bal <b>tab</b>les / <b>Aur</b>ora DSQL / <b>Glo</b>bal <b>Data</b>base, <b>Rou</b>te 53 <b>o</b>r <b>Glo</b>bal <b>Accele</b>rator |
| "<b>ne</b>ar-<b>ze</b>ro RPO/RTO" | <b>Conti</b>nuous <b>replic</b>ation, <b>wa</b>rm <b>o</b>r <b>h</b>ot <b>stan</b>dby, <b>autom</b>ated <b>fail</b>over |

---

## Distributed systems and application patterns

### Event-driven architecture
**What**: <b>serv</b>ices <b>d</b>on't <b>ca</b>ll <b>ea</b>ch <b>oth</b>er <b>dire</b>ctly. <b>O</b>ne <b>serv</b>ice **announces that something happened** (<b>a</b>n *<b>eve</b>nt*: "<b>ord</b>er <b>pla</b>ced"), <b>a</b>nd <b>a</b>ny <b>inter</b>ested <b>serv</b>ice <b>rea</b>cts <b>i</b>n <b>i</b>ts <b>o</b>wn <b>ti</b>me.
**Example**: <b>wh</b>en <b>a</b>n <b>ord</b>er <b>i</b>s <b>pla</b>ced, <b>t</b>he <b>ship</b>ping, <b>ema</b>il <b>a</b>nd <b>analy</b>tics <b>serv</b>ices <b>ea</b>ch <b>rea</b>ct <b>indepen</b>dently. <b>Add</b>ing <b>a</b> <b>n</b>ew <b>reac</b>tion <b>doe</b>sn't <b>requ</b>ire <b>chan</b>ging <b>t</b>he <b>ord</b>er <b>serv</b>ice.
**Why**: <b>loo</b>se <b>coup</b>ling (<b>o</b>ne <b>sl</b>ow <b>serv</b>ice <b>doe</b>sn't <b>blo</b>ck <b>oth</b>ers), <b>indepe</b>ndent <b>scal</b>ing, <b>ea</b>sy <b>t</b>o <b>ext</b>end.
**AWS**: EventBridge (<b>eve</b>nt <b>b</b>us), SNS (<b>top</b>ics), SQS (<b>que</b>ues), <b>Kine</b>sis / MSK (<b>stre</b>ams).

### Delivery guarantees
<b>Wh</b>at <b>a</b> <b>messa</b>ging <b>sys</b>tem <b>prom</b>ises <b>abo</b>ut <b>deli</b>very:
- **At-most-once**: <b>a</b> <b>mess</b>age <b>m</b>ay <b>b</b>e **lost** <b>b</b>ut <b>nev</b>er <b>dupli</b>cated. <b>Rar</b>ely <b>wh</b>at <b>y</b>ou <b>wa</b>nt.
- **At-least-once**: <b>a</b> <b>mess</b>age <b>i</b>s **never lost** <b>b</b>ut <b>m</b>ay <b>arr</b>ive **twice**. <b>Th</b>is <b>i</b>s <b>t</b>he <b>defa</b>ult <b>f</b>or SQS <b>stan</b>dard, SNS, EventBridge, <b>Kine</b>sis <b>a</b>nd <b>Lam</b>bda <b>asy</b>nc. <b>S</b>o **consumers must be idempotent** (<b>ne</b>xt <b>ent</b>ry).
- **Exactly-once processing**: <b>dupli</b>cates <b>a</b>re <b>remo</b>ved <b>wit</b>hin <b>a</b> <b>ti</b>me <b>win</b>dow. SQS FIFO <b>a</b>nd SNS FIFO (5-<b>min</b>ute <b>dedupli</b>cation), <b>St</b>ep <b>Funct</b>ions <b>Stan</b>dard (<b>p</b>er <b>execu</b>tion <b>na</b>me).

### Ordering
**Global (total) ordering** <b>o</b>f <b>eve</b>ry <b>mess</b>age <b>i</b>s <b>sl</b>ow <b>a</b>nd <b>expen</b>sive, <b>s</b>o <b>mo</b>st <b>syst</b>ems <b>guara</b>ntee **order per key**: <b>a</b>ll <b>mess</b>ages <b>wi</b>th <b>t</b>he <b>sa</b>me <b>k</b>ey <b>st</b>ay <b>i</b>n <b>ord</b>er, <b>a</b>nd <b>diffe</b>rent <b>ke</b>ys <b>a</b>re <b>proce</b>ssed <b>i</b>n <b>para</b>llel.
**Example**: <b>a</b>ll <b>eve</b>nts <b>f</b>or <b>cust</b>omer 42 <b>st</b>ay <b>i</b>n <b>ord</b>er, <b>whi</b>le <b>cust</b>omer 43'<b>s</b> <b>eve</b>nts <b>a</b>re <b>proce</b>ssed <b>i</b>n <b>para</b>llel.
**AWS**: SQS FIFO <b>p</b>er **message group ID**, <b>Kine</b>sis <b>p</b>er **partition key** (<b>sha</b>rd), <b>Kaf</b>ka <b>p</b>er <b>parti</b>tion, DynamoDB <b>Stre</b>ams <b>p</b>er <b>it</b>em.

### Idempotency
**What**: <b>doi</b>ng <b>a</b>n <b>opera</b>tion <b>twi</b>ce <b>h</b>as <b>t</b>he **same effect as doing it once**.
**Example**: "<b>s</b>et <b>bala</b>nce <b>t</b>o $100" <b>i</b>s <b>idemp</b>otent. "<b>A</b>dd $10" <b>i</b>s <b>n</b>ot: <b>runn</b>ing <b>i</b>t <b>twi</b>ce <b>ad</b>ds $20.
**How**: <b>att</b>ach <b>a</b> <b>uni</b>que ID (<b>ord</b>er ID, <b>requ</b>est ID) <b>t</b>o <b>ea</b>ch <b>opera</b>tion, <b>rec</b>ord <b>i</b>t <b>o</b>n <b>fir</b>st <b>proce</b>ssing (**DynamoDB conditional write**: <b>ins</b>ert <b>on</b>ly <b>i</b>f <b>i</b>t <b>doe</b>sn't <b>exi</b>st), <b>a</b>nd <b>sk</b>ip <b>anyt</b>hing <b>alre</b>ady <b>reco</b>rded. <b>Lam</b>bda <b>Power</b>tools <b>h</b>as <b>a</b>n <b>idempo</b>tency <b>util</b>ity.

### Stateless vs stateful
**Stateful** <b>serv</b>ers <b>ke</b>ep <b>da</b>ta <b>i</b>n <b>the</b>ir <b>o</b>wn <b>mem</b>ory <b>o</b>r <b>di</b>sk (<b>sess</b>ions, <b>car</b>ts, <b>uplo</b>ads). <b>I</b>f <b>t</b>he <b>ser</b>ver <b>disap</b>pears, <b>t</b>he <b>da</b>ta <b>go</b>es <b>wi</b>th <b>i</b>t, <b>a</b>nd <b>use</b>rs <b>mu</b>st <b>ke</b>ep <b>retur</b>ning <b>t</b>o <b>t</b>he <b>sa</b>me <b>ser</b>ver.
**Stateless** <b>serv</b>ers <b>ke</b>ep <b>noth</b>ing <b>impor</b>tant <b>loca</b>lly. <b>Sta</b>te <b>liv</b>es <b>i</b>n <b>sha</b>red <b>serv</b>ices (**DynamoDB, ElastiCache, S3**), <b>s</b>o <b>a</b>ny <b>ser</b>ver <b>c</b>an <b>han</b>dle <b>a</b>ny <b>requ</b>est, <b>a</b>nd <b>serv</b>ers <b>c</b>an <b>b</b>e <b>add</b>ed, <b>remo</b>ved <b>o</b>r <b>repl</b>aced <b>fre</b>ely.
**Why it matters**: <b>au</b>to <b>scal</b>ing, <b>Sp</b>ot <b>insta</b>nces, <b>ze</b>ro-<b>down</b>time <b>deploy</b>ments <b>a</b>nd <b>fail</b>over <b>a</b>ll <b>requ</b>ire <b>state</b>less <b>serv</b>ers.

### Orchestration vs choreography
- **Orchestration**: <b>a</b> **central conductor** <b>tel</b>ls <b>ea</b>ch <b>st</b>ep <b>wh</b>at <b>t</b>o <b>d</b>o <b>a</b>nd <b>hand</b>les <b>retr</b>ies <b>a</b>nd <b>fail</b>ures. <b>Ea</b>sy <b>t</b>o <b>s</b>ee <b>a</b>nd <b>aud</b>it. **Step Functions**.
- **Choreography**: **no conductor**. <b>Ea</b>ch <b>serv</b>ice <b>list</b>ens <b>f</b>or <b>eve</b>nts <b>a</b>nd <b>rea</b>cts. <b>Ve</b>ry <b>loos</b>ely <b>coup</b>led, <b>b</b>ut <b>t</b>he <b>over</b>all <b>fl</b>ow <b>i</b>s <b>har</b>der <b>t</b>o <b>s</b>ee. **EventBridge**.

### Durable execution
**What**: <b>a</b> <b>lo</b>ng-<b>runn</b>ing <b>work</b>flow <b>th</b>at **saves progress after each step**, <b>s</b>o <b>a</b> <b>cra</b>sh <b>o</b>r <b>rest</b>art **resumes where it left off** <b>inst</b>ead <b>o</b>f <b>star</b>ting <b>ov</b>er. <b>I</b>t <b>c</b>an <b>al</b>so **wait** (<b>hou</b>rs <b>o</b>r <b>da</b>ys, <b>f</b>or <b>a</b>n <b>appr</b>oval <b>f</b>or <b>exam</b>ple) <b>with</b>out <b>pay</b>ing <b>f</b>or <b>id</b>le <b>comp</b>ute.
**AWS**: <b>St</b>ep <b>Funct</b>ions <b>Stan</b>dard, <b>Lam</b>bda <b>dura</b>ble <b>funct</b>ions.

### Saga and compensation
**Problem**: <b>a</b> <b>busi</b>ness <b>transa</b>ction <b>spa</b>ns <b>seve</b>ral <b>serv</b>ices (<b>cha</b>rge <b>ca</b>rd → <b>rese</b>rve <b>sto</b>ck → <b>bo</b>ok <b>cour</b>ier), <b>a</b>nd <b>y</b>ou <b>c</b>an't <b>wr</b>ap <b>th</b>em <b>a</b>ll <b>i</b>n <b>o</b>ne <b>data</b>base <b>transa</b>ction.
**Saga**: <b>r</b>un <b>ea</b>ch <b>st</b>ep <b>a</b>s <b>i</b>ts <b>o</b>wn <b>loc</b>al <b>transa</b>ction, <b>a</b>nd <b>gi</b>ve <b>ea</b>ch <b>st</b>ep <b>a</b> **compensating action** <b>th</b>at <b>und</b>oes <b>i</b>t. <b>I</b>f <b>st</b>ep 3 <b>fai</b>ls, <b>r</b>un "<b>rele</b>ase <b>sto</b>ck" <b>th</b>en "<b>ref</b>und <b>ca</b>rd".
**AWS**: <b>St</b>ep <b>Funct</b>ions <b>wi</b>th <b>Cat</b>ch <b>blo</b>cks <b>runn</b>ing <b>t</b>he <b>compens</b>ations.

### Microservices and service mesh
**Microservices**: <b>a</b>n <b>applic</b>ation <b>spl</b>it <b>in</b>to **small services**, <b>ea</b>ch <b>own</b>ing <b>o</b>ne <b>busi</b>ness <b>capab</b>ility <b>a</b>nd **its own data**, <b>depl</b>oyed <b>indepen</b>dently <b>b</b>y <b>i</b>ts <b>o</b>wn <b>te</b>am.
**Service mesh**: <b>infrast</b>ructure <b>th</b>at <b>hand</b>les <b>serv</b>ice-<b>t</b>o-<b>serv</b>ice <b>conc</b>erns (<b>find</b>ing <b>ea</b>ch <b>oth</b>er, <b>retr</b>ies, <b>time</b>outs, **mutual TLS** <b>encry</b>ption, <b>metr</b>ics) <b>s</b>o <b>ea</b>ch <b>serv</b>ice <b>doe</b>sn't <b>co</b>de <b>th</b>em <b>its</b>elf.
**AWS**: VPC <b>Latt</b>ice, ECS <b>Serv</b>ice <b>Conn</b>ect, <b>Ist</b>io <b>o</b>n EKS.

### Multi-tenancy and tenant isolation
**Tenant** = <b>o</b>ne <b>cust</b>omer <b>organi</b>zation <b>usi</b>ng <b>yo</b>ur SaaS <b>prod</b>uct. **Multi-tenant** = <b>o</b>ne <b>sys</b>tem <b>serv</b>ing <b>ma</b>ny <b>tena</b>nts.
- **Silo**: <b>ea</b>ch <b>ten</b>ant <b>ge</b>ts **dedicated** <b>resou</b>rces (<b>o</b>wn <b>acco</b>unt, VPC, <b>data</b>base). <b>Li</b>ke <b>deta</b>ched <b>hou</b>ses: <b>stron</b>gest <b>isola</b>tion, <b>simp</b>lest <b>p</b>er-<b>ten</b>ant <b>bill</b>ing <b>a</b>nd <b>compl</b>iance, <b>b</b>ut <b>t</b>he <b>high</b>est <b>co</b>st <b>a</b>nd <b>mo</b>st <b>operat</b>ional <b>wo</b>rk.
- **Pool**: <b>a</b>ll <b>tena</b>nts **share** <b>resou</b>rces, <b>a</b>nd <b>eve</b>ry <b>rec</b>ord <b>carr</b>ies <b>a</b> `tenant_id`. <b>Li</b>ke <b>a</b>n <b>apart</b>ment <b>buil</b>ding: <b>chea</b>pest <b>a</b>nd <b>mo</b>st <b>effic</b>ient, <b>b</b>ut <b>isola</b>tion <b>i</b>s <b>on</b>ly <b>logi</b>cal <b>a</b>nd <b>o</b>ne <b>hea</b>vy <b>ten</b>ant <b>c</b>an <b>sl</b>ow <b>oth</b>ers (**noisy neighbor**).
- **Bridge**: <b>a</b> <b>m</b>ix, <b>typic</b>ally <b>pool</b>ing <b>mo</b>st <b>tena</b>nts <b>a</b>nd <b>silo</b>ing <b>prem</b>ium <b>o</b>r <b>regul</b>ated <b>on</b>es.
- **Isolation tools in a pool**: <b>ten</b>ant ID <b>i</b>n <b>t</b>he <b>log</b>in <b>tok</b>en (<b>Cogn</b>ito <b>cla</b>im), **ABAC** IAM <b>poli</b>cies <b>th</b>at <b>rest</b>rict <b>creden</b>tials <b>t</b>o <b>t</b>he <b>ten</b>ant's <b>o</b>wn <b>da</b>ta (`dynamodb:LeadingKeys`, S3 <b>pref</b>ixes), <b>data</b>base **row-level security**, **per-tenant KMS keys**, <b>p</b>er-<b>ten</b>ant <b>throt</b>tling (API <b>Gate</b>way <b>usa</b>ge <b>pla</b>ns).

### Strangler fig pattern
**What**: <b>repl</b>ace <b>a</b> <b>leg</b>acy <b>sys</b>tem **gradually**. <b>P</b>ut <b>a</b> <b>rou</b>ter <b>i</b>n <b>fro</b>nt <b>o</b>f <b>i</b>t, <b>rebu</b>ild <b>o</b>ne <b>feat</b>ure <b>a</b>t <b>a</b> <b>ti</b>me <b>a</b>s <b>a</b> <b>n</b>ew <b>serv</b>ice, <b>a</b>nd <b>rou</b>te <b>th</b>at <b>feat</b>ure's <b>traf</b>fic <b>t</b>o <b>t</b>he <b>n</b>ew <b>serv</b>ice. <b>T</b>he <b>o</b>ld <b>sys</b>tem <b>shri</b>nks <b>unt</b>il <b>i</b>t <b>c</b>an <b>b</b>e <b>swit</b>ched <b>o</b>ff.
**Why**: <b>avo</b>ids <b>a</b> <b>ris</b>ky "<b>b</b>ig-<b>ba</b>ng" <b>rewr</b>ite. <b>Eve</b>ry <b>st</b>ep <b>i</b>s <b>sma</b>ll <b>a</b>nd <b>rever</b>sible.
**AWS**: API <b>Gate</b>way <b>o</b>r ALB <b>pa</b>th <b>rout</b>ing, CloudFront <b>behav</b>iors.

### Anti-corruption layer
**What**: <b>a</b> <b>transl</b>ation <b>lay</b>er <b>betw</b>een <b>n</b>ew <b>co</b>de <b>a</b>nd <b>a</b> <b>leg</b>acy <b>sys</b>tem, <b>s</b>o <b>t</b>he <b>leg</b>acy <b>sys</b>tem's <b>awkw</b>ard <b>da</b>ta <b>mod</b>el <b>a</b>nd <b>ter</b>ms <b>d</b>on't "<b>le</b>ak" <b>in</b>to <b>t</b>he <b>n</b>ew <b>des</b>ign.
**Example**: <b>t</b>he <b>leg</b>acy <b>sys</b>tem <b>cal</b>ls <b>a</b> <b>cust</b>omer `CUST_REC_V2` <b>wi</b>th 80 <b>fie</b>lds; <b>t</b>he <b>lay</b>er <b>conv</b>erts <b>i</b>t <b>t</b>o <b>a</b> <b>cle</b>an `Customer` <b>obj</b>ect.

### Caching patterns
<b>A</b> <b>cac</b>he <b>kee</b>ps <b>cop</b>ies <b>o</b>f <b>frequ</b>ently <b>re</b>ad <b>da</b>ta <b>i</b>n <b>fa</b>st <b>stor</b>age.
- **Lazy loading (cache-aside)**: <b>che</b>ck <b>t</b>he <b>cac</b>he. <b>O</b>n <b>a</b> <b>mi</b>ss, <b>re</b>ad <b>t</b>he <b>data</b>base <b>a</b>nd <b>sto</b>re <b>t</b>he <b>res</b>ult <b>i</b>n <b>t</b>he <b>cac</b>he. <b>On</b>ly <b>reque</b>sted <b>da</b>ta <b>i</b>s <b>cac</b>hed, <b>b</b>ut <b>t</b>he <b>fir</b>st <b>re</b>ad <b>i</b>s <b>sl</b>ow.
- **Write-through**: <b>eve</b>ry <b>wri</b>te <b>upda</b>tes <b>t</b>he <b>data</b>base **and** <b>t</b>he <b>cac</b>he. <b>Da</b>ta <b>i</b>s <b>alw</b>ays <b>fre</b>sh, <b>b</b>ut <b>y</b>ou <b>cac</b>he <b>thi</b>ngs <b>nob</b>ody <b>rea</b>ds.
- **Write-behind**: <b>wri</b>te <b>t</b>o <b>t</b>he <b>cac</b>he, <b>a</b>nd <b>t</b>he <b>data</b>base <b>i</b>s <b>upda</b>ted <b>lat</b>er <b>asynchr</b>onously. <b>Fa</b>st, <b>b</b>ut <b>the</b>re's <b>a</b> <b>ri</b>sk <b>o</b>f <b>da</b>ta <b>lo</b>ss.
- **TTL** (<b>ti</b>me <b>t</b>o <b>li</b>ve): <b>entr</b>ies <b>exp</b>ire <b>aft</b>er <b>a</b> <b>s</b>et <b>ti</b>me, <b>limi</b>ting <b>stale</b>ness.
- **Trade-off**: <b>le</b>ss <b>late</b>ncy, <b>lo</b>ad <b>a</b>nd <b>co</b>st, <b>b</b>ut <b>da</b>ta <b>c</b>an <b>b</b>e **stale**.
**AWS**: ElastiCache, DAX (<b>f</b>or DynamoDB), CloudFront (<b>ed</b>ge), API <b>Gate</b>way <b>cac</b>he.

### Resilience patterns
- **Retries with exponential backoff and jitter**: <b>wa</b>it <b>lon</b>ger <b>betw</b>een <b>ea</b>ch <b>ret</b>ry (1s, 2s, 4s…) <b>a</b>nd <b>a</b>dd <b>rando</b>mness, <b>s</b>o <b>thous</b>ands <b>o</b>f <b>clie</b>nts <b>d</b>on't <b>ret</b>ry <b>a</b>t <b>t</b>he <b>sa</b>me <b>mom</b>ent <b>a</b>nd <b>over</b>load <b>t</b>he <b>serv</b>ice <b>aga</b>in.
- **Timeouts**: <b>nev</b>er <b>wa</b>it <b>fore</b>ver <b>f</b>or <b>a</b> <b>depen</b>dency.
- **Circuit breaker**: <b>aft</b>er <b>repe</b>ated <b>fail</b>ures, **stop calling** <b>t</b>he <b>fail</b>ing <b>depen</b>dency <b>f</b>or <b>a</b> <b>whi</b>le (<b>fa</b>il <b>fa</b>st), <b>th</b>en <b>te</b>st <b>i</b>t <b>aga</b>in. <b>Li</b>ke <b>a</b>n <b>elect</b>rical <b>brea</b>ker.
- **Bulkhead**: <b>sepa</b>rate <b>reso</b>urce <b>poo</b>ls (<b>li</b>ke <b>a</b> <b>sh</b>ip's <b>water</b>tight <b>compar</b>tments), <b>s</b>o <b>o</b>ne <b>fail</b>ing <b>pa</b>rt <b>c</b>an't <b>si</b>nk <b>every</b>thing.
- **Rate limiting / throttling**: <b>c</b>ap <b>requ</b>ests <b>p</b>er <b>cli</b>ent.
- **Load shedding**: <b>und</b>er <b>over</b>load, <b>rej</b>ect <b>so</b>me <b>requ</b>ests <b>quic</b>kly <b>inst</b>ead <b>o</b>f <b>serv</b>ing <b>ever</b>yone <b>slo</b>wly.
- **Static stability**: <b>ke</b>ep <b>work</b>ing <b>dur</b>ing <b>a</b> <b>fail</b>ure **without needing to make changes** (<b>f</b>or <b>exam</b>ple <b>r</b>un <b>eno</b>ugh <b>capa</b>city <b>i</b>n 3 AZs <b>th</b>at <b>los</b>ing <b>o</b>ne <b>nee</b>ds <b>n</b>o <b>scal</b>ing).
- **Cell-based architecture**: <b>seve</b>ral <b>indepe</b>ndent <b>cop</b>ies (*<b>cel</b>ls*) <b>o</b>f <b>t</b>he <b>who</b>le <b>sta</b>ck, <b>ea</b>ch <b>serv</b>ing <b>a</b> <b>sub</b>set <b>o</b>f <b>custo</b>mers. <b>A</b> <b>fail</b>ure <b>affe</b>cts <b>on</b>ly <b>o</b>ne <b>ce</b>ll.
- **Graceful degradation**: <b>swi</b>tch <b>o</b>ff <b>n</b>on-<b>essen</b>tial <b>feat</b>ures (<b>recommen</b>dations) <b>t</b>o <b>ke</b>ep <b>essen</b>tial <b>on</b>es (<b>chec</b>kout) <b>work</b>ing.

---

## Networking concepts

### CIDR planning and IPAM
**CIDR** <b>nota</b>tion <b>descr</b>ibes <b>a</b>n IP <b>ran</b>ge: `10.0.0.0/16` <b>mea</b>ns <b>t</b>he <b>fir</b>st 16 <b>bi</b>ts <b>a</b>re <b>fix</b>ed, <b>giv</b>ing 65,536 <b>addre</b>sses. <b>A</b> <b>lar</b>ger <b>suf</b>fix <b>mea</b>ns <b>a</b> <b>smal</b>ler <b>ran</b>ge (`/24` = 256, `/28` = 16).
**Why plan**: <b>netw</b>orks <b>wi</b>th **overlapping ranges can't be connected** (<b>peer</b>ing, <b>rout</b>ing). <b>Wi</b>th <b>hund</b>reds <b>o</b>f VPCs <b>pl</b>us <b>o</b>n-<b>pr</b>em, <b>some</b>one <b>mu</b>st <b>ha</b>nd <b>o</b>ut <b>n</b>on-<b>overla</b>pping <b>ran</b>ges.
**AWS**: **VPC IPAM** <b>alloc</b>ates <b>ran</b>ges <b>fr</b>om <b>cent</b>ral <b>poo</b>ls <b>automat</b>ically <b>a</b>nd <b>dete</b>cts <b>over</b>laps.

### Hub-and-spoke
**What**: <b>inst</b>ead <b>o</b>f <b>conne</b>cting <b>eve</b>ry <b>netw</b>ork <b>t</b>o <b>eve</b>ry <b>oth</b>er <b>o</b>ne (<b>a</b> *<b>fu</b>ll <b>me</b>sh*: 100 VPCs <b>wou</b>ld <b>ne</b>ed 4,950 <b>lin</b>ks), <b>conn</b>ect <b>ea</b>ch <b>t</b>o **one central hub**.
**AWS**: <b>Tran</b>sit <b>Gate</b>way <b>o</b>r <b>Clo</b>ud WAN <b>a</b>s <b>t</b>he <b>h</b>ub; VPCs, VPN <b>a</b>nd <b>Dir</b>ect <b>Conn</b>ect <b>a</b>s <b>spo</b>kes. <b>Rou</b>te <b>tab</b>les <b>i</b>n <b>t</b>he <b>h</b>ub <b>dec</b>ide <b>w</b>ho <b>c</b>an <b>ta</b>lk <b>t</b>o <b>wh</b>om.

### Transitive routing
**What**: <b>A</b> <b>reac</b>hes <b>C</b> **through** <b>B</b>.
**AWS**: **VPC peering is not transitive** (<b>A</b>↔<b>B</b> <b>a</b>nd <b>B</b>↔<b>C</b> <b>do</b>es <b>n</b>ot <b>gi</b>ve <b>A</b>↔<b>C</b>). **Transit Gateway is transitive**.

### North-south vs east-west traffic
- **North-south**: <b>traf</b>fic **in from or out to the internet** (<b>o</b>r <b>o</b>n-<b>pr</b>em).
- **East-west**: <b>traf</b>fic **between your own workloads** (VPC <b>t</b>o VPC, <b>serv</b>ice <b>t</b>o <b>serv</b>ice).
<b>Bo</b>th <b>m</b>ay <b>ne</b>ed <b>fire</b>wall <b>inspe</b>ction.

### BGP, ASN and routing preference
**BGP** (<b>Bor</b>der <b>Gate</b>way <b>Prot</b>ocol) <b>i</b>s <b>h</b>ow <b>rout</b>ers **tell each other which IP ranges they can reach**. <b>I</b>t's <b>us</b>ed <b>o</b>n <b>Dir</b>ect <b>Conn</b>ect <b>a</b>nd <b>dyna</b>mic VPN. <b>Ea</b>ch <b>netw</b>ork <b>h</b>as <b>a</b>n **ASN** (<b>Auton</b>omous <b>Sys</b>tem <b>Num</b>ber) <b>identi</b>fying <b>i</b>t.
<b>Wh</b>en <b>t</b>he <b>sa</b>me <b>destin</b>ation <b>i</b>s <b>reach</b>able <b>b</b>y <b>seve</b>ral <b>pat</b>hs, BGP <b>pic</b>ks <b>b</b>y:
1. **Longest prefix match**: <b>a</b> <b>mo</b>re <b>spec</b>ific <b>rou</b>te <b>wi</b>ns (`10.1.1.0/24` <b>bea</b>ts `10.1.0.0/16`).
2. **Local preference**: <b>s</b>et <b>b</b>y <b>t</b>he <b>recei</b>ving <b>si</b>de (<b>o</b>n AWS, <b>v</b>ia **BGP community tags**). <b>Hig</b>her <b>i</b>s <b>prefe</b>rred.
3. **AS-path length**: <b>few</b>er <b>netw</b>orks <b>t</b>o <b>cro</b>ss <b>i</b>s <b>prefe</b>rred. <b>Y</b>ou <b>c</b>an <b>ma</b>ke <b>a</b> <b>pa</b>th <b>lo</b>ok <b>lon</b>ger <b>o</b>n <b>purp</b>ose (**AS-path prepending**) <b>t</b>o <b>disco</b>urage <b>i</b>t.
4. **MED** (<b>Mul</b>ti-<b>Ex</b>it <b>Discrim</b>inator): <b>a</b> <b>hi</b>nt <b>t</b>o <b>t</b>he <b>neig</b>hbor <b>abo</b>ut <b>whi</b>ch <b>o</b>f <b>yo</b>ur <b>ent</b>ry <b>poi</b>nts <b>t</b>o <b>u</b>se.
AWS <b>pref</b>ers **Direct Connect over VPN** <b>f</b>or <b>t</b>he <b>sa</b>me <b>pre</b>fix.

### Split-horizon DNS
**What**: <b>t</b>he **same name** <b>retu</b>rns **different answers** <b>depen</b>ding <b>o</b>n <b>w</b>ho <b>as</b>ks. <b>Inte</b>rnal <b>use</b>rs <b>g</b>et <b>a</b> <b>priv</b>ate IP, <b>inte</b>rnet <b>use</b>rs <b>a</b> <b>pub</b>lic <b>o</b>ne.
**AWS**: <b>a</b> <b>Rou</b>te 53 **public hosted zone** <b>a</b>nd <b>a</b> **private hosted zone** <b>wi</b>th <b>t</b>he <b>sa</b>me <b>dom</b>ain <b>na</b>me.

### Dual stack and IPv6
**IPv4** <b>addre</b>sses <b>a</b>re <b>sca</b>rce (<b>a</b>nd AWS <b>char</b>ges <b>f</b>or <b>pub</b>lic <b>on</b>es). **IPv6** <b>addre</b>sses <b>a</b>re <b>effect</b>ively <b>unlim</b>ited <b>a</b>nd <b>glob</b>ally <b>uni</b>que.
**Dual stack** = <b>runn</b>ing <b>bo</b>th <b>a</b>t <b>on</b>ce <b>dur</b>ing <b>migra</b>tion.
- IPv6 <b>h</b>as <b>n</b>o NAT. <b>F</b>or <b>priv</b>ate <b>insta</b>nces <b>th</b>at <b>ne</b>ed <b>outb</b>ound-<b>on</b>ly <b>inte</b>rnet, <b>u</b>se <b>a</b>n **egress-only Internet Gateway**.
- <b>F</b>or IPv6-<b>on</b>ly <b>resou</b>rces <b>t</b>o <b>rea</b>ch IPv4-<b>on</b>ly <b>serv</b>ices: **DNS64** <b>crea</b>tes <b>a</b>n IPv6-<b>look</b>ing <b>addr</b>ess <b>f</b>or <b>a</b>n IPv4 <b>na</b>me, <b>a</b>nd **NAT64** (<b>o</b>n <b>t</b>he NAT <b>gate</b>way) <b>trans</b>lates <b>t</b>he <b>traf</b>fic.

### Anycast
**What**: **one IP address announced from many locations**. <b>T</b>he <b>inte</b>rnet <b>rou</b>tes <b>ea</b>ch <b>us</b>er <b>t</b>o <b>t</b>he **nearest** <b>o</b>ne.
**AWS**: <b>Glo</b>bal <b>Accele</b>rator (<b>t</b>wo <b>sta</b>tic <b>anyc</b>ast IPs), CloudFront, <b>Rou</b>te 53 <b>na</b>me <b>serv</b>ers.

---

## Data concepts

### OLTP vs OLAP
- **OLTP** (<b>onl</b>ine <b>transa</b>ction <b>proce</b>ssing): <b>ma</b>ny **small, fast reads and writes** ("<b>ins</b>ert <b>th</b>is <b>ord</b>er", "<b>g</b>et <b>th</b>is <b>us</b>er"). RDS, <b>Aur</b>ora, DynamoDB.
- **OLAP** (<b>onl</b>ine <b>analy</b>tical <b>proce</b>ssing): **few, big queries over lots of data** ("<b>reve</b>nue <b>b</b>y <b>reg</b>ion <b>f</b>or 5 <b>yea</b>rs"). <b>Reds</b>hift, <b>Ath</b>ena.
<b>Diffe</b>rent <b>acc</b>ess <b>patt</b>erns <b>ne</b>ed <b>diffe</b>rent <b>engi</b>nes.

### Data lake and lakehouse
- **Data lake**: <b>a</b>ll <b>da</b>ta (<b>r</b>aw <b>a</b>nd <b>proce</b>ssed) <b>sto</b>red **as files in S3** <b>i</b>n <b>op</b>en <b>form</b>ats, <b>wi</b>th <b>a</b> **catalog** (<b>Gl</b>ue <b>Da</b>ta <b>Cata</b>log) <b>descr</b>ibing <b>t</b>he <b>tab</b>les. <b>Che</b>ap <b>a</b>nd <b>flex</b>ible. <b>Ma</b>ny <b>too</b>ls <b>c</b>an <b>que</b>ry <b>i</b>t.
- **Lakehouse**: <b>a</b> <b>da</b>ta <b>la</b>ke <b>pl</b>us **table formats** (**Apache Iceberg**) <b>th</b>at <b>a</b>dd <b>wareh</b>ouse-<b>li</b>ke <b>feat</b>ures: **ACID transactions** (<b>n</b>o <b>ha</b>lf-<b>writ</b>ten <b>da</b>ta), **row-level updates and deletes** (<b>f</b>or GDPR), **schema evolution** <b>a</b>nd **time travel**.

### Consistency models
- **Strong consistency**: <b>a</b> <b>re</b>ad **always returns the latest write**.
- **Eventual consistency**: <b>rig</b>ht <b>aft</b>er <b>a</b> <b>wri</b>te, <b>a</b> <b>re</b>ad **may return old data** <b>f</b>or <b>a</b> <b>sho</b>rt <b>ti</b>me. <b>Repl</b>icas <b>cat</b>ch <b>u</b>p ("<b>conv</b>erge") <b>shor</b>tly. <b>Chea</b>per <b>a</b>nd <b>fas</b>ter, <b>espec</b>ially <b>acr</b>oss <b>Regi</b>ons.
- <b>Mul</b>ti-<b>Reg</b>ion <b>replic</b>ation <b>i</b>s <b>usua</b>lly **asynchronous (eventual)**. <b>I</b>f <b>t</b>wo <b>Regi</b>ons <b>upd</b>ate <b>t</b>he <b>sa</b>me <b>it</b>em, <b>a</b> <b>ru</b>le <b>su</b>ch <b>a</b>s **last writer wins** <b>reso</b>lves <b>t</b>he <b>conf</b>lict, <b>unl</b>ess <b>y</b>ou <b>u</b>se <b>a</b> <b>stro</b>ngly <b>consi</b>stent <b>mul</b>ti-<b>Reg</b>ion <b>opt</b>ion (<b>Aur</b>ora DSQL, DynamoDB <b>mul</b>ti-<b>Reg</b>ion <b>str</b>ong <b>consis</b>tency).

### Replication lag
**What**: <b>t</b>he <b>del</b>ay <b>betw</b>een <b>a</b> <b>wri</b>te <b>i</b>n <b>t</b>he <b>prim</b>ary <b>a</b>nd <b>i</b>ts <b>appea</b>rance <b>i</b>n <b>a</b> <b>repl</b>ica.
**Why it matters**: <b>wi</b>th <b>asynch</b>ronous DR, <b>a</b>ny <b>wri</b>tes <b>sti</b>ll "<b>i</b>n <b>fli</b>ght" <b>wh</b>en <b>t</b>he <b>prim</b>ary <b>fai</b>ls <b>a</b>re <b>lo</b>st, <b>s</b>o **replication lag ≈ your RPO**. <b>Aur</b>ora <b>Glo</b>bal <b>Data</b>base <b>l</b>ag <b>i</b>s <b>typic</b>ally <b>und</b>er 1 <b>sec</b>ond.

### Sharding / partitioning
**What**: <b>split</b>ting <b>da</b>ta **across many machines** <b>b</b>y <b>a</b> <b>k</b>ey (<b>f</b>or <b>exam</b>ple <b>cust</b>omer ID), <b>s</b>o <b>ea</b>ch <b>mach</b>ine <b>hol</b>ds <b>on</b>ly <b>pa</b>rt <b>o</b>f <b>t</b>he <b>da</b>ta. <b>Th</b>is <b>le</b>ts <b>wri</b>tes <b>a</b>nd <b>stor</b>age <b>sca</b>le <b>bey</b>ond <b>o</b>ne <b>ser</b>ver.
**Risk**: <b>a</b> **hot partition**, <b>wh</b>en <b>o</b>ne <b>k</b>ey <b>ge</b>ts <b>mo</b>st <b>o</b>f <b>t</b>he <b>traf</b>fic.
**AWS**: DynamoDB <b>parti</b>tions (<b>autom</b>atic), <b>Kine</b>sis <b>sha</b>rds, <b>Aur</b>ora <b>Limit</b>less <b>Data</b>base.

---

## Security concepts

### Least privilege, ABAC and RBAC
- **Least privilege**: <b>gra</b>nt **only** <b>t</b>he <b>permis</b>sions <b>nee</b>ded, <b>noth</b>ing <b>mo</b>re.
- **RBAC** (<b>ro</b>le-<b>bas</b>ed <b>acc</b>ess <b>cont</b>rol): <b>permis</b>sions <b>atta</b>ched <b>t</b>o **roles** ("<b>Devel</b>oper", "DBA"). <b>Sim</b>ple, <b>b</b>ut <b>ea</b>ch <b>n</b>ew <b>proj</b>ect <b>oft</b>en <b>nee</b>ds <b>n</b>ew <b>rol</b>es <b>a</b>nd <b>poli</b>cies.
- **ABAC** (<b>attri</b>bute-<b>bas</b>ed <b>acc</b>ess <b>cont</b>rol): <b>permis</b>sions <b>bas</b>ed <b>o</b>n **tags/attributes**: "<b>y</b>ou <b>m</b>ay <b>acc</b>ess <b>resou</b>rces <b>who</b>se `project` <b>t</b>ag <b>equ</b>als <b>yo</b>ur <b>o</b>wn `project` <b>t</b>ag". <b>O</b>ne <b>pol</b>icy <b>cov</b>ers <b>eve</b>ry <b>proj</b>ect, <b>a</b>nd <b>n</b>ew <b>proj</b>ects <b>ne</b>ed <b>on</b>ly <b>ta</b>gs.

### Data perimeter
**What**: <b>o</b>rg-<b>wi</b>de <b>guard</b>rails <b>ensu</b>ring **only trusted identities** <b>acc</b>ess **trusted resources** <b>fr</b>om **expected networks**, <b>ev</b>en <b>wi</b>th <b>sto</b>len <b>creden</b>tials <b>o</b>r <b>a</b> <b>misconf</b>igured <b>pol</b>icy.
- **Identity perimeter**: <b>outsi</b>ders <b>c</b>an't <b>rea</b>ch <b>yo</b>ur <b>resou</b>rces. **RCPs** / <b>reso</b>urce <b>poli</b>cies <b>wi</b>th `aws:PrincipalOrgID`.
- **Resource perimeter**: <b>yo</b>ur <b>ident</b>ities <b>c</b>an't <b>se</b>nd <b>da</b>ta <b>t</b>o <b>outs</b>ide <b>resou</b>rces. **SCPs** / **VPC endpoint policies** <b>wi</b>th `aws:ResourceOrgID`.
- **Network perimeter**: <b>acc</b>ess <b>on</b>ly <b>fr</b>om <b>yo</b>ur <b>netw</b>orks. `aws:SourceVpce`, `aws:SourceVpc`, `aws:SourceIp`.

### Encryption and key management
- **At rest**: <b>da</b>ta <b>sto</b>red <b>o</b>n <b>di</b>sk <b>i</b>s <b>encry</b>pted (KMS <b>ke</b>ys, CloudHSM).
- **In transit**: <b>da</b>ta <b>o</b>n <b>t</b>he <b>netw</b>ork <b>i</b>s <b>encry</b>pted (TLS 1.2/1.3; **mTLS** <b>whe</b>re <b>bo</b>th <b>sid</b>es <b>pro</b>ve <b>the</b>ir <b>iden</b>tity <b>wi</b>th <b>certif</b>icates).
- **Envelope encryption**: <b>da</b>ta <b>i</b>s <b>encry</b>pted <b>wi</b>th <b>a</b> **data key**, <b>a</b>nd <b>t</b>he <b>da</b>ta <b>k</b>ey <b>i</b>s <b>encry</b>pted <b>wi</b>th <b>a</b> **KMS key** <b>th</b>at <b>nev</b>er <b>lea</b>ves KMS. <b>Decry</b>pting <b>requ</b>ires <b>call</b>ing KMS, <b>whi</b>ch <b>i</b>s **permission-checked and logged**.
- **Key rotation**: <b>n</b>ew <b>k</b>ey <b>mate</b>rial <b>o</b>n <b>a</b> <b>sche</b>dule. <b>O</b>ld <b>mate</b>rial <b>i</b>s <b>ke</b>pt <b>s</b>o <b>o</b>ld <b>da</b>ta <b>sti</b>ll <b>decr</b>ypts.
- **Separation of duties**: <b>k</b>ey **administrators** <b>man</b>age <b>ke</b>ys <b>b</b>ut <b>c</b>an't <b>u</b>se <b>th</b>em, <b>a</b>nd <b>k</b>ey **users** <b>u</b>se <b>th</b>em <b>b</b>ut <b>c</b>an't <b>man</b>age <b>th</b>em.

### Post-quantum cryptography (PQC)
**Problem**: <b>fut</b>ure <b>quan</b>tum <b>compu</b>ters <b>cou</b>ld <b>bre</b>ak <b>tod</b>ay's **public-key** <b>algor</b>ithms (RSA, <b>elli</b>ptic <b>cur</b>ve), <b>whi</b>ch <b>prot</b>ect **key exchange** <b>a</b>nd **signatures**. <b>Symme</b>tric <b>encry</b>ption <b>su</b>ch <b>a</b>s AES-256 <b>sta</b>ys <b>sa</b>fe.
**Threat today**: "**harvest now, decrypt later**". <b>Attac</b>kers <b>rec</b>ord <b>encry</b>pted <b>traf</b>fic <b>n</b>ow <b>a</b>nd <b>decr</b>ypt <b>i</b>t <b>wh</b>en <b>quan</b>tum <b>compu</b>ters <b>arr</b>ive.
**New algorithms (NIST standards)**: **ML-KEM** (FIPS 203) <b>f</b>or **key exchange**, **ML-DSA** (FIPS 204) <b>f</b>or **signatures**.
**AWS**: **hybrid post-quantum TLS** (<b>class</b>ical + ML-KEM <b>toge</b>ther, <b>s</b>o <b>i</b>t's <b>sec</b>ure <b>i</b>f <b>eit</b>her <b>hol</b>ds) <b>o</b>n <b>endpo</b>ints <b>su</b>ch <b>a</b>s KMS, ACM <b>a</b>nd <b>Secr</b>ets <b>Mana</b>ger; **KMS ML-DSA keys** <b>f</b>or <b>sign</b>ing.
**Strategy**: <b>inven</b>tory, <b>prior</b>itize <b>lo</b>ng-<b>liv</b>ed <b>secr</b>ets, <b>ena</b>ble <b>hyb</b>rid TLS, <b>bui</b>ld **crypto-agility** (<b>ma</b>ke <b>algor</b>ithms <b>ea</b>sy <b>t</b>o <b>sw</b>ap).

### Threat modeling
**What**: <b>bef</b>ore <b>buil</b>ding, <b>systema</b>tically <b>a</b>sk "<b>wh</b>at <b>c</b>an <b>g</b>o <b>wro</b>ng?". <b>M</b>ap <b>t</b>he <b>da</b>ta <b>flo</b>ws <b>a</b>nd **trust boundaries**, <b>li</b>st <b>thre</b>ats, <b>ra</b>te <b>ri</b>sk (<b>likel</b>ihood × <b>imp</b>act), <b>a</b>nd <b>cho</b>ose <b>mitiga</b>tions.
**STRIDE** <b>check</b>list: **S**<b>poof</b>ing (<b>prete</b>nding <b>t</b>o <b>b</b>e <b>some</b>one), **T**<b>ampe</b>ring (<b>chan</b>ging <b>da</b>ta), **R**<b>epudi</b>ation (<b>deny</b>ing <b>a</b>n <b>act</b>ion), **I**<b>nform</b>ation <b>discl</b>osure (<b>lea</b>ks), **D**<b>eni</b>al <b>o</b>f <b>serv</b>ice (<b>mak</b>ing <b>i</b>t <b>unavai</b>lable), **E**<b>leva</b>tion <b>o</b>f <b>privi</b>lege (<b>gain</b>ing <b>mo</b>re <b>acc</b>ess).
**AWS**: <b>Thr</b>eat <b>Comp</b>oser <b>to</b>ol.

### Data sovereignty and residency
- **Residency**: <b>da</b>ta <b>mu</b>st <b>b</b>e **stored and processed in specific locations** (<b>f</b>or <b>exam</b>ple <b>on</b>ly <b>i</b>n EU <b>Regi</b>ons).
- **Sovereignty**: <b>da</b>ta <b>i</b>s <b>subj</b>ect <b>t</b>o **the laws of a jurisdiction**, <b>oft</b>en <b>wi</b>th <b>ext</b>ra <b>dema</b>nds <b>su</b>ch <b>a</b>s <b>limi</b>ting <b>clo</b>ud-<b>prov</b>ider <b>oper</b>ator <b>acc</b>ess <b>a</b>nd <b>keep</b>ing <b>ke</b>ys <b>und</b>er <b>cust</b>omer <b>cont</b>rol (CloudHSM, <b>Exte</b>rnal <b>K</b>ey <b>Sto</b>re).

### Responsible AI
<b>Buil</b>ding AI <b>th</b>at <b>i</b>s **safe** (<b>blo</b>cks <b>harm</b>ful <b>cont</b>ent), **fair** (<b>n</b>o <b>unj</b>ust <b>bi</b>as), **transparent** (<b>explai</b>nable, <b>docum</b>ented), **private** (<b>prot</b>ects <b>pers</b>onal <b>da</b>ta), <b>und</b>er **human oversight** (<b>appr</b>oval <b>f</b>or <b>consequ</b>ential <b>acti</b>ons) <b>a</b>nd **auditable** (<b>log</b>ged).
**AWS**: <b>Bedr</b>ock <b>Guard</b>rails, <b>invoc</b>ation <b>logg</b>ing, <b>St</b>ep <b>Funct</b>ions <b>appr</b>oval <b>workf</b>lows, SageMaker <b>Clar</b>ify <b>a</b>nd <b>Mod</b>el <b>Car</b>ds.

---

## Cost concepts

### Pricing levers
- **On-Demand**: <b>n</b>o <b>commi</b>tment, <b>high</b>est <b>un</b>it <b>pri</b>ce.
- **Savings Plans**: <b>com</b>mit <b>t</b>o $/<b>ho</b>ur <b>f</b>or 1–3 <b>yea</b>rs <b>f</b>or <b>u</b>p <b>t</b>o ~72% <b>o</b>ff (<b>Comp</b>ute SP <b>cov</b>ers EC2, <b>Farg</b>ate <b>a</b>nd <b>Lam</b>bda).
- **Reserved Instances / reserved capacity**: <b>com</b>mit <b>t</b>o <b>spec</b>ific <b>attri</b>butes. **Zonal RIs reserve capacity.**
- **Spot**: <b>spa</b>re <b>capa</b>city <b>a</b>t <b>u</b>p <b>t</b>o 90% <b>o</b>ff, <b>b</b>ut <b>c</b>an <b>b</b>e <b>recla</b>imed <b>wi</b>th 2 <b>minu</b>tes' <b>not</b>ice.
- **Serverless pay-per-use**: <b>n</b>o <b>id</b>le <b>co</b>st.
- <b>Al</b>so: **Graviton** (<b>chea</b>per CPUs), **right-sizing**, **storage tiering**, **reducing data transfer**, **licensing** (BYOL, <b>bri</b>ng <b>yo</b>ur <b>o</b>wn <b>lice</b>nse, <b>o</b>r <b>mo</b>ve <b>t</b>o <b>op</b>en <b>sou</b>rce).

### Unit economics, showback and chargeback
- **Unit economics**: <b>co</b>st <b>p</b>er <b>busi</b>ness <b>un</b>it <b>o</b>f <b>val</b>ue (<b>p</b>er <b>cust</b>omer, <b>p</b>er <b>ord</b>er, <b>p</b>er API <b>ca</b>ll). <b>Sho</b>ws <b>whet</b>her <b>gro</b>wth <b>i</b>s <b>effic</b>ient.
- **Showback**: *<b>sh</b>ow* <b>ea</b>ch <b>te</b>am <b>i</b>ts <b>clo</b>ud <b>cos</b>ts.
- **Chargeback**: <b>actu</b>ally *<b>bi</b>ll* <b>ea</b>ch <b>te</b>am <b>inter</b>nally.

### Data transfer costs
- **Into AWS**: <b>fr</b>ee.
- **Within one AZ** <b>o</b>n <b>priv</b>ate IPs: <b>fr</b>ee.
- **Between AZs**: <b>char</b>ged <b>p</b>er GB <b>i</b>n **each direction**.
- **Between Regions** <b>a</b>nd **out to the internet**: <b>char</b>ged <b>p</b>er GB.
- **NAT gateway** <b>a</b>nd **Transit Gateway** <b>a</b>dd **per-GB processing fees** <b>o</b>n <b>t</b>op.
- **CloudFront egress** <b>i</b>s <b>usua</b>lly <b>chea</b>per <b>th</b>an <b>serv</b>ing <b>dire</b>ctly, <b>a</b>nd S3 → CloudFront <b>i</b>s <b>fr</b>ee.

---

## Migration and continuity concepts

### Migration strategies (7 Rs)
- **Retire**: <b>swi</b>tch <b>o</b>ff.
- **Retain**: <b>ke</b>ep <b>o</b>n-<b>pr</b>em <b>f</b>or <b>n</b>ow.
- **Rehost**: <b>li</b>ft <b>a</b>nd <b>shi</b>ft <b>t</b>o EC2 <b>uncha</b>nged.
- **Relocate**: <b>mo</b>ve <b>a</b> <b>who</b>le <b>hyper</b>visor <b>plat</b>form (VMware → VMware <b>Clo</b>ud <b>o</b>n AWS).
- **Replatform**: <b>li</b>ft, <b>tin</b>ker <b>a</b>nd <b>shi</b>ft, <b>wi</b>th <b>sma</b>ll <b>chan</b>ges <b>t</b>o <b>u</b>se <b>mana</b>ged <b>serv</b>ices (<b>se</b>lf-<b>r</b>un DB → RDS).
- **Repurchase**: <b>repl</b>ace <b>wi</b>th SaaS.
- **Refactor**: <b>r</b>e-<b>archi</b>tect <b>t</b>o <b>clo</b>ud-<b>nat</b>ive.

### Migration phases
1. **Assess**: <b>busi</b>ness <b>ca</b>se <b>a</b>nd <b>readi</b>ness (<b>Migra</b>tion <b>Evalu</b>ator).
2. **Mobilize**: <b>disco</b>very, <b>portf</b>olio <b>anal</b>ysis, <b>depen</b>dency <b>mapp</b>ing, <b>land</b>ing <b>zo</b>ne, <b>wa</b>ve <b>plan</b>ning, <b>pil</b>ot <b>migra</b>tions.
3. **Migrate and modernize**: <b>mo</b>ve <b>i</b>n <b>wav</b>es <b>a</b>nd <b>c</b>ut <b>ov</b>er.

### Wave planning
<b>Grou</b>ping <b>applic</b>ations <b>in</b>to **batches ("waves")** <b>th</b>at <b>mo</b>ve <b>toge</b>ther. <b>Ap</b>ps <b>th</b>at <b>ta</b>lk <b>t</b>o <b>ea</b>ch <b>oth</b>er <b>heav</b>ily <b>g</b>o <b>i</b>n **the same wave**, <b>s</b>o <b>a</b> <b>cha</b>tty <b>conne</b>ction <b>doe</b>sn't <b>e</b>nd <b>u</b>p <b>stret</b>ched <b>betw</b>een <b>o</b>n-<b>pr</b>em <b>a</b>nd <b>clo</b>ud.

### RPO and RTO
- **RPO** (<b>Reco</b>very <b>Poi</b>nt <b>Objec</b>tive): **maximum acceptable data loss**, <b>meas</b>ured <b>i</b>n <b>ti</b>me. <b>Dri</b>ven <b>b</b>y <b>h</b>ow <b>oft</b>en <b>da</b>ta <b>i</b>s <b>cop</b>ied.
- **RTO** (<b>Reco</b>very <b>Ti</b>me <b>Objec</b>tive): **maximum acceptable downtime**. <b>Dri</b>ven <b>b</b>y <b>h</b>ow <b>mu</b>ch <b>i</b>s <b>p</b>re-<b>provis</b>ioned <b>a</b>nd <b>h</b>ow <b>autom</b>ated <b>reco</b>very <b>i</b>s.

### DR strategies
<b>Fr</b>om <b>chea</b>pest/<b>slow</b>est <b>t</b>o <b>mo</b>st <b>expen</b>sive/<b>fast</b>est:
1. **Backup and restore**: <b>on</b>ly <b>cop</b>ies <b>i</b>n <b>t</b>he DR <b>Reg</b>ion. <b>Rebu</b>ild <b>o</b>n <b>disa</b>ster (RPO/RTO <b>hou</b>rs).
2. **Pilot light**: <b>da</b>ta <b>repli</b>cated <b>li</b>ve, <b>comp</b>ute <b>o</b>ff. <b>Sta</b>rt <b>i</b>t <b>o</b>n <b>disa</b>ster (RPO <b>minu</b>tes, RTO <b>te</b>ns <b>o</b>f <b>minu</b>tes).
3. **Warm standby**: <b>fu</b>ll <b>sta</b>ck <b>runn</b>ing <b>a</b>t <b>sma</b>ll <b>sca</b>le. <b>Sca</b>le <b>u</b>p <b>o</b>n <b>disa</b>ster (RPO <b>seco</b>nds, RTO <b>minu</b>tes).
4. **Multi-site active/active**: <b>fu</b>ll <b>sca</b>le <b>every</b>where, <b>a</b>ll <b>serv</b>ing (RPO/RTO <b>ne</b>ar <b>ze</b>ro).

### Chaos engineering
<b>Delibe</b>rately **injecting failures in a controlled way** <b>t</b>o <b>pro</b>ve <b>t</b>he <b>sys</b>tem <b>surv</b>ives <b>th</b>em:
1. <b>Def</b>ine **steady state** (<b>measu</b>rable <b>nor</b>mal).
2. <b>Fo</b>rm <b>a</b> **hypothesis** ("<b>los</b>ing <b>a</b>n AZ <b>w</b>on't <b>bre</b>ak <b>ste</b>ady <b>sta</b>te").
3. <b>R</b>un <b>t</b>he <b>exper</b>iment <b>wi</b>th <b>a</b> <b>sma</b>ll **blast radius** <b>a</b>nd **stop conditions**.
4. <b>Lea</b>rn <b>a</b>nd <b>f</b>ix, <b>th</b>en <b>auto</b>mate.
**AWS**: <b>Fau</b>lt <b>Injec</b>tion <b>Serv</b>ice (FIS).

### Ransomware resilience
<b>Attac</b>kers <b>t</b>ry <b>t</b>o <b>dest</b>roy <b>back</b>ups <b>fir</b>st. <b>Defe</b>nses:
- **Immutable (WORM) backups**: <b>Obj</b>ect <b>Lo</b>ck, <b>Bac</b>kup <b>Vau</b>lt <b>Lo</b>ck, EBS <b>snap</b>shot <b>lo</b>ck.
- <b>A</b>n **isolated recovery account** (<b>logic</b>ally <b>a</b>ir-<b>gap</b>ped <b>vau</b>lt).
- **MFA and least privilege** <b>o</b>n <b>dele</b>tion.
- **Detection** (GuardDuty).
- **Regularly tested restores**.

---

## Operations concepts

### Infrastructure as Code and policy as code
- **IaC**: <b>infrast</b>ructure <b>defi</b>ned <b>i</b>n <b>fil</b>es (CloudFormation, CDK, <b>Terra</b>form), <b>vers</b>ion-<b>contr</b>olled <b>a</b>nd <b>depl</b>oyed <b>automat</b>ically. <b>Repea</b>table, <b>revie</b>wable, <b>rebuil</b>dable.
- **Policy as code**: <b>rul</b>es ("<b>a</b>ll <b>datab</b>ases <b>encry</b>pted") <b>writ</b>ten <b>a</b>s <b>co</b>de <b>a</b>nd <b>chec</b>ked <b>automat</b>ically. <b>I</b>n CI: <b>c</b>fn-<b>gua</b>rd, CDK <b>Aspe</b>cts. <b>A</b>t <b>dep</b>loy: CloudFormation <b>Hoo</b>ks. <b>A</b>t <b>runt</b>ime: <b>Con</b>fig <b>rul</b>es. <b>A</b>t <b>t</b>he API: SCPs.

### Declarative vs imperative
- **Declarative**: <b>desc</b>ribe **what you want** (<b>e</b>nd <b>sta</b>te), <b>a</b>nd <b>t</b>he <b>to</b>ol <b>figu</b>res <b>o</b>ut <b>h</b>ow. CloudFormation, <b>Terra</b>form.
- **Imperative**: <b>wri</b>te **the steps** <b>t</b>o <b>g</b>et <b>the</b>re. <b>Scri</b>pts, SDK <b>cal</b>ls. (CDK <b>le</b>ts <b>y</b>ou <b>wri</b>te <b>imper</b>ative <b>co</b>de <b>th</b>at **produces** <b>a</b> <b>declar</b>ative CloudFormation <b>temp</b>late.)

### CI/CD and DevSecOps
- **CI**: <b>eve</b>ry <b>cha</b>nge <b>i</b>s <b>automat</b>ically <b>bui</b>lt <b>a</b>nd <b>tes</b>ted.
- **CD**: <b>eve</b>ry <b>pass</b>ing <b>cha</b>nge <b>i</b>s <b>automat</b>ically <b>depl</b>oyed (<b>poss</b>ibly <b>aft</b>er <b>appr</b>oval).
- **DevSecOps**: <b>secu</b>rity <b>bui</b>lt <b>in</b>to <b>t</b>he <b>pipe</b>line: <b>scan</b>ning <b>co</b>de, <b>depend</b>encies <b>a</b>nd <b>ima</b>ges; **signing** <b>artif</b>acts; <b>lea</b>st-<b>privi</b>lege <b>dep</b>loy <b>rol</b>es. **Promote the same artifact** <b>thro</b>ugh <b>d</b>ev → <b>te</b>st → <b>pr</b>od.

### Deployment strategies
- **All-at-once**: <b>fa</b>st, <b>b</b>ut <b>ever</b>yone <b>i</b>s <b>affe</b>cted <b>i</b>f <b>i</b>t's <b>b</b>ad.
- **Rolling**: <b>repl</b>ace <b>i</b>n <b>batc</b>hes.
- **Blue/green**: <b>r</b>un <b>t</b>he <b>n</b>ew <b>vers</b>ion <b>along</b>side <b>t</b>he <b>o</b>ld, <b>swi</b>tch <b>traf</b>fic <b>ov</b>er, <b>swi</b>tch <b>ba</b>ck <b>insta</b>ntly <b>i</b>f <b>nee</b>ded.
- **Canary**: <b>a</b> <b>sma</b>ll <b>perce</b>ntage <b>o</b>f <b>traf</b>fic <b>fir</b>st, <b>th</b>en <b>t</b>he <b>re</b>st.
- **Linear**: <b>shi</b>ft <b>traf</b>fic <b>i</b>n <b>equ</b>al <b>ste</b>ps.
<b>A</b>ll <b>o</b>f <b>the</b>se <b>c</b>an **roll back automatically** <b>wh</b>en CloudWatch <b>ala</b>rms <b>fi</b>re.

### Observability
<b>Underst</b>anding <b>a</b> <b>sys</b>tem's <b>inte</b>rnal <b>sta</b>te <b>fr</b>om <b>i</b>ts <b>outp</b>uts:
- **Metrics**: <b>numb</b>ers <b>ov</b>er <b>ti</b>me.
- **Logs**: <b>eve</b>nt <b>reco</b>rds.
- **Traces**: <b>o</b>ne <b>requ</b>est's <b>pa</b>th <b>acr</b>oss <b>serv</b>ices, <b>wi</b>th <b>timi</b>ngs.
<b>U</b>se **standardized instrumentation** (**OpenTelemetry** / ADOT) <b>s</b>o <b>a</b>ll <b>serv</b>ices <b>rep</b>ort <b>t</b>he <b>sa</b>me <b>w</b>ay.

### SLI, SLO and SLA
- **SLI**: <b>t</b>he <b>measur</b>ement (<b>f</b>or <b>exam</b>ple <b>t</b>he % <b>o</b>f <b>requ</b>ests <b>ser</b>ved <b>und</b>er 300 <b>m</b>s).
- **SLO**: <b>t</b>he <b>inte</b>rnal <b>tar</b>get (99.9% <b>ov</b>er 30 <b>da</b>ys).
- **SLA**: <b>t</b>he <b>contra</b>ctual <b>prom</b>ise <b>wi</b>th <b>penal</b>ties (<b>loo</b>ser <b>th</b>an <b>t</b>he SLO).
- **Error budget** = 1 − SLO. <b>A</b>t 99.9%, <b>abo</b>ut 43 <b>minu</b>tes <b>o</b>f <b>fail</b>ure <b>p</b>er <b>mon</b>th. **Burn rate** = <b>h</b>ow <b>fa</b>st <b>y</b>ou're <b>usi</b>ng <b>i</b>t.

### Synthetic monitoring and RUM
- **Synthetic monitoring**: <b>scri</b>pts <b>th</b>at **pretend to be users** <b>o</b>n <b>a</b> <b>sche</b>dule (CloudWatch <b>Synth</b>etics <b>cana</b>ries). <b>Th</b>ey <b>cat</b>ch <b>prob</b>lems <b>ev</b>en <b>wi</b>th <b>n</b>o <b>re</b>al <b>traf</b>fic.
- **RUM** (<b>re</b>al <b>us</b>er <b>monit</b>oring): <b>meas</b>ures **actual users'** <b>brow</b>ser <b>exper</b>ience (<b>lo</b>ad <b>tim</b>es, <b>err</b>ors <b>b</b>y <b>coun</b>try <b>o</b>r <b>brow</b>ser).

### Runbooks and automated remediation
- **Runbook**: <b>a</b> <b>docum</b>ented <b>proce</b>dure <b>f</b>or <b>a</b>n <b>operat</b>ional <b>ta</b>sk <b>o</b>r <b>inci</b>dent.
- **Automated runbook**: <b>t</b>he <b>sa</b>me <b>proce</b>dure <b>a</b>s <b>co</b>de (**SSM Automation**), <b>trigg</b>ered <b>b</b>y <b>ala</b>rms, <b>eve</b>nts <b>o</b>r <b>Con</b>fig <b>rul</b>es, <b>wi</b>th **safety limits** (<b>ra</b>te <b>cont</b>rol, <b>err</b>or <b>thres</b>holds, <b>appro</b>vals).

### Service quotas and capacity planning
<b>Eve</b>ry AWS <b>acco</b>unt <b>h</b>as **limits** (<b>f</b>or <b>exam</b>ple vCPUs <b>p</b>er <b>inst</b>ance <b>fam</b>ily). <b>Moni</b>tor <b>usa</b>ge <b>agai</b>nst <b>quo</b>tas, <b>rai</b>se <b>th</b>em **before** <b>b</b>ig <b>laun</b>ches, <b>a</b>nd **pre-raise them in DR Regions**, <b>whe</b>re <b>defa</b>ults <b>m</b>ay <b>b</b>e <b>l</b>ow. <b>U</b>se <b>Serv</b>ice <b>Quo</b>tas <b>templ</b>ates <b>f</b>or <b>n</b>ew <b>acco</b>unts.

---

## AI architecture concepts

### Foundation models and inference
- **Foundation model (FM)**: <b>a</b> <b>lar</b>ge <b>p</b>re-<b>trai</b>ned <b>mod</b>el (<b>f</b>or <b>exam</b>ple <b>a</b>n LLM) <b>th</b>at <b>y</b>ou <b>u</b>se <b>thro</b>ugh <b>a</b>n API.
- **Inference**: <b>send</b>ing <b>inp</b>ut <b>a</b>nd <b>gett</b>ing <b>out</b>put, <b>pa</b>id <b>p</b>er <b>tok</b>en (<b>a</b> <b>tok</b>en <b>i</b>s <b>abo</b>ut ¾ <b>o</b>f <b>a</b> <b>wo</b>rd).
- **Bedrock options**: **on-demand** (<b>p</b>ay <b>p</b>er <b>tok</b>en, <b>sha</b>red <b>capa</b>city), **Provisioned Throughput** (<b>dedic</b>ated <b>capa</b>city), **batch** (<b>abo</b>ut 50% <b>chea</b>per, <b>asynch</b>ronous), <b>a</b>nd **cross-Region inference profiles** (<b>rou</b>te <b>t</b>o <b>oth</b>er <b>Regi</b>ons <b>i</b>n <b>t</b>he <b>sa</b>me <b>geogr</b>aphy <b>f</b>or <b>mo</b>re <b>capa</b>city).

### RAG
**Retrieval-Augmented Generation**: <b>gi</b>ve <b>t</b>he <b>mod</b>el **your own documents at question time** <b>inst</b>ead <b>o</b>f <b>retra</b>ining <b>i</b>t.
- **Ingestion**: <b>par</b>se <b>docum</b>ents → <b>spl</b>it <b>in</b>to **chunks** → <b>tu</b>rn <b>ea</b>ch <b>chu</b>nk <b>in</b>to <b>a</b>n **embedding** (<b>a</b> <b>vec</b>tor <b>o</b>f <b>numb</b>ers <b>repres</b>enting <b>mean</b>ing) → <b>sto</b>re <b>i</b>n <b>a</b> **vector database** <b>wi</b>th <b>meta</b>data.
- **Retrieval**: <b>emb</b>ed <b>t</b>he <b>ques</b>tion → <b>fi</b>nd <b>t</b>he <b>mo</b>st <b>simi</b>lar <b>chu</b>nks (<b>vec</b>tor <b>o</b>r <b>hyb</b>rid <b>sea</b>rch, <b>meta</b>data <b>filt</b>ers, <b>reran</b>king) → <b>p</b>ut <b>th</b>em <b>i</b>n <b>t</b>he <b>pro</b>mpt → <b>t</b>he <b>mod</b>el <b>answ</b>ers <b>wi</b>th <b>citat</b>ions.
**AWS**: <b>Bedr</b>ock <b>Knowl</b>edge <b>Bas</b>es, <b>wi</b>th OpenSearch, <b>Aur</b>ora <b>pgve</b>ctor <b>o</b>r S3 <b>Vect</b>ors.

### AI agents
**What**: <b>a</b>n LLM <b>i</b>n <b>a</b> <b>lo</b>op <b>th</b>at **plans, calls tools** (APIs, <b>datab</b>ases), <b>rea</b>ds <b>t</b>he <b>resu</b>lts, <b>a</b>nd <b>conti</b>nues <b>unt</b>il <b>a</b> <b>ta</b>sk <b>i</b>s <b>do</b>ne. <b>Age</b>nts <b>ne</b>ed **memory**, **identity** (<b>who</b>se <b>permis</b>sions <b>th</b>ey <b>a</b>ct <b>wi</b>th), **least-privilege tool access**, **session isolation**, **guardrails** <b>a</b>nd **human approval** <b>f</b>or <b>ris</b>ky <b>acti</b>ons.
**AWS**: <b>Bedr</b>ock AgentCore, <b>Bedr</b>ock <b>Age</b>nts.

### Guardrails
**What**: <b>filt</b>ers <b>appl</b>ied <b>t</b>o <b>mod</b>el **inputs and outputs**: <b>harm</b>ful <b>cont</b>ent, **denied topics**, **PII masking**, **prompt-injection detection**, **grounding checks** (<b>bloc</b>king <b>answ</b>ers <b>n</b>ot <b>suppo</b>rted <b>b</b>y <b>t</b>he <b>sou</b>rce <b>docum</b>ents).
**AWS**: <b>Bedr</b>ock <b>Guard</b>rails (<b>enforc</b>eable <b>wi</b>th <b>a</b>n IAM <b>condi</b>tion).

### Model monitoring
<b>Watc</b>hing AI <b>i</b>n <b>produ</b>ction: **latency** (<b>inclu</b>ding <b>ti</b>me <b>t</b>o <b>fir</b>st <b>tok</b>en), <b>err</b>ors, <b>throt</b>tles, **token usage**, **answer quality**, **drift** (<b>li</b>ve <b>da</b>ta <b>diver</b>ging <b>fr</b>om <b>trai</b>ning <b>da</b>ta), <b>a</b>nd <b>f</b>or <b>age</b>nts **task success** <b>a</b>nd **tool failures**.
**AWS**: CloudWatch, SageMaker <b>Mod</b>el <b>Moni</b>tor, AgentCore <b>Observa</b>bility.
