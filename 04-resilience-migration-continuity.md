# Domain 4: Resilience, Migration, and Business Continuity (15%)

> <b>Abo</b>ut 10 <b>o</b>f <b>t</b>he 65 <b>sco</b>red <b>quest</b>ions.
>
> **How to read this file.** <b>Ea</b>ch <b>top</b>ic <b>cov</b>ers <b>wh</b>at <b>i</b>t <b>i</b>s <b>i</b>n <b>pla</b>in <b>wor</b>ds, <b>w</b>hy <b>i</b>t <b>exi</b>sts, <b>h</b>ow <b>i</b>t <b>wor</b>ks, <b>h</b>ow <b>t</b>o <b>cho</b>ose, <b>a</b>nd <b>th</b>en <b>t</b>he **exam trap**. <b>N</b>o <b>oth</b>er <b>cou</b>rse <b>i</b>s <b>assu</b>med. <b>Fin</b>al-<b>we</b>ek <b>revi</b>sion: [06-<b>che</b>at-<b>she</b>et.<b>m</b>d](06-cheat-sheet.md). <b>Abbrevi</b>ations: [00-<b>abbrevi</b>ations-<b>glos</b>sary.<b>m</b>d](00-abbreviations-glossary.md).

## Table of contents

- [<b>K</b>ey <b>ter</b>ms <b>fir</b>st: RPO, RTO <b>a</b>nd <b>t</b>he 7 <b>R</b>s](#key-terms-first-rpo-rto-and-the-7-rs)
- [<b>Ta</b>sk 4.1: <b>Migra</b>tion <b>strat</b>egies](#task-41-migration-strategies)
- [<b>Ta</b>sk 4.2: <b>Disa</b>ster <b>reco</b>very <b>archite</b>ctures](#task-42-disaster-recovery-architectures)
- [<b>Ta</b>sk 4.3: <b>Busi</b>ness <b>conti</b>nuity <b>a</b>nd <b>resil</b>iency](#task-43-business-continuity-and-resiliency)
- [<b>Gotc</b>has <b>a</b>nd <b>ex</b>am <b>tra</b>ps](#gotchas-and-exam-traps)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

---

## Key terms first: RPO, RTO and the 7 Rs

**RPO (Recovery Point Objective)**: **how much data you can afford to lose**, <b>meas</b>ured <b>i</b>n <b>ti</b>me. RPO = 1 <b>ho</b>ur <b>mea</b>ns <b>aft</b>er <b>a</b> <b>disa</b>ster <b>y</b>ou <b>m</b>ay <b>lo</b>se <b>u</b>p <b>t</b>o <b>t</b>he <b>la</b>st <b>ho</b>ur <b>o</b>f <b>wri</b>tes. RPO <b>i</b>s <b>deci</b>ded <b>b</b>y **how often data is copied** <b>elsew</b>here (<b>hou</b>rly <b>back</b>ups <b>gi</b>ve RPO ≈ 1 <b>ho</b>ur; <b>conti</b>nuous <b>replic</b>ation <b>giv</b>es RPO ≈ <b>seco</b>nds).

**RTO (Recovery Time Objective)**: **how long you can be down**. RTO = 15 <b>minu</b>tes <b>mea</b>ns <b>serv</b>ice <b>mu</b>st <b>b</b>e <b>ba</b>ck <b>wit</b>hin 15 <b>minu</b>tes. RTO <b>i</b>s <b>deci</b>ded <b>b</b>y **how much is already running** <b>i</b>n <b>t</b>he <b>reco</b>very <b>si</b>te <b>a</b>nd **how automated** <b>t</b>he <b>fail</b>over <b>i</b>s.

```
   last good copy          DISASTER                  service restored
        │◄────── RPO ───────►│◄──────── RTO ─────────►│
        (data you lose)       (time you're down)
```

<b>Smal</b>ler RPO <b>a</b>nd RTO <b>co</b>st <b>mo</b>re. <b>T</b>he <b>ex</b>am <b>alw</b>ays <b>wan</b>ts **the cheapest design that meets both**.

**The 7 Rs: migration strategies for each application**

| <b>R</b> | <b>Wh</b>at <b>y</b>ou <b>d</b>o | <b>Exam</b>ple | <b>Eff</b>ort |
|---|---|---|---|
| **Retire** | <b>Swi</b>tch <b>i</b>t <b>o</b>ff | <b>O</b>ld <b>repor</b>ting <b>a</b>pp <b>nob</b>ody <b>us</b>es | <b>No</b>ne |
| **Retain** | <b>Ke</b>ep <b>i</b>t <b>o</b>n-<b>pr</b>em <b>f</b>or <b>n</b>ow | <b>Rece</b>ntly <b>upgr</b>aded, <b>o</b>r <b>c</b>an't <b>mo</b>ve <b>y</b>et | <b>No</b>ne |
| **Rehost** ("<b>li</b>ft <b>a</b>nd <b>shi</b>ft") | <b>Mo</b>ve <b>t</b>he <b>ser</b>ver <b>a</b>s-<b>i</b>s <b>t</b>o EC2 | VM → EC2 <b>wi</b>th MGN | <b>L</b>ow |
| **Relocate** | <b>Mo</b>ve <b>t</b>he <b>hyper</b>visor <b>plat</b>form <b>a</b>s-<b>i</b>s | VMware → VMware <b>Clo</b>ud <b>o</b>n AWS | <b>L</b>ow |
| **Replatform** ("<b>li</b>ft, <b>tin</b>ker <b>a</b>nd <b>shi</b>ft") | <b>Sma</b>ll <b>chan</b>ges <b>t</b>o <b>u</b>se <b>mana</b>ged <b>serv</b>ices | <b>Se</b>lf-<b>r</b>un MySQL → RDS; <b>a</b>pp → <b>conta</b>iner | <b>Med</b>ium |
| **Repurchase** ("<b>dr</b>op <b>a</b>nd <b>sh</b>op") | <b>Repl</b>ace <b>wi</b>th SaaS | <b>O</b>n-<b>pr</b>em CRM → <b>Sales</b>force | <b>Med</b>ium |
| **Refactor / re-architect** | <b>Rewr</b>ite <b>t</b>o <b>b</b>e <b>clo</b>ud-<b>nat</b>ive | <b>Mono</b>lith → <b>microse</b>rvices / <b>serve</b>rless | <b>Hi</b>gh |

---

## Task 4.1: Migration strategies

### Discovery, portfolio assessment and wave planning (skill 4.1.1) `[also: SAA]`

<b>A</b> <b>lar</b>ge <b>migra</b>tion (<b>hund</b>reds <b>o</b>r <b>thous</b>ands <b>o</b>f <b>serv</b>ers) <b>ru</b>ns <b>i</b>n <b>thr</b>ee **phases**:
1. **Assess**: <b>bui</b>ld <b>t</b>he **business case**. <b>Wh</b>at <b>wi</b>ll <b>i</b>t <b>co</b>st <b>o</b>n AWS <b>v</b>s <b>tod</b>ay? **Migration Evaluator** <b>coll</b>ects <b>o</b>n-<b>pr</b>em <b>usa</b>ge <b>a</b>nd <b>prod</b>uces <b>a</b> **TCO** (<b>tot</b>al <b>co</b>st <b>o</b>f <b>owner</b>ship) <b>esti</b>mate <b>wi</b>th <b>rig</b>ht-<b>siz</b>ed AWS <b>targ</b>ets.
2. **Mobilize**: <b>prep</b>are. <b>Bui</b>ld <b>t</b>he **landing zone** (<b>Dom</b>ain 2), <b>r</b>un <b>deta</b>iled **discovery**, <b>anal</b>yze <b>t</b>he <b>portf</b>olio, <b>tra</b>in <b>peo</b>ple, <b>d</b>o **pilot migrations**.
3. **Migrate and modernize**: <b>mo</b>ve <b>applic</b>ations <b>i</b>n **waves** (<b>batc</b>hes).

**Discovery: what do we have, and what talks to what?**
- **AWS Application Discovery Service** <b>coll</b>ects <b>ser</b>ver <b>spe</b>cs, <b>utiliz</b>ation <b>a</b>nd <b>runn</b>ing <b>proce</b>sses, <b>a</b>nd, <b>cruci</b>ally, **network connections between servers**, <b>whi</b>ch <b>rev</b>eal **dependencies**.
  - **Agentless collector**: <b>a</b> VM <b>appli</b>ance <b>i</b>n **VMware** vCenter <b>th</b>at <b>rea</b>ds VM <b>inven</b>tory <b>a</b>nd <b>perfor</b>mance.
  - **Discovery Agent**: <b>insta</b>lled <b>o</b>n <b>ea</b>ch <b>ser</b>ver (<b>phys</b>ical, <b>Hyp</b>er-<b>V</b>, <b>a</b>ny VM). <b>Nee</b>ded <b>f</b>or **process-level and network dependency** <b>da</b>ta.
  - <b>O</b>r <b>imp</b>ort <b>fr</b>om <b>a</b> CMDB <b>o</b>r <b>thi</b>rd-<b>par</b>ty <b>too</b>ls.
- **AWS Migration Hub**: <b>o</b>ne <b>pla</b>ce <b>t</b>o <b>tra</b>ck <b>a</b>ll <b>migra</b>tions <b>a</b>nd <b>g</b>et <b>stra</b>tegy <b>recommen</b>dations.
- **AWS Transform** (<b>a</b>n AI-<b>age</b>nt <b>serv</b>ice <b>f</b>or <b>migra</b>tion <b>a</b>nd <b>moderni</b>zation): **assessment** <b>feat</b>ures <b>anal</b>yze <b>t</b>he <b>disco</b>vered <b>inven</b>tory <b>t</b>o <b>prod</b>uce <b>busi</b>ness <b>cas</b>es, **dependency groupings** <b>a</b>nd **wave plans**.
- **DMS Fleet Advisor**: <b>invent</b>ories <b>datab</b>ases.

**Portfolio analysis and wave planning**
- <b>Gi</b>ve <b>ea</b>ch <b>applic</b>ation <b>o</b>ne <b>o</b>f <b>t</b>he **7 Rs**, <b>bas</b>ed <b>o</b>n <b>busi</b>ness <b>val</b>ue, <b>compl</b>exity, <b>depend</b>encies, <b>licen</b>sing <b>a</b>nd <b>compl</b>iance.
- **Dependency mapping**: <b>applic</b>ations <b>th</b>at <b>ta</b>lk <b>t</b>o <b>ea</b>ch <b>oth</b>er <b>a</b> <b>l</b>ot <b>mu</b>st <b>mo</b>ve **in the same wave**. <b>Split</b>ting <b>th</b>em <b>pu</b>ts <b>o</b>n-<b>pr</b>em ↔ <b>clo</b>ud <b>late</b>ncy <b>in</b>to <b>a</b> <b>cha</b>tty <b>conne</b>ction <b>a</b>nd <b>bre</b>aks <b>thi</b>ngs.
- <b>F</b>or <b>ea</b>ch <b>wa</b>ve, <b>pl</b>an <b>cuto</b>ver <b>wind</b>ows, **rollback plans** <b>a</b>nd <b>rig</b>ht-<b>siz</b>ed <b>tar</b>get <b>insta</b>nces.

**Exam traps**
- "<b>Under</b>stand <b>ser</b>ver <b>depend</b>encies <b>t</b>o <b>gro</b>up <b>migra</b>tion <b>wav</b>es" → **Application Discovery Service (agents, for network connections) + Migration Hub / AWS Transform**.
- "<b>Bui</b>ld <b>t</b>he <b>busi</b>ness <b>ca</b>se / TCO" → **Migration Evaluator**.

### Rehosting: lift and shift (skill 4.1.2) `[also: SAA]`

**AWS Transform MGN** (<b>form</b>erly **AWS Application Migration Service**, "MGN") <b>i</b>s <b>t</b>he <b>ma</b>in <b>reh</b>ost <b>to</b>ol. <b>H</b>ow <b>i</b>t <b>wor</b>ks:

1. <b>Inst</b>all <b>t</b>he **replication agent** <b>o</b>n <b>ea</b>ch <b>sou</b>rce <b>ser</b>ver (<b>phys</b>ical, VMware, <b>Hyp</b>er-<b>V</b>, <b>oth</b>er <b>clo</b>uds).
2. <b>T</b>he <b>age</b>nt <b>perf</b>orms **continuous block-level replication**: <b>eve</b>ry <b>di</b>sk <b>wri</b>te <b>i</b>s <b>cop</b>ied <b>t</b>o AWS <b>wit</b>hin <b>seco</b>nds. <b>I</b>t <b>lan</b>ds <b>i</b>n <b>a</b> **staging area**: <b>sma</b>ll, <b>che</b>ap <b>replic</b>ation <b>serv</b>ers <b>pl</b>us EBS <b>volu</b>mes. <b>T</b>he <b>re</b>al <b>tar</b>get <b>serv</b>ers <b>d</b>on't <b>r</b>un <b>y</b>et, <b>whi</b>ch <b>kee</b>ps <b>cos</b>ts <b>l</b>ow.
3. **Launch test instances** <b>a</b>t <b>a</b>ny <b>ti</b>me. <b>T</b>he <b>sou</b>rce <b>kee</b>ps <b>runn</b>ing, <b>s</b>o <b>noth</b>ing <b>i</b>s <b>disru</b>pted <b>whi</b>le <b>y</b>ou <b>te</b>st.
4. **Cutover**: <b>st</b>op <b>t</b>he <b>a</b>pp <b>o</b>n-<b>pr</b>em, <b>l</b>et <b>t</b>he <b>fin</b>al <b>wri</b>tes <b>repli</b>cate, <b>a</b>nd <b>lau</b>nch <b>t</b>he <b>produ</b>ction <b>insta</b>nces. <b>Down</b>time <b>i</b>s **minutes**.
5. **Launch templates** <b>s</b>et <b>inst</b>ance <b>ty</b>pe, <b>sub</b>net <b>a</b>nd <b>secu</b>rity <b>gro</b>ups. **Post-launch actions** <b>auto</b>mate <b>fol</b>low-<b>u</b>p <b>ste</b>ps (<b>inst</b>all <b>t</b>he SSM <b>age</b>nt, <b>r</b>un <b>scri</b>pts, <b>sta</b>rt <b>moderni</b>zation).

<b>I</b>t <b>hand</b>les <b>lar</b>ge <b>wa</b>ve-<b>bas</b>ed <b>migra</b>tions <b>a</b>nd <b>bu</b>lk <b>impo</b>rts.

**AWS Transform** <b>ad</b>ds AI <b>age</b>nts <b>th</b>at <b>spe</b>ed <b>u</b>p <b>migra</b>tion <b>a</b>nd <b>moderni</b>zation, <b>wi</b>th **human review checkpoints**:
- **VMware**: <b>disco</b>very, **converting VMware networks into VPCs and security groups**, <b>wa</b>ve <b>plan</b>ning, <b>a</b>nd <b>orchest</b>rating <b>t</b>he MGN <b>reh</b>ost.
- **.NET**: <b>po</b>rt <b>Wind</b>ows-<b>on</b>ly .NET <b>Frame</b>work <b>ap</b>ps <b>t</b>o <b>cro</b>ss-<b>plat</b>form .NET (<b>s</b>o <b>th</b>ey <b>c</b>an <b>r</b>un <b>o</b>n <b>Lin</b>ux, <b>whi</b>ch <b>i</b>s <b>chea</b>per).
- **Mainframe**: <b>anal</b>yze COBOL, <b>decom</b>pose <b>i</b>t, <b>a</b>nd <b>refa</b>ctor <b>t</b>o <b>Ja</b>va (<b>ski</b>ll 4.1.6).

**Relocate**: **VMware Cloud on AWS** <b>mov</b>es VMs <b>wi</b>th **HCX vMotion**, <b>wi</b>th <b>n</b>o <b>conve</b>rsion <b>a</b>t <b>a</b>ll.

**Exam traps**
- "<b>Migr</b>ate 500 <b>serv</b>ers <b>wi</b>th <b>mini</b>mal <b>down</b>time <b>a</b>nd <b>n</b>o <b>co</b>de <b>chan</b>ges" → **AWS Transform MGN**.
- "<b>Migr</b>ate <b>a</b> VMware <b>est</b>ate <b>inclu</b>ding <b>netw</b>ork <b>conve</b>rsion, <b>wi</b>th AI <b>assis</b>tance" → **AWS Transform for VMware**.
- "<b>Ke</b>ep <b>usi</b>ng vSphere <b>too</b>ls <b>i</b>n AWS" → **VMware Cloud on AWS**.

### Database and data migration (skill 4.1.3) `[also: SAA, DEA]`

**AWS DMS (Database Migration Service)** <b>cop</b>ies <b>da</b>ta <b>fr</b>om <b>a</b> <b>sou</b>rce <b>data</b>base <b>t</b>o <b>a</b> <b>tar</b>get <b>whi</b>le <b>t</b>he <b>sou</b>rce **stays online**.

<b>H</b>ow <b>i</b>t <b>wor</b>ks:
- <b>A</b> **replication instance** (<b>o</b>r **DMS Serverless**, <b>whi</b>ch <b>siz</b>es <b>its</b>elf) <b>conn</b>ects <b>t</b>o <b>sou</b>rce <b>a</b>nd <b>tar</b>get.
- <b>A</b> **task** <b>ru</b>ns <b>i</b>n <b>o</b>ne <b>o</b>f <b>thr</b>ee <b>mod</b>es:
  - **Full load**: <b>co</b>py <b>a</b>ll <b>exis</b>ting <b>da</b>ta <b>on</b>ce.
  - **Full load + CDC**: <b>co</b>py <b>every</b>thing, <b>th</b>en <b>ke</b>ep <b>appl</b>ying **ongoing changes** (CDC, <b>Cha</b>nge <b>Da</b>ta <b>Capt</b>ure, <b>rea</b>ds <b>t</b>he <b>sou</b>rce's <b>transa</b>ction <b>l</b>og). <b>T</b>he <b>tar</b>get <b>sta</b>ys <b>seco</b>nds <b>beh</b>ind, <b>s</b>o <b>y</b>ou <b>c</b>an **cut over with near-zero downtime**: <b>st</b>op <b>wri</b>tes, <b>l</b>et CDC <b>cat</b>ch <b>u</b>p, <b>poi</b>nt <b>t</b>he <b>a</b>pp <b>a</b>t <b>t</b>he <b>n</b>ew <b>data</b>base.
  - **CDC only**: <b>repli</b>cate <b>chan</b>ges <b>aft</b>er <b>anot</b>her <b>to</b>ol <b>d</b>id <b>t</b>he <b>init</b>ial <b>lo</b>ad.
- **Data validation** <b>comp</b>ares <b>sou</b>rce <b>a</b>nd <b>tar</b>get <b>r</b>ow <b>b</b>y <b>r</b>ow.

**Homogeneous vs heterogeneous**
- **Homogeneous** = <b>sa</b>me <b>eng</b>ine (MySQL → <b>Aur</b>ora MySQL). <b>T</b>he <b>sch</b>ema <b>cop</b>ies <b>a</b>s-<b>i</b>s.
- **Heterogeneous** = <b>diffe</b>rent <b>engi</b>nes (<b>Ora</b>cle → <b>Aur</b>ora PostgreSQL). <b>Tab</b>les, <b>da</b>ta <b>typ</b>es, **stored procedures, triggers and functions must be converted first**. <b>U</b>se **DMS Schema Conversion** (<b>i</b>n <b>t</b>he <b>cons</b>ole, <b>inclu</b>ding <b>gener</b>ative-AI-<b>assi</b>sted <b>conve</b>rsion) <b>o</b>r <b>t</b>he <b>desk</b>top **AWS SCT** (<b>Sch</b>ema <b>Conve</b>rsion <b>To</b>ol). <b>Th</b>ey <b>conv</b>ert <b>wh</b>at <b>th</b>ey <b>c</b>an <b>automat</b>ically <b>a</b>nd <b>rep</b>ort <b>wh</b>at <b>nee</b>ds <b>man</b>ual <b>wo</b>rk.

DMS <b>targ</b>ets <b>incl</b>ude RDS/<b>Aur</b>ora, <b>Reds</b>hift, DynamoDB, S3, OpenSearch, <b>Kine</b>sis <b>a</b>nd DocumentDB. <b>F</b>or **very large databases over slow links**, DMS <b>c</b>an <b>wo</b>rk <b>wi</b>th **Snowball Edge** (<b>bu</b>lk <b>lo</b>ad <b>ship</b>ped <b>b</b>y <b>dev</b>ice, <b>th</b>en CDC <b>ov</b>er <b>t</b>he <b>netw</b>ork).

**Native tools** (<b>oft</b>en <b>fas</b>ter <b>f</b>or <b>homoge</b>neous <b>mov</b>es): MySQL/PostgreSQL <b>nat</b>ive <b>replic</b>ation, **Percona XtraBackup → Aurora MySQL**, `pg_dump` <b>a</b>nd <b>logi</b>cal <b>replic</b>ation, <b>Ora</b>cle <b>Da</b>ta <b>Pu</b>mp, **SQL Server native backup files in S3 → restore into RDS**, <b>a</b>nd <b>crea</b>ting <b>a</b>n **Aurora read replica from RDS** <b>th</b>en <b>promo</b>ting <b>i</b>t.

**Files and objects**
- **DataSync**: <b>onl</b>ine, <b>sched</b>uled <b>a</b>nd <b>veri</b>fied <b>tran</b>sfer (NFS/SMB/HDFS/<b>obj</b>ect/<b>oth</b>er <b>clo</b>uds → S3/EFS/FSx). <b>Be</b>st <b>f</b>or **ongoing sync until cutover**.
- **Snowball Edge**: <b>sh</b>ip <b>devi</b>ces. <b>Ru</b>le <b>o</b>f <b>thu</b>mb: <b>i</b>f <b>t</b>he <b>netw</b>ork <b>tran</b>sfer <b>tak</b>es <b>ov</b>er <b>abo</b>ut <b>a</b> <b>we</b>ek, <b>sh</b>ip <b>i</b>t. <b>Exam</b>ple: 500 TB <b>ov</b>er 1 <b>Gb</b>ps ≈ 46 <b>da</b>ys, <b>s</b>o <b>Snow</b>ball.
- **AWS Data Transfer Terminal**: <b>bri</b>ng <b>yo</b>ur <b>o</b>wn <b>stor</b>age <b>t</b>o <b>a</b>n AWS <b>faci</b>lity <b>a</b>nd <b>upl</b>oad <b>a</b>t <b>ve</b>ry <b>hi</b>gh <b>spe</b>ed.
- <b>Stor</b>age <b>Gate</b>way (<b>grad</b>ual <b>hyb</b>rid), <b>Tran</b>sfer <b>Fam</b>ily (<b>part</b>ner <b>fi</b>le <b>fee</b>ds).

**Exam traps**
- "<b>Ora</b>cle → <b>Aur</b>ora PostgreSQL <b>wi</b>th <b>mini</b>mal <b>down</b>time" → **Schema Conversion (or SCT) + DMS full load + CDC**.
- "500 TB <b>o</b>f <b>fil</b>es <b>ov</b>er <b>a</b> 1 <b>Gb</b>ps <b>li</b>nk <b>wit</b>hin 2 <b>wee</b>ks" → **Snowball Edge** (<b>o</b>r <b>Da</b>ta <b>Tran</b>sfer <b>Term</b>inal). <b>Th</b>en **DataSync** <b>f</b>or <b>chan</b>ges <b>unt</b>il <b>cuto</b>ver.
- "<b>Sa</b>me-<b>eng</b>ine MySQL <b>migra</b>tion, <b>fast</b>est" → <b>nat</b>ive <b>too</b>ls (XtraBackup, <b>repl</b>icas) <b>o</b>r DMS.

### Replatforming to managed services (skill 4.1.4) `[also: SAA]`

<b>Replatf</b>orming = **small changes that remove undifferentiated work** (<b>patc</b>hing, <b>back</b>ups, <b>scal</b>ing) <b>with</b>out <b>rewri</b>ting <b>t</b>he <b>a</b>pp.

| <b>Fr</b>om | <b>Repla</b>tform <b>t</b>o | <b>Wh</b>at <b>y</b>ou <b>ga</b>in |
|---|---|---|
| <b>Se</b>lf-<b>mana</b>ged <b>data</b>base <b>o</b>n <b>serv</b>ers | **RDS / Aurora** | <b>Mana</b>ged <b>back</b>ups, <b>patc</b>hing, <b>Mul</b>ti-AZ HA, <b>re</b>ad <b>repl</b>icas |
| <b>Ap</b>ps <b>o</b>n VMs | **Containers on ECS/EKS with Fargate** (**App2Container** <b>au</b>to-<b>contain</b>erizes <b>Ja</b>va/.NET <b>ap</b>ps) | <b>Hig</b>her <b>dens</b>ity, <b>au</b>to <b>scal</b>ing, <b>n</b>o OS <b>patc</b>hing |
| <b>Cr</b>on <b>jo</b>bs <b>a</b>nd <b>sched</b>uled <b>scri</b>pts | **Lambda + EventBridge Scheduler** | <b>N</b>o <b>serv</b>ers <b>a</b>t <b>a</b>ll |
| ActiveMQ/RabbitMQ <b>brok</b>ers | **Amazon MQ** | <b>Mana</b>ged <b>brok</b>ers, <b>sa</b>me <b>proto</b>cols, <b>n</b>o <b>co</b>de <b>cha</b>nge |
| <b>Fi</b>le <b>serv</b>ers | **FSx / EFS** | <b>Mana</b>ged <b>fi</b>le <b>syst</b>ems |
| <b>W</b>eb <b>ap</b>ps | **Elastic Beanstalk / App Runner** | PaaS: <b>ju</b>st <b>dep</b>loy <b>co</b>de |
| <b>Se</b>lf-<b>r</b>un <b>Kaf</b>ka / <b>Had</b>oop | **MSK / EMR** | <b>Mana</b>ged <b>clus</b>ters |

**Exam traps**
- "<b>Red</b>uce <b>opera</b>tions <b>f</b>or <b>a</b> <b>se</b>lf-<b>mana</b>ged MySQL <b>fle</b>et <b>wi</b>th <b>mini</b>mal <b>a</b>pp <b>cha</b>nge" → **RDS / Aurora MySQL**.
- "<b>Contai</b>nerize <b>exis</b>ting <b>Ja</b>va <b>ap</b>ps <b>quic</b>kly" → **App2Container → ECS/EKS on Fargate**.

### Refactoring and incremental modernization (skill 4.1.5)

<b>Refact</b>oring <b>h</b>as <b>t</b>he <b>high</b>est <b>pay</b>off <b>a</b>nd <b>t</b>he <b>high</b>est <b>ri</b>sk. <b>A</b> **big-bang rewrite** (<b>repl</b>ace <b>every</b>thing <b>a</b>t <b>on</b>ce) <b>oft</b>en <b>fai</b>ls. <b>T</b>he <b>ex</b>am <b>fav</b>ors **incremental** <b>appro</b>aches.

**Strangler fig pattern** (<b>nam</b>ed <b>aft</b>er <b>a</b> <b>vi</b>ne <b>th</b>at <b>slo</b>wly <b>gro</b>ws <b>aro</b>und <b>a</b> <b>tr</b>ee <b>a</b>nd <b>repl</b>aces <b>i</b>t):
1. <b>P</b>ut <b>a</b> **façade** <b>i</b>n <b>fro</b>nt <b>o</b>f <b>t</b>he <b>mono</b>lith: API <b>Gate</b>way, ALB <b>list</b>ener <b>rul</b>es <b>o</b>r CloudFront <b>cac</b>he <b>behav</b>iors. (AWS <b>Migra</b>tion <b>H</b>ub <b>Refa</b>ctor <b>Spa</b>ces <b>pack</b>aged <b>th</b>is <b>id</b>ea.)
2. <b>Bui</b>ld <b>o</b>ne <b>feat</b>ure <b>a</b>s <b>a</b> <b>n</b>ew <b>serv</b>ice (<b>Lam</b>bda <b>o</b>r <b>conta</b>iners), <b>a</b>nd **route only that path** (<b>f</b>or <b>exam</b>ple `/orders/*`) <b>t</b>o <b>i</b>t.
3. <b>Rep</b>eat <b>feat</b>ure <b>b</b>y <b>feat</b>ure. <b>Ea</b>ch <b>st</b>ep <b>i</b>s <b>sma</b>ll <b>a</b>nd <b>rever</b>sible.
4. <b>Wh</b>en <b>noth</b>ing <b>rou</b>tes <b>t</b>o <b>t</b>he <b>mono</b>lith <b>a</b>ny <b>mo</b>re, <b>ret</b>ire <b>i</b>t.

**Breaking a monolith into microservices**
- <b>Spl</b>it <b>b</b>y **business capability** (<b>ord</b>ers, <b>paym</b>ents, <b>cata</b>log), <b>t</b>he "<b>boun</b>ded <b>cont</b>exts" <b>o</b>f <b>dom</b>ain-<b>dri</b>ven <b>des</b>ign.
- **Database per service**: <b>ea</b>ch <b>serv</b>ice <b>ow</b>ns <b>i</b>ts <b>da</b>ta. <b>A</b> <b>sha</b>red <b>data</b>base <b>coup</b>les <b>serv</b>ices <b>toge</b>ther. <b>T</b>o <b>spl</b>it <b>o</b>ne, <b>mo</b>ve <b>tab</b>les <b>t</b>o <b>t</b>he <b>own</b>ing <b>serv</b>ice <b>a</b>nd **sync data with events or CDC** <b>dur</b>ing <b>t</b>he <b>trans</b>ition.
- <b>Commun</b>icate **asynchronously** <b>whe</b>re <b>poss</b>ible (EventBridge, SNS, SQS).
- <b>U</b>se <b>a</b>n **anti-corruption layer** <b>t</b>o <b>trans</b>late <b>betw</b>een <b>n</b>ew <b>a</b>nd <b>leg</b>acy <b>mod</b>els, <b>a</b>nd **sagas** <b>f</b>or <b>transa</b>ctions <b>span</b>ning <b>serv</b>ices (<b>Dom</b>ain 1).

**Serverless adoption**: <b>eve</b>nt-<b>dri</b>ven <b>funct</b>ions, DynamoDB, <b>St</b>ep <b>Funct</b>ions <b>orchest</b>ration.

**Safe-change techniques**
- **Branch by abstraction**: <b>p</b>ut <b>a</b>n <b>inter</b>face <b>i</b>n <b>fro</b>nt <b>o</b>f <b>o</b>ld <b>co</b>de, <b>bui</b>ld <b>t</b>he <b>n</b>ew <b>impleme</b>ntation <b>beh</b>ind <b>i</b>t, <b>th</b>en <b>swi</b>tch.
- **Parallel run**: <b>r</b>un <b>o</b>ld <b>a</b>nd <b>n</b>ew <b>si</b>de <b>b</b>y <b>si</b>de <b>a</b>nd <b>comp</b>are <b>resu</b>lts.
- **Feature flags** (AWS AppConfig): <b>tu</b>rn <b>n</b>ew <b>beha</b>vior <b>o</b>n <b>gradu</b>ally, <b>a</b>nd <b>o</b>ff <b>insta</b>ntly.
- **Canary releases**: <b>se</b>nd <b>a</b> <b>sma</b>ll <b>perce</b>ntage <b>o</b>f <b>traf</b>fic <b>t</b>o <b>t</b>he <b>n</b>ew <b>vers</b>ion <b>fir</b>st.

**Exam traps**
- "<b>Moder</b>nize <b>a</b> <b>mono</b>lith <b>increme</b>ntally, <b>with</b>out <b>a</b> <b>b</b>ig-<b>ba</b>ng <b>rewr</b>ite" → **strangler fig with API Gateway/ALB routing**.
- "<b>Spl</b>it <b>a</b> <b>sha</b>red <b>data</b>base <b>betw</b>een <b>n</b>ew <b>serv</b>ices" → **database per service + CDC/events for sync**.

### Legacy, mainframe and database modernization (skill 4.1.6)

**Mainframes** (<b>b</b>ig IBM <b>syst</b>ems <b>runn</b>ing **COBOL** <b>prog</b>rams, **JCL** <b>bat</b>ch <b>jo</b>bs, **VSAM** <b>fil</b>es <b>a</b>nd **Db2** <b>datab</b>ases):
- **AWS Transform for mainframe**: AI <b>age</b>nts <b>anal</b>yze COBOL/JCL, <b>gene</b>rate <b>documen</b>tation, <b>decom</b>pose <b>t</b>he <b>co</b>de <b>in</b>to <b>doma</b>ins, <b>a</b>nd **refactor it to Java**.
- **AWS Mainframe Modernization** <b>patt</b>erns:
  - **Automated refactoring** (**AWS Blu Age**): <b>conv</b>ert COBOL <b>in</b>to **Java** <b>runn</b>ing <b>o</b>n <b>a</b> <b>mana</b>ged <b>runt</b>ime. <b>Y</b>ou <b>e</b>nd <b>u</b>p <b>wi</b>th <b>mod</b>ern <b>co</b>de.
  - **Replatforming** (<b>Roc</b>ket <b>Soft</b>ware / <b>Mic</b>ro <b>Foc</b>us <b>runt</b>ime): <b>ke</b>ep <b>t</b>he COBOL <b>a</b>nd <b>r</b>un <b>i</b>t <b>o</b>n AWS. <b>I</b>t's <b>fas</b>ter, <b>b</b>ut <b>y</b>ou <b>sti</b>ll <b>o</b>wn COBOL.
  - **Data migration**: VSAM/Db2 → <b>Aur</b>ora/RDS. <b>Fi</b>le <b>tran</b>sfer. **Mainframe data replication** (<b>Preci</b>sely) <b>kee</b>ps <b>bo</b>th <b>sid</b>es <b>i</b>n <b>sy</b>nc <b>dur</b>ing <b>a</b> <b>lo</b>ng **coexistence** <b>per</b>iod.

**Applications**
- .NET <b>Frame</b>work → <b>mod</b>ern .NET <b>o</b>n <b>Lin</b>ux (**AWS Transform for .NET**), <b>Wind</b>ows → <b>Lin</b>ux <b>conta</b>iners.
- <b>Ja</b>va <b>vers</b>ion <b>upgr</b>ades <b>wi</b>th AI <b>co</b>de <b>transfo</b>rmation (<b>Ama</b>zon <b>Q</b> <b>Devel</b>oper / <b>Ki</b>ro).
- <b>P</b>ut <b>a</b>n **API Gateway façade** <b>o</b>n <b>leg</b>acy <b>syst</b>ems <b>s</b>o <b>n</b>ew <b>ap</b>ps <b>c</b>an <b>u</b>se <b>th</b>em.

**Databases**
- **Commercial → open source** <b>t</b>o <b>dr</b>op <b>lice</b>nse <b>cos</b>ts: <b>Ora</b>cle <b>o</b>r SQL <b>Ser</b>ver → **Aurora PostgreSQL** <b>wi</b>th DMS <b>Sch</b>ema <b>Conve</b>rsion.
- **Babelfish for Aurora PostgreSQL**: <b>Aur</b>ora PostgreSQL <b>unders</b>tands **SQL Server's T-SQL language and wire protocol**, <b>s</b>o SQL <b>Ser</b>ver <b>ap</b>ps <b>c</b>an <b>conn</b>ect **with minimal code changes**.
- <b>Relat</b>ional → **purpose-built** (DynamoDB <b>f</b>or <b>k</b>ey-<b>val</b>ue <b>acc</b>ess). <b>O</b>n-<b>pr</b>em <b>wareh</b>ouse → **Redshift**.

**Exam traps**
- "<b>Mo</b>ve COBOL <b>mainf</b>rame <b>ap</b>ps <b>t</b>o AWS <b>b</b>y <b>conve</b>rting <b>t</b>o <b>Ja</b>va" → **AWS Transform for mainframe / Blu Age refactoring**.
- "SQL <b>Ser</b>ver <b>ap</b>ps <b>t</b>o PostgreSQL <b>wi</b>th <b>mini</b>mal <b>co</b>de <b>chan</b>ges" → **Babelfish for Aurora PostgreSQL**.

---

## Task 4.2: Disaster recovery architectures

### Choosing a DR strategy (skill 4.2.1) `[also: SAA]`

<b>Fo</b>ur <b>stan</b>dard <b>strat</b>egies, <b>fr</b>om <b>chea</b>pest <b>a</b>nd <b>slow</b>est <b>t</b>o <b>mo</b>st <b>expen</b>sive <b>a</b>nd <b>fast</b>est:

**1. Backup and restore**: *RPO <b>hou</b>rs, RTO <b>hou</b>rs <b>t</b>o <b>a</b> <b>d</b>ay, <b>co</b>st $*
- <b>I</b>n <b>t</b>he DR <b>Reg</b>ion <b>y</b>ou <b>ke</b>ep **only copies**: AWS <b>Bac</b>kup <b>cro</b>ss-<b>Reg</b>ion <b>cop</b>ies, S3 CRR, AMI <b>a</b>nd <b>snap</b>shot <b>cop</b>ies. **Nothing is running.**
- <b>I</b>n <b>a</b> <b>disa</b>ster <b>y</b>ou **rebuild everything** <b>fr</b>om IaC (CloudFormation/<b>Terra</b>form) <b>a</b>nd <b>rest</b>ore <b>t</b>he <b>da</b>ta. <b>Sl</b>ow, <b>b</b>ut <b>che</b>ap.

**2. Pilot light**: *RPO <b>minu</b>tes (<b>o</b>r <b>le</b>ss), RTO <b>te</b>ns <b>o</b>f <b>minu</b>tes, <b>co</b>st $$*
- <b>Li</b>ke <b>a</b> <b>g</b>as <b>boi</b>ler's <b>pil</b>ot <b>fla</b>me: <b>t</b>he **core is always on, everything else is off**.
- **Data is replicated live** (<b>Aur</b>ora <b>Glo</b>bal <b>Data</b>base, DynamoDB <b>glo</b>bal <b>tab</b>les, S3 CRR, <b>o</b>r <b>Elas</b>tic <b>Disa</b>ster <b>Reco</b>very <b>stag</b>ing). **Compute is off or scaled to zero.**
- <b>I</b>n <b>a</b> <b>disa</b>ster <b>y</b>ou **start** <b>t</b>he <b>a</b>pp <b>serv</b>ers (<b>fr</b>om AMIs/IaC), <b>sca</b>le <b>th</b>em <b>u</b>p <b>a</b>nd <b>swi</b>tch DNS.

**3. Warm standby**: *RPO <b>seco</b>nds, RTO <b>minu</b>tes, <b>co</b>st $$$*
- <b>A</b> **complete but scaled-down copy** <b>o</b>f <b>produ</b>ction <b>ru</b>ns <b>i</b>n <b>t</b>he DR <b>Reg</b>ion (<b>f</b>or <b>exam</b>ple 2 <b>insta</b>nces <b>inst</b>ead <b>o</b>f 20). <b>I</b>t <b>c</b>an <b>ser</b>ve <b>traf</b>fic <b>immedi</b>ately.
- <b>I</b>n <b>a</b> <b>disa</b>ster <b>y</b>ou **scale up** <b>a</b>nd <b>fa</b>il <b>traf</b>fic <b>ov</b>er (<b>Rou</b>te 53 / <b>Glo</b>bal <b>Accele</b>rator).

**4. Multi-site active/active**: *RPO ≈ 0, RTO ≈ 0, <b>co</b>st $$$$*
- **Full capacity in two or more Regions, all serving users** <b>a</b>t <b>t</b>he <b>sa</b>me <b>ti</b>me (<b>late</b>ncy <b>rout</b>ing).
- <b>Da</b>ta <b>i</b>s <b>mul</b>ti-<b>wri</b>ter: DynamoDB <b>glo</b>bal <b>tab</b>les, **Aurora DSQL**, <b>o</b>r <b>Aur</b>ora <b>Glo</b>bal <b>Data</b>base <b>wi</b>th <b>wri</b>te <b>forwa</b>rding.
- <b>I</b>f <b>a</b> <b>Reg</b>ion <b>fai</b>ls, <b>i</b>ts <b>use</b>rs <b>g</b>o <b>t</b>o <b>t</b>he <b>oth</b>ers.

| <b>Stra</b>tegy | RPO | RTO | <b>Runn</b>ing <b>i</b>n DR <b>Reg</b>ion |
|---|---|---|---|
| <b>Bac</b>kup & <b>rest</b>ore | <b>Hou</b>rs | <b>Hou</b>rs–<b>d</b>ay | <b>Noth</b>ing (<b>cop</b>ies <b>on</b>ly) |
| <b>Pil</b>ot <b>lig</b>ht | <b>Minu</b>tes | <b>Te</b>ns <b>o</b>f <b>minu</b>tes | <b>Da</b>ta <b>replic</b>ation <b>on</b>ly |
| <b>Wa</b>rm <b>stan</b>dby | <b>Seco</b>nds | <b>Minu</b>tes | <b>Fu</b>ll <b>sta</b>ck, <b>sca</b>led <b>do</b>wn |
| <b>Act</b>ive/<b>act</b>ive | ~0 | ~0 | <b>Fu</b>ll <b>sta</b>ck, <b>fu</b>ll <b>sca</b>le |

**Selection rules**
- <b>Pi</b>ck <b>t</b>he **cheapest** <b>o</b>ne <b>th</b>at <b>mee</b>ts **both** RTO <b>a</b>nd RPO.
- **Asynchronous replication always loses some data** (RPO > 0). <b>Ze</b>ro <b>da</b>ta <b>lo</b>ss <b>nee</b>ds <b>synchr</b>onous <b>o</b>r <b>stro</b>ngly <b>consi</b>stent <b>mul</b>ti-<b>Reg</b>ion <b>stor</b>age.
- <b>Che</b>ck **dependencies in the DR Region**: <b>iden</b>tity, DNS, <b>secr</b>ets, KMS <b>ke</b>ys, AMIs, <b>conta</b>iner <b>ima</b>ges, <b>a</b>nd **service quotas** (<b>a</b> <b>n</b>ew <b>Reg</b>ion <b>m</b>ay <b>ha</b>ve <b>l</b>ow <b>defa</b>ult <b>lim</b>its).
- **Static stability**: <b>reco</b>very <b>mu</b>st **not depend on the failed Region's control plane** (<b>f</b>or <b>exam</b>ple, <b>d</b>on't <b>pl</b>an <b>t</b>o <b>ca</b>ll <b>a</b>n API <b>i</b>n <b>t</b>he <b>bro</b>ken <b>Reg</b>ion <b>t</b>o <b>fa</b>il <b>ov</b>er).

**Exam traps**
- "RPO 1 <b>ho</b>ur, RTO 24 <b>hou</b>rs, <b>low</b>est <b>co</b>st" → **backup and restore**.
- "RPO <b>minu</b>tes, RTO <b>und</b>er <b>a</b>n <b>ho</b>ur, <b>l</b>ow <b>co</b>st" → **pilot light**.
- "RTO <b>a</b> <b>f</b>ew <b>minu</b>tes" → **warm standby**.
- "<b>N</b>o <b>down</b>time, <b>n</b>o <b>da</b>ta <b>lo</b>ss" → **active/active**.

### Continuous replication with AWS Elastic Disaster Recovery (skill 4.2.2)

**AWS Elastic Disaster Recovery (DRS)** <b>i</b>s MGN's <b>techn</b>ology <b>us</b>ed <b>f</b>or **DR** <b>inst</b>ead <b>o</b>f <b>migra</b>tion:
- <b>A</b>n <b>age</b>nt <b>o</b>n <b>ea</b>ch <b>sou</b>rce <b>ser</b>ver (<b>o</b>n-<b>pr</b>em, <b>oth</b>er <b>clo</b>uds, <b>o</b>r EC2 <b>i</b>n <b>anot</b>her <b>Reg</b>ion/AZ) **continuously replicates disks at block level** <b>in</b>to <b>a</b> **low-cost staging area** <b>i</b>n AWS (<b>sma</b>ll <b>insta</b>nces + <b>che</b>ap EBS). <b>Th</b>at <b>giv</b>es **RPO of seconds**.
- **Point-in-time recovery**: <b>i</b>t <b>kee</b>ps <b>snaps</b>hots <b>ov</b>er <b>ti</b>me, <b>s</b>o <b>y</b>ou <b>c</b>an <b>reco</b>ver <b>t</b>o **a moment before ransomware encrypted the disks** <b>o</b>r <b>bef</b>ore <b>da</b>ta <b>corru</b>ption.
- **Launch recovery instances in minutes** (RTO <b>minu</b>tes). **Drills** <b>lau</b>nch <b>reco</b>very <b>insta</b>nces **without stopping replication**.
- **Failback**: <b>aft</b>er <b>t</b>he <b>disa</b>ster, <b>repli</b>cate <b>ba</b>ck <b>t</b>o <b>t</b>he <b>orig</b>inal <b>si</b>te.

**Exam traps**
- "DR <b>f</b>or 200 <b>o</b>n-<b>pr</b>em <b>serv</b>ers, RPO <b>seco</b>nds <b>a</b>nd RTO <b>minu</b>tes, <b>a</b>t <b>l</b>ow <b>co</b>st" → **Elastic Disaster Recovery**.
- "<b>Reco</b>ver <b>serv</b>ers <b>t</b>o <b>t</b>he <b>sta</b>te <b>bef</b>ore <b>a</b> <b>ranso</b>mware <b>att</b>ack" → **DRS point-in-time recovery**.

### DR assessment and recovery procedures (skill 4.2.3)

**AWS Resilience Hub**: "<b>wi</b>ll <b>m</b>y <b>a</b>pp <b>actu</b>ally <b>me</b>et <b>i</b>ts RTO <b>a</b>nd RPO?"
1. **Define the app** <b>fr</b>om CloudFormation <b>sta</b>cks, <b>Terra</b>form <b>sta</b>te, EKS <b>clus</b>ters, <b>reso</b>urce <b>gro</b>ups <b>o</b>r myApplications.
2. <b>Att</b>ach <b>a</b> **resiliency policy**: <b>tar</b>get RTO/RPO <b>f</b>or <b>fo</b>ur <b>disru</b>ption <b>typ</b>es (**application**, **infrastructure**, **AZ** <b>a</b>nd **Region**).
3. <b>R</b>un <b>a</b>n **assessment**: <b>i</b>t <b>anal</b>yzes <b>t</b>he <b>archit</b>ecture <b>a</b>nd **estimates** <b>achie</b>vable RTO/RPO <b>v</b>s <b>t</b>he <b>targ</b>ets.
4. <b>G</b>et **recommendations**: <b>archit</b>ecture <b>chan</b>ges (<b>a</b>dd <b>Mul</b>ti-AZ), **CloudWatch alarms**, **SOPs** (<b>stan</b>dard <b>opera</b>ting <b>proce</b>dures, <b>a</b>s **SSM Automation runbooks**) <b>a</b>nd **FIS experiments** <b>t</b>o <b>te</b>st <b>i</b>t.
5. <b>Tra</b>ck <b>a</b> **resilience score**, <b>det</b>ect **drift**, <b>a</b>nd <b>a</b>dd <b>t</b>he <b>asses</b>sment <b>t</b>o **CI/CD** <b>s</b>o <b>eve</b>ry <b>rele</b>ase <b>i</b>s <b>chec</b>ked.

**Recovery procedures**
- **Systems Manager Automation runbooks** <b>scr</b>ipt <b>fail</b>over <b>ste</b>ps (<b>prom</b>ote <b>a</b> <b>repl</b>ica, <b>upd</b>ate DNS, <b>sca</b>le <b>u</b>p ASGs, <b>rest</b>ore <b>fr</b>om <b>bac</b>kup), <b>inclu</b>ding <b>appr</b>oval <b>ste</b>ps.
- **Incident Manager** <b>resp</b>onse <b>pla</b>ns <b>eng</b>age <b>t</b>he <b>rig</b>ht <b>peo</b>ple.
- **ARC Region switch** <b>pla</b>ns <b>orches</b>trate <b>a</b> <b>who</b>le <b>mul</b>ti-<b>Reg</b>ion <b>reco</b>very (<b>ne</b>xt <b>ski</b>ll).

**Exam trap:** "<b>Vali</b>date <b>whet</b>her <b>ea</b>ch <b>a</b>pp <b>mee</b>ts RTO/RPO <b>a</b>nd <b>gene</b>rate <b>runb</b>ooks" → **Resilience Hub**.

### Multi-Region DR: replication and failover (skill 4.2.4) `[also: SAA, ANS]`

<b>A</b> <b>mul</b>ti-<b>Reg</b>ion DR <b>des</b>ign <b>h</b>as <b>t</b>wo <b>hal</b>ves: **get the data there** <b>a</b>nd **move the traffic there**.

**Data replication options**
- **Aurora Global Database**: <b>stor</b>age-<b>lev</b>el <b>replic</b>ation <b>wi</b>th <b>und</b>er 1 <b>sec</b>ond <b>o</b>f <b>l</b>ag. **Switchover** (<b>plan</b>ned, **RPO 0**, <b>n</b>o <b>da</b>ta <b>lo</b>ss) <b>o</b>r **failover** (<b>unpla</b>nned).
- **DynamoDB global tables** (<b>mul</b>ti-<b>act</b>ive).
- **S3 CRR** (+ RTC <b>f</b>or <b>a</b> 15-<b>min</b>ute SLA). **S3 Multi-Region Access Points** <b>gi</b>ve <b>o</b>ne <b>endp</b>oint <b>acr</b>oss <b>buck</b>ets, <b>wi</b>th **failover controls** <b>t</b>o <b>shi</b>ft <b>traf</b>fic <b>betw</b>een <b>th</b>em.
- **ElastiCache Global Datastore**, **Secrets Manager replica secrets**, **multi-Region KMS keys**, **ECR replication**, AMI/<b>snap</b>shot <b>cop</b>ies, AWS <b>Bac</b>kup <b>cop</b>ies.

**Traffic failover options**
- **Route 53 failover/latency routing + health checks**. <b>Hea</b>lth <b>che</b>cks <b>c</b>an't <b>rea</b>ch <b>priv</b>ate <b>resou</b>rces <b>dire</b>ctly, <b>s</b>o <b>u</b>se **CloudWatch alarm-based** <b>hea</b>lth <b>che</b>cks <b>f</b>or <b>tho</b>se, <b>a</b>nd **calculated** <b>che</b>cks <b>t</b>o <b>comb</b>ine <b>seve</b>ral. DNS <b>fail</b>over <b>i</b>s <b>subj</b>ect <b>t</b>o **TTL caching**.
- **Global Accelerator**: <b>endp</b>oint <b>gro</b>up <b>hea</b>lth <b>che</b>cks <b>a</b>nd **traffic dials**. <b>Fail</b>over <b>i</b>n **seconds**, <b>wi</b>th <b>n</b>o DNS <b>cach</b>ing.
- **Amazon Application Recovery Controller (ARC)**, AWS's <b>dedic</b>ated <b>fail</b>over <b>serv</b>ice:
  - **Routing controls**: <b>o</b>n/<b>o</b>ff <b>swit</b>ches <b>bac</b>ked <b>b</b>y <b>a</b> **highly available cluster across 5 Regions**. <b>Flip</b>ping <b>a</b> <b>swi</b>tch <b>chan</b>ges <b>Rou</b>te 53 <b>hea</b>lth-<b>che</b>ck <b>sta</b>te, <b>s</b>o DNS <b>fai</b>ls <b>ov</b>er. <b>Beca</b>use <b>t</b>he <b>clus</b>ter's **data plane** <b>sta</b>ys <b>u</b>p <b>ev</b>en <b>i</b>f <b>yo</b>ur <b>prim</b>ary <b>Reg</b>ion <b>i</b>s <b>bro</b>ken, <b>t</b>he <b>fail</b>over <b>i</b>s <b>reli</b>able. <b>I</b>t's <b>delib</b>erate (<b>a</b> <b>hum</b>an <b>o</b>r <b>autom</b>ation <b>deci</b>des), <b>n</b>ot <b>trigg</b>ered <b>b</b>y <b>a</b> <b>fla</b>ky <b>hea</b>lth <b>che</b>ck.
  - **Readiness checks**: <b>contin</b>uously <b>ver</b>ify <b>t</b>he DR <b>Reg</b>ion **really matches** <b>produ</b>ction (<b>capa</b>city, <b>quo</b>tas, <b>configu</b>ration), <b>s</b>o <b>y</b>ou <b>d</b>on't <b>fi</b>nd <b>a</b> <b>mism</b>atch <b>m</b>id-<b>disa</b>ster.
  - **Zonal shift / zonal autoshift**: <b>mo</b>ve <b>traf</b>fic **away from an impaired AZ** (<b>man</b>ual, <b>o</b>r <b>autom</b>atic <b>wh</b>en AWS <b>dete</b>cts <b>a</b> <b>prob</b>lem).
  - **Region switch**: <b>mana</b>ged **plans** <b>th</b>at <b>r</b>un <b>t</b>he <b>who</b>le <b>cro</b>ss-<b>Reg</b>ion <b>reco</b>very <b>sequ</b>ence <b>i</b>n <b>ord</b>er (<b>Aur</b>ora <b>fail</b>over, <b>sca</b>le <b>u</b>p <b>comp</b>ute, <b>upd</b>ate DNS…).

**Exam traps**
- "<b>Reli</b>able, <b>sa</b>fe <b>Regi</b>onal <b>fail</b>over <b>th</b>at <b>doe</b>sn't <b>dep</b>end <b>o</b>n <b>t</b>he <b>impa</b>ired <b>Reg</b>ion's <b>cont</b>rol <b>pla</b>ne" → **ARC routing controls**.
- "<b>Orches</b>trate <b>t</b>he <b>fu</b>ll <b>mul</b>ti-<b>Reg</b>ion <b>reco</b>very <b>sequ</b>ence" → **ARC Region switch**.
- "<b>Fail</b>over <b>i</b>n <b>seco</b>nds <b>f</b>or <b>a</b> TCP <b>a</b>pp <b>wi</b>th <b>sta</b>tic IPs" → **Global Accelerator**.
- "<b>Ver</b>ify <b>t</b>he DR <b>Reg</b>ion <b>h</b>as <b>t</b>he <b>capa</b>city <b>a</b>nd <b>quo</b>tas <b>nee</b>ded" → **ARC readiness checks**.

### DR testing and validation (skill 4.2.5)

**A DR plan that hasn't been tested doesn't work.** <b>Wa</b>ys <b>t</b>o <b>te</b>st:
- **Resilience Hub** <b>assess</b>ments <b>a</b>nd <b>t</b>he **FIS experiments** <b>i</b>t <b>recom</b>mends.
- **Elastic Disaster Recovery drills**: <b>lau</b>nch <b>reco</b>very <b>insta</b>nces <b>n</b>on-<b>disrup</b>tively.
- **AWS Backup restore testing**: <b>sched</b>uled **automatic restores** <b>th</b>at <b>meas</b>ure <b>h</b>ow <b>lo</b>ng <b>rest</b>ores <b>rea</b>lly <b>ta</b>ke <b>a</b>nd <b>conf</b>irm <b>back</b>ups <b>a</b>re <b>usa</b>ble.
- **ARC readiness checks**.
- **Game days**: <b>plan</b>ned <b>exerc</b>ises <b>whe</b>re <b>t</b>he <b>te</b>am <b>ru</b>ns <b>t</b>he <b>fail</b>over <b>runb</b>ooks, <b>fir</b>st <b>i</b>n <b>n</b>on-<b>pr</b>od, <b>th</b>en <b>a</b>s <b>contr</b>olled <b>produ</b>ction <b>tes</b>ts.
- <b>Alw</b>ays **measure actual RTO/RPO** <b>a</b>nd <b>comp</b>are <b>t</b>o <b>targ</b>ets.

### Multi-cluster containers for HA/DR (skill 4.2.6)

**EKS**
- <b>R</b>un **multiple clusters** <b>acr</b>oss AZs <b>a</b>nd <b>Regi</b>ons (<b>act</b>ive/<b>act</b>ive <b>o</b>r <b>act</b>ive/<b>pass</b>ive).
- **GitOps** (<b>Ar</b>go CD <b>o</b>r <b>Fl</b>ux): <b>eve</b>ry <b>clus</b>ter's <b>configu</b>ration <b>liv</b>es <b>i</b>n <b>G</b>it <b>a</b>nd <b>i</b>s <b>appl</b>ied <b>automat</b>ically, <b>s</b>o **all clusters stay identical** <b>a</b>nd <b>a</b> <b>n</b>ew <b>o</b>ne <b>c</b>an <b>b</b>e <b>rebu</b>ilt <b>fa</b>st.
- <b>Rou</b>te 53 / <b>Glo</b>bal <b>Accele</b>rator <b>i</b>n <b>fro</b>nt <b>o</b>f <b>ea</b>ch <b>clus</b>ter's <b>ingr</b>ess.
- <b>Ba</b>ck <b>u</b>p <b>clus</b>ter <b>sta</b>te <b>a</b>nd <b>persi</b>stent <b>volu</b>mes (**Velero**, EBS/EFS <b>back</b>ups <b>v</b>ia AWS <b>Bac</b>kup).
- **Cell-based clusters** <b>lim</b>it <b>bla</b>st <b>rad</b>ius. **Blue/green clusters** <b>f</b>or <b>upgr</b>ades (<b>bui</b>ld <b>a</b> <b>n</b>ew <b>clus</b>ter <b>o</b>n <b>t</b>he <b>n</b>ew <b>vers</b>ion, <b>shi</b>ft <b>traf</b>fic, <b>del</b>ete <b>t</b>he <b>o</b>ld <b>o</b>ne).

**ECS**
- <b>Spr</b>ead <b>tas</b>ks <b>acr</b>oss AZs (*<b>spr</b>ead <b>place</b>ment*).
- <b>Dupli</b>cate <b>clus</b>ters <b>i</b>n <b>anot</b>her <b>Reg</b>ion, <b>depl</b>oyed <b>b</b>y <b>t</b>he <b>sa</b>me IaC/<b>pipel</b>ines.
- <b>Repli</b>cate <b>ima</b>ges (ECR) <b>a</b>nd <b>da</b>ta, <b>a</b>nd <b>fa</b>il <b>ov</b>er <b>wi</b>th DNS <b>o</b>r <b>Glo</b>bal <b>Accele</b>rator.

**Exam trap:** "<b>Kuber</b>netes <b>workl</b>oads <b>mu</b>st <b>surv</b>ive <b>a</b> <b>Reg</b>ion <b>out</b>age" → **multi-Region EKS clusters + GitOps + global routing + replicated data**.

---

## Task 4.3: Business continuity and resiliency

### Centralized backup governance (skill 4.3.1) `[also: SOA, SCS]`

**AWS Backup** <b>centra</b>lizes <b>back</b>ups <b>acr</b>oss <b>serv</b>ices (EC2/EBS, RDS/<b>Aur</b>ora, DynamoDB, EFS, FSx, S3 <b>a</b>nd <b>mo</b>re). <b>Wi</b>th **AWS Organizations**:
- **Backup policies**: <b>def</b>ine <b>bac</b>kup <b>pla</b>ns (<b>frequ</b>ency, <b>reten</b>tion, <b>co</b>py <b>rul</b>es) **once** <b>a</b>nd <b>att</b>ach <b>th</b>em <b>t</b>o OUs <b>o</b>r <b>acco</b>unts. <b>Eve</b>ry <b>acco</b>unt <b>ge</b>ts <b>th</b>em <b>automat</b>ically, <b>a</b>nd <b>loc</b>al <b>adm</b>ins <b>c</b>an't <b>rem</b>ove <b>th</b>em.
- **Delegated administrator** (<b>r</b>un <b>i</b>t <b>fr</b>om <b>a</b> <b>bac</b>kup <b>o</b>r <b>secu</b>rity <b>acco</b>unt).
- **Cross-account and cross-Region copies** <b>in</b>to <b>a</b> **central backup account**, <b>s</b>o <b>a</b> <b>compro</b>mised <b>work</b>load <b>acco</b>unt <b>c</b>an't <b>del</b>ete <b>i</b>ts <b>o</b>wn <b>back</b>ups.
- **Backup Vault Lock** (<b>immuta</b>bility, <b>ski</b>ll 4.3.4).
- **Logically air-gapped vaults**: <b>isol</b>ated <b>vau</b>lts, <b>loc</b>ked <b>b</b>y <b>defa</b>ult, <b>encry</b>pted <b>wi</b>th AWS-<b>own</b>ed <b>ke</b>ys, <b>a</b>nd **shareable via RAM to a separate recovery account** <b>s</b>o <b>y</b>ou <b>c</b>an <b>rest</b>ore <b>ev</b>en <b>i</b>f <b>yo</b>ur <b>o</b>rg <b>i</b>s <b>compro</b>mised.
- **Backup Audit Manager**: <b>frame</b>works <b>a</b>nd <b>cont</b>rols ("<b>a</b>re <b>a</b>ll <b>resou</b>rces <b>bac</b>ked <b>u</b>p <b>dai</b>ly? <b>cop</b>ied <b>cro</b>ss-<b>Reg</b>ion?") <b>wi</b>th <b>repo</b>rts.
- **Restore testing**, **legal holds** (<b>prev</b>ent <b>dele</b>tion <b>dur</b>ing <b>litig</b>ation), **tag-based resource selection** (<b>ba</b>ck <b>u</b>p <b>every</b>thing <b>tag</b>ged `backup=daily`), <b>a</b>nd <b>serv</b>ice <b>o</b>pt-<b>i</b>n <b>sett</b>ings.

**Exam trap:** "<b>Enfo</b>rce <b>dai</b>ly <b>back</b>ups <b>wi</b>th 35-<b>d</b>ay <b>reten</b>tion <b>a</b>nd <b>a</b> <b>cro</b>ss-<b>acco</b>unt <b>co</b>py <b>i</b>n <b>a</b>ll <b>acco</b>unts" → **AWS Backup organization backup policies + central backup account**.

### Failover tests and measuring recovery time (skill 4.3.2)

**AWS Fault Injection Service (FIS)** <b>inje</b>cts <b>re</b>al <b>fail</b>ures <b>o</b>n <b>purp</b>ose. <b>Scena</b>rios <b>incl</b>ude **AZ power interruption**, **cross-Region connectivity disruption**, <b>inst</b>ance/<b>ta</b>sk <b>termin</b>ation, RDS/<b>Aur</b>ora <b>fail</b>over, <b>netw</b>ork <b>disru</b>ption <b>a</b>nd **API throttling**. <b>Ea</b>ch <b>exper</b>iment <b>h</b>as **stop conditions** (CloudWatch <b>ala</b>rms <b>th</b>at <b>abo</b>rt <b>i</b>t <b>i</b>f <b>cust</b>omer <b>imp</b>act <b>ge</b>ts <b>t</b>oo <b>hi</b>gh).

<b>T</b>o **measure** <b>reco</b>very: <b>wat</b>ch CloudWatch <b>metr</b>ics, **Route 53 health check** <b>sta</b>tus <b>chan</b>ges <b>a</b>nd <b>times</b>tamps, <b>a</b>nd **CloudWatch Synthetics canaries** (<b>scri</b>pts <b>th</b>at <b>a</b>ct <b>li</b>ke <b>use</b>rs <b>eve</b>ry <b>min</b>ute). <b>Th</b>is <b>reco</b>rds <b>exac</b>tly <b>h</b>ow <b>lo</b>ng <b>detec</b>tion, <b>fail</b>over <b>a</b>nd <b>reco</b>very <b>to</b>ok, <b>s</b>o <b>y</b>ou <b>c</b>an <b>comp</b>are <b>th</b>at <b>wi</b>th <b>t</b>he RTO.

**Exam trap:** "<b>Meas</b>ure <b>h</b>ow <b>lo</b>ng <b>Rou</b>te 53 <b>fail</b>over <b>tak</b>es <b>dur</b>ing <b>a</b>n AZ <b>fail</b>ure" → **FIS AZ scenario + health check/canary metrics**.

### Resilient design: redundancy, fault tolerance, self-healing (skill 4.3.3) `[also: SAA]`

**Redundancy**: <b>n</b>o <b>sin</b>gle <b>co</b>py <b>o</b>f <b>anyt</b>hing <b>crit</b>ical.
- **Multi-AZ everything**: ASGs <b>acr</b>oss 3 AZs, <b>lo</b>ad <b>balan</b>cers, RDS <b>Mul</b>ti-AZ, <b>Aur</b>ora <b>repl</b>icas, **a NAT gateway per AZ**, ElastiCache <b>Mul</b>ti-AZ.
- <b>Mul</b>ti-<b>Reg</b>ion <b>f</b>or <b>crit</b>ical <b>syst</b>ems, <b>a</b>nd <b>redun</b>dant <b>connec</b>tivity (**DX + VPN backup**).

**Fault tolerance**: <b>ke</b>ep <b>work</b>ing *<b>dur</b>ing* <b>fail</b>ure.
- **Static stability**: <b>provi</b>sion <b>eno</b>ugh <b>capa</b>city <b>th</b>at <b>los</b>ing <b>a</b>n AZ **needs no scaling action**. <b>Exam</b>ple: <b>y</b>ou <b>ne</b>ed 6 <b>insta</b>nces, <b>s</b>o <b>r</b>un 3 <b>p</b>er AZ <b>i</b>n **3 AZs** (9 <b>tot</b>al). <b>I</b>f <b>o</b>ne AZ <b>di</b>es, 6 <b>rem</b>ain. <b>Y</b>ou <b>d</b>on't <b>dep</b>end <b>o</b>n <b>Au</b>to <b>Scal</b>ing <b>launc</b>hing <b>insta</b>nces (<b>a</b> <b>cont</b>rol-<b>pla</b>ne <b>act</b>ion) <b>i</b>n <b>t</b>he <b>mid</b>dle <b>o</b>f <b>a</b>n <b>inci</b>dent, <b>wh</b>en <b>capa</b>city <b>m</b>ay <b>b</b>e <b>sca</b>rce.
- **Cells** (<b>indepe</b>ndent <b>cop</b>ies <b>serv</b>ing <b>subs</b>ets <b>o</b>f <b>custo</b>mers), **bulkheads** (<b>sepa</b>rate <b>reso</b>urce <b>poo</b>ls <b>s</b>o <b>o</b>ne <b>fail</b>ure <b>doe</b>sn't <b>dra</b>in <b>every</b>thing), **graceful degradation** (<b>tu</b>rn <b>o</b>ff <b>n</b>on-<b>essen</b>tial <b>feat</b>ures <b>inst</b>ead <b>o</b>f <b>fail</b>ing <b>compl</b>etely), **queues** <b>t</b>o <b>abs</b>orb <b>spi</b>kes.
- **Retries with exponential backoff and jitter** (<b>rando</b>mized <b>wai</b>ts <b>s</b>o <b>clie</b>nts <b>d</b>on't <b>ret</b>ry <b>i</b>n <b>sy</b>nc), **timeouts**, **circuit breakers** (<b>st</b>op <b>call</b>ing <b>a</b> <b>fail</b>ing <b>depen</b>dency <b>f</b>or <b>a</b> <b>whi</b>le).

**Self-healing**: <b>autom</b>atic <b>reco</b>very <b>with</b>out <b>hum</b>ans.
- ASG + **ELB health checks** <b>repl</b>ace <b>unhea</b>lthy <b>insta</b>nces. ECS/EKS <b>resch</b>edule <b>fai</b>led <b>tas</b>ks <b>a</b>nd <b>po</b>ds. <b>Lam</b>bda <b>retr</b>ies <b>asy</b>nc <b>eve</b>nts.
- <b>Rou</b>te 53 / <b>Glo</b>bal <b>Accele</b>rator <b>fa</b>il <b>ov</b>er. RDS <b>fai</b>ls <b>ov</b>er <b>t</b>o <b>t</b>he <b>stan</b>dby <b>automat</b>ically.
- **ARC zonal autoshift** <b>mov</b>es <b>traf</b>fic <b>aw</b>ay <b>fr</b>om <b>a</b> <b>fail</b>ing AZ. **EC2 auto recovery** <b>rest</b>arts <b>insta</b>nces <b>o</b>n <b>n</b>ew <b>hard</b>ware.
- <b>Autom</b>ated <b>remedi</b>ation: **EventBridge rule → SSM Automation**.

**Exam trap:** "<b>Surv</b>ive <b>t</b>he <b>lo</b>ss <b>o</b>f <b>a</b>n AZ <b>wi</b>th <b>n</b>o <b>scal</b>ing <b>acti</b>ons <b>nee</b>ded" → **static stability: over-provision across 3 AZs**.

### Ransomware and accidental deletion protection (skill 4.3.4) `[also: SCS]`

<b>Ranso</b>mware <b>attac</b>kers <b>oft</b>en **delete or encrypt backups first**, <b>th</b>en <b>t</b>he <b>da</b>ta. <b>Defe</b>nses <b>ma</b>ke <b>back</b>ups **immutable** (<b>unchan</b>geable <b>a</b>nd <b>undele</b>table <b>f</b>or <b>a</b> <b>per</b>iod):

- **S3 Object Lock** (<b>nee</b>ds **versioning**): **WORM** <b>stor</b>age.
  - **Governance mode**: <b>use</b>rs <b>wi</b>th <b>a</b> <b>spec</b>ial <b>permi</b>ssion <b>c</b>an <b>over</b>ride <b>i</b>t.
  - **Compliance mode**: **nobody, not even root**, <b>c</b>an <b>del</b>ete <b>o</b>r <b>shor</b>ten <b>reten</b>tion <b>unt</b>il <b>i</b>t <b>expi</b>res.
  - **Legal hold**: <b>n</b>o <b>exp</b>iry <b>da</b>te <b>unt</b>il <b>i</b>t's <b>remo</b>ved.
  - <b>A</b>dd **MFA Delete** <b>f</b>or <b>versi</b>oned <b>buck</b>ets.
- **EBS snapshot lock**: <b>lo</b>ck <b>snaps</b>hots <b>f</b>or <b>a</b> <b>dura</b>tion <b>i</b>n **governance** <b>o</b>r **compliance** <b>mo</b>de, <b>s</b>o <b>th</b>ey <b>c</b>an't <b>b</b>e <b>dele</b>ted <b>ev</b>en <b>b</b>y <b>adm</b>ins.
- **AWS Backup Vault Lock**: <b>i</b>n **compliance mode**, <b>aft</b>er <b>a</b> <b>sho</b>rt <b>gra</b>ce <b>per</b>iod, <b>t</b>he <b>vau</b>lt's <b>reten</b>tion <b>sett</b>ings <b>bec</b>ome **permanently immutable**. <b>Nob</b>ody <b>c</b>an <b>del</b>ete <b>reco</b>very <b>poi</b>nts <b>ear</b>ly.
- **Logically air-gapped vaults** (<b>ski</b>ll 4.3.1).
- **Recycle Bin**: <b>reten</b>tion <b>rul</b>es <b>th</b>at <b>l</b>et <b>y</b>ou **recover accidentally deleted** EBS <b>snaps</b>hots <b>a</b>nd AMIs <b>f</b>or <b>a</b> <b>s</b>et <b>per</b>iod.
- <b>A</b> **separate backup account** <b>wi</b>th <b>a</b>n **SCP denying backup deletion**, <b>pl</b>us <b>lea</b>st <b>privi</b>lege.
- <b>Detec</b>tion: **GuardDuty** (<b>malic</b>ious <b>acti</b>vity), **Macie** (<b>sensi</b>tive <b>da</b>ta <b>expo</b>sure).
- <b>Reco</b>very: **Elastic Disaster Recovery point-in-time** <b>reco</b>very <b>t</b>o <b>bef</b>ore <b>t</b>he <b>att</b>ack.

**Exam traps**
- "EBS <b>snaps</b>hots <b>mu</b>st <b>n</b>ot <b>b</b>e <b>delet</b>able <b>f</b>or 30 <b>da</b>ys, <b>ev</b>en <b>b</b>y <b>adm</b>ins" → **EBS snapshot lock (compliance mode)**.
- "<b>Immut</b>able <b>centra</b>lized <b>back</b>ups" → **Backup Vault Lock (compliance) + logically air-gapped vault**.
- "<b>Reco</b>ver <b>a</b>n <b>accide</b>ntally <b>dele</b>ted AMI" → **Recycle Bin**.

### Chaos engineering (skill 4.3.5)

**Chaos engineering** = <b>delibe</b>rately <b>brea</b>king <b>thi</b>ngs **in a controlled way** <b>t</b>o <b>fi</b>nd <b>weakn</b>esses <b>bef</b>ore <b>re</b>al <b>outa</b>ges <b>d</b>o.

**The method**
1. <b>Def</b>ine **steady state**: <b>a</b> <b>measu</b>rable "<b>nor</b>mal" (<b>f</b>or <b>exam</b>ple p99 <b>late</b>ncy < 300 <b>m</b>s <b>a</b>nd <b>err</b>or <b>ra</b>te < 0.1%).
2. <b>Fo</b>rm <b>a</b> **hypothesis**: "<b>i</b>f <b>o</b>ne AZ <b>fai</b>ls, <b>ste</b>ady <b>sta</b>te <b>sti</b>ll <b>hol</b>ds".
3. <b>R</b>un <b>a</b> **controlled experiment** <b>wi</b>th <b>a</b> <b>limi</b>ted **blast radius** (<b>a</b> <b>sma</b>ll <b>perce</b>ntage <b>o</b>f <b>insta</b>nces, <b>n</b>on-<b>pr</b>od <b>fir</b>st) <b>a</b>nd **stop conditions**.
4. **Observe**. <b>I</b>f <b>ste</b>ady <b>sta</b>te <b>bro</b>ke, <b>y</b>ou <b>fou</b>nd <b>a</b> <b>weak</b>ness: **fix it**.
5. **Automate** <b>t</b>he <b>experi</b>ments <b>i</b>n <b>pipel</b>ines <b>s</b>o <b>resil</b>ience <b>i</b>s <b>r</b>e-<b>chec</b>ked <b>contin</b>uously.

**AWS Fault Injection Service (FIS)**
- **Experiment templates** <b>def</b>ine:
  - **Actions**: <b>st</b>op/<b>termi</b>nate EC2, CPU <b>o</b>r <b>mem</b>ory <b>str</b>ess (<b>v</b>ia SSM), ECS/EKS <b>ta</b>sk <b>a</b>nd <b>p</b>od <b>fau</b>lts, **network latency, packet loss or blackhole**, **API errors and throttling injection**, RDS/<b>Aur</b>ora <b>fail</b>over, **pause DynamoDB global table replication**, <b>pl</b>us <b>p</b>re-<b>bui</b>lt **scenarios** (AZ <b>pow</b>er <b>interr</b>uption, <b>cro</b>ss-<b>Reg</b>ion <b>connec</b>tivity).
  - **Targets**: <b>b</b>y <b>ta</b>gs <b>o</b>r <b>reso</b>urce IDs, <b>wi</b>th **percentage selection** (<b>f</b>or <b>exam</b>ple 20% <b>o</b>f <b>insta</b>nces <b>tag</b>ged `app=web`).
  - **Stop conditions**: CloudWatch <b>ala</b>rms <b>th</b>at <b>ha</b>lt <b>t</b>he <b>exper</b>iment <b>automat</b>ically.
  - <b>A</b>n **IAM role** FIS <b>us</b>es <b>t</b>o <b>inj</b>ect <b>fau</b>lts.
- <b>Exper</b>iment <b>repo</b>rts, <b>a</b> <b>scen</b>ario <b>libr</b>ary <b>a</b>nd <b>saf</b>ety <b>lev</b>ers (<b>t</b>o <b>st</b>op <b>a</b>ll <b>runn</b>ing <b>experi</b>ments <b>a</b>t <b>on</b>ce).

**Exam trap:** "<b>Ver</b>ify <b>t</b>he <b>sys</b>tem <b>toler</b>ates <b>inst</b>ance <b>fail</b>ures <b>with</b>out <b>cust</b>omer <b>imp</b>act, <b>stop</b>ping <b>automat</b>ically <b>i</b>f <b>err</b>ors <b>ri</b>se" → **FIS experiment template with CloudWatch-alarm stop conditions**.

---

## Gotchas and exam traps

- **RPO = data loss (copy frequency)**. **RTO = downtime (what's running + automation)**.
- <b>Depen</b>dency <b>da</b>ta <b>f</b>or <b>wa</b>ve <b>plan</b>ning <b>nee</b>ds <b>Applic</b>ation <b>Disco</b>very <b>Serv</b>ice **agents** (<b>o</b>r <b>Trans</b>form <b>anal</b>ysis).
- <b>Reh</b>ost → **AWS Transform MGN** (<b>form</b>erly <b>Applic</b>ation <b>Migra</b>tion <b>Serv</b>ice). AI-<b>assi</b>sted <b>migra</b>tion/<b>moderni</b>zation → **AWS Transform**.
- <b>Heterog</b>eneous <b>data</b>base → **Schema Conversion/SCT + DMS full load + CDC**. SQL <b>Ser</b>ver <b>ap</b>ps <b>o</b>n PostgreSQL → **Babelfish**.
- <b>Hu</b>ge <b>da</b>ta <b>ov</b>er <b>a</b> <b>sl</b>ow <b>li</b>nk → **Snowball Edge / Data Transfer Terminal**. <b>Ongo</b>ing <b>sy</b>nc → **DataSync**.
- <b>Increm</b>ental <b>moderni</b>zation → **strangler fig**.
- DR <b>lad</b>der: <b>bac</b>kup & <b>rest</b>ore → <b>pil</b>ot <b>lig</b>ht → <b>wa</b>rm <b>stan</b>dby → <b>act</b>ive/<b>act</b>ive. <b>Pi</b>ck <b>t</b>he **cheapest that meets both** <b>targ</b>ets.
- **Elastic Disaster Recovery** = <b>conti</b>nuous <b>replic</b>ation, <b>che</b>ap <b>stag</b>ing, <b>poi</b>nt-<b>i</b>n-<b>ti</b>me <b>reco</b>very, <b>dri</b>lls, <b>fail</b>back.
- **Resilience Hub** = RTO/RPO <b>asses</b>sment + <b>recommen</b>dations. **ARC** = <b>rout</b>ing <b>cont</b>rols, <b>readi</b>ness <b>che</b>cks, <b>zon</b>al <b>shi</b>ft, <b>Reg</b>ion <b>swi</b>tch.
- **Global Accelerator** <b>fai</b>ls <b>ov</b>er <b>i</b>n <b>seco</b>nds (<b>n</b>o DNS <b>cach</b>ing).
- <b>Immuta</b>bility: **Object Lock (compliance)**, **EBS snapshot lock**, **Vault Lock**. <b>Accid</b>ental <b>dele</b>tes → **Recycle Bin**.
- **Static stability**: <b>p</b>re-<b>provi</b>sion <b>capa</b>city <b>acr</b>oss 3 AZs.
- FIS <b>experi</b>ments <b>ne</b>ed **stop conditions**. <b>Cha</b>os <b>nee</b>ds <b>a</b> **steady-state hypothesis**.

## Quick-recall summary

- **Migrate**: RPO/RTO, 7 <b>R</b>s, <b>Ass</b>ess/<b>Mobi</b>lize/<b>Migr</b>ate, <b>Disco</b>very <b>Serv</b>ice, <b>Migra</b>tion <b>H</b>ub, <b>Migra</b>tion <b>Evalu</b>ator, AWS <b>Trans</b>form, <b>wav</b>es; MGN <b>reh</b>ost <b>mecha</b>nics; DMS <b>mod</b>es <b>a</b>nd <b>Sch</b>ema <b>Conve</b>rsion, <b>nat</b>ive <b>too</b>ls, DataSync/<b>Snow</b>ball/<b>Da</b>ta <b>Tran</b>sfer <b>Term</b>inal; <b>repla</b>tform <b>targ</b>ets; <b>stran</b>gler <b>f</b>ig <b>a</b>nd <b>microse</b>rvices; <b>mainf</b>rame/.NET/<b>data</b>base <b>moderni</b>zation (<b>Trans</b>form, <b>B</b>lu <b>A</b>ge, <b>Babel</b>fish).
- **DR**: <b>fo</b>ur <b>strat</b>egies, <b>Elas</b>tic <b>Disa</b>ster <b>Reco</b>very, <b>Resil</b>ience <b>H</b>ub + SSM <b>runb</b>ooks, <b>mul</b>ti-<b>Reg</b>ion <b>replic</b>ation + <b>Rou</b>te 53 / <b>Glo</b>bal <b>Accele</b>rator / ARC, DR <b>test</b>ing, <b>mul</b>ti-<b>clus</b>ter EKS/ECS.
- **Continuity**: AWS <b>Bac</b>kup <b>o</b>rg <b>poli</b>cies <b>a</b>nd <b>a</b>ir-<b>gap</b>ped <b>vau</b>lts, FIS <b>fail</b>over <b>tes</b>ts, <b>redun</b>dancy <b>a</b>nd <b>sta</b>tic <b>stabi</b>lity <b>a</b>nd <b>se</b>lf-<b>heal</b>ing, <b>immuta</b>bility (<b>Obj</b>ect <b>Lo</b>ck, EBS <b>snap</b>shot <b>lo</b>ck, <b>Vau</b>lt <b>Lo</b>ck, <b>Recy</b>cle <b>B</b>in), <b>cha</b>os <b>engine</b>ering <b>met</b>hod.
