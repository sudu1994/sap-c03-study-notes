# Domain 1: Architecture Design and Implementation Built for the Cloud (25%)

> <b>Abo</b>ut 16 <b>o</b>f <b>t</b>he 65 <b>sco</b>red <b>quest</b>ions, <b>ti</b>ed <b>f</b>or <b>t</b>he <b>larg</b>est <b>dom</b>ain.
>
> **How to read this file.** <b>Ea</b>ch <b>top</b>ic <b>foll</b>ows <b>t</b>he <b>sa</b>me <b>ord</b>er: <b>wh</b>at <b>t</b>he <b>thi</b>ng <b>i</b>s (<b>i</b>n <b>pla</b>in <b>wor</b>ds), <b>w</b>hy <b>i</b>t <b>exi</b>sts, <b>h</b>ow <b>i</b>t <b>wor</b>ks, <b>h</b>ow <b>t</b>o <b>cho</b>ose <b>betw</b>een <b>opti</b>ons, <b>th</b>en <b>t</b>he **exam trap** (<b>t</b>he <b>scen</b>ario <b>word</b>ing <b>a</b>nd <b>t</b>he <b>ans</b>wer <b>i</b>t <b>poi</b>nts <b>t</b>o). <b>Y</b>ou <b>shou</b>ldn't <b>ne</b>ed <b>anot</b>her <b>sou</b>rce <b>t</b>o <b>fol</b>low <b>i</b>t. <b>F</b>or <b>a</b> <b>fin</b>al-<b>we</b>ek <b>revi</b>sion, <b>u</b>se [06-<b>che</b>at-<b>she</b>et.<b>m</b>d](06-cheat-sheet.md). <b>Abbrevi</b>ations: [00-<b>abbrevi</b>ations-<b>glos</b>sary.<b>m</b>d](00-abbreviations-glossary.md).
>
> <b>Ta</b>gs <b>li</b>ke `[also: SAA]` <b>me</b>an <b>t</b>he <b>top</b>ic <b>appe</b>ars <b>i</b>n <b>anot</b>her <b>ex</b>am <b>t</b>oo. <b>I</b>t <b>i</b>s <b>sti</b>ll <b>expla</b>ined <b>i</b>n <b>fu</b>ll <b>he</b>re.

## Table of contents

- [<b>H</b>ow SAP <b>quest</b>ions <b>a</b>re <b>bui</b>lt](#how-sap-questions-are-built)
- [<b>Ta</b>sk 1.1: <b>Clo</b>ud-<b>nat</b>ive <b>archite</b>ctures](#task-11-cloud-native-architectures)
- [<b>Ta</b>sk 1.2: AI <b>a</b>nd ML <b>integr</b>ation](#task-12-ai-and-ml-integration)
- [<b>Ta</b>sk 1.3: <b>Hyb</b>rid <b>clo</b>ud <b>integr</b>ation](#task-13-hybrid-cloud-integration)
- [<b>Ta</b>sk 1.4: <b>Netw</b>ork <b>archite</b>ctures](#task-14-network-architectures)
- [<b>Ta</b>sk 1.5: <b>Da</b>ta, <b>stor</b>age <b>a</b>nd <b>data</b>base <b>archite</b>ctures](#task-15-data-storage-and-database-architectures)
- [<b>Gotc</b>has <b>a</b>nd <b>ex</b>am <b>tra</b>ps](#gotchas-and-exam-traps)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

---

## How SAP questions are built

<b>A</b> <b>typi</b>cal SAP <b>ques</b>tion <b>descr</b>ibes <b>a</b> <b>comp</b>any <b>i</b>n 5–10 <b>sente</b>nces <b>a</b>nd <b>th</b>en <b>off</b>ers <b>fo</b>ur <b>answ</b>ers <b>th</b>at <b>wou</b>ld <b>a</b>ll *<b>wo</b>rk*. <b>On</b>ly <b>o</b>ne <b>mee</b>ts **every** <b>requir</b>ement <b>i</b>n <b>t</b>he <b>ques</b>tion. <b>S</b>o <b>re</b>ad <b>t</b>he <b>ques</b>tion <b>a</b>s <b>a</b> <b>li</b>st <b>o</b>f <b>constr</b>aints:

1. **Hard requirements**: <b>compl</b>iance ("<b>da</b>ta <b>mu</b>st <b>st</b>ay <b>i</b>n <b>t</b>he EU"), <b>reco</b>very <b>targ</b>ets ("RPO <b>o</b>f 1 <b>min</b>ute"), <b>sca</b>le ("10,000 <b>requ</b>ests <b>p</b>er <b>sec</b>ond").
2. **The tie-breaker phrase** <b>a</b>t <b>t</b>he <b>e</b>nd:
   - "<b>lea</b>st <b>operat</b>ional <b>over</b>head" → <b>t</b>he <b>mo</b>st <b>mana</b>ged, <b>mo</b>st <b>serve</b>rless <b>opt</b>ion <b>wi</b>th <b>n</b>o <b>cus</b>tom <b>co</b>de.
   - "<b>mo</b>st <b>co</b>st-<b>effec</b>tive" → <b>t</b>he <b>chea</b>pest <b>opt</b>ion <b>th</b>at <b>sti</b>ll <b>mee</b>ts <b>eve</b>ry <b>ha</b>rd <b>requir</b>ement.
   - "<b>mini</b>mal <b>chan</b>ges <b>t</b>o <b>t</b>he <b>applic</b>ation" → <b>d</b>on't <b>pi</b>ck <b>anyt</b>hing <b>th</b>at <b>nee</b>ds <b>a</b> <b>rewr</b>ite.

<b>Th</b>en <b>elimi</b>nate. <b>Mo</b>st <b>wro</b>ng <b>answ</b>ers <b>bre</b>ak <b>exac</b>tly <b>o</b>ne <b>const</b>raint: <b>a</b> <b>man</b>ual <b>st</b>ep, <b>a</b> <b>sin</b>gle <b>poi</b>nt <b>o</b>f <b>fail</b>ure, <b>a</b> <b>feat</b>ure <b>th</b>at <b>doe</b>sn't <b>exi</b>st, <b>o</b>r <b>a</b> <b>serv</b>ice <b>i</b>n <b>t</b>he <b>wro</b>ng <b>acco</b>unt.

---

## Task 1.1: Cloud-native architectures

"<b>Clo</b>ud-<b>nat</b>ive" <b>mea</b>ns <b>t</b>he <b>applic</b>ation <b>i</b>s <b>bui</b>lt <b>t</b>o <b>ta</b>ke <b>advan</b>tage <b>o</b>f <b>t</b>he <b>clo</b>ud: <b>par</b>ts <b>th</b>at <b>sca</b>le <b>indepen</b>dently, <b>mana</b>ged <b>serv</b>ices <b>inst</b>ead <b>o</b>f <b>serv</b>ers <b>y</b>ou <b>pat</b>ch, <b>a</b>nd <b>fail</b>ure <b>trea</b>ted <b>a</b>s <b>nor</b>mal. <b>Th</b>is <b>ta</b>sk <b>cov</b>ers <b>h</b>ow <b>tho</b>se <b>par</b>ts <b>ta</b>lk <b>t</b>o <b>ea</b>ch <b>oth</b>er, <b>whe</b>re <b>sta</b>te <b>liv</b>es, <b>h</b>ow <b>conta</b>iners <b>a</b>nd <b>serve</b>rless <b>sca</b>le, <b>a</b>nd <b>h</b>ow <b>t</b>o <b>ser</b>ve <b>ma</b>ny <b>custo</b>mers <b>fr</b>om <b>o</b>ne <b>sys</b>tem.

### Messaging: SQS, SNS, EventBridge, Kinesis (skill 1.1.1) `[also: SAA, DVA]`

**The problem.** <b>I</b>f <b>serv</b>ice <b>A</b> <b>cal</b>ls <b>serv</b>ice <b>B</b> <b>dire</b>ctly <b>a</b>nd <b>B</b> <b>i</b>s <b>sl</b>ow <b>o</b>r <b>do</b>wn, <b>A</b> <b>fai</b>ls <b>t</b>oo. <b>Th</b>is <b>i</b>s *<b>tig</b>ht <b>coup</b>ling*. <b>T</b>he <b>f</b>ix <b>i</b>s <b>t</b>o <b>p</b>ut <b>a</b> <b>messa</b>ging <b>serv</b>ice <b>betw</b>een <b>th</b>em: <b>A</b> <b>dro</b>ps <b>a</b> <b>mess</b>age <b>a</b>nd <b>mov</b>es <b>o</b>n, <b>a</b>nd <b>B</b> <b>proce</b>sses <b>i</b>t <b>wh</b>en <b>i</b>t <b>c</b>an. <b>Th</b>is <b>sty</b>le, <b>whe</b>re <b>serv</b>ices <b>rea</b>ct <b>t</b>o <b>mess</b>ages <b>abo</b>ut <b>thi</b>ngs <b>th</b>at <b>happ</b>ened, <b>i</b>s <b>cal</b>led **event-driven architecture**.

<b>The</b>re <b>a</b>re <b>fo</b>ur <b>ma</b>in <b>serv</b>ices, <b>a</b>nd <b>ea</b>ch <b>sol</b>ves <b>a</b> <b>diffe</b>rent <b>sha</b>pe <b>o</b>f <b>prob</b>lem.

**Amazon SQS (Simple Queue Service): a to-do list for workers.**
<b>A</b> <b>prod</b>ucer <b>pu</b>ts <b>a</b> <b>mess</b>age <b>o</b>n <b>t</b>he <b>que</b>ue. <b>O</b>ne <b>o</b>f <b>ma</b>ny <b>work</b>ers <b>tak</b>es <b>i</b>t, <b>proce</b>sses <b>i</b>t <b>a</b>nd <b>dele</b>tes <b>i</b>t. <b>Whi</b>le <b>a</b> <b>wor</b>ker <b>h</b>as <b>i</b>t, <b>t</b>he <b>mess</b>age <b>i</b>s <b>hid</b>den <b>fr</b>om <b>oth</b>er <b>work</b>ers <b>f</b>or <b>t</b>he **visibility timeout**. <b>I</b>f <b>t</b>he <b>wor</b>ker <b>cras</b>hes <b>a</b>nd <b>nev</b>er <b>dele</b>tes <b>i</b>t, <b>t</b>he <b>mess</b>age <b>reapp</b>ears <b>aft</b>er <b>t</b>he <b>time</b>out <b>a</b>nd <b>anot</b>her <b>wor</b>ker <b>tri</b>es <b>aga</b>in. <b>S</b>et <b>t</b>he <b>visib</b>ility <b>time</b>out <b>lon</b>ger <b>th</b>an <b>yo</b>ur <b>proce</b>ssing <b>ti</b>me, <b>o</b>r <b>t</b>wo <b>work</b>ers <b>wi</b>ll <b>proc</b>ess <b>t</b>he <b>sa</b>me <b>mess</b>age.

SQS <b>com</b>es <b>i</b>n <b>t</b>wo <b>typ</b>es:

- **Standard queue**: <b>practi</b>cally <b>unlim</b>ited <b>throu</b>ghput. <b>T</b>he <b>tra</b>de-<b>o</b>ff <b>i</b>s <b>th</b>at <b>a</b> <b>mess</b>age <b>c</b>an <b>occasi</b>onally <b>b</b>e <b>deliv</b>ered **more than once**, <b>a</b>nd <b>ord</b>er <b>i</b>s **best-effort** (<b>n</b>ot <b>guara</b>nteed).
- **FIFO queue** (<b>Fir</b>st-<b>I</b>n, <b>Fir</b>st-<b>O</b>ut): <b>str</b>ict <b>ord</b>er <b>a</b>nd <b>n</b>o <b>dupli</b>cates. <b>Y</b>ou <b>s</b>et <b>a</b> **`MessageGroupId`** <b>o</b>n <b>eve</b>ry <b>mess</b>age. <b>Ord</b>er <b>i</b>s <b>guara</b>nteed *<b>wit</b>hin* <b>a</b> <b>gro</b>up, <b>a</b>nd <b>diffe</b>rent <b>gro</b>ups <b>a</b>re <b>proce</b>ssed <b>i</b>n <b>para</b>llel. <b>S</b>o <b>i</b>f <b>y</b>ou <b>u</b>se <b>t</b>he <b>cust</b>omer ID <b>a</b>s <b>t</b>he <b>gro</b>up ID, <b>ea</b>ch <b>cust</b>omer's <b>mess</b>ages <b>st</b>ay <b>i</b>n <b>ord</b>er <b>whi</b>le <b>ma</b>ny <b>custo</b>mers <b>a</b>re <b>proce</b>ssed <b>a</b>t <b>on</b>ce. FIFO <b>i</b>s <b>limi</b>ted <b>t</b>o 300 <b>mess</b>ages <b>p</b>er <b>sec</b>ond <b>p</b>er API <b>act</b>ion (3,000 <b>wi</b>th <b>batc</b>hing), <b>unl</b>ess <b>y</b>ou <b>tu</b>rn <b>o</b>n **high-throughput mode**, <b>whi</b>ch <b>sca</b>les <b>p</b>er <b>mess</b>age <b>gro</b>up.

<b>A</b> <b>mess</b>age <b>th</b>at <b>kee</b>ps <b>fail</b>ing (<b>a</b> "<b>poi</b>son <b>mess</b>age") <b>wou</b>ld <b>ret</b>ry <b>fore</b>ver. <b>A</b> **dead-letter queue (DLQ)** <b>catc</b>hes <b>mess</b>ages <b>th</b>at <b>fai</b>led <b>a</b> <b>s</b>et <b>num</b>ber <b>o</b>f <b>tim</b>es <b>s</b>o <b>y</b>ou <b>c</b>an <b>insp</b>ect <b>th</b>em, <b>th</b>en **redrive** <b>th</b>em <b>ba</b>ck <b>t</b>o <b>t</b>he <b>ma</b>in <b>que</b>ue <b>aft</b>er <b>fix</b>ing <b>t</b>he <b>b</b>ug.

**Amazon SNS (Simple Notification Service): a broadcaster.**
<b>O</b>ne <b>mess</b>age <b>publi</b>shed <b>t</b>o <b>a</b>n SNS *<b>top</b>ic* <b>i</b>s <b>pus</b>hed <b>t</b>o **every subscriber** <b>a</b>t <b>on</b>ce: SQS <b>que</b>ues, <b>Lam</b>bda <b>funct</b>ions, HTTP <b>endpo</b>ints, <b>ema</b>il. <b>U</b>se <b>i</b>t <b>wh</b>en <b>seve</b>ral <b>syst</b>ems <b>ne</b>ed <b>t</b>o <b>rea</b>ct <b>t</b>o <b>t</b>he <b>sa</b>me <b>eve</b>nt. <b>T</b>he <b>clas</b>sic <b>patt</b>ern <b>i</b>s **fan-out**: SNS <b>top</b>ic → <b>o</b>ne SQS <b>que</b>ue <b>p</b>er <b>consu</b>ming <b>te</b>am, <b>s</b>o <b>ea</b>ch <b>te</b>am <b>ge</b>ts <b>i</b>ts <b>o</b>wn <b>co</b>py <b>a</b>nd <b>proce</b>sses <b>i</b>t <b>a</b>t <b>i</b>ts <b>o</b>wn <b>pa</b>ce. **Filter policies** <b>l</b>et <b>a</b> <b>subsc</b>riber <b>rece</b>ive <b>on</b>ly <b>mess</b>ages <b>i</b>t <b>car</b>es <b>abo</b>ut. <b>F</b>or <b>orde</b>red <b>f</b>an-<b>o</b>ut, <b>u</b>se **SNS FIFO → SQS FIFO**.

**Amazon EventBridge: a smart router.**
EventBridge <b>rece</b>ives <b>eve</b>nts <b>o</b>n <b>a</b>n *<b>eve</b>nt <b>b</b>us* <b>a</b>nd <b>us</b>es **rules** <b>t</b>o <b>lo</b>ok *<b>ins</b>ide* <b>ea</b>ch <b>eve</b>nt (<b>f</b>or <b>exam</b>ple `"detail.orderType": "premium"`) <b>a</b>nd <b>rou</b>te <b>i</b>t <b>t</b>o <b>diffe</b>rent <b>targ</b>ets. <b>I</b>t's <b>t</b>he <b>natu</b>ral <b>cho</b>ice <b>wh</b>en:

- <b>eve</b>nts <b>co</b>me <b>fr</b>om AWS <b>serv</b>ices <b>o</b>r SaaS <b>part</b>ners (EventBridge <b>rece</b>ives <b>the</b>se <b>nati</b>vely),
- <b>y</b>ou <b>ne</b>ed <b>rout</b>ing <b>bas</b>ed <b>o</b>n <b>t</b>he <b>cont</b>ent <b>o</b>f <b>t</b>he <b>eve</b>nt,
- <b>y</b>ou <b>ne</b>ed <b>t</b>o <b>se</b>nd <b>eve</b>nts <b>t</b>o **other accounts or Regions**,
- <b>y</b>ou <b>wa</b>nt <b>t</b>o **archive and replay** <b>pa</b>st <b>eve</b>nts.

EventBridge <b>deli</b>vers <b>a</b>t <b>lea</b>st <b>on</b>ce <b>a</b>nd **does not guarantee order**. **EventBridge Pipes** <b>conn</b>ects <b>o</b>ne <b>sou</b>rce <b>t</b>o <b>o</b>ne <b>tar</b>get <b>poi</b>nt-<b>t</b>o-<b>poi</b>nt, <b>wi</b>th <b>opti</b>onal <b>filte</b>ring <b>a</b>nd <b>enric</b>hment <b>i</b>n <b>betw</b>een.

**Amazon Kinesis Data Streams / Amazon MSK (Managed Kafka): an ordered log.**
<b>A</b> <b>str</b>eam <b>i</b>s <b>a</b> <b>l</b>og <b>o</b>f <b>reco</b>rds <b>th</b>at <b>i</b>s *<b>ke</b>pt* <b>f</b>or <b>a</b> <b>reten</b>tion <b>per</b>iod (24 <b>hou</b>rs <b>u</b>p <b>t</b>o 365 <b>da</b>ys) <b>rat</b>her <b>th</b>an <b>dele</b>ted <b>wh</b>en <b>re</b>ad. <b>Reco</b>rds <b>wi</b>th <b>t</b>he <b>sa</b>me **partition key** <b>g</b>o <b>t</b>o <b>t</b>he <b>sa</b>me <b>sha</b>rd (<b>Kaf</b>ka: <b>parti</b>tion) <b>a</b>nd <b>st</b>ay <b>i</b>n <b>ord</b>er. <b>Ma</b>ny <b>diffe</b>rent <b>consu</b>mers <b>c</b>an <b>re</b>ad <b>t</b>he <b>sa</b>me <b>str</b>eam <b>indepen</b>dently, <b>a</b>nd <b>y</b>ou <b>c</b>an **replay** <b>fr</b>om <b>a</b>ny <b>poi</b>nt. <b>U</b>se <b>i</b>t <b>f</b>or <b>hi</b>gh-<b>vol</b>ume <b>orde</b>red <b>da</b>ta <b>su</b>ch <b>a</b>s <b>clicks</b>treams, IoT <b>telem</b>etry <b>o</b>r <b>finan</b>cial <b>tic</b>ks.

**Delivery guarantees in one paragraph.** <b>Alm</b>ost <b>every</b>thing <b>i</b>n AWS <b>messa</b>ging <b>i</b>s **at-least-once**: <b>a</b> <b>mess</b>age <b>i</b>s <b>nev</b>er <b>lo</b>st, <b>b</b>ut <b>i</b>t <b>c</b>an <b>arr</b>ive <b>twi</b>ce. <b>S</b>o <b>consu</b>mers <b>mu</b>st <b>b</b>e **idempotent**, <b>mean</b>ing <b>proce</b>ssing <b>t</b>he <b>sa</b>me <b>mess</b>age <b>twi</b>ce <b>h</b>as <b>t</b>he <b>sa</b>me <b>eff</b>ect <b>a</b>s <b>proce</b>ssing <b>i</b>t <b>on</b>ce. <b>T</b>he <b>stan</b>dard <b>techn</b>ique: <b>gi</b>ve <b>ea</b>ch <b>opera</b>tion <b>a</b> <b>uni</b>que ID (<b>a</b>n <b>ord</b>er ID, <b>f</b>or <b>exam</b>ple), <b>a</b>nd <b>bef</b>ore <b>act</b>ing, <b>d</b>o <b>a</b> **DynamoDB conditional write** <b>o</b>f <b>th</b>at ID ("<b>ins</b>ert <b>on</b>ly <b>i</b>f <b>i</b>t <b>doe</b>sn't <b>exi</b>st"). <b>I</b>f <b>t</b>he <b>wri</b>te <b>fai</b>ls, <b>y</b>ou've <b>alre</b>ady <b>proce</b>ssed <b>i</b>t, <b>s</b>o <b>sk</b>ip <b>i</b>t. <b>Lam</b>bda <b>Power</b>tools <b>h</b>as <b>a</b>n <b>idempo</b>tency <b>util</b>ity <b>th</b>at <b>do</b>es <b>th</b>is <b>f</b>or <b>y</b>ou. SQS FIFO <b>al</b>so <b>dedupl</b>icates <b>wit</b>hin <b>a</b> 5-<b>min</b>ute <b>win</b>dow.

| <b>Y</b>ou <b>ne</b>ed… | <b>Cho</b>ose |
|---|---|
| <b>A</b> <b>wor</b>ker <b>po</b>ol <b>proce</b>ssing <b>jo</b>bs, <b>hu</b>ge <b>vol</b>ume | SQS <b>stan</b>dard (+ <b>idemp</b>otent <b>consu</b>mers, DLQ) |
| <b>Str</b>ict <b>ord</b>er <b>p</b>er <b>ent</b>ity, <b>n</b>o <b>dupli</b>cates | SQS FIFO, `MessageGroupId` = <b>ent</b>ity ID |
| <b>O</b>ne <b>eve</b>nt → <b>ma</b>ny <b>subscr</b>ibers | SNS (<b>f</b>an-<b>o</b>ut <b>t</b>o SQS <b>que</b>ues) |
| <b>Rou</b>te <b>b</b>y <b>eve</b>nt <b>cont</b>ent, AWS/SaaS <b>eve</b>nts, <b>cro</b>ss-<b>acco</b>unt, <b>rep</b>lay | EventBridge |
| <b>Hi</b>gh-<b>vol</b>ume <b>orde</b>red <b>str</b>eam, <b>mult</b>iple <b>read</b>ers, <b>rep</b>lay | <b>Kine</b>sis <b>Da</b>ta <b>Stre</b>ams / MSK |
| <b>Mul</b>ti-<b>st</b>ep <b>proc</b>ess <b>wi</b>th <b>sta</b>te | <b>St</b>ep <b>Funct</b>ions (<b>bel</b>ow) |

**Exam traps**
- "<b>Proc</b>ess <b>paym</b>ents **in order per account**, <b>n</b>o <b>dupli</b>cates, <b>hi</b>gh <b>vol</b>ume" → **SQS FIFO with message group = account ID (high-throughput mode)**, <b>o</b>r <b>Kine</b>sis <b>wi</b>th <b>acco</b>unt ID <b>a</b>s <b>t</b>he <b>parti</b>tion <b>k</b>ey <b>pl</b>us <b>idempo</b>tency. EventBridge <b>i</b>s <b>wro</b>ng <b>beca</b>use <b>i</b>t <b>h</b>as <b>n</b>o <b>orde</b>ring.
- "<b>Rou</b>te <b>eve</b>nts <b>b</b>y <b>the</b>ir <b>attri</b>butes <b>t</b>o <b>diffe</b>rent <b>tea</b>ms' <b>acco</b>unts" → **EventBridge rules + cross-account event buses**.
- "<b>Mess</b>ages <b>a</b>re <b>proce</b>ssed <b>twi</b>ce" → <b>visib</b>ility <b>time</b>out <b>t</b>oo <b>sho</b>rt, <b>o</b>r <b>t</b>he <b>cons</b>umer <b>i</b>sn't <b>idemp</b>otent.

### Stateless applications: keep state outside the server (skill 1.1.2) `[also: SAA]`

**State** <b>i</b>s <b>a</b>ny <b>da</b>ta <b>th</b>at <b>mu</b>st <b>surv</b>ive <b>betw</b>een <b>requ</b>ests: <b>a</b> <b>log</b>in <b>sess</b>ion, <b>a</b> <b>shop</b>ping <b>ca</b>rt, <b>a</b>n <b>uplo</b>aded <b>fi</b>le. <b>I</b>f <b>th</b>at <b>da</b>ta <b>liv</b>es <b>i</b>n <b>a</b> <b>ser</b>ver's <b>mem</b>ory <b>o</b>r <b>di</b>sk, <b>t</b>he <b>ser</b>ver <b>i</b>s **stateful**, <b>whi</b>ch <b>cau</b>ses <b>prob</b>lems:

- <b>Wh</b>en <b>Au</b>to <b>Scal</b>ing <b>remo</b>ves <b>t</b>he <b>ser</b>ver (*<b>sca</b>le-<b>i</b>n*), <b>use</b>rs <b>o</b>n <b>i</b>t <b>lo</b>se <b>the</b>ir <b>sess</b>ions.
- <b>Y</b>ou <b>c</b>an't <b>fre</b>ely <b>repl</b>ace, <b>pat</b>ch <b>o</b>r <b>mo</b>ve <b>i</b>t.
- <b>A</b> <b>lo</b>ad <b>bala</b>ncer <b>h</b>as <b>t</b>o <b>se</b>nd <b>ea</b>ch <b>us</b>er <b>ba</b>ck <b>t</b>o "<b>the</b>ir" <b>ser</b>ver (*<b>sti</b>cky <b>sess</b>ions*), <b>s</b>o <b>lo</b>ad <b>beco</b>mes <b>une</b>ven.

<b>A</b> **stateless** <b>ser</b>ver <b>kee</b>ps <b>noth</b>ing <b>i</b>t <b>c</b>an't <b>aff</b>ord <b>t</b>o <b>lo</b>se. <b>A</b>ll <b>sta</b>te <b>liv</b>es <b>i</b>n <b>a</b>n <b>exte</b>rnal <b>serv</b>ice:

| <b>Sta</b>te | <b>Whe</b>re <b>t</b>o <b>p</b>ut <b>i</b>t | <b>W</b>hy |
|---|---|---|
| <b>Sess</b>ions, <b>car</b>ts | **DynamoDB** (<b>wi</b>th TTL, <b>t</b>he <b>Ti</b>me <b>T</b>o <b>Li</b>ve <b>attri</b>bute <b>th</b>at <b>au</b>to-<b>dele</b>tes <b>expi</b>red <b>ite</b>ms) <b>o</b>r **ElastiCache** (<b>Val</b>key/<b>Red</b>is) | <b>Dura</b>ble <b>o</b>r <b>s</b>ub-<b>millis</b>econd, <b>sha</b>red <b>b</b>y <b>a</b>ll <b>serv</b>ers |
| <b>Fil</b>es, <b>uplo</b>ads | **S3** (<b>clie</b>nts <b>upl</b>oad <b>dire</b>ctly <b>wi</b>th **presigned URLs**) | <b>Unlim</b>ited, <b>dura</b>ble, <b>che</b>ap |
| <b>Sha</b>red <b>fi</b>le <b>sys</b>tem (<b>leg</b>acy <b>ap</b>ps <b>th</b>at <b>ne</b>ed <b>o</b>ne) | **EFS** | <b>Moun</b>ted <b>b</b>y <b>ma</b>ny <b>serv</b>ers |
| <b>Us</b>er <b>iden</b>tity | <b>A</b> <b>sig</b>ned **JWT** (JSON <b>W</b>eb <b>Tok</b>en) <b>t</b>he <b>cli</b>ent <b>sen</b>ds <b>wi</b>th <b>ea</b>ch <b>requ</b>est | <b>T</b>he <b>ser</b>ver <b>nee</b>ds <b>n</b>o <b>sess</b>ion <b>loo</b>kup <b>a</b>t <b>a</b>ll |

<b>On</b>ce <b>serv</b>ers <b>a</b>re <b>state</b>less <b>y</b>ou <b>c</b>an <b>sca</b>le <b>o</b>ut <b>a</b>nd <b>i</b>n <b>fre</b>ely, <b>u</b>se <b>Sp</b>ot <b>insta</b>nces <b>o</b>r <b>Lam</b>bda, <b>dep</b>loy <b>wi</b>th <b>ze</b>ro <b>down</b>time, <b>a</b>nd <b>fa</b>il <b>ov</b>er <b>betw</b>een <b>Availa</b>bility <b>Zon</b>es <b>o</b>r <b>Regi</b>ons.

**Exam trap:** "<b>Use</b>rs <b>lo</b>se <b>the</b>ir <b>sess</b>ions <b>wh</b>en <b>insta</b>nces <b>sca</b>le <b>i</b>n" → **move sessions to ElastiCache or DynamoDB**. <b>Sti</b>cky <b>sess</b>ions <b>a</b>re <b>t</b>he <b>distr</b>actor: <b>th</b>ey <b>hi</b>de <b>t</b>he <b>prob</b>lem <b>rat</b>her <b>th</b>an <b>fix</b>ing <b>i</b>t.

### Serverless data pipelines (skill 1.1.3) `[also: DEA]`

**What a data pipeline is.** <b>R</b>aw <b>da</b>ta (<b>webs</b>ite <b>cli</b>cks, <b>a</b>pp <b>lo</b>gs, IoT <b>sen</b>sor <b>read</b>ings, <b>sal</b>es <b>reco</b>rds) <b>i</b>s <b>usel</b>ess <b>unt</b>il <b>i</b>t's <b>colle</b>cted, <b>clea</b>ned <b>a</b>nd <b>p</b>ut <b>somew</b>here <b>y</b>ou <b>c</b>an <b>que</b>ry <b>i</b>t. <b>A</b> <b>pipe</b>line <b>mov</b>es <b>da</b>ta <b>thro</b>ugh <b>thr</b>ee <b>sta</b>ges:

```
 Sources            1. INGEST               2. PROCESS                3. STORE / QUERY
 (apps, devices,  → (collect & buffer)    → (clean, transform,      → (S3 data lake, warehouse,
  logs, SaaS)        Kinesis, Firehose,       aggregate)                 search) + SQL engine
                     API GW, AppFlow          Lambda, Flink, Glue,       S3 + Athena, Redshift,
                                              EMR, Step Functions        OpenSearch, DynamoDB
```

**Serverless** <b>he</b>re <b>mea</b>ns <b>y</b>ou <b>nev</b>er <b>pi</b>ck <b>ser</b>ver <b>siz</b>es <b>o</b>r <b>pat</b>ch <b>anyt</b>hing: AWS <b>sca</b>les <b>t</b>he <b>serv</b>ice <b>a</b>nd <b>bil</b>ls <b>p</b>er GB <b>o</b>r <b>p</b>er <b>requ</b>est.

<b>The</b>re <b>a</b>re <b>t</b>wo <b>tim</b>ing <b>sty</b>les:
- **Streaming (real-time)**: <b>ea</b>ch <b>rec</b>ord <b>i</b>s <b>hand</b>led <b>seco</b>nds <b>aft</b>er <b>i</b>t's <b>crea</b>ted (<b>fra</b>ud <b>ale</b>rts, <b>li</b>ve <b>dashb</b>oards).
- **Batch**: <b>da</b>ta <b>pil</b>es <b>u</b>p <b>a</b>nd <b>i</b>s <b>proce</b>ssed <b>o</b>n <b>a</b> <b>sche</b>dule (<b>nigh</b>tly <b>repo</b>rts).

#### Stage 1: Ingest (getting the data in)

**Amazon Kinesis Data Streams (KDS): a real-time buffer you read yourself.**

*<b>H</b>ow <b>i</b>t <b>wor</b>ks:*
- <b>A</b> **stream** <b>i</b>s <b>ma</b>de <b>o</b>f **shards**. <b>Ea</b>ch <b>sha</b>rd <b>i</b>s <b>a</b>n <b>orde</b>red <b>l</b>og <b>th</b>at <b>acce</b>pts <b>u</b>p <b>t</b>o **1 MB/s or 1,000 records/s in**, <b>a</b>nd <b>ser</b>ves **2 MB/s out**.
- <b>A</b> <b>prod</b>ucer (<b>yo</b>ur <b>a</b>pp, <b>t</b>he <b>Kine</b>sis <b>Age</b>nt, <b>o</b>r <b>t</b>he KPL, <b>t</b>he <b>Kine</b>sis <b>Prod</b>ucer <b>Libr</b>ary) <b>cal</b>ls `PutRecord` <b>wi</b>th <b>a</b> **data blob** <b>a</b>nd <b>a</b> **partition key** (<b>f</b>or <b>exam</b>ple <b>t</b>he <b>us</b>er ID). <b>Kine</b>sis <b>has</b>hes <b>t</b>he <b>parti</b>tion <b>k</b>ey <b>t</b>o <b>cho</b>ose <b>a</b> <b>sha</b>rd, <b>s</b>o **all records with the same key land on the same shard, in order**.
- <b>Ea</b>ch <b>rec</b>ord <b>ge</b>ts <b>a</b> **sequence number** <b>a</b>nd <b>i</b>s **kept for the retention period** (24 <b>hou</b>rs <b>b</b>y <b>defa</b>ult, <b>u</b>p <b>t</b>o 365 <b>da</b>ys). <b>Read</b>ing <b>do</b>es *<b>n</b>ot* <b>del</b>ete <b>i</b>t. <b>Th</b>is <b>i</b>s <b>t</b>he <b>b</b>ig <b>diffe</b>rence <b>fr</b>om SQS.
- **Consumers** (<b>Lam</b>bda, <b>Fli</b>nk, <b>t</b>he KCL, <b>t</b>he <b>Kine</b>sis <b>Cli</b>ent <b>Libr</b>ary, <b>o</b>r <b>Fire</b>hose) <b>re</b>ad <b>ea</b>ch <b>sha</b>rd <b>fr</b>om <b>a</b> <b>posi</b>tion <b>th</b>ey <b>tra</b>ck <b>thems</b>elves (<b>a</b> *<b>check</b>point*). <b>Seve</b>ral <b>diffe</b>rent <b>consu</b>mers <b>c</b>an <b>re</b>ad <b>t</b>he <b>sa</b>me <b>da</b>ta <b>indepen</b>dently, <b>a</b>nd <b>a</b>ny <b>o</b>f <b>th</b>em <b>c</b>an <b>rew</b>ind <b>a</b>nd **replay**.
- <b>Norm</b>ally <b>a</b>ll <b>consu</b>mers <b>o</b>f <b>a</b> <b>sha</b>rd <b>sha</b>re <b>i</b>ts 2 MB/<b>s</b>. **Enhanced fan-out** <b>giv</b>es <b>ea</b>ch <b>regis</b>tered <b>cons</b>umer <b>i</b>ts <b>o</b>wn <b>dedic</b>ated 2 MB/<b>s</b> <b>p</b>er <b>sha</b>rd, <b>pus</b>hed <b>t</b>o <b>i</b>t <b>wi</b>th <b>abo</b>ut 70 <b>m</b>s <b>late</b>ncy.
- **Capacity modes**: *<b>provis</b>ioned* (<b>y</b>ou <b>cho</b>ose <b>t</b>he <b>sha</b>rd <b>cou</b>nt <b>a</b>nd <b>spl</b>it <b>o</b>r <b>mer</b>ge <b>sha</b>rds <b>t</b>o <b>res</b>ize) <b>o</b>r **on-demand** (AWS <b>ad</b>ds <b>sha</b>rds <b>automat</b>ically <b>a</b>nd <b>y</b>ou <b>p</b>ay <b>p</b>er GB; <b>be</b>st <b>wh</b>en <b>traf</b>fic <b>i</b>s <b>unpredi</b>ctable).
- <b>A</b> **hot shard** <b>happ</b>ens <b>wh</b>en <b>o</b>ne <b>parti</b>tion <b>k</b>ey <b>ge</b>ts <b>mo</b>st <b>o</b>f <b>t</b>he <b>traf</b>fic. <b>F</b>ix <b>i</b>t <b>wi</b>th <b>a</b> <b>bet</b>ter-<b>distri</b>buted <b>k</b>ey (<b>a</b>dd <b>a</b> <b>ran</b>dom <b>suf</b>fix, <b>f</b>or <b>exam</b>ple).

*<b>Pi</b>ck <b>i</b>t <b>wh</b>en:* <b>y</b>ou <b>ne</b>ed <b>re</b>al-<b>ti</b>me, <b>orde</b>red-<b>p</b>er-<b>k</b>ey <b>da</b>ta <b>th</b>at **several consumers** <b>re</b>ad, <b>o</b>r <b>t</b>he <b>abil</b>ity <b>t</b>o **replay**.

**Amazon Data Firehose: a delivery truck that drops data into storage.**

*<b>H</b>ow <b>i</b>t <b>wor</b>ks:*
- <b>Fire</b>hose <b>i</b>s **fully managed**: <b>n</b>o <b>sha</b>rds, <b>n</b>o <b>consu</b>mers <b>t</b>o <b>wri</b>te. <b>Y</b>ou <b>cre</b>ate <b>a</b> *<b>Fire</b>hose <b>str</b>eam* <b>wi</b>th <b>a</b> **source** <b>a</b>nd <b>a</b> **destination**.
- **Sources**: <b>dir</b>ect `PutRecord` <b>fr</b>om <b>ap</b>ps, <b>a</b> <b>Kine</b>sis <b>Da</b>ta <b>Str</b>eam, MSK, CloudWatch <b>Lo</b>gs, EventBridge, IoT.
- **Destinations**: **S3**, **Redshift** (<b>Fire</b>hose <b>wri</b>tes <b>t</b>o S3 <b>a</b>nd <b>th</b>en <b>ru</b>ns `COPY` <b>in</b>to <b>Reds</b>hift), **OpenSearch**, **Splunk**, **Apache Iceberg tables**, <b>Snowf</b>lake, HTTP <b>endpo</b>ints, <b>a</b>nd <b>seve</b>ral <b>observa</b>bility <b>vend</b>ors.
- **Buffering**: <b>Fire</b>hose <b>coll</b>ects <b>reco</b>rds <b>a</b>nd <b>wri</b>tes <b>th</b>em <b>o</b>ut <b>wh</b>en <b>a</b> **size** (<b>f</b>or <b>exam</b>ple 64 MB) <b>o</b>r **time** (<b>f</b>or <b>exam</b>ple 60 <b>s</b>) <b>thres</b>hold <b>i</b>s <b>reac</b>hed, <b>which</b>ever <b>com</b>es <b>fir</b>st. <b>Th</b>at <b>mak</b>es <b>i</b>t **near real-time** (<b>seco</b>nds <b>t</b>o <b>minu</b>tes), <b>n</b>ot <b>inst</b>ant.
- <b>O</b>n <b>t</b>he <b>w</b>ay, <b>i</b>t <b>c</b>an:
  - **transform** <b>ea</b>ch <b>bat</b>ch <b>wi</b>th <b>a</b> **Lambda** <b>func</b>tion (<b>par</b>se, <b>cle</b>an, <b>ma</b>sk <b>fie</b>lds),
  - **convert JSON to Parquet or ORC** <b>usi</b>ng <b>a</b> <b>sch</b>ema <b>fr</b>om <b>t</b>he <b>Gl</b>ue <b>Da</b>ta <b>Cata</b>log,
  - **dynamically partition** <b>out</b>put <b>b</b>y <b>fie</b>lds <b>ins</b>ide <b>t</b>he <b>rec</b>ord (<b>f</b>or <b>exam</b>ple `s3://bucket/year=2026/month=12/customer=42/`),
  - <b>comp</b>ress (GZIP, <b>Sna</b>ppy) <b>a</b>nd <b>encr</b>ypt.
- <b>Reco</b>rds <b>th</b>at <b>fa</b>il <b>deli</b>very <b>o</b>r <b>transfo</b>rmation <b>g</b>o <b>t</b>o <b>a</b>n S3 **error prefix** <b>s</b>o <b>noth</b>ing <b>i</b>s <b>sile</b>ntly <b>lo</b>st.

*<b>W</b>hy <b>Parq</b>uet <b>matt</b>ers.* JSON <b>sto</b>res <b>eve</b>ry <b>fie</b>ld <b>o</b>f <b>eve</b>ry <b>rec</b>ord <b>a</b>s <b>te</b>xt. **Parquet** <b>i</b>s **columnar**: <b>i</b>t <b>sto</b>res <b>ea</b>ch <b>col</b>umn <b>toge</b>ther <b>a</b>nd <b>compr</b>essed. <b>A</b> <b>que</b>ry <b>th</b>at <b>nee</b>ds 3 <b>o</b>f 50 <b>colu</b>mns <b>rea</b>ds <b>on</b>ly <b>tho</b>se 3, <b>s</b>o <b>quer</b>ies <b>a</b>re **faster** <b>a</b>nd **much cheaper** (<b>Ath</b>ena <b>char</b>ges <b>p</b>er <b>by</b>te <b>scan</b>ned). <b>Comb</b>ine <b>th</b>at <b>wi</b>th <b>partit</b>ioning <b>b</b>y <b>da</b>te <b>a</b>nd <b>quer</b>ies <b>on</b>ly <b>tou</b>ch <b>t</b>he <b>fold</b>ers <b>th</b>ey <b>ne</b>ed.

*<b>Pi</b>ck <b>i</b>t <b>wh</b>en:* <b>y</b>ou <b>wa</b>nt <b>da</b>ta **landed in S3, Redshift, OpenSearch or Splunk with zero code**, <b>a</b>nd <b>a</b> <b>del</b>ay <b>o</b>f <b>a</b> <b>min</b>ute <b>i</b>s <b>fi</b>ne.

> **KDS vs Firehose**: KDS = <b>re</b>al-<b>ti</b>me, <b>y</b>ou <b>wri</b>te <b>consu</b>mers, <b>rep</b>lay <b>poss</b>ible, <b>mult</b>iple <b>read</b>ers. <b>Fire</b>hose = <b>ne</b>ar <b>re</b>al-<b>ti</b>me, <b>n</b>o <b>co</b>de, <b>deli</b>vers <b>t</b>o <b>a</b> <b>destin</b>ation, **no replay** <b>a</b>nd <b>n</b>o <b>stor</b>age <b>o</b>f <b>i</b>ts <b>o</b>wn. <b>A</b> <b>com</b>mon <b>combin</b>ation <b>i</b>s **KDS → Firehose → S3**: <b>re</b>al-<b>ti</b>me <b>consu</b>mers <b>re</b>ad KDS, <b>whi</b>le <b>Fire</b>hose <b>arch</b>ives <b>t</b>he <b>sa</b>me <b>str</b>eam <b>t</b>o S3.

**Amazon MSK (Managed Streaming for Apache Kafka) / MSK Serverless.**
<b>Kaf</b>ka <b>i</b>s <b>t</b>he <b>op</b>en-<b>sou</b>rce <b>equiv</b>alent <b>o</b>f <b>Kine</b>sis: *<b>top</b>ics* <b>spl</b>it <b>in</b>to *<b>parti</b>tions*, <b>wi</b>th <b>reco</b>rds <b>key</b>ed <b>a</b>nd <b>orde</b>red <b>p</b>er <b>parti</b>tion <b>a</b>nd <b>reta</b>ined <b>f</b>or <b>rep</b>lay. MSK <b>ru</b>ns <b>Kaf</b>ka <b>brok</b>ers <b>f</b>or <b>y</b>ou. **MSK Serverless** <b>remo</b>ves <b>bro</b>ker <b>siz</b>ing <b>enti</b>rely. **MSK Connect** <b>ru</b>ns <b>Kaf</b>ka <b>Conn</b>ect <b>plug</b>ins <b>th</b>at <b>mo</b>ve <b>da</b>ta <b>i</b>n <b>a</b>nd <b>o</b>ut (<b>datab</b>ases, S3). *<b>Pi</b>ck <b>i</b>t <b>wh</b>en:* <b>t</b>he <b>comp</b>any <b>alre</b>ady <b>us</b>es <b>Kaf</b>ka (<b>exis</b>ting <b>produ</b>cers, <b>consu</b>mers <b>a</b>nd <b>tool</b>ing) <b>o</b>r <b>nee</b>ds <b>Kaf</b>ka-<b>spec</b>ific <b>feat</b>ures.

**API Gateway → Kinesis or SQS (no Lambda in between).**
API <b>Gate</b>way <b>c</b>an <b>ca</b>ll <b>Kine</b>sis `PutRecord` <b>o</b>r SQS `SendMessage` **directly** <b>thro</b>ugh <b>a</b>n *AWS <b>serv</b>ice <b>integr</b>ation*. <b>A</b> **mapping template** <b>resh</b>apes <b>t</b>he HTTP <b>bo</b>dy <b>in</b>to <b>t</b>he API <b>ca</b>ll. <b>Exte</b>rnal <b>clie</b>nts (<b>mob</b>ile <b>ap</b>ps, <b>part</b>ners) <b>g</b>et <b>a</b> <b>sec</b>ure HTTPS <b>endp</b>oint <b>wi</b>th <b>au</b>th <b>a</b>nd <b>throt</b>tling, <b>a</b>nd <b>y</b>ou <b>sk</b>ip <b>a</b> <b>Lam</b>bda <b>h</b>op: <b>chea</b>per, <b>a</b>nd <b>i</b>t <b>doe</b>sn't <b>cou</b>nt <b>agai</b>nst <b>Lam</b>bda <b>concur</b>rency.

**S3 uploads as a source.** <b>Fil</b>es <b>drop</b>ped <b>i</b>n S3 (CSV <b>expo</b>rts, <b>ima</b>ges) <b>trig</b>ger **S3 Event Notifications** <b>t</b>o <b>Lam</b>bda, SQS <b>o</b>r SNS, <b>o</b>r <b>g</b>o <b>thro</b>ugh **EventBridge**, <b>t</b>o <b>sta</b>rt <b>proce</b>ssing.

**Amazon EventBridge** <b>a</b>s <b>a</b> <b>sou</b>rce: AWS <b>serv</b>ice <b>eve</b>nts <b>o</b>r SaaS <b>part</b>ner <b>eve</b>nts <b>rou</b>ted <b>b</b>y <b>rul</b>es <b>in</b>to <b>Fire</b>hose, <b>St</b>ep <b>Funct</b>ions <b>o</b>r <b>Lam</b>bda.

**Amazon AppFlow: pull data from SaaS apps.**
<b>A</b> <b>mana</b>ged <b>conne</b>ctor <b>serv</b>ice: <b>cho</b>ose <b>a</b> <b>sou</b>rce (**Salesforce, SAP, Slack, Zendesk, ServiceNow, Google Analytics**…), <b>a</b> <b>destin</b>ation (S3, <b>Reds</b>hift, <b>ba</b>ck <b>t</b>o SaaS), <b>a</b>nd <b>a</b> <b>trig</b>ger (**on a schedule**, **on an event** <b>i</b>n <b>t</b>he SaaS <b>a</b>pp, <b>o</b>r **on demand**). <b>I</b>t <b>c</b>an <b>fil</b>ter, <b>ma</b>sk <b>a</b>nd <b>vali</b>date <b>fie</b>lds, <b>a</b>nd <b>c</b>an <b>u</b>se PrivateLink <b>wi</b>th <b>suppo</b>rted SaaS <b>s</b>o <b>da</b>ta <b>nev</b>er <b>cros</b>ses <b>t</b>he <b>pub</b>lic <b>inte</b>rnet. <b>N</b>o <b>co</b>de.

#### Stage 2: Process (transforming the data)

**AWS Lambda: light, per-event processing.**
- <b>Lam</b>bda <b>rea</b>ds <b>fr</b>om <b>Kine</b>sis, DynamoDB <b>Stre</b>ams, SQS <b>a</b>nd MSK <b>thro</b>ugh <b>a</b>n **event source mapping (ESM)**. <b>Lam</b>bda <b>pol</b>ls <b>t</b>he <b>sou</b>rce <b>a</b>nd <b>invo</b>kes <b>yo</b>ur <b>func</b>tion <b>wi</b>th <b>a</b> **batch** <b>o</b>f <b>reco</b>rds.
- <b>F</b>or <b>stre</b>ams, <b>Lam</b>bda <b>proce</b>sses **one batch per shard at a time, in order**. **Parallelization factor** (<b>u</b>p <b>t</b>o 10) <b>ru</b>ns <b>seve</b>ral <b>batc</b>hes <b>p</b>er <b>sha</b>rd <b>concur</b>rently <b>whi</b>le <b>sti</b>ll <b>keep</b>ing <b>ord</b>er <b>p</b>er <b>parti</b>tion <b>k</b>ey.
- **Error handling**: <b>b</b>y <b>defa</b>ult, <b>a</b> <b>fail</b>ing <b>bat</b>ch <b>i</b>s <b>retr</b>ied <b>unt</b>il <b>i</b>t <b>succ</b>eeds <b>o</b>r <b>expi</b>res, <b>whi</b>ch **blocks the shard**. <b>Avo</b>id <b>th</b>at <b>wi</b>th **bisect batch on error** (<b>spl</b>it <b>t</b>he <b>bat</b>ch <b>t</b>o <b>fi</b>nd <b>t</b>he <b>b</b>ad <b>rec</b>ord), **maximum retry attempts**, **maximum record age**, <b>a</b>n **on-failure destination** (SQS/SNS) <b>f</b>or <b>reco</b>rds <b>th</b>at <b>c</b>an't <b>b</b>e <b>proce</b>ssed, <b>o</b>r **partial batch responses** (<b>rep</b>ort <b>on</b>ly <b>t</b>he <b>fai</b>led <b>rec</b>ord IDs).
- **Tumbling windows**: <b>Lam</b>bda <b>c</b>an <b>ke</b>ep <b>sta</b>te <b>acr</b>oss <b>invoca</b>tions <b>f</b>or <b>a</b> <b>fix</b>ed <b>win</b>dow <b>o</b>f <b>u</b>p <b>t</b>o 15 <b>minu</b>tes (<b>f</b>or <b>exam</b>ple "<b>cou</b>nt <b>p</b>er <b>min</b>ute") <b>o</b>n <b>Kine</b>sis <b>a</b>nd DynamoDB <b>Stre</b>ams.
- <b>Lim</b>its <b>t</b>o <b>reme</b>mber: **15-minute maximum run time**, <b>u</b>p <b>t</b>o 10 GB <b>mem</b>ory. <b>N</b>ot <b>f</b>or <b>hea</b>vy <b>joi</b>ns <b>o</b>r <b>hu</b>ge <b>fil</b>es.

**Amazon Managed Service for Apache Flink: real-time analytics with memory.**
- <b>Fli</b>nk <b>ru</b>ns <b>contin</b>uously <b>o</b>n <b>a</b> <b>str</b>eam <b>a</b>nd <b>kee</b>ps **state**: <b>runn</b>ing <b>tot</b>als, <b>slid</b>ing <b>wind</b>ows ("<b>aver</b>age <b>ov</b>er <b>t</b>he <b>la</b>st 5 <b>minu</b>tes, <b>upda</b>ted <b>eve</b>ry 10 <b>seco</b>nds"), <b>joi</b>ns <b>betw</b>een <b>t</b>wo <b>stre</b>ams, <b>patt</b>ern <b>detec</b>tion ("3 <b>fai</b>led <b>log</b>ins <b>th</b>en <b>a</b> <b>succ</b>ess").
- <b>Y</b>ou <b>wri</b>te <b>i</b>t <b>i</b>n **SQL, Java, Python or Scala**. AWS <b>ru</b>ns <b>t</b>he <b>clus</b>ter, <b>sca</b>les <b>i</b>t, <b>a</b>nd <b>tak</b>es **snapshots** <b>s</b>o <b>t</b>he <b>j</b>ob <b>resu</b>mes <b>with</b>out <b>los</b>ing <b>sta</b>te <b>aft</b>er <b>a</b> <b>fail</b>ure.
- *<b>Pi</b>ck <b>i</b>t <b>wh</b>en:* <b>str</b>eam <b>proce</b>ssing <b>nee</b>ds **windows, aggregations or joins**, <b>whi</b>ch <b>i</b>s <b>mo</b>re <b>th</b>an <b>Lam</b>bda <b>i</b>s <b>bui</b>lt <b>f</b>or.

**AWS Glue: serverless Spark ETL plus a catalog.**
- **ETL jobs** <b>r</b>un <b>Apa</b>che <b>Spa</b>rk (<b>o</b>r <b>pla</b>in <b>Pyt</b>hon <b>she</b>ll) <b>with</b>out <b>a</b> <b>clus</b>ter. <b>Y</b>ou <b>p</b>ay <b>p</b>er **DPU-hour** (DPU, <b>Da</b>ta <b>Proce</b>ssing <b>Un</b>it, <b>i</b>s <b>a</b> <b>sli</b>ce <b>o</b>f CPU <b>a</b>nd <b>mem</b>ory). <b>Typi</b>cal <b>jo</b>bs <b>re</b>ad <b>r</b>aw CSV/JSON <b>fr</b>om S3, <b>cle</b>an <b>a</b>nd <b>jo</b>in <b>i</b>t, <b>a</b>nd <b>wri</b>te <b>partit</b>ioned <b>Parq</b>uet <b>o</b>r <b>Iceb</b>erg.
- **Glue Studio** <b>bui</b>lds <b>jo</b>bs <b>visu</b>ally. **Job bookmarks** <b>reme</b>mber <b>wh</b>at <b>w</b>as <b>alre</b>ady <b>proce</b>ssed <b>s</b>o <b>t</b>he <b>ne</b>xt <b>r</b>un <b>on</b>ly <b>hand</b>les <b>n</b>ew <b>fil</b>es.
- **Streaming ETL**: <b>Gl</b>ue <b>jo</b>bs <b>th</b>at <b>re</b>ad <b>contin</b>uously <b>fr</b>om <b>Kine</b>sis <b>o</b>r <b>Kaf</b>ka.
- **Crawlers** <b>sc</b>an <b>fil</b>es <b>i</b>n S3 (<b>o</b>r <b>datab</b>ases), **infer the schema** (<b>col</b>umn <b>nam</b>es <b>a</b>nd <b>typ</b>es) <b>a</b>nd <b>parti</b>tions, <b>a</b>nd <b>cre</b>ate <b>o</b>r <b>upd</b>ate <b>tab</b>les <b>i</b>n <b>t</b>he **Glue Data Catalog**, <b>t</b>he <b>cent</b>ral "<b>tab</b>le <b>o</b>f <b>cont</b>ents" <b>th</b>at <b>Ath</b>ena, <b>Reds</b>hift <b>Spec</b>trum <b>a</b>nd EMR <b>a</b>ll <b>u</b>se <b>t</b>o <b>under</b>stand <b>yo</b>ur <b>fil</b>es.
- **Glue Data Quality** <b>ru</b>ns <b>rul</b>es ("`order_id` <b>i</b>s <b>nev</b>er <b>nu</b>ll", "<b>r</b>ow <b>cou</b>nt > 0") <b>a</b>nd <b>c</b>an <b>st</b>op <b>b</b>ad <b>da</b>ta <b>fr</b>om <b>mov</b>ing <b>o</b>n.
- **Glue workflows / triggers** <b>cha</b>in <b>craw</b>lers <b>a</b>nd <b>jo</b>bs.

**Amazon EMR Serverless: big open-source jobs without a cluster.**
<b>Sub</b>mit <b>Spa</b>rk <b>o</b>r <b>Hi</b>ve <b>jo</b>bs. EMR <b>Serve</b>rless <b>provi</b>sions <b>work</b>ers, <b>ru</b>ns <b>t</b>he <b>j</b>ob <b>a</b>nd <b>rele</b>ases <b>th</b>em, <b>s</b>o <b>y</b>ou <b>p</b>ay <b>on</b>ly <b>whi</b>le <b>i</b>t <b>ru</b>ns. <b>Cho</b>ose <b>i</b>t <b>ov</b>er <b>Gl</b>ue <b>wh</b>en <b>y</b>ou <b>ne</b>ed <b>spec</b>ific <b>op</b>en-<b>sou</b>rce <b>vers</b>ions <b>o</b>r <b>tun</b>ing, <b>o</b>r <b>a</b>re <b>migra</b>ting <b>exis</b>ting <b>Spa</b>rk/<b>Had</b>oop <b>co</b>de.

**Step Functions Distributed Map: massive parallel fan-out.**
<b>Poi</b>nt <b>i</b>t <b>a</b>t <b>a</b>n S3 <b>pre</b>fix (<b>o</b>r <b>a</b> CSV/JSON <b>mani</b>fest) <b>wi</b>th **millions of objects**. <b>I</b>t <b>spl</b>its <b>t</b>he <b>li</b>st <b>in</b>to <b>batc</b>hes <b>a</b>nd <b>ru</b>ns <b>a</b> <b>chi</b>ld <b>work</b>flow (<b>oft</b>en <b>a</b> <b>Lam</b>bda) <b>p</b>er <b>bat</b>ch, **up to 10,000 in parallel**, <b>wi</b>th <b>retr</b>ies, <b>fail</b>ure <b>toler</b>ance <b>a</b>nd <b>a</b> <b>summ</b>ary <b>o</b>f <b>resu</b>lts <b>writ</b>ten <b>t</b>o S3. <b>U</b>se <b>i</b>t <b>f</b>or <b>jo</b>bs <b>li</b>ke "<b>r</b>e-<b>proc</b>ess 5 <b>mill</b>ion <b>ima</b>ges" <b>o</b>r "<b>vali</b>date 100,000 <b>fil</b>es".

#### Stage 3: Store and query

**Amazon S3 as the data lake.**
<b>Sto</b>re <b>every</b>thing <b>a</b>s <b>fil</b>es, <b>organ</b>ized <b>b</b>y **zones** (<b>r</b>aw → <b>clea</b>ned → <b>cura</b>ted), <b>i</b>n **Parquet** <b>o</b>r **Apache Iceberg** <b>for</b>mat, <b>a</b>nd **partitioned** <b>b</b>y <b>com</b>mon <b>filt</b>ers (<b>da</b>te, <b>reg</b>ion). S3 <b>i</b>s <b>che</b>ap, <b>unlim</b>ited <b>a</b>nd <b>dura</b>ble, <b>a</b>nd <b>ma</b>ny <b>engi</b>nes <b>c</b>an <b>re</b>ad <b>t</b>he <b>sa</b>me <b>fil</b>es.

**Amazon Athena: SQL directly on S3 files.**
- <b>The</b>re's <b>n</b>o <b>data</b>base <b>t</b>o <b>lo</b>ad. <b>Ath</b>ena <b>rea</b>ds <b>t</b>he <b>fil</b>es <b>i</b>n <b>pla</b>ce, <b>usi</b>ng <b>tab</b>le <b>defini</b>tions <b>fr</b>om <b>t</b>he **Glue Data Catalog**.
- **Pricing: per TB scanned** (<b>aro</b>und $5/TB). <b>Th</b>at's <b>w</b>hy <b>Parq</b>uet, <b>compre</b>ssion <b>a</b>nd <b>parti</b>tions <b>mat</b>ter <b>s</b>o <b>mu</b>ch: <b>th</b>ey <b>red</b>uce <b>t</b>he <b>byt</b>es <b>scan</b>ned, <b>somet</b>imes <b>b</b>y 90% <b>o</b>r <b>mo</b>re. **Partition projection** <b>avo</b>ids <b>sl</b>ow <b>parti</b>tion <b>look</b>ups <b>f</b>or <b>hig</b>hly <b>partit</b>ioned <b>tab</b>les.
- **CTAS** (`CREATE TABLE AS SELECT`) <b>ru</b>ns <b>a</b> <b>que</b>ry <b>a</b>nd <b>wri</b>tes <b>t</b>he <b>res</b>ult <b>a</b>s <b>a</b> **new table in Parquet**. <b>A</b> <b>com</b>mon <b>tri</b>ck <b>t</b>o <b>conv</b>ert <b>r</b>aw <b>da</b>ta <b>chea</b>ply.
- **Federated query**: <b>conne</b>ctors (<b>runn</b>ing <b>i</b>n <b>Lam</b>bda) <b>l</b>et <b>o</b>ne SQL <b>que</b>ry <b>jo</b>in S3 <b>da</b>ta <b>wi</b>th DynamoDB, RDS, <b>Reds</b>hift <b>o</b>r <b>o</b>n-<b>pr</b>em <b>datab</b>ases.
- **Workgroups** <b>sepa</b>rate <b>tea</b>ms <b>a</b>nd <b>enfo</b>rce <b>p</b>er-<b>que</b>ry <b>da</b>ta-<b>scan</b>ned <b>lim</b>its <b>f</b>or <b>co</b>st <b>cont</b>rol.

**Amazon Redshift Serverless**: <b>a</b> <b>da</b>ta <b>wareh</b>ouse <b>f</b>or <b>hea</b>vy, <b>repe</b>ated BI <b>quer</b>ies <b>ov</b>er <b>struc</b>tured <b>da</b>ta, <b>wi</b>th <b>n</b>o <b>clus</b>ter <b>t</b>o <b>si</b>ze. (<b>Reds</b>hift <b>i</b>s <b>cove</b>red <b>ful</b>ly <b>i</b>n <b>Ta</b>sk 1.5.)

**Amazon OpenSearch Serverless**: <b>fu</b>ll-<b>te</b>xt <b>sea</b>rch <b>a</b>nd <b>l</b>og <b>analy</b>tics (<b>sea</b>rch <b>box</b>es, <b>l</b>og <b>explor</b>ation <b>dashb</b>oards).

**DynamoDB**: <b>wh</b>en <b>t</b>he *<b>out</b>put* <b>o</b>f <b>t</b>he <b>pipe</b>line <b>i</b>s <b>loo</b>ked <b>u</b>p <b>b</b>y <b>k</b>ey <b>b</b>y <b>a</b>n <b>applic</b>ation (<b>a</b> "<b>lat</b>est <b>sco</b>re <b>p</b>er <b>us</b>er" <b>tab</b>le, <b>f</b>or <b>exam</b>ple).

#### Putting it together

| <b>Requir</b>ement | <b>Pipe</b>line |
|---|---|
| <b>Clicks</b>tream <b>t</b>o S3 <b>a</b>s <b>Parq</b>uet, SQL <b>quer</b>ies, <b>n</b>o <b>serv</b>ers | **Firehose (Parquet conversion + dynamic partitioning) → S3 → Glue Data Catalog → Athena** |
| <b>Re</b>al-<b>ti</b>me <b>fra</b>ud <b>detec</b>tion <b>o</b>n <b>transa</b>ctions | **KDS → Managed Flink** (<b>wind</b>ows/<b>patt</b>erns) → <b>ale</b>rts <b>v</b>ia SNS/EventBridge |
| <b>Sa</b>me <b>str</b>eam <b>nee</b>ds <b>re</b>al-<b>ti</b>me <b>proce</b>ssing *<b>a</b>nd* <b>archi</b>ving | **KDS** <b>wi</b>th <b>a</b> <b>Lam</b>bda/<b>Fli</b>nk <b>cons</b>umer **+ Firehose → S3** |
| <b>Nigh</b>tly CSV <b>fil</b>es <b>fr</b>om <b>o</b>n-<b>pr</b>em <b>clea</b>ned <b>in</b>to <b>a</b> <b>la</b>ke | S3 <b>upl</b>oad → **Glue job** (<b>sched</b>uled <b>o</b>r <b>trigg</b>ered) → <b>Parq</b>uet/<b>Iceb</b>erg → <b>Ath</b>ena |
| <b>Dai</b>ly <b>Sales</b>force <b>exp</b>ort <b>t</b>o <b>t</b>he <b>la</b>ke | **AppFlow (scheduled) → S3** |
| <b>R</b>e-<b>proc</b>ess 5 <b>mill</b>ion S3 <b>obje</b>cts | **Step Functions Distributed Map** |

**Exam traps**
- "<b>Low</b>est <b>operat</b>ional <b>over</b>head <b>t</b>o <b>la</b>nd <b>strea</b>ming <b>da</b>ta <b>i</b>n S3/<b>Reds</b>hift/OpenSearch" → **Firehose**, <b>n</b>ot KDS <b>wi</b>th <b>cus</b>tom <b>consu</b>mers.
- "<b>Mult</b>iple <b>applic</b>ations <b>mu</b>st <b>re</b>ad <b>t</b>he <b>sa</b>me <b>str</b>eam, <b>wi</b>th <b>rep</b>lay" → **KDS** (<b>Fire</b>hose <b>c</b>an't <b>rep</b>lay <b>o</b>r <b>ser</b>ve <b>mult</b>iple <b>read</b>ers).
- "<b>Ath</b>ena <b>quer</b>ies <b>a</b>re <b>sl</b>ow <b>a</b>nd <b>expen</b>sive" → **convert to Parquet, partition, compress** (CTAS <b>o</b>r <b>Fire</b>hose <b>conve</b>rsion).
- "<b>Wind</b>owed <b>aggreg</b>ation / <b>joi</b>ns <b>o</b>n <b>a</b> <b>str</b>eam" → **Managed Flink**, <b>n</b>ot <b>Lam</b>bda.
- "<b>Lam</b>bda <b>str</b>eam <b>proce</b>ssing <b>i</b>s <b>stu</b>ck <b>o</b>n <b>a</b> <b>b</b>ad <b>rec</b>ord" → **bisect on error + on-failure destination / max retries**.

### Durable multi-step workflows (skill 1.1.4) `[also: DVA]`

**The problem.** <b>A</b> <b>busi</b>ness <b>proc</b>ess <b>su</b>ch <b>a</b>s "<b>ta</b>ke <b>paym</b>ent → <b>rese</b>rve <b>sto</b>ck → <b>bo</b>ok <b>ship</b>ping" <b>h</b>as <b>seve</b>ral <b>ste</b>ps, <b>a</b>ny <b>o</b>f <b>whi</b>ch <b>c</b>an <b>fa</b>il, <b>a</b>nd <b>so</b>me <b>ta</b>ke <b>hou</b>rs <b>o</b>r <b>da</b>ys (<b>wait</b>ing <b>f</b>or <b>a</b> <b>hum</b>an <b>appr</b>oval, <b>f</b>or <b>exam</b>ple). <b>Chai</b>ning <b>Lamb</b>das <b>b</b>y <b>ha</b>nd <b>lea</b>ves <b>y</b>ou <b>writ</b>ing <b>retr</b>ies, <b>time</b>outs <b>a</b>nd <b>trac</b>king <b>your</b>self. <b>A</b> <b>work</b>flow <b>th</b>at **saves its progress** <b>aft</b>er <b>eve</b>ry <b>st</b>ep <b>a</b>nd <b>resu</b>mes <b>whe</b>re <b>i</b>t <b>le</b>ft <b>o</b>ff <b>aft</b>er <b>a</b> <b>fail</b>ure <b>i</b>s <b>cal</b>led **durable execution**.

**AWS Step Functions** <b>i</b>s <b>a</b> <b>mana</b>ged <b>sta</b>te <b>mach</b>ine. <b>Y</b>ou <b>dr</b>aw (<b>o</b>r <b>wri</b>te <b>i</b>n JSON) <b>t</b>he <b>ste</b>ps, <b>a</b>nd <b>St</b>ep <b>Funct</b>ions <b>ru</b>ns <b>th</b>em, <b>reco</b>rds <b>eve</b>ry <b>trans</b>ition <b>a</b>nd <b>hand</b>les <b>err</b>ors.

- **Standard workflows**: <b>r</b>un <b>u</b>p <b>t</b>o **1 year**, **exactly-once** <b>st</b>ep <b>execu</b>tion, <b>fu</b>ll <b>vis</b>ual <b>execu</b>tion <b>hist</b>ory (<b>audit</b>able). <b>U</b>se <b>f</b>or <b>busi</b>ness <b>proce</b>sses, <b>appro</b>vals <b>a</b>nd <b>anyt</b>hing <b>lo</b>ng.
- **Express workflows**: <b>r</b>un <b>u</b>p <b>t</b>o **5 minutes**, <b>a</b>t-<b>lea</b>st-<b>on</b>ce, <b>ve</b>ry <b>hi</b>gh <b>vol</b>ume <b>a</b>nd <b>che</b>ap. <b>U</b>se <b>f</b>or <b>hi</b>gh-<b>ra</b>te <b>eve</b>nt <b>proce</b>ssing.

<b>K</b>ey <b>feat</b>ures:
- **Retry/Catch** <b>o</b>n <b>eve</b>ry <b>st</b>ep (<b>wi</b>th <b>back</b>off).
- **Parallel** <b>a</b>nd **Map** <b>sta</b>tes; **Distributed Map** <b>f</b>or <b>hu</b>ge <b>f</b>an-<b>ou</b>ts.
- **`.waitForTaskToken`**: <b>t</b>he <b>work</b>flow <b>pau</b>ses <b>a</b>nd <b>han</b>ds <b>a</b> <b>tok</b>en <b>t</b>o <b>a</b> <b>hum</b>an <b>o</b>r <b>exte</b>rnal <b>sys</b>tem, <b>a</b>nd <b>resu</b>mes <b>on</b>ly <b>wh</b>en <b>some</b>one <b>cal</b>ls <b>ba</b>ck <b>wi</b>th <b>th</b>at <b>tok</b>en. <b>Th</b>is <b>i</b>s <b>h</b>ow <b>y</b>ou <b>imple</b>ment "<b>wa</b>it <b>f</b>or <b>a</b> <b>mana</b>ger's <b>appr</b>oval" <b>with</b>out <b>pay</b>ing <b>f</b>or <b>id</b>le <b>comp</b>ute.
- **`.sync`**: <b>sta</b>rt <b>a</b> <b>j</b>ob (<b>Gl</b>ue, ECS <b>ta</b>sk, <b>anot</b>her <b>work</b>flow) <b>a</b>nd <b>wa</b>it <b>f</b>or <b>i</b>t <b>t</b>o <b>fin</b>ish.
- **200+ direct SDK integrations**: <b>ca</b>ll DynamoDB, SQS, <b>Bedr</b>ock <b>a</b>nd <b>oth</b>er <b>serv</b>ices <b>with</b>out <b>writ</b>ing <b>a</b> <b>Lam</b>bda <b>i</b>n <b>betw</b>een.
- **Redrive**: <b>rest</b>art <b>a</b> <b>fai</b>led <b>execu</b>tion **from the failed step**, <b>n</b>ot <b>fr</b>om <b>t</b>he <b>begin</b>ning.

**The saga pattern.** <b>I</b>n <b>a</b> <b>data</b>base, <b>a</b> <b>transa</b>ction <b>eit</b>her <b>ful</b>ly <b>comm</b>its <b>o</b>r <b>ful</b>ly <b>rol</b>ls <b>ba</b>ck. <b>Acr</b>oss <b>seve</b>ral <b>serv</b>ices <b>y</b>ou <b>c</b>an't <b>ha</b>ve <b>th</b>at. <b>A</b> **saga** <b>spl</b>its <b>t</b>he <b>transa</b>ction <b>in</b>to <b>loc</b>al <b>ste</b>ps, <b>a</b>nd <b>ea</b>ch <b>st</b>ep <b>h</b>as <b>a</b> **compensating action** <b>th</b>at <b>und</b>oes <b>i</b>t ("<b>ref</b>und <b>paym</b>ent", "<b>rele</b>ase <b>sto</b>ck"). <b>I</b>f <b>st</b>ep 3 <b>fai</b>ls, <b>t</b>he <b>work</b>flow <b>ru</b>ns <b>t</b>he <b>compens</b>ations <b>f</b>or <b>ste</b>ps 2 <b>a</b>nd 1 <b>i</b>n <b>reve</b>rse. <b>St</b>ep <b>Funct</b>ions <b>wi</b>th <b>Cat</b>ch <b>blo</b>cks <b>i</b>s <b>t</b>he <b>stan</b>dard <b>w</b>ay <b>t</b>o <b>bui</b>ld <b>i</b>t.

**Lambda durable functions** (<b>new</b>er) <b>l</b>et <b>y</b>ou <b>wri</b>te <b>t</b>he <b>sa</b>me <b>ki</b>nd <b>o</b>f <b>mul</b>ti-<b>st</b>ep <b>work</b>flow **as ordinary code inside a Lambda function**. <b>Ea</b>ch <b>compl</b>eted <b>st</b>ep <b>i</b>s **checkpointed**. <b>T</b>he <b>func</b>tion <b>c</b>an **wait** (<b>f</b>or <b>a</b> <b>ti</b>me <b>o</b>r <b>a</b>n <b>exte</b>rnal <b>call</b>back) <b>with</b>out <b>bei</b>ng <b>bil</b>led <b>f</b>or <b>id</b>le <b>ti</b>me, <b>a</b>nd <b>aft</b>er <b>a</b> <b>fail</b>ure <b>i</b>t **resumes from the last checkpoint**. <b>Cho</b>ose <b>i</b>t <b>wh</b>en <b>devel</b>opers <b>pre</b>fer <b>co</b>de <b>t</b>o <b>a</b> <b>sta</b>te-<b>mach</b>ine <b>defin</b>ition.

| <b>Situa</b>tion | <b>Cho</b>ose |
|---|---|
| <b>Vis</b>ual, <b>audit</b>able <b>proc</b>ess <b>acr</b>oss <b>ma</b>ny <b>serv</b>ices, <b>hum</b>an <b>appro</b>vals, <b>l</b>ow-<b>co</b>de | <b>St</b>ep <b>Funct</b>ions **Standard** |
| <b>Hi</b>gh-<b>vol</b>ume, <b>sho</b>rt <b>eve</b>nt <b>proce</b>ssing | <b>St</b>ep <b>Funct</b>ions **Express** |
| <b>Co</b>de-<b>fir</b>st <b>work</b>flow <b>log</b>ic, <b>devel</b>oper <b>te</b>am | **Lambda durable functions** |

**Exam traps**
- "<b>Ord</b>er <b>proc</b>ess <b>wi</b>th <b>paym</b>ent, <b>inven</b>tory, <b>ship</b>ping; <b>un</b>do <b>earl</b>ier <b>ste</b>ps <b>o</b>n <b>fail</b>ure; <b>audit</b>able <b>hist</b>ory" → **Step Functions Standard implementing a saga**.
- "<b>Work</b>flow <b>wai</b>ts <b>da</b>ys <b>f</b>or <b>mana</b>ger <b>appr</b>oval" → **task token** (<b>o</b>r <b>a</b> <b>dura</b>ble-<b>func</b>tion <b>wa</b>it).
- "<b>Rest</b>art <b>a</b> <b>fai</b>led 10-<b>ho</b>ur <b>work</b>flow <b>with</b>out <b>redo</b>ing <b>fini</b>shed <b>ste</b>ps" → **redrive**.

### Cross-account and cross-Region event routing (skill 1.1.5)

<b>Lar</b>ge <b>compa</b>nies <b>r</b>un <b>hund</b>reds <b>o</b>f AWS <b>acco</b>unts (<b>o</b>ne <b>p</b>er <b>te</b>am <b>o</b>r <b>enviro</b>nment). <b>Eve</b>nts <b>oft</b>en <b>ne</b>ed <b>t</b>o <b>fl</b>ow <b>fr</b>om <b>a</b>ll <b>o</b>f <b>th</b>em <b>in</b>to <b>a</b> <b>cent</b>ral <b>acco</b>unt <b>f</b>or <b>secu</b>rity, <b>audi</b>ting <b>o</b>r <b>analy</b>tics.

**EventBridge cross-account.** <b>A</b> <b>ru</b>le <b>i</b>n <b>t</b>he <b>sou</b>rce <b>acco</b>unt <b>c</b>an <b>tar</b>get <b>a</b>n **event bus in another account or Region**. <b>T</b>he <b>recei</b>ving <b>b</b>us <b>nee</b>ds <b>a</b> **resource policy** <b>th</b>at <b>all</b>ows <b>t</b>he <b>send</b>ers. <b>Rat</b>her <b>th</b>an <b>list</b>ing 500 <b>acco</b>unt IDs, <b>u</b>se <b>t</b>he <b>condi</b>tion **`aws:PrincipalOrgID`** = <b>yo</b>ur <b>organi</b>zation's ID, <b>whi</b>ch <b>mea</b>ns "<b>a</b>ny <b>acco</b>unt <b>i</b>n <b>m</b>y AWS <b>Organi</b>zation". <b>T</b>he <b>com</b>mon <b>des</b>ign <b>i</b>s <b>a</b> **central bus in a hub account** <b>th</b>at <b>rece</b>ives <b>eve</b>nts <b>fr</b>om <b>eve</b>ry <b>work</b>load <b>acco</b>unt.

**EventBridge global endpoints** <b>prot</b>ect <b>eve</b>nt *<b>inges</b>tion* <b>fr</b>om <b>a</b> <b>Regi</b>onal <b>out</b>age. <b>Y</b>ou <b>g</b>et <b>o</b>ne <b>endp</b>oint <b>bac</b>ked <b>b</b>y <b>a</b> <b>prim</b>ary <b>a</b>nd <b>a</b> <b>secon</b>dary <b>Reg</b>ion. <b>A</b> <b>Rou</b>te 53 <b>hea</b>lth <b>che</b>ck <b>dete</b>cts <b>a</b> <b>prob</b>lem <b>i</b>n <b>t</b>he <b>prim</b>ary <b>a</b>nd <b>fai</b>ls <b>ov</b>er <b>t</b>o <b>t</b>he <b>secon</b>dary <b>automat</b>ically, <b>a</b>nd <b>eve</b>nts <b>c</b>an <b>b</b>e <b>repli</b>cated <b>betw</b>een <b>t</b>he <b>t</b>wo.

<b>Oth</b>er <b>cro</b>ss-<b>acco</b>unt <b>pat</b>hs <b>y</b>ou <b>sho</b>uld <b>recog</b>nize:
- **SNS → SQS cross-account**: <b>t</b>he <b>top</b>ic <b>pol</b>icy <b>all</b>ows <b>t</b>he <b>subsc</b>riber, <b>a</b>nd <b>t</b>he <b>que</b>ue <b>pol</b>icy <b>all</b>ows <b>t</b>he <b>top</b>ic <b>t</b>o <b>se</b>nd.
- **SQS**, **Kinesis**, **Firehose**: <b>reso</b>urce <b>o</b>r <b>ro</b>le-<b>bas</b>ed <b>cro</b>ss-<b>acco</b>unt <b>acc</b>ess.
- **CloudWatch Logs** <b>cro</b>ss-<b>acco</b>unt <b>destin</b>ations (<b>cent</b>ral <b>logg</b>ing).
- **S3 event notifications → EventBridge**, <b>th</b>en <b>forwa</b>rded <b>acr</b>oss <b>acco</b>unts.

**Exam traps**
- "<b>Se</b>nd <b>secu</b>rity <b>eve</b>nts <b>fr</b>om 100 <b>acco</b>unts <b>t</b>o <b>a</b> <b>cent</b>ral <b>acco</b>unt" → **EventBridge cross-account bus with a resource policy using `aws:PrincipalOrgID`**.
- "<b>Eve</b>nt <b>inges</b>tion <b>mu</b>st <b>surv</b>ive <b>a</b> <b>Regi</b>onal <b>out</b>age" → **EventBridge global endpoints**.

### Containers: ECS vs EKS and Fargate (skill 1.1.6) `[also: SAA, DOP]`

<b>A</b> **container** <b>pack</b>ages <b>a</b>n <b>applic</b>ation <b>wi</b>th <b>every</b>thing <b>i</b>t <b>nee</b>ds <b>t</b>o <b>r</b>un. <b>Runn</b>ing <b>hund</b>reds <b>o</b>f <b>conta</b>iners <b>nee</b>ds <b>a</b>n **orchestrator** <b>th</b>at <b>deci</b>des <b>whi</b>ch <b>mach</b>ine <b>ea</b>ch <b>conta</b>iner <b>ru</b>ns <b>o</b>n, <b>rest</b>arts <b>fai</b>led <b>on</b>es <b>a</b>nd <b>sca</b>les <b>th</b>em. AWS <b>giv</b>es <b>y</b>ou <b>t</b>wo:

**Amazon ECS (Elastic Container Service)** <b>i</b>s AWS's <b>o</b>wn <b>orches</b>trator. <b>I</b>t's <b>simp</b>ler, <b>h</b>as <b>few</b>er <b>conc</b>epts <b>a</b>nd <b>integ</b>rates <b>tigh</b>tly <b>wi</b>th AWS. <b>Y</b>ou <b>def</b>ine <b>a</b> *<b>ta</b>sk <b>defin</b>ition* (<b>whi</b>ch <b>conta</b>iners, CPU, <b>mem</b>ory, IAM <b>ro</b>le) <b>a</b>nd <b>a</b> *<b>serv</b>ice* (<b>ke</b>ep <b>N</b> <b>cop</b>ies <b>runn</b>ing <b>beh</b>ind <b>a</b> <b>lo</b>ad <b>bala</b>ncer).

**Amazon EKS (Elastic Kubernetes Service)** <b>i</b>s <b>mana</b>ged **Kubernetes**, <b>t</b>he <b>indu</b>stry-<b>stan</b>dard <b>op</b>en-<b>sou</b>rce <b>orches</b>trator. AWS <b>ru</b>ns <b>t</b>he <b>Kuber</b>netes <b>cont</b>rol <b>pla</b>ne <b>a</b>nd <b>y</b>ou <b>g</b>et <b>t</b>he <b>who</b>le <b>Kuber</b>netes <b>ecosy</b>stem (<b>He</b>lm <b>cha</b>rts, <b>opera</b>tors, <b>portab</b>ility <b>t</b>o <b>oth</b>er <b>clo</b>uds <b>a</b>nd <b>o</b>n-<b>prem</b>ises). <b>T</b>he <b>co</b>st <b>i</b>s <b>mo</b>re <b>compl</b>exity.

<b>Bo</b>th <b>c</b>an <b>r</b>un <b>o</b>n:
- **Fargate**: <b>serve</b>rless. <b>N</b>o <b>serv</b>ers <b>t</b>o <b>man</b>age, <b>a</b>nd <b>y</b>ou <b>p</b>ay <b>p</b>er <b>ta</b>sk/<b>p</b>od <b>f</b>or <b>i</b>ts CPU <b>a</b>nd <b>mem</b>ory. **Fargate Spot** <b>giv</b>es <b>a</b> <b>b</b>ig <b>disc</b>ount <b>f</b>or <b>wo</b>rk <b>th</b>at <b>c</b>an <b>b</b>e <b>interr</b>upted. <b>Farg</b>ate <b>doe</b>sn't <b>supp</b>ort GPUs <b>o</b>r <b>Kuber</b>netes DaemonSets, <b>s</b>o <b>u</b>se EC2 <b>f</b>or <b>tho</b>se.
- **EC2 instances** <b>y</b>ou <b>cont</b>rol (<b>nee</b>ded <b>f</b>or GPUs <b>o</b>r <b>spec</b>ial <b>inst</b>ance <b>typ</b>es), <b>mana</b>ged <b>thro</b>ugh ECS <b>capa</b>city <b>provi</b>ders <b>o</b>r EKS <b>no</b>de <b>gro</b>ups, **Karpenter** <b>o</b>r **EKS Auto Mode** (AWS <b>mana</b>ges <b>t</b>he <b>nod</b>es <b>f</b>or <b>y</b>ou). ECS <b>al</b>so <b>h</b>as **ECS Managed Instances** (AWS-<b>mana</b>ged EC2 <b>capa</b>city).

<b>Iden</b>tity <b>a</b>nd <b>netwo</b>rking:
- ECS <b>giv</b>es <b>ea</b>ch <b>ta</b>sk <b>a</b>n IAM **task role**. EKS <b>giv</b>es <b>po</b>ds IAM <b>permis</b>sions <b>v</b>ia **EKS Pod Identity** (<b>new</b>er, <b>simp</b>ler) <b>o</b>r **IRSA** (IAM <b>Rol</b>es <b>f</b>or <b>Serv</b>ice <b>Acco</b>unts).
- ECS `awsvpc` <b>mo</b>de <b>giv</b>es <b>ea</b>ch <b>ta</b>sk <b>i</b>ts <b>o</b>wn <b>netw</b>ork <b>inter</b>face (ENI). EKS's **VPC CNI** <b>giv</b>es <b>ea</b>ch <b>p</b>od <b>a</b> <b>re</b>al VPC IP <b>addr</b>ess, <b>whi</b>ch <b>us</b>es <b>u</b>p IP <b>spa</b>ce <b>quic</b>kly (*<b>pre</b>fix <b>deleg</b>ation* <b>o</b>r IPv6 <b>hel</b>ps).

| <b>Cho</b>ose ECS <b>wh</b>en… | <b>Cho</b>ose EKS <b>wh</b>en… |
|---|---|
| <b>Y</b>ou <b>wa</b>nt <b>t</b>he <b>simp</b>lest <b>opt</b>ion, <b>t</b>he <b>te</b>am <b>i</b>s <b>sma</b>ll, <b>y</b>ou're AWS-<b>on</b>ly | <b>Y</b>ou <b>alre</b>ady <b>u</b>se <b>Kuber</b>netes (<b>manif</b>ests, <b>He</b>lm), <b>ne</b>ed <b>portab</b>ility <b>acr</b>oss <b>clo</b>uds/<b>o</b>n-<b>pr</b>em, <b>o</b>r <b>ne</b>ed <b>comp</b>lex <b>sched</b>uling |

**Exam traps**
- "<b>Exis</b>ting <b>Kuber</b>netes <b>manif</b>ests <b>a</b>nd <b>He</b>lm <b>cha</b>rts" → **EKS**.
- "<b>Lea</b>st <b>operat</b>ional <b>over</b>head <b>f</b>or <b>conta</b>iners, <b>n</b>o <b>Kuber</b>netes <b>exper</b>tise" → **ECS on Fargate**.

### Service-to-service networking: VPC Lattice and Service Connect (skill 1.1.7)

**The problem.** <b>Wi</b>th <b>microse</b>rvices (<b>a</b>n <b>a</b>pp <b>spl</b>it <b>in</b>to <b>ma</b>ny <b>sma</b>ll, <b>indepen</b>dently <b>depl</b>oyed <b>serv</b>ices), <b>serv</b>ices <b>mu</b>st <b>fi</b>nd <b>ea</b>ch <b>oth</b>er (*<b>serv</b>ice <b>disco</b>very*), <b>ret</b>ry <b>fai</b>led <b>cal</b>ls, <b>encr</b>ypt <b>traf</b>fic <b>a</b>nd <b>authen</b>ticate <b>ea</b>ch <b>oth</b>er. <b>Cod</b>ing <b>th</b>is <b>in</b>to <b>eve</b>ry <b>serv</b>ice <b>i</b>s <b>repet</b>itive. <b>A</b> **service mesh** <b>mov</b>es <b>i</b>t <b>in</b>to <b>t</b>he <b>infrast</b>ructure.

**Amazon VPC Lattice** <b>conn</b>ects <b>serv</b>ices **across VPCs and accounts without any network plumbing**: <b>n</b>o VPC <b>peer</b>ing, <b>n</b>o <b>Tran</b>sit <b>Gate</b>way, <b>a</b>nd **overlapping IP ranges are fine**.
- <b>Y</b>ou <b>cre</b>ate <b>a</b> **service network** (<b>a</b> <b>logi</b>cal <b>gro</b>up) <b>a</b>nd <b>sha</b>re <b>i</b>t <b>wi</b>th <b>oth</b>er <b>acco</b>unts <b>thro</b>ugh **RAM** (<b>Reso</b>urce <b>Acc</b>ess <b>Mana</b>ger).
- <b>Ea</b>ch **service** <b>poi</b>nts <b>t</b>o <b>targ</b>ets: EC2 <b>insta</b>nces, IPs, <b>Lam</b>bda <b>funct</b>ions, ALBs, ECS <b>tas</b>ks <b>o</b>r EKS <b>po</b>ds.
- **Listeners and rules** <b>rou</b>te <b>b</b>y <b>pa</b>th <b>o</b>r <b>hea</b>der, <b>wi</b>th <b>weig</b>hted <b>targ</b>ets (<b>f</b>or <b>can</b>ary <b>rele</b>ases).
- **Auth policies** <b>u</b>se IAM: <b>ea</b>ch <b>requ</b>est <b>i</b>s <b>sig</b>ned (SigV4) <b>a</b>nd <b>chec</b>ked <b>agai</b>nst <b>a</b> <b>pol</b>icy <b>say</b>ing <b>w</b>ho <b>m</b>ay <b>ca</b>ll <b>wh</b>at. <b>Th</b>is <b>i</b>s **zero-trust**, <b>beca</b>use <b>eve</b>ry <b>ca</b>ll <b>i</b>s <b>authent</b>icated <b>ev</b>en <b>ins</b>ide <b>t</b>he <b>netw</b>ork.
- **Resource gateways** <b>l</b>et <b>y</b>ou <b>sha</b>re TCP <b>resou</b>rces <b>su</b>ch <b>a</b>s <b>datab</b>ases <b>t</b>he <b>sa</b>me <b>w</b>ay.

**Amazon ECS Service Connect** <b>i</b>s <b>t</b>he ECS-<b>nat</b>ive <b>opt</b>ion <b>f</b>or <b>serv</b>ices **inside ECS**: <b>i</b>t <b>ad</b>ds <b>a</b> <b>pro</b>xy (<b>Env</b>oy) <b>ne</b>xt <b>t</b>o <b>ea</b>ch <b>ta</b>sk, <b>giv</b>ing <b>serv</b>ice <b>disco</b>very <b>b</b>y <b>na</b>me (<b>v</b>ia <b>Clo</b>ud <b>M</b>ap), <b>retr</b>ies, <b>time</b>outs, <b>traf</b>fic <b>metr</b>ics <b>i</b>n CloudWatch, <b>a</b>nd TLS <b>encry</b>ption.

<b>Oth</b>ers: **Istio/Linkerd** <b>o</b>n EKS <b>f</b>or <b>adva</b>nced <b>me</b>sh <b>feat</b>ures. **AWS App Mesh is being retired**: <b>migr</b>ate <b>t</b>o <b>Serv</b>ice <b>Conn</b>ect <b>o</b>r VPC <b>Latt</b>ice.

**Exam traps**
- "<b>Microse</b>rvices <b>i</b>n <b>ma</b>ny <b>acco</b>unts <b>a</b>nd VPCs <b>ne</b>ed <b>sec</b>ure HTTP <b>connec</b>tivity <b>wi</b>th IAM <b>authori</b>zation <b>a</b>nd <b>n</b>o <b>netw</b>ork <b>plum</b>bing" → **VPC Lattice**.
- "ECS <b>serv</b>ices <b>ne</b>ed <b>disco</b>very, <b>retr</b>ies <b>a</b>nd <b>metr</b>ics <b>wi</b>th <b>mini</b>mal <b>configu</b>ration" → **ECS Service Connect**.
- <b>A</b>ny <b>ans</b>wer <b>th</b>at <b>bui</b>lds <b>a</b> <b>n</b>ew <b>solu</b>tion <b>o</b>n **App Mesh** <b>i</b>s <b>wro</b>ng.

### Container images: Amazon ECR (skill 1.1.8) `[also: SCS]`

**ECR (Elastic Container Registry)** <b>sto</b>res <b>yo</b>ur <b>conta</b>iner <b>ima</b>ges. <b>Thr</b>ee <b>are</b>as <b>g</b>et <b>tes</b>ted.

**Vulnerability scanning**
- **Basic scanning**: <b>sca</b>ns <b>on</b>ce, <b>wh</b>en <b>t</b>he <b>ima</b>ge <b>i</b>s <b>pus</b>hed.
- **Enhanced scanning** (<b>powe</b>red <b>b</b>y **Amazon Inspector**): <b>sca</b>ns **continuously**, <b>s</b>o <b>wh</b>en <b>a</b> <b>n</b>ew <b>vulnera</b>bility (CVE, <b>Com</b>mon <b>Vulnerab</b>ilities <b>a</b>nd <b>Expos</b>ures <b>ent</b>ry) <b>i</b>s <b>publi</b>shed <b>ne</b>xt <b>mon</b>th, <b>ima</b>ges <b>y</b>ou <b>pus</b>hed <b>la</b>st <b>ye</b>ar <b>a</b>re <b>flag</b>ged <b>t</b>oo. <b>I</b>t <b>cov</b>ers OS <b>pack</b>ages <b>a</b>nd <b>lang</b>uage <b>pack</b>ages (<b>n</b>pm, <b>p</b>ip <b>a</b>nd <b>s</b>o <b>o</b>n).

**Storage control**
- **Lifecycle policies** <b>automat</b>ically <b>del</b>ete <b>ima</b>ges <b>b</b>y <b>ru</b>le ("<b>unta</b>gged <b>ima</b>ges <b>old</b>er <b>th</b>an 14 <b>da</b>ys", "<b>ke</b>ep <b>on</b>ly <b>t</b>he <b>la</b>st 50").
- **Tag immutability** <b>sto</b>ps <b>any</b>one <b>overwr</b>iting <b>a</b> <b>t</b>ag <b>su</b>ch <b>a</b>s `v1.2`.

**Distribution and trust**
- **Replication** <b>acr</b>oss <b>Regi</b>ons <b>a</b>nd <b>acco</b>unts.
- **Pull-through cache** <b>mirr</b>ors <b>pub</b>lic <b>regis</b>tries (<b>Doc</b>ker <b>H</b>ub, <b>f</b>or <b>exam</b>ple) <b>in</b>to ECR.
- <b>Repos</b>itory <b>poli</b>cies <b>f</b>or <b>cro</b>ss-<b>acco</b>unt <b>pul</b>ls, KMS <b>encry</b>ption.
- **Image signing** (AWS <b>Sig</b>ner / <b>Nota</b>tion) <b>pl</b>us <b>admis</b>sion <b>che</b>cks <b>s</b>o <b>on</b>ly <b>sig</b>ned <b>ima</b>ges <b>r</b>un.

**Exam traps**
- "<b>Contin</b>uously <b>det</b>ect <b>n</b>ew CVEs <b>i</b>n <b>ima</b>ges <b>alre</b>ady <b>pus</b>hed" → **enhanced scanning**.
- "<b>Cont</b>rol <b>gro</b>wth <b>o</b>f <b>ima</b>ge <b>stor</b>age" → **lifecycle policies**.

### Auto scaling for serverless and containers (skill 1.1.9) `[also: DVA, SOA]`

**Lambda**
- <b>Lam</b>bda <b>sca</b>les <b>automat</b>ically: <b>ea</b>ch <b>func</b>tion <b>c</b>an <b>a</b>dd <b>u</b>p <b>t</b>o 1,000 <b>concu</b>rrent <b>execu</b>tions <b>eve</b>ry 10 <b>seco</b>nds.
- **Reserved concurrency** <b>se</b>ts <b>a</b> <b>c</b>ap <b>f</b>or <b>o</b>ne <b>func</b>tion, <b>whi</b>ch <b>al</b>so <b>guara</b>ntees <b>i</b>t <b>th</b>at <b>capa</b>city <b>a</b>nd <b>prot</b>ects <b>downs</b>tream <b>datab</b>ases.
- **Provisioned concurrency** <b>kee</b>ps <b>insta</b>nces <b>p</b>re-<b>initia</b>lized, <b>s</b>o <b>the</b>re <b>a</b>re <b>n</b>o **cold starts** (<b>t</b>he <b>del</b>ay <b>whi</b>le <b>a</b> <b>n</b>ew <b>inst</b>ance <b>sta</b>rts <b>u</b>p). <b>I</b>t <b>cos</b>ts <b>mon</b>ey <b>whi</b>le <b>id</b>le, <b>s</b>o <b>sca</b>le <b>i</b>t <b>wi</b>th **Application Auto Scaling** <b>o</b>n <b>a</b> <b>sche</b>dule ("<b>wa</b>rm <b>u</b>p 400 <b>insta</b>nces <b>bef</b>ore <b>t</b>he 9:00 <b>pe</b>ak") <b>o</b>r <b>wi</b>th <b>tar</b>get <b>trac</b>king.
- <b>Wi</b>th SQS <b>a</b>s <b>t</b>he <b>sou</b>rce, **maximum concurrency** <b>o</b>n <b>t</b>he <b>eve</b>nt <b>sou</b>rce <b>mapp</b>ing <b>lim</b>its <b>h</b>ow <b>ma</b>ny <b>Lamb</b>das <b>re</b>ad <b>t</b>he <b>que</b>ue <b>a</b>t <b>on</b>ce.

**ECS**
- **Service auto scaling** <b>chan</b>ges <b>t</b>he <b>num</b>ber <b>o</b>f <b>tas</b>ks, <b>usi</b>ng <b>tar</b>get <b>trac</b>king <b>o</b>n CPU, <b>mem</b>ory <b>o</b>r ALB <b>requ</b>ests <b>p</b>er <b>tar</b>get, <b>st</b>ep <b>scal</b>ing, <b>o</b>r <b>sched</b>ules.
- <b>O</b>n EC2, **capacity providers** <b>wi</b>th <b>clus</b>ter <b>au</b>to <b>scal</b>ing <b>a</b>dd <b>o</b>r <b>rem</b>ove <b>insta</b>nces <b>s</b>o <b>tas</b>ks <b>alw</b>ays <b>f</b>it. <b>O</b>n <b>Farg</b>ate <b>the</b>re <b>a</b>re <b>n</b>o <b>insta</b>nces <b>t</b>o <b>sca</b>le.

**EKS** <b>sca</b>les <b>a</b>t <b>t</b>wo <b>lev</b>els:
- **Pods**: <b>t</b>he **Horizontal Pod Autoscaler (HPA)** <b>ad</b>ds <b>po</b>ds <b>bas</b>ed <b>o</b>n CPU, <b>mem</b>ory <b>o</b>r <b>cus</b>tom <b>metr</b>ics. <b>T</b>he **Vertical Pod Autoscaler** <b>rig</b>ht-<b>siz</b>es <b>p</b>od CPU <b>a</b>nd <b>mem</b>ory <b>requ</b>ests. **KEDA** (<b>Kuber</b>netes <b>Eve</b>nt-<b>Dri</b>ven <b>Autosc</b>aling) <b>sca</b>les <b>po</b>ds <b>o</b>n <b>eve</b>nt <b>sour</b>ces <b>su</b>ch <b>a</b>s SQS <b>que</b>ue <b>dep</b>th, <b>inclu</b>ding <b>do</b>wn <b>t</b>o <b>ze</b>ro.
- **Nodes** (<b>t</b>he <b>mach</b>ines <b>po</b>ds <b>r</b>un <b>o</b>n): **Cluster Autoscaler** <b>gro</b>ws <b>no</b>de <b>gro</b>ups <b>wh</b>en <b>po</b>ds <b>c</b>an't <b>b</b>e <b>sched</b>uled, <b>b</b>ut <b>i</b>t's <b>sl</b>ow <b>a</b>nd <b>limi</b>ted <b>t</b>o <b>prede</b>fined <b>inst</b>ance <b>typ</b>es. **Karpenter** <b>watc</b>hes <b>f</b>or <b>unsched</b>ulable <b>po</b>ds <b>a</b>nd <b>laun</b>ches <b>t</b>he **right-sized instance directly** <b>wit</b>hin <b>seco</b>nds, <b>pic</b>ks <b>Sp</b>ot <b>whe</b>re <b>allo</b>wed, <b>a</b>nd **consolidates** <b>under</b>used <b>nod</b>es. **EKS Auto Mode** <b>h</b>as AWS <b>r</b>un <b>th</b>is <b>f</b>or <b>y</b>ou.

**Application Auto Scaling** <b>i</b>s <b>t</b>he <b>sha</b>red <b>scal</b>ing <b>eng</b>ine <b>beh</b>ind DynamoDB <b>capa</b>city, <b>Aur</b>ora <b>repl</b>icas, ECS <b>serv</b>ices, <b>Lam</b>bda <b>provis</b>ioned <b>concur</b>rency, SageMaker <b>endpo</b>ints, <b>Sp</b>ot <b>Fle</b>et, EMR, MSK <b>stor</b>age <b>a</b>nd ElastiCache.

**Exam traps**
- "EKS <b>nod</b>es <b>provi</b>sion <b>slo</b>wly <b>o</b>r <b>waste</b>fully <b>f</b>or <b>var</b>ied <b>p</b>od <b>siz</b>es" → **Karpenter**.
- "<b>Sca</b>le <b>Kuber</b>netes <b>consu</b>mers <b>o</b>n SQS <b>back</b>log" → **KEDA**.
- "<b>Avo</b>id <b>co</b>ld <b>sta</b>rts <b>f</b>or <b>a</b> <b>predic</b>table <b>dai</b>ly <b>pe</b>ak" → **scheduled provisioned concurrency**.

### Ingress: getting traffic into your application (skill 1.1.10) `[also: SAA]`

*<b>Ingr</b>ess* <b>i</b>s <b>t</b>he <b>fro</b>nt <b>do</b>or <b>th</b>at <b>exte</b>rnal <b>traf</b>fic <b>ent</b>ers <b>thro</b>ugh. <b>Pi</b>ck <b>b</b>y <b>prot</b>ocol <b>a</b>nd <b>feat</b>ures:

| <b>Fro</b>nt <b>do</b>or | <b>Wh</b>at <b>i</b>t <b>i</b>s | <b>Pi</b>ck <b>i</b>t <b>wh</b>en |
|---|---|---|
| **ALB** (<b>Applic</b>ation <b>Lo</b>ad <b>Bala</b>ncer) | <b>Lay</b>er 7 (HTTP/HTTPS/gRPC) <b>lo</b>ad <b>bala</b>ncer | <b>Y</b>ou <b>ne</b>ed <b>rout</b>ing <b>b</b>y <b>pa</b>th, <b>ho</b>st <b>o</b>r <b>hea</b>der, <b>Lam</b>bda <b>o</b>r <b>conta</b>iner <b>targ</b>ets, <b>bui</b>lt-<b>i</b>n OIDC/<b>Cogn</b>ito <b>log</b>in, <b>o</b>r WAF |
| **NLB** (<b>Netw</b>ork <b>Lo</b>ad <b>Bala</b>ncer) | <b>Lay</b>er 4 (TCP/UDP/TLS) <b>lo</b>ad <b>bala</b>ncer | <b>Y</b>ou <b>ne</b>ed <b>sta</b>tic IP <b>addre</b>sses, <b>mill</b>ions <b>o</b>f <b>requ</b>ests <b>p</b>er <b>sec</b>ond, <b>ult</b>ra-<b>l</b>ow <b>late</b>ncy, <b>prese</b>rved <b>cli</b>ent IPs, <b>n</b>on-HTTP <b>proto</b>cols, <b>o</b>r <b>t</b>o <b>off</b>er <b>a</b> <b>serv</b>ice <b>ov</b>er **PrivateLink** |
| **AWS Load Balancer Controller** (EKS) | <b>Crea</b>tes ALBs/NLBs <b>fr</b>om <b>Kuber</b>netes <b>obje</b>cts | <b>A</b> <b>Kuber</b>netes `Ingress` <b>beco</b>mes <b>a</b>n ALB <b>a</b>nd `Service type LoadBalancer` <b>a</b>n NLB. **IP mode** <b>sen</b>ds <b>traf</b>fic <b>stra</b>ight <b>t</b>o <b>po</b>ds. **IngressGroups** <b>l</b>et <b>ma</b>ny <b>Ingre</b>sses <b>sha</b>re **one ALB**, <b>whi</b>ch <b>sav</b>es <b>co</b>st |
| **API Gateway** | <b>Mana</b>ged API <b>fro</b>nt <b>e</b>nd | **REST API**: API <b>ke</b>ys, **usage plans** (<b>p</b>er-<b>cust</b>omer <b>quo</b>tas <b>a</b>nd <b>throt</b>tling), <b>requ</b>est <b>valid</b>ation, <b>cach</b>ing, <b>mapp</b>ing <b>templ</b>ates, WAF, <b>priv</b>ate APIs. **HTTP API**: <b>chea</b>per <b>a</b>nd <b>fas</b>ter, <b>wi</b>th <b>nat</b>ive JWT <b>au</b>th <b>a</b>nd <b>few</b>er <b>feat</b>ures. **WebSocket API**: <b>persi</b>stent <b>connec</b>tions. **VPC Link** <b>reac</b>hes <b>priv</b>ate ALBs/NLBs |
| **CloudFront** | <b>Glo</b>bal CDN | <b>Glo</b>bal <b>use</b>rs, <b>cach</b>ing, WAF/<b>Shi</b>eld <b>a</b>t <b>t</b>he <b>ed</b>ge, **VPC origins** (<b>priv</b>ate ALBs <b>a</b>s <b>orig</b>ins) |
| **Global Accelerator** | <b>T</b>wo <b>sta</b>tic **anycast** IPs <b>i</b>n <b>fro</b>nt <b>o</b>f <b>Regi</b>onal <b>endpo</b>ints | <b>Sta</b>tic IPs <b>f</b>or <b>part</b>ner <b>firew</b>alls, TCP/UDP, <b>fa</b>st <b>mul</b>ti-<b>Reg</b>ion <b>fail</b>over |
| **VPC Lattice** | <b>Serv</b>ice <b>netwo</b>rking | <b>Inte</b>rnal (<b>ea</b>st-<b>we</b>st) <b>traf</b>fic <b>betw</b>een <b>serv</b>ices |

*<b>Anyc</b>ast* <b>mea</b>ns <b>t</b>he <b>sa</b>me IP <b>addr</b>ess <b>i</b>s <b>annou</b>nced <b>fr</b>om <b>ma</b>ny AWS <b>ed</b>ge <b>locat</b>ions, <b>s</b>o <b>use</b>rs <b>conn</b>ect <b>t</b>o <b>t</b>he <b>near</b>est <b>o</b>ne <b>a</b>nd <b>tra</b>vel <b>t</b>he <b>re</b>st <b>o</b>f <b>t</b>he <b>w</b>ay <b>o</b>n AWS's <b>priv</b>ate <b>netw</b>ork.

<b>Co</b>st <b>ti</b>ps: <b>p</b>ut <b>ma</b>ny <b>serv</b>ices <b>beh</b>ind **one ALB** (<b>wi</b>th <b>rul</b>es) <b>o</b>r <b>o</b>ne IngressGroup, <b>u</b>se **HTTP API** <b>inst</b>ead <b>o</b>f REST <b>wh</b>en <b>y</b>ou <b>d</b>on't <b>ne</b>ed REST-<b>on</b>ly <b>feat</b>ures, <b>a</b>nd <b>u</b>se **Lambda function URLs** <b>f</b>or <b>a</b> <b>sim</b>ple <b>sin</b>gle-<b>func</b>tion <b>endp</b>oint.

**Exam traps**
- "<b>P</b>er-<b>cust</b>omer API <b>ke</b>ys, <b>quo</b>tas <b>a</b>nd <b>requ</b>est <b>valid</b>ation" → **API Gateway REST API with usage plans**.
- "100 <b>Kuber</b>netes <b>serv</b>ices, <b>mini</b>mize <b>t</b>he <b>num</b>ber <b>o</b>f <b>lo</b>ad <b>balan</b>cers" → **ALB IngressGroup**.
- "<b>Part</b>ners <b>mu</b>st <b>all</b>ow-<b>li</b>st <b>sta</b>tic IPs <b>i</b>n <b>fro</b>nt <b>o</b>f <b>a</b>n ALB" → **Global Accelerator** (<b>o</b>r NLB <b>wi</b>th <b>a</b>n ALB <b>a</b>s <b>i</b>ts <b>tar</b>get).

### Edge compute: CloudFront Functions vs Lambda@Edge (skill 1.1.11) `[also: SAA]`

<b>Y</b>ou <b>c</b>an <b>r</b>un <b>sma</b>ll <b>pie</b>ces <b>o</b>f <b>co</b>de **at CloudFront**, <b>clo</b>se <b>t</b>o <b>use</b>rs, <b>t</b>o <b>c</b>ut <b>late</b>ncy. CloudFront <b>proce</b>sses <b>a</b> <b>requ</b>est <b>i</b>n <b>fo</b>ur <b>pla</b>ces: **viewer request** (<b>ju</b>st <b>rece</b>ived <b>fr</b>om <b>t</b>he <b>us</b>er), **origin request** (<b>o</b>n <b>a</b> <b>cac</b>he <b>mi</b>ss, <b>bef</b>ore <b>goi</b>ng <b>t</b>o <b>yo</b>ur <b>back</b>end), **origin response**, <b>a</b>nd **viewer response**.

| | **CloudFront Functions** | **Lambda@Edge** |
|---|---|---|
| <b>Whe</b>re <b>i</b>t <b>ru</b>ns | <b>A</b>ll 600+ <b>ed</b>ge <b>locat</b>ions | <b>Regi</b>onal <b>ed</b>ge <b>cac</b>hes (<b>few</b>er, <b>big</b>ger) |
| <b>Whi</b>ch <b>eve</b>nts | **Viewer** <b>requ</b>est/<b>resp</b>onse <b>on</b>ly | <b>Vie</b>wer **and origin** <b>requ</b>est/<b>resp</b>onse |
| <b>Lang</b>uage <b>a</b>nd <b>lim</b>its | JavaScript, <b>und</b>er 1 <b>m</b>s, 10 KB <b>co</b>de, **no network calls**, <b>n</b>o <b>fi</b>le <b>acc</b>ess | <b>No</b>de.<b>j</b>s/<b>Pyt</b>hon, <b>u</b>p <b>t</b>o 5 <b>s</b> (<b>vie</b>wer) / 30 <b>s</b> (<b>ori</b>gin), **can call other services**, <b>mo</b>re <b>mem</b>ory |
| <b>Typi</b>cal <b>jo</b>bs | <b>Rewr</b>ite <b>o</b>r <b>redi</b>rect URLs, <b>a</b>dd <b>secu</b>rity <b>head</b>ers, <b>norma</b>lize <b>t</b>he <b>cac</b>he <b>k</b>ey, <b>vali</b>date <b>a</b> <b>sim</b>ple <b>tok</b>en (<b>wi</b>th **KeyValueStore** <b>f</b>or <b>look</b>ups) | <b>Authent</b>ication <b>th</b>at <b>cal</b>ls <b>a</b>n <b>exte</b>rnal <b>serv</b>ice, <b>choo</b>sing <b>a</b>n <b>ori</b>gin <b>dynami</b>cally, <b>gener</b>ating <b>cont</b>ent, <b>resi</b>zing <b>ima</b>ges |
| <b>Co</b>st | <b>Ve</b>ry <b>che</b>ap | <b>Hig</b>her |

<b>Rela</b>ted: <b>cac</b>he <b>poli</b>cies, **Origin Shield** (<b>a</b>n <b>ext</b>ra <b>cach</b>ing <b>lay</b>er <b>th</b>at <b>prot</b>ects <b>yo</b>ur <b>ori</b>gin), **Local Zones / Wavelength** (<b>comp</b>ute <b>physi</b>cally <b>ne</b>ar <b>use</b>rs).

**Exam traps**
- "<b>Rewr</b>ite URLs <b>a</b>nd <b>a</b>dd <b>secu</b>rity <b>head</b>ers <b>a</b>t <b>t</b>he <b>low</b>est <b>late</b>ncy <b>a</b>nd <b>co</b>st" → **CloudFront Functions**.
- "<b>Cho</b>ose <b>t</b>he <b>ori</b>gin <b>bas</b>ed <b>o</b>n <b>a</b> <b>ca</b>ll <b>t</b>o <b>a</b> <b>us</b>er <b>serv</b>ice" → **Lambda@Edge on origin request**. CloudFront <b>Funct</b>ions <b>c</b>an't <b>ma</b>ke <b>netw</b>ork <b>cal</b>ls.

### Real-time push: WebSockets and pub/sub (skill 1.1.12) `[also: DVA]`

<b>Nor</b>mal HTTP <b>i</b>s <b>requ</b>est/<b>resp</b>onse: <b>t</b>he <b>ser</b>ver <b>c</b>an't <b>spe</b>ak <b>fir</b>st. <b>F</b>or <b>ch</b>at, <b>li</b>ve <b>dashb</b>oards <b>o</b>r <b>notific</b>ations, <b>t</b>he <b>ser</b>ver <b>nee</b>ds <b>t</b>o **push** <b>t</b>o <b>t</b>he <b>cli</b>ent. <b>A</b> **WebSocket** <b>i</b>s <b>a</b> <b>persi</b>stent <b>t</b>wo-<b>w</b>ay <b>conne</b>ction <b>th</b>at <b>all</b>ows <b>th</b>is.

**API Gateway WebSocket API**, <b>st</b>ep <b>b</b>y <b>st</b>ep:
1. <b>T</b>he <b>cli</b>ent <b>conn</b>ects. <b>T</b>he **`$connect`** <b>rou</b>te <b>ru</b>ns (<b>usua</b>lly <b>a</b> <b>Lam</b>bda <b>th</b>at <b>authent</b>icates <b>t</b>he <b>us</b>er <b>a</b>nd <b>sto</b>res <b>t</b>he **connection ID** <b>i</b>n DynamoDB).
2. <b>Mess</b>ages <b>fr</b>om <b>t</b>he <b>cli</b>ent <b>a</b>re <b>rou</b>ted <b>b</b>y <b>a</b> <b>fie</b>ld <b>i</b>n <b>t</b>he <b>mess</b>age (<b>t</b>he `routeSelectionExpression`) <b>t</b>o <b>cus</b>tom <b>rou</b>tes, <b>o</b>r <b>t</b>o `$default`.
3. <b>T</b>o <b>pu</b>sh <b>t</b>o <b>a</b> <b>cli</b>ent, <b>yo</b>ur <b>back</b>end <b>cal</b>ls <b>t</b>he **`@connections` management API** (`PostToConnection`) <b>wi</b>th <b>th</b>at <b>conne</b>ction ID.
4. <b>T</b>o <b>broad</b>cast, <b>lo</b>ok <b>u</b>p <b>t</b>he <b>rele</b>vant <b>conne</b>ction IDs <b>a</b>nd <b>po</b>st <b>t</b>o <b>ea</b>ch (<b>o</b>r <b>trig</b>ger <b>th</b>is <b>fr</b>om SNS/EventBridge).
5. **`$disconnect`** <b>cle</b>ans <b>u</b>p. <b>Id</b>le <b>connec</b>tions <b>clo</b>se <b>aft</b>er 10 <b>minu</b>tes <b>a</b>nd <b>eve</b>ry <b>conne</b>ction <b>aft</b>er 2 <b>hou</b>rs, <b>s</b>o <b>clie</b>nts <b>mu</b>st <b>recon</b>nect.

<b>Altern</b>atives <b>f</b>or <b>lar</b>ge <b>f</b>an-<b>o</b>ut: **AWS AppSync** (GraphQL <b>subscri</b>ptions, <b>a</b>nd **AppSync Events** <b>f</b>or <b>mana</b>ged WebSocket <b>p</b>ub/<b>s</b>ub <b>chan</b>nels), <b>a</b>nd **AWS IoT Core** (MQTT <b>ov</b>er WebSockets, <b>mill</b>ions <b>o</b>f <b>clie</b>nts).

**Exam traps**
- "<b>Ch</b>at <b>a</b>pp <b>push</b>ing <b>mess</b>ages <b>t</b>o <b>conne</b>cted <b>brow</b>sers" → **API Gateway WebSocket + DynamoDB connection table + Lambda**.
- "<b>Li</b>ve <b>upda</b>tes <b>t</b>o <b>mill</b>ions <b>o</b>f <b>clie</b>nts" → **AppSync (Events) or IoT Core pub/sub**.

### Multi-tenant SaaS: silo, pool and bridge (skill 1.1.13)

**What is a tenant?** <b>I</b>n SaaS (<b>Soft</b>ware <b>a</b>s <b>a</b> <b>Serv</b>ice), <b>y</b>ou <b>se</b>ll <b>o</b>ne <b>applic</b>ation <b>t</b>o <b>ma</b>ny <b>cust</b>omer <b>compa</b>nies. <b>Ea</b>ch <b>cust</b>omer <b>comp</b>any <b>i</b>s <b>a</b> **tenant**. "<b>Mul</b>ti-<b>ten</b>ant" <b>mea</b>ns <b>o</b>ne <b>sys</b>tem <b>ser</b>ves <b>a</b>ll <b>o</b>f <b>th</b>em. <b>T</b>he <b>cent</b>ral <b>des</b>ign <b>ques</b>tion <b>i</b>s <b>h</b>ow <b>mu</b>ch <b>o</b>f <b>t</b>he <b>infrast</b>ructure <b>ea</b>ch <b>ten</b>ant <b>sha</b>res <b>wi</b>th <b>t</b>he <b>oth</b>ers.

**Silo model: every tenant gets their own copy.**
<b>Thi</b>nk <b>o</b>f <b>deta</b>ched <b>hou</b>ses. <b>Ea</b>ch <b>ten</b>ant <b>h</b>as <b>i</b>ts <b>o</b>wn <b>resou</b>rces: <b>i</b>ts <b>o</b>wn AWS <b>acco</b>unt, <b>o</b>r <b>i</b>ts <b>o</b>wn VPC, <b>i</b>ts <b>o</b>wn <b>data</b>base (<b>o</b>r <b>tab</b>le), <b>i</b>ts <b>o</b>wn <b>sta</b>ck <b>o</b>f <b>serv</b>ices.
- ✅ **Strongest isolation**: <b>o</b>ne <b>ten</b>ant <b>c</b>an't <b>s</b>ee <b>o</b>r <b>aff</b>ect <b>anot</b>her's <b>da</b>ta, <b>ev</b>en <b>thro</b>ugh <b>a</b> <b>b</b>ug.
- ✅ **Easy per-tenant cost** (<b>ea</b>ch <b>acco</b>unt <b>h</b>as <b>i</b>ts <b>o</b>wn <b>bi</b>ll) <b>a</b>nd **easy compliance** ("<b>o</b>ur <b>da</b>ta <b>i</b>s <b>physi</b>cally <b>sepa</b>rate").
- ✅ <b>N</b>o **noisy neighbor**: <b>o</b>ne <b>hea</b>vy <b>ten</b>ant <b>c</b>an't <b>sl</b>ow <b>do</b>wn <b>oth</b>ers.
- ❌ **Most expensive**: <b>y</b>ou <b>p</b>ay <b>f</b>or <b>id</b>le <b>capa</b>city <b>p</b>er <b>ten</b>ant.
- ❌ **Most operations work**: 500 <b>tena</b>nts <b>mea</b>ns 500 <b>sta</b>cks <b>t</b>o <b>dep</b>loy, <b>pat</b>ch <b>a</b>nd <b>moni</b>tor.

**Pool model: all tenants share everything.**
<b>Thi</b>nk <b>o</b>f <b>a</b>n <b>apart</b>ment <b>buil</b>ding. <b>O</b>ne <b>data</b>base, <b>o</b>ne <b>s</b>et <b>o</b>f <b>comp</b>ute, <b>sha</b>red <b>b</b>y <b>ever</b>yone. <b>Eve</b>ry <b>r</b>ow <b>o</b>f <b>da</b>ta <b>carr</b>ies <b>a</b> **`tenant_id`**, <b>a</b>nd <b>t</b>he <b>applic</b>ation <b>filt</b>ers <b>b</b>y <b>i</b>t.
- ✅ **Cheapest and most efficient**: <b>resou</b>rces <b>a</b>re <b>ful</b>ly <b>us</b>ed.
- ✅ <b>O</b>ne <b>deplo</b>yment <b>f</b>or <b>ever</b>yone.
- ❌ <b>Isola</b>tion <b>i</b>s <b>on</b>ly **logical**: <b>a</b> <b>miss</b>ing `WHERE tenant_id = ?` <b>lea</b>ks <b>da</b>ta. <b>Y</b>ou <b>ne</b>ed <b>str</b>ong <b>guard</b>rails (<b>bel</b>ow).
- ❌ **Noisy neighbor risk**: <b>o</b>ne <b>ten</b>ant's <b>spi</b>ke <b>affe</b>cts <b>ever</b>yone, <b>s</b>o <b>y</b>ou <b>ne</b>ed <b>p</b>er-<b>ten</b>ant <b>throt</b>tling.
- ❌ <b>P</b>er-<b>ten</b>ant <b>co</b>st <b>i</b>s <b>har</b>der <b>t</b>o <b>wo</b>rk <b>o</b>ut (<b>y</b>ou <b>ne</b>ed <b>ta</b>gs <b>a</b>nd <b>metr</b>ics).

**Bridge (hybrid) model: a mix.**
<b>Po</b>ol <b>mo</b>st <b>o</b>f <b>t</b>he <b>sys</b>tem <b>a</b>nd <b>si</b>lo <b>t</b>he <b>par</b>ts <b>th</b>at <b>ne</b>ed <b>i</b>t. <b>Typi</b>cal <b>exam</b>ple: <b>fr</b>ee <b>a</b>nd <b>stan</b>dard <b>tena</b>nts <b>sha</b>re <b>poo</b>led <b>resou</b>rces, <b>whi</b>le <b>prem</b>ium <b>o</b>r <b>regul</b>ated <b>tena</b>nts (<b>ban</b>ks, <b>hospi</b>tals) <b>g</b>et <b>dedic</b>ated <b>datab</b>ases <b>o</b>r <b>acco</b>unts. <b>Th</b>is <b>i</b>s <b>oft</b>en <b>t</b>he <b>ex</b>am's "<b>be</b>st <b>o</b>f <b>bo</b>th" <b>ans</b>wer.

**How to enforce isolation in the pool model.** <b>T</b>he <b>id</b>ea: <b>t</b>he <b>ten</b>ant's <b>iden</b>tity <b>trav</b>els <b>wi</b>th <b>eve</b>ry <b>requ</b>est, <b>a</b>nd AWS (<b>n</b>ot <b>ju</b>st <b>yo</b>ur <b>applic</b>ation <b>co</b>de) <b>blo</b>cks <b>acc</b>ess <b>t</b>o <b>oth</b>er <b>tena</b>nts' <b>da</b>ta.

1. **Put the tenant in the login token.** <b>I</b>n <b>Cogn</b>ito, <b>a</b>dd <b>a</b> `tenant_id` <b>cus</b>tom <b>attri</b>bute. <b>A</b> **pre-token generation Lambda trigger** <b>c</b>an <b>a</b>dd <b>i</b>t <b>a</b>s <b>a</b> <b>cla</b>im, <b>s</b>o <b>eve</b>ry JWT <b>t</b>he <b>us</b>er <b>sen</b>ds <b>sa</b>ys <b>whi</b>ch <b>ten</b>ant <b>th</b>ey <b>bel</b>ong <b>t</b>o.
2. **Scope AWS credentials to that tenant (ABAC).** ABAC (<b>Attri</b>bute-<b>Bas</b>ed <b>Acc</b>ess <b>Cont</b>rol) <b>mea</b>ns <b>permis</b>sions <b>dep</b>end <b>o</b>n *<b>ta</b>gs* <b>rat</b>her <b>th</b>an <b>o</b>n <b>list</b>ing <b>ea</b>ch <b>reso</b>urce. <b>T</b>he <b>back</b>end <b>assu</b>mes <b>a</b>n IAM <b>ro</b>le <b>a</b>nd <b>pas</b>ses <b>a</b> **session tag** `tenant = acme`. <b>T</b>he <b>pol</b>icy <b>th</b>en <b>sa</b>ys, <b>i</b>n <b>eff</b>ect, "<b>y</b>ou <b>m</b>ay <b>on</b>ly <b>tou</b>ch <b>ite</b>ms <b>who</b>se <b>k</b>ey <b>sta</b>rts <b>wi</b>th <b>yo</b>ur <b>o</b>wn <b>ten</b>ant <b>t</b>ag":
   - DynamoDB: <b>condi</b>tion **`dynamodb:LeadingKeys` = `${aws:PrincipalTag/tenant}`**, <b>s</b>o <b>t</b>he <b>cal</b>ler <b>c</b>an <b>on</b>ly <b>re</b>ad <b>o</b>r <b>wri</b>te <b>ite</b>ms <b>who</b>se <b>parti</b>tion <b>k</b>ey <b>equ</b>als <b>the</b>ir <b>ten</b>ant ID.
   - S3: <b>all</b>ow <b>on</b>ly <b>t</b>he <b>pre</b>fix `s3://bucket/${aws:PrincipalTag/tenant}/*`.
   
   <b>O</b>ne <b>pol</b>icy <b>th</b>en <b>wor</b>ks <b>f</b>or <b>eve</b>ry <b>ten</b>ant. <b>T</b>he <b>patt</b>ern <b>th</b>at <b>han</b>ds <b>o</b>ut <b>the</b>se <b>ten</b>ant-<b>sco</b>ped <b>creden</b>tials <b>i</b>s <b>cal</b>led <b>a</b> **token vending machine**.
3. **Row-level security (RLS) in databases.** PostgreSQL (RDS/<b>Aur</b>ora) RLS <b>poli</b>cies <b>fil</b>ter <b>eve</b>ry <b>que</b>ry <b>b</b>y `tenant_id` <b>automat</b>ically, <b>s</b>o <b>ev</b>en <b>a</b> <b>bug</b>gy <b>que</b>ry <b>c</b>an't <b>ret</b>urn <b>anot</b>her <b>ten</b>ant's <b>ro</b>ws. <b>Reds</b>hift <b>al</b>so <b>h</b>as RLS, <b>a</b>nd <b>La</b>ke <b>Forma</b>tion <b>h</b>as <b>r</b>ow <b>filt</b>ers <b>f</b>or <b>t</b>he <b>da</b>ta <b>la</b>ke.
4. **Per-tenant encryption keys.** <b>Gi</b>ve <b>ea</b>ch <b>ten</b>ant <b>i</b>ts <b>o</b>wn **KMS key**, <b>o</b>r <b>u</b>se <b>o</b>ne <b>k</b>ey <b>wi</b>th <b>t</b>he <b>ten</b>ant ID <b>i</b>n <b>t</b>he **encryption context** (<b>ext</b>ra <b>da</b>ta <b>th</b>at <b>mu</b>st <b>mat</b>ch <b>t</b>o <b>decr</b>ypt). <b>Dele</b>ting <b>a</b> <b>ten</b>ant's <b>k</b>ey <b>mak</b>es <b>the</b>ir <b>da</b>ta <b>unrea</b>dable (*<b>cry</b>pto-<b>shred</b>ding*).
5. **Stop noisy neighbors.** <b>P</b>er-<b>ten</b>ant <b>throt</b>tling <b>wi</b>th **API Gateway usage plans** (<b>o</b>ne API <b>k</b>ey <b>p</b>er <b>ten</b>ant), <b>quo</b>tas, <b>a</b>nd <b>ten</b>ant-<b>awa</b>re <b>rout</b>ing. <b>Meas</b>ure <b>co</b>st <b>p</b>er <b>ten</b>ant <b>wi</b>th <b>ta</b>gs <b>a</b>nd <b>metr</b>ics.
6. **Cells.** <b>Spl</b>it <b>tena</b>nts <b>in</b>to <b>indepe</b>ndent <b>cop</b>ies <b>o</b>f <b>t</b>he <b>sta</b>ck (*<b>cel</b>ls*) <b>s</b>o <b>o</b>ne <b>fail</b>ure <b>o</b>r <b>o</b>ne <b>hea</b>vy <b>ten</b>ant <b>on</b>ly <b>affe</b>cts <b>i</b>ts <b>ce</b>ll.

| | <b>Si</b>lo | <b>Po</b>ol | <b>Bri</b>dge |
|---|---|---|---|
| <b>Isola</b>tion | <b>Phys</b>ical (<b>stron</b>gest) | <b>Logi</b>cal (<b>tok</b>ens, ABAC, RLS) | <b>Phys</b>ical <b>f</b>or <b>prem</b>ium, <b>logi</b>cal <b>f</b>or <b>oth</b>ers |
| <b>Co</b>st | <b>High</b>est | <b>Low</b>est | <b>Mid</b>dle |
| <b>O</b>ps <b>eff</b>ort | <b>High</b>est | <b>Low</b>est | <b>Mid</b>dle |
| <b>Typi</b>cal <b>ans</b>wer <b>f</b>or | <b>Regul</b>ated, "<b>mu</b>st <b>b</b>e <b>sepa</b>rate" | <b>Ma</b>ny <b>sma</b>ll <b>tena</b>nts, <b>co</b>st <b>foc</b>us | <b>Mix</b>ed <b>cust</b>omer <b>tie</b>rs |

**Exam traps**
- "<b>Str</b>ict <b>isola</b>tion <b>f</b>or <b>regul</b>ated <b>tena</b>nts, <b>co</b>st <b>effic</b>iency <b>f</b>or <b>t</b>he <b>re</b>st" → **bridge model** (<b>si</b>lo <b>prem</b>ium, <b>po</b>ol <b>t</b>he <b>re</b>st).
- "<b>Ens</b>ure <b>tena</b>nts <b>c</b>an <b>on</b>ly <b>re</b>ad <b>the</b>ir <b>o</b>wn DynamoDB <b>ite</b>ms" → **ABAC: session tag with tenant ID + `dynamodb:LeadingKeys` condition**.
- "<b>Ea</b>ch <b>ten</b>ant's <b>da</b>ta <b>encry</b>pted <b>wi</b>th <b>i</b>ts <b>o</b>wn <b>k</b>ey" → **per-tenant KMS keys**.
- "<b>O</b>ne <b>ten</b>ant's <b>traf</b>fic <b>spi</b>kes <b>sl</b>ow <b>ever</b>yone <b>do</b>wn" → **per-tenant throttling (usage plans)** <b>o</b>r <b>mo</b>ve <b>th</b>at <b>ten</b>ant <b>t</b>o <b>a</b> <b>si</b>lo <b>o</b>r <b>ce</b>ll.

---
## Task 1.2: AI and ML integration

<b>Th</b>is <b>ta</b>sk <b>i</b>s <b>n</b>ew <b>i</b>n SAP-C03. <b>Y</b>ou <b>ar</b>en't <b>ask</b>ed <b>t</b>o *<b>bui</b>ld* <b>mod</b>els. <b>Y</b>ou're <b>ask</b>ed <b>h</b>ow <b>t</b>o **fit AI services into a company's architecture**: <b>acco</b>unts, <b>netwo</b>rking, <b>gover</b>nance, <b>co</b>st <b>a</b>nd <b>saf</b>ety.

<b>So</b>me <b>ter</b>ms <b>fir</b>st:
- **Foundation model (FM)**: <b>a</b> <b>lar</b>ge <b>p</b>re-<b>trai</b>ned <b>mod</b>el (<b>Cla</b>ude, <b>Lla</b>ma, <b>Ama</b>zon <b>No</b>va, <b>Tit</b>an) <b>th</b>at <b>y</b>ou <b>u</b>se <b>a</b>s-<b>i</b>s <b>o</b>r <b>custo</b>mize. <b>A</b> **large language model (LLM)** <b>i</b>s <b>a</b>n FM <b>f</b>or <b>te</b>xt.
- **Inference**: <b>send</b>ing <b>inp</b>ut <b>t</b>o <b>a</b> <b>mod</b>el <b>a</b>nd <b>gett</b>ing <b>out</b>put. <b>Trai</b>ning <b>i</b>s <b>n</b>ot <b>cove</b>red <b>he</b>re.
- **Prompt**: <b>t</b>he <b>inp</b>ut <b>te</b>xt. **Tokens**: <b>chu</b>nks <b>o</b>f <b>te</b>xt (<b>abo</b>ut ¾ <b>o</b>f <b>a</b> <b>wo</b>rd). <b>Y</b>ou <b>p</b>ay <b>p</b>er <b>inp</b>ut <b>a</b>nd <b>out</b>put <b>tok</b>en.
- **Embedding**: <b>a</b> <b>li</b>st <b>o</b>f <b>numb</b>ers (<b>a</b> *<b>vec</b>tor*) <b>repres</b>enting <b>t</b>he *<b>mean</b>ing* <b>o</b>f <b>a</b> <b>te</b>xt. <b>Simi</b>lar <b>mean</b>ings <b>gi</b>ve <b>vect</b>ors <b>th</b>at <b>a</b>re <b>clo</b>se <b>toge</b>ther, <b>whi</b>ch <b>enab</b>les "<b>sema</b>ntic <b>sea</b>rch".

### Amazon Bedrock and multi-account generative AI (skill 1.2.1) `[also: AIP]`

**What Bedrock is.** <b>A</b> <b>serve</b>rless API <b>t</b>o <b>ma</b>ny <b>found</b>ation <b>mod</b>els <b>fr</b>om <b>Anthr</b>opic, <b>Me</b>ta, <b>Ama</b>zon, <b>Mist</b>ral, <b>Coh</b>ere <b>a</b>nd <b>oth</b>ers. <b>Y</b>ou <b>nev</b>er <b>man</b>age GPUs, <b>a</b>nd <b>yo</b>ur <b>da</b>ta <b>i</b>sn't <b>us</b>ed <b>t</b>o <b>tra</b>in <b>t</b>he <b>mod</b>els.

**How you call it**
- **`Converse` / `ConverseStream`**: <b>o</b>ne <b>unif</b>ied API <b>f</b>or <b>a</b>ll <b>mod</b>els, <b>suppo</b>rting <b>ch</b>at <b>hist</b>ory <b>a</b>nd **tool use** (<b>t</b>he <b>mod</b>el <b>as</b>ks <b>yo</b>ur <b>co</b>de <b>t</b>o <b>r</b>un <b>a</b> <b>func</b>tion). `InvokeModel` <b>i</b>s <b>t</b>he <b>old</b>er <b>p</b>er-<b>mod</b>el API.
- **On-demand** <b>pric</b>ing <b>i</b>s <b>p</b>er <b>tok</b>en, <b>b</b>ut <b>y</b>ou <b>sha</b>re <b>capa</b>city <b>a</b>nd <b>c</b>an <b>b</b>e **throttled** <b>a</b>t <b>pe</b>ak.
- **Cross-Region inference profiles**: <b>Bedr</b>ock <b>rou</b>tes <b>yo</b>ur <b>requ</b>est <b>t</b>o <b>which</b>ever <b>Reg</b>ion <b>i</b>n <b>a</b> <b>geogr</b>aphy (US, EU, APAC) <b>h</b>as <b>spa</b>re <b>capa</b>city, <b>giv</b>ing <b>hig</b>her <b>throu</b>ghput <b>wi</b>th <b>n</b>o <b>co</b>de <b>cha</b>nge. **Application inference profiles** <b>a</b>re <b>prof</b>iles <b>y</b>ou <b>cre</b>ate <b>a</b>nd **tag** <b>p</b>er <b>te</b>am <b>o</b>r <b>a</b>pp <b>s</b>o <b>co</b>st <b>a</b>nd <b>usa</b>ge <b>c</b>an <b>b</b>e <b>trac</b>ked <b>separ</b>ately.
- **Provisioned Throughput**: <b>y</b>ou <b>b</b>uy <b>dedic</b>ated <b>mod</b>el <b>capa</b>city <b>f</b>or <b>a</b> <b>te</b>rm. <b>U</b>se <b>i</b>t <b>f</b>or <b>guara</b>nteed <b>throu</b>ghput, <b>o</b>r <b>requ</b>ired <b>f</b>or <b>so</b>me <b>cus</b>tom <b>mod</b>els.
- **Batch inference**: <b>sub</b>mit <b>a</b> <b>fi</b>le <b>o</b>f <b>prom</b>pts <b>a</b>nd <b>g</b>et <b>resu</b>lts <b>lat</b>er <b>a</b>t <b>abo</b>ut **50% lower cost**. <b>F</b>or <b>n</b>on-<b>urg</b>ent <b>bu</b>lk <b>wo</b>rk.
- **Prompt caching**: <b>a</b> <b>repe</b>ated <b>lo</b>ng <b>pre</b>fix (<b>a</b> <b>b</b>ig <b>sys</b>tem <b>pro</b>mpt <b>o</b>r <b>docu</b>ment) <b>i</b>s <b>cac</b>hed, <b>cutt</b>ing <b>co</b>st <b>a</b>nd <b>late</b>ncy <b>o</b>n <b>lat</b>er <b>cal</b>ls.
- **Intelligent Prompt Routing**: <b>sen</b>ds <b>ea</b>ch <b>requ</b>est <b>t</b>o <b>a</b> <b>chea</b>per <b>o</b>r <b>stro</b>nger <b>mod</b>el <b>i</b>n <b>t</b>he <b>sa</b>me <b>fam</b>ily <b>bas</b>ed <b>o</b>n <b>diffi</b>culty.

**Building blocks** (<b>ea</b>ch <b>cove</b>red <b>whe</b>re <b>rele</b>vant)
- **Guardrails**: <b>filt</b>ers <b>th</b>at <b>blo</b>ck <b>harm</b>ful <b>cont</b>ent, <b>den</b>ied <b>top</b>ics, PII (<b>perso</b>nally <b>identi</b>fiable <b>inform</b>ation), <b>pro</b>mpt <b>atta</b>cks, <b>a</b>nd <b>che</b>ck <b>th</b>at <b>answ</b>ers <b>a</b>re <b>grou</b>nded <b>i</b>n <b>t</b>he <b>sou</b>rce <b>docum</b>ents.
- **Knowledge Bases**: <b>mana</b>ged RAG (<b>Ta</b>sk 1.2.4). **Agents / AgentCore**: <b>Ta</b>sk 1.2.2.
- **Prompt Management** (<b>versi</b>oned <b>prom</b>pts), **Flows** (<b>vis</b>ual <b>cha</b>ins <b>o</b>f <b>prom</b>pts <b>a</b>nd <b>log</b>ic), **model evaluation** <b>jo</b>bs.
- **Model invocation logging**: <b>reco</b>rds <b>eve</b>ry <b>pro</b>mpt <b>a</b>nd <b>resp</b>onse <b>t</b>o S3 <b>o</b>r CloudWatch <b>f</b>or <b>aud</b>it.
- **PrivateLink (VPC interface endpoints)**: <b>ca</b>ll <b>Bedr</b>ock <b>fr</b>om <b>a</b> VPC <b>with</b>out <b>goi</b>ng <b>ov</b>er <b>t</b>he <b>inte</b>rnet.

**Multi-account patterns.** <b>A</b> <b>lar</b>ge <b>comp</b>any <b>wi</b>th 50 <b>tea</b>ms <b>usi</b>ng <b>Bedr</b>ock <b>nee</b>ds <b>appr</b>oved <b>mod</b>els <b>on</b>ly, <b>saf</b>ety <b>guard</b>rails <b>alw</b>ays <b>o</b>n, <b>co</b>st <b>p</b>er <b>te</b>am <b>a</b>nd <b>cent</b>ral <b>lo</b>gs. <b>T</b>wo <b>desi</b>gns:

1. **Centralized "AI gateway" account.** <b>A</b> <b>plat</b>form <b>te</b>am <b>ru</b>ns <b>o</b>ne <b>sha</b>red API (API <b>Gate</b>way + <b>Lam</b>bda, <b>o</b>r <b>a</b> <b>pro</b>xy <b>o</b>n ECS) <b>i</b>n <b>a</b>n AI <b>plat</b>form <b>acco</b>unt. <b>Eve</b>ry <b>te</b>am <b>cal</b>ls <b>th</b>at <b>gate</b>way (<b>ov</b>er PrivateLink <b>o</b>r VPC <b>Latt</b>ice), <b>a</b>nd <b>on</b>ly <b>t</b>he <b>gate</b>way <b>cal</b>ls <b>Bedr</b>ock.
   - ✅ <b>Guard</b>rails, <b>logg</b>ing, <b>quo</b>tas, <b>mod</b>el <b>all</b>ow-<b>lis</b>ts <b>a</b>nd <b>co</b>st <b>attrib</b>ution <b>a</b>re <b>enfo</b>rced <b>i</b>n <b>o</b>ne <b>pla</b>ce.
   - ❌ <b>T</b>he <b>plat</b>form <b>te</b>am <b>mu</b>st <b>bui</b>ld <b>a</b>nd <b>r</b>un <b>i</b>t, <b>a</b>nd <b>i</b>t <b>c</b>an <b>bec</b>ome <b>a</b> <b>bottl</b>eneck.
2. **Decentralized with central governance.** <b>Ea</b>ch <b>work</b>load <b>acco</b>unt <b>cal</b>ls <b>Bedr</b>ock <b>dire</b>ctly, <b>b</b>ut <b>t</b>he <b>organi</b>zation <b>enfo</b>rces <b>rul</b>es:
   - **SCPs** (<b>Serv</b>ice <b>Cont</b>rol <b>Poli</b>cies, <b>organi</b>zation-<b>lev</b>el <b>permi</b>ssion <b>lim</b>its) <b>all</b>ow `bedrock:InvokeModel` <b>on</b>ly <b>o</b>n **approved model ARNs and Regions**.
   - IAM <b>condi</b>tion <b>ke</b>ys **require a specific guardrail** <b>o</b>n <b>eve</b>ry <b>ca</b>ll.
   - **Application inference profiles** <b>p</b>er <b>te</b>am <b>f</b>or <b>co</b>st <b>trac</b>king.
   - **Invocation logs** <b>se</b>nt <b>t</b>o <b>t</b>he <b>cent</b>ral <b>l</b>og-<b>arch</b>ive <b>acco</b>unt, <b>pl</b>us <b>Bedr</b>ock <b>quo</b>tas <b>p</b>er <b>acco</b>unt.
   - ✅ <b>Le</b>ss <b>t</b>o <b>bui</b>ld <b>a</b>nd <b>r</b>un. ❌ <b>Gover</b>nance <b>rel</b>ies <b>o</b>n <b>poli</b>cies <b>bei</b>ng <b>corr</b>ect <b>every</b>where.

<b>Al</b>so: <b>cro</b>ss-<b>acco</b>unt <b>rol</b>es <b>th</b>at <b>workl</b>oads <b>ass</b>ume <b>i</b>n <b>t</b>he AI <b>acco</b>unt, <b>a</b>nd <b>a</b>n <b>Organiz</b>ations **AI services opt-out policy**, <b>whi</b>ch <b>sto</b>ps <b>oth</b>er AWS AI <b>serv</b>ices <b>fr</b>om <b>stor</b>ing <b>yo</b>ur <b>cont</b>ent <b>f</b>or <b>serv</b>ice <b>improv</b>ement.

**Exam traps**
- "50 <b>tea</b>ms <b>u</b>se <b>Bedr</b>ock; <b>enfo</b>rce <b>appr</b>oved <b>mod</b>els, <b>guard</b>rails <b>a</b>nd <b>p</b>er-<b>te</b>am <b>charg</b>eback <b>wi</b>th <b>lea</b>st <b>operat</b>ional <b>over</b>head" → **SCP model allow-list + required guardrail condition + application inference profiles** (<b>o</b>r <b>t</b>he <b>cent</b>ral <b>gate</b>way, <b>i</b>f <b>t</b>he <b>scen</b>ario <b>empha</b>sizes <b>a</b> <b>sin</b>gle <b>cont</b>rol <b>poi</b>nt).
- "<b>Bedr</b>ock <b>throt</b>tling <b>a</b>t <b>pe</b>ak" → **cross-Region inference profiles** <b>o</b>r **Provisioned Throughput**.
- "<b>Lar</b>ge <b>nigh</b>tly <b>summari</b>zation <b>j</b>ob, <b>mini</b>mize <b>co</b>st" → **batch inference**.

### AI agents with tools (skill 1.2.2) `[also: AIP]`

**What an agent is.** <b>A</b> <b>pla</b>in LLM <b>on</b>ly <b>prod</b>uces <b>te</b>xt. <b>A</b>n **agent** <b>i</b>s <b>a</b>n LLM <b>i</b>n <b>a</b> <b>lo</b>op: <b>i</b>t <b>rea</b>ds <b>t</b>he <b>go</b>al, **decides which tool to call** (<b>a</b>n API, <b>a</b> <b>data</b>base <b>que</b>ry, <b>a</b> <b>sea</b>rch), <b>rea</b>ds <b>t</b>he <b>res</b>ult, <b>a</b>nd <b>repe</b>ats <b>unt</b>il <b>t</b>he <b>ta</b>sk <b>i</b>s <b>do</b>ne ("<b>fi</b>nd <b>t</b>he <b>cust</b>omer's <b>la</b>st <b>ord</b>er, <b>che</b>ck <b>i</b>ts <b>ship</b>ping <b>sta</b>tus, <b>op</b>en <b>a</b> <b>tic</b>ket <b>i</b>f <b>i</b>t's <b>la</b>te").

**Amazon Bedrock AgentCore: a platform to run *any* agent in production.**
<b>I</b>t <b>wor</b>ks <b>wi</b>th <b>a</b>ny <b>frame</b>work (LangGraph, CrewAI, <b>Stra</b>nds, <b>yo</b>ur <b>o</b>wn <b>co</b>de) <b>a</b>nd <b>a</b>ny <b>mod</b>el. <b>I</b>t's <b>a</b> <b>s</b>et <b>o</b>f <b>modu</b>les:
- **Runtime**: <b>serve</b>rless <b>host</b>ing <b>f</b>or <b>age</b>nt <b>co</b>de. <b>Ea</b>ch <b>us</b>er <b>sess</b>ion <b>ru</b>ns <b>i</b>n <b>a</b>n **isolated** <b>mic</b>ro-VM, <b>a</b>nd <b>sess</b>ions <b>c</b>an <b>r</b>un <b>f</b>or <b>hou</b>rs.
- **Gateway**: <b>tur</b>ns <b>exis</b>ting APIs, <b>Lam</b>bda <b>funct</b>ions <b>a</b>nd OpenAPI/<b>Smi</b>thy <b>spe</b>cs <b>in</b>to **MCP tools** (MCP, <b>Mod</b>el <b>Cont</b>ext <b>Prot</b>ocol, <b>i</b>s <b>a</b> <b>stan</b>dard <b>w</b>ay <b>f</b>or <b>age</b>nts <b>t</b>o <b>disc</b>over <b>a</b>nd <b>ca</b>ll <b>too</b>ls), <b>wi</b>th <b>sema</b>ntic <b>sea</b>rch <b>t</b>o <b>pi</b>ck <b>t</b>he <b>rig</b>ht <b>to</b>ol <b>fr</b>om <b>hund</b>reds.
- **Identity**: <b>authent</b>icates <b>t</b>he <b>us</b>er <b>call</b>ing <b>t</b>he <b>age</b>nt (*<b>inbo</b>und*) <b>a</b>nd <b>sto</b>res OAuth <b>tok</b>ens <b>o</b>r API <b>ke</b>ys <b>s</b>o <b>t</b>he <b>age</b>nt <b>c</b>an <b>ca</b>ll <b>thi</b>rd-<b>par</b>ty <b>too</b>ls **on the user's behalf** (*<b>outb</b>ound*) <b>with</b>out <b>t</b>he <b>age</b>nt <b>co</b>de <b>ev</b>er <b>see</b>ing <b>r</b>aw <b>secr</b>ets.
- **Memory**: <b>sho</b>rt-<b>te</b>rm (<b>t</b>he <b>curr</b>ent <b>conver</b>sation) <b>a</b>nd <b>lo</b>ng-<b>te</b>rm (<b>fac</b>ts <b>abo</b>ut <b>t</b>he <b>us</b>er <b>acr</b>oss <b>sess</b>ions).
- **Code Interpreter** (<b>sandb</b>oxed <b>co</b>de <b>execu</b>tion) <b>a</b>nd **Browser** (<b>a</b> <b>mana</b>ged <b>head</b>less <b>brow</b>ser <b>f</b>or <b>w</b>eb <b>tas</b>ks).
- **Observability**: <b>tra</b>ces <b>i</b>n OpenTelemetry <b>for</b>mat <b>se</b>nt <b>t</b>o CloudWatch.
- **Policy**: <b>rul</b>es <b>o</b>n <b>whi</b>ch <b>too</b>ls <b>a</b>n <b>age</b>nt <b>m</b>ay <b>ca</b>ll <b>a</b>nd <b>wi</b>th <b>wh</b>at <b>param</b>eters.
- <b>Supp</b>orts **MCP** <b>a</b>nd **A2A** (<b>Age</b>nt-<b>t</b>o-<b>Age</b>nt <b>prot</b>ocol, <b>s</b>o <b>age</b>nts <b>c</b>an <b>ca</b>ll <b>oth</b>er <b>age</b>nts).

**Amazon Bedrock Agents: a simpler, fully managed agent you configure.**
<b>Y</b>ou <b>def</b>ine <b>instru</b>ctions, **action groups** (<b>too</b>ls <b>implem</b>ented <b>a</b>s <b>Lam</b>bda <b>funct</b>ions, <b>o</b>r *<b>ret</b>urn <b>o</b>f <b>cont</b>rol*, <b>whe</b>re <b>yo</b>ur <b>a</b>pp <b>ru</b>ns <b>t</b>he <b>to</b>ol), <b>att</b>ach **Knowledge Bases** <b>a</b>nd <b>guard</b>rails, <b>a</b>nd <b>optio</b>nally <b>requ</b>ire **user confirmation** <b>bef</b>ore <b>acti</b>ons. **Multi-agent collaboration** <b>le</b>ts <b>a</b> <b>super</b>visor <b>age</b>nt <b>dele</b>gate <b>t</b>o <b>speci</b>alist <b>age</b>nts. <b>Vers</b>ions <b>a</b>nd <b>alia</b>ses <b>supp</b>ort <b>sa</b>fe <b>roll</b>out.

**AgentCore vs Bedrock Agents.** AgentCore <b>wh</b>en <b>y</b>ou <b>bri</b>ng <b>yo</b>ur <b>o</b>wn <b>frame</b>work <b>o</b>r <b>co</b>de <b>a</b>nd <b>ne</b>ed <b>enter</b>prise <b>host</b>ing, <b>iden</b>tity <b>a</b>nd <b>to</b>ol <b>gate</b>ways. <b>Bedr</b>ock <b>Age</b>nts <b>wh</b>en <b>a</b> <b>confi</b>gured, <b>mana</b>ged <b>age</b>nt <b>i</b>s <b>eno</b>ugh.

**Architecture checklist for agents**
- <b>Too</b>ls <b>a</b>re <b>Lam</b>bda <b>funct</b>ions <b>o</b>r APIs, <b>oft</b>en <b>ins</b>ide VPCs, <b>reac</b>hed <b>thro</b>ugh <b>Gate</b>way <b>o</b>r PrivateLink.
- <b>Knowl</b>edge <b>com</b>es <b>fr</b>om <b>Knowl</b>edge <b>Bas</b>es. <b>Sta</b>te <b>liv</b>es <b>i</b>n AgentCore <b>Mem</b>ory <b>o</b>r DynamoDB.
- <b>Lo</b>ng <b>mul</b>ti-<b>st</b>ep <b>tas</b>ks <b>a</b>re <b>orches</b>trated <b>b</b>y <b>St</b>ep <b>Funct</b>ions, <b>wi</b>th <b>hum</b>an <b>appr</b>oval <b>thro</b>ugh <b>ta</b>sk <b>tok</b>ens <b>o</b>r <b>ret</b>urn <b>o</b>f <b>cont</b>rol.
- <b>Eve</b>ry <b>to</b>ol <b>ge</b>ts <b>a</b> **least-privilege IAM role**, <b>a</b>nd <b>guard</b>rails <b>a</b>nd <b>observa</b>bility <b>a</b>re <b>alw</b>ays <b>o</b>n.

**Exam traps**
- "<b>Dep</b>loy <b>a</b> LangGraph <b>age</b>nt <b>th</b>at <b>cal</b>ls <b>inte</b>rnal APIs <b>a</b>nd SaaS <b>ap</b>ps <b>o</b>n <b>beh</b>alf <b>o</b>f <b>use</b>rs <b>wi</b>th OAuth" → **AgentCore Runtime + Gateway + Identity**.
- "<b>Age</b>nt <b>mu</b>st <b>ans</b>wer <b>fr</b>om <b>comp</b>any <b>docum</b>ents <b>a</b>nd <b>upd</b>ate <b>tick</b>ets" → **Knowledge Base + action group (or Gateway tool)**.
- "<b>Age</b>nt <b>mu</b>st <b>g</b>et <b>hum</b>an <b>appr</b>oval <b>bef</b>ore <b>refu</b>nds" → **user confirmation / return of control** <b>o</b>r <b>a</b> <b>St</b>ep <b>Funct</b>ions <b>ta</b>sk <b>tok</b>en.

### ML inference with SageMaker AI (skill 1.2.3) `[also: MLA]`

<b>Wh</b>en <b>a</b> <b>comp</b>any <b>tra</b>ins <b>i</b>ts **own** <b>mod</b>els (<b>fra</b>ud <b>scor</b>ing, <b>dem</b>and <b>foreca</b>sting), <b>i</b>t <b>nee</b>ds <b>somew</b>here <b>t</b>o <b>ho</b>st <b>th</b>em <b>s</b>o <b>applic</b>ations <b>c</b>an <b>g</b>et <b>predic</b>tions. **Amazon SageMaker AI** <b>off</b>ers <b>seve</b>ral <b>host</b>ing <b>sty</b>les. <b>Pi</b>ck <b>b</b>y <b>traf</b>fic <b>patt</b>ern:

| <b>Traf</b>fic <b>patt</b>ern | SageMaker <b>opt</b>ion | <b>H</b>ow <b>i</b>t <b>beha</b>ves |
|---|---|---|
| <b>Ste</b>ady <b>traf</b>fic, <b>nee</b>ds <b>l</b>ow <b>late</b>ncy | **Real-time endpoint** | <b>Alw</b>ays-<b>o</b>n <b>insta</b>nces <b>beh</b>ind <b>a</b>n HTTPS <b>endp</b>oint, <b>wi</b>th <b>au</b>to <b>scal</b>ing. <b>U</b>se 2 <b>o</b>r <b>mo</b>re <b>insta</b>nces <b>acr</b>oss AZs <b>f</b>or <b>hi</b>gh <b>availa</b>bility |
| <b>Interm</b>ittent <b>o</b>r <b>unpredi</b>ctable <b>traf</b>fic | **Serverless inference** | <b>Sca</b>les <b>t</b>o <b>ze</b>ro <b>a</b>nd <b>y</b>ou <b>p</b>ay <b>p</b>er <b>requ</b>est. <b>H</b>as <b>co</b>ld <b>sta</b>rts, CPU <b>on</b>ly, <b>payl</b>oad <b>a</b>nd <b>mem</b>ory <b>lim</b>its |
| <b>Lar</b>ge <b>payl</b>oads (<b>u</b>p <b>t</b>o 1 GB) <b>o</b>r <b>lo</b>ng <b>proce</b>ssing (<b>u</b>p <b>t</b>o 1 <b>ho</b>ur) | **Asynchronous inference** | <b>Requ</b>ests <b>que</b>ue <b>u</b>p, <b>inp</b>ut <b>a</b>nd <b>out</b>put <b>g</b>o <b>thro</b>ugh S3, <b>compl</b>etion <b>i</b>s <b>annou</b>nced <b>v</b>ia SNS. **Can scale to zero** <b>wh</b>en <b>t</b>he <b>que</b>ue <b>i</b>s <b>emp</b>ty |
| <b>Sco</b>re <b>a</b> <b>who</b>le <b>data</b>set <b>offl</b>ine | **Batch transform** | <b>Rea</b>ds <b>a</b> <b>data</b>set <b>fr</b>om S3, <b>wri</b>tes <b>predic</b>tions <b>t</b>o S3, <b>n</b>o <b>endp</b>oint <b>le</b>ft <b>runn</b>ing |
| <b>Thous</b>ands <b>o</b>f <b>sma</b>ll <b>mod</b>els <b>us</b>ed <b>sporad</b>ically (<b>o</b>ne <b>p</b>er <b>cust</b>omer) | **Multi-model endpoint (MME)** | <b>Ma</b>ny <b>mod</b>els <b>sha</b>re <b>o</b>ne <b>endp</b>oint; <b>mod</b>els <b>a</b>re <b>loa</b>ded <b>fr</b>om S3 <b>o</b>n <b>dem</b>and <b>a</b>nd <b>cac</b>hed |
| <b>Seve</b>ral <b>lar</b>ge <b>mod</b>els <b>o</b>r FMs <b>o</b>n <b>sha</b>red <b>insta</b>nces | **Inference components** | <b>Ea</b>ch <b>mod</b>el <b>ge</b>ts <b>i</b>ts <b>o</b>wn <b>reso</b>urce <b>alloc</b>ation <b>a</b>nd <b>scal</b>ing (<b>inclu</b>ding <b>t</b>o <b>ze</b>ro) |
| <b>P</b>re-<b>proce</b>ssing → <b>mod</b>el → <b>po</b>st-<b>proce</b>ssing | **Inference pipeline** | <b>Cha</b>ins <b>u</b>p <b>t</b>o 15 <b>conta</b>iners <b>beh</b>ind <b>o</b>ne <b>endp</b>oint |

**Safe deployments**: **deployment guardrails** <b>shi</b>ft <b>traf</b>fic <b>gradu</b>ally (<b>can</b>ary <b>o</b>r <b>lin</b>ear, <b>wi</b>th <b>autom</b>atic <b>roll</b>back <b>o</b>n CloudWatch <b>ala</b>rms), **shadow tests** <b>se</b>nd <b>a</b> <b>co</b>py <b>o</b>f <b>li</b>ve <b>traf</b>fic <b>t</b>o <b>a</b> <b>n</b>ew <b>mod</b>el <b>with</b>out <b>affec</b>ting <b>use</b>rs, <b>a</b>nd **production variants** <b>spl</b>it <b>traf</b>fic <b>f</b>or <b>A</b>/<b>B</b> <b>tes</b>ts.

**Networking and operations**: <b>r</b>un <b>endpo</b>ints <b>ins</b>ide <b>yo</b>ur VPC, <b>ena</b>ble **network isolation** (<b>t</b>he <b>conta</b>iner <b>ge</b>ts <b>n</b>o <b>outb</b>ound <b>netw</b>ork), <b>ca</b>ll <b>thro</b>ugh <b>a</b> <b>priv</b>ate `sagemaker.runtime` VPC <b>endp</b>oint, <b>a</b>nd <b>fro</b>nt <b>t</b>he <b>endp</b>oint <b>wi</b>th **API Gateway + Lambda** <b>f</b>or <b>au</b>th <b>a</b>nd <b>throt</b>tling. **Model Monitor** <b>dete</b>cts **drift** (<b>li</b>ve <b>da</b>ta <b>star</b>ting <b>t</b>o <b>lo</b>ok <b>diffe</b>rent <b>fr</b>om <b>trai</b>ning <b>da</b>ta, <b>whi</b>ch <b>degr</b>ades <b>accu</b>racy). <b>U</b>se **Inferentia** <b>o</b>r **Graviton** <b>insta</b>nces <b>t</b>o <b>c</b>ut <b>infer</b>ence <b>co</b>st.

**Exam traps**
- "<b>Thous</b>ands <b>o</b>f <b>p</b>er-<b>cust</b>omer <b>mod</b>els" → **multi-model endpoint**.
- "<b>Vid</b>eo <b>anal</b>ysis <b>tak</b>es 10 <b>minu</b>tes <b>p</b>er <b>requ</b>est" → **asynchronous inference**.
- "<b>Unpredi</b>ctable, <b>l</b>ow <b>traf</b>fic, <b>mini</b>mize <b>co</b>st" → **serverless inference**.
- "<b>Sco</b>re 50 <b>mill</b>ion <b>reco</b>rds <b>mont</b>hly" → **batch transform**.

### RAG: retrieval-augmented generation (skill 1.2.4) `[also: AIP, MLA]`

**The problem.** <b>A</b>n LLM <b>on</b>ly <b>kno</b>ws <b>i</b>ts <b>trai</b>ning <b>da</b>ta. <b>I</b>t <b>doe</b>sn't <b>kn</b>ow <b>yo</b>ur <b>comp</b>any's <b>poli</b>cies, <b>prod</b>ucts <b>o</b>r <b>la</b>st <b>we</b>ek's <b>tick</b>ets, <b>a</b>nd <b>i</b>f <b>y</b>ou <b>a</b>sk <b>any</b>way <b>i</b>t <b>m</b>ay **hallucinate** (<b>confid</b>ently <b>inv</b>ent <b>a</b>n <b>ans</b>wer). <b>Retra</b>ining <b>t</b>he <b>mod</b>el <b>o</b>n <b>yo</b>ur <b>docum</b>ents <b>i</b>s <b>expen</b>sive <b>a</b>nd <b>go</b>es <b>sta</b>le <b>quic</b>kly.

**The solution: RAG.** <b>A</b>t <b>ques</b>tion <b>ti</b>me, **retrieve** <b>t</b>he <b>mo</b>st <b>rele</b>vant <b>pass</b>ages <b>fr</b>om <b>yo</b>ur <b>docum</b>ents <b>a</b>nd <b>incl</b>ude <b>th</b>em <b>i</b>n <b>t</b>he <b>pro</b>mpt. <b>T</b>he <b>mod</b>el <b>th</b>en <b>answ</b>ers <b>usi</b>ng <b>th</b>at <b>cont</b>ext, <b>a</b>nd <b>c</b>an <b>ci</b>te <b>t</b>he <b>sour</b>ces.

RAG <b>h</b>as <b>t</b>wo <b>pha</b>ses.

**Phase 1: Ingestion (done ahead of time, and re-synced when documents change)**
1. **Connect sources**: S3, <b>Confl</b>uence, SharePoint, <b>Sales</b>force, <b>a</b> <b>w</b>eb <b>craw</b>ler, <b>o</b>r <b>a</b> <b>cus</b>tom <b>sou</b>rce.
2. **Parse**: <b>extr</b>act <b>te</b>xt <b>fr</b>om PDFs, HTML <b>a</b>nd <b>Off</b>ice <b>fil</b>es. <b>F</b>or <b>comp</b>lex <b>layo</b>uts (<b>tab</b>les, <b>cha</b>rts, <b>scan</b>ned <b>pag</b>es) <b>u</b>se **foundation-model parsing** <b>o</b>r **Bedrock Data Automation**.
3. **Chunk**: <b>spl</b>it <b>docum</b>ents <b>in</b>to <b>pass</b>ages, <b>beca</b>use <b>a</b> <b>who</b>le <b>man</b>ual <b>w</b>on't <b>f</b>it <b>i</b>n <b>a</b> <b>pro</b>mpt <b>a</b>nd <b>smal</b>ler <b>pie</b>ces <b>retr</b>ieve <b>mo</b>re <b>preci</b>sely.
   - *<b>Fix</b>ed-<b>si</b>ze <b>wi</b>th <b>over</b>lap*: <b>sim</b>ple <b>a</b>nd <b>t</b>he <b>defa</b>ult.
   - *<b>Hierar</b>chical*: <b>sma</b>ll <b>chu</b>nks <b>f</b>or <b>matc</b>hing, <b>wi</b>th <b>the</b>ir <b>lar</b>ger <b>par</b>ent <b>chu</b>nk <b>retu</b>rned <b>f</b>or <b>cont</b>ext.
   - *<b>Sema</b>ntic*: <b>spl</b>it <b>whe</b>re <b>t</b>he <b>top</b>ic <b>chan</b>ges.
   - *<b>Cus</b>tom*: <b>yo</b>ur <b>o</b>wn <b>Lam</b>bda.
4. **Embed**: <b>a</b>n <b>embed</b>ding <b>mod</b>el (<b>Tit</b>an <b>Te</b>xt <b>Embed</b>dings v2, <b>Coh</b>ere, <b>multi</b>modal <b>mod</b>els) <b>tur</b>ns <b>ea</b>ch <b>chu</b>nk <b>in</b>to <b>a</b> <b>vec</b>tor.
5. **Store** <b>t</b>he <b>vect</b>ors <b>pl</b>us **metadata** (<b>depar</b>tment, <b>ten</b>ant, <b>da</b>te, <b>acc</b>ess <b>gro</b>up) <b>i</b>n <b>a</b> **vector store**:
   - **OpenSearch Serverless / managed OpenSearch**: <b>fu</b>ll-<b>feat</b>ured, <b>supp</b>orts <b>hyb</b>rid <b>sea</b>rch.
   - **Aurora PostgreSQL with pgvector**: <b>wh</b>en <b>y</b>ou <b>alre</b>ady <b>r</b>un <b>Aur</b>ora.
   - **Amazon S3 Vectors**: <b>vec</b>tor <b>stor</b>age <b>bui</b>lt <b>in</b>to S3, **the lowest cost at very large scale** (<b>bill</b>ions <b>o</b>f <b>vect</b>ors), <b>wi</b>th <b>some</b>what <b>hig</b>her <b>late</b>ncy.
   - **Neptune Analytics**: <b>f</b>or **GraphRAG**, <b>whi</b>ch <b>al</b>so <b>sto</b>res <b>relatio</b>nships <b>betw</b>een <b>enti</b>ties.
   - <b>Thi</b>rd <b>par</b>ty: MongoDB <b>Atl</b>as, <b>Pine</b>cone, <b>Red</b>is.
   - <b>Struc</b>tured <b>da</b>ta (<b>tab</b>les <b>i</b>n **Redshift**) <b>c</b>an <b>b</b>e <b>quer</b>ied <b>b</b>y <b>gener</b>ating SQL <b>fr</b>om <b>t</b>he <b>ques</b>tion (*<b>te</b>xt-<b>t</b>o-SQL*).

**Phase 2: Retrieval and generation (every question)**
1. <b>T</b>he <b>ques</b>tion <b>i</b>s <b>embe</b>dded <b>in</b>to <b>a</b> <b>vec</b>tor.
2. <b>T</b>he <b>vec</b>tor <b>sto</b>re <b>fin</b>ds <b>t</b>he **top-k** <b>near</b>est <b>chu</b>nks. **Hybrid search** <b>comb</b>ines <b>mean</b>ing-<b>bas</b>ed <b>matc</b>hing <b>wi</b>th <b>keyw</b>ord <b>matc</b>hing, <b>whi</b>ch <b>hel</b>ps <b>wi</b>th <b>prod</b>uct <b>cod</b>es <b>a</b>nd <b>nam</b>es.
3. **Metadata filters** <b>rest</b>rict <b>resu</b>lts (<b>f</b>or <b>exam</b>ple "<b>on</b>ly <b>docum</b>ents <b>whe</b>re `tenant = acme`" <b>o</b>r "<b>on</b>ly <b>docum</b>ents <b>f</b>or <b>gro</b>ups <b>th</b>is <b>us</b>er <b>belo</b>ngs <b>t</b>o"). <b>Th</b>is <b>i</b>s <b>h</b>ow <b>y</b>ou <b>enfo</b>rce **access control**.
4. <b>Opti</b>onal: **reranking** (<b>a</b> <b>sec</b>ond <b>mod</b>el <b>reor</b>ders <b>resu</b>lts <b>b</b>y <b>tr</b>ue <b>relev</b>ance) <b>a</b>nd **query decomposition** (<b>bre</b>ak <b>a</b> <b>comp</b>lex <b>ques</b>tion <b>in</b>to <b>s</b>ub-<b>quest</b>ions).
5. <b>T</b>he <b>chu</b>nks <b>pl</b>us <b>t</b>he <b>ques</b>tion <b>g</b>o <b>t</b>o <b>t</b>he LLM, <b>whi</b>ch <b>answ</b>ers <b>wi</b>th **citations**.

**Bedrock Knowledge Bases** <b>mana</b>ges <b>th</b>is <b>who</b>le <b>fl</b>ow. **`Retrieve`** <b>retu</b>rns <b>t</b>he <b>chu</b>nks <b>on</b>ly (<b>y</b>ou <b>bui</b>ld <b>t</b>he <b>pro</b>mpt). **`RetrieveAndGenerate`** <b>do</b>es <b>retri</b>eval <b>pl</b>us <b>t</b>he <b>ans</b>wer <b>i</b>n <b>o</b>ne <b>ca</b>ll. <b>Inges</b>tion <b>jo</b>bs <b>sy</b>nc <b>sour</b>ces <b>o</b>n <b>a</b> <b>sche</b>dule <b>o</b>r <b>o</b>n <b>eve</b>nts. <b>A</b>dd **Guardrails contextual grounding checks** <b>t</b>o <b>blo</b>ck <b>answ</b>ers <b>n</b>ot <b>suppo</b>rted <b>b</b>y <b>t</b>he <b>retri</b>eved <b>te</b>xt.

**Design considerations**: <b>da</b>ta <b>fresh</b>ness (<b>h</b>ow <b>oft</b>en <b>t</b>o <b>sy</b>nc), <b>p</b>er-<b>us</b>er <b>acc</b>ess <b>cont</b>rol (<b>meta</b>data <b>filt</b>ers, <b>o</b>r <b>a</b> <b>sepa</b>rate <b>Knowl</b>edge <b>Ba</b>se <b>p</b>er <b>ten</b>ant), <b>co</b>st (<b>embed</b>ding <b>a</b>nd <b>stor</b>age), <b>late</b>ncy, <b>mul</b>ti-<b>Reg</b>ion (<b>repli</b>cate <b>t</b>he S3 <b>sour</b>ces <b>a</b>nd <b>Knowl</b>edge <b>Bas</b>es), <b>a</b>nd <b>qual</b>ity <b>measur</b>ement <b>wi</b>th **RAG evaluation jobs**.

**Exam traps**
- "<b>Emplo</b>yees <b>m</b>ay <b>on</b>ly <b>retr</b>ieve <b>docum</b>ents <b>th</b>ey <b>a</b>re <b>enti</b>tled <b>t</b>o" → **metadata filtering by user group** (<b>o</b>r <b>a</b> <b>sepa</b>rate <b>Knowl</b>edge <b>Ba</b>se <b>p</b>er <b>ten</b>ant).
- "<b>Low</b>est-<b>co</b>st <b>vec</b>tor <b>sto</b>re <b>f</b>or <b>bill</b>ions <b>o</b>f <b>chu</b>nks" → **S3 Vectors**.
- "<b>Quest</b>ions <b>dep</b>end <b>o</b>n <b>relatio</b>nships <b>betw</b>een <b>enti</b>ties" → **GraphRAG with Neptune Analytics**.
- "<b>Mod</b>el <b>giv</b>es <b>answ</b>ers <b>n</b>ot <b>suppo</b>rted <b>b</b>y <b>t</b>he <b>docum</b>ents" → **contextual grounding check in Guardrails**.

---

## Task 1.3: Hybrid cloud integration

**Hybrid** <b>mea</b>ns <b>pa</b>rt <b>o</b>f <b>t</b>he <b>comp</b>any <b>sta</b>ys <b>o</b>n-<b>prem</b>ises (<b>i</b>ts <b>o</b>wn <b>da</b>ta <b>cen</b>ter <b>o</b>r <b>offi</b>ces) <b>a</b>nd <b>pa</b>rt <b>ru</b>ns <b>i</b>n AWS, <b>a</b>nd <b>t</b>he <b>t</b>wo <b>mu</b>st <b>wo</b>rk <b>toge</b>ther: <b>netw</b>ork, <b>da</b>ta, <b>applic</b>ations, DNS <b>a</b>nd <b>comp</b>ute.

### Connecting on-premises to AWS reliably (skill 1.3.1) `[also: ANS]`

<b>The</b>re <b>a</b>re <b>t</b>wo <b>wa</b>ys <b>t</b>o <b>conn</b>ect <b>a</b> <b>da</b>ta <b>cen</b>ter <b>t</b>o AWS:

**1. Site-to-Site VPN: an encrypted tunnel over the internet.**
- <b>A</b>n AWS VPN <b>conne</b>ction <b>h</b>as **two IPsec tunnels** (<b>t</b>o <b>t</b>wo AWS <b>endpo</b>ints) <b>f</b>or <b>redun</b>dancy. <b>Yo</b>ur <b>o</b>n-<b>pr</b>em <b>rou</b>ter <b>i</b>s <b>t</b>he *<b>cust</b>omer <b>gate</b>way*.
- <b>T</b>he AWS <b>e</b>nd <b>i</b>s <b>eit</b>her <b>a</b> **virtual private gateway (VGW)**, <b>atta</b>ched <b>t</b>o <b>o</b>ne VPC, <b>o</b>r <b>a</b> **Transit Gateway (TGW)**, <b>sha</b>red <b>b</b>y <b>ma</b>ny VPCs.
- ✅ <b>S</b>et <b>u</b>p <b>i</b>n <b>minu</b>tes, <b>che</b>ap, <b>encry</b>pted.
- ❌ <b>Trav</b>els <b>ov</b>er <b>t</b>he <b>inte</b>rnet, <b>s</b>o <b>late</b>ncy <b>var</b>ies, <b>a</b>nd <b>ea</b>ch <b>tun</b>nel <b>i</b>s <b>limi</b>ted <b>t</b>o <b>abo</b>ut **1.25 Gbps**.
- <b>T</b>o <b>g</b>et <b>mo</b>re <b>bandw</b>idth <b>o</b>n TGW, <b>u</b>se <b>seve</b>ral VPN <b>connec</b>tions <b>wi</b>th **ECMP** (<b>Equ</b>al-<b>Co</b>st <b>Mul</b>ti-<b>Pa</b>th), <b>whi</b>ch <b>spre</b>ads <b>traf</b>fic <b>acr</b>oss <b>t</b>he <b>tunn</b>els. **Accelerated VPN** <b>ent</b>ers <b>t</b>he AWS <b>netw</b>ork <b>a</b>t <b>t</b>he <b>near</b>est <b>ed</b>ge <b>loca</b>tion (<b>v</b>ia <b>Glo</b>bal <b>Accele</b>rator) <b>f</b>or <b>a</b> <b>mo</b>re <b>sta</b>ble <b>pa</b>th.

**2. AWS Direct Connect (DX): a private, dedicated line.**
- <b>A</b> <b>phys</b>ical <b>fib</b>er <b>conne</b>ction <b>fr</b>om <b>yo</b>ur <b>netw</b>ork <b>t</b>o <b>a</b>n AWS **Direct Connect location** (<b>a</b> <b>coloc</b>ation <b>da</b>ta <b>cen</b>ter), <b>a</b>nd <b>fr</b>om <b>the</b>re <b>on</b>to <b>t</b>he AWS <b>back</b>bone. <b>Traf</b>fic **never touches the public internet**.
- **Dedicated connections** <b>a</b>re 1, 10, 100 <b>o</b>r 400 <b>Gb</b>ps. **Hosted connections** (50 <b>Mb</b>ps–25 <b>Gb</b>ps) <b>co</b>me <b>thro</b>ugh <b>a</b>n AWS <b>part</b>ner.
- ✅ <b>Consi</b>stent <b>late</b>ncy, <b>hi</b>gh <b>bandw</b>idth, <b>low</b>er <b>da</b>ta-<b>tran</b>sfer-<b>o</b>ut <b>pri</b>ces.
- ❌ <b>Tak</b>es **weeks** <b>t</b>o <b>provi</b>sion, <b>a</b>nd **is not encrypted by default** (<b>s</b>ee MACsec <b>bel</b>ow).
- <b>O</b>n <b>a</b> DX <b>conne</b>ction <b>y</b>ou <b>cre</b>ate **virtual interfaces (VIFs)**:
  - **Private VIF**: <b>reac</b>hes <b>o</b>ne VPC's VGW, <b>o</b>r <b>ma</b>ny VPCs <b>thro</b>ugh <b>a</b> **Direct Connect gateway**.
  - **Transit VIF**: <b>reac</b>hes **Transit Gateways** <b>thro</b>ugh <b>a</b> <b>Dir</b>ect <b>Conn</b>ect <b>gate</b>way. <b>Th</b>is <b>i</b>s <b>t</b>he <b>scal</b>able <b>cho</b>ice.
  - **Public VIF**: <b>reac</b>hes AWS <b>pub</b>lic <b>serv</b>ices (S3, DynamoDB <b>pub</b>lic <b>endpo</b>ints) <b>ov</b>er DX.
- **Direct Connect gateway**: <b>a</b> <b>glo</b>bal <b>obj</b>ect <b>th</b>at <b>lin</b>ks DX <b>connec</b>tions <b>t</b>o VGWs <b>o</b>r TGWs **in any Region and other accounts**. <b>O</b>ne DX <b>conne</b>ction <b>c</b>an <b>rea</b>ch VPCs <b>world</b>wide.
- **LAG** (<b>Li</b>nk <b>Aggreg</b>ation <b>Gro</b>up): <b>bund</b>les <b>seve</b>ral <b>connec</b>tions <b>a</b>t <b>t</b>he <b>sa</b>me <b>loca</b>tion <b>in</b>to <b>o</b>ne <b>logi</b>cal <b>li</b>nk.
- **SiteLink**: <b>se</b>nd <b>traf</b>fic <b>betw</b>een <b>yo</b>ur <b>o</b>wn <b>offi</b>ces <b>thro</b>ugh AWS's <b>back</b>bone <b>v</b>ia DX (<b>off</b>ice ↔ <b>off</b>ice <b>with</b>out <b>t</b>he <b>inte</b>rnet).
- **Encryption over DX**: **MACsec** (<b>lay</b>er 2 <b>encry</b>ption <b>o</b>n 10/100/400 <b>Gb</b>ps <b>dedic</b>ated <b>connec</b>tions) <b>o</b>r <b>a</b> **private IP VPN** (IPsec <b>runn</b>ing <b>ov</b>er DX).

**Routing with BGP.** <b>Bo</b>th VPN (<b>dyna</b>mic) <b>a</b>nd DX <b>u</b>se **BGP** (<b>Bor</b>der <b>Gate</b>way <b>Prot</b>ocol): <b>rout</b>ers <b>exch</b>ange <b>whi</b>ch IP <b>ran</b>ges <b>th</b>ey <b>c</b>an <b>rea</b>ch. <b>Wh</b>en <b>t</b>he <b>sa</b>me <b>ran</b>ge <b>i</b>s <b>reach</b>able <b>ov</b>er <b>seve</b>ral <b>pat</b>hs, BGP <b>pic</b>ks <b>b</b>y:
1. **Longest prefix wins**: <b>a</b> <b>mo</b>re <b>spec</b>ific <b>rou</b>te (`/24`) <b>bea</b>ts <b>a</b> <b>le</b>ss <b>spec</b>ific <b>o</b>ne (`/16`).
2. <b>Th</b>en <b>attri</b>butes <b>su</b>ch <b>a</b>s **AS path length** (<b>few</b>er <b>netw</b>orks <b>t</b>o <b>cro</b>ss <b>i</b>s <b>prefe</b>rred) <b>a</b>nd <b>loc</b>al <b>prefe</b>rence.
3. AWS <b>pref</b>ers **DX over VPN** <b>f</b>or <b>t</b>he <b>sa</b>me <b>pre</b>fix, <b>s</b>o VPN <b>wor</b>ks <b>natur</b>ally <b>a</b>s <b>a</b> **backup**.

**DX resiliency models** (<b>fr</b>om <b>t</b>he AWS <b>Dir</b>ect <b>Conn</b>ect <b>Resil</b>iency <b>Tool</b>kit). <b>The</b>se <b>a</b>re <b>heav</b>ily <b>tes</b>ted:

| <b>Mod</b>el | <b>Set</b>up | <b>Surv</b>ives | <b>F</b>or |
|---|---|---|---|
| **Maximum resiliency** | **2 DX locations × 2 connections each, on separate devices** (4 <b>connec</b>tions) | <b>A</b> <b>who</b>le <b>loca</b>tion <b>goi</b>ng <b>do</b>wn *<b>a</b>nd* <b>a</b> <b>dev</b>ice <b>fail</b>ure | <b>Crit</b>ical <b>produ</b>ction |
| **High resiliency** | **1 connection at each of 2 locations** | <b>A</b> <b>loca</b>tion <b>goi</b>ng <b>do</b>wn | <b>Impor</b>tant <b>produ</b>ction |
| **Development and test** | 2 <b>connec</b>tions <b>a</b>t 1 <b>loca</b>tion (<b>sepa</b>rate <b>devi</b>ces), <b>o</b>r 1 DX + VPN <b>bac</b>kup | <b>A</b> <b>dev</b>ice <b>fail</b>ure | <b>N</b>on-<b>crit</b>ical |

**Transit Gateway (TGW)** <b>i</b>s <b>t</b>he <b>regi</b>onal **hub** <b>rou</b>ter. VPCs, VPNs <b>a</b>nd DX (<b>v</b>ia <b>tran</b>sit VIF) <b>a</b>ll <b>att</b>ach <b>t</b>o <b>i</b>t. **TGW route tables** <b>dec</b>ide <b>whi</b>ch <b>attach</b>ments <b>c</b>an <b>ta</b>lk <b>t</b>o <b>ea</b>ch <b>oth</b>er (*<b>segmen</b>tation*, <b>f</b>or <b>exam</b>ple <b>pr</b>od <b>c</b>an't <b>rea</b>ch <b>d</b>ev). TGWs <b>i</b>n <b>diffe</b>rent <b>Regi</b>ons <b>conn</b>ect <b>b</b>y **inter-Region peering**. **AWS Cloud WAN** <b>i</b>s <b>t</b>he <b>glo</b>bal, <b>pol</b>icy-<b>dri</b>ven <b>succe</b>ssor (<b>cove</b>red <b>i</b>n <b>Ta</b>sk 1.4).

**Testing failover**: <b>t</b>he **Direct Connect failover test** <b>feat</b>ure <b>shu</b>ts <b>do</b>wn BGP <b>sess</b>ions <b>o</b>n <b>purp</b>ose <b>s</b>o <b>y</b>ou <b>c</b>an <b>pro</b>ve <b>t</b>he <b>bac</b>kup <b>pa</b>th <b>wor</b>ks. <b>U</b>se <b>Rou</b>te 53 <b>hea</b>lth <b>che</b>cks <b>f</b>or <b>applic</b>ation-<b>lev</b>el <b>fail</b>over.

**Exam traps**
- "<b>Crit</b>ical <b>work</b>load <b>nee</b>ds <b>maxi</b>mum <b>Dir</b>ect <b>Conn</b>ect <b>resil</b>iency" → **two DX locations, two connections on separate devices at each (4 total)**.
- "<b>Co</b>st-<b>effec</b>tive <b>bac</b>kup <b>f</b>or <b>Dir</b>ect <b>Conn</b>ect" → **Site-to-Site VPN to the same TGW** (BGP <b>pref</b>ers DX <b>automat</b>ically).
- "<b>Conn</b>ect 30 VPCs <b>i</b>n 3 <b>Regi</b>ons <b>t</b>o <b>o</b>n-<b>pr</b>em <b>ov</b>er DX" → **DX gateway + transit VIF + TGW in each Region** (TGW <b>peer</b>ing <b>betw</b>een <b>Regi</b>ons), <b>o</b>r **Cloud WAN**.
- "<b>Traf</b>fic <b>ov</b>er DX <b>mu</b>st <b>b</b>e <b>encry</b>pted" → **MACsec** <b>o</b>r **IPsec VPN over DX**.

### Moving and syncing data between on-prem and AWS (skill 1.3.2) `[also: SAA, DEA]`

<b>Ea</b>ch <b>serv</b>ice <b>matc</b>hes <b>a</b> <b>diffe</b>rent <b>situa</b>tion:

**AWS DataSync: copy or sync files over the network, fast.**
- <b>Y</b>ou <b>inst</b>all <b>a</b> **DataSync agent** (<b>a</b> VM) <b>o</b>n-<b>pr</b>em <b>ne</b>xt <b>t</b>o <b>yo</b>ur <b>stor</b>age. <b>I</b>t <b>rea</b>ds <b>fr</b>om **NFS, SMB, HDFS, self-managed object storage or other clouds** <b>a</b>nd <b>wri</b>tes <b>t</b>o **S3, EFS or FSx** (<b>i</b>t <b>al</b>so <b>wor</b>ks AWS ↔ AWS).
- <b>I</b>t <b>mov</b>es <b>da</b>ta <b>ov</b>er <b>para</b>llel <b>stre</b>ams <b>wi</b>th <b>compre</b>ssion, **verifies integrity** (<b>check</b>sums), <b>prese</b>rves <b>meta</b>data <b>a</b>nd <b>permis</b>sions, <b>c</b>an **throttle bandwidth** <b>s</b>o <b>t</b>he <b>off</b>ice <b>li</b>nk <b>i</b>sn't <b>satur</b>ated, <b>a</b>nd <b>c</b>an <b>r</b>un **on a schedule** (<b>increm</b>ental: <b>on</b>ly <b>chan</b>ged <b>fil</b>es). **Enhanced mode** <b>hand</b>les <b>ve</b>ry <b>lar</b>ge <b>data</b>sets <b>wi</b>th <b>virtu</b>ally <b>unlim</b>ited <b>fil</b>es.
- <b>U</b>se <b>i</b>t <b>f</b>or <b>o</b>ne-<b>ti</b>me <b>migra</b>tions <b>a</b>nd <b>recur</b>ring <b>syn</b>cs. <b>I</b>t's <b>a</b> *<b>tran</b>sfer* <b>to</b>ol: <b>applic</b>ations <b>d</b>on't <b>re</b>ad <b>thro</b>ugh <b>i</b>t.

**AWS Storage Gateway: on-prem apps keep their old protocols, storage lives in AWS.**
<b>A</b> VM <b>o</b>r <b>appli</b>ance <b>o</b>n-<b>pr</b>em <b>th</b>at <b>loo</b>ks <b>li</b>ke <b>a</b> <b>nor</b>mal <b>fi</b>le <b>ser</b>ver, <b>di</b>sk <b>o</b>r <b>ta</b>pe <b>libr</b>ary <b>t</b>o <b>loc</b>al <b>ap</b>ps, <b>kee</b>ps <b>a</b> **local cache** <b>o</b>f <b>h</b>ot <b>da</b>ta, <b>a</b>nd <b>sto</b>res <b>every</b>thing <b>i</b>n AWS:
- **S3 File Gateway**: NFS/SMB <b>sha</b>res, <b>wi</b>th <b>fil</b>es <b>sto</b>red <b>a</b>s **S3 objects** (<b>s</b>o <b>clo</b>ud <b>analy</b>tics <b>c</b>an <b>re</b>ad <b>th</b>em <b>t</b>oo).
- **Volume Gateway**: iSCSI <b>blo</b>ck <b>dis</b>ks <b>bac</b>ked <b>b</b>y S3 <b>wi</b>th EBS <b>snaps</b>hots. *<b>Cac</b>hed* <b>mo</b>de <b>kee</b>ps <b>h</b>ot <b>da</b>ta <b>loca</b>lly; *<b>sto</b>red* <b>mo</b>de <b>kee</b>ps <b>t</b>he <b>fu</b>ll <b>co</b>py <b>loca</b>lly <b>wi</b>th <b>asy</b>nc <b>bac</b>kup.
- **Tape Gateway**: <b>a</b> <b>virt</b>ual <b>ta</b>pe <b>libr</b>ary <b>f</b>or <b>exis</b>ting <b>bac</b>kup <b>soft</b>ware, <b>archi</b>ving <b>t</b>o S3 <b>Glac</b>ier.

<b>U</b>se <b>i</b>t <b>wh</b>en <b>ap</b>ps **must keep using** NFS/SMB/iSCSI/<b>ta</b>pe, <b>o</b>r <b>f</b>or <b>bra</b>nch <b>offi</b>ces <b>need</b>ing <b>loc</b>al-<b>spe</b>ed <b>acc</b>ess <b>t</b>o <b>cent</b>ral <b>stor</b>age.

**AWS Transfer Family: managed SFTP/FTPS/FTP/AS2 servers.**
<b>Part</b>ners <b>a</b>nd <b>leg</b>acy <b>syst</b>ems <b>ke</b>ep <b>send</b>ing <b>fil</b>es <b>wi</b>th **SFTP, FTPS, FTP or AS2** (AS2 <b>i</b>s <b>a</b> B2B <b>stan</b>dard <b>com</b>mon <b>i</b>n <b>ret</b>ail <b>a</b>nd <b>healt</b>hcare EDI), <b>a</b>nd <b>t</b>he <b>fil</b>es <b>la</b>nd <b>stra</b>ight <b>i</b>n **S3 or EFS**. <b>Y</b>ou <b>g</b>et <b>mana</b>ged <b>authent</b>ication, **managed workflows** (<b>sc</b>an, <b>decr</b>ypt <b>o</b>r <b>t</b>ag <b>o</b>n <b>arri</b>val), <b>a</b>nd **SFTP connectors** <b>t</b>o *<b>pu</b>sh* <b>fil</b>es <b>t</b>o <b>part</b>ners' <b>serv</b>ers.

**Offline transfer, for when the network is too slow:**
- **AWS Snowball Edge**: AWS <b>shi</b>ps <b>a</b> <b>rug</b>ged <b>stor</b>age <b>dev</b>ice, <b>y</b>ou <b>lo</b>ad <b>da</b>ta <b>loca</b>lly, <b>sh</b>ip <b>i</b>t <b>ba</b>ck, <b>a</b>nd AWS <b>loa</b>ds <b>i</b>t <b>in</b>to S3. <b>Rou</b>gh <b>ru</b>le: <b>i</b>f <b>t</b>he <b>netw</b>ork <b>wou</b>ld <b>ta</b>ke <b>mo</b>re <b>th</b>an <b>abo</b>ut <b>a</b> <b>we</b>ek, <b>cons</b>ider <b>Snow</b>ball. <b>I</b>t <b>al</b>so <b>off</b>ers <b>ed</b>ge <b>comp</b>ute <b>i</b>n <b>discon</b>nected <b>sit</b>es.
- **AWS Data Transfer Terminal**: AWS <b>facil</b>ities <b>whe</b>re <b>y</b>ou **bring your own storage devices** <b>a</b>nd <b>upl</b>oad <b>a</b>t <b>ve</b>ry <b>hi</b>gh <b>spe</b>ed <b>dire</b>ctly <b>in</b>to AWS.

**Databases**: **AWS DMS** (<b>Data</b>base <b>Migra</b>tion <b>Serv</b>ice) <b>cop</b>ies <b>a</b> <b>data</b>base <b>a</b>nd <b>th</b>en <b>kee</b>ps <b>i</b>t <b>i</b>n <b>sy</b>nc <b>wi</b>th **CDC** (<b>Cha</b>nge <b>Da</b>ta <b>Capt</b>ure, <b>whi</b>ch <b>stre</b>ams <b>ongo</b>ing <b>chan</b>ges). <b>Cove</b>red <b>i</b>n <b>Dom</b>ain 4.

**Windows and NetApp file shares**
- **FSx for Windows File Server**: <b>nat</b>ive SMB <b>wi</b>th <b>Act</b>ive <b>Direc</b>tory. <b>Sy</b>nc <b>fr</b>om <b>o</b>n-<b>pr</b>em <b>wi</b>th DataSync <b>o</b>r DFS <b>Replic</b>ation.
- **FSx for NetApp ONTAP**: <b>i</b>f <b>o</b>n-<b>pr</b>em <b>us</b>es NetApp, **SnapMirror** <b>repli</b>cates <b>volu</b>mes <b>nati</b>vely.

| <b>Situa</b>tion | <b>Serv</b>ice |
|---|---|
| <b>Nigh</b>tly <b>sy</b>nc <b>o</b>f <b>o</b>n-<b>pr</b>em NAS <b>t</b>o S3 <b>wi</b>th <b>integ</b>rity <b>che</b>cks | **DataSync (scheduled task)** |
| <b>Ap</b>ps <b>mu</b>st <b>ke</b>ep <b>usi</b>ng <b>a</b>n SMB <b>sha</b>re; <b>stor</b>age <b>mov</b>es <b>t</b>o S3 | **S3 File Gateway** |
| <b>Repl</b>ace <b>phys</b>ical <b>ta</b>pe <b>back</b>ups | **Tape Gateway** |
| <b>Part</b>ners <b>upl</b>oad <b>v</b>ia SFTP <b>in</b>to S3 | **Transfer Family** |
| 500 TB <b>ov</b>er <b>a</b> <b>sl</b>ow <b>li</b>nk | **Snowball Edge** (<b>o</b>r <b>Da</b>ta <b>Tran</b>sfer <b>Term</b>inal) |
| <b>Repli</b>cate <b>o</b>n-<b>pr</b>em NetApp <b>volu</b>mes | **FSx for ONTAP with SnapMirror** |

### Integrating legacy systems with transformations (skill 1.3.3)

**The problem.** <b>O</b>ld <b>syst</b>ems <b>spe</b>ak <b>o</b>ld <b>form</b>ats <b>a</b>nd <b>proto</b>cols (SOAP/XML <b>w</b>eb <b>serv</b>ices, <b>mainf</b>rame <b>mess</b>ages, JMS <b>mess</b>age <b>brok</b>ers). <b>N</b>ew <b>ap</b>ps <b>wa</b>nt REST/JSON <b>a</b>nd <b>eve</b>nts. <b>Y</b>ou <b>wa</b>nt <b>t</b>o <b>moder</b>nize <b>gradu</b>ally **without rewriting the legacy system**.

**API Gateway as a façade.** <b>P</b>ut API <b>Gate</b>way <b>i</b>n <b>fro</b>nt <b>o</b>f <b>t</b>he <b>leg</b>acy <b>serv</b>ice:
- **Mapping templates** (<b>writ</b>ten <b>i</b>n VTL, <b>Velo</b>city <b>Temp</b>late <b>Lang</b>uage) <b>conv</b>ert <b>a</b> JSON <b>requ</b>est <b>in</b>to XML/SOAP <b>a</b>nd <b>t</b>he XML <b>resp</b>onse <b>ba</b>ck <b>in</b>to JSON, <b>wi</b>th <b>n</b>o <b>co</b>de.
- API <b>Gate</b>way <b>ad</b>ds <b>valid</b>ation, <b>au</b>th, <b>throt</b>tling <b>a</b>nd <b>cach</b>ing.
- **VPC Link** <b>reac</b>hes <b>a</b> <b>priv</b>ate NLB <b>th</b>at <b>rou</b>tes <b>ov</b>er DX/VPN <b>t</b>o <b>t</b>he <b>o</b>n-<b>pr</b>em <b>sys</b>tem.

<b>Th</b>is <b>al</b>so <b>enab</b>les <b>t</b>he **strangler fig pattern**: <b>rou</b>tes <b>f</b>or <b>feat</b>ures <b>y</b>ou've <b>rebu</b>ilt <b>g</b>o <b>t</b>o <b>n</b>ew <b>serv</b>ices, <b>a</b>nd <b>every</b>thing <b>el</b>se <b>sti</b>ll <b>go</b>es <b>t</b>o <b>t</b>he <b>leg</b>acy <b>sys</b>tem. <b>Ov</b>er <b>ti</b>me <b>t</b>he <b>n</b>ew <b>sys</b>tem "<b>stran</b>gles" <b>t</b>he <b>o</b>ld <b>o</b>ne <b>unt</b>il <b>i</b>t <b>c</b>an <b>b</b>e <b>swit</b>ched <b>o</b>ff. <b>Rela</b>ted <b>id</b>ea: <b>a</b>n **anti-corruption layer**, <b>a</b> <b>transl</b>ation <b>lay</b>er <b>th</b>at <b>sto</b>ps <b>leg</b>acy <b>da</b>ta <b>mod</b>els <b>leak</b>ing <b>in</b>to <b>n</b>ew <b>co</b>de.

**Lambda as glue**: <b>wh</b>en <b>t</b>he <b>conve</b>rsion <b>i</b>s <b>t</b>oo <b>comp</b>lex <b>f</b>or <b>templ</b>ates (<b>prot</b>ocol <b>adapt</b>ation, <b>enric</b>hment <b>wi</b>th <b>oth</b>er <b>da</b>ta, <b>split</b>ting <b>mess</b>ages), <b>r</b>un <b>a</b> <b>Lam</b>bda <b>trigg</b>ered <b>b</b>y API <b>Gate</b>way, SQS <b>o</b>r EventBridge.

**Amazon MQ: managed ActiveMQ and RabbitMQ.**
<b>Leg</b>acy <b>ap</b>ps <b>oft</b>en <b>u</b>se <b>mess</b>age <b>brok</b>ers <b>wi</b>th <b>proto</b>cols <b>su</b>ch <b>a</b>s **JMS, AMQP, MQTT, STOMP and OpenWire**. SQS <b>a</b>nd SNS <b>d</b>on't <b>spe</b>ak <b>the</b>se. <b>Ama</b>zon MQ <b>ru</b>ns ActiveMQ <b>o</b>r RabbitMQ <b>f</b>or <b>y</b>ou, <b>s</b>o <b>ap</b>ps <b>migr</b>ate **without code changes**. <b>I</b>t <b>c</b>an <b>fo</b>rm <b>a</b> *<b>netw</b>ork <b>o</b>f <b>brok</b>ers* <b>wi</b>th <b>o</b>n-<b>pr</b>em <b>brok</b>ers. <b>F</b>or <b>grad</b>ual <b>moderni</b>zation, <b>bri</b>dge MQ <b>t</b>o SQS/SNS/EventBridge <b>wi</b>th <b>Lam</b>bda <b>o</b>r EventBridge <b>Pip</b>es.

**Other tools**: EventBridge <b>Pip</b>es (<b>sou</b>rce → <b>fil</b>ter → <b>enr</b>ich → <b>tar</b>get, <b>n</b>o <b>co</b>de), <b>St</b>ep <b>Funct</b>ions (<b>orches</b>trate <b>mul</b>ti-<b>sys</b>tem <b>proce</b>sses), AppFlow (SaaS), <b>Tran</b>sfer <b>Fam</b>ily (<b>fi</b>le-<b>bas</b>ed <b>integr</b>ation), DMS (<b>data</b>base <b>sy</b>nc).

**Exam traps**
- "<b>Exp</b>ose <b>a</b> SOAP <b>mainf</b>rame <b>serv</b>ice <b>a</b>s REST/JSON <b>with</b>out <b>chan</b>ging <b>i</b>t" → **API Gateway with mapping templates** (+ <b>Lam</b>bda <b>i</b>f <b>log</b>ic <b>i</b>s <b>comp</b>lex).
- "<b>Migr</b>ate <b>applic</b>ations <b>th</b>at <b>u</b>se JMS <b>brok</b>ers <b>quic</b>kly, <b>with</b>out <b>co</b>de <b>chan</b>ges" → **Amazon MQ**. SQS <b>i</b>s <b>wro</b>ng <b>beca</b>use <b>i</b>t <b>wou</b>ld <b>ne</b>ed <b>co</b>de <b>chan</b>ges.
- "<b>Repl</b>ace <b>a</b> <b>mono</b>lith <b>feat</b>ure <b>b</b>y <b>feat</b>ure" → **strangler fig with API Gateway/ALB routing**.

### Hybrid DNS (skill 1.3.4) `[also: ANS]`

**What DNS is.** DNS <b>trans</b>lates <b>nam</b>es (`db.corp.example.com`) <b>in</b>to IP <b>addre</b>sses. <b>I</b>n <b>a</b> <b>hyb</b>rid <b>set</b>up, <b>t</b>wo DNS <b>wor</b>lds <b>mu</b>st <b>ans</b>wer <b>f</b>or <b>ea</b>ch <b>oth</b>er:
- <b>O</b>n-<b>pr</b>em <b>serv</b>ers <b>ne</b>ed <b>t</b>o <b>reso</b>lve <b>nam</b>es <b>th</b>at <b>exi</b>st <b>on</b>ly <b>i</b>n AWS (<b>i</b>n **Route 53 private hosted zones**).
- AWS <b>resou</b>rces <b>ne</b>ed <b>t</b>o <b>reso</b>lve <b>nam</b>es <b>th</b>at <b>exi</b>st <b>on</b>ly <b>i</b>n <b>o</b>n-<b>pr</b>em DNS (<b>f</b>or <b>exam</b>ple <b>Act</b>ive <b>Direc</b>tory).

**How DNS works inside a VPC.** <b>Eve</b>ry VPC <b>h</b>as <b>a</b> <b>bui</b>lt-<b>i</b>n <b>reso</b>lver, <b>t</b>he **Route 53 Resolver**, <b>a</b>t <b>t</b>he VPC's <b>ba</b>se <b>addr</b>ess +2 (<b>f</b>or <b>exam</b>ple `10.0.0.2`). <b>I</b>t <b>answ</b>ers <b>f</b>or <b>pub</b>lic <b>nam</b>es <b>a</b>nd <b>f</b>or **private hosted zones** <b>assoc</b>iated <b>wi</b>th <b>th</b>at VPC. <b>O</b>n-<b>pr</b>em <b>serv</b>ers <b>c</b>an't <b>rea</b>ch <b>i</b>t <b>dire</b>ctly, <b>a</b>nd <b>b</b>y <b>defa</b>ult <b>i</b>t <b>kno</b>ws <b>noth</b>ing <b>abo</b>ut <b>o</b>n-<b>pr</b>em <b>nam</b>es.

**Route 53 Resolver endpoints** <b>bri</b>dge <b>t</b>he <b>t</b>wo <b>wor</b>lds:
- **Inbound endpoint** (<b>o</b>n-<b>pr</b>em → AWS): <b>netw</b>ork <b>inter</b>faces <b>wi</b>th IP <b>addre</b>sses <b>i</b>n <b>yo</b>ur VPC. <b>Y</b>ou <b>confi</b>gure <b>o</b>n-<b>pr</b>em DNS <b>serv</b>ers <b>wi</b>th <b>a</b> **conditional forwarder**: "<b>f</b>or `aws.corp.example.com`, <b>a</b>sk <b>the</b>se <b>inbo</b>und <b>endp</b>oint IPs". <b>N</b>ow <b>o</b>n-<b>pr</b>em <b>c</b>an <b>reso</b>lve <b>yo</b>ur <b>priv</b>ate <b>hos</b>ted <b>zon</b>es.
- **Outbound endpoint + forwarding rules** (AWS → <b>o</b>n-<b>pr</b>em): <b>a</b> **rule** <b>sa</b>ys "<b>f</b>or `corp.example.com`, <b>forw</b>ard <b>t</b>o <b>o</b>n-<b>pr</b>em DNS <b>serv</b>ers `192.168.1.10/11`" <b>a</b>nd <b>sen</b>ds <b>t</b>he <b>que</b>ry <b>o</b>ut <b>thro</b>ugh <b>t</b>he <b>outb</b>ound <b>endp</b>oint's <b>inter</b>faces.
- **Scaling to many VPCs**: <b>p</b>ut <b>t</b>he <b>endpo</b>ints <b>i</b>n <b>o</b>ne <b>cent</b>ral **shared-services VPC**, <b>a</b>nd **share the forwarding rules with all accounts through RAM**, <b>th</b>en <b>assoc</b>iate <b>th</b>em <b>wi</b>th <b>ea</b>ch VPC. **Route 53 Profiles** <b>g</b>o <b>furt</b>her: <b>th</b>ey <b>bun</b>dle <b>rul</b>es, <b>priv</b>ate <b>hos</b>ted <b>zon</b>es <b>a</b>nd DNS <b>Fire</b>wall <b>sett</b>ings <b>a</b>nd <b>app</b>ly <b>th</b>em <b>t</b>o <b>ma</b>ny VPCs <b>a</b>nd <b>acco</b>unts <b>a</b>t <b>on</b>ce.

<b>Rela</b>ted <b>conc</b>epts:
- **Private hosted zone**: <b>a</b> DNS <b>zo</b>ne <b>visi</b>ble <b>on</b>ly <b>t</b>o VPCs <b>assoc</b>iated <b>wi</b>th <b>i</b>t. <b>Associ</b>ating <b>i</b>t <b>wi</b>th VPCs **in other accounts** <b>i</b>s <b>poss</b>ible (<b>autho</b>rize, <b>th</b>en <b>assoc</b>iate).
- **Split-horizon DNS**: <b>t</b>he <b>sa</b>me <b>na</b>me (`app.example.com`) <b>h</b>as <b>a</b> **public** <b>zo</b>ne <b>answe</b>ring <b>wi</b>th <b>pub</b>lic IPs <b>f</b>or <b>inte</b>rnet <b>use</b>rs <b>a</b>nd <b>a</b> **private** <b>zo</b>ne <b>answe</b>ring <b>wi</b>th <b>priv</b>ate IPs <b>f</b>or <b>inte</b>rnal <b>use</b>rs.
- **Interface VPC endpoints from on-prem**: <b>wh</b>en <b>o</b>n-<b>pr</b>em <b>reac</b>hes AWS <b>serv</b>ices <b>thro</b>ugh **PrivateLink endpoints**, <b>o</b>n-<b>pr</b>em DNS <b>mu</b>st <b>forw</b>ard <b>tho</b>se <b>serv</b>ice <b>nam</b>es <b>t</b>o <b>t</b>he <b>inbo</b>und <b>endp</b>oint <b>s</b>o <b>th</b>ey <b>reso</b>lve <b>t</b>o <b>t</b>he <b>priv</b>ate <b>endp</b>oint IPs.
- **Route 53 Resolver DNS Firewall**: <b>blo</b>ck <b>o</b>r <b>all</b>ow <b>doma</b>ins <b>i</b>n <b>outb</b>ound DNS <b>quer</b>ies (<b>sto</b>ps <b>malw</b>are <b>call</b>ing <b>ho</b>me). <b>Al</b>so **query logging** <b>a</b>nd **DNSSEC** <b>valid</b>ation.

**Exam traps**
- "<b>O</b>n-<b>pr</b>em <b>serv</b>ers <b>mu</b>st <b>reso</b>lve <b>nam</b>es <b>i</b>n <b>a</b>n AWS <b>priv</b>ate <b>hos</b>ted <b>zo</b>ne" → **inbound endpoint + on-prem conditional forwarders**.
- "<b>Hund</b>reds <b>o</b>f VPCs <b>mu</b>st <b>reso</b>lve <b>o</b>n-<b>pr</b>em <b>nam</b>es" → **outbound endpoint in a shared-services VPC + forwarding rules shared through RAM** (<b>o</b>r <b>Rou</b>te 53 <b>Prof</b>iles).
- <b>Mix</b>ing <b>u</b>p <b>inbo</b>und <b>a</b>nd <b>outb</b>ound <b>i</b>s <b>t</b>he <b>mo</b>st <b>com</b>mon <b>tr</b>ap: **inbound = queries coming into AWS**.

### Hybrid compute: AWS outside the Region (skill 1.3.5) `[also: SAA]`

<b>Somet</b>imes <b>comp</b>ute <b>mu</b>st <b>r</b>un **outside an AWS Region**: <b>da</b>ta <b>th</b>at <b>lega</b>lly <b>c</b>an't <b>lea</b>ve <b>t</b>he <b>buil</b>ding, <b>a</b> <b>fact</b>ory <b>need</b>ing <b>millis</b>econd <b>respo</b>nses <b>fr</b>om <b>loc</b>al <b>mach</b>ines, <b>o</b>r <b>use</b>rs <b>i</b>n <b>a</b> <b>ci</b>ty <b>f</b>ar <b>fr</b>om <b>a</b> <b>Reg</b>ion.

| <b>Opt</b>ion | <b>Wh</b>at <b>i</b>t <b>i</b>s | <b>U</b>se <b>i</b>t <b>wh</b>en |
|---|---|---|
| **AWS Outposts** (<b>rac</b>ks <b>o</b>r 1U/2U <b>serv</b>ers) | AWS-<b>own</b>ed <b>hard</b>ware **installed in your data center**, <b>mana</b>ged <b>b</b>y AWS, <b>runn</b>ing <b>t</b>he <b>sa</b>me APIs: EC2, EBS, S3 <b>o</b>n <b>Outp</b>osts, ECS/EKS, RDS <b>o</b>n <b>Outp</b>osts | <b>Da</b>ta <b>resid</b>ency (<b>da</b>ta <b>sta</b>ys <b>o</b>n-<b>si</b>te), <b>ve</b>ry <b>l</b>ow <b>late</b>ncy <b>t</b>o <b>loc</b>al <b>syst</b>ems, <b>loc</b>al <b>proce</b>ssing. <b>Nee</b>ds <b>a</b> <b>li</b>nk <b>ba</b>ck <b>t</b>o <b>i</b>ts <b>par</b>ent <b>Reg</b>ion <b>f</b>or <b>manag</b>ement |
| **AWS Local Zones** | <b>Sma</b>ll AWS <b>sit</b>es <b>i</b>n **big cities**, <b>a</b>n <b>exten</b>sion <b>o</b>f <b>a</b> <b>Reg</b>ion | <b>Sin</b>gle-<b>dig</b>it-<b>m</b>s <b>late</b>ncy <b>f</b>or **end users** <b>i</b>n <b>th</b>at <b>ci</b>ty (<b>med</b>ia <b>rende</b>ring, <b>gam</b>ing, VDI). <b>On</b>ly <b>a</b> <b>sub</b>set <b>o</b>f <b>serv</b>ices |
| **AWS Wavelength** | AWS <b>comp</b>ute <b>ins</b>ide **5G carrier networks** | <b>Ult</b>ra-<b>l</b>ow <b>late</b>ncy <b>f</b>or <b>mob</b>ile <b>devi</b>ces |
| **Amazon ECS Anywhere** | <b>Regi</b>ster **your own servers** <b>in</b>to <b>a</b>n ECS <b>clus</b>ter; <b>t</b>he <b>cont</b>rol <b>pla</b>ne <b>sta</b>ys <b>i</b>n AWS | <b>R</b>un <b>conta</b>iners <b>o</b>n <b>exis</b>ting <b>o</b>n-<b>pr</b>em <b>o</b>r <b>fact</b>ory <b>hard</b>ware, <b>mana</b>ged <b>fr</b>om AWS |
| **Amazon EKS Anywhere** | **Self-managed** <b>Kuber</b>netes (EKS-<b>compa</b>tible) <b>o</b>n <b>yo</b>ur VMware <b>o</b>r <b>ba</b>re <b>met</b>al | <b>Ful</b>ly <b>o</b>n-<b>pr</b>em <b>Kuber</b>netes, <b>inclu</b>ding <b>discon</b>nected <b>sit</b>es |
| **EKS Hybrid Nodes** | <b>Yo</b>ur <b>o</b>n-<b>pr</b>em <b>serv</b>ers <b>jo</b>in <b>a</b>n **EKS cluster whose control plane runs in AWS** | <b>Unif</b>ied <b>Kuber</b>netes <b>acr</b>oss <b>clo</b>ud <b>a</b>nd <b>o</b>n-<b>pr</b>em |
| **VMware Cloud on AWS** | <b>Yo</b>ur vSphere <b>enviro</b>nment <b>runn</b>ing <b>o</b>n AWS <b>hard</b>ware | <b>Li</b>ft-<b>a</b>nd-<b>shi</b>ft VMware <b>with</b>out <b>chan</b>ging <b>too</b>ls |

**Exam traps**
- "<b>Da</b>ta <b>mu</b>st <b>st</b>ay <b>o</b>n-<b>pr</b>em <b>f</b>or <b>regul</b>ation <b>b</b>ut <b>u</b>se AWS APIs <b>a</b>nd <b>serv</b>ices <b>loca</b>lly" → **Outposts**.
- "<b>R</b>un <b>conta</b>iners <b>o</b>n <b>fact</b>ory <b>serv</b>ers, <b>mana</b>ged <b>fr</b>om AWS" → **ECS Anywhere** <b>o</b>r **EKS Hybrid Nodes**.
- "<b>Ult</b>ra-<b>l</b>ow <b>late</b>ncy <b>f</b>or <b>use</b>rs <b>i</b>n <b>a</b> <b>spec</b>ific <b>ci</b>ty" → **Local Zone**.

---

## Task 1.4: Network architectures

### Basics you need first

- <b>A</b> **VPC** (<b>Virt</b>ual <b>Priv</b>ate <b>Clo</b>ud) <b>i</b>s <b>yo</b>ur <b>priv</b>ate <b>netw</b>ork <b>i</b>n <b>a</b> <b>Reg</b>ion, <b>defi</b>ned <b>b</b>y <b>a</b>n IP <b>ran</b>ge <b>writ</b>ten <b>i</b>n **CIDR** <b>nota</b>tion: `10.0.0.0/16` <b>mea</b>ns <b>t</b>he <b>fir</b>st 16 <b>bi</b>ts <b>a</b>re <b>fix</b>ed, <b>giv</b>ing 65,536 <b>addre</b>sses. <b>A</b> <b>big</b>ger <b>num</b>ber <b>aft</b>er <b>t</b>he <b>sla</b>sh <b>mea</b>ns <b>a</b> <b>smal</b>ler <b>ran</b>ge (`/24` = 256 <b>addre</b>sses).
- <b>A</b> VPC <b>i</b>s <b>divi</b>ded <b>in</b>to **subnets**, <b>ea</b>ch <b>i</b>n <b>o</b>ne **Availability Zone (AZ)**, <b>a</b> <b>sepa</b>rate <b>da</b>ta <b>cen</b>ter <b>gro</b>up <b>wit</b>hin <b>t</b>he <b>Reg</b>ion. <b>A</b> *<b>pub</b>lic* <b>sub</b>net <b>h</b>as <b>a</b> <b>rou</b>te <b>t</b>o <b>a</b>n **Internet Gateway**. <b>A</b> *<b>priv</b>ate* <b>sub</b>net <b>doe</b>sn't, <b>a</b>nd <b>reac</b>hes <b>t</b>he <b>inte</b>rnet <b>outb</b>ound <b>thro</b>ugh <b>a</b> **NAT gateway**.
- **Route tables** <b>dec</b>ide <b>whe</b>re <b>traf</b>fic <b>f</b>or <b>ea</b>ch <b>destin</b>ation <b>ran</b>ge <b>go</b>es.
- **Security groups** <b>a</b>re <b>firew</b>alls <b>o</b>n <b>ea</b>ch <b>netw</b>ork <b>inter</b>face. <b>Th</b>ey're **stateful** (<b>ret</b>urn <b>traf</b>fic <b>i</b>s <b>automat</b>ically <b>allo</b>wed) <b>a</b>nd <b>supp</b>ort <b>all</b>ow <b>rul</b>es <b>on</b>ly. **Network ACLs (NACLs)** <b>a</b>re <b>firew</b>alls <b>a</b>t <b>t</b>he <b>sub</b>net <b>ed</b>ge. <b>Th</b>ey're **stateless** (<b>ret</b>urn <b>traf</b>fic <b>mu</b>st <b>b</b>e <b>expli</b>citly <b>allo</b>wed) <b>a</b>nd <b>supp</b>ort <b>all</b>ow <b>a</b>nd <b>de</b>ny <b>rul</b>es.

### Connecting many VPCs and accounts (skill 1.4.1) `[also: ANS, SAA]`

<b>Compa</b>nies <b>e</b>nd <b>u</b>p <b>wi</b>th <b>hund</b>reds <b>o</b>f VPCs <b>acr</b>oss <b>acco</b>unts <b>a</b>nd <b>Regi</b>ons. <b>H</b>ow <b>sho</b>uld <b>th</b>ey <b>conn</b>ect?

**VPC peering: a direct private link between two VPCs.**
- 1:1, <b>wor</b>ks <b>acr</b>oss <b>acco</b>unts <b>a</b>nd <b>Regi</b>ons, <b>a</b>nd **has no hourly or per-GB processing fee** (<b>y</b>ou <b>p</b>ay <b>nor</b>mal <b>da</b>ta <b>tran</b>sfer <b>on</b>ly). <b>Fu</b>ll <b>bandw</b>idth.
- **Not transitive**: <b>i</b>f <b>A</b> <b>pee</b>rs <b>wi</b>th <b>B</b> <b>a</b>nd <b>B</b> <b>wi</b>th <b>C</b>, <b>A</b> **cannot** <b>rea</b>ch <b>C</b> <b>thro</b>ugh <b>B</b>. <b>F</b>or <b>N</b> VPCs <b>t</b>o <b>a</b>ll <b>ta</b>lk, <b>y</b>ou <b>ne</b>ed <b>N</b>×(<b>N</b>−1)/2 <b>peer</b>ings, <b>s</b>o 100 VPCs <b>mea</b>ns 4,950. <b>I</b>t <b>doe</b>sn't <b>sca</b>le.
- **Overlapping CIDRs can't be peered.**

**AWS Transit Gateway (TGW): a regional hub router.**
- <b>Eve</b>ry VPC, VPN <b>a</b>nd DX <b>atta</b>ches <b>t</b>o <b>t</b>he TGW <b>on</b>ce. <b>Rout</b>ing **is transitive**: <b>anyt</b>hing <b>c</b>an <b>rea</b>ch <b>anyt</b>hing <b>t</b>he <b>rou</b>te <b>tab</b>les <b>all</b>ow (*<b>h</b>ub-<b>a</b>nd-<b>spo</b>ke*).
- **Multiple route tables** <b>cre</b>ate <b>segm</b>ents: <b>pr</b>od VPCs <b>assoc</b>iate <b>wi</b>th <b>t</b>he <b>pr</b>od <b>tab</b>le <b>a</b>nd <b>c</b>an't <b>rea</b>ch <b>d</b>ev.
- <b>Int</b>er-<b>Reg</b>ion **TGW peering**, <b>shar</b>ing <b>acr</b>oss <b>acco</b>unts <b>v</b>ia RAM, **multicast** <b>supp</b>ort.
- <b>Cos</b>ts: <b>p</b>er <b>attac</b>hment-<b>ho</b>ur **plus a per-GB data processing fee**, <b>s</b>o <b>i</b>t's <b>mo</b>re <b>expen</b>sive <b>th</b>an <b>peer</b>ing <b>f</b>or <b>hea</b>vy <b>traf</b>fic <b>betw</b>een <b>t</b>wo VPCs.

**AWS Cloud WAN: a global network defined by policy.**
- <b>Y</b>ou <b>wri</b>te <b>a</b> **core network policy** (JSON) <b>descr</b>ibing **segments** (<b>pr</b>od, <b>d</b>ev, <b>sha</b>red), <b>t</b>he <b>Regi</b>ons <b>incl</b>uded, <b>a</b>nd **attachment policies** <b>th</b>at <b>automat</b>ically <b>p</b>ut <b>a</b> <b>n</b>ew VPC <b>in</b>to <b>t</b>he <b>rig</b>ht <b>segm</b>ent <b>bas</b>ed <b>o</b>n <b>i</b>ts <b>ta</b>gs.
- AWS <b>bui</b>lds <b>a</b>nd <b>mana</b>ges <b>t</b>he <b>glo</b>bal <b>mul</b>ti-<b>Reg</b>ion <b>netw</b>ork <b>f</b>or <b>y</b>ou (<b>bui</b>lt <b>o</b>n TGW <b>conc</b>epts).
- <b>F</b>or <b>glo</b>bal <b>enterp</b>rises <b>th</b>at <b>wou</b>ld <b>other</b>wise <b>man</b>age <b>ma</b>ny TGWs <b>a</b>nd <b>peer</b>ings <b>b</b>y <b>ha</b>nd.

**AWS PrivateLink: share one service, not a whole network.**
- <b>A</b> <b>prov</b>ider <b>pu</b>ts <b>a</b> <b>serv</b>ice <b>beh</b>ind <b>a</b>n **NLB** (<b>o</b>r GWLB) <b>a</b>nd <b>crea</b>tes <b>a</b>n **endpoint service**. <b>Consu</b>mers <b>cre</b>ate <b>a</b>n **interface VPC endpoint** <b>i</b>n <b>the</b>ir VPC, <b>whi</b>ch <b>appe</b>ars <b>a</b>s <b>a</b> <b>priv</b>ate IP <b>addr</b>ess <b>the</b>re.
- <b>Traf</b>fic <b>i</b>s **one-way**: <b>consu</b>mers <b>c</b>an <b>ca</b>ll <b>t</b>he <b>serv</b>ice, <b>b</b>ut <b>t</b>he <b>prov</b>ider <b>c</b>an't <b>rea</b>ch <b>in</b>to <b>cons</b>umer VPCs. **Overlapping CIDRs are fine**, <b>beca</b>use <b>on</b>ly <b>t</b>he <b>endp</b>oint IP <b>liv</b>es <b>i</b>n <b>t</b>he <b>cons</b>umer's VPC.
- <b>Th</b>is <b>i</b>s <b>h</b>ow SaaS <b>vend</b>ors <b>exp</b>ose <b>serv</b>ices <b>priva</b>tely, <b>a</b>nd <b>h</b>ow AWS <b>serv</b>ices <b>thems</b>elves <b>a</b>re <b>reac</b>hed <b>priva</b>tely (<b>inter</b>face <b>endpo</b>ints <b>f</b>or SQS, KMS, <b>Bedr</b>ock <b>a</b>nd <b>s</b>o <b>o</b>n).

**Amazon VPC Lattice**: <b>serv</b>ice-<b>lev</b>el <b>connec</b>tivity <b>wi</b>th IAM <b>au</b>th <b>acr</b>oss VPCs <b>a</b>nd <b>acco</b>unts (<b>cove</b>red <b>i</b>n <b>ski</b>ll 1.1.7).

**VPC sharing (RAM)**: <b>a</b> <b>cent</b>ral <b>netw</b>ork <b>acco</b>unt <b>ow</b>ns <b>o</b>ne VPC <b>a</b>nd **shares its subnets** <b>wi</b>th <b>oth</b>er <b>acco</b>unts, <b>whi</b>ch <b>lau</b>nch <b>resou</b>rces <b>dire</b>ctly <b>in</b>to <b>tho</b>se <b>subn</b>ets. <b>Few</b>er VPCs <b>t</b>o <b>conn</b>ect, <b>netw</b>ork <b>mana</b>ged <b>centr</b>ally, <b>a</b>nd <b>ea</b>ch <b>acco</b>unt <b>sti</b>ll <b>ow</b>ns <b>i</b>ts <b>o</b>wn <b>resou</b>rces.

| <b>Ne</b>ed | <b>Cho</b>ose |
|---|---|
| 2–3 VPCs, <b>hea</b>vy <b>traf</b>fic, <b>low</b>est <b>co</b>st | **VPC peering** |
| <b>Ma</b>ny VPCs + VPN/DX, <b>segmen</b>tation | **Transit Gateway** |
| <b>Glo</b>bal, <b>ma</b>ny <b>Regi</b>ons, <b>pol</b>icy-<b>dri</b>ven | **Cloud WAN** |
| <b>Exp</b>ose <b>o</b>ne <b>serv</b>ice <b>t</b>o <b>oth</b>er VPCs/<b>acco</b>unts, <b>overla</b>pping CIDRs | **PrivateLink** |
| <b>Microse</b>rvices <b>wi</b>th <b>p</b>er-<b>requ</b>est IAM <b>au</b>th | **VPC Lattice** |
| <b>Cent</b>ral <b>te</b>am <b>ru</b>ns <b>t</b>he <b>netw</b>ork, <b>a</b>pp <b>tea</b>ms <b>ju</b>st <b>dep</b>loy | **VPC sharing** |

**Exam traps**
- "<b>Conn</b>ect 500 VPCs <b>a</b>nd <b>o</b>n-<b>pr</b>em <b>wi</b>th <b>segmen</b>tation" → **TGW** (<b>o</b>r **Cloud WAN** <b>i</b>f <b>glo</b>bal <b>a</b>nd <b>pol</b>icy-<b>bas</b>ed).
- "<b>Exp</b>ose <b>a</b>n <b>inte</b>rnal <b>serv</b>ice <b>t</b>o <b>oth</b>er <b>tea</b>ms' VPCs <b>th</b>at <b>ha</b>ve <b>overla</b>pping CIDRs" → **PrivateLink**.
- "<b>T</b>wo VPCs <b>wi</b>th <b>hea</b>vy <b>traf</b>fic, <b>low</b>est <b>co</b>st" → **peering**.

### VPC design, IP planning and segmentation (skill 1.4.2) `[also: ANS]`

**Subnet layout.** <b>A</b> <b>stan</b>dard <b>produ</b>ction VPC <b>spa</b>ns **3 AZs**, <b>a</b>nd <b>i</b>n <b>ea</b>ch AZ <b>h</b>as:
- **Public** <b>subn</b>ets: <b>lo</b>ad <b>balan</b>cers <b>a</b>nd NAT <b>gate</b>ways <b>on</b>ly.
- **Private app** <b>subn</b>ets: EC2, <b>conta</b>iners, <b>Lam</b>bda ENIs.
- **Private data / isolated** <b>subn</b>ets: <b>datab</b>ases, <b>wi</b>th <b>n</b>o <b>inte</b>rnet <b>rou</b>te <b>a</b>t <b>a</b>ll.
- <b>Sma</b>ll **TGW attachment** <b>subn</b>ets (`/28`) <b>a</b>nd **firewall** <b>subn</b>ets <b>i</b>f <b>y</b>ou <b>insp</b>ect <b>traf</b>fic.

<b>Si</b>ze <b>gener</b>ously. EKS <b>giv</b>es **every pod a VPC IP**, <b>a</b>nd <b>Lam</b>bda <b>a</b>nd <b>oth</b>er <b>serv</b>ices <b>cre</b>ate ENIs, <b>s</b>o IP <b>exhau</b>stion <b>i</b>s <b>a</b> <b>com</b>mon <b>re</b>al <b>prob</b>lem.

**Amazon VPC IPAM (IP Address Manager).**
<b>I</b>f 300 <b>acco</b>unts <b>ea</b>ch <b>pi</b>ck <b>the</b>ir <b>o</b>wn CIDRs, <b>soo</b>ner <b>o</b>r <b>lat</b>er <b>t</b>wo <b>over</b>lap, <b>a</b>nd <b>tho</b>se VPCs <b>c</b>an <b>nev</b>er <b>b</b>e <b>pee</b>red <b>o</b>r <b>rou</b>ted <b>toge</b>ther. IPAM <b>prev</b>ents <b>th</b>is:
- <b>Cre</b>ate <b>hierar</b>chical **pools** (<b>f</b>or <b>exam</b>ple <b>t</b>op <b>lev</b>el `10.0.0.0/8` → <b>p</b>er <b>Reg</b>ion → <b>p</b>er <b>enviro</b>nment).
- **Allocation rules** (<b>allo</b>wed <b>siz</b>es, <b>requ</b>ired <b>ta</b>gs), <b>a</b>nd <b>n</b>ew VPCs **automatically get a non-overlapping CIDR** <b>fr</b>om <b>t</b>he <b>rig</b>ht <b>po</b>ol.
- <b>Over</b>lap <b>detec</b>tion, <b>utiliz</b>ation <b>monit</b>oring, <b>pub</b>lic IP <b>insi</b>ghts, BYOIP <b>manag</b>ement. <b>Integ</b>rates <b>wi</b>th AWS <b>Organiz</b>ations <b>s</b>o <b>i</b>t <b>cov</b>ers <b>eve</b>ry <b>acco</b>unt.

**Segmentation** (<b>keep</b>ing <b>enviro</b>nments <b>o</b>r <b>da</b>ta <b>clas</b>ses <b>apa</b>rt): <b>sepa</b>rate VPCs/<b>acco</b>unts <b>p</b>er <b>enviro</b>nment, TGW <b>rou</b>te <b>tab</b>les, <b>secu</b>rity <b>gro</b>ups, NACLs, <b>a</b>nd **isolated subnets** <b>th</b>at <b>rea</b>ch AWS <b>serv</b>ices <b>on</b>ly <b>thro</b>ugh VPC <b>endpo</b>ints.

**Exam trap:** "<b>Prev</b>ent <b>overla</b>pping CIDRs <b>acr</b>oss 300 <b>acco</b>unts" → **IPAM pools with allocation rules**.

### Network security architectures (skill 1.4.3) `[also: SCS]`

<b>Traf</b>fic <b>direc</b>tions:
- **North-south**: <b>i</b>n <b>fr</b>om <b>o</b>r <b>o</b>ut <b>t</b>o <b>t</b>he <b>inte</b>rnet.
- **East-west**: <b>betw</b>een <b>yo</b>ur <b>o</b>wn VPCs <b>a</b>nd <b>workl</b>oads.

<b>Bo</b>th <b>m</b>ay <b>ne</b>ed <b>inspe</b>ction.

<b>Lay</b>ers <b>o</b>f <b>defe</b>nse, <b>fr</b>om <b>t</b>he <b>outs</b>ide <b>i</b>n:
1. **Edge**: CloudFront + **AWS WAF** (<b>W</b>eb <b>Applic</b>ation <b>Fire</b>wall: <b>blo</b>cks SQL <b>injec</b>tion, XSS <b>a</b>nd <b>b</b>ad <b>bo</b>ts, <b>wi</b>th <b>ra</b>te <b>limi</b>ting) + **AWS Shield** (DDoS <b>prote</b>ction; <b>Shi</b>eld <b>Adva</b>nced <b>ad</b>ds 24/7 <b>resp</b>onse <b>supp</b>ort <b>a</b>nd <b>co</b>st <b>prote</b>ction).
2. **Inspection of traffic**:
   - **AWS Network Firewall**: <b>a</b> <b>mana</b>ged <b>stat</b>eful <b>fire</b>wall <b>a</b>nd **IPS** (<b>Intru</b>sion <b>Preve</b>ntion <b>Sys</b>tem), <b>wi</b>th <b>Suri</b>cata-<b>compa</b>tible <b>rul</b>es, <b>dom</b>ain <b>all</b>ow/<b>de</b>ny <b>lis</b>ts <b>a</b>nd TLS <b>inspe</b>ction.
   - **Gateway Load Balancer (GWLB)**: <b>wh</b>en <b>y</b>ou <b>mu</b>st <b>u</b>se **third-party appliances** (<b>Pa</b>lo <b>Al</b>to, <b>Fort</b>inet). <b>I</b>t <b>distri</b>butes <b>traf</b>fic <b>transpa</b>rently <b>t</b>o <b>a</b> <b>fle</b>et <b>o</b>f <b>appli</b>ances (<b>usi</b>ng GENEVE <b>encapsu</b>lation) <b>a</b>nd <b>sca</b>les <b>th</b>em.
3. **Centralized egress**: <b>inst</b>ead <b>o</b>f <b>a</b> NAT <b>gate</b>way <b>i</b>n <b>eve</b>ry VPC, <b>se</b>nd <b>a</b>ll <b>outb</b>ound <b>inte</b>rnet <b>traf</b>fic <b>v</b>ia TGW <b>t</b>o <b>o</b>ne **egress VPC** <b>wi</b>th NAT <b>gate</b>ways <b>a</b>nd <b>Netw</b>ork <b>Fire</b>wall <b>doi</b>ng **domain filtering** ("<b>on</b>ly `*.amazonaws.com` <b>a</b>nd `github.com`").
4. **Centralized east-west inspection**: <b>a</b>n **inspection VPC** <b>atta</b>ched <b>t</b>o TGW, <b>wi</b>th <b>rou</b>te <b>tab</b>les <b>send</b>ing VPC-<b>t</b>o-VPC <b>traf</b>fic <b>thro</b>ugh <b>t</b>he <b>fire</b>wall. <b>Tu</b>rn <b>o</b>n **TGW appliance mode** <b>o</b>n <b>t</b>he <b>inspe</b>ction <b>attac</b>hment <b>s</b>o <b>bo</b>th <b>direc</b>tions <b>o</b>f <b>a</b> <b>conne</b>ction <b>g</b>o <b>thro</b>ugh <b>t</b>he **same AZ's** <b>fire</b>wall. <b>Other</b>wise <b>a</b> <b>stat</b>eful <b>fire</b>wall <b>se</b>es <b>on</b>ly <b>ha</b>lf <b>t</b>he <b>conver</b>sation <b>a</b>nd <b>dro</b>ps <b>i</b>t.
5. **Inside the VPC**: <b>secu</b>rity <b>gro</b>ups <b>f</b>or <b>mic</b>ro-<b>segmen</b>tation (<b>all</b>ow <b>b</b>y <b>refere</b>ncing <b>oth</b>er <b>secu</b>rity <b>gro</b>ups), NACLs <b>a</b>s <b>sub</b>net <b>guard</b>rails, **Route 53 Resolver DNS Firewall**.
6. **Visibility**: **VPC Flow Logs** <b>rec</b>ord <b>acce</b>pted <b>a</b>nd <b>reje</b>cted <b>connec</b>tions.

**Exam traps**
- "<b>Insp</b>ect <b>a</b>ll <b>traf</b>fic <b>betw</b>een VPCs <b>a</b>nd <b>t</b>o <b>t</b>he <b>inte</b>rnet <b>wi</b>th <b>a</b> <b>mana</b>ged IPS" → **centralized inspection VPC with Network Firewall + TGW appliance mode**.
- "<b>Mu</b>st <b>u</b>se <b>exis</b>ting <b>Pa</b>lo <b>Al</b>to <b>appli</b>ances" → **GWLB**.
- "<b>Asymm</b>etric <b>traf</b>fic <b>drop</b>ped <b>b</b>y <b>fire</b>wall" → **turn on appliance mode**.

### IPv6 and dual stack (skill 1.4.4) `[also: ANS]`

**Why it matters.** IPv4 <b>addre</b>sses <b>a</b>re <b>sca</b>rce. AWS **charges for every public IPv4 address**, <b>a</b>nd <b>b</b>ig EKS <b>clus</b>ters <b>r</b>un <b>o</b>ut <b>o</b>f <b>priv</b>ate IPv4 <b>spa</b>ce. IPv6 <b>h</b>as <b>effect</b>ively <b>unlim</b>ited <b>addre</b>sses.

**Dual stack** = <b>resou</b>rces <b>ha</b>ve <b>bo</b>th IPv4 <b>a</b>nd IPv6. <b>Migra</b>tion <b>ste</b>ps:
1. <b>A</b>dd <b>a</b>n IPv6 <b>blo</b>ck <b>t</b>o <b>t</b>he VPC (<b>Ama</b>zon-<b>prov</b>ided `/56`, <b>o</b>r <b>yo</b>ur <b>o</b>wn <b>ran</b>ge <b>v</b>ia IPAM/BYOIPv6) <b>a</b>nd <b>a</b> `/64` <b>t</b>o <b>ea</b>ch <b>sub</b>net.
2. <b>Upd</b>ate <b>rou</b>te <b>tab</b>les: `::/0` → **Internet Gateway** <b>f</b>or <b>pub</b>lic <b>subn</b>ets. <b>F</b>or <b>priv</b>ate <b>subn</b>ets <b>u</b>se <b>a</b>n **egress-only Internet Gateway**: IPv6 <b>h</b>as <b>n</b>o NAT, <b>a</b>nd <b>th</b>is <b>gate</b>way <b>all</b>ows <b>outb</b>ound <b>connec</b>tions <b>b</b>ut <b>blo</b>cks <b>inbo</b>und <b>on</b>es, <b>whi</b>ch <b>i</b>s <b>t</b>he IPv6 <b>equiv</b>alent <b>o</b>f <b>a</b> NAT <b>gate</b>way.
3. <b>A</b>dd IPv6 <b>rul</b>es <b>t</b>o <b>secu</b>rity <b>gro</b>ups <b>a</b>nd NACLs.
4. <b>Ena</b>ble <b>du</b>al <b>sta</b>ck <b>o</b>n ALB/NLB/CloudFront/API <b>Gate</b>way, <b>a</b>nd <b>a</b>dd <b>Rou</b>te 53 **AAAA** <b>reco</b>rds (<b>t</b>he IPv6 <b>vers</b>ion <b>o</b>f <b>A</b> <b>reco</b>rds).
5. <b>Che</b>ck <b>t</b>he <b>applic</b>ation <b>hand</b>les IPv6 <b>addre</b>sses (<b>pars</b>ing, <b>logg</b>ing, <b>all</b>ow-<b>lis</b>ts).

**IPv6-only subnets** <b>f</b>or <b>n</b>ew <b>workl</b>oads <b>avo</b>id IPv4 <b>enti</b>rely. <b>T</b>o <b>rea</b>ch <b>serv</b>ices <b>th</b>at <b>on</b>ly <b>ha</b>ve IPv4:
- **DNS64**: <b>Rou</b>te 53 <b>Reso</b>lver <b>tur</b>ns <b>a</b>n IPv4-<b>on</b>ly <b>ans</b>wer <b>in</b>to <b>a</b> <b>synthe</b>sized IPv6 <b>addr</b>ess (<b>wi</b>th <b>pre</b>fix `64:ff9b::/96`).
- **NAT64**: <b>t</b>he NAT <b>gate</b>way <b>trans</b>lates <b>traf</b>fic <b>t</b>o <b>th</b>at <b>synthe</b>sized <b>addr</b>ess <b>in</b>to IPv4.

**Exam traps**
- "EKS <b>clus</b>ter <b>runn</b>ing <b>o</b>ut <b>o</b>f IPv4 <b>addre</b>sses" → **IPv6 EKS cluster** (<b>o</b>r <b>pre</b>fix <b>deleg</b>ation / <b>ext</b>ra CIDRs).
- "IPv6-<b>on</b>ly <b>workl</b>oads <b>mu</b>st <b>ca</b>ll IPv4-<b>on</b>ly APIs" → **DNS64 + NAT64**.
- "<b>Priv</b>ate IPv6 <b>insta</b>nces <b>ne</b>ed <b>outb</b>ound <b>inte</b>rnet <b>on</b>ly" → **egress-only Internet Gateway**.

### Global traffic routing (skill 1.4.5) `[also: ANS, SAA]`

<b>Wh</b>en <b>a</b>n <b>a</b>pp <b>ru</b>ns <b>i</b>n <b>seve</b>ral <b>Regi</b>ons, <b>somet</b>hing <b>mu</b>st <b>se</b>nd <b>ea</b>ch <b>us</b>er <b>t</b>o <b>t</b>he <b>rig</b>ht <b>o</b>ne <b>a</b>nd <b>fa</b>il <b>ov</b>er <b>wh</b>en <b>a</b> <b>Reg</b>ion <b>bre</b>aks.

**Amazon Route 53 (DNS-based routing).** <b>Ea</b>ch <b>us</b>er's DNS <b>que</b>ry <b>ge</b>ts <b>a</b>n <b>ans</b>wer <b>cho</b>sen <b>b</b>y <b>a</b> **routing policy**:

| <b>Pol</b>icy | <b>Answ</b>ers <b>wi</b>th… | <b>U</b>se |
|---|---|---|
| **Simple** | <b>O</b>ne <b>rec</b>ord | <b>Sin</b>gle <b>reso</b>urce |
| **Failover** | <b>Prim</b>ary <b>whi</b>le <b>heal</b>thy, <b>el</b>se <b>secon</b>dary | <b>Act</b>ive-<b>pass</b>ive DR |
| **Latency** | <b>T</b>he <b>Reg</b>ion <b>wi</b>th <b>t</b>he <b>low</b>est <b>late</b>ncy <b>f</b>or <b>th</b>at <b>us</b>er | <b>Mul</b>ti-<b>Reg</b>ion <b>perfor</b>mance |
| **Geolocation** | <b>Bas</b>ed <b>o</b>n <b>t</b>he <b>us</b>er's <b>coun</b>try/<b>conti</b>nent | <b>Leg</b>al/<b>cont</b>ent <b>rul</b>es <b>p</b>er <b>coun</b>try |
| **Geoproximity** | <b>Bas</b>ed <b>o</b>n <b>dist</b>ance, <b>adjus</b>table <b>wi</b>th <b>a</b> **bias** | <b>Shi</b>ft <b>mo</b>re <b>use</b>rs <b>t</b>o <b>a</b> <b>Reg</b>ion |
| **Weighted** | <b>Spl</b>it <b>b</b>y <b>perce</b>ntage | <b>Can</b>ary (10% <b>t</b>o <b>n</b>ew <b>Reg</b>ion), <b>grad</b>ual <b>migra</b>tion |
| **Multivalue** | <b>U</b>p <b>t</b>o 8 <b>heal</b>thy IPs | <b>Sim</b>ple <b>cli</b>ent-<b>si</b>de <b>lo</b>ad <b>sprea</b>ding |
| **IP-based** | <b>Bas</b>ed <b>o</b>n <b>t</b>he <b>us</b>er's IP <b>ran</b>ge (CIDR) | <b>Rou</b>te <b>spec</b>ific ISPs/<b>netw</b>orks |

**Health checks** <b>rem</b>ove <b>unhea</b>lthy <b>endpo</b>ints <b>fr</b>om <b>answ</b>ers, <b>a</b>nd *<b>calcu</b>lated* <b>hea</b>lth <b>che</b>cks <b>comb</b>ine <b>seve</b>ral <b>che</b>cks. **Route 53 Application Recovery Controller (ARC)** <b>ad</b>ds **routing controls**: <b>hig</b>hly <b>reli</b>able <b>o</b>n/<b>o</b>ff <b>swit</b>ches <b>f</b>or <b>fail</b>ing <b>ov</b>er <b>betw</b>een <b>Regi</b>ons, <b>oper</b>ated <b>thro</b>ugh <b>a</b> <b>da</b>ta <b>pla</b>ne <b>th</b>at <b>kee</b>ps <b>work</b>ing <b>ev</b>en <b>dur</b>ing <b>a</b>n <b>out</b>age.

<b>T</b>he <b>weak</b>ness <b>o</b>f DNS <b>fail</b>over <b>i</b>s **caching**. <b>Clie</b>nts <b>a</b>nd <b>resol</b>vers <b>cac</b>he <b>answ</b>ers <b>f</b>or <b>t</b>he TTL (<b>somet</b>imes <b>lon</b>ger), <b>s</b>o <b>fail</b>over <b>c</b>an <b>ta</b>ke <b>minu</b>tes.

**AWS Global Accelerator (network-based routing).**
- <b>Y</b>ou <b>g</b>et **2 static anycast IPs**. <b>Use</b>rs <b>conn</b>ect <b>t</b>o <b>t</b>he <b>near</b>est AWS <b>ed</b>ge <b>loca</b>tion, <b>a</b>nd <b>traf</b>fic <b>rid</b>es <b>t</b>he AWS <b>back</b>bone <b>t</b>o <b>t</b>he <b>be</b>st <b>heal</b>thy <b>Regi</b>onal <b>endp</b>oint (ALB, NLB, EC2, <b>Elas</b>tic IP).
- **Failover happens in seconds** <b>beca</b>use <b>t</b>he IPs <b>nev</b>er <b>cha</b>nge, <b>s</b>o DNS <b>cach</b>ing <b>doe</b>sn't <b>mat</b>ter.
- **Endpoint groups** <b>p</b>er <b>Reg</b>ion, <b>wi</b>th **traffic dials** (<b>se</b>nd <b>X</b>% <b>t</b>o <b>a</b> <b>Reg</b>ion) <b>a</b>nd <b>endp</b>oint <b>weig</b>hts. <b>Wor</b>ks <b>f</b>or **TCP and UDP** (<b>gam</b>ing, VoIP, IoT). <b>Opti</b>onal **client affinity**.

**Amazon CloudFront**: <b>f</b>or HTTP(<b>S</b>) <b>cont</b>ent, <b>cach</b>ing <b>a</b>t <b>t</b>he <b>ed</b>ge <b>pl</b>us **origin failover** (<b>ori</b>gin <b>gro</b>ups: <b>i</b>f <b>t</b>he <b>prim</b>ary <b>retu</b>rns <b>err</b>ors, <b>ret</b>ry <b>t</b>he <b>secon</b>dary).

**Exam traps**
- "<b>Fa</b>il <b>ov</b>er <b>betw</b>een <b>Regi</b>ons <b>wit</b>hin <b>seco</b>nds <b>regar</b>dless <b>o</b>f DNS <b>cach</b>ing" → **Global Accelerator**.
- "<b>Se</b>nd <b>use</b>rs <b>t</b>o <b>t</b>he <b>near</b>est <b>heal</b>thy <b>Reg</b>ion <b>f</b>or <b>a</b> <b>w</b>eb <b>a</b>pp" → **Route 53 latency routing + health checks** (<b>o</b>r <b>Glo</b>bal <b>Accele</b>rator).
- "<b>Shi</b>ft 10% <b>o</b>f <b>traf</b>fic <b>t</b>o <b>a</b> <b>n</b>ew <b>Reg</b>ion" → **weighted records** <b>o</b>r **Global Accelerator traffic dials**.
- "<b>Sta</b>tic IPs + UDP + <b>mul</b>ti-<b>Reg</b>ion" → **Global Accelerator**.

---

## Task 1.5: Data, storage and database architectures

### Data lakes and lakehouses (skill 1.5.1) `[also: DEA]`

**Data lake**: <b>o</b>ne <b>cent</b>ral <b>pla</b>ce (S3) <b>stor</b>ing **all** <b>comp</b>any <b>da</b>ta, <b>r</b>aw <b>a</b>nd <b>proce</b>ssed, <b>i</b>n <b>op</b>en <b>fi</b>le <b>form</b>ats, <b>whi</b>ch <b>ma</b>ny <b>too</b>ls (SQL, <b>Spa</b>rk, ML) <b>c</b>an <b>que</b>ry. <b>I</b>t's <b>che</b>ap <b>a</b>nd <b>flex</b>ible, <b>b</b>ut <b>pla</b>in <b>fil</b>es <b>a</b>re <b>ha</b>rd <b>t</b>o *<b>upd</b>ate* <b>saf</b>ely.

**Data warehouse**: <b>a</b> <b>data</b>base <b>bui</b>lt <b>f</b>or <b>analy</b>tics (<b>Reds</b>hift). <b>Fa</b>st <b>a</b>nd <b>struc</b>tured, <b>b</b>ut <b>da</b>ta <b>mu</b>st <b>b</b>e <b>loa</b>ded <b>in</b>to <b>i</b>t.

**Lakehouse**: <b>la</b>ke <b>stor</b>age <b>wi</b>th <b>wareh</b>ouse-<b>li</b>ke <b>feat</b>ures: <b>transa</b>ctions, <b>upda</b>tes <b>a</b>nd <b>dele</b>tes, <b>sch</b>ema <b>manag</b>ement. <b>I</b>t's <b>bui</b>lt <b>wi</b>th **open table formats**.

**Apache Iceberg** <b>i</b>s <b>t</b>he <b>op</b>en <b>tab</b>le <b>for</b>mat <b>y</b>ou <b>ne</b>ed <b>t</b>o <b>kn</b>ow. <b>I</b>t <b>ad</b>ds <b>a</b> <b>meta</b>data <b>lay</b>er <b>ov</b>er <b>Parq</b>uet <b>fil</b>es <b>i</b>n S3, <b>giv</b>ing:
- **ACID transactions**: <b>Atomi</b>city, <b>Consis</b>tency, <b>Isola</b>tion, <b>Durab</b>ility. <b>Wri</b>tes <b>a</b>re <b>a</b>ll-<b>o</b>r-<b>noth</b>ing, <b>a</b>nd <b>read</b>ers <b>nev</b>er <b>s</b>ee <b>ha</b>lf-<b>writ</b>ten <b>da</b>ta.
- **Row-level `UPDATE` / `DELETE` / `MERGE`**, <b>essen</b>tial <b>f</b>or **GDPR "right to be forgotten"** <b>requ</b>ests <b>i</b>n <b>a</b> <b>la</b>ke.
- **Schema evolution** (<b>a</b>dd <b>o</b>r <b>ren</b>ame <b>colu</b>mns <b>saf</b>ely) <b>a</b>nd **partition evolution**.
- **Time travel**: <b>que</b>ry <b>t</b>he <b>tab</b>le <b>a</b>s <b>i</b>t <b>w</b>as <b>a</b>t <b>a</b>n <b>earl</b>ier <b>poi</b>nt.
- **Amazon S3 Tables**: S3 <b>buck</b>ets <b>bui</b>lt <b>f</b>or <b>Iceb</b>erg, <b>wi</b>th <b>autom</b>atic **compaction** (<b>merg</b>ing <b>sma</b>ll <b>fil</b>es) <b>a</b>nd <b>mainte</b>nance.

<b>T</b>he <b>la</b>ke <b>compo</b>nents:
- **Storage zones** <b>i</b>n S3: <b>r</b>aw → <b>cura</b>ted → <b>consum</b>ption.
- **AWS Glue Data Catalog**: <b>t</b>he <b>sha</b>red <b>tab</b>le <b>defini</b>tions.
- **AWS Lake Formation**: **fine-grained permissions** <b>o</b>n <b>cata</b>log <b>tab</b>les <b>a</b>t <b>t</b>he <b>data</b>base, <b>tab</b>le, **column, row and cell** <b>lev</b>el, <b>mana</b>ged <b>centr</b>ally. **LF-Tags** <b>l</b>et <b>y</b>ou <b>gra</b>nt <b>b</b>y <b>t</b>ag (<b>f</b>or <b>exam</b>ple `classification=pii`), <b>whi</b>ch <b>sca</b>les <b>bet</b>ter <b>th</b>an <b>gran</b>ting <b>tab</b>le <b>b</b>y <b>tab</b>le. <b>I</b>t <b>al</b>so <b>hand</b>les <b>cro</b>ss-<b>acco</b>unt <b>shar</b>ing (<b>ski</b>ll 1.5.7). <b>Ath</b>ena, <b>Reds</b>hift <b>Spec</b>trum, EMR <b>a</b>nd <b>Gl</b>ue <b>a</b>ll <b>resp</b>ect <b>the</b>se <b>permis</b>sions.
- <b>Que</b>ry <b>engi</b>nes: **Athena**, **Redshift Spectrum** (<b>Reds</b>hift <b>quer</b>ying S3 <b>da</b>ta <b>dire</b>ctly, <b>join</b>ing <b>i</b>t <b>wi</b>th <b>wareh</b>ouse <b>tab</b>les), EMR/<b>Gl</b>ue.
- **SageMaker Lakehouse / Unified Studio**: <b>unif</b>ied <b>acc</b>ess <b>acr</b>oss S3 <b>a</b>nd <b>Reds</b>hift <b>da</b>ta.

**Exam traps**
- "<b>Upd</b>ate <b>o</b>r <b>del</b>ete <b>indiv</b>idual <b>reco</b>rds <b>i</b>n <b>t</b>he S3 <b>da</b>ta <b>la</b>ke (GDPR) <b>wi</b>th <b>transac</b>tional <b>guara</b>ntees" → **Apache Iceberg** (S3 <b>Tab</b>les).
- "<b>Col</b>umn-<b>lev</b>el <b>permis</b>sions <b>consis</b>tently <b>acr</b>oss <b>Ath</b>ena <b>a</b>nd <b>Reds</b>hift <b>Spec</b>trum" → **Lake Formation**.

### Real-time and batch analytics (skill 1.5.2) `[also: DEA]`

| <b>Ne</b>ed | <b>Serv</b>ice | <b>K</b>ey <b>poi</b>nts |
|---|---|---|
| <b>Kaf</b>ka <b>strea</b>ming | **Amazon MSK** | <b>Provis</b>ioned <b>o</b>r <b>Serve</b>rless, MSK <b>Conn</b>ect; <b>cho</b>ose <b>wh</b>en <b>y</b>ou're <b>alre</b>ady <b>o</b>n <b>Kaf</b>ka |
| AWS-<b>nat</b>ive <b>strea</b>ming | **Kinesis Data Streams, Firehose, Managed Flink** | <b>S</b>ee <b>ski</b>ll 1.1.3 |
| <b>B</b>ig <b>bat</b>ch <b>proce</b>ssing (<b>Spa</b>rk, <b>Had</b>oop, <b>Hi</b>ve, <b>Pre</b>sto) | **Amazon EMR** | <b>R</b>un <b>o</b>n EC2 <b>clus</b>ters (<b>u</b>se **Spot for task nodes**, <b>whi</b>ch <b>ho</b>ld <b>n</b>o <b>da</b>ta <b>a</b>nd <b>s</b>o <b>a</b>re <b>sa</b>fe <b>t</b>o <b>inter</b>rupt), **EMR Serverless**, <b>o</b>r **EMR on EKS** |
| <b>Da</b>ta <b>wareh</b>ouse <b>f</b>or BI | **Amazon Redshift** | <b>S</b>ee <b>bel</b>ow |
| SaaS <b>inges</b>tion | **AppFlow** | <b>S</b>ee <b>ski</b>ll 1.1.3 |
| <b>Dashb</b>oards | **Amazon QuickSight** | <b>Serve</b>rless BI, <b>p</b>er-<b>us</b>er <b>pric</b>ing |

**Amazon Redshift, the key features**
- **Columnar, massively parallel** <b>stor</b>age <b>a</b>nd <b>comp</b>ute <b>f</b>or SQL <b>ov</b>er <b>bill</b>ions <b>o</b>f <b>ro</b>ws.
- **RA3 nodes** <b>sepa</b>rate <b>comp</b>ute <b>fr</b>om <b>mana</b>ged <b>stor</b>age (<b>da</b>ta <b>liv</b>es <b>i</b>n S3-<b>bac</b>ked <b>stor</b>age, <b>s</b>o <b>y</b>ou <b>sca</b>le <b>comp</b>ute <b>indepen</b>dently). **Redshift Serverless** <b>remo</b>ves <b>clus</b>ter <b>siz</b>ing.
- **Streaming ingestion** <b>dire</b>ctly <b>fr</b>om <b>Kine</b>sis <b>Da</b>ta <b>Stre</b>ams <b>o</b>r MSK, <b>wi</b>th <b>n</b>o <b>Fire</b>hose.
- **Zero-ETL integrations**: <b>Aur</b>ora, RDS, DynamoDB (<b>a</b>nd <b>so</b>me SaaS) <b>da</b>ta <b>appe</b>ars <b>i</b>n <b>Reds</b>hift <b>automat</b>ically <b>wit</b>hin <b>seco</b>nds, <b>wi</b>th <b>n</b>o <b>pipe</b>line <b>t</b>o <b>bui</b>ld.
- **Data sharing**: <b>sha</b>re <b>li</b>ve <b>tab</b>les <b>wi</b>th <b>oth</b>er <b>Reds</b>hift <b>clus</b>ters <b>o</b>r <b>acco</b>unts <b>with</b>out <b>copy</b>ing.
- **Concurrency scaling**: <b>tempo</b>rary <b>ext</b>ra <b>capa</b>city <b>dur</b>ing <b>que</b>ry <b>spi</b>kes.
- **Redshift Spectrum**: <b>que</b>ry S3 <b>da</b>ta <b>dire</b>ctly.

**Exam traps**
- "<b>Anal</b>yze <b>Aur</b>ora <b>transac</b>tional <b>da</b>ta <b>i</b>n <b>Reds</b>hift <b>i</b>n <b>ne</b>ar <b>re</b>al <b>ti</b>me <b>wi</b>th <b>n</b>o ETL <b>t</b>o <b>main</b>tain" → **zero-ETL integration**.
- "<b>Chea</b>pest <b>lar</b>ge <b>Spa</b>rk <b>bat</b>ch" → **EMR with Spot task nodes** (<b>o</b>r EMR <b>Serve</b>rless).

### Choosing a database (skill 1.5.3) `[also: SAA]`

<b>Cho</b>ose <b>b</b>y **access pattern**, <b>mean</b>ing <b>h</b>ow <b>t</b>he <b>a</b>pp <b>rea</b>ds <b>a</b>nd <b>wri</b>tes <b>da</b>ta:

| <b>Acc</b>ess <b>patt</b>ern | <b>Data</b>base | <b>Explan</b>ation |
|---|---|---|
| <b>Relat</b>ional: <b>tab</b>les, <b>joi</b>ns, <b>transa</b>ctions | **RDS** (MySQL, PostgreSQL, MariaDB, <b>Ora</b>cle, SQL <b>Ser</b>ver) <b>o</b>r **Aurora** | <b>Aur</b>ora <b>i</b>s AWS's MySQL/PostgreSQL-<b>compa</b>tible <b>eng</b>ine: <b>stor</b>age <b>au</b>to-<b>gro</b>ws, 6 <b>cop</b>ies <b>acr</b>oss 3 AZs, <b>u</b>p <b>t</b>o 15 <b>re</b>ad <b>repl</b>icas, **Serverless v2** (<b>sca</b>les <b>capa</b>city <b>i</b>n <b>fi</b>ne <b>ste</b>ps), **Global Database**, **I/O-Optimized** (<b>n</b>o <b>p</b>er-<b>I</b>/<b>O</b> <b>char</b>ges <b>f</b>or <b>I</b>/<b>O</b>-<b>hea</b>vy <b>workl</b>oads), **Aurora Limitless** (<b>autom</b>atic **sharding**, <b>split</b>ting <b>da</b>ta <b>acr</b>oss <b>ma</b>ny <b>insta</b>nces, <b>f</b>or PostgreSQL <b>wri</b>te <b>scal</b>ing) |
| <b>Relat</b>ional, **active-active across Regions** <b>wi</b>th <b>str</b>ong <b>consis</b>tency | **Aurora DSQL** | <b>Serve</b>rless <b>distri</b>buted SQL (PostgreSQL-<b>compa</b>tible); <b>eve</b>ry <b>Reg</b>ion <b>c</b>an <b>re</b>ad <b>a</b>nd <b>wri</b>te <b>wi</b>th <b>str</b>ong <b>consis</b>tency |
| <b>K</b>ey-<b>val</b>ue, <b>a</b>ny <b>sca</b>le, <b>sin</b>gle-<b>dig</b>it <b>m</b>s | **DynamoDB** | <b>Serve</b>rless NoSQL; <b>o</b>n-<b>dem</b>and <b>o</b>r <b>provis</b>ioned <b>capa</b>city, <b>glo</b>bal <b>tab</b>les, DAX <b>cac</b>he, <b>Stre</b>ams, TTL |
| <b>I</b>n-<b>mem</b>ory **primary** <b>data</b>base (<b>dura</b>ble) | **MemoryDB** | <b>Red</b>is/<b>Val</b>key-<b>compa</b>tible <b>wi</b>th <b>durab</b>ility (<b>transa</b>ction <b>l</b>og <b>acr</b>oss AZs) |
| <b>Cac</b>he (<b>n</b>ot <b>t</b>he <b>sou</b>rce <b>o</b>f <b>tru</b>th) | **ElastiCache** | <b>Val</b>key/<b>Red</b>is OSS/<b>Memca</b>ched |
| <b>Docum</b>ents (JSON), MongoDB-<b>compa</b>tible | **DocumentDB** | |
| <b>Gra</b>ph (<b>relatio</b>nships: <b>soc</b>ial, <b>fra</b>ud <b>rin</b>gs, <b>knowl</b>edge <b>gra</b>phs) | **Neptune** | |
| <b>Wi</b>de-<b>col</b>umn, <b>Cassa</b>ndra-<b>compa</b>tible | **Keyspaces** | |
| <b>Ti</b>me <b>ser</b>ies (<b>metr</b>ics, IoT) | **Timestream** | |
| <b>Analy</b>tics / <b>wareh</b>ouse | **Redshift** | |

**Consistency in one paragraph.** **Strong consistency** <b>mea</b>ns <b>a</b> <b>re</b>ad <b>alw</b>ays <b>retu</b>rns <b>t</b>he <b>lat</b>est <b>wri</b>te. **Eventual consistency** <b>mea</b>ns <b>a</b> <b>re</b>ad <b>m</b>ay <b>brie</b>fly <b>ret</b>urn <b>o</b>ld <b>da</b>ta <b>aft</b>er <b>a</b> <b>wri</b>te, <b>b</b>ut <b>i</b>t's <b>chea</b>per <b>a</b>nd <b>fas</b>ter, <b>espec</b>ially <b>acr</b>oss <b>Regi</b>ons. <b>Mul</b>ti-<b>Reg</b>ion <b>syst</b>ems <b>usua</b>lly <b>repli</b>cate <b>asynchr</b>onously (<b>even</b>tual), <b>unl</b>ess <b>y</b>ou <b>cho</b>ose <b>somet</b>hing <b>li</b>ke <b>Aur</b>ora DSQL <b>o</b>r DynamoDB **multi-Region strong consistency**.

**Exam traps**
- "<b>Glo</b>bal <b>a</b>pp <b>nee</b>ds <b>wri</b>tes <b>i</b>n <b>mult</b>iple <b>Regi</b>ons <b>wi</b>th <b>str</b>ong <b>consis</b>tency <b>f</b>or <b>relat</b>ional <b>da</b>ta" → **Aurora DSQL**.
- "<b>Mul</b>ti-<b>Reg</b>ion <b>act</b>ive-<b>act</b>ive <b>k</b>ey-<b>val</b>ue" → **DynamoDB global tables** (<b>a</b> <b>mul</b>ti-<b>Reg</b>ion <b>str</b>ong <b>consis</b>tency <b>opt</b>ion <b>exi</b>sts).

### Database high availability and scaling (skill 1.5.4) `[also: SAA]`

<b>T</b>wo <b>goa</b>ls <b>th</b>at <b>a</b>re <b>ea</b>sy <b>t</b>o <b>m</b>ix <b>u</b>p:
- **High availability (HA)**: <b>surv</b>ive <b>a</b> <b>fail</b>ure. <b>A</b> <b>stan</b>dby <b>tak</b>es <b>ov</b>er.
- **Read scaling**: <b>han</b>dle <b>mo</b>re <b>rea</b>ds. <b>Repl</b>icas <b>sha</b>re <b>t</b>he <b>lo</b>ad.

**Amazon RDS**
- **Multi-AZ (instance)**: <b>a</b> **synchronous standby** <b>i</b>n <b>anot</b>her AZ, <b>whi</b>ch <b>i</b>sn't <b>read</b>able. <b>O</b>n <b>fail</b>ure, <b>t</b>he DNS <b>na</b>me <b>swit</b>ches <b>t</b>o <b>t</b>he <b>stan</b>dby (<b>abo</b>ut 1–2 <b>minu</b>tes). <b>Th</b>is <b>i</b>s <b>f</b>or HA <b>on</b>ly.
- **Multi-AZ DB cluster**: **2 readable standbys** <b>i</b>n <b>oth</b>er AZs, <b>fail</b>over <b>usua</b>lly **under 35 seconds**. HA <b>pl</b>us <b>so</b>me <b>re</b>ad <b>scal</b>ing.
- **Read replicas**: **asynchronous** <b>cop</b>ies (<b>sa</b>me <b>Reg</b>ion <b>o</b>r **cross-Region**) <b>f</b>or <b>re</b>ad <b>scal</b>ing. <b>Th</b>ey <b>c</b>an <b>b</b>e **promoted** <b>t</b>o <b>a</b> <b>stand</b>alone <b>data</b>base (<b>a</b> <b>man</b>ual DR <b>opt</b>ion).
- **RDS Proxy**: <b>poo</b>ls <b>data</b>base <b>connec</b>tions, <b>whi</b>ch <b>hel</b>ps <b>Lam</b>bda (<b>thous</b>ands <b>o</b>f <b>sho</b>rt-<b>liv</b>ed <b>connec</b>tions) <b>a</b>nd <b>mak</b>es <b>fail</b>over <b>fas</b>ter <b>f</b>or <b>ap</b>ps.

**Amazon Aurora**
- <b>Stor</b>age <b>kee</b>ps **6 copies across 3 AZs** <b>automat</b>ically. <b>U</b>p <b>t</b>o **15 replicas** <b>sha</b>re <b>th</b>at <b>sa</b>me <b>stor</b>age (<b>l</b>ow <b>l</b>ag), <b>a</b>nd <b>repl</b>icas <b>a</b>re <b>prom</b>oted <b>o</b>n <b>fail</b>ure <b>i</b>n <b>abo</b>ut 30 <b>seco</b>nds, <b>follo</b>wing **failover priority tiers**.
- **Aurora Global Database**: <b>o</b>ne <b>prim</b>ary <b>Reg</b>ion <b>pl</b>us <b>u</b>p <b>t</b>o **10 secondary Regions**, <b>repli</b>cated <b>a</b>t <b>t</b>he <b>stor</b>age <b>lay</b>er <b>wi</b>th **under 1 second of lag** (<b>s</b>o RPO <b>i</b>s <b>abo</b>ut 1 <b>sec</b>ond). **Switchover** (<b>plan</b>ned, <b>n</b>o <b>da</b>ta <b>lo</b>ss) <b>o</b>r **failover** (<b>unpla</b>nned) <b>prom</b>otes <b>a</b> <b>secon</b>dary <b>i</b>n <b>abo</b>ut <b>a</b> <b>min</b>ute. **Write forwarding** <b>le</b>ts <b>ap</b>ps <b>i</b>n <b>a</b> <b>secon</b>dary <b>Reg</b>ion <b>se</b>nd <b>wri</b>tes, <b>whi</b>ch <b>a</b>re <b>forwa</b>rded <b>t</b>o <b>t</b>he <b>prim</b>ary.
- <b>Serve</b>rless v2 <b>a</b>nd <b>au</b>to <b>scal</b>ing <b>o</b>f <b>repl</b>icas.

**DynamoDB global tables**
- **Multi-active**: <b>eve</b>ry <b>Reg</b>ion <b>c</b>an <b>re</b>ad <b>a</b>nd <b>wri</b>te, <b>wi</b>th <b>replic</b>ation <b>betw</b>een <b>th</b>em. <b>Confl</b>icts <b>a</b>re <b>reso</b>lved <b>b</b>y **last writer wins** <b>b</b>y <b>defa</b>ult, <b>o</b>r <b>y</b>ou <b>cho</b>ose **multi-Region strong consistency**.
- **On-demand** <b>capa</b>city <b>sca</b>les <b>automat</b>ically. **PITR** (<b>poi</b>nt-<b>i</b>n-<b>ti</b>me <b>reco</b>very) <b>rest</b>ores <b>t</b>o <b>a</b>ny <b>sec</b>ond <b>i</b>n <b>t</b>he <b>la</b>st 35 <b>da</b>ys.

**Exam traps**
- "RPO <b>abo</b>ut 1 <b>sec</b>ond, RTO <b>abo</b>ut 1 <b>min</b>ute, <b>cro</b>ss-<b>Reg</b>ion <b>relat</b>ional" → **Aurora Global Database**.
- "<b>Loc</b>al <b>rea</b>ds <b>i</b>n <b>eve</b>ry <b>Reg</b>ion" → <b>Glo</b>bal <b>Data</b>base <b>second</b>aries <b>o</b>r DynamoDB <b>glo</b>bal <b>tab</b>les.
- "<b>Lam</b>bda <b>exha</b>usts <b>data</b>base <b>connec</b>tions" → **RDS Proxy**.

### Storage architectures (skill 1.5.5) `[also: SAA]`

<b>Thr</b>ee <b>kin</b>ds <b>o</b>f <b>stor</b>age:
- **Object storage** (S3): <b>who</b>le <b>fil</b>es <b>acce</b>ssed <b>ov</b>er <b>a</b>n API, <b>unlim</b>ited <b>a</b>nd <b>che</b>ap.
- **Block storage** (EBS): <b>a</b> <b>r</b>aw <b>di</b>sk <b>atta</b>ched <b>t</b>o <b>o</b>ne <b>inst</b>ance, <b>whi</b>ch <b>form</b>ats <b>i</b>t.
- **File storage** (EFS, FSx): <b>a</b> <b>sha</b>red <b>fi</b>le <b>sys</b>tem <b>moun</b>ted <b>b</b>y <b>ma</b>ny <b>mach</b>ines <b>ov</b>er NFS <b>o</b>r SMB.

| <b>Serv</b>ice | <b>Wh</b>at <b>i</b>t <b>i</b>s | <b>K</b>ey <b>opti</b>ons |
|---|---|---|
| **S3** | <b>Obj</b>ect <b>stor</b>age | <b>Stor</b>age <b>clas</b>ses <b>fr</b>om <b>Stan</b>dard <b>do</b>wn <b>t</b>o <b>Glac</b>ier <b>De</b>ep <b>Arch</b>ive. **S3 Express One Zone** <b>f</b>or <b>sin</b>gle-<b>dig</b>it-<b>m</b>s <b>late</b>ncy <b>i</b>n <b>o</b>ne AZ. **Multi-Region Access Points** (<b>o</b>ne <b>endp</b>oint, <b>rou</b>ted <b>t</b>o <b>t</b>he <b>near</b>est <b>buc</b>ket <b>co</b>py). **Object Lambda** <b>trans</b>forms <b>obje</b>cts <b>o</b>n <b>re</b>ad |
| **EBS** | <b>Blo</b>ck <b>di</b>sk <b>f</b>or EC2 | **gp3** (<b>gene</b>ral SSD, <b>s</b>et IOPS <b>a</b>nd <b>throu</b>ghput <b>indepen</b>dently), **io2 Block Express** (<b>high</b>est IOPS, <b>s</b>ub-<b>m</b>s <b>late</b>ncy), **Multi-Attach** (io2 <b>sha</b>red <b>b</b>y <b>seve</b>ral <b>insta</b>nces <b>i</b>n <b>o</b>ne AZ), **snapshots** <b>t</b>o S3 |
| **EFS** | <b>Mana</b>ged **NFS** <b>f</b>or <b>Lin</b>ux | <b>Regi</b>onal (<b>mul</b>ti-AZ) <b>o</b>r <b>O</b>ne <b>Zo</b>ne; **Elastic throughput**; <b>lifec</b>ycle <b>tier</b>ing <b>t</b>o <b>chea</b>per <b>clas</b>ses |
| **FSx for Windows File Server** | **SMB** <b>wi</b>th <b>Act</b>ive <b>Direc</b>tory | <b>Wind</b>ows <b>ap</b>ps, <b>ho</b>me <b>fold</b>ers |
| **FSx for Lustre** | <b>Hi</b>gh-<b>perfor</b>mance <b>para</b>llel <b>fi</b>le <b>sys</b>tem | **HPC and ML training**, <b>hund</b>reds <b>o</b>f GB/<b>s</b>, **linked to S3** (<b>da</b>ta <b>loa</b>ds <b>fr</b>om <b>a</b>nd <b>wri</b>tes <b>ba</b>ck <b>t</b>o S3 <b>transpa</b>rently) |
| **FSx for NetApp ONTAP** | NetApp <b>i</b>n AWS | NFS **and** SMB <b>a</b>t <b>on</b>ce (<b>multipr</b>otocol), SnapMirror <b>replic</b>ation, <b>au</b>to-<b>tier</b>ing |
| **FSx for OpenZFS** | ZFS <b>fi</b>le <b>sys</b>tem | <b>Migra</b>ting ZFS/<b>Lin</b>ux NFS <b>workl</b>oads |
| **Instance store** | <b>Di</b>sk <b>physi</b>cally <b>o</b>n <b>t</b>he <b>ho</b>st | <b>Fast</b>est, <b>b</b>ut **data is lost when the instance stops**. <b>Scra</b>tch <b>spa</b>ce <b>on</b>ly |

**Exam traps**
- "HPC <b>j</b>ob <b>nee</b>ds <b>hund</b>reds <b>o</b>f GB/<b>s</b> <b>ov</b>er <b>da</b>ta <b>sto</b>red <b>i</b>n S3" → **FSx for Lustre linked to S3**.
- "<b>Migr</b>ate <b>multipr</b>otocol NFS/SMB <b>sha</b>res <b>fr</b>om NetApp" → **FSx for NetApp ONTAP**.
- "<b>Sha</b>red <b>stor</b>age <b>f</b>or <b>Lin</b>ux <b>conta</b>iners <b>acr</b>oss AZs" → **EFS**.

### Caching strategies (skill 1.5.6) `[also: SAA, DVA]`

<b>A</b> <b>cac</b>he <b>kee</b>ps <b>frequ</b>ently <b>re</b>ad <b>da</b>ta <b>i</b>n <b>fa</b>st <b>mem</b>ory <b>s</b>o <b>t</b>he <b>slo</b>wer <b>sou</b>rce <b>i</b>s <b>h</b>it <b>le</b>ss <b>oft</b>en. <b>Th</b>at <b>mea</b>ns <b>low</b>er <b>late</b>ncy, <b>le</b>ss <b>lo</b>ad <b>a</b>nd <b>low</b>er <b>co</b>st. <b>T</b>he <b>pri</b>ce <b>i</b>s **staleness**: <b>t</b>he <b>cac</b>hed <b>co</b>py <b>c</b>an <b>b</b>e <b>o</b>ut <b>o</b>f <b>da</b>te.

<b>Patt</b>erns:
- **Lazy loading (cache-aside)**: <b>t</b>he <b>a</b>pp <b>che</b>cks <b>t</b>he <b>cac</b>he. <b>O</b>n <b>a</b> <b>mi</b>ss, <b>i</b>t <b>rea</b>ds <b>t</b>he <b>data</b>base <b>a</b>nd <b>wri</b>tes <b>t</b>he <b>res</b>ult <b>t</b>o <b>t</b>he <b>cac</b>he. <b>On</b>ly <b>reque</b>sted <b>da</b>ta <b>ge</b>ts <b>cac</b>hed, <b>b</b>ut <b>t</b>he <b>fir</b>st <b>re</b>ad <b>i</b>s <b>sl</b>ow <b>a</b>nd <b>da</b>ta <b>c</b>an <b>g</b>o <b>sta</b>le.
- **Write-through**: <b>eve</b>ry <b>data</b>base <b>wri</b>te <b>al</b>so <b>upda</b>tes <b>t</b>he <b>cac</b>he. <b>I</b>t's <b>alw</b>ays <b>fre</b>sh, <b>b</b>ut <b>y</b>ou <b>cac</b>he <b>da</b>ta <b>nob</b>ody <b>m</b>ay <b>re</b>ad.
- **TTL**: <b>exp</b>ire <b>cac</b>he <b>entr</b>ies <b>aft</b>er <b>a</b> <b>s</b>et <b>ti</b>me <b>t</b>o <b>lim</b>it <b>stale</b>ness.

<b>Whe</b>re <b>t</b>o <b>cac</b>he:
- **ElastiCache** (<b>Val</b>key, <b>Red</b>is OSS, <b>Memca</b>ched; <b>serve</b>rless <b>o</b>r <b>no</b>de-<b>bas</b>ed; **Global Datastore** <b>f</b>or <b>cro</b>ss-<b>Reg</b>ion): <b>gene</b>ral <b>a</b>pp <b>cach</b>ing, <b>sess</b>ions, <b>leader</b>boards.
- **DAX** (DynamoDB <b>Accele</b>rator): <b>a</b>n <b>i</b>n-<b>mem</b>ory <b>cac</b>he **in front of DynamoDB** <b>wi</b>th **microsecond** <b>rea</b>ds <b>a</b>nd **no code changes** (<b>sa</b>me API). <b>No</b>te: DAX <b>ser</b>ves **eventually consistent reads only**.
- **CloudFront**: <b>cac</b>he <b>a</b>t <b>t</b>he <b>ed</b>ge <b>f</b>or <b>w</b>eb <b>cont</b>ent <b>a</b>nd APIs. **API Gateway caching** <b>cac</b>hes API <b>respo</b>nses.
- **Read replicas**: <b>offl</b>oad <b>rea</b>ds <b>i</b>n <b>datab</b>ases.
- **Semantic caching** <b>f</b>or <b>gener</b>ative AI: <b>reu</b>se <b>t</b>he <b>ans</b>wer <b>f</b>or <b>a</b> *<b>simi</b>lar* <b>earl</b>ier <b>pro</b>mpt, <b>whi</b>ch <b>sav</b>es <b>mod</b>el <b>co</b>st.

**Exam traps**
- "DynamoDB <b>re</b>ad-<b>hea</b>vy, <b>micros</b>econd <b>late</b>ncy, <b>n</b>o <b>co</b>de <b>chan</b>ges" → **DAX**.
- "<b>Cac</b>he <b>resu</b>lts <b>o</b>f <b>expen</b>sive <b>relat</b>ional <b>quer</b>ies" → **ElastiCache with lazy loading**.
- "<b>Nee</b>ds <b>stro</b>ngly <b>consi</b>stent <b>rea</b>ds" → **not DAX**.

### Data catalogs and cross-account data sharing (skill 1.5.7) `[also: DEA]`

- **Glue Data Catalog**: <b>t</b>he <b>cent</b>ral <b>meta</b>data <b>sto</b>re. <b>Sha</b>re <b>i</b>t <b>cro</b>ss-<b>acco</b>unt <b>thro</b>ugh <b>reso</b>urce <b>poli</b>cies <b>o</b>r, <b>bet</b>ter, <b>thro</b>ugh <b>La</b>ke <b>Forma</b>tion.
- **Lake Formation cross-account sharing**: <b>gra</b>nt <b>tab</b>les (<b>o</b>r **LF-Tags**) <b>t</b>o <b>oth</b>er <b>acco</b>unts. <b>Shar</b>ing <b>happ</b>ens <b>v</b>ia RAM, <b>a</b>nd <b>t</b>he <b>cons</b>umer <b>acco</b>unt <b>crea</b>tes <b>a</b> **resource link** (<b>a</b> <b>poin</b>ter) <b>t</b>o <b>que</b>ry <b>t</b>he <b>sha</b>red <b>tab</b>le. <b>Fi</b>ne-<b>grai</b>ned <b>col</b>umn <b>a</b>nd <b>r</b>ow <b>permis</b>sions <b>sti</b>ll <b>app</b>ly.
- **Redshift data sharing**: <b>li</b>ve, <b>re</b>ad-<b>on</b>ly <b>acc</b>ess <b>t</b>o <b>tab</b>les <b>acr</b>oss <b>clus</b>ters, <b>acco</b>unts <b>a</b>nd <b>Regi</b>ons **without copying data**.
- **Amazon DataZone / SageMaker Catalog**: <b>a</b> <b>busi</b>ness <b>da</b>ta <b>cata</b>log <b>whe</b>re <b>tea</b>ms <b>publ</b>ish <b>data</b>sets <b>a</b>nd <b>oth</b>ers **subscribe** <b>wi</b>th <b>a</b>n <b>appr</b>oval <b>work</b>flow.
- **AWS Clean Rooms**: <b>t</b>wo <b>o</b>r <b>mo</b>re <b>compa</b>nies <b>anal</b>yze <b>the</b>ir **combined** <b>da</b>ta **without either seeing the other's raw data**. **Analysis rules** <b>rest</b>rict <b>whi</b>ch <b>quer</b>ies <b>a</b>re <b>allo</b>wed (<b>on</b>ly <b>aggre</b>gates, <b>mini</b>mum <b>gro</b>up <b>siz</b>es), <b>wi</b>th <b>opti</b>onal **differential privacy** (<b>ad</b>ds <b>noi</b>se <b>s</b>o <b>indivi</b>duals <b>c</b>an't <b>b</b>e <b>ident</b>ified), **Clean Rooms ML** (<b>looka</b>like <b>mode</b>ling) <b>a</b>nd **cryptographic computing** (<b>da</b>ta <b>sta</b>ys <b>encry</b>pted <b>dur</b>ing <b>anal</b>ysis).

**Exam traps**
- "<b>Anal</b>yze <b>overla</b>pping <b>custo</b>mers <b>wi</b>th <b>a</b> <b>part</b>ner <b>with</b>out <b>expo</b>sing <b>r</b>aw <b>da</b>ta" → **Clean Rooms**.
- "<b>Sha</b>re <b>cura</b>ted <b>tab</b>les <b>wi</b>th 20 <b>acco</b>unts <b>wi</b>th <b>col</b>umn-<b>lev</b>el <b>cont</b>rol" → **Lake Formation cross-account sharing with LF-Tags**.

---

## Gotchas and exam traps

- <b>Messa</b>ging <b>i</b>s **at-least-once** <b>b</b>y <b>defa</b>ult, <b>s</b>o <b>ma</b>ke <b>consu</b>mers **idempotent**. <b>U</b>se FIFO <b>o</b>r <b>parti</b>tion <b>ke</b>ys <b>wh</b>en <b>ord</b>er <b>matt</b>ers. EventBridge <b>h</b>as **no ordering**.
- <b>St</b>ep <b>Funct</b>ions **Standard** <b>f</b>or <b>lo</b>ng <b>o</b>r <b>audit</b>able <b>proce</b>sses, **Express** <b>f</b>or <b>hi</b>gh-<b>vol</b>ume <b>sho</b>rt <b>on</b>es. **Redrive** <b>rest</b>arts <b>fr</b>om <b>t</b>he <b>fai</b>led <b>st</b>ep. **Task tokens** <b>han</b>dle <b>appro</b>vals.
- EventBridge <b>cro</b>ss-<b>acco</b>unt <b>nee</b>ds <b>a</b> **bus resource policy** (`aws:PrincipalOrgID`). **Global endpoints** <b>cov</b>er <b>Regi</b>onal <b>fail</b>over.
- **KDS** = <b>re</b>al-<b>ti</b>me, <b>rep</b>lay, <b>mult</b>iple <b>read</b>ers. **Firehose** = <b>n</b>o-<b>co</b>de <b>deli</b>very <b>t</b>o S3/<b>Reds</b>hift/OpenSearch, <b>n</b>o <b>rep</b>lay.
- **VPC Lattice** = <b>cro</b>ss-VPC/<b>acco</b>unt <b>serv</b>ice <b>netwo</b>rking <b>wi</b>th IAM <b>au</b>th. **Service Connect** = ECS-<b>on</b>ly. <b>A</b>pp <b>Me</b>sh <b>i</b>s <b>bei</b>ng <b>reti</b>red.
- **Karpenter** <b>f</b>or <b>fa</b>st, <b>rig</b>ht-<b>siz</b>ed EKS <b>nod</b>es. **KEDA** <b>f</b>or <b>eve</b>nt-<b>dri</b>ven <b>p</b>od <b>scal</b>ing.
- **CloudFront Functions** (<b>vie</b>wer <b>eve</b>nts, <b>che</b>ap, <b>n</b>o <b>netw</b>ork) <b>v</b>s **Lambda@Edge** (<b>ori</b>gin <b>eve</b>nts, <b>netw</b>ork <b>cal</b>ls).
- <b>Mul</b>ti-<b>ten</b>ant: **silo / pool / bridge**. <b>Isola</b>tion <b>wi</b>th **ABAC + `dynamodb:LeadingKeys`**, RLS, <b>p</b>er-<b>ten</b>ant KMS <b>ke</b>ys.
- <b>Bedr</b>ock <b>gover</b>nance: **SCP model allow-list**, <b>requ</b>ired **guardrail** <b>condi</b>tion, **application inference profiles** <b>f</b>or <b>charg</b>eback.
- DX <b>maxi</b>mum <b>resil</b>iency = **2 locations × 2 devices**. VPN = <b>che</b>ap <b>bac</b>kup. DX <b>i</b>s **not encrypted** <b>b</b>y <b>defa</b>ult (MACsec <b>o</b>r VPN <b>ov</b>er DX).
- <b>Reso</b>lver **inbound** = <b>o</b>n-<b>pr</b>em → AWS. **Outbound** = AWS → <b>o</b>n-<b>pr</b>em.
- <b>Peer</b>ing <b>i</b>s **not transitive** <b>a</b>nd <b>doe</b>sn't <b>all</b>ow <b>overla</b>pping CIDRs. PrivateLink <b>toler</b>ates <b>overla</b>pping CIDRs.
- TGW + <b>stat</b>eful <b>fire</b>wall <b>nee</b>ds **appliance mode**.
- IPv6-<b>on</b>ly <b>reac</b>hing IPv4 → **DNS64 + NAT64**. <b>Priv</b>ate IPv6 <b>outb</b>ound <b>on</b>ly → **egress-only IGW**.
- **Global Accelerator** <b>fai</b>ls <b>ov</b>er <b>i</b>n <b>seco</b>nds (<b>n</b>o DNS <b>cach</b>ing). <b>Rou</b>te 53 <b>depe</b>nds <b>o</b>n TTLs.
- **Iceberg** <b>f</b>or <b>rec</b>ord-<b>lev</b>el <b>upda</b>tes <b>i</b>n <b>t</b>he <b>la</b>ke. **Lake Formation** <b>f</b>or <b>fi</b>ne-<b>grai</b>ned <b>permis</b>sions.
- **DAX** = <b>event</b>ually <b>consi</b>stent <b>on</b>ly. **RDS Proxy** <b>f</b>or <b>Lam</b>bda <b>conne</b>ction <b>sto</b>rms.
- **Clean Rooms** = <b>joi</b>nt <b>anal</b>ysis <b>with</b>out <b>shar</b>ing <b>r</b>aw <b>da</b>ta.

## Quick-recall summary

- **Cloud-native**: SQS / SNS / EventBridge / <b>Kine</b>sis <b>seman</b>tics, <b>exte</b>rnal <b>sta</b>te, <b>serve</b>rless <b>pipel</b>ines (KDS, <b>Fire</b>hose, <b>Fli</b>nk, <b>Gl</b>ue, <b>Ath</b>ena), <b>dura</b>ble <b>workf</b>lows (<b>St</b>ep <b>Funct</b>ions, <b>Lam</b>bda <b>dura</b>ble <b>funct</b>ions, <b>sag</b>as), <b>cro</b>ss-<b>acco</b>unt <b>eve</b>nts, ECS <b>v</b>s EKS, <b>Latt</b>ice / <b>Serv</b>ice <b>Conn</b>ect, ECR <b>scan</b>ning, <b>scal</b>ing (<b>Lam</b>bda, HPA, <b>Karpe</b>nter, KEDA), <b>ingr</b>ess (ALB, NLB, API <b>Gate</b>way, <b>Glo</b>bal <b>Accele</b>rator), <b>ed</b>ge <b>funct</b>ions, WebSockets, <b>mul</b>ti-<b>tena</b>ncy (<b>si</b>lo/<b>po</b>ol/<b>bri</b>dge).
- **AI/ML**: <b>Bedr</b>ock <b>call</b>ing <b>opti</b>ons <b>a</b>nd <b>mul</b>ti-<b>acco</b>unt <b>gover</b>nance, AgentCore <b>v</b>s <b>Bedr</b>ock <b>Age</b>nts, SageMaker <b>infer</b>ence <b>opti</b>ons, RAG <b>inges</b>tion <b>a</b>nd <b>retri</b>eval, <b>vec</b>tor <b>sto</b>res.
- **Hybrid**: VPN <b>v</b>s DX, DX <b>resil</b>iency <b>mod</b>els, BGP <b>prefe</b>rence, DataSync / <b>Stor</b>age <b>Gate</b>way / <b>Tran</b>sfer <b>Fam</b>ily / <b>Snow</b>ball, API <b>Gate</b>way / <b>Lam</b>bda / MQ <b>f</b>or <b>leg</b>acy, <b>Reso</b>lver <b>endpo</b>ints, <b>Outp</b>osts / <b>Loc</b>al <b>Zon</b>es / <b>Anyw</b>here.
- **Network**: <b>peer</b>ing <b>v</b>s TGW <b>v</b>s <b>Clo</b>ud WAN <b>v</b>s PrivateLink <b>v</b>s <b>Latt</b>ice <b>v</b>s VPC <b>shar</b>ing, IPAM, <b>inspe</b>ction <b>wi</b>th <b>Netw</b>ork <b>Fire</b>wall / GWLB, IPv6 <b>a</b>nd NAT64, <b>Rou</b>te 53 <b>v</b>s <b>Glo</b>bal <b>Accele</b>rator.
- **Data**: <b>lakeh</b>ouse (S3, <b>Iceb</b>erg, <b>La</b>ke <b>Forma</b>tion), <b>Reds</b>hift <b>feat</b>ures, <b>data</b>base <b>selec</b>tion, HA (<b>Mul</b>ti-AZ, <b>Aur</b>ora <b>Glo</b>bal, <b>glo</b>bal <b>tab</b>les), <b>stor</b>age <b>selec</b>tion, <b>cach</b>ing, <b>Cle</b>an <b>Roo</b>ms <b>a</b>nd <b>da</b>ta <b>shar</b>ing.
