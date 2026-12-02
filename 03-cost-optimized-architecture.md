# Domain 3: Cost-Optimized Architecture Design (15%)

> <b>Abo</b>ut 10 <b>o</b>f <b>t</b>he 65 <b>sco</b>red <b>quest</b>ions.
>
> **How to read this file.** <b>Ea</b>ch <b>top</b>ic <b>cov</b>ers <b>wh</b>at <b>y</b>ou're <b>pay</b>ing <b>f</b>or, <b>h</b>ow <b>t</b>he <b>pric</b>ing <b>wor</b>ks, <b>a</b>nd <b>h</b>ow <b>t</b>o <b>low</b>er <b>i</b>t, <b>th</b>en <b>t</b>he **exam trap**. <b>N</b>o <b>oth</b>er <b>cou</b>rse <b>i</b>s <b>assu</b>med. <b>Fin</b>al-<b>we</b>ek <b>revi</b>sion: [06-<b>che</b>at-<b>she</b>et.<b>m</b>d](06-cheat-sheet.md). <b>Abbrevi</b>ations: [00-<b>abbrevi</b>ations-<b>glos</b>sary.<b>m</b>d](00-abbreviations-glossary.md).

## Table of contents

- [<b>T</b>he <b>co</b>st <b>mind</b>set](#the-cost-mindset)
- [<b>Ta</b>sk 3.1: <b>Archite</b>ctures <b>bas</b>ed <b>o</b>n <b>pric</b>ing <b>mod</b>els](#task-31-architectures-based-on-pricing-models)
- [<b>Ta</b>sk 3.2: <b>Da</b>ta <b>tran</b>sfer <b>a</b>nd <b>netw</b>ork <b>cos</b>ts](#task-32-data-transfer-and-network-costs)
- [<b>Ta</b>sk 3.3: <b>Co</b>st <b>alloc</b>ation <b>a</b>nd <b>visib</b>ility](#task-33-cost-allocation-and-visibility)
- [<b>Ta</b>sk 3.4: <b>Stor</b>age <b>a</b>nd <b>data</b>base <b>cos</b>ts](#task-34-storage-and-database-costs)
- [<b>Gotc</b>has <b>a</b>nd <b>ex</b>am <b>tra</b>ps](#gotchas-and-exam-traps)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

---

## The cost mindset

<b>A</b>n AWS <b>bi</b>ll <b>i</b>s <b>dri</b>ven <b>b</b>y <b>fi</b>ve <b>lev</b>ers. <b>Alm</b>ost <b>eve</b>ry <b>co</b>st <b>ques</b>tion <b>pul</b>ls <b>o</b>ne <b>o</b>f <b>th</b>em:

1. **How you buy**: <b>O</b>n-<b>Dem</b>and <b>v</b>s <b>commit</b>ments (<b>Savi</b>ngs <b>Pla</b>ns, <b>Rese</b>rved <b>Insta</b>nces) <b>v</b>s <b>Sp</b>ot.
2. **How much you run**: <b>rig</b>ht-<b>siz</b>ing (<b>n</b>ot <b>pay</b>ing <b>f</b>or <b>id</b>le CPU) <b>a</b>nd <b>scal</b>ing (<b>turn</b>ing <b>thi</b>ngs <b>o</b>ff <b>wh</b>en <b>unu</b>sed).
3. **What you run on**: <b>chea</b>per <b>hard</b>ware (<b>Grav</b>iton), <b>serve</b>rless <b>v</b>s <b>serv</b>ers, <b>mana</b>ged <b>v</b>s <b>se</b>lf-<b>r</b>un.
4. **Where data moves**: <b>da</b>ta <b>tran</b>sfer <b>betw</b>een AZs, <b>Regi</b>ons <b>a</b>nd <b>t</b>he <b>inte</b>rnet, <b>pl</b>us NAT <b>a</b>nd <b>Tran</b>sit <b>Gate</b>way <b>proce</b>ssing <b>fe</b>es. <b>Oft</b>en <b>t</b>he <b>hid</b>den <b>bigg</b>est <b>co</b>st.
5. **How long you keep things**: <b>stor</b>age <b>tie</b>rs, <b>lifec</b>ycle <b>rul</b>es, <b>l</b>og <b>reten</b>tion, <b>bac</b>kup <b>reten</b>tion.

"<b>Mo</b>st <b>co</b>st-<b>effec</b>tive" <b>o</b>n <b>t</b>he <b>ex</b>am <b>mea</b>ns **the cheapest option that still meets every requirement**. <b>A</b>n <b>ans</b>wer <b>th</b>at's <b>chea</b>per <b>b</b>ut <b>bre</b>aks <b>t</b>he RPO <b>o</b>r <b>t</b>he <b>secu</b>rity <b>requir</b>ement <b>i</b>s <b>wro</b>ng.

---

## Task 3.1: Architectures based on pricing models

### Purchase options (skill 3.1.1) `[also: SAA]`

**On-Demand**: <b>p</b>ay <b>p</b>er <b>sec</b>ond/<b>ho</b>ur <b>wi</b>th <b>n</b>o <b>commi</b>tment. <b>Mo</b>st <b>expen</b>sive <b>p</b>er <b>ho</b>ur, <b>mo</b>st <b>flex</b>ible. <b>U</b>se <b>i</b>t <b>f</b>or <b>spi</b>ky, <b>sho</b>rt-<b>liv</b>ed <b>o</b>r <b>unkn</b>own <b>workl</b>oads.

**Savings Plans (SPs)**: <b>y</b>ou <b>com</b>mit <b>t</b>o **spend a fixed $/hour for 1 or 3 years** (<b>f</b>or <b>exam</b>ple "$10/<b>ho</b>ur"). <b>Every</b>thing <b>u</b>p <b>t</b>o <b>th</b>at <b>amo</b>unt <b>i</b>s <b>bil</b>led <b>a</b>t <b>t</b>he <b>disco</b>unted <b>ra</b>te, <b>a</b>nd <b>usa</b>ge <b>abo</b>ve <b>i</b>t <b>i</b>s <b>O</b>n-<b>Dem</b>and. <b>Y</b>ou <b>c</b>an <b>p</b>ay <b>a</b>ll <b>upfr</b>ont, <b>parti</b>ally <b>upfr</b>ont <b>o</b>r <b>noth</b>ing <b>upfr</b>ont (<b>mo</b>re <b>upfr</b>ont <b>giv</b>es <b>a</b> <b>big</b>ger <b>disc</b>ount).

| <b>Savi</b>ngs <b>Pl</b>an | <b>Disc</b>ount (<b>u</b>p <b>t</b>o) | <b>Appl</b>ies <b>t</b>o | <b>Flexib</b>ility |
|---|---|---|---|
| **Compute Savings Plans** | ~66% | EC2 (**any** <b>fam</b>ily, <b>si</b>ze, <b>Reg</b>ion, OS), **Fargate**, **Lambda** | <b>High</b>est: <b>mo</b>ve <b>fr</b>om EC2 <b>t</b>o <b>conta</b>iners <b>t</b>o <b>serve</b>rless <b>a</b>nd <b>ke</b>ep <b>t</b>he <b>disc</b>ount |
| **EC2 Instance Savings Plans** | ~72% | **One instance family in one Region** (<b>f</b>or <b>exam</b>ple `m7g` <b>i</b>n `eu-west-1`), <b>a</b>ny <b>si</b>ze/OS <b>wit</b>hin <b>i</b>t | <b>Low</b>er, <b>big</b>ger <b>disc</b>ount |
| **SageMaker Savings Plans** | ~64% | SageMaker <b>trai</b>ning, <b>infer</b>ence, <b>noteb</b>ooks | <b>A</b>ny <b>inst</b>ance <b>a</b>nd <b>Reg</b>ion <b>i</b>n SageMaker |
| **Database Savings Plans** | <b>Commi</b>tment-<b>bas</b>ed | <b>Mana</b>ged <b>data</b>base <b>serv</b>ices | <b>Le</b>ts <b>y</b>ou <b>cha</b>nge <b>eng</b>ine <b>o</b>r <b>inst</b>ance <b>si</b>ze <b>a</b>nd <b>ke</b>ep <b>t</b>he <b>disc</b>ount |

**Reserved Instances (RIs)**: <b>t</b>he <b>old</b>er <b>mod</b>el, <b>whe</b>re <b>y</b>ou <b>rese</b>rve <b>spec</b>ific <b>inst</b>ance <b>attri</b>butes <b>f</b>or 1 <b>o</b>r 3 <b>yea</b>rs.
- **Standard RI** (<b>u</b>p <b>t</b>o ~72%): <b>fix</b>ed <b>attri</b>butes. <b>C</b>an <b>b</b>e **sold** <b>o</b>n <b>t</b>he RI <b>Market</b>place.
- **Convertible RI** (<b>u</b>p <b>t</b>o ~66%): <b>c</b>an <b>b</b>e **exchanged** <b>f</b>or <b>oth</b>er <b>attri</b>butes.
- **Zonal RI** (<b>sco</b>ped <b>t</b>o <b>o</b>ne AZ) **also reserves capacity**. <b>Regi</b>onal RIs <b>a</b>nd <b>Savi</b>ngs <b>Pla</b>ns <b>gi</b>ve **only a discount, not guaranteed capacity**.
- <b>Data</b>base <b>equiva</b>lents: **reserved DB instances** (RDS, <b>Aur</b>ora), <b>rese</b>rved <b>nod</b>es (<b>Reds</b>hift, ElastiCache, OpenSearch), **DynamoDB reserved capacity**.

**Spot Instances**: <b>spa</b>re EC2 <b>capa</b>city <b>a</b>t **up to 90% off**. AWS <b>c</b>an **reclaim it with a 2-minute warning**. <b>On</b>ly <b>f</b>or <b>wo</b>rk <b>th</b>at <b>toler</b>ates <b>interr</b>uption: <b>state</b>less <b>w</b>eb <b>tie</b>rs, <b>bat</b>ch <b>jo</b>bs, CI/CD <b>bui</b>lds, <b>conta</b>iners, <b>b</b>ig <b>da</b>ta, ML <b>trai</b>ning <b>wi</b>th <b>checkp</b>oints.
- <b>U</b>se **many instance types and AZs** (<b>diver</b>sify), <b>t</b>he **price-capacity-optimized** <b>alloc</b>ation <b>stra</b>tegy (<b>pic</b>ks <b>t</b>he <b>poo</b>ls <b>lea</b>st <b>lik</b>ely <b>t</b>o <b>b</b>e <b>interr</b>upted), **mixed instances policies** <b>i</b>n <b>Au</b>to <b>Scal</b>ing <b>gro</b>ups, EC2 <b>Fle</b>et/<b>Sp</b>ot <b>Fle</b>et, <b>a</b>nd **capacity rebalancing** (<b>repl</b>ace <b>insta</b>nces <b>proact</b>ively <b>wh</b>en <b>interr</b>uption <b>ri</b>sk <b>ris</b>es).

**Guaranteed capacity** (<b>wh</b>en <b>y</b>ou <b>ne</b>ed <b>t</b>o <b>b</b>e *<b>su</b>re* <b>t</b>he <b>insta</b>nces <b>exi</b>st):
- **On-Demand Capacity Reservations**: <b>rese</b>rve <b>insta</b>nces <b>i</b>n <b>a</b>n AZ, <b>bil</b>led <b>whet</b>her <b>us</b>ed <b>o</b>r <b>n</b>ot. <b>Comb</b>ine <b>wi</b>th <b>Savi</b>ngs <b>Pla</b>ns <b>f</b>or <b>a</b> <b>disc</b>ount. <b>U</b>se <b>f</b>or DR <b>o</b>r <b>b</b>ig <b>eve</b>nts.
- **EC2 Capacity Blocks for ML**: <b>rese</b>rve **GPU instances for a set period** (<b>da</b>ys <b>t</b>o <b>wee</b>ks) <b>f</b>or <b>trai</b>ning <b>ru</b>ns.

**Provisioned capacity** (<b>n</b>on-EC2): DynamoDB <b>provis</b>ioned <b>mo</b>de, <b>Kine</b>sis <b>sha</b>rds, <b>Aur</b>ora <b>provis</b>ioned, <b>Bedr</b>ock <b>Provis</b>ioned <b>Throu</b>ghput. <b>Y</b>ou <b>p</b>ay <b>f</b>or <b>a</b> <b>fix</b>ed <b>capa</b>city, <b>whi</b>ch <b>i</b>s <b>chea</b>per <b>th</b>an <b>o</b>n-<b>dem</b>and <b>wh</b>en <b>t</b>he <b>lo</b>ad <b>i</b>s <b>ste</b>ady <b>a</b>nd <b>predic</b>table.

**The standard strategy**
```
 cost ▲      ┌─── spiky peaks ─────► On-Demand (or Spot if interruptible)
      │   ┌──┘
      │───┘─────── steady baseline ─► Savings Plans / RIs
      └──────────────────────────────► time
```
- <b>Cov</b>er <b>t</b>he **always-on baseline** <b>wi</b>th <b>Savi</b>ngs <b>Pla</b>ns/RIs. <b>U</b>se **Cost Explorer's recommendations** <b>a</b>nd <b>wat</b>ch **utilization** (<b>a</b>re <b>y</b>ou <b>usi</b>ng <b>wh</b>at <b>y</b>ou <b>commi</b>tted?) <b>a</b>nd **coverage** (<b>h</b>ow <b>mu</b>ch <b>usa</b>ge <b>i</b>s <b>disco</b>unted).
- <b>U</b>se <b>O</b>n-<b>Dem</b>and <b>f</b>or <b>bur</b>sts <b>a</b>nd <b>Sp</b>ot <b>f</b>or <b>interru</b>ptible <b>par</b>ts.
- <b>B</b>uy <b>commit</b>ments **centrally in the management account**: <b>disco</b>unts <b>a</b>re <b>sha</b>red <b>acr</b>oss <b>a</b>ll <b>acco</b>unts <b>i</b>n <b>t</b>he <b>organi</b>zation.

**Exam traps**
- "<b>Ste</b>ady <b>comp</b>ute <b>th</b>at <b>wi</b>ll <b>mo</b>ve <b>fr</b>om EC2 <b>t</b>o <b>Farg</b>ate <b>a</b>nd <b>Lam</b>bda" → **Compute Savings Plans**.
- "<b>Guara</b>nteed GPU <b>capa</b>city <b>f</b>or <b>a</b> 2-<b>we</b>ek <b>trai</b>ning <b>j</b>ob" → **Capacity Blocks for ML**.
- "<b>Ste</b>ady RDS <b>th</b>at <b>m</b>ay <b>cha</b>nge <b>eng</b>ine" → **Database Savings Plans** (RIs <b>a</b>re <b>ti</b>ed <b>t</b>o <b>eng</b>ine <b>a</b>nd <b>cla</b>ss).
- "<b>Ne</b>ed <b>capa</b>city <b>guara</b>nteed <b>i</b>n <b>a</b>n AZ <b>f</b>or DR" → **Capacity Reservation** (<b>Savi</b>ngs <b>Pla</b>ns <b>d</b>on't <b>rese</b>rve <b>capa</b>city).
- "<b>Bat</b>ch <b>j</b>ob <b>c</b>an <b>b</b>e <b>interr</b>upted <b>a</b>nd <b>resta</b>rted" → **Spot**.

### Cost-optimized architecture choices (skill 3.1.2) `[also: SAA, DVA]`

**AWS Graviton (ARM processors)**: <b>abo</b>ut **20–40% better price-performance** <b>th</b>an <b>compa</b>rable x86. <b>Avail</b>able <b>f</b>or EC2, RDS/<b>Aur</b>ora, ElastiCache, OpenSearch, **Lambda (arm64)** <b>a</b>nd <b>Farg</b>ate. <b>Interp</b>reted <b>langu</b>ages (<b>Pyt</b>hon, <b>No</b>de.<b>j</b>s, <b>Ja</b>va) <b>usua</b>lly <b>r</b>un <b>uncha</b>nged. <b>Comp</b>iled <b>co</b>de <b>a</b>nd <b>conta</b>iners <b>ne</b>ed ARM <b>bui</b>lds.

**Step Functions: Standard vs Express pricing**
- **Standard** <b>i</b>s <b>bil</b>led **per state transition** (<b>ea</b>ch <b>st</b>ep <b>cos</b>ts <b>a</b> <b>lit</b>tle). <b>Th</b>at's <b>fi</b>ne <b>f</b>or <b>lo</b>ng, <b>l</b>ow-<b>vol</b>ume, <b>audit</b>able <b>workf</b>lows, <b>b</b>ut **very expensive for millions of short executions**.
- **Express** <b>i</b>s <b>bil</b>led **per request + duration × memory**, <b>whi</b>ch <b>i</b>s <b>f</b>ar <b>chea</b>per <b>f</b>or <b>hi</b>gh-<b>vol</b>ume, <b>sho</b>rt <b>workf</b>lows.
- <b>Y</b>ou <b>c</b>an <b>ne</b>st **Express inside Standard**: <b>a</b> <b>Stan</b>dard <b>par</b>ent <b>orches</b>trates <b>whi</b>le <b>hi</b>gh-<b>frequ</b>ency <b>inn</b>er <b>loo</b>ps <b>r</b>un <b>a</b>s <b>Expr</b>ess.

**Lambda cost**: <b>y</b>ou <b>p</b>ay <b>f</b>or <b>requ</b>ests + **GB-seconds** (<b>mem</b>ory × <b>r</b>un <b>ti</b>me).
- **Right-size memory**: <b>mo</b>re <b>mem</b>ory <b>al</b>so <b>giv</b>es <b>mo</b>re CPU, <b>s</b>o <b>a</b> <b>func</b>tion <b>c</b>an <b>fin</b>ish <b>fas</b>ter <b>a</b>nd <b>co</b>st *<b>le</b>ss*. <b>Meas</b>ure <b>wi</b>th **Lambda Power Tuning**.
- <b>U</b>se **arm64**.
- **Never wait inside Lambda** (<b>slee</b>ping <b>o</b>r <b>poll</b>ing <b>bil</b>ls <b>t</b>he <b>who</b>le <b>ti</b>me). <b>U</b>se <b>St</b>ep <b>Funct</b>ions <b>wai</b>ts <b>o</b>r **durable functions**, <b>whi</b>ch <b>susp</b>end <b>with</b>out <b>comp</b>ute <b>char</b>ges.
- **Batch** <b>eve</b>nt <b>proce</b>ssing (<b>lar</b>ger <b>bat</b>ch <b>siz</b>es <b>mea</b>ns <b>few</b>er <b>invoca</b>tions).
- <b>U</b>se <b>provis</b>ioned <b>concur</b>rency <b>on</b>ly <b>whe</b>re <b>co</b>ld <b>sta</b>rts <b>actu</b>ally <b>mat</b>ter.
- <b>F</b>or **steady, very high** <b>throu</b>ghput, <b>comp</b>are <b>wi</b>th <b>Farg</b>ate/EC2 <b>o</b>n <b>Savi</b>ngs <b>Pla</b>ns. <b>Serve</b>rless <b>i</b>sn't <b>alw</b>ays <b>chea</b>per <b>a</b>t <b>cons</b>tant <b>fu</b>ll <b>lo</b>ad.

**Serverless vs containers vs EC2**: <b>serve</b>rless <b>wi</b>ns <b>f</b>or <b>spi</b>ky <b>o</b>r <b>l</b>ow-<b>utiliz</b>ation <b>workl</b>oads (<b>n</b>o <b>id</b>le <b>co</b>st). <b>Conta</b>iners <b>o</b>r EC2 <b>wi</b>th <b>commit</b>ments <b>w</b>in <b>f</b>or <b>ste</b>ady <b>hi</b>gh <b>utiliz</b>ation.

**Managed services** <b>m</b>ay <b>co</b>st <b>mo</b>re <b>p</b>er <b>un</b>it <b>b</b>ut <b>c</b>ut **total cost of ownership (TCO)**: <b>n</b>o <b>patc</b>hing, <b>scal</b>ing <b>o</b>r <b>o</b>n-<b>ca</b>ll <b>f</b>or <b>t</b>he <b>plat</b>form. <b>Ex</b>am <b>answ</b>ers <b>usua</b>lly <b>fav</b>or <b>th</b>em.

**Exam traps**
- "<b>Mill</b>ions <b>o</b>f <b>sho</b>rt <b>work</b>flow <b>execu</b>tions <b>p</b>er <b>d</b>ay <b>a</b>re <b>expen</b>sive <b>i</b>n <b>Stan</b>dard" → **Express workflows**.
- "<b>Red</b>uce <b>comp</b>ute <b>co</b>st <b>wi</b>th <b>n</b>o <b>applic</b>ation <b>chan</b>ges, <b>suppo</b>rted <b>runt</b>imes" → **Graviton / arm64**.

### Right-sizing and scaling (skill 3.1.3) `[also: SOA]`

**Right-sizing** = <b>matc</b>hing <b>reso</b>urce <b>si</b>ze <b>t</b>o <b>act</b>ual <b>ne</b>ed. <b>A</b>n <b>inst</b>ance <b>avera</b>ging 5% CPU <b>i</b>s <b>mos</b>tly <b>pa</b>id-<b>f</b>or <b>id</b>le.

- **AWS Compute Optimizer** <b>anal</b>yzes <b>utiliz</b>ation (<b>usi</b>ng ML) <b>a</b>nd <b>recom</b>mends <b>bet</b>ter <b>siz</b>es <b>o</b>r <b>typ</b>es <b>f</b>or EC2, <b>Au</b>to <b>Scal</b>ing <b>gro</b>ups, EBS <b>volu</b>mes, <b>Lam</b>bda <b>mem</b>ory, ECS <b>o</b>n <b>Farg</b>ate, RDS/<b>Aur</b>ora <b>a</b>nd <b>comme</b>rcial <b>lice</b>nses. <b>I</b>t <b>al</b>so <b>fla</b>gs **idle resources** <b>a</b>nd <b>wor</b>ks <b>o</b>rg-<b>wi</b>de. <b>Tu</b>rn <b>o</b>n **enhanced infrastructure metrics** <b>f</b>or <b>a</b> <b>lon</b>ger <b>look</b>back, <b>a</b>nd <b>inst</b>all <b>t</b>he **CloudWatch agent** <b>t</b>o <b>capt</b>ure **memory**, <b>whi</b>ch EC2 <b>doe</b>sn't <b>rep</b>ort <b>b</b>y <b>defa</b>ult.
- <b>Co</b>st <b>Expl</b>orer <b>al</b>so <b>h</b>as <b>rig</b>ht-<b>siz</b>ing <b>recommen</b>dations.

**Scaling** = <b>chan</b>ging <b>capa</b>city <b>wi</b>th <b>dem</b>and.
- **Target tracking** ("<b>ke</b>ep CPU <b>a</b>t 50%"), **step scaling** (<b>a</b>dd <b>N</b> <b>insta</b>nces <b>a</b>t <b>thres</b>holds), **scheduled scaling** (<b>kno</b>wn <b>patt</b>erns, <b>f</b>or <b>exam</b>ple <b>sca</b>le <b>d</b>ev <b>t</b>o <b>ze</b>ro <b>nig</b>hts <b>a</b>nd <b>week</b>ends), **predictive scaling** (ML <b>forec</b>asts <b>dai</b>ly <b>cyc</b>les <b>a</b>nd <b>sca</b>les *<b>ahe</b>ad*), **warm pools** (<b>p</b>re-<b>initia</b>lized <b>stop</b>ped <b>insta</b>nces <b>th</b>at <b>sta</b>rt <b>fa</b>st).
- <b>Conta</b>iners: ECS/EKS <b>au</b>to <b>scal</b>ing, **Karpenter consolidation** (<b>pac</b>ks <b>po</b>ds <b>on</b>to <b>few</b>er <b>nod</b>es), **Fargate Spot** (<b>u</b>p <b>t</b>o ~70% <b>o</b>ff <b>f</b>or <b>interru</b>ptible <b>tas</b>ks).
- **Instance Scheduler** <b>sto</b>ps EC2/RDS <b>outs</b>ide <b>busi</b>ness <b>hou</b>rs.

**Exam traps**
- "<b>D</b>ev <b>enviro</b>nments <b>id</b>le <b>outs</b>ide <b>busi</b>ness <b>hou</b>rs" → **scheduled scaling / Instance Scheduler** <b>t</b>o <b>st</b>op <b>th</b>em.
- "<b>Interru</b>ptible <b>conta</b>iner <b>bat</b>ch <b>jo</b>bs" → **Fargate Spot**.
- "<b>Ov</b>er-<b>provis</b>ioned <b>insta</b>nces, <b>ne</b>ed <b>recommen</b>dations <b>o</b>rg-<b>wi</b>de" → **Compute Optimizer**.

### AI/ML cost optimization (skill 3.1.4) `[also: AIP, MLA]`

**Bedrock**: <b>y</b>ou <b>p</b>ay <b>p</b>er <b>inp</b>ut <b>a</b>nd <b>out</b>put <b>tok</b>en <b>o</b>n-<b>dem</b>and, <b>s</b>o <b>co</b>st = <b>num</b>ber <b>o</b>f <b>cal</b>ls × <b>tok</b>ens <b>p</b>er <b>ca</b>ll × <b>pri</b>ce <b>o</b>f <b>t</b>he <b>mod</b>el.
- **Use smaller, cheaper models** <b>whe</b>re <b>th</b>ey're <b>go</b>od <b>eno</b>ugh. **Intelligent Prompt Routing** <b>pic</b>ks <b>p</b>er <b>requ</b>est. **Model distillation** <b>tra</b>ins <b>a</b> <b>sma</b>ll <b>mod</b>el <b>t</b>o <b>imit</b>ate <b>a</b> <b>lar</b>ge <b>o</b>ne <b>f</b>or <b>yo</b>ur <b>ta</b>sk.
- **Batch inference**: <b>abo</b>ut **50% cheaper** <b>f</b>or <b>n</b>on-<b>urg</b>ent <b>jo</b>bs.
- **Provisioned Throughput**: <b>f</b>or <b>ste</b>ady <b>hi</b>gh <b>vol</b>ume (<b>o</b>r <b>requ</b>ired <b>f</b>or <b>cus</b>tom <b>mod</b>els).
- **Latency-optimized** <b>v</b>s <b>stan</b>dard <b>infer</b>ence, <b>a</b>nd **service tiers** (<b>prio</b>rity <b>v</b>s <b>pri</b>ce) <b>whe</b>re <b>offe</b>red.
- **Prompt caching**: <b>a</b> <b>lo</b>ng <b>sta</b>tic <b>pre</b>fix (<b>sys</b>tem <b>pro</b>mpt, <b>docu</b>ment) <b>i</b>s <b>cac</b>hed, <b>cutt</b>ing <b>co</b>st <b>a</b>nd <b>late</b>ncy <b>o</b>n <b>repe</b>ated <b>cal</b>ls.
- **Shorter prompts and outputs**: <b>s</b>et `maxTokens`, <b>a</b>nd <b>u</b>se **reranking** <b>t</b>o <b>se</b>nd <b>few</b>er <b>b</b>ut <b>bet</b>ter <b>chu</b>nks <b>i</b>n RAG.
- **Semantic caching**: <b>sto</b>re <b>prev</b>ious <b>ques</b>tion → <b>ans</b>wer <b>pai</b>rs <b>i</b>n <b>a</b> <b>vec</b>tor <b>cac</b>he (ElastiCache, MemoryDB <b>o</b>r OpenSearch). <b>Wh</b>en <b>a</b> <b>n</b>ew <b>ques</b>tion <b>i</b>s <b>simi</b>lar <b>eno</b>ugh, <b>ret</b>urn <b>t</b>he <b>cac</b>hed <b>ans</b>wer <b>wi</b>th **no model call**.
- **Application inference profiles** <b>t</b>o <b>s</b>ee <b>whi</b>ch <b>te</b>am <b>spe</b>nds <b>wh</b>at.

**SageMaker AI**
- **SageMaker Savings Plans**.
- **Managed Spot Training**: <b>tra</b>in <b>o</b>n <b>Sp</b>ot <b>wi</b>th **checkpoints** <b>sav</b>ed <b>t</b>o S3, <b>s</b>o <b>interr</b>upted <b>jo</b>bs <b>res</b>ume (<b>u</b>p <b>t</b>o ~90% <b>o</b>ff).
- <b>Co</b>st-<b>effic</b>ient <b>chi</b>ps: **Inferentia** (<b>infer</b>ence), **Trainium** (<b>trai</b>ning), <b>Grav</b>iton (CPU <b>infer</b>ence).
- **Serverless or asynchronous inference** <b>th</b>at **scales to zero**. **Multi-model endpoints / inference components** <b>t</b>o <b>sha</b>re <b>insta</b>nces <b>acr</b>oss <b>mod</b>els. **Batch transform** <b>f</b>or <b>offl</b>ine <b>scor</b>ing <b>inst</b>ead <b>o</b>f <b>alw</b>ays-<b>o</b>n <b>endpo</b>ints.
- **Quantization/compilation** <b>mak</b>es <b>mod</b>els <b>smal</b>ler <b>a</b>nd <b>fas</b>ter. **Stop idle notebooks and Studio apps.** **Training Plans** <b>rese</b>rve <b>capa</b>city <b>f</b>or <b>b</b>ig <b>jo</b>bs.

**Batching in general**: <b>bat</b>ch <b>infer</b>ence <b>jo</b>bs, <b>mic</b>ro-<b>batc</b>hing <b>requ</b>ests, <b>Lam</b>bda <b>eve</b>nt <b>batc</b>hing, <b>embed</b>ding <b>docum</b>ents <b>i</b>n <b>batc</b>hes <b>rat</b>her <b>th</b>an <b>o</b>ne <b>a</b>t <b>a</b> <b>ti</b>me.

**Exam traps**
- "<b>Nigh</b>tly <b>summari</b>zation <b>o</b>f 2 <b>mill</b>ion <b>docum</b>ents, <b>chea</b>pest" → **Bedrock batch inference**.
- "<b>Ma</b>ny <b>l</b>ow-<b>traf</b>fic <b>cus</b>tom <b>mod</b>els" → **multi-model endpoint / inference components with scale to zero**.
- "<b>Use</b>rs <b>repea</b>tedly <b>a</b>sk <b>simi</b>lar <b>quest</b>ions" → **semantic caching**.
- "<b>Sa</b>me <b>lo</b>ng <b>sys</b>tem <b>pro</b>mpt <b>o</b>n <b>eve</b>ry <b>ca</b>ll" → **prompt caching**.

---

## Task 3.2: Data transfer and network costs

### How AWS charges for data transfer (read this first)

- **Into AWS from the internet**: <b>fr</b>ee.
- **Out of AWS to the internet**: <b>char</b>ged <b>p</b>er GB (<b>t</b>he <b>bigg</b>est <b>li</b>ne <b>f</b>or <b>ma</b>ny <b>compa</b>nies). **CloudFront egress is cheaper** <b>th</b>an <b>egr</b>ess <b>stra</b>ight <b>fr</b>om EC2 <b>o</b>r S3, <b>a</b>nd **S3 → CloudFront is free**.
- **Between AZs in the same Region**: <b>char</b>ged **in each direction** (<b>abo</b>ut $0.01/GB <b>ea</b>ch <b>w</b>ay). <b>Cha</b>tty <b>serv</b>ices <b>spr</b>ead <b>acr</b>oss AZs <b>a</b>dd <b>u</b>p <b>quic</b>kly.
- **Within the same AZ** <b>usi</b>ng <b>priv</b>ate IPs: <b>fr</b>ee.
- **Between Regions**: <b>char</b>ged <b>p</b>er GB.
- **NAT gateway**: <b>hou</b>rly <b>cha</b>rge **plus a per-GB processing charge** <b>o</b>n <b>every</b>thing <b>pass</b>ing <b>thro</b>ugh <b>i</b>t, *<b>o</b>n <b>t</b>op <b>o</b>f* <b>nor</b>mal <b>tran</b>sfer.
- **Transit Gateway**: <b>p</b>er <b>attac</b>hment-<b>ho</b>ur **plus per-GB processing**.
- **Direct Connect**: <b>low</b>er <b>p</b>er-GB <b>da</b>ta-<b>o</b>ut <b>ra</b>te <b>th</b>an <b>t</b>he <b>inte</b>rnet.

### Content delivery and caching (skill 3.2.1) `[also: SAA]`

**Amazon CloudFront** <b>cac</b>hes <b>cont</b>ent <b>a</b>t 600+ <b>ed</b>ge <b>locat</b>ions. <b>Few</b>er <b>requ</b>ests <b>rea</b>ch <b>yo</b>ur <b>ori</b>gin <b>a</b>nd <b>egr</b>ess <b>i</b>s <b>chea</b>per.

<b>H</b>ow <b>t</b>o <b>incr</b>ease <b>t</b>he **cache hit ratio** (<b>t</b>he <b>sha</b>re <b>o</b>f <b>requ</b>ests <b>ser</b>ved <b>fr</b>om <b>cac</b>he):
- **Cache policies** <b>th</b>at <b>ke</b>ep <b>t</b>he **cache key minimal**: <b>incl</b>ude <b>on</b>ly <b>t</b>he <b>head</b>ers, <b>cook</b>ies <b>a</b>nd <b>que</b>ry <b>stri</b>ngs <b>th</b>at <b>actu</b>ally <b>cha</b>nge <b>t</b>he <b>resp</b>onse. <b>Eve</b>ry <b>ext</b>ra <b>k</b>ey <b>val</b>ue <b>crea</b>tes <b>a</b> <b>sepa</b>rate <b>cac</b>he <b>ent</b>ry.
- **Long TTLs + versioned file names** (`app.v42.js`): <b>cac</b>he <b>f</b>or <b>a</b> <b>ye</b>ar, <b>cha</b>nge <b>t</b>he <b>na</b>me <b>t</b>o <b>upd</b>ate.
- **Compression** (<b>gz</b>ip/<b>Bro</b>tli) <b>t</b>o <b>se</b>nd <b>few</b>er <b>byt</b>es.

**Origin Shield**: <b>a</b>n **extra central caching layer** <b>i</b>n <b>o</b>ne <b>Reg</b>ion <b>betw</b>een <b>t</b>he <b>ed</b>ge <b>locat</b>ions <b>a</b>nd <b>yo</b>ur <b>ori</b>gin. <b>With</b>out <b>i</b>t, <b>ea</b>ch <b>regi</b>onal <b>ed</b>ge <b>cac</b>he <b>th</b>at <b>mis</b>ses <b>fetc</b>hes <b>fr</b>om <b>t</b>he <b>ori</b>gin <b>separ</b>ately. <b>Wi</b>th <b>i</b>t, <b>a</b>ll <b>mis</b>ses <b>fun</b>nel <b>thro</b>ugh <b>Ori</b>gin <b>Shi</b>eld, <b>whi</b>ch <b>fetc</b>hes **once**. <b>T</b>he <b>res</b>ult <b>i</b>s <b>few</b>er <b>ori</b>gin <b>requ</b>ests <b>a</b>nd <b>low</b>er <b>ori</b>gin <b>lo</b>ad <b>a</b>nd <b>co</b>st. <b>I</b>t's <b>espec</b>ially <b>use</b>ful <b>f</b>or <b>mul</b>ti-<b>Reg</b>ion <b>orig</b>ins, <b>li</b>ve <b>vid</b>eo, <b>o</b>r <b>orig</b>ins <b>th</b>at <b>a</b>re <b>expen</b>sive <b>p</b>er <b>requ</b>est.

<b>Oth</b>er <b>lev</b>ers:
- **Price classes**: <b>excl</b>ude <b>t</b>he <b>mo</b>st <b>expen</b>sive <b>ed</b>ge <b>regi</b>ons <b>i</b>f <b>tho</b>se <b>use</b>rs <b>c</b>an <b>tole</b>rate <b>a</b> <b>b</b>it <b>mo</b>re <b>late</b>ncy.
- **CloudFront Security Savings Bundle**: <b>a</b> <b>commi</b>tment <b>disc</b>ount.
- **Origin groups** <b>f</b>or <b>fail</b>over.
- **CloudFront Functions** (<b>che</b>ap) <b>v</b>s **Lambda@Edge** (<b>pric</b>ier).
- **VPC origins**: <b>ser</b>ve <b>fr</b>om <b>a</b> <b>priv</b>ate ALB, <b>wi</b>th <b>n</b>o <b>pub</b>lic <b>lo</b>ad <b>bala</b>ncer <b>o</b>r <b>pub</b>lic IPv4 <b>cos</b>ts.

**Origin selection**: S3 <b>f</b>or <b>sta</b>tic <b>fil</b>es, ALB/API <b>Gate</b>way <b>f</b>or <b>dyna</b>mic <b>cont</b>ent, MediaPackage <b>f</b>or <b>vid</b>eo. <b>U</b>se <b>mult</b>iple <b>orig</b>ins <b>wi</b>th **cache behaviors** <b>b</b>y <b>pa</b>th (`/static/*` → S3, `/api/*` → ALB).

**Exam traps**
- "<b>Red</b>uce <b>ori</b>gin <b>lo</b>ad <b>fr</b>om <b>ma</b>ny <b>ed</b>ge <b>locat</b>ions" → **Origin Shield**.
- "<b>C</b>ut <b>egr</b>ess <b>co</b>st <b>o</b>f <b>serv</b>ing S3 <b>ass</b>ets <b>glob</b>ally" → **CloudFront in front of S3**.
- "<b>L</b>ow <b>cac</b>he <b>h</b>it <b>rat</b>io" → **simplify the cache key** <b>i</b>n <b>t</b>he <b>cac</b>he <b>pol</b>icy.

### Private connectivity and AZ/Region traffic patterns (skill 3.2.2) `[also: SAA, ANS]`

**VPC endpoints** <b>l</b>et <b>resou</b>rces <b>i</b>n <b>priv</b>ate <b>subn</b>ets <b>rea</b>ch AWS <b>serv</b>ices **without a NAT gateway**:
- **Gateway endpoints**: **S3 and DynamoDB only**. **Free.** <b>Th</b>ey're <b>a</b> <b>rou</b>te <b>tab</b>le <b>ent</b>ry. <b>A</b>ny <b>priv</b>ate <b>sub</b>net <b>downlo</b>ading <b>fr</b>om S3 <b>thro</b>ugh NAT <b>i</b>s <b>wast</b>ing <b>mon</b>ey. <b>Th</b>is <b>i</b>s <b>a</b> <b>clas</b>sic <b>ex</b>am <b>f</b>ix.
- **Interface endpoints** (PrivateLink) <b>f</b>or <b>mo</b>st <b>oth</b>er <b>serv</b>ices: <b>bil</b>led **per AZ-hour + per GB**, <b>b</b>ut <b>t</b>he <b>p</b>er-GB <b>ra</b>te <b>i</b>s **lower than NAT processing**, <b>s</b>o <b>th</b>ey <b>p</b>ay <b>o</b>ff <b>f</b>or <b>hea</b>vy AWS API <b>traf</b>fic. <b>T</b>o <b>avo</b>id <b>pay</b>ing <b>f</b>or <b>t</b>he <b>sa</b>me <b>endpo</b>ints <b>i</b>n 100 VPCs, **centralize them in a hub VPC** <b>a</b>nd <b>u</b>se <b>Rou</b>te 53 <b>priv</b>ate <b>hos</b>ted <b>zon</b>es <b>s</b>o <b>a</b>ll VPCs <b>u</b>se <b>th</b>em. <b>Th</b>at <b>ad</b>ds <b>Tran</b>sit <b>Gate</b>way <b>proce</b>ssing, <b>s</b>o <b>comp</b>are.

**NAT gateways**
- <b>P</b>ut **one per AZ** <b>a</b>nd <b>rou</b>te <b>ea</b>ch AZ's <b>subn</b>ets <b>t</b>o <b>i</b>ts <b>o</b>wn NAT. <b>A</b> NAT <b>i</b>n <b>anot</b>her AZ <b>ad</b>ds **cross-AZ charges** <b>a</b>nd <b>crea</b>tes <b>a</b> <b>sin</b>gle <b>poi</b>nt <b>o</b>f <b>fail</b>ure.
- <b>A</b> **centralized egress VPC** (<b>a</b>ll VPCs → TGW → <b>sha</b>red NAT) <b>redu</b>ces <b>t</b>he NAT <b>cou</b>nt <b>b</b>ut <b>ad</b>ds TGW <b>p</b>er-GB <b>fe</b>es. <b>Wor</b>th <b>i</b>t <b>wh</b>en <b>y</b>ou <b>ha</b>ve <b>ma</b>ny <b>l</b>ow-<b>traf</b>fic VPCs.
- **IPv6 + egress-only Internet Gateway**: <b>n</b>o NAT <b>char</b>ges <b>a</b>t <b>a</b>ll <b>f</b>or IPv6 <b>traf</b>fic.

**AZ-aware design** (<b>ke</b>ep <b>cha</b>tty <b>traf</b>fic <b>ins</b>ide <b>o</b>ne AZ):
- **Cross-zone load balancing**: <b>o</b>n ALB <b>i</b>t's <b>o</b>n <b>b</b>y <b>defa</b>ult (<b>n</b>o <b>ext</b>ra <b>cha</b>rge <b>f</b>or <b>t</b>he ALB <b>its</b>elf). <b>O</b>n **NLB it's off by default** <b>beca</b>use <b>cro</b>ss-<b>zo</b>ne <b>traf</b>fic <b>i</b>s <b>char</b>ged.
- **Kafka/MSK**: <b>clie</b>nts <b>norm</b>ally <b>re</b>ad <b>fr</b>om <b>t</b>he <b>parti</b>tion <b>lea</b>der, <b>whi</b>ch <b>i</b>s <b>oft</b>en <b>i</b>n <b>anot</b>her AZ. **Rack awareness / follower fetching** <b>le</b>ts <b>consu</b>mers <b>re</b>ad <b>fr</b>om <b>a</b> <b>repl</b>ica **in their own AZ**.
- ElastiCache: <b>re</b>ad <b>fr</b>om <b>t</b>he <b>sa</b>me-AZ <b>repl</b>ica. EKS: **topology-aware routing** <b>pref</b>ers <b>sa</b>me-AZ <b>po</b>ds.
- <b>U</b>se <b>priv</b>ate IPs, <b>n</b>ot <b>pub</b>lic <b>o</b>r <b>Elas</b>tic IPs, <b>betw</b>een <b>insta</b>nces (<b>pub</b>lic IP <b>traf</b>fic <b>i</b>s <b>bil</b>led <b>ev</b>en <b>ins</b>ide AWS).

**Regional patterns**: <b>proc</b>ess <b>da</b>ta **where it lives**, <b>d</b>on't <b>repli</b>cate <b>acr</b>oss <b>Regi</b>ons <b>with</b>out <b>a</b> <b>rea</b>son, <b>a</b>nd <b>u</b>se **Direct Connect** <b>f</b>or <b>lar</b>ge <b>ste</b>ady <b>o</b>n-<b>pr</b>em <b>trans</b>fers.

**Exam traps**
- "<b>Hi</b>gh NAT <b>gate</b>way <b>cos</b>ts <b>fr</b>om S3 <b>downl</b>oads" → **S3 gateway endpoint**.
- "<b>Hi</b>gh <b>cro</b>ss-AZ <b>char</b>ges <b>betw</b>een <b>Kaf</b>ka <b>clie</b>nts <b>a</b>nd <b>brok</b>ers" → **MSK follower fetching (rack-aware consumers)**.
- "<b>O</b>ne NAT <b>gate</b>way <b>f</b>or <b>a</b>ll AZs" → <b>wro</b>ng: <b>cro</b>ss-AZ <b>co</b>st <b>a</b>nd <b>a</b> <b>sin</b>gle <b>poi</b>nt <b>o</b>f <b>fail</b>ure.

### Cost-aware multi-Region replication (skill 3.2.3) `[also: SAA]`

<b>Replic</b>ation <b>mea</b>ns <b>pay</b>ing <b>f</b>or **storage twice + transfer + extra writes**. <b>Ke</b>ep <b>i</b>t <b>t</b>o <b>wh</b>at <b>t</b>he <b>requir</b>ements <b>dem</b>and.

**S3 Cross-Region Replication (CRR)**
- **Filter** <b>wh</b>at's <b>repli</b>cated <b>b</b>y <b>pre</b>fix <b>o</b>r <b>t</b>ag (<b>on</b>ly <b>t</b>he <b>da</b>ta <b>th</b>at <b>nee</b>ds DR).
- <b>Sto</b>re <b>repl</b>icas <b>i</b>n <b>a</b> **cheaper storage class** (<b>Stan</b>dard-IA <b>o</b>r <b>Glac</b>ier) <b>wh</b>en <b>t</b>he <b>co</b>py <b>i</b>s <b>on</b>ly <b>f</b>or DR.
- **Replication Time Control (RTC)** <b>guara</b>ntees 99.99% <b>o</b>f <b>obje</b>cts <b>repli</b>cate <b>wit</b>hin 15 <b>minu</b>tes, **at extra cost**. <b>U</b>se <b>i</b>t <b>on</b>ly <b>i</b>f <b>a</b>n SLA <b>requ</b>ires <b>i</b>t.
- <b>D</b>on't <b>repli</b>cate <b>del</b>ete <b>mark</b>ers <b>unl</b>ess <b>nee</b>ded. <b>U</b>se **S3 Batch Replication** <b>on</b>ce <b>f</b>or <b>exis</b>ting <b>obje</b>cts.

**DynamoDB global tables**
- <b>Eve</b>ry <b>wri</b>te <b>i</b>s <b>repli</b>cated, <b>a</b>nd <b>y</b>ou <b>p</b>ay **replicated write capacity in every Region**. <b>U</b>se <b>glo</b>bal <b>tab</b>les <b>on</b>ly <b>f</b>or <b>tab</b>les <b>th</b>at <b>tru</b>ly <b>ne</b>ed <b>mul</b>ti-<b>Reg</b>ion <b>act</b>ive-<b>act</b>ive.
- **TTL deletes** <b>a</b>re <b>fr</b>ee <b>a</b>nd <b>repli</b>cate.
- <b>Chea</b>per DR <b>altern</b>ative <b>i</b>f RPO <b>c</b>an <b>b</b>e <b>hou</b>rs: **backups/exports copied to the other Region**.

**Aurora Global Database**: <b>pa</b>ys <b>f</b>or <b>repli</b>cated <b>I</b>/<b>O</b> <b>a</b>nd <b>stor</b>age <b>i</b>n <b>ea</b>ch <b>secon</b>dary <b>Reg</b>ion. <b>A</b> <b>chea</b>per <b>altern</b>ative <b>f</b>or <b>bac</b>kup-<b>a</b>nd-<b>rest</b>ore DR <b>i</b>s **cross-Region snapshot copies**.

**Exam trap:** "DR <b>co</b>py <b>o</b>f S3 <b>da</b>ta <b>a</b>t <b>mini</b>mal <b>co</b>st, RPO <b>o</b>f <b>hou</b>rs" → **CRR to an IA/Glacier class** (<b>n</b>o RTC) <b>o</b>r **AWS Backup cross-Region copies**.

### Cost-effective network architectures (skill 3.2.4) `[also: ANS]`

| <b>Compo</b>nent | <b>H</b>ow <b>y</b>ou <b>p</b>ay | <b>Co</b>st <b>ti</b>ps |
|---|---|---|
| **Transit Gateway** | <b>P</b>er <b>attac</b>hment-<b>ho</b>ur + **per-GB processing** | <b>U</b>se **VPC peering** <b>f</b>or <b>hi</b>gh-<b>vol</b>ume VPC <b>pai</b>rs (<b>n</b>o <b>proce</b>ssing <b>f</b>ee). <b>Avo</b>id <b>send</b>ing <b>traf</b>fic <b>thro</b>ugh TGW <b>twi</b>ce (<b>hairpi</b>nning). <b>Red</b>uce <b>attach</b>ments <b>wi</b>th VPC <b>shar</b>ing |
| **VPC peering** | <b>N</b>o <b>hou</b>rly <b>f</b>ee; <b>nor</b>mal <b>da</b>ta <b>tran</b>sfer <b>on</b>ly (<b>sa</b>me-AZ <b>fr</b>ee) | <b>Be</b>st <b>f</b>or <b>a</b> <b>f</b>ew <b>hea</b>vy <b>flo</b>ws |
| **PrivateLink** | <b>Inter</b>face <b>endp</b>oint <b>p</b>er AZ-<b>ho</b>ur + <b>p</b>er GB | <b>Sha</b>re <b>endpo</b>ints <b>centr</b>ally. <b>U</b>se <b>fr</b>ee <b>gate</b>way <b>endpo</b>ints <b>f</b>or S3/DynamoDB |
| **NAT gateway** | <b>P</b>er <b>ho</b>ur + <b>p</b>er GB <b>proce</b>ssed | <b>Endpo</b>ints, IPv6, <b>o</b>ne <b>p</b>er AZ |
| **Cloud WAN** | <b>Co</b>re <b>netw</b>ork <b>ed</b>ge <b>hou</b>rs + <b>attach</b>ments + <b>da</b>ta | <b>Pa</b>ys <b>f</b>or <b>glo</b>bal <b>pol</b>icy <b>simpl</b>icity |
| **Direct Connect** | <b>Po</b>rt <b>hou</b>rs + **lower data-out rate** | <b>Lar</b>ge <b>ste</b>ady <b>volu</b>mes |
| **Site-to-Site VPN** | <b>P</b>er <b>conne</b>ction-<b>ho</b>ur + <b>da</b>ta <b>o</b>ut | <b>L</b>ow <b>vol</b>ume <b>o</b>r <b>bac</b>kup |
| **Global Accelerator** | <b>Hou</b>rly + <b>da</b>ta <b>tran</b>sfer <b>prem</b>ium | <b>On</b>ly <b>wh</b>en <b>sta</b>tic IPs <b>o</b>r <b>fa</b>st <b>fail</b>over <b>a</b>re <b>requ</b>ired |

**Exam traps**
- "<b>T</b>wo VPCs <b>exch</b>ange 100 TB/<b>mon</b>th <b>thro</b>ugh TGW; <b>red</b>uce <b>co</b>st" → **VPC peering** <b>f</b>or <b>th</b>at <b>pa</b>ir.
- "<b>Hund</b>reds <b>o</b>f VPCs <b>ne</b>ed <b>priv</b>ate S3 <b>acc</b>ess" → **gateway endpoint in each VPC (free)**.

### AI/ML data transfer costs (skill 3.2.5)

- **Bedrock cross-Region inference profiles** <b>spr</b>ead <b>requ</b>ests <b>acr</b>oss <b>Regi</b>ons <b>i</b>n <b>t</b>he <b>sa</b>me <b>geogr</b>aphy <b>f</b>or <b>mo</b>re <b>throu</b>ghput, **with no extra charge for the routing** (<b>bil</b>led <b>a</b>t <b>t</b>he <b>sou</b>rce <b>Reg</b>ion's <b>pri</b>ce). <b>Th</b>at <b>mea</b>ns <b>y</b>ou <b>d</b>on't <b>ne</b>ed <b>t</b>o <b>b</b>uy <b>ext</b>ra <b>Provis</b>ioned <b>Throu</b>ghput <b>ju</b>st <b>f</b>or <b>pea</b>ks.
- **Keep data and models together**: <b>trai</b>ning <b>da</b>ta <b>i</b>n <b>t</b>he <b>trai</b>ning <b>Reg</b>ion, <b>vec</b>tor <b>sto</b>res <b>ne</b>ar <b>t</b>he <b>a</b>pp.
- <b>Ca</b>ll <b>Bedr</b>ock <b>thro</b>ugh <b>a</b> **PrivateLink interface endpoint** <b>fr</b>om <b>priv</b>ate <b>subn</b>ets <b>inst</b>ead <b>o</b>f NAT.
- <b>Comp</b>ress <b>payl</b>oads, **cache embeddings and results**, <b>a</b>nd <b>bat</b>ch <b>trans</b>fers.
- <b>Avo</b>id <b>repea</b>tedly <b>downlo</b>ading <b>b</b>ig <b>mod</b>els: SageMaker **Fast Model Loader** / <b>conta</b>iner <b>cach</b>ing, ECR **pull-through cache** <b>a</b>nd <b>sa</b>me-<b>Reg</b>ion <b>replic</b>ation.

**Exam traps**
- "<b>Bedr</b>ock <b>throt</b>tling <b>a</b>t <b>pe</b>ak; <b>avo</b>id <b>buy</b>ing <b>mo</b>re <b>provis</b>ioned <b>capa</b>city" → **cross-Region inference profile**.
- "NAT <b>cos</b>ts <b>fr</b>om <b>Bedr</b>ock <b>cal</b>ls <b>i</b>n <b>priv</b>ate <b>subn</b>ets" → **Bedrock interface endpoint**.

---

## Task 3.3: Cost allocation and visibility

### Tagging for cost allocation (skill 3.3.1) `[also: SCS]`

<b>A</b> **tag** <b>i</b>s <b>a</b> <b>k</b>ey-<b>val</b>ue <b>lab</b>el <b>o</b>n <b>a</b> <b>reso</b>urce (`CostCenter = 1234`). <b>Ta</b>gs <b>l</b>et <b>y</b>ou <b>spl</b>it <b>t</b>he <b>bi</b>ll <b>b</b>y <b>te</b>am, <b>proj</b>ect <b>o</b>r <b>enviro</b>nment.

- <b>Agr</b>ee <b>o</b>n <b>stan</b>dard <b>ke</b>ys: `CostCenter`, `BusinessUnit`, `Project`, `Environment`, `Application`, `Owner`, `Tenant`.
- **Activate** <b>ta</b>gs <b>a</b>s **cost allocation tags** <b>i</b>n <b>t</b>he <b>Bill</b>ing <b>cons</b>ole, <b>other</b>wise <b>th</b>ey <b>d</b>on't <b>app</b>ear <b>i</b>n <b>co</b>st <b>repo</b>rts. <b>Activ</b>ation **isn't retroactive**: <b>on</b>ly <b>cos</b>ts <b>fr</b>om <b>activ</b>ation <b>onwa</b>rds <b>a</b>re <b>tag</b>ged.
- <b>T</b>ag **at creation** <b>thro</b>ugh IaC <b>defa</b>ult <b>ta</b>gs (<b>f</b>or <b>exam</b>ple <b>Terra</b>form `default_tags`, CDK `Tags.of(app)`).
- **Accounts are the strongest allocation dimension**: <b>o</b>ne <b>work</b>load <b>p</b>er <b>acco</b>unt <b>mea</b>ns <b>i</b>ts <b>who</b>le <b>bi</b>ll <b>belo</b>ngs <b>t</b>o <b>i</b>t, <b>ev</b>en <b>f</b>or <b>resou</b>rces <b>th</b>at <b>c</b>an't <b>b</b>e <b>tag</b>ged.

### Cost reporting and analytics (skill 3.3.2) `[also: SAA]`

- **AWS Cost Explorer**: <b>intera</b>ctive <b>cha</b>rts <b>o</b>f <b>co</b>st <b>ov</b>er <b>ti</b>me, <b>wi</b>th **forecasts**, <b>filte</b>ring <b>a</b>nd <b>grou</b>ping <b>b</b>y <b>acco</b>unt, <b>serv</b>ice, <b>t</b>ag <b>o</b>r <b>usa</b>ge <b>ty</b>pe, <b>pl</b>us **Savings Plans/RI recommendations**, **utilization and coverage** <b>repo</b>rts, <b>a</b>nd <b>rig</b>ht-<b>siz</b>ing <b>recommen</b>dations. <b>U</b>se <b>i</b>t <b>f</b>or <b>qui</b>ck <b>vis</b>ual <b>anal</b>ysis.
- **Cost and Usage Report (CUR 2.0), delivered via Data Exports**: <b>t</b>he <b>mo</b>st <b>deta</b>iled <b>bill</b>ing <b>da</b>ta: **hourly line items** <b>wi</b>th **resource IDs**, <b>ta</b>gs <b>a</b>nd <b>amort</b>ized <b>cos</b>ts, <b>deliv</b>ered <b>t</b>o **S3**. <b>Que</b>ry <b>i</b>t <b>wi</b>th **Athena** <b>a</b>nd <b>visua</b>lize <b>i</b>t <b>i</b>n QuickSight (AWS's <b>rea</b>dy-<b>ma</b>de **Cloud Intelligence Dashboards**). <b>U</b>se <b>i</b>t <b>f</b>or <b>de</b>ep, <b>cus</b>tom <b>anal</b>ysis.
- **FOCUS** <b>exp</b>ort <b>for</b>mat: <b>a</b>n <b>op</b>en <b>stan</b>dard <b>f</b>or <b>bill</b>ing <b>da</b>ta, <b>use</b>ful <b>f</b>or <b>mul</b>ti-<b>clo</b>ud FinOps.
- **AWS Billing Conductor**: **pro forma** <b>bill</b>ing, <b>mean</b>ing <b>y</b>ou <b>sh</b>ow <b>inte</b>rnal <b>custo</b>mers <b>o</b>r <b>res</b>old <b>acco</b>unts <b>cus</b>tom <b>rat</b>es.
- **Cost Optimization Hub**: <b>o</b>ne <b>pla</b>ce <b>list</b>ing <b>a</b>ll <b>savi</b>ngs <b>recommen</b>dations (<b>rig</b>ht-<b>siz</b>ing, <b>commit</b>ments, <b>id</b>le <b>resou</b>rces) <b>wi</b>th <b>estim</b>ated <b>savi</b>ngs.

### Enforcing tags with policy (skill 3.3.3) `[also: SCS]`

<b>Ta</b>gs <b>on</b>ly <b>wo</b>rk <b>i</b>f <b>ever</b>yone <b>us</b>es <b>th</b>em. <b>Enforc</b>ement <b>opti</b>ons:
- **Tag policies** (AWS <b>Organiz</b>ations): <b>def</b>ine **allowed keys and values** <b>a</b>nd <b>capital</b>ization, <b>a</b>nd <b>enfo</b>rce <b>compl</b>iance <b>o</b>n <b>cho</b>sen <b>reso</b>urce <b>typ</b>es.
- **SCPs** <b>th</b>at **deny creating resources without a required tag**, <b>a</b>nd <b>de</b>ny <b>dele</b>ting <b>ta</b>gs:

```json
{
  "Effect": "Deny",
  "Action": ["ec2:RunInstances", "rds:CreateDBInstance"],
  "Resource": "*",
  "Condition": {"Null": {"aws:RequestTag/CostCenter": "true"}}
}
```
  (`Null: true` <b>mea</b>ns "<b>t</b>he <b>t</b>ag <b>i</b>s <b>miss</b>ing <b>fr</b>om <b>t</b>he <b>requ</b>est".)
- **AWS Config `required-tags`** <b>ru</b>le <b>t</b>o <b>det</b>ect <b>unta</b>gged <b>resou</b>rces, <b>wi</b>th <b>autom</b>atic <b>remedi</b>ation.
- **Service Catalog TagOptions**, CloudFormation <b>hoo</b>ks <b>a</b>nd <b>c</b>fn-<b>gua</b>rd <b>che</b>cks.

**Exam trap:** "<b>Resou</b>rces <b>mu</b>st <b>n</b>ot <b>b</b>e <b>crea</b>ted <b>with</b>out <b>a</b> CostCenter <b>t</b>ag" → **SCP with `aws:RequestTag` + `Null` condition** (<b>pl</b>us <b>a</b> <b>t</b>ag <b>pol</b>icy <b>f</b>or <b>allo</b>wed <b>val</b>ues).

### Chargeback and showback (skill 3.3.4)

- **Showback** = *<b>sh</b>ow* <b>ea</b>ch <b>te</b>am <b>i</b>ts <b>cos</b>ts. **Chargeback** = <b>actu</b>ally *<b>bi</b>ll* <b>ea</b>ch <b>te</b>am.
- **AWS Cost Categories**: <b>rul</b>es <b>th</b>at <b>m</b>ap <b>cos</b>ts (<b>b</b>y <b>acco</b>unt, <b>t</b>ag, <b>serv</b>ice, <b>cha</b>rge <b>ty</b>pe) <b>in</b>to <b>busi</b>ness <b>gro</b>ups ("<b>Te</b>am <b>Paym</b>ents", "<b>Prod</b>uct <b>X</b>"). **Split charge rules** <b>distr</b>ibute **shared costs** (<b>supp</b>ort <b>fe</b>es, <b>a</b> <b>sha</b>red <b>netwo</b>rking <b>acco</b>unt) <b>acr</b>oss <b>tea</b>ms, <b>proport</b>ionally <b>o</b>r <b>b</b>y <b>fix</b>ed <b>percen</b>tages.
- **Split cost allocation data**: <b>a</b> <b>sha</b>red **ECS or EKS cluster** <b>i</b>s <b>o</b>ne <b>bi</b>ll <b>f</b>or EC2 <b>insta</b>nces, <b>s</b>o <b>w</b>ho <b>us</b>ed <b>wh</b>at? <b>Th</b>is <b>feat</b>ure <b>alloc</b>ates <b>t</b>he <b>clus</b>ter <b>co</b>st <b>t</b>o <b>indiv</b>idual **tasks/pods** (<b>b</b>y <b>the</b>ir CPU <b>a</b>nd <b>mem</b>ory <b>reserv</b>ation <b>o</b>r <b>usa</b>ge) <b>i</b>n CUR, <b>enab</b>ling <b>p</b>er-<b>te</b>am <b>o</b>r <b>p</b>er-<b>names</b>pace <b>charg</b>eback.
- **Bedrock usage per team**: **application inference profiles**, <b>tag</b>ged <b>p</b>er <b>te</b>am <b>o</b>r <b>a</b>pp, <b>gi</b>ve <b>p</b>er-<b>prof</b>ile <b>cos</b>ts <b>a</b>nd CloudWatch <b>metr</b>ics (`InputTokenCount`, `OutputTokenCount`). <b>F</b>or <b>p</b>er-<b>us</b>er <b>o</b>r <b>p</b>er-<b>ten</b>ant <b>bill</b>ing, <b>aggre</b>gate **invocation logs** <b>wi</b>th <b>Ath</b>ena.
- **Billing Conductor** <b>f</b>or <b>cus</b>tom-<b>ra</b>te <b>show</b>back. <b>I</b>n SaaS, <b>p</b>er-<b>ten</b>ant <b>co</b>st <b>com</b>es <b>fr</b>om <b>ta</b>gs <b>a</b>nd <b>metr</b>ics.

**Exam traps**
- "<b>Cha</b>rge <b>ea</b>ch <b>te</b>am <b>f</b>or <b>i</b>ts <b>sha</b>re <b>o</b>f <b>a</b> <b>sha</b>red EKS <b>clus</b>ter" → **split cost allocation data**.
- "<b>Allo</b>cate <b>sha</b>red <b>netwo</b>rking <b>cos</b>ts <b>acr</b>oss <b>busi</b>ness <b>uni</b>ts" → **Cost Categories split charges**.
- "<b>Bi</b>ll <b>inte</b>rnal <b>tea</b>ms <b>f</b>or GenAI <b>usa</b>ge" → **application inference profiles + tags**.

### Cost monitoring and alerting (skill 3.3.5) `[also: SAA]`

- **AWS Budgets**: <b>s</b>et <b>a</b> <b>co</b>st, <b>usa</b>ge, RI <b>o</b>r <b>Savi</b>ngs <b>Pla</b>ns <b>bud</b>get (<b>p</b>er <b>acco</b>unt, <b>t</b>ag <b>o</b>r <b>co</b>st <b>cate</b>gory) <b>a</b>nd <b>g</b>et <b>ale</b>rts <b>wh</b>en **actual or forecasted** <b>spe</b>nd <b>cros</b>ses <b>a</b> <b>thres</b>hold (<b>ema</b>il, SNS, <b>ch</b>at). **Budget actions** <b>resp</b>ond <b>automat</b>ically: **apply an IAM policy or SCP** (<b>f</b>or <b>exam</b>ple <b>de</b>ny <b>launc</b>hing <b>insta</b>nces) <b>o</b>r **stop EC2/RDS instances**.
- **AWS Cost Anomaly Detection**: ML <b>lea</b>rns <b>yo</b>ur <b>nor</b>mal <b>spen</b>ding <b>a</b>nd **alerts on unusual spikes**, <b>wi</b>th <b>ro</b>ot-<b>cau</b>se <b>hin</b>ts (<b>whi</b>ch <b>serv</b>ice, <b>acco</b>unt, <b>Reg</b>ion <b>o</b>r <b>usa</b>ge <b>ty</b>pe). <b>Moni</b>tors <b>b</b>y <b>serv</b>ice, <b>acco</b>unt, <b>co</b>st <b>cate</b>gory <b>o</b>r <b>t</b>ag. <b>Ale</b>rts <b>a</b>re <b>immed</b>iate <b>o</b>r <b>summa</b>rized <b>dai</b>ly/<b>wee</b>kly <b>v</b>ia SNS.

**Exam traps**
- "<b>Det</b>ect <b>unexp</b>ected <b>spen</b>ding <b>spi</b>kes <b>automat</b>ically" → **Cost Anomaly Detection**.
- "<b>St</b>op <b>sand</b>box <b>resou</b>rces <b>automat</b>ically <b>wh</b>en <b>t</b>he <b>bud</b>get <b>i</b>s <b>exce</b>eded" → **Budget actions**.

---

## Task 3.4: Storage and database costs

### Storage tiering and lifecycle (skill 3.4.1) `[also: SAA]`

**S3 storage classes**, <b>fr</b>om <b>h</b>ot (<b>expen</b>sive <b>stor</b>age, <b>che</b>ap <b>acc</b>ess) <b>t</b>o <b>co</b>ld (<b>che</b>ap <b>stor</b>age, <b>sl</b>ow <b>o</b>r <b>expen</b>sive <b>acc</b>ess):

| <b>Cla</b>ss | <b>Retri</b>eval | <b>Mini</b>mum <b>stor</b>age <b>dura</b>tion | <b>U</b>se |
|---|---|---|---|
| **Standard** | <b>m</b>s | — | <b>Frequ</b>ently <b>acce</b>ssed |
| **Intelligent-Tiering** | <b>m</b>s (<b>arch</b>ive <b>tie</b>rs <b>opti</b>onal) | — | **Unknown or changing** <b>acc</b>ess |
| **Standard-IA** (<b>Infre</b>quent <b>Acc</b>ess) | <b>m</b>s, <b>retri</b>eval <b>f</b>ee | 30 <b>da</b>ys | <b>Acce</b>ssed <b>mont</b>hly-<b>i</b>sh, <b>nee</b>ds <b>inst</b>ant <b>acc</b>ess |
| **One Zone-IA** | <b>m</b>s, <b>o</b>ne AZ <b>on</b>ly | 30 <b>da</b>ys | <b>R</b>e-<b>creat</b>able <b>infre</b>quent <b>da</b>ta |
| **Glacier Instant Retrieval** | <b>m</b>s | 90 <b>da</b>ys | <b>Arch</b>ive <b>acce</b>ssed ~<b>quart</b>erly, <b>nee</b>ds <b>inst</b>ant <b>acc</b>ess |
| **Glacier Flexible Retrieval** | <b>minu</b>tes–<b>hou</b>rs | 90 <b>da</b>ys | <b>Arch</b>ive, <b>retri</b>eval <b>del</b>ay <b>accep</b>table |
| **Glacier Deep Archive** | **12–48 hours** | 180 <b>da</b>ys | <b>Compl</b>iance <b>arch</b>ives <b>rar</b>ely <b>re</b>ad; <b>chea</b>pest |

<b>Dele</b>ting <b>o</b>r <b>mov</b>ing <b>a</b>n <b>obj</b>ect <b>bef</b>ore <b>i</b>ts <b>mini</b>mum <b>dura</b>tion <b>sti</b>ll <b>char</b>ges <b>t</b>he <b>remai</b>ning <b>da</b>ys.

**S3 Intelligent-Tiering**: AWS <b>mov</b>es <b>ea</b>ch <b>obj</b>ect <b>automat</b>ically <b>bas</b>ed <b>o</b>n <b>acc</b>ess: <b>Freq</b>uent → **Infrequent after 30 days** <b>with</b>out <b>acc</b>ess → **Archive Instant after 90 days**, <b>pl</b>us <b>opti</b>onal <b>Arch</b>ive <b>Acc</b>ess <b>a</b>nd <b>De</b>ep <b>Arch</b>ive <b>Acc</b>ess <b>tie</b>rs. **No retrieval fees**, <b>b</b>ut <b>a</b> <b>sma</b>ll **monitoring fee per object**. <b>Obje</b>cts **under 128 KB aren't tiered** (<b>a</b>nd <b>ar</b>en't <b>char</b>ged <b>monit</b>oring). <b>Be</b>st <b>wh</b>en <b>y</b>ou **can't predict** <b>acc</b>ess.

**S3 Lifecycle rules**: <b>wh</b>en <b>y</b>ou **can** <b>pred</b>ict <b>acc</b>ess, <b>trans</b>ition <b>b</b>y <b>a</b>ge (<b>f</b>or <b>exam</b>ple <b>Stan</b>dard → <b>Stan</b>dard-IA <b>aft</b>er 30 <b>da</b>ys → <b>Glac</b>ier <b>aft</b>er 90 → <b>De</b>ep <b>Arch</b>ive <b>aft</b>er 365) <b>a</b>nd **expire** <b>obje</b>cts. <b>Al</b>so **expire noncurrent versions** (<b>o</b>ld <b>vers</b>ions <b>i</b>n <b>versi</b>oned <b>buck</b>ets <b>pi</b>le <b>u</b>p <b>sile</b>ntly) <b>a</b>nd **abort incomplete multipart uploads** (<b>left</b>over <b>par</b>ts <b>a</b>re <b>bil</b>led).

**S3 Storage Lens**: <b>o</b>rg-<b>wi</b>de <b>dashb</b>oards <b>o</b>f <b>stor</b>age <b>usa</b>ge, <b>wi</b>th <b>co</b>st-<b>sav</b>ing <b>recommen</b>dations.

**File storage**: **EFS lifecycle** <b>t</b>o <b>Infre</b>quent <b>Acc</b>ess <b>a</b>nd <b>Arch</b>ive <b>tie</b>rs, **EFS One Zone** <b>f</b>or <b>n</b>on-<b>crit</b>ical <b>da</b>ta, **FSx** HDD <b>stor</b>age, <b>da</b>ta <b>dedupli</b>cation, <b>a</b>nd ONTAP <b>capa</b>city-<b>po</b>ol <b>tier</b>ing.

**Exam traps**
- "<b>Acc</b>ess <b>patt</b>ern <b>unkn</b>own, <b>mini</b>mize <b>manag</b>ement <b>eff</b>ort" → **Intelligent-Tiering**.
- "<b>Compl</b>iance <b>arch</b>ive, <b>rar</b>ely <b>re</b>ad, <b>retri</b>eval <b>wit</b>hin 48 <b>hou</b>rs <b>i</b>s <b>fi</b>ne" → **Glacier Deep Archive** <b>v</b>ia <b>lifec</b>ycle.
- "<b>Mill</b>ions <b>o</b>f <b>ti</b>ny <b>obje</b>cts <b>i</b>n <b>Intell</b>igent-<b>Tier</b>ing" → <b>th</b>ey <b>w</b>on't <b>ti</b>er (<b>und</b>er 128 KB).

### Block storage (EBS) optimization (skill 3.4.2) `[also: SAA, SOA]`

- **gp2** (<b>o</b>ld): IOPS **tied to size** (3 IOPS <b>p</b>er GB). <b>Peo</b>ple <b>ov</b>er-<b>provi</b>sion <b>si</b>ze <b>ju</b>st <b>t</b>o <b>g</b>et IOPS.
- **gp3** (<b>curr</b>ent): **3,000 IOPS and 125 MiB/s included** <b>a</b>t <b>a</b>ny <b>si</b>ze, <b>a</b>nd <b>y</b>ou **buy extra IOPS and throughput separately** <b>fr</b>om <b>si</b>ze. <b>Abo</b>ut **20% cheaper per GB** <b>th</b>an gp2. <b>Migr</b>ate <b>wi</b>th **Elastic Volumes**, <b>li</b>ve, <b>wi</b>th <b>n</b>o <b>down</b>time.
- **io2 Block Express**: <b>on</b>ly <b>f</b>or <b>ve</b>ry <b>hi</b>gh IOPS (<b>u</b>p <b>t</b>o 256,000), <b>s</b>ub-<b>millis</b>econd <b>late</b>ncy <b>a</b>nd 99.999% <b>durab</b>ility (<b>b</b>ig <b>datab</b>ases).
- **st1** (<b>throu</b>ghput HDD) <b>f</b>or <b>b</b>ig <b>seque</b>ntial <b>rea</b>ds (<b>lo</b>gs, <b>da</b>ta <b>proce</b>ssing). **sc1** (<b>co</b>ld HDD) <b>f</b>or <b>rar</b>ely <b>acce</b>ssed <b>da</b>ta.
- <b>Y</b>ou <b>p</b>ay <b>f</b>or **provisioned size**, <b>n</b>ot <b>us</b>ed <b>spa</b>ce, <b>s</b>o <b>rig</b>ht-<b>si</b>ze <b>volu</b>mes. **Delete unattached volumes**. <b>U</b>se **EBS Snapshots Archive** (75% <b>chea</b>per) <b>f</b>or <b>lo</b>ng-<b>te</b>rm <b>snaps</b>hots. <b>U</b>se **instance store** <b>f</b>or <b>scra</b>tch.

**Exam trap:** "gp2 <b>volu</b>mes <b>overs</b>ized <b>ju</b>st <b>t</b>o <b>g</b>et IOPS" → **gp3 at the right size with provisioned IOPS**.

### Database cost optimization (skill 3.4.3) `[also: SAA]`

**DynamoDB capacity modes**
- **On-demand**: <b>p</b>ay <b>p</b>er <b>requ</b>est, <b>sca</b>les <b>insta</b>ntly. <b>Be</b>st <b>f</b>or **spiky or unknown** <b>traf</b>fic.
- **Provisioned**: <b>y</b>ou <b>s</b>et <b>re</b>ad/<b>wri</b>te <b>capa</b>city <b>uni</b>ts (RCU/WCU) <b>wi</b>th **auto scaling**. <b>Chea</b>per <b>f</b>or **steady, predictable** <b>traf</b>fic, <b>a</b>nd <b>chea</b>per <b>sti</b>ll <b>wi</b>th **reserved capacity**.
- **Standard-IA table class**: <b>low</b>er <b>stor</b>age <b>pri</b>ce <b>f</b>or <b>tab</b>les <b>th</b>at <b>a</b>re **rarely accessed but large**.
- **TTL** <b>dele</b>tes <b>expi</b>red <b>ite</b>ms <b>f</b>or <b>fr</b>ee. <b>Avo</b>id **Scan** (<b>rea</b>ds <b>t</b>he <b>who</b>le <b>tab</b>le). **DAX** <b>redu</b>ces <b>re</b>ad <b>capa</b>city <b>us</b>ed.

**RDS / Aurora**
- **Reserved DB instances** <b>o</b>r **Database Savings Plans** <b>f</b>or <b>ste</b>ady <b>datab</b>ases. <b>Grav</b>iton <b>inst</b>ance <b>clas</b>ses. <b>Rig</b>ht-<b>si</b>ze <b>wi</b>th <b>Comp</b>ute <b>Optim</b>izer.
- **Aurora Serverless v2**: <b>capa</b>city <b>sca</b>les <b>u</b>p <b>a</b>nd <b>do</b>wn <b>i</b>n <b>fi</b>ne <b>ste</b>ps <b>wi</b>th <b>dem</b>and, <b>a</b>nd <b>c</b>an **auto-pause (scale to zero)**. <b>Gre</b>at <b>f</b>or <b>d</b>ev/<b>te</b>st <b>a</b>nd <b>interm</b>ittent <b>workl</b>oads.
- **Aurora I/O-Optimized vs Aurora Standard**: <b>Stan</b>dard <b>char</b>ges <b>p</b>er <b>I</b>/<b>O</b> <b>requ</b>est. <b>I</b>/<b>O</b>-<b>Optim</b>ized <b>h</b>as **no I/O charges** <b>b</b>ut <b>hig</b>her <b>inst</b>ance <b>a</b>nd <b>stor</b>age <b>pri</b>ces. <b>Cho</b>ose <b>I</b>/<b>O</b>-<b>Optim</b>ized <b>wh</b>en **I/O exceeds ~25% of your Aurora bill**.
- <b>A</b>dd <b>re</b>ad <b>repl</b>icas <b>on</b>ly <b>wh</b>en <b>nee</b>ded, <b>st</b>op <b>n</b>on-<b>pr</b>od <b>insta</b>nces (RDS <b>c</b>an <b>st</b>op <b>f</b>or 7 <b>da</b>ys <b>a</b>t <b>a</b> <b>ti</b>me), <b>c</b>ap <b>stor</b>age <b>autosc</b>aling, <b>u</b>se gp3 <b>stor</b>age, <b>a</b>nd <b>pre</b>fer **open-source engines** <b>ov</b>er <b>comme</b>rcial <b>on</b>es (<b>n</b>o <b>Ora</b>cle/SQL <b>Ser</b>ver <b>lice</b>nse <b>fe</b>es).

**Redshift**: **Serverless** <b>f</b>or <b>interm</b>ittent <b>u</b>se, **reserved nodes** <b>f</b>or <b>ste</b>ady <b>clus</b>ters, <b>pau</b>se/<b>res</b>ume <b>provis</b>ioned <b>clus</b>ters, <b>ke</b>ep <b>co</b>ld <b>da</b>ta <b>i</b>n S3 <b>a</b>nd <b>que</b>ry <b>i</b>t <b>wi</b>th **Spectrum**.

**Exam traps**
- "<b>Aur</b>ora <b>bi</b>ll <b>domin</b>ated <b>b</b>y <b>I</b>/<b>O</b> <b>char</b>ges" → **Aurora I/O-Optimized**.
- "<b>D</b>ev <b>datab</b>ases <b>us</b>ed <b>a</b> <b>f</b>ew <b>hou</b>rs <b>a</b> <b>d</b>ay" → **Aurora Serverless v2 with auto-pause**.
- "<b>Unpredi</b>ctable DynamoDB <b>traf</b>fic" → **on-demand**. "<b>Ste</b>ady <b>a</b>nd <b>predic</b>table" → **provisioned + auto scaling (+ reserved capacity)**.

### Backup and DR retention costs (skill 3.4.4) `[also: SOA]`

- **AWS Backup** <b>pla</b>ns: <b>mo</b>ve <b>back</b>ups <b>t</b>o **cold storage** (<b>th</b>ey <b>mu</b>st <b>st</b>ay <b>the</b>re <b>a</b>t <b>lea</b>st 90 <b>da</b>ys), <b>s</b>et **retention to what policy requires** (<b>n</b>ot "<b>fore</b>ver"), <b>co</b>py <b>cro</b>ss-<b>Reg</b>ion **only for critical data**, <b>a</b>nd <b>ver</b>ify <b>wi</b>th **Backup Audit Manager**.
- **EBS snapshots are incremental**: <b>on</b>ly <b>chan</b>ged <b>blo</b>cks <b>a</b>re <b>sto</b>red <b>aft</b>er <b>t</b>he <b>fir</b>st. **Data Lifecycle Manager (DLM)** <b>autom</b>ates <b>snap</b>shot <b>crea</b>tion <b>a</b>nd <b>reten</b>tion <b>cou</b>nts, <b>a</b>nd **snapshot archive** <b>i</b>s <b>f</b>or <b>lo</b>ng-<b>te</b>rm <b>reten</b>tion.
- RDS: <b>autom</b>ated <b>back</b>ups <b>exp</b>ire <b>o</b>n <b>the</b>ir <b>o</b>wn, <b>b</b>ut **manual snapshots are kept until you delete them**. <b>Cle</b>an <b>th</b>em <b>u</b>p. **Export snapshots to S3 as Parquet** <b>f</b>or <b>che</b>ap <b>lo</b>ng-<b>te</b>rm <b>reten</b>tion.
- <b>Pi</b>ck <b>t</b>he **cheapest DR strategy that meets RTO/RPO**: <b>bac</b>kup & <b>rest</b>ore → <b>pil</b>ot <b>lig</b>ht → <b>wa</b>rm <b>stan</b>dby → <b>act</b>ive-<b>act</b>ive, <b>i</b>n <b>incre</b>asing <b>co</b>st (<b>s</b>ee <b>Dom</b>ain 4).

**Exam trap:** "<b>Ke</b>ep <b>mont</b>hly <b>back</b>ups <b>f</b>or 7 <b>yea</b>rs <b>chea</b>ply" → **AWS Backup lifecycle to cold storage** (<b>o</b>r EBS <b>snap</b>shot <b>arch</b>ive).

### Cost-effective observability (skill 3.4.5) `[also: SOA]`

**Logs** <b>a</b>re <b>bil</b>led <b>f</b>or **ingestion** (<b>p</b>er GB) <b>a</b>nd **storage**.
- **Set retention per log group**. <b>T</b>he <b>defa</b>ult <b>i</b>s "<b>nev</b>er <b>exp</b>ire", <b>whi</b>ch <b>gro</b>ws <b>fore</b>ver.
- **Filter at the source**: <b>l</b>og <b>lev</b>els (<b>n</b>o DEBUG <b>i</b>n <b>pr</b>od), <b>samp</b>ling, <b>drop</b>ping <b>noi</b>sy <b>fie</b>lds, **Lambda log level controls**, FireLens <b>filt</b>ers <b>f</b>or <b>conta</b>iners.
- **CloudWatch Logs Infrequent Access** <b>l</b>og <b>cla</b>ss: <b>chea</b>per <b>inges</b>tion <b>f</b>or <b>lo</b>gs <b>y</b>ou <b>rar</b>ely <b>que</b>ry.
- **Export older logs to S3** (<b>th</b>en <b>Glac</b>ier) <b>inst</b>ead <b>o</b>f <b>keep</b>ing <b>th</b>em <b>i</b>n CloudWatch. <b>U</b>se <b>subscr</b>iption <b>filt</b>ers <b>on</b>ly <b>f</b>or <b>da</b>ta <b>y</b>ou <b>ne</b>ed, <b>a</b>nd <b>avo</b>id <b>send</b>ing <b>t</b>he <b>sa</b>me <b>lo</b>gs <b>twi</b>ce.

**Metrics**: <b>ea</b>ch <b>uni</b>que <b>combin</b>ation <b>o</b>f <b>met</b>ric <b>na</b>me + <b>dimen</b>sions <b>i</b>s <b>a</b> <b>sepa</b>rate <b>bil</b>led <b>met</b>ric. <b>A</b> `userId` <b>dimen</b>sion <b>wi</b>th 1 <b>mill</b>ion <b>use</b>rs <b>mea</b>ns 1 <b>mill</b>ion <b>metr</b>ics.
- **Aggregate** <b>a</b>nd <b>u</b>se **fewer dimensions**. <b>Avo</b>id **high-cardinality** <b>dimen</b>sions (IDs). <b>Embe</b>dded <b>Met</b>ric <b>For</b>mat <b>hel</b>ps.
- <b>U</b>se **Metrics Insights** <b>quer</b>ies <b>inst</b>ead <b>o</b>f <b>ma</b>ny <b>sepa</b>rate <b>ala</b>rms, <b>hi</b>gh <b>resol</b>ution <b>on</b>ly <b>whe</b>re <b>nee</b>ded, <b>a</b>nd **composite alarms**.

**Traces**: **sampling rules** <b>i</b>n <b>X</b>-<b>R</b>ay/OpenTelemetry (<b>tra</b>ce <b>a</b> <b>perce</b>ntage, <b>n</b>ot <b>eve</b>ry <b>requ</b>est). <b>Transa</b>ction <b>Sea</b>rch <b>inde</b>xing <b>rat</b>ios.

**Exam traps**
- "CloudWatch <b>Lo</b>gs <b>cos</b>ts <b>grow</b>ing; <b>lo</b>gs <b>rar</b>ely <b>re</b>ad <b>aft</b>er 30 <b>da</b>ys" → **retention policy + export to S3 / Infrequent Access class**.
- "<b>Cus</b>tom <b>metr</b>ics <b>bi</b>ll <b>i</b>s <b>hi</b>gh <b>beca</b>use <b>o</b>f <b>p</b>er-<b>us</b>er <b>dimen</b>sions" → **remove high-cardinality dimensions / aggregate**.

---

## Gotchas and exam traps

- **Compute Savings Plans** <b>cov</b>er EC2 + **Fargate + Lambda**. EC2 <b>Inst</b>ance <b>Savi</b>ngs <b>Pla</b>ns <b>on</b>ly <b>cov</b>er <b>o</b>ne <b>fam</b>ily <b>i</b>n <b>o</b>ne <b>Reg</b>ion.
- <b>On</b>ly **zonal RIs and Capacity Reservations** <b>guara</b>ntee <b>capa</b>city. <b>Savi</b>ngs <b>Pla</b>ns <b>a</b>re <b>disc</b>ount <b>on</b>ly.
- <b>Hi</b>gh-<b>vol</b>ume <b>sho</b>rt <b>workf</b>lows → **Step Functions Express**.
- **Gateway endpoints (S3/DynamoDB) are free**. <b>Inter</b>face <b>endpo</b>ints <b>a</b>nd NAT <b>cha</b>rge <b>p</b>er GB.
- **TGW** <b>h</b>as <b>p</b>er-GB <b>proce</b>ssing. **Peering** <b>doe</b>sn't.
- **NLB cross-zone is off by default** (<b>char</b>ged). <b>Cro</b>ss-AZ <b>tran</b>sfer <b>i</b>s <b>char</b>ged <b>i</b>n <b>bo</b>th <b>direc</b>tions.
- **Origin Shield** <b>redu</b>ces <b>ori</b>gin <b>fetc</b>hes. <b>Simp</b>lify <b>t</b>he <b>cac</b>he <b>k</b>ey <b>t</b>o <b>rai</b>se <b>h</b>it <b>rat</b>io.
- <b>Intell</b>igent-<b>Tier</b>ing <b>doe</b>sn't <b>ti</b>er <b>obje</b>cts **under 128 KB**. <b>Glac</b>ier <b>clas</b>ses <b>ha</b>ve <b>mini</b>mum <b>durat</b>ions (90/90/180 <b>da</b>ys).
- **gp3** <b>ov</b>er gp2 (IOPS <b>indepe</b>ndent <b>o</b>f <b>si</b>ze).
- <b>Aur</b>ora **I/O-Optimized** <b>wh</b>en <b>I</b>/<b>O</b> > ~25% <b>o</b>f <b>t</b>he <b>Aur</b>ora <b>bi</b>ll. **Serverless v2** <b>f</b>or <b>interm</b>ittent <b>datab</b>ases.
- **Split cost allocation data** <b>f</b>or ECS/EKS <b>charg</b>eback. **Cost Categories** <b>f</b>or <b>sha</b>red <b>cos</b>ts.
- **Cost Anomaly Detection** <b>f</b>or <b>unexp</b>ected <b>spi</b>kes. **Budget actions** <b>f</b>or <b>autom</b>atic <b>cont</b>rols.
- <b>Bedr</b>ock: **batch inference** (~50% <b>chea</b>per), **prompt caching**, **semantic caching**, <b>smal</b>ler <b>mod</b>els, <b>cro</b>ss-<b>Reg</b>ion <b>infer</b>ence <b>f</b>or <b>pea</b>ks.
- <b>L</b>og <b>gro</b>ups <b>defa</b>ult <b>t</b>o **never expire**.

## Quick-recall summary

- **Pricing**: <b>O</b>n-<b>Dem</b>and, <b>Savi</b>ngs <b>Pla</b>ns (<b>Comp</b>ute, EC2 <b>Inst</b>ance, SageMaker, <b>Data</b>base), RIs (<b>Stan</b>dard/<b>Conver</b>tible/<b>zon</b>al), <b>Sp</b>ot, <b>Capa</b>city <b>Reserv</b>ations <b>a</b>nd <b>Capa</b>city <b>Blo</b>cks, <b>provis</b>ioned <b>capa</b>city; <b>Grav</b>iton; <b>St</b>ep <b>Funct</b>ions <b>pric</b>ing; <b>Lam</b>bda <b>co</b>st <b>lev</b>ers; <b>Comp</b>ute <b>Optim</b>izer <b>a</b>nd <b>scal</b>ing; AI/ML <b>co</b>st <b>lev</b>ers.
- **Network**: <b>da</b>ta <b>tran</b>sfer <b>rul</b>es, CloudFront + <b>Ori</b>gin <b>Shi</b>eld, <b>gate</b>way <b>v</b>s <b>inter</b>face <b>endpo</b>ints <b>v</b>s NAT, AZ-<b>awa</b>re <b>traf</b>fic, <b>co</b>st-<b>awa</b>re <b>replic</b>ation, TGW <b>v</b>s <b>peer</b>ing <b>v</b>s PrivateLink <b>pric</b>ing, <b>cro</b>ss-<b>Reg</b>ion <b>infer</b>ence.
- **Visibility**: <b>ta</b>gs (<b>activ</b>ation), <b>Co</b>st <b>Expl</b>orer <b>v</b>s CUR 2.0/<b>Ath</b>ena, <b>t</b>ag <b>enforc</b>ement (<b>t</b>ag <b>poli</b>cies, SCPs, <b>Con</b>fig), <b>Co</b>st <b>Categ</b>ories, <b>spl</b>it <b>co</b>st <b>alloc</b>ation, <b>Bedr</b>ock <b>infer</b>ence <b>prof</b>iles, <b>Budg</b>ets <b>a</b>nd <b>Anom</b>aly <b>Detec</b>tion.
- **Storage/DB**: S3 <b>clas</b>ses, <b>Intell</b>igent-<b>Tier</b>ing, <b>lifec</b>ycle <b>rul</b>es, gp3, DynamoDB <b>mod</b>es, RDS/<b>Aur</b>ora <b>reserv</b>ations, <b>Serve</b>rless v2, <b>I</b>/<b>O</b>-<b>Optim</b>ized, <b>Bac</b>kup <b>lifec</b>ycle <b>a</b>nd DLM, <b>l</b>og/<b>met</b>ric/<b>tra</b>ce <b>co</b>st <b>cont</b>rols.
