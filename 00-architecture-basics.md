# Architecture Basics for SAP (the 101 layer)

> <b>Pla</b>in-<b>Engl</b>ish <b>explan</b>ations <b>o</b>f <b>t</b>he <b>archit</b>ecture <b>patt</b>erns, <b>distri</b>buted-<b>syst</b>ems <b>ide</b>as, <b>netwo</b>rking, <b>secu</b>rity, <b>co</b>st, <b>migra</b>tion <b>a</b>nd <b>opera</b>tions <b>conc</b>epts <b>t</b>he SAP-C03 <b>not</b>es <b>re</b>ly <b>o</b>n. <b>Clo</b>ud <b>Practi</b>tioner <b>bas</b>ics <b>a</b>re <b>le</b>ft <b>o</b>ut. <b>T</b>he <b>fir</b>st <b>ment</b>ion <b>o</b>f <b>ea</b>ch <b>conc</b>ept <b>i</b>n <b>t</b>he <b>dom</b>ain <b>fil</b>es <b>lin</b>ks <b>ba</b>ck <b>he</b>re. <b>Abbrevi</b>ations <b>a</b>re <b>i</b>n [00-abbreviations-glossary.md](00-abbreviations-glossary.md).

## How SAP questions think

SAP <b>quest</b>ions <b>a</b>re <b>lo</b>ng <b>scena</b>rios <b>wi</b>th <b>seve</b>ral <b>val</b>id-<b>look</b>ing <b>answ</b>ers. <b>Pi</b>ck <b>t</b>he <b>o</b>ne <b>th</b>at <b>mee</b>ts **every** <b>sta</b>ted <b>requir</b>ement (<b>Reco</b>very <b>Ti</b>me <b>Objec</b>tive [RTO]/RPO, <b>compl</b>iance, <b>sca</b>le, <b>late</b>ncy) <b>wi</b>th <b>t</b>he **least operational overhead** <b>a</b>nd **lowest cost**, <b>usi</b>ng **managed, multi-account, automated** <b>patt</b>erns. <b>Elimi</b>nate <b>answ</b>ers <b>th</b>at <b>bre</b>ak <b>a</b> <b>sin</b>gle <b>const</b>raint (<b>e</b>.g., <b>a</b> <b>n</b>on-<b>encry</b>pted <b>pa</b>th, <b>a</b> <b>sin</b>gle <b>poi</b>nt <b>o</b>f <b>fail</b>ure, <b>a</b> <b>man</b>ual <b>st</b>ep, <b>a</b>n <b>unsupp</b>orted <b>feat</b>ure).

| <b>Phr</b>ase | <b>Usua</b>lly <b>mea</b>ns |
|---|---|
| "<b>lea</b>st <b>operat</b>ional <b>over</b>head" | <b>Mana</b>ged/<b>serve</b>rless, <b>nat</b>ive <b>integr</b>ations, <b>n</b>o <b>cus</b>tom <b>co</b>de |
| "<b>mo</b>st <b>co</b>st-<b>effec</b>tive" | <b>Chea</b>pest <b>opt</b>ion <b>meet</b>ing <b>a</b>ll <b>requir</b>ements (<b>wat</b>ch <b>da</b>ta <b>tran</b>sfer, <b>Netw</b>ork <b>Addr</b>ess <b>Transl</b>ation [NAT], <b>licen</b>sing) |
| "<b>mini</b>mal <b>chan</b>ges <b>t</b>o <b>t</b>he <b>applic</b>ation" | <b>Reh</b>ost/<b>repla</b>tform; <b>avo</b>id <b>refac</b>tors |
| "<b>acr</b>oss <b>ma</b>ny <b>acco</b>unts / <b>organi</b>zation" | <b>Organiz</b>ations, <b>Cont</b>rol <b>Tow</b>er, <b>Stack</b>Sets, RAM, <b>deleg</b>ated <b>adm</b>ins, <b>Serv</b>ice <b>Cont</b>rol <b>Pol</b>icy (SCP)/<b>Reso</b>urce <b>Cont</b>rol <b>Pol</b>icy (RCP) |
| "<b>mul</b>ti-<b>Reg</b>ion <b>act</b>ive-<b>act</b>ive" | <b>Glo</b>bal <b>tab</b>les/<b>Glo</b>bal <b>Data</b>base, <b>Rou</b>te 53/<b>Glo</b>bal <b>Accele</b>rator, <b>da</b>ta <b>replic</b>ation |
| "<b>ne</b>ar-<b>ze</b>ro RPO/RTO" | <b>Synchr</b>onous/<b>ne</b>ar-<b>re</b>al-<b>ti</b>me <b>replic</b>ation, <b>wa</b>rm/<b>h</b>ot <b>stan</b>dby, <b>autom</b>ated <b>fail</b>over |

---

## Distributed systems and application patterns

### Event-driven architecture
<b>Produ</b>cers <b>em</b>it **events**; <b>consu</b>mers <b>rea</b>ct <b>asynchr</b>onously <b>v</b>ia <b>bus</b>es (<b>EventB</b>ridge), <b>top</b>ics (SNS), <b>que</b>ues (SQS) <b>o</b>r <b>stre</b>ams (<b>Kine</b>sis/<b>Mana</b>ged <b>Strea</b>ming <b>f</b>or <b>Apa</b>che <b>Kaf</b>ka [MSK]). <b>Loos</b>ely <b>coup</b>led <b>a</b>nd <b>indepen</b>dently <b>scal</b>able.

### Delivery guarantees
- **At-most-once**: <b>m</b>ay <b>lo</b>se <b>mess</b>ages, <b>nev</b>er <b>dupli</b>cates.
- **At-least-once**: <b>nev</b>er <b>los</b>es, <b>m</b>ay <b>dupli</b>cate (SQS <b>stan</b>dard, SNS, <b>EventB</b>ridge, <b>Kine</b>sis, <b>Lam</b>bda <b>asy</b>nc) → <b>consu</b>mers <b>mu</b>st <b>b</b>e **idempotent**.
- **Exactly-once processing**: <b>dedupli</b>cation <b>wit</b>hin <b>a</b> <b>win</b>dow (SQS <b>Fir</b>st-<b>I</b>n, <b>Fir</b>st-<b>O</b>ut [FIFO], SNS FIFO, <b>St</b>ep <b>Funct</b>ions <b>Stan</b>dard).

### Ordering
**Total ordering** <b>i</b>s <b>expen</b>sive; <b>mo</b>st <b>syst</b>ems <b>gi</b>ve **per-key ordering**: SQS FIFO <b>p</b>er **message group**, <b>Kine</b>sis <b>p</b>er **partition key/shard**, <b>Kaf</b>ka <b>p</b>er <b>parti</b>tion, <b>Dyna</b>moDB <b>Stre</b>ams <b>p</b>er <b>it</b>em.

### Idempotency
<b>A</b>n <b>opera</b>tion <b>repe</b>ated <b>giv</b>es <b>t</b>he <b>sa</b>me <b>res</b>ult. <b>Imple</b>ment <b>wi</b>th <b>idempo</b>tency <b>ke</b>ys <b>sto</b>red <b>i</b>n <b>Dyna</b>moDB (<b>condit</b>ional <b>wri</b>tes), <b>natu</b>ral <b>ke</b>ys, <b>o</b>r <b>Power</b>tools <b>idempo</b>tency.

### Stateless vs stateful
<b>State</b>less <b>serv</b>ices <b>ke</b>ep <b>n</b>o <b>sess</b>ion <b>da</b>ta <b>loca</b>lly (<b>extern</b>alize <b>t</b>o <b>Dyna</b>moDB, <b>Elasti</b>Cache, <b>Sim</b>ple <b>Stor</b>age <b>Serv</b>ice [S3]), <b>s</b>o <b>insta</b>nces/<b>conta</b>iners/<b>funct</b>ions <b>c</b>an <b>sca</b>le <b>a</b>nd <b>b</b>e <b>repl</b>aced <b>fre</b>ely.

### Orchestration vs choreography
**Orchestration**: <b>a</b> <b>cent</b>ral <b>work</b>flow (<b>St</b>ep <b>Funct</b>ions) <b>cal</b>ls <b>ste</b>ps <b>a</b>nd <b>hand</b>les <b>retr</b>ies/<b>compen</b>sation. **Choreography**: <b>serv</b>ices <b>rea</b>ct <b>t</b>o <b>ea</b>ch <b>othe</b>r's <b>eve</b>nts (<b>EventB</b>ridge) <b>wi</b>th <b>n</b>o <b>cent</b>ral <b>contr</b>oller.

### Durable execution
<b>Lo</b>ng-<b>runn</b>ing <b>workf</b>lows <b>th</b>at **checkpoint progress** <b>a</b>nd <b>surv</b>ive <b>fail</b>ures/<b>rest</b>arts, <b>resu</b>ming <b>whe</b>re <b>th</b>ey <b>le</b>ft <b>o</b>ff (<b>St</b>ep <b>Funct</b>ions <b>Stan</b>dard; <b>Lam</b>bda <b>dura</b>ble <b>funct</b>ions; <b>wai</b>ts <b>f</b>or <b>callb</b>acks <b>with</b>out <b>pay</b>ing <b>f</b>or <b>id</b>le <b>comp</b>ute).

### Saga and compensation
<b>A</b> <b>distri</b>buted <b>transa</b>ction <b>spl</b>it <b>in</b>to <b>loc</b>al <b>ste</b>ps, <b>ea</b>ch <b>wi</b>th <b>a</b> **compensating action** <b>t</b>o <b>un</b>do <b>i</b>t <b>i</b>f <b>a</b> <b>lat</b>er <b>st</b>ep <b>fai</b>ls (<b>implem</b>ented <b>wi</b>th <b>St</b>ep <b>Funct</b>ions).

### Microservices and service mesh
<b>Sma</b>ll, <b>indepen</b>dently <b>deplo</b>yable <b>serv</b>ices <b>own</b>ing <b>the</b>ir <b>da</b>ta. <b>A</b> **service mesh** <b>hand</b>les <b>serv</b>ice-<b>t</b>o-<b>serv</b>ice <b>disco</b>very, <b>traf</b>fic <b>rout</b>ing, <b>retr</b>ies, <b>mut</b>ual TLS (<b>mT</b>LS) <b>a</b>nd <b>observa</b>bility <b>outs</b>ide <b>a</b>pp <b>co</b>de (<b>Virt</b>ual <b>Priv</b>ate <b>Clo</b>ud [VPC] <b>Latt</b>ice, <b>Elas</b>tic <b>Conta</b>iner <b>Serv</b>ice [ECS] <b>Serv</b>ice <b>Conn</b>ect, <b>Ist</b>io).

### Multi-tenancy and tenant isolation
<b>O</b>ne <b>sys</b>tem <b>serv</b>ing <b>ma</b>ny <b>custo</b>mers (<b>tena</b>nts). **Silo** (<b>dedic</b>ated <b>resou</b>rces <b>p</b>er <b>ten</b>ant: <b>stron</b>gest <b>isola</b>tion, <b>high</b>est <b>co</b>st), **pool** (<b>sha</b>red <b>resou</b>rces <b>wi</b>th <b>ten</b>ant ID <b>partit</b>ioning: <b>chea</b>pest, <b>nee</b>ds <b>str</b>ong <b>logi</b>cal <b>isola</b>tion), **bridge** (<b>m</b>ix). <b>Isola</b>tion <b>too</b>ls: <b>p</b>er-<b>ten</b>ant <b>acco</b>unts/VPCs/<b>tab</b>les, <b>r</b>ow-<b>lev</b>el <b>secu</b>rity, <b>Iden</b>tity <b>a</b>nd <b>Acc</b>ess <b>Manag</b>ement (IAM) <b>poli</b>cies <b>wi</b>th <b>ten</b>ant <b>ta</b>gs (ABAC), <b>ten</b>ant-<b>spec</b>ific <b>K</b>ey <b>Manag</b>ement <b>Serv</b>ice (KMS) <b>ke</b>ys, <b>Cogn</b>ito <b>ten</b>ant <b>cla</b>ims. **Noisy neighbor** = <b>o</b>ne <b>ten</b>ant <b>hurt</b>ing <b>othe</b>rs' <b>perfor</b>mance.

### Strangler fig pattern
<b>Increme</b>ntally <b>repl</b>ace <b>a</b> <b>leg</b>acy <b>sys</b>tem <b>b</b>y <b>rout</b>ing <b>spec</b>ific <b>feat</b>ures <b>t</b>o <b>n</b>ew <b>serv</b>ices (<b>v</b>ia <b>Applic</b>ation <b>Progra</b>mming <b>Inter</b>face [API] <b>Gate</b>way/<b>Applic</b>ation <b>Lo</b>ad <b>Bala</b>ncer [ALB] <b>rout</b>ing) <b>unt</b>il <b>t</b>he <b>o</b>ld <b>sys</b>tem <b>c</b>an <b>b</b>e <b>reti</b>red.

### Anti-corruption layer
<b>A</b> <b>transl</b>ation <b>lay</b>er <b>betw</b>een <b>a</b> <b>n</b>ew <b>sys</b>tem <b>a</b>nd <b>a</b> <b>leg</b>acy <b>o</b>ne <b>s</b>o <b>leg</b>acy <b>mod</b>els <b>don</b>'t <b>le</b>ak <b>in</b>to <b>n</b>ew <b>co</b>de.

### Caching patterns
<b>La</b>zy <b>load</b>ing (<b>cac</b>he-<b>asi</b>de), <b>wri</b>te-<b>thro</b>ugh, <b>wri</b>te-<b>beh</b>ind, TTLs; <b>Cont</b>ent <b>Deli</b>very <b>Netw</b>ork (CDN) <b>ed</b>ge <b>cach</b>ing; <b>cach</b>ing <b>redu</b>ces <b>late</b>ncy, <b>lo</b>ad <b>a</b>nd <b>co</b>st <b>b</b>ut <b>ad</b>ds <b>stale</b>ness.

### Resilience patterns
**Retries with exponential backoff and jitter**, **timeouts**, **circuit breakers** (<b>st</b>op <b>call</b>ing <b>a</b> <b>fail</b>ing <b>depen</b>dency), **bulkheads** (<b>isol</b>ate <b>reso</b>urce <b>poo</b>ls <b>s</b>o <b>o</b>ne <b>fail</b>ure <b>does</b>n't <b>si</b>nk <b>a</b>ll), **rate limiting/throttling**, **load shedding**, **static stability** (<b>ke</b>ep <b>work</b>ing <b>with</b>out <b>need</b>ing <b>cont</b>rol-<b>pla</b>ne <b>acti</b>ons <b>dur</b>ing <b>fail</b>ures), **cell-based architecture** (<b>indepe</b>ndent <b>cop</b>ies <b>serv</b>ing <b>subs</b>ets <b>o</b>f <b>custo</b>mers), **graceful degradation**.

---

## Networking concepts

### CIDR planning and IPAM
<b>Pl</b>an <b>n</b>on-<b>overla</b>pping <b>Inte</b>rnet <b>Prot</b>ocol (IP) <b>ran</b>ges <b>f</b>or <b>a</b>ll <b>Virt</b>ual <b>Priv</b>ate <b>Clo</b>uds (VPCs) <b>a</b>nd <b>o</b>n-<b>pr</b>em <b>netw</b>orks <b>s</b>o <b>th</b>ey <b>c</b>an <b>b</b>e <b>conne</b>cted. **IP Address Manager (IPAM)** <b>alloc</b>ates <b>a</b>nd <b>tra</b>cks <b>ran</b>ges <b>centr</b>ally.

### Hub-and-spoke
<b>A</b> <b>cent</b>ral <b>h</b>ub (<b>Tran</b>sit <b>Gate</b>way/<b>Clo</b>ud WAN) <b>conn</b>ects <b>ma</b>ny <b>spo</b>kes (VPCs, <b>Virt</b>ual <b>Priv</b>ate <b>Netw</b>ork [VPN], <b>Dir</b>ect <b>Conn</b>ect), <b>wi</b>th <b>rou</b>te <b>tab</b>les <b>contro</b>lling <b>w</b>ho <b>tal</b>ks <b>t</b>o <b>wh</b>om. <b>Avo</b>ids <b>a</b> <b>fu</b>ll <b>me</b>sh <b>o</b>f <b>peer</b>ing <b>connec</b>tions.

### Transitive routing
<b>A</b> → <b>B</b> → <b>C</b> <b>traf</b>fic <b>thro</b>ugh <b>B</b>. **VPC peering is not transitive**; <b>Tran</b>sit <b>Gate</b>way <b>i</b>s.

### North-south vs east-west traffic
<b>I</b>n/<b>o</b>ut <b>o</b>f <b>yo</b>ur <b>netw</b>ork <b>v</b>s <b>betw</b>een <b>inte</b>rnal <b>workl</b>oads; <b>bo</b>th <b>m</b>ay <b>ne</b>ed <b>inspe</b>ction.

### BGP, ASN and routing preference
<b>Bor</b>der <b>Gate</b>way <b>Prot</b>ocol <b>excha</b>nges <b>rou</b>tes <b>f</b>or <b>Dir</b>ect <b>Conn</b>ect/VPN. <b>Influ</b>ence <b>pat</b>hs <b>wi</b>th **longest prefix match**, **AS-path prepending**, **local preference** (<b>Bor</b>der <b>Gate</b>way <b>Prot</b>ocol [BGP] <b>commun</b>ities) <b>a</b>nd <b>Mul</b>ti-<b>Ex</b>it <b>Discrim</b>inator (MED).

### Split-horizon DNS
<b>T</b>he <b>sa</b>me <b>dom</b>ain <b>na</b>me <b>reso</b>lves <b>t</b>o <b>diffe</b>rent <b>answ</b>ers <b>ins</b>ide <b>v</b>s <b>outs</b>ide <b>a</b> <b>netw</b>ork (<b>Rou</b>te 53 <b>priv</b>ate + <b>pub</b>lic <b>hos</b>ted <b>zon</b>es).

### Dual stack and IPv6
<b>Runn</b>ing <b>Inte</b>rnet <b>Prot</b>ocol <b>vers</b>ion 4 (IPv4) <b>a</b>nd <b>Inte</b>rnet <b>Prot</b>ocol <b>vers</b>ion 6 (IPv6) <b>toge</b>ther. IPv6 <b>addre</b>sses <b>a</b>re <b>glob</b>ally <b>uni</b>que <b>a</b>nd <b>plent</b>iful; <b>outb</b>ound-<b>on</b>ly <b>inte</b>rnet <b>v</b>ia **egress-only internet gateway**; **Network Address Translation IPv6-to-IPv4 (NAT64)/DNS IPv6-to-IPv4 synthesis (DNS64)** <b>le</b>ts IPv6-<b>on</b>ly <b>resou</b>rces <b>rea</b>ch IPv4 <b>serv</b>ices.

### Anycast
<b>O</b>ne IP <b>annou</b>nced <b>fr</b>om <b>ma</b>ny <b>locat</b>ions; <b>use</b>rs <b>rea</b>ch <b>t</b>he <b>near</b>est (<b>Glo</b>bal <b>Accele</b>rator, <b>Cloud</b>Front).

---

## Data concepts

### OLTP vs OLAP
<b>Transa</b>ctions (<b>Relat</b>ional <b>Data</b>base <b>Serv</b>ice [RDS], <b>Aur</b>ora, <b>Dyna</b>moDB) <b>v</b>s <b>analy</b>tics (<b>Reds</b>hift, <b>Ath</b>ena).

### Data lake and lakehouse
<b>A</b> **data lake** <b>sto</b>res <b>r</b>aw/<b>cura</b>ted <b>da</b>ta <b>i</b>n S3 <b>wi</b>th <b>a</b> <b>cata</b>log; <b>a</b> **lakehouse** <b>ad</b>ds <b>tab</b>le <b>form</b>ats (**Apache Iceberg**) <b>f</b>or <b>Atomi</b>city, <b>Consis</b>tency, <b>Isola</b>tion, <b>Durab</b>ility (ACID) <b>upda</b>tes, <b>sch</b>ema <b>evolu</b>tion <b>a</b>nd <b>ti</b>me <b>tra</b>vel, <b>quer</b>ied <b>b</b>y <b>mult</b>iple <b>engi</b>nes.

### Consistency models
**Strong** <b>consis</b>tency (<b>re</b>ad <b>retu</b>rns <b>lat</b>est <b>wri</b>te) <b>v</b>s **eventual** (<b>repl</b>icas <b>conv</b>erge <b>lat</b>er). <b>Mul</b>ti-<b>Reg</b>ion <b>replic</b>ation <b>i</b>s <b>usua</b>lly <b>asynch</b>ronous (<b>even</b>tual), <b>wi</b>th <b>conf</b>lict <b>resol</b>ution (<b>la</b>st <b>wri</b>ter <b>wi</b>ns) <b>unl</b>ess <b>usi</b>ng <b>stro</b>ngly <b>consi</b>stent <b>mul</b>ti-<b>Reg</b>ion <b>opti</b>ons.

### Replication lag
<b>Del</b>ay <b>bef</b>ore <b>repl</b>icas <b>rece</b>ive <b>chan</b>ges; <b>dri</b>ves <b>Reco</b>very <b>Poi</b>nt <b>Objec</b>tive (RPO) <b>f</b>or <b>asynch</b>ronous <b>Disa</b>ster <b>Reco</b>very (DR).

### Sharding/partitioning
<b>Split</b>ting <b>da</b>ta <b>acr</b>oss <b>nod</b>es <b>b</b>y <b>a</b> <b>k</b>ey <b>t</b>o <b>sca</b>le <b>horizo</b>ntally.

---

## Security concepts

### Least privilege, ABAC and RBAC
<b>Mini</b>mal <b>permis</b>sions; <b>attri</b>bute (<b>t</b>ag)-<b>bas</b>ed <b>v</b>s <b>ro</b>le-<b>bas</b>ed <b>acc</b>ess <b>cont</b>rol.

### Data perimeter
<b>A</b> <b>s</b>et <b>o</b>f <b>preve</b>ntive <b>guard</b>rails <b>s</b>o <b>on</b>ly **trusted identities** <b>acc</b>ess **trusted resources** <b>fr</b>om **expected networks**: <b>Serv</b>ice <b>Cont</b>rol <b>Poli</b>cies [SCPs] (<b>ident</b>ities), RCPs (<b>resou</b>rces), VPC <b>endp</b>oint <b>poli</b>cies (<b>netw</b>orks), <b>wi</b>th <b>condi</b>tions <b>li</b>ke `aws:PrincipalOrgID`, `aws:ResourceOrgID`, `aws:SourceVpce`.

### Encryption and key management
<b>A</b>t <b>re</b>st (KMS <b>ke</b>ys, <b>Clou</b>dHSM), <b>i</b>n <b>tran</b>sit (<b>Trans</b>port <b>Lay</b>er <b>Secu</b>rity [TLS] 1.2/1.3, <b>mT</b>LS), <b>enve</b>lope <b>encry</b>ption, <b>k</b>ey <b>rota</b>tion, <b>separ</b>ation <b>o</b>f <b>k</b>ey <b>adminis</b>trators <b>a</b>nd <b>use</b>rs.

### Post-quantum cryptography (PQC)
<b>Fut</b>ure <b>quan</b>tum <b>compu</b>ters <b>cou</b>ld <b>bre</b>ak <b>toda</b>y's <b>pub</b>lic-<b>k</b>ey <b>algor</b>ithms (RSA, ECC). **Post-Quantum Cryptography (PQC)** <b>algor</b>ithms <b>res</b>ist <b>th</b>at: **ML-KEM** (<b>Mod</b>ule-<b>Latt</b>ice-<b>Bas</b>ed <b>K</b>ey-<b>Encapsu</b>lation <b>Mecha</b>nism, <b>Fede</b>ral <b>Inform</b>ation <b>Proce</b>ssing <b>Stand</b>ards [FIPS] 203) <b>f</b>or <b>k</b>ey <b>exch</b>ange (<b>e</b>.g., <b>hyb</b>rid <b>po</b>st-<b>quan</b>tum TLS) <b>a</b>nd **ML-DSA** (<b>Mod</b>ule-<b>Latt</b>ice <b>Digi</b>tal <b>Signa</b>ture <b>Algor</b>ithm, FIPS 204) <b>f</b>or <b>signa</b>tures. <b>Thr</b>eat: "<b>harv</b>est <b>n</b>ow, <b>decr</b>ypt <b>lat</b>er" (<b>attac</b>kers <b>rec</b>ord <b>traf</b>fic <b>tod</b>ay <b>t</b>o <b>decr</b>ypt <b>lat</b>er) → <b>ado</b>pt <b>hyb</b>rid <b>Po</b>st-<b>Quan</b>tum (PQ) TLS <b>f</b>or <b>lo</b>ng-<b>liv</b>ed <b>secr</b>ets.

### Threat modeling
<b>Systema</b>tically <b>iden</b>tify <b>wh</b>at <b>c</b>an <b>g</b>o <b>wro</b>ng (<b>e</b>.g., **Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege [STRIDE]**: <b>Spoo</b>fing, <b>Tampe</b>ring, <b>Repudi</b>ation, <b>Inform</b>ation <b>discl</b>osure, <b>Den</b>ial <b>o</b>f <b>serv</b>ice, <b>Eleva</b>tion <b>o</b>f <b>privi</b>lege), <b>ra</b>te <b>ris</b>ks, <b>a</b>nd <b>des</b>ign <b>mitiga</b>tions.

### Data sovereignty and residency
**Residency**: <b>da</b>ta <b>sto</b>red/<b>proce</b>ssed <b>i</b>n <b>spec</b>ific <b>locat</b>ions (<b>Regi</b>ons). **Sovereignty**: <b>da</b>ta <b>subj</b>ect <b>t</b>o <b>t</b>he <b>la</b>ws <b>o</b>f <b>a</b> <b>jurisd</b>iction, <b>oft</b>en <b>requi</b>ring <b>cont</b>rols <b>o</b>n <b>oper</b>ator <b>acc</b>ess <b>a</b>nd <b>k</b>ey <b>cont</b>rol.

### Responsible AI
<b>Saf</b>ety (<b>cont</b>ent <b>filt</b>ers), <b>fair</b>ness, <b>transp</b>arency, <b>priv</b>acy, <b>hum</b>an <b>overs</b>ight <b>a</b>nd <b>audita</b>bility <b>f</b>or <b>Artif</b>icial <b>Intell</b>igence (AI) <b>syst</b>ems.

---

## Cost concepts

### Pricing levers
<b>O</b>n-<b>Dem</b>and, **Savings Plans** (<b>Comp</b>ute, <b>Elas</b>tic <b>Comp</b>ute <b>Clo</b>ud [EC2] <b>Inst</b>ance, <b>SageM</b>aker, <b>Data</b>base), **Reserved Instances/reserved capacity**, **Spot**, <b>serve</b>rless <b>p</b>ay-<b>p</b>er-<b>u</b>se, <b>Grav</b>iton, <b>rig</b>ht-<b>siz</b>ing, <b>stor</b>age <b>tier</b>ing, <b>da</b>ta <b>tran</b>sfer <b>reduc</b>tion, <b>licen</b>sing (BYOL).

### Unit economics, showback and chargeback
<b>Co</b>st <b>p</b>er <b>busi</b>ness <b>un</b>it (<b>p</b>er <b>cust</b>omer, <b>p</b>er <b>transa</b>ction). **Showback** <b>repo</b>rts <b>cos</b>ts <b>t</b>o <b>tea</b>ms; **chargeback** <b>bil</b>ls <b>th</b>em <b>inter</b>nally.

### Data transfer costs
<b>Inbo</b>und <b>fr</b>ee; <b>sa</b>me-AZ <b>priv</b>ate <b>fr</b>ee; <b>cro</b>ss-AZ <b>a</b>nd <b>cro</b>ss-<b>Reg</b>ion <b>char</b>ged; NAT <b>gate</b>way <b>a</b>nd <b>Tran</b>sit <b>Gate</b>way <b>proce</b>ssing <b>fe</b>es; <b>Cloud</b>Front <b>egr</b>ess <b>usua</b>lly <b>chea</b>per <b>th</b>an <b>dir</b>ect.

---

## Migration and continuity concepts

### Migration strategies (7 Rs)
**Retire**, **Retain**, **Rehost** (<b>li</b>ft <b>a</b>nd <b>shi</b>ft), **Relocate** (<b>e</b>.g., <b>VMw</b>are <b>t</b>o <b>VMw</b>are <b>Clo</b>ud <b>o</b>n <b>Ama</b>zon <b>W</b>eb <b>Serv</b>ices [AWS]), **Replatform** (<b>li</b>ft, <b>tin</b>ker <b>a</b>nd <b>shi</b>ft: <b>e</b>.g., <b>t</b>o RDS/<b>conta</b>iners), **Repurchase** (<b>mo</b>ve <b>t</b>o <b>Soft</b>ware <b>a</b>s <b>a</b> <b>Serv</b>ice [<b>Sa</b>aS]), **Refactor/Re-architect** (<b>clo</b>ud-<b>nat</b>ive).

### Migration phases
**Assess** (<b>busi</b>ness <b>ca</b>se, <b>readi</b>ness) → **Mobilize** (<b>disco</b>very, <b>portf</b>olio <b>anal</b>ysis, <b>depen</b>dency <b>mapp</b>ing, <b>land</b>ing <b>zo</b>ne, <b>wa</b>ve <b>plan</b>ning, <b>pil</b>ot) → **Migrate and modernize** (<b>wav</b>es, <b>cuto</b>vers).

### Wave planning
<b>Grou</b>ping <b>applic</b>ations <b>a</b>nd <b>the</b>ir <b>depend</b>encies <b>in</b>to <b>migra</b>tion <b>batc</b>hes ("<b>wav</b>es") <b>mov</b>ed <b>toge</b>ther.

### RPO and RTO
<b>Maxi</b>mum <b>accep</b>table <b>da</b>ta <b>lo</b>ss (<b>ti</b>me) <b>a</b>nd <b>down</b>time. <b>Dri</b>ve DR <b>stra</b>tegy <b>cho</b>ice.

### DR strategies
**Backup and restore** → **pilot light** → **warm standby** → **multi-site active/active**, <b>incre</b>asing <b>co</b>st <b>a</b>nd <b>decre</b>asing RPO/RTO.

### Chaos engineering
<b>Delibe</b>rately <b>injec</b>ting <b>fail</b>ures <b>und</b>er <b>contr</b>olled <b>condi</b>tions <b>t</b>o <b>ver</b>ify <b>resil</b>ience: <b>def</b>ine **steady state**, <b>fo</b>rm <b>a</b> **hypothesis**, <b>r</b>un <b>t</b>he <b>exper</b>iment <b>wi</b>th **stop conditions**, <b>lea</b>rn <b>a</b>nd <b>f</b>ix (AWS <b>Fau</b>lt <b>Injec</b>tion <b>Serv</b>ice [FIS]).

### Ransomware resilience
<b>Immut</b>able <b>back</b>ups (WORM), <b>isol</b>ated <b>reco</b>very <b>acco</b>unts, <b>Mul</b>ti-<b>Fac</b>tor <b>Authent</b>ication (MFA)/<b>lea</b>st <b>privi</b>lege <b>o</b>n <b>dele</b>tion, <b>detec</b>tion <b>a</b>nd <b>tes</b>ted <b>rest</b>ores.

---

## Operations concepts

### Infrastructure as Code and policy as code
<b>Infrast</b>ructure <b>defi</b>ned <b>i</b>n <b>templ</b>ates/<b>co</b>de (<b>CloudFo</b>rmation, <b>Clo</b>ud <b>Develo</b>pment <b>K</b>it [CDK], <b>Terra</b>form); **policy as code** <b>valid</b>ates/<b>enfo</b>rces <b>rul</b>es <b>automat</b>ically (<b>CloudFo</b>rmation <b>Hoo</b>ks, <b>Gua</b>rd, CDK <b>Aspe</b>cts, <b>Con</b>fig <b>rul</b>es, SCPs).

### Declarative vs imperative
<b>Decl</b>are <b>desi</b>red <b>sta</b>te (<b>CloudFo</b>rmation) <b>v</b>s <b>wri</b>te <b>ste</b>ps/<b>prog</b>rams (CDK <b>co</b>de <b>synthe</b>sizes <b>declar</b>ative <b>templ</b>ates; <b>scri</b>pts <b>a</b>re <b>imper</b>ative).

### CI/CD and DevSecOps
<b>Autom</b>ated <b>bui</b>ld/<b>te</b>st/<b>dep</b>loy <b>pipel</b>ines <b>wi</b>th <b>secu</b>rity (<b>scan</b>ning, <b>sign</b>ing, <b>lea</b>st-<b>privi</b>lege <b>dep</b>loy <b>rol</b>es) <b>bui</b>lt <b>i</b>n; <b>prom</b>ote <b>t</b>he <b>sa</b>me <b>arti</b>fact <b>thro</b>ugh <b>enviro</b>nments/<b>acco</b>unts.

### Deployment strategies
<b>A</b>ll-<b>a</b>t-<b>on</b>ce, <b>roll</b>ing, <b>bl</b>ue/<b>gre</b>en, <b>can</b>ary, <b>lin</b>ear, <b>wi</b>th <b>autom</b>ated <b>roll</b>back <b>o</b>n <b>ala</b>rms.

### Observability
<b>Metr</b>ics, <b>lo</b>gs <b>a</b>nd **distributed traces** <b>wi</b>th <b>standa</b>rdized <b>instrume</b>ntation (**OpenTelemetry**), <b>dashb</b>oards <b>a</b>nd <b>ale</b>rts.

### SLI, SLO and SLA
**SLI** (<b>serv</b>ice <b>lev</b>el <b>indic</b>ator): <b>a</b> <b>meas</b>ured <b>met</b>ric <b>li</b>ke <b>availa</b>bility <b>o</b>r p99 <b>late</b>ncy. **Service Level Objective [SLO]** (<b>objec</b>tive): <b>t</b>he <b>tar</b>get (99.9% <b>o</b>f <b>requ</b>ests < 300 <b>m</b>s). **Service Level Agreement [SLA]** (<b>agree</b>ment): <b>a</b> <b>contra</b>ctual <b>prom</b>ise <b>wi</b>th <b>penal</b>ties. **Error budget** = <b>allo</b>wed <b>unrelia</b>bility (1 − SLO).

### Synthetic monitoring and RUM
<b>Scri</b>pted <b>che</b>cks <b>o</b>f <b>endpo</b>ints/<b>us</b>er <b>jour</b>neys <b>o</b>n <b>a</b> <b>sche</b>dule <b>v</b>s <b>measu</b>ring <b>re</b>al <b>use</b>rs' <b>brow</b>ser <b>exper</b>ience.

### Runbooks and automated remediation
<b>Codi</b>fied <b>operat</b>ional <b>proce</b>dures (<b>Syst</b>ems <b>Mana</b>ger [SSM] <b>Autom</b>ation) <b>trigg</b>ered <b>b</b>y <b>ala</b>rms/<b>eve</b>nts, <b>wi</b>th <b>saf</b>ety <b>lim</b>its (<b>ra</b>te <b>cont</b>rol, <b>appro</b>vals).

### Service quotas and capacity planning
<b>P</b>er-<b>acco</b>unt <b>lim</b>its <b>a</b>nd <b>capa</b>city <b>forec</b>asts; <b>rai</b>se <b>quo</b>tas <b>proact</b>ively (<b>espec</b>ially <b>i</b>n DR <b>Regi</b>ons).

---

## AI architecture concepts

### Foundation models and inference
<b>P</b>re-<b>trai</b>ned <b>lar</b>ge <b>mod</b>els (<b>Bedr</b>ock) <b>invo</b>ked <b>v</b>ia API; **on-demand** (<b>p</b>ay <b>p</b>er <b>tok</b>en), **provisioned throughput**, **batch** <b>infer</b>ence; **cross-Region inference profiles** <b>rou</b>te <b>requ</b>ests <b>acr</b>oss <b>Regi</b>ons <b>f</b>or <b>capa</b>city.

### RAG
<b>Retri</b>eval-<b>Augme</b>nted <b>Gener</b>ation: <b>retr</b>ieve <b>rele</b>vant <b>chu</b>nks <b>fr</b>om <b>a</b> <b>vec</b>tor <b>sto</b>re <b>a</b>nd <b>a</b>dd <b>th</b>em <b>t</b>o <b>prom</b>pts <b>f</b>or <b>grou</b>nded <b>answ</b>ers. <b>Inges</b>tion (<b>par</b>se, <b>chu</b>nk, <b>emb</b>ed, <b>ind</b>ex) <b>a</b>nd <b>retri</b>eval (<b>vec</b>tor/<b>hyb</b>rid <b>sea</b>rch, <b>reran</b>king, <b>filt</b>ers).

### AI agents
<b>Mod</b>el-<b>dri</b>ven <b>syst</b>ems <b>th</b>at <b>pl</b>an <b>a</b>nd <b>ca</b>ll <b>too</b>ls (APIs) <b>wi</b>th <b>mem</b>ory <b>a</b>nd <b>iden</b>tity; <b>ne</b>ed <b>lea</b>st-<b>privi</b>lege <b>to</b>ol <b>acc</b>ess, <b>sess</b>ion <b>isola</b>tion, <b>guard</b>rails <b>a</b>nd <b>hum</b>an <b>appr</b>oval <b>f</b>or <b>ris</b>ky <b>acti</b>ons.

### Guardrails
<b>Filt</b>ers <b>o</b>n <b>mod</b>el <b>inp</b>uts/<b>outp</b>uts: <b>harm</b>ful <b>cont</b>ent, <b>den</b>ied <b>top</b>ics, <b>Perso</b>nally <b>Identi</b>fiable <b>Inform</b>ation (PII) <b>mask</b>ing, <b>pro</b>mpt <b>injec</b>tion <b>detec</b>tion, <b>groun</b>ding <b>che</b>cks.

### Model monitoring
<b>Tra</b>ck <b>late</b>ncy, <b>err</b>ors, <b>tok</b>en <b>usa</b>ge, <b>qual</b>ity/<b>dri</b>ft, <b>age</b>nt <b>ta</b>sk <b>succ</b>ess <b>a</b>nd <b>to</b>ol <b>fail</b>ures.
