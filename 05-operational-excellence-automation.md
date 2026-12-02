# Domain 5: Operational Excellence and Automation (20%)

> <b>Abo</b>ut 13 <b>o</b>f <b>t</b>he 65 <b>sco</b>red <b>quest</b>ions.
>
> **How to read this file.** <b>Ea</b>ch <b>top</b>ic <b>cov</b>ers <b>wh</b>at <b>i</b>t <b>i</b>s <b>i</b>n <b>pla</b>in <b>wor</b>ds, <b>w</b>hy <b>i</b>t <b>exi</b>sts, <b>h</b>ow <b>i</b>t <b>wor</b>ks, <b>h</b>ow <b>t</b>o <b>cho</b>ose, <b>a</b>nd <b>th</b>en <b>t</b>he **exam trap**. <b>N</b>o <b>oth</b>er <b>cou</b>rse <b>i</b>s <b>assu</b>med. <b>Fin</b>al-<b>we</b>ek <b>revi</b>sion: [06-<b>che</b>at-<b>she</b>et.<b>m</b>d](06-cheat-sheet.md). <b>Abbrevi</b>ations: [00-<b>abbrevi</b>ations-<b>glos</b>sary.<b>m</b>d](00-abbreviations-glossary.md).

## Table of contents

- [<b>Ta</b>sk 5.1: <b>Infrast</b>ructure <b>a</b>s <b>co</b>de](#task-51-infrastructure-as-code)
- [<b>Ta</b>sk 5.2: CI/CD <b>a</b>nd DevSecOps](#task-52-cicd-and-devsecops)
- [<b>Ta</b>sk 5.3: <b>Observa</b>bility <b>a</b>nd <b>monit</b>oring](#task-53-observability-and-monitoring)
- [<b>Ta</b>sk 5.4: <b>Operat</b>ional <b>autom</b>ation](#task-54-operational-automation)
- [<b>Gotc</b>has <b>a</b>nd <b>ex</b>am <b>tra</b>ps](#gotchas-and-exam-traps)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

---

## Task 5.1: Infrastructure as code

**Infrastructure as code (IaC)** = <b>descr</b>ibing <b>infrast</b>ructure (VPCs, <b>datab</b>ases, <b>rol</b>es) <b>i</b>n <b>fil</b>es <b>ke</b>pt <b>i</b>n <b>G</b>it, <b>a</b>nd <b>lett</b>ing <b>a</b> <b>to</b>ol <b>cre</b>ate <b>i</b>t. <b>Bene</b>fits: <b>repea</b>table <b>enviro</b>nments (<b>d</b>ev = <b>pr</b>od), <b>co</b>de <b>rev</b>iew <b>f</b>or <b>inf</b>ra <b>chan</b>ges, <b>hist</b>ory, <b>roll</b>back, <b>a</b>nd <b>rebui</b>lding <b>a</b> <b>who</b>le <b>Reg</b>ion <b>f</b>or DR.

### Declarative vs imperative IaC: CloudFormation and CDK (skill 5.1.1) `[also: DOP, SOA]`

- **Declarative** = <b>y</b>ou <b>desc</b>ribe <b>t</b>he **end state** ("<b>the</b>re <b>sho</b>uld <b>b</b>e <b>a</b> <b>buc</b>ket <b>wi</b>th <b>versi</b>oning <b>o</b>n"). <b>T</b>he <b>to</b>ol <b>wor</b>ks <b>o</b>ut <b>h</b>ow <b>t</b>o <b>g</b>et <b>the</b>re.
- **Imperative** = <b>y</b>ou <b>wri</b>te <b>t</b>he **steps** ("<b>cre</b>ate <b>buc</b>ket, <b>th</b>en <b>tu</b>rn <b>o</b>n <b>versi</b>oning").

**AWS CloudFormation (declarative)**
<b>Y</b>ou <b>wri</b>te <b>a</b> **template** (YAML <b>o</b>r JSON) <b>a</b>nd <b>dep</b>loy <b>i</b>t <b>a</b>s <b>a</b> **stack**. CloudFormation <b>crea</b>tes, <b>upda</b>tes <b>a</b>nd <b>dele</b>tes <b>t</b>he <b>resou</b>rces <b>a</b>s <b>o</b>ne <b>un</b>it.
- <b>Temp</b>late <b>sect</b>ions: **Parameters** (<b>inp</b>uts), **Mappings** (<b>loo</b>kup <b>tab</b>les, <b>f</b>or <b>exam</b>ple AMI <b>p</b>er <b>Reg</b>ion), **Conditions** (<b>cre</b>ate <b>th</b>is <b>on</b>ly <b>i</b>n <b>pr</b>od), **Resources** (<b>t</b>he <b>on</b>ly <b>requ</b>ired <b>sect</b>ion), **Outputs** (<b>val</b>ues <b>t</b>o <b>sh</b>ow <b>o</b>r **Export** <b>f</b>or <b>oth</b>er <b>sta</b>cks).
- **Change sets**: <b>prev</b>iew <b>exac</b>tly <b>wh</b>at <b>a</b>n <b>upd</b>ate <b>wi</b>ll <b>a</b>dd, <b>mod</b>ify <b>o</b>r **replace** <b>bef</b>ore <b>runn</b>ing <b>i</b>t.
- **Rollback**: <b>i</b>f <b>a</b>ny <b>reso</b>urce <b>fai</b>ls, <b>t</b>he <b>who</b>le <b>sta</b>ck <b>retu</b>rns <b>t</b>o <b>i</b>ts <b>la</b>st <b>go</b>od <b>sta</b>te. **Rollback triggers** <b>al</b>so <b>ro</b>ll <b>ba</b>ck <b>i</b>f <b>a</b> CloudWatch <b>ala</b>rm <b>fir</b>es <b>dur</b>ing <b>t</b>he <b>upd</b>ate.
- **Drift detection**: <b>fin</b>ds <b>resou</b>rces <b>chan</b>ged <b>manu</b>ally <b>outs</b>ide CloudFormation.
- <b>Prote</b>ction: **stack policies** (<b>blo</b>ck <b>upda</b>tes <b>t</b>o <b>crit</b>ical <b>resou</b>rces), **DeletionPolicy: Retain/Snapshot** (<b>ke</b>ep <b>t</b>he <b>data</b>base, <b>o</b>r <b>snap</b>shot <b>i</b>t, <b>i</b>f <b>t</b>he <b>sta</b>ck <b>i</b>s <b>dele</b>ted), **UpdateReplacePolicy**, <b>termin</b>ation <b>prote</b>ction.
- <b>Reu</b>se: **nested stacks**, **modules**, <b>a</b>nd **registry** <b>reso</b>urce <b>typ</b>es (<b>thi</b>rd-<b>par</b>ty <b>o</b>r <b>yo</b>ur <b>o</b>wn).
- **Custom resources**: <b>a</b> <b>Lam</b>bda <b>ru</b>ns <b>dur</b>ing <b>cre</b>ate/<b>upd</b>ate/<b>del</b>ete <b>f</b>or <b>anyt</b>hing CloudFormation <b>doe</b>sn't <b>supp</b>ort <b>nati</b>vely.
- **Git sync**: <b>t</b>he <b>sta</b>ck <b>depl</b>oys <b>automat</b>ically <b>fr</b>om <b>a</b> <b>G</b>it <b>re</b>po. **IaC generator**: **creates templates from resources that already exist** (<b>bui</b>lt <b>manu</b>ally). **Resource import** <b>bri</b>ngs <b>exis</b>ting <b>resou</b>rces <b>in</b>to <b>a</b> <b>sta</b>ck. **Stack refactoring** <b>mov</b>es <b>resou</b>rces <b>betw</b>een <b>sta</b>cks.
- EC2 <b>bootstr</b>apping: `cfn-init` (<b>confi</b>gure <b>t</b>he <b>inst</b>ance <b>fr</b>om <b>meta</b>data) <b>a</b>nd `cfn-signal` (<b>te</b>ll CloudFormation "<b>I</b>'m <b>rea</b>dy", <b>us</b>ed <b>wi</b>th <b>a</b> **CreationPolicy/WaitCondition**).

**AWS CDK (Cloud Development Kit)**
<b>Y</b>ou <b>wri</b>te <b>infrast</b>ructure <b>i</b>n <b>a</b> **real programming language** (TypeScript, <b>Pyt</b>hon, <b>Ja</b>va, <b>C</b>#, <b>G</b>o), <b>a</b>nd `cdk synth` **generates a CloudFormation template**. <b>Deplo</b>yment <b>sti</b>ll <b>go</b>es <b>thro</b>ugh CloudFormation, <b>s</b>o <b>y</b>ou <b>ke</b>ep <b>roll</b>back <b>a</b>nd <b>dri</b>ft <b>detec</b>tion.
- **Constructs** <b>a</b>re <b>buil</b>ding <b>blo</b>cks <b>a</b>t <b>thr</b>ee <b>lev</b>els:
  - **L1**: <b>a</b> <b>dir</b>ect 1:1 <b>mapp</b>ing <b>t</b>o CloudFormation <b>resou</b>rces (`CfnBucket`).
  - **L2**: <b>sens</b>ible <b>defa</b>ults <b>a</b>nd <b>hel</b>per <b>meth</b>ods (`new s3.Bucket(this, 'B', {versioned: true})`, `bucket.grantRead(role)`).
  - **L3 (patterns)**: <b>who</b>le <b>archite</b>ctures <b>i</b>n <b>o</b>ne <b>li</b>ne (<b>f</b>or <b>exam</b>ple <b>a</b>n ALB + <b>Farg</b>ate <b>serv</b>ice).
- **App → Stages → Stacks** <b>struc</b>ture. <b>Comm</b>ands: `cdk synth`, `cdk diff`, `cdk deploy`.
- **Bootstrap** (`cdk bootstrap`): <b>crea</b>tes <b>a</b>n S3 <b>buc</b>ket, ECR <b>re</b>po <b>a</b>nd <b>rol</b>es <b>i</b>n <b>ea</b>ch <b>tar</b>get <b>acco</b>unt/<b>Reg</b>ion <b>th</b>at CDK <b>nee</b>ds <b>t</b>o <b>dep</b>loy.
- **CDK Pipelines**: <b>a</b> **self-mutating** CodePipeline (<b>i</b>t <b>upda</b>tes <b>its</b>elf <b>wh</b>en <b>y</b>ou <b>cha</b>nge <b>t</b>he <b>pipe</b>line <b>co</b>de) <b>th</b>at <b>depl</b>oys <b>sta</b>ges <b>t</b>o <b>mult</b>iple <b>acco</b>unts <b>a</b>nd <b>Regi</b>ons.
- <b>Re</b>al-<b>co</b>de <b>bene</b>fits: <b>loo</b>ps, <b>condi</b>tions, <b>ty</b>pe <b>chec</b>king, **unit tests** (<b>asser</b>tions, <b>snap</b>shot <b>tes</b>ts), <b>a</b>nd **reusable constructs** <b>sha</b>red <b>a</b>s <b>libra</b>ries.

**Terraform** (HashiCorp, <b>thi</b>rd-<b>par</b>ty): <b>declar</b>ative (HCL), **multi-cloud**. <b>I</b>t <b>kee</b>ps <b>i</b>ts <b>o</b>wn **state file**, <b>whi</b>ch <b>sho</b>uld <b>li</b>ve <b>i</b>n S3 <b>wi</b>th <b>lock</b>ing.

**Choosing**: CloudFormation YAML <b>f</b>or <b>plat</b>form <b>tea</b>ms <b>a</b>nd <b>sim</b>ple, <b>audit</b>able <b>templ</b>ates. **CDK** <b>f</b>or <b>devel</b>opers <b>w</b>ho <b>wa</b>nt <b>abstra</b>ctions, <b>loo</b>ps, <b>ty</b>pe <b>saf</b>ety, <b>tes</b>ts <b>a</b>nd <b>reus</b>able <b>compo</b>nents. <b>Terra</b>form <b>f</b>or <b>mul</b>ti-<b>clo</b>ud <b>tea</b>ms.

**Exam traps**
- "<b>Devel</b>opers <b>wa</b>nt <b>reus</b>able, <b>test</b>able <b>infrast</b>ructure <b>compo</b>nents <b>i</b>n TypeScript" → **CDK constructs**.
- "<b>Bri</b>ng <b>manu</b>ally <b>crea</b>ted <b>resou</b>rces <b>und</b>er IaC" → **IaC generator / resource import**.
- "<b>Prev</b>iew <b>whet</b>her <b>a</b>n <b>upd</b>ate <b>wi</b>ll <b>repl</b>ace <b>t</b>he <b>data</b>base" → **change set**.
- "<b>Ke</b>ep <b>t</b>he <b>data</b>base <b>i</b>f <b>t</b>he <b>sta</b>ck <b>i</b>s <b>dele</b>ted" → **DeletionPolicy: Retain or Snapshot**.

### Policy as code: validate, enforce, fix drift (skill 5.1.2) `[also: SCS, DOP]`

**Policy as code** = <b>writ</b>ing <b>rul</b>es ("<b>a</b>ll RDS <b>mu</b>st <b>b</b>e <b>encry</b>pted", "<b>eve</b>ry <b>reso</b>urce <b>nee</b>ds <b>a</b> CostCenter <b>t</b>ag") <b>a</b>s <b>co</b>de <b>a</b>nd <b>chec</b>king <b>th</b>em <b>automat</b>ically. <b>T</b>he <b>ex</b>am <b>tes</b>ts **which tool acts at which stage**:

| <b>Sta</b>ge | <b>Wh</b>en | <b>Too</b>ls | <b>Eff</b>ect |
|---|---|---|---|
| **1. Authoring / CI** ("<b>shi</b>ft <b>le</b>ft") | <b>Whi</b>le <b>writ</b>ing <b>co</b>de <b>o</b>r <b>i</b>n <b>t</b>he <b>pipe</b>line | **cfn-lint** (<b>temp</b>late <b>err</b>ors), **CloudFormation Guard** (`cfn-guard`, <b>a</b> <b>ru</b>le <b>lang</b>uage <b>f</b>or <b>templ</b>ates), **CDK Aspects**, <b>Chec</b>kov, IAM <b>Acc</b>ess <b>Anal</b>yzer <b>cus</b>tom <b>pol</b>icy <b>che</b>cks | <b>Fa</b>il <b>t</b>he <b>bui</b>ld <b>ear</b>ly |
| **2. Deployment** (<b>proac</b>tive) | <b>Wh</b>en CloudFormation <b>i</b>s <b>abo</b>ut <b>t</b>o <b>cre</b>ate <b>t</b>he <b>reso</b>urce | **CloudFormation Hooks**, <b>Cont</b>rol <b>Tow</b>er **proactive controls**, <b>Con</b>fig **proactive** <b>evalu</b>ation | <b>Blo</b>ck (**fail**) <b>o</b>r **warn** <b>bef</b>ore <b>provis</b>ioning |
| **3. Preventive guardrails** | <b>O</b>n <b>eve</b>ry API <b>ca</b>ll, <b>fr</b>om <b>a</b>ny <b>to</b>ol | **SCPs / RCPs / declarative policies** | <b>De</b>ny <b>t</b>he API <b>ca</b>ll <b>its</b>elf |
| **4. Detective + remediation** | <b>Aft</b>er <b>t</b>he <b>reso</b>urce <b>exi</b>sts | **AWS Config rules** + **SSM Automation** <b>remedi</b>ation, <b>confor</b>mance <b>pac</b>ks | <b>Det</b>ect <b>a</b>nd <b>f</b>ix |
| **5. Drift** | <b>Wh</b>en <b>some</b>one <b>chan</b>ges <b>thi</b>ngs <b>b</b>y <b>ha</b>nd | CloudFormation **drift detection**, <b>Con</b>fig, <b>Cont</b>rol <b>Tow</b>er <b>dri</b>ft <b>rep</b>air | <b>R</b>e-<b>dep</b>loy <b>o</b>r <b>remed</b>iate |

**CDK Aspects** <b>vis</b>it **every construct** <b>i</b>n <b>a</b> CDK <b>a</b>pp <b>bef</b>ore <b>synth</b>esis <b>a</b>nd <b>c</b>an **validate** (<b>fa</b>il <b>i</b>f <b>a</b> <b>buc</b>ket <b>i</b>s <b>unencr</b>ypted) <b>o</b>r **modify** (<b>a</b>dd <b>ta</b>gs <b>a</b>nd <b>encry</b>ption <b>every</b>where). **cdk-nag** <b>i</b>s <b>a</b> <b>popu</b>lar <b>ru</b>le <b>pa</b>ck <b>bui</b>lt <b>o</b>n <b>Aspe</b>cts.

**CloudFormation Hooks** <b>r</b>un <b>yo</b>ur <b>che</b>cks <b>agai</b>nst <b>resou</b>rces, <b>sta</b>cks <b>o</b>r <b>cha</b>nge <b>se</b>ts **before CloudFormation provisions them**. **Guard hooks** <b>u</b>se <b>Gua</b>rd <b>rul</b>es, **Lambda hooks** <b>u</b>se <b>cus</b>tom <b>co</b>de, <b>a</b>nd <b>the</b>re <b>a</b>re <b>mana</b>ged <b>ho</b>ok <b>typ</b>es. <b>Th</b>ey <b>cat</b>ch <b>every</b>thing <b>depl</b>oyed <b>thro</b>ugh CloudFormation, **including CDK**, <b>n</b>o <b>mat</b>ter <b>w</b>ho <b>depl</b>oys.

**Exam traps**
- "<b>Blo</b>ck <b>a</b>ny CloudFormation <b>deplo</b>yment <b>th</b>at <b>crea</b>tes <b>a</b>n <b>unencr</b>ypted RDS <b>inst</b>ance, <b>regar</b>dless <b>o</b>f <b>w</b>ho <b>depl</b>oys" → **CloudFormation Hooks (Guard)** (<b>pl</b>us <b>a</b>n SCP <b>condi</b>tion <b>f</b>or <b>n</b>on-CloudFormation <b>pat</b>hs).
- "<b>A</b>ll CDK <b>sta</b>cks <b>mu</b>st <b>a</b>dd <b>encry</b>ption <b>a</b>nd <b>ta</b>gs <b>automat</b>ically" → **CDK Aspects**.
- "<b>Det</b>ect <b>a</b>nd <b>f</b>ix <b>man</b>ual <b>chan</b>ges" → **drift detection + Config remediation**.
- <b>Hoo</b>ks <b>a</b>ct **before** <b>crea</b>tion. <b>Con</b>fig <b>ac</b>ts **after**.

### Secrets in infrastructure code (skill 5.1.3) `[also: DOP]`

**Never put secrets in templates, parameters, EC2 user data or Git**: <b>th</b>ey <b>e</b>nd <b>u</b>p <b>i</b>n <b>cons</b>ole <b>vie</b>ws, <b>lo</b>gs <b>a</b>nd <b>hist</b>ory.

**CloudFormation**
- **Dynamic references** <b>fet</b>ch <b>t</b>he <b>val</b>ue <b>a</b>t <b>dep</b>loy <b>ti</b>me <b>with</b>out <b>i</b>t <b>appea</b>ring <b>i</b>n <b>t</b>he <b>temp</b>late:
  - `{{resolve:secretsmanager:MySecret:SecretString:password}}`
  - `{{resolve:ssm:/app/config}}` (<b>pla</b>in <b>param</b>eter), `{{resolve:ssm-secure:/app/pw}}` (SecureString, <b>suppo</b>rted <b>resou</b>rces <b>on</b>ly)
- **`ManageMasterUserPassword: true`** <b>o</b>n RDS/<b>Aur</b>ora: RDS **generates and stores the master password in Secrets Manager** <b>its</b>elf, <b>a</b>nd <b>nob</b>ody <b>ev</b>er <b>se</b>es <b>i</b>t.
- **`AWS::SecretsManager::Secret` with `GenerateSecretString`** <b>gener</b>ates <b>a</b> <b>ran</b>dom <b>sec</b>ret. **`SecretTargetAttachment`** <b>lin</b>ks <b>i</b>t <b>t</b>o <b>t</b>he <b>data</b>base, <b>a</b>nd <b>a</b> **rotation schedule** <b>reso</b>urce <b>tur</b>ns <b>o</b>n <b>autom</b>atic <b>rota</b>tion.
- <b>Param</b>eters <b>wi</b>th **`NoEcho`** <b>a</b>re <b>hid</b>den <b>i</b>n <b>cons</b>ole <b>a</b>nd API <b>out</b>put (<b>b</b>ut <b>th</b>at's <b>wea</b>ker <b>th</b>an <b>t</b>he <b>opti</b>ons <b>abo</b>ve).

**CDK**: `Secret.fromSecretNameV2(...)`, `SecretValue.secretsManager(...)`, `StringParameter.valueForStringParameter(...)`, <b>a</b>nd `Credentials.fromGeneratedSecret('admin')` <b>f</b>or <b>datab</b>ases.

**Terraform**: <b>re</b>ad <b>secr</b>ets <b>wi</b>th <b>da</b>ta <b>sour</b>ces, <b>ma</b>rk <b>outp</b>uts `sensitive`, <b>a</b>nd **protect the state file** (<b>i</b>t <b>c</b>an <b>cont</b>ain <b>secr</b>ets <b>i</b>n <b>pla</b>in <b>te</b>xt, <b>s</b>o <b>encr</b>ypt <b>i</b>t <b>a</b>nd <b>rest</b>rict <b>acc</b>ess).

**Exam trap:** "<b>Cre</b>ate <b>a</b>n RDS <b>data</b>base <b>v</b>ia CloudFormation <b>with</b>out <b>expo</b>sing <b>t</b>he <b>pass</b>word" → **`ManageMasterUserPassword`** <b>o</b>r **a generated secret + dynamic reference**.

### Multi-account and multi-Region deployments (skill 5.1.4) `[also: DOP, SOA]`

**CloudFormation StackSets** <b>dep</b>loy **one template as stacks in many accounts and Regions**.
- **Service-managed permissions** (<b>integ</b>rated <b>wi</b>th <b>Organiz</b>ations): <b>tar</b>get **OUs**, <b>a</b>nd <b>wi</b>th **automatic deployment** <b>tur</b>ned <b>o</b>n, **any new account added to that OU gets the stacks automatically** (<b>a</b>nd <b>remo</b>val <b>c</b>an <b>del</b>ete <b>o</b>r **retain** <b>th</b>em). <b>C</b>an <b>r</b>un <b>fr</b>om <b>a</b> **delegated admin** <b>acco</b>unt.
- **Self-managed permissions**: <b>y</b>ou <b>cre</b>ate <b>t</b>he <b>adm</b>in <b>a</b>nd <b>execu</b>tion <b>rol</b>es <b>your</b>self (<b>f</b>or <b>acco</b>unts <b>outs</b>ide <b>t</b>he <b>o</b>rg).
- **Deployment options**: <b>maxi</b>mum <b>concu</b>rrent <b>acco</b>unts, **failure tolerance** (<b>h</b>ow <b>ma</b>ny <b>fail</b>ures <b>bef</b>ore <b>stop</b>ping), **Region order**, <b>a</b>nd **parallel Region** <b>deplo</b>yment.
- <b>P</b>er-<b>acco</b>unt/<b>Reg</b>ion **parameter overrides**, <b>pl</b>us <b>dri</b>ft <b>detec</b>tion.

<b>Altern</b>atives: CDK <b>Pipel</b>ines <b>wi</b>th <b>a</b> <b>sta</b>ge <b>p</b>er <b>acco</b>unt/<b>Reg</b>ion, CodePipeline <b>cro</b>ss-<b>acco</b>unt/<b>cro</b>ss-<b>Reg</b>ion <b>acti</b>ons, <b>Cont</b>rol <b>Tow</b>er **CfCT/AFT**, **Service Catalog** (<b>se</b>lf-<b>serv</b>ice <b>appr</b>oved <b>prod</b>ucts), <b>Terra</b>form <b>wi</b>th <b>assu</b>med <b>rol</b>es, **Systems Manager Quick Setup** (<b>operat</b>ional <b>conf</b>igs <b>o</b>rg-<b>wi</b>de).

**Exam trap:** "<b>Dep</b>loy <b>t</b>he <b>sa</b>me IAM <b>rol</b>es <b>a</b>nd <b>Con</b>fig <b>rul</b>es <b>t</b>o <b>eve</b>ry <b>acco</b>unt <b>a</b>nd <b>Reg</b>ion, <b>inclu</b>ding <b>n</b>ew <b>acco</b>unts <b>automat</b>ically" → **service-managed StackSets with automatic deployment**.

---

## Task 5.2: CI/CD and DevSecOps

**CI (continuous integration)** = <b>eve</b>ry <b>co</b>de <b>cha</b>nge <b>i</b>s <b>automat</b>ically <b>bui</b>lt <b>a</b>nd <b>tes</b>ted. **CD (continuous delivery/deployment)** = <b>eve</b>ry <b>pass</b>ing <b>cha</b>nge <b>i</b>s <b>automat</b>ically <b>rele</b>ased (<b>wi</b>th <b>o</b>r <b>with</b>out <b>a</b> <b>man</b>ual <b>appr</b>oval). **DevSecOps** = <b>secu</b>rity <b>che</b>cks <b>bui</b>lt <b>in</b>to <b>th</b>at <b>pipe</b>line <b>inst</b>ead <b>o</b>f <b>do</b>ne <b>a</b>t <b>t</b>he <b>e</b>nd.

### CI/CD services (skill 5.2.1) `[also: DOP, DVA]`

**AWS CodePipeline (V2)**: <b>t</b>he <b>orches</b>trator. <b>A</b> <b>pipe</b>line <b>h</b>as **stages** (<b>Sou</b>rce → <b>Bui</b>ld → <b>Te</b>st → <b>Dep</b>loy), <b>ea</b>ch <b>wi</b>th **actions**.
- **Triggers** <b>filt</b>ered <b>b</b>y <b>bra</b>nch, <b>t</b>ag, <b>pu</b>ll <b>requ</b>est <b>o</b>r **file path**, <b>pl</b>us **pipeline variables**.
- **Execution modes**: **QUEUED** (<b>ru</b>ns <b>o</b>ne <b>aft</b>er <b>anot</b>her), **SUPERSEDED** (<b>a</b> <b>new</b>er <b>r</b>un <b>repl</b>aces <b>a</b> <b>wait</b>ing <b>old</b>er <b>o</b>ne), **PARALLEL**.
- **Stage conditions** (<b>rul</b>es <b>th</b>at <b>mu</b>st <b>pa</b>ss <b>t</b>o <b>ent</b>er <b>o</b>r <b>lea</b>ve <b>a</b> <b>sta</b>ge) <b>a</b>nd **automatic stage rollback** <b>o</b>n <b>fail</b>ure.
- **Manual approval** <b>acti</b>ons, <b>a</b>nd **cross-Region** <b>a</b>nd **cross-account** <b>acti</b>ons.
- <b>Sou</b>rce <b>fr</b>om GitHub/GitLab/<b>Bitbu</b>cket <b>thro</b>ugh **CodeConnections**. **CodeCommit** <b>i</b>s <b>avail</b>able <b>on</b>ly <b>t</b>o <b>exis</b>ting <b>custo</b>mers, <b>s</b>o <b>mo</b>st <b>tea</b>ms <b>u</b>se GitHub/GitLab.

**AWS CodeBuild**: <b>ru</b>ns <b>bui</b>ld <b>a</b>nd <b>te</b>st <b>comm</b>ands <b>fr</b>om <b>a</b> **`buildspec.yml`** <b>i</b>n <b>mana</b>ged <b>o</b>r <b>cus</b>tom <b>conta</b>iner <b>ima</b>ges. <b>Supp</b>orts **caching** (S3 <b>o</b>r <b>loc</b>al, <b>f</b>or <b>fas</b>ter <b>bui</b>lds), **running inside your VPC** (<b>t</b>o <b>rea</b>ch <b>priv</b>ate <b>resou</b>rces), <b>te</b>st <b>a</b>nd <b>cove</b>rage <b>repo</b>rts, <b>bat</b>ch <b>bui</b>lds, <b>a</b>nd <b>Lam</b>bda <b>comp</b>ute <b>f</b>or <b>qui</b>ck <b>bui</b>lds.

**AWS CodeDeploy**: <b>depl</b>oys <b>t</b>o **EC2/on-prem** (<b>i</b>n-<b>pla</b>ce <b>o</b>r <b>bl</b>ue/<b>gre</b>en), **Lambda** (<b>can</b>ary/<b>lin</b>ear <b>traf</b>fic <b>shif</b>ting <b>o</b>n <b>alia</b>ses) <b>a</b>nd **ECS** (<b>bl</b>ue/<b>gre</b>en). <b>I</b>t **rolls back automatically** <b>wh</b>en **CloudWatch alarms** <b>fi</b>re.

<b>Suppo</b>rting <b>serv</b>ices: **CodeArtifact** (<b>priv</b>ate <b>pack</b>age <b>repos</b>itory <b>f</b>or <b>n</b>pm/<b>p</b>ip/<b>Mav</b>en) <b>a</b>nd **ECR** (<b>conta</b>iner <b>ima</b>ges).

**Exam trap:** "<b>Pipe</b>line <b>fr</b>om GitHub <b>wi</b>th <b>tes</b>ts, <b>man</b>ual <b>appr</b>oval <b>t</b>o <b>pr</b>od <b>a</b>nd <b>autom</b>atic <b>roll</b>back <b>o</b>n <b>ala</b>rms" → **CodePipeline + CodeConnections + CodeBuild + manual approval + CodeDeploy with alarms**.

### Security scanning and artifact signing (skill 5.2.2) `[also: SCS]`

**Scanning in the pipeline**
- **Amazon Inspector**: ECR <b>enha</b>nced <b>scan</b>ning (<b>conti</b>nuous), **CI/CD plug-in** <b>sca</b>ns <b>o</b>f <b>ima</b>ges <b>a</b>nd SBOMs *<b>bef</b>ore* <b>push</b>ing, <b>Lam</b>bda <b>co</b>de <b>a</b>nd <b>depen</b>dency <b>scan</b>ning.
- **ECR basic scanning**.
- **SAST** (<b>Sta</b>tic <b>Applic</b>ation <b>Secu</b>rity <b>Test</b>ing, <b>analy</b>zing <b>sou</b>rce <b>co</b>de): <b>Ama</b>zon CodeGuru <b>Secu</b>rity, <b>Ama</b>zon <b>Q</b> <b>Devel</b>oper <b>co</b>de <b>revi</b>ews.
- **Secrets scanning** (<b>cat</b>ch <b>commi</b>tted <b>ke</b>ys), **IaC scanning** (<b>c</b>fn-<b>gua</b>rd, <b>Chec</b>kov), <b>depen</b>dency <b>che</b>cks (CodeArtifact + <b>Inspe</b>ctor).
- **DAST** (<b>Dyna</b>mic <b>Applic</b>ation <b>Secu</b>rity <b>Test</b>ing, <b>attac</b>king <b>t</b>he <b>runn</b>ing <b>a</b>pp): AWS <b>Secu</b>rity <b>Age</b>nt <b>penetr</b>ation <b>tes</b>ts <b>o</b>r <b>thi</b>rd-<b>par</b>ty <b>too</b>ls.

**Signing: proving an artifact wasn't tampered with**
- **AWS Signer** <b>i</b>s <b>a</b> <b>mana</b>ged <b>co</b>de-<b>sign</b>ing <b>serv</b>ice.
- **Lambda code signing**: <b>a</b> **code signing configuration** <b>o</b>n <b>t</b>he <b>func</b>tion <b>mea</b>ns <b>on</b>ly <b>co</b>de <b>sig</b>ned <b>b</b>y **trusted signing profiles** <b>c</b>an <b>dep</b>loy. <b>Anyt</b>hing <b>el</b>se <b>i</b>s <b>reje</b>cted (<b>o</b>r <b>war</b>ned <b>abo</b>ut).
- **Container image signing**: **Notation** (<b>a</b>n <b>op</b>en-<b>sou</b>rce <b>sign</b>ing <b>to</b>ol) + <b>t</b>he AWS <b>Sig</b>ner <b>plu</b>gin. <b>Signa</b>tures <b>a</b>re <b>sto</b>red <b>i</b>n ECR <b>ne</b>xt <b>t</b>o <b>t</b>he <b>ima</b>ge. <b>O</b>n EKS, <b>a</b>n **admission controller** (<b>Kyve</b>rno <b>o</b>r <b>Rat</b>ify) **verifies the signature** <b>a</b>nd <b>blo</b>cks <b>unsi</b>gned <b>ima</b>ges.
- IoT <b>ov</b>er-<b>t</b>he-<b>a</b>ir <b>upd</b>ate <b>sign</b>ing, <b>a</b>nd **KMS asymmetric keys** <b>f</b>or <b>cus</b>tom <b>sign</b>ing.

**Gates**: **fail the build** <b>o</b>n <b>crit</b>ical CVEs <b>o</b>r <b>pol</b>icy <b>viola</b>tions, <b>a</b>nd **only promote artifacts that are scanned and signed**.

**Exam traps**
- "<b>On</b>ly <b>dep</b>loy <b>conta</b>iner <b>ima</b>ges <b>th</b>at <b>a</b>re <b>scan</b>ned <b>a</b>nd <b>sig</b>ned" → **Inspector scan gate + Signer/Notation signing + admission verification**.
- "<b>Ens</b>ure <b>Lam</b>bda <b>co</b>de <b>wa</b>sn't <b>tamp</b>ered <b>wi</b>th" → **Lambda code signing**.

### Multi-account, multi-Region pipelines and artifact promotion (skill 5.2.3) `[also: DOP]`

**Standard pattern**
```
 Tools account                        Dev account     Test account     Prod account
 ┌──────────────────────────┐         ┌─────────┐     ┌─────────┐      ┌─────────┐
 │ CodePipeline + CodeBuild │──assume─►deploy role──► │deploy   │ ──►  │deploy   │
 │ S3 artifact bucket (KMS) │  role   │(CFN/    │     │role     │ appr.│role     │
 └──────────────────────────┘         │ CodeDeploy)   └─────────┘      └─────────┘
```
1. <b>A</b> <b>cent</b>ral **tools (deployment) account** <b>ru</b>ns <b>t</b>he <b>pipe</b>line.
2. <b>Artif</b>acts <b>s</b>it <b>i</b>n <b>a</b>n S3 <b>buc</b>ket **encrypted with a customer managed KMS key**. <b>T</b>he **key policy and bucket policy allow the target accounts** <b>t</b>o <b>re</b>ad <b>th</b>em. (<b>T</b>he AWS <b>mana</b>ged S3 <b>k</b>ey <b>c</b>an't <b>b</b>e <b>sha</b>red <b>cro</b>ss-<b>acco</b>unt. <b>Th</b>is <b>i</b>s <b>a</b> <b>clas</b>sic <b>tr</b>ap.)
3. <b>Ea</b>ch <b>tar</b>get <b>acco</b>unt <b>h</b>as <b>a</b> **cross-account IAM role** <b>trus</b>ted <b>b</b>y <b>t</b>he <b>too</b>ls <b>acco</b>unt. <b>T</b>he <b>pipe</b>line <b>assu</b>mes <b>i</b>t <b>t</b>o <b>r</b>un CloudFormation/CodeDeploy <b>the</b>re (**role delegation**).
4. **Cross-Region actions** <b>ne</b>ed <b>a</b>n <b>arti</b>fact <b>buc</b>ket <b>p</b>er <b>Reg</b>ion.
5. **Build once, promote the same artifact**: <b>t</b>he <b>exa</b>ct <b>ima</b>ge <b>dig</b>est <b>o</b>r <b>z</b>ip <b>vers</b>ion <b>th</b>at <b>pas</b>sed <b>te</b>st <b>go</b>es <b>t</b>o <b>pr</b>od. <b>Nev</b>er <b>rebu</b>ild <b>p</b>er <b>enviro</b>nment, <b>o</b>r <b>pr</b>od <b>m</b>ay <b>r</b>un <b>unte</b>sted <b>co</b>de.
6. <b>Man</b>ual <b>appr</b>oval <b>bef</b>ore <b>pr</b>od. ECR <b>cro</b>ss-<b>acco</b>unt <b>pu</b>ll <b>permis</b>sions <b>o</b>r <b>replic</b>ation <b>f</b>or <b>ima</b>ges.

**CDK Pipelines** <b>autom</b>ates <b>a</b>ll <b>o</b>f <b>th</b>is: <b>boots</b>trap <b>ea</b>ch <b>tar</b>get <b>acco</b>unt <b>wi</b>th `--trust <tools-account>`.

**Exam traps**
- "<b>Dep</b>loy <b>t</b>o <b>t</b>he <b>pr</b>od <b>acco</b>unt <b>fr</b>om <b>a</b> <b>sha</b>red <b>too</b>ls <b>acco</b>unt" → **cross-account roles + KMS key policy allowing the artifact bucket's key**.
- "<b>T</b>he <b>sa</b>me <b>bui</b>ld <b>mu</b>st <b>b</b>e <b>prom</b>oted <b>acr</b>oss <b>enviro</b>nments" → **build once, promote the immutable artifact**.

### Evaluating AI/ML applications in pipelines (skill 5.2.4) `[also: AIP, MLA]`

<b>Chan</b>ging <b>a</b> <b>pro</b>mpt, <b>a</b> <b>mod</b>el <b>o</b>r <b>a</b> <b>Knowl</b>edge <b>Ba</b>se <b>c</b>an <b>sile</b>ntly <b>ma</b>ke <b>answ</b>ers <b>wor</b>se. <b>Tre</b>at AI <b>qual</b>ity <b>li</b>ke <b>tes</b>ts.

**Amazon Bedrock Evaluations**
- **Model evaluation**: <b>autom</b>atic <b>metr</b>ics, **LLM-as-a-judge** (<b>a</b> <b>str</b>ong <b>mod</b>el <b>gra</b>des <b>answ</b>ers <b>f</b>or <b>correc</b>tness, <b>comple</b>teness, <b>faithf</b>ulness, <b>harmfu</b>lness <b>a</b>nd <b>s</b>o <b>o</b>n), <b>o</b>r **human evaluation** <b>tea</b>ms.
- **RAG evaluation**: <b>gra</b>des <b>retri</b>eval <b>on</b>ly (<b>d</b>id <b>w</b>e <b>fi</b>nd <b>t</b>he <b>rig</b>ht <b>chu</b>nks?) <b>o</b>r <b>retr</b>ieve-<b>a</b>nd-<b>gene</b>rate (<b>i</b>s <b>t</b>he <b>fin</b>al <b>ans</b>wer <b>corr</b>ect <b>a</b>nd <b>grou</b>nded?).
- <b>Ru</b>ns <b>o</b>n **curated test datasets** <b>a</b>nd <b>comp</b>ares <b>mod</b>els, <b>prom</b>pts <b>a</b>nd <b>Knowl</b>edge <b>Bas</b>es <b>si</b>de <b>b</b>y <b>si</b>de. <b>Resu</b>lts <b>g</b>o <b>t</b>o S3.

**In the pipeline**
- CodeBuild <b>o</b>r <b>St</b>ep <b>Funct</b>ions <b>ru</b>ns <b>a</b>n <b>evalu</b>ation <b>j</b>ob <b>o</b>n <b>eve</b>ry <b>pro</b>mpt, <b>mod</b>el <b>o</b>r <b>Knowl</b>edge <b>Ba</b>se <b>cha</b>nge.
- **Quality gates** <b>fa</b>il <b>t</b>he <b>rele</b>ase <b>i</b>f <b>sco</b>res <b>dr</b>op <b>bel</b>ow <b>thres</b>holds. <b>A</b>dd **guardrail tests** (<b>r</b>ed-<b>te</b>am <b>prom</b>pts, PII <b>leak</b>age), <b>regre</b>ssion <b>sui</b>tes, <b>a</b>nd <b>late</b>ncy <b>a</b>nd <b>co</b>st <b>budg</b>ets.
- <b>Hum</b>an <b>appr</b>oval <b>f</b>or <b>produ</b>ction.
- <b>F</b>or <b>cus</b>tom ML <b>mod</b>els: **SageMaker Pipelines** <b>evalu</b>ation <b>ste</b>ps + **Model Registry** <b>appr</b>oval <b>sta</b>tus, <b>a</b>nd **Clarify** <b>bi</b>as <b>che</b>cks.

**Exam trap:** "<b>Prev</b>ent <b>deplo</b>ying <b>a</b> <b>n</b>ew <b>pro</b>mpt <b>vers</b>ion <b>th</b>at <b>redu</b>ces <b>ans</b>wer <b>qual</b>ity" → **Bedrock evaluation job as a quality gate in the pipeline**.

### Deployment strategies with rollback (skill 5.2.5) `[also: DOP]`

| <b>Stra</b>tegy | <b>H</b>ow <b>i</b>t <b>wor</b>ks | AWS <b>implemen</b>tations | <b>Roll</b>back |
|---|---|---|---|
| **Blue/green** | <b>R</b>un <b>t</b>he <b>n</b>ew <b>vers</b>ion (**green**) **alongside** <b>t</b>he <b>o</b>ld (**blue**), <b>th</b>en <b>swi</b>tch <b>traf</b>fic <b>a</b>ll <b>a</b>t <b>on</b>ce (<b>o</b>r <b>gradu</b>ally) | CodeDeploy (EC2/ECS), ECS <b>nat</b>ive <b>bl</b>ue/<b>gre</b>en, <b>Elas</b>tic <b>Beans</b>talk CNAME <b>sw</b>ap, ALB <b>weig</b>hted <b>tar</b>get <b>gro</b>ups, <b>Rou</b>te 53 <b>weig</b>hts, <b>Lam</b>bda <b>ali</b>as <b>swi</b>tch, API <b>Gate</b>way <b>sta</b>ges, SageMaker <b>deplo</b>yment <b>guard</b>rails | <b>Swi</b>tch <b>traf</b>fic <b>ba</b>ck <b>t</b>o <b>bl</b>ue (<b>inst</b>ant) |
| **Canary** | <b>Se</b>nd <b>a</b> **small percentage first** (<b>f</b>or <b>exam</b>ple 10% <b>f</b>or 10 <b>minu</b>tes), <b>th</b>en <b>t</b>he <b>re</b>st | CodeDeploy <b>can</b>ary (<b>Lam</b>bda/ECS), API <b>Gate</b>way <b>can</b>ary, <b>Lam</b>bda <b>weig</b>hted <b>alia</b>ses, AppConfig, **CloudFront continuous deployment**, SageMaker | <b>Autom</b>atic <b>o</b>n CloudWatch <b>ala</b>rms |
| **Linear** | <b>Shi</b>ft <b>i</b>n **equal steps** (<b>f</b>or <b>exam</b>ple 10% <b>eve</b>ry <b>min</b>ute) | CodeDeploy <b>lin</b>ear, AppConfig <b>lin</b>ear, SageMaker <b>lin</b>ear | <b>Ala</b>rms |
| **Rolling** | <b>Repl</b>ace <b>insta</b>nces **in batches** <b>o</b>n <b>t</b>he <b>sa</b>me <b>fle</b>et | ASG **instance refresh** (<b>checkp</b>oints, <b>au</b>to <b>roll</b>back), ECS <b>roll</b>ing <b>wi</b>th **deployment circuit breaker**, EKS <b>Deploy</b>ments, CodeDeploy OneAtATime/HalfAtATime | <b>Circ</b>uit <b>brea</b>ker / `kubectl rollout undo` / <b>rede</b>ploy |

- **ECS deployment circuit breaker**: <b>i</b>f <b>n</b>ew <b>tas</b>ks <b>ke</b>ep <b>fail</b>ing <b>t</b>o <b>rea</b>ch <b>a</b> <b>heal</b>thy <b>sta</b>te, ECS **stops the deployment and rolls back** <b>automat</b>ically.
- <b>Lam</b>bda <b>wi</b>th **SAM**: `DeploymentPreference: Canary10Percent5Minutes` <b>wi</b>th <b>ala</b>rms, <b>implem</b>ented <b>b</b>y CodeDeploy.

**Exam traps**
- "<b>Shi</b>ft 10% <b>o</b>f <b>Lam</b>bda <b>traf</b>fic, <b>ro</b>ll <b>ba</b>ck <b>automat</b>ically <b>i</b>f <b>err</b>ors <b>ri</b>se" → **CodeDeploy canary + CloudWatch alarms** (SAM `DeploymentPreference`).
- "ECS <b>deplo</b>yment <b>fail</b>ing <b>hea</b>lth <b>che</b>cks <b>sho</b>uld <b>rev</b>ert <b>automat</b>ically" → **deployment circuit breaker**.
- "<b>Inst</b>ant <b>roll</b>back <b>wi</b>th <b>n</b>o <b>rede</b>ploy" → **blue/green**.

---

## Task 5.3: Observability and monitoring

**Observability** = <b>bei</b>ng <b>ab</b>le <b>t</b>o <b>te</b>ll **what's happening inside** <b>a</b> <b>sys</b>tem <b>fr</b>om <b>i</b>ts <b>outp</b>uts. <b>The</b>re <b>a</b>re <b>thr</b>ee <b>kin</b>ds <b>o</b>f <b>sig</b>nal:
- **Metrics**: <b>numb</b>ers <b>ov</b>er <b>ti</b>me (CPU %, <b>requ</b>ests <b>p</b>er <b>sec</b>ond, <b>err</b>or <b>cou</b>nt). <b>Che</b>ap, <b>a</b>nd <b>go</b>od <b>f</b>or <b>ala</b>rms <b>a</b>nd <b>tre</b>nds.
- **Logs**: <b>timest</b>amped <b>te</b>xt <b>reco</b>rds <b>o</b>f <b>eve</b>nts. <b>Deta</b>iled, <b>a</b>nd <b>go</b>od <b>f</b>or <b>investi</b>gating.
- **Traces**: <b>t</b>he <b>pa</b>th <b>o</b>f **one request** <b>acr</b>oss <b>ma</b>ny <b>serv</b>ices, <b>wi</b>th <b>tim</b>ing <b>f</b>or <b>ea</b>ch <b>h</b>op (<b>ea</b>ch <b>h</b>op <b>i</b>s <b>a</b> *<b>sp</b>an*). <b>Essen</b>tial <b>f</b>or <b>find</b>ing <b>t</b>he <b>sl</b>ow <b>o</b>r <b>bro</b>ken <b>serv</b>ice <b>i</b>n <b>a</b> <b>micros</b>ervice <b>cha</b>in.

### Standardized instrumentation (skill 5.3.1) `[also: DOP, SOA]`

**OpenTelemetry (OTel)** <b>i</b>s <b>t</b>he <b>op</b>en, <b>ven</b>dor-<b>neut</b>ral <b>stan</b>dard <b>f</b>or <b>produ</b>cing <b>metr</b>ics, <b>tra</b>ces <b>a</b>nd <b>lo</b>gs. **AWS Distro for OpenTelemetry (ADOT)** <b>i</b>s AWS's <b>suppo</b>rted <b>vers</b>ion: SDKs, **auto-instrumentation agents** (<b>Ja</b>va, <b>Pyt</b>hon, .NET, <b>No</b>de.<b>j</b>s: <b>telem</b>etry <b>wi</b>th <b>n</b>o <b>co</b>de <b>chan</b>ges) <b>a</b>nd <b>a</b> **collector** <b>th</b>at <b>expo</b>rts <b>t</b>o **CloudWatch, X-Ray, Amazon Managed Service for Prometheus** <b>o</b>r <b>thi</b>rd <b>part</b>ies. <b>Y</b>ou <b>instr</b>ument <b>on</b>ce <b>a</b>nd <b>c</b>an <b>cha</b>nge <b>back</b>ends <b>lat</b>er.

**Amazon CloudWatch**
- **Metrics**: <b>cus</b>tom <b>metr</b>ics, **Embedded Metric Format (EMF)** (<b>wri</b>te <b>metr</b>ics <b>a</b>s <b>struc</b>tured <b>l</b>og <b>lin</b>es, <b>whi</b>ch <b>i</b>s <b>che</b>ap <b>a</b>nd <b>asynch</b>ronous), <b>hi</b>gh <b>resol</b>ution (1-<b>sec</b>ond).
- **Logs**: **Logs Insights** (<b>que</b>ry <b>lang</b>uage), **metric filters** (<b>tu</b>rn <b>l</b>og <b>patt</b>erns <b>in</b>to <b>metr</b>ics), <b>l</b>og **anomaly detection**.
- **Application Signals**: <b>fr</b>om OTel <b>instrume</b>ntation <b>i</b>t **automatically** <b>bui</b>lds <b>serv</b>ice <b>ma</b>ps <b>a</b>nd <b>dashb</b>oards <b>o</b>f <b>t</b>he **golden signals** (<b>late</b>ncy, <b>err</b>ors, <b>traf</b>fic), <b>a</b>nd <b>le</b>ts <b>y</b>ou <b>def</b>ine **SLOs** (<b>ski</b>ll 5.3.7).
- **Transaction Search**: <b>inde</b>xes <b>a</b>ll <b>spa</b>ns, <b>s</b>o <b>y</b>ou <b>c</b>an <b>sea</b>rch <b>a</b>ny <b>requ</b>est.
- **Cross-account observability**: <b>o</b>ne <b>monit</b>oring <b>acco</b>unt <b>vie</b>ws <b>metr</b>ics, <b>lo</b>gs <b>a</b>nd <b>tra</b>ces <b>fr</b>om <b>ma</b>ny <b>sou</b>rce <b>acco</b>unts.
- <b>Dashb</b>oards, <b>a</b>nd **CloudWatch investigations** (AI-<b>assi</b>sted <b>ro</b>ot-<b>cau</b>se <b>anal</b>ysis).

**AWS X-Ray**: <b>distri</b>buted <b>trac</b>ing <b>wi</b>th <b>serv</b>ice <b>ma</b>ps, **sampling rules** (<b>tra</b>ce <b>a</b> <b>perce</b>ntage), **annotations** (<b>inde</b>xed <b>k</b>ey-<b>val</b>ues <b>f</b>or <b>filte</b>ring) <b>a</b>nd <b>gro</b>ups. <b>N</b>ow <b>integ</b>rated <b>wi</b>th CloudWatch <b>a</b>nd OpenTelemetry.

**Exam traps**
- "<b>Ven</b>dor-<b>neut</b>ral <b>instrume</b>ntation <b>send</b>ing <b>t</b>o CloudWatch <b>a</b>nd <b>X</b>-<b>R</b>ay" → **ADOT**.
- "<b>Autom</b>atic <b>serv</b>ice-<b>lev</b>el <b>dashb</b>oards <b>with</b>out <b>man</b>ual <b>instrume</b>ntation <b>wo</b>rk" → **Application Signals**.

### Monitoring containers (skill 5.3.2) `[also: SOA]`

**CloudWatch Container Insights** <b>coll</b>ects <b>metr</b>ics <b>a</b>nd <b>lo</b>gs <b>f</b>or <b>conta</b>iners:
- **ECS**: <b>clus</b>ter, <b>serv</b>ice <b>a</b>nd <b>ta</b>sk CPU, <b>mem</b>ory, <b>netw</b>ork <b>a</b>nd <b>stor</b>age (<b>wi</b>th <b>a</b>n **enhanced observability** <b>mo</b>de <b>f</b>or <b>mo</b>re <b>det</b>ail).
- **EKS**: <b>inst</b>all <b>t</b>he **CloudWatch Observability add-on** <b>f</b>or **enhanced observability**: <b>cont</b>rol <b>pla</b>ne, <b>no</b>de, <b>p</b>od <b>a</b>nd <b>conta</b>iner <b>metr</b>ics <b>a</b>nd <b>lo</b>gs, <b>pl</b>us <b>Applic</b>ation <b>Sign</b>als <b>integr</b>ation.

<b>Al</b>so: **Prometheus** <b>metr</b>ics <b>i</b>n **Amazon Managed Service for Prometheus** + **Amazon Managed Grafana** <b>dashb</b>oards (<b>com</b>mon <b>f</b>or <b>Kuber</b>netes <b>tea</b>ms), **FireLens / Fluent Bit** <b>t</b>o <b>rou</b>te <b>conta</b>iner <b>lo</b>gs, <b>a</b>nd ECS/EKS <b>eve</b>nts <b>i</b>n EventBridge.

**Exam trap:** "<b>P</b>er-<b>p</b>od CPU, <b>mem</b>ory <b>a</b>nd <b>rest</b>arts <b>f</b>or EKS <b>wi</b>th <b>mini</b>mal <b>set</b>up" → **Container Insights enhanced observability (CloudWatch Observability add-on)**.

### Multi-account log aggregation and archival (skill 5.3.3) `[also: SCS]`

**Getting logs from 300 accounts into one place**
```
 Source accounts                        Central logging account
 CloudWatch Logs ──subscription filter──► Destination ──► Kinesis Data Streams / Firehose ──► S3
 (or account-level subscription policy)  (policy allows                                     (and OpenSearch/Splunk)
                                          the whole org)
```
- <b>I</b>n <b>ea</b>ch <b>sou</b>rce <b>acco</b>unt, <b>a</b> **subscription filter** <b>o</b>n <b>a</b> <b>l</b>og <b>gro</b>up, <b>o</b>r <b>a</b>n **account-level subscription policy** <b>cove</b>ring <b>a</b>ll <b>l</b>og <b>gro</b>ups, <b>stre</b>ams <b>l</b>og <b>eve</b>nts <b>t</b>o <b>a</b> **destination** <b>i</b>n <b>t</b>he <b>cent</b>ral <b>acco</b>unt.
- <b>T</b>he <b>destin</b>ation's **policy allows the organization** (`aws:PrincipalOrgID`) <b>a</b>nd <b>forw</b>ards <b>t</b>o **Kinesis Data Streams or Firehose**, <b>whi</b>ch <b>wri</b>tes <b>t</b>o **S3** (<b>a</b>nd <b>optio</b>nally OpenSearch <b>o</b>r <b>Spl</b>unk).
- <b>I</b>f <b>y</b>ou <b>on</b>ly <b>ne</b>ed <b>t</b>o **view** <b>lo</b>gs <b>centr</b>ally <b>with</b>out <b>copy</b>ing <b>th</b>em, <b>u</b>se **CloudWatch cross-account observability**.
- <b>O</b>rg CloudTrail <b>a</b>nd <b>Con</b>fig <b>alre</b>ady <b>deli</b>ver <b>t</b>o <b>t</b>he <b>L</b>og <b>Arch</b>ive <b>acco</b>unt (<b>Dom</b>ain 2).

**Archiving cheaply**
- S3 **lifecycle**: <b>Stan</b>dard → **Standard-IA → Glacier Instant/Flexible → Deep Archive**.
- **Object Lock** <b>f</b>or <b>immuta</b>bility.
- **Athena** <b>f</b>or <b>occas</b>ional <b>quer</b>ies (<b>ha</b>ve <b>Fire</b>hose <b>conv</b>ert <b>t</b>o **partitioned Parquet** <b>t</b>o <b>ke</b>ep <b>quer</b>ies <b>che</b>ap).
- **CloudWatch Logs Infrequent Access** <b>cla</b>ss <b>f</b>or <b>lo</b>gs <b>ke</b>pt <b>i</b>n CloudWatch <b>b</b>ut <b>rar</b>ely <b>quer</b>ied.

**Exam trap:** "<b>Centr</b>alize <b>applic</b>ation <b>lo</b>gs <b>fr</b>om 300 <b>acco</b>unts <b>chea</b>ply <b>wi</b>th 7-<b>ye</b>ar <b>reten</b>tion" → **cross-account subscription → Firehose → S3 with lifecycle to Glacier Deep Archive**.

### Alerting (skill 5.3.4) `[also: SOA]`

**CloudWatch alarms** <b>wat</b>ch <b>a</b> <b>met</b>ric <b>a</b>nd <b>cha</b>nge <b>sta</b>te (OK → ALARM) <b>wh</b>en <b>a</b> <b>condi</b>tion <b>i</b>s <b>m</b>et.
- **Static thresholds**, **anomaly detection** (<b>ala</b>rm <b>wh</b>en <b>outs</b>ide <b>a</b>n ML-<b>lear</b>ned <b>nor</b>mal <b>ba</b>nd), **metric math** (<b>f</b>or <b>exam</b>ple <b>err</b>or <b>ra</b>te = <b>err</b>ors ÷ <b>requ</b>ests), <b>a</b>nd **Metrics Insights alarms** (<b>o</b>ne <b>ala</b>rm <b>ov</b>er <b>a</b> <b>who</b>le <b>fle</b>et <b>v</b>ia <b>a</b> <b>que</b>ry).
- **Composite alarms** <b>comb</b>ine <b>ala</b>rms <b>wi</b>th AND/OR ("<b>ala</b>rm <b>on</b>ly <b>i</b>f <b>late</b>ncy <b>i</b>s <b>hi</b>gh AND <b>err</b>ors <b>a</b>re <b>hi</b>gh"), <b>whi</b>ch **reduces alert noise**.

**Alarm actions**
- **SNS** → <b>ema</b>il, SMS, HTTP, <b>ch</b>at (<b>Sla</b>ck/<b>Tea</b>ms <b>v</b>ia **Amazon Q Developer in chat applications**).
- **Lambda**, **Auto Scaling** <b>acti</b>ons, **EC2 actions** (<b>st</b>op, <b>reb</b>oot, <b>reco</b>ver).
- **Systems Manager OpsItems** <b>a</b>nd **Incident Manager** (<b>o</b>n-<b>ca</b>ll <b>rotat</b>ions, **escalation**, <b>resp</b>onse <b>pla</b>ns <b>wi</b>th <b>runb</b>ooks).
- **EventBridge** (<b>ala</b>rm <b>sta</b>te <b>chan</b>ges <b>a</b>re <b>eve</b>nts, <b>s</b>o <b>y</b>ou <b>c</b>an <b>rou</b>te <b>th</b>em <b>anyw</b>here).
- **AWS User Notifications** <b>centra</b>lizes <b>notifi</b>cation <b>configu</b>ration.

<b>T</b>o <b>avo</b>id **alert fatigue**, <b>ale</b>rt <b>o</b>n <b>us</b>er <b>imp</b>act (SLO <b>bu</b>rn <b>rat</b>es) <b>rat</b>her <b>th</b>an <b>eve</b>ry CPU <b>spi</b>ke.

**Exam trap:** "<b>Pa</b>ge <b>o</b>n-<b>ca</b>ll <b>engin</b>eers <b>wi</b>th <b>escal</b>ation <b>a</b>nd <b>runb</b>ooks <b>wh</b>en SLOs <b>bre</b>ach" → **CloudWatch alarm → Incident Manager response plan**.

### AI/ML workload metrics (skill 5.3.5) `[also: MLA, AIP]`

**Model quality**: <b>offl</b>ine <b>a</b>nd <b>onl</b>ine <b>evalu</b>ation (<b>Bedr</b>ock <b>evalua</b>tions <b>o</b>n <b>samp</b>led <b>produ</b>ction <b>traf</b>fic, <b>us</b>er <b>thu</b>mbs <b>u</b>p/<b>do</b>wn). <b>F</b>or SageMaker <b>mod</b>els, **Model Monitor** <b>che</b>cks <b>fo</b>ur <b>thi</b>ngs <b>o</b>n <b>a</b> <b>sche</b>dule:
- **Data quality**: <b>do</b>es <b>li</b>ve <b>inp</b>ut <b>lo</b>ok <b>li</b>ke <b>t</b>he <b>trai</b>ning <b>da</b>ta?
- **Model quality**: <b>accu</b>racy, <b>on</b>ce <b>gro</b>und-<b>tru</b>th <b>lab</b>els <b>arr</b>ive.
- **Bias drift** <b>a</b>nd **feature attribution drift** (<b>wi</b>th **Clarify**).

**Agent performance**: <b>ta</b>sk <b>succ</b>ess <b>ra</b>te, <b>ste</b>ps <b>p</b>er <b>ta</b>sk, <b>to</b>ol-<b>ca</b>ll <b>err</b>ors <b>a</b>nd <b>late</b>ncy, <b>guard</b>rail <b>interve</b>ntions, <b>tok</b>ens <b>p</b>er <b>sess</b>ion, <b>loo</b>ps <b>a</b>nd <b>time</b>outs. <b>Sour</b>ces: **AgentCore Observability** (<b>st</b>ep-<b>b</b>y-<b>st</b>ep <b>tra</b>ces <b>o</b>f <b>age</b>nt <b>reaso</b>ning <b>a</b>nd <b>to</b>ol <b>cal</b>ls) <b>a</b>nd CloudWatch **generative AI observability** <b>dashb</b>oards.

**Inference latency and health**
- <b>Bedr</b>ock: `InvocationLatency`, **time to first token** (<b>k</b>ey <b>f</b>or <b>strea</b>ming <b>ch</b>at), `InvocationThrottles`, `InputTokenCount`/`OutputTokenCount`.
- SageMaker: `ModelLatency` (<b>ti</b>me <b>i</b>n <b>t</b>he <b>mod</b>el), `OverheadLatency` (<b>ti</b>me <b>i</b>n SageMaker <b>aro</b>und <b>t</b>he <b>mod</b>el), `Invocation5XXErrors`, <b>inst</b>ance <b>utiliz</b>ation.

**Drift** = <b>produ</b>ction <b>da</b>ta (<b>o</b>r <b>beha</b>vior) <b>gradu</b>ally <b>diffe</b>ring <b>fr</b>om <b>wh</b>at <b>t</b>he <b>mod</b>el <b>lear</b>ned, <b>whi</b>ch <b>degr</b>ades <b>accu</b>racy. <b>Det</b>ect <b>i</b>t <b>wi</b>th <b>Mod</b>el <b>Moni</b>tor <b>sched</b>ules, <b>distri</b>bution-<b>dist</b>ance <b>metr</b>ics, <b>a</b>nd **embedding drift** <b>f</b>or GenAI <b>inp</b>uts. **Trigger retraining** <b>thro</b>ugh EventBridge.

**Exam traps**
- "<b>Det</b>ect <b>da</b>ta <b>dri</b>ft <b>i</b>n <b>a</b> <b>produ</b>ction SageMaker <b>mod</b>el" → **Model Monitor**.
- "<b>Tra</b>ce <b>a</b>n <b>age</b>nt's <b>to</b>ol <b>cal</b>ls <b>a</b>nd <b>late</b>ncy <b>p</b>er <b>st</b>ep" → **AgentCore Observability**.

### User experience monitoring (skill 5.3.6) `[also: SOA]`

<b>T</b>wo <b>complem</b>entary <b>appro</b>aches:

**CloudWatch Synthetics (synthetic monitoring)**: **canaries** <b>a</b>re <b>scri</b>pts (<b>No</b>de.<b>j</b>s <b>o</b>r <b>Pyt</b>hon, <b>usi</b>ng <b>Puppe</b>teer <b>o</b>r <b>Sele</b>nium) <b>th</b>at <b>a</b>ct <b>li</b>ke <b>a</b> <b>us</b>er <b>o</b>n <b>a</b> <b>sche</b>dule (<b>eve</b>ry <b>min</b>ute, <b>f</b>or <b>exam</b>ple): <b>ca</b>ll <b>a</b>n API, <b>o</b>r <b>wa</b>lk <b>thro</b>ugh **login → search → checkout**. <b>Th</b>ey <b>r</b>un <b>fr</b>om AWS <b>Regi</b>ons <b>o</b>r **inside your VPC** (<b>f</b>or <b>inte</b>rnal <b>ap</b>ps), <b>capt</b>ure <b>screen</b>shots, HAR <b>fil</b>es (<b>netw</b>ork <b>tra</b>ces) <b>a</b>nd <b>vis</b>ual <b>compar</b>isons, <b>a</b>nd <b>y</b>ou <b>ala</b>rm <b>o</b>n `SuccessPercent` <b>o</b>r <b>dura</b>tion. <b>Th</b>ey <b>cat</b>ch <b>prob</b>lems **even when no real users are active** (<b>a</b>t 3 <b>a</b>.<b>m</b>.).

**CloudWatch RUM (real user monitoring)**: <b>a</b> JavaScript <b>snip</b>pet <b>i</b>n <b>yo</b>ur <b>w</b>eb <b>pag</b>es <b>coll</b>ects **real users'** <b>exper</b>ience: <b>pa</b>ge <b>lo</b>ad <b>tim</b>es (**Core Web Vitals**), JavaScript <b>err</b>ors <b>a</b>nd HTTP <b>err</b>ors, <b>bro</b>ken <b>do</b>wn <b>b</b>y **browser, device and country**, <b>a</b>nd <b>lin</b>ked <b>t</b>o <b>X</b>-<b>R</b>ay <b>tra</b>ces.

**CloudWatch Internet Monitor**: <b>sho</b>ws <b>wh</b>en **internet/ISP problems** (<b>outs</b>ide AWS) <b>aff</b>ect <b>yo</b>ur <b>use</b>rs <b>i</b>n <b>spec</b>ific <b>locat</b>ions.

**Exam traps**
- "<b>Det</b>ect <b>chec</b>kout <b>fail</b>ures <b>bef</b>ore <b>custo</b>mers <b>d</b>o, 24/7" → **Synthetics canary**.
- "<b>Meas</b>ure <b>act</b>ual <b>pa</b>ge <b>lo</b>ad <b>tim</b>es <b>b</b>y <b>coun</b>try <b>a</b>nd <b>brow</b>ser" → **RUM**.

### Service-level objectives (skill 5.3.7)

<b>Ter</b>ms:
- **SLI (Service Level Indicator)**: <b>a</b> <b>measur</b>ement <b>o</b>f <b>us</b>er <b>exper</b>ience, <b>f</b>or <b>exam</b>ple "% <b>o</b>f <b>chec</b>kout <b>requ</b>ests <b>th</b>at <b>succ</b>eed <b>i</b>n <b>und</b>er 500 <b>m</b>s".
- **SLO (Service Level Objective)**: <b>t</b>he <b>inte</b>rnal **target** <b>f</b>or <b>th</b>at SLI, <b>f</b>or <b>exam</b>ple "99.9% <b>ov</b>er 30 <b>da</b>ys".
- **SLA (Service Level Agreement)**: <b>t</b>he **contractual** <b>prom</b>ise <b>t</b>o <b>custo</b>mers, <b>wi</b>th <b>penal</b>ties. <b>Alw</b>ays **looser** <b>th</b>an <b>t</b>he SLO, <b>s</b>o <b>y</b>ou <b>bre</b>ach <b>t</b>he SLO (<b>a</b>nd <b>rea</b>ct) <b>bef</b>ore <b>t</b>he SLA.
- **Error budget**: <b>wh</b>at's <b>allo</b>wed <b>t</b>o <b>fa</b>il. 99.9% <b>ov</b>er 30 <b>da</b>ys = 0.1% = <b>abo</b>ut **43 minutes** <b>o</b>f <b>fail</b>ure <b>p</b>er <b>mon</b>th. <b>Whi</b>le <b>bud</b>get <b>rema</b>ins, <b>sh</b>ip <b>feat</b>ures. <b>Wh</b>en <b>i</b>t's <b>exhau</b>sted, **freeze releases** <b>a</b>nd <b>f</b>ix <b>reliab</b>ility (<b>a</b>n *<b>err</b>or <b>bud</b>get <b>pol</b>icy*).
- **Burn rate**: <b>h</b>ow <b>fa</b>st <b>y</b>ou're <b>usi</b>ng <b>t</b>he <b>bud</b>get. <b>A</b> <b>bu</b>rn <b>ra</b>te <b>o</b>f 1 <b>us</b>es <b>i</b>t <b>exac</b>tly <b>ov</b>er <b>t</b>he <b>per</b>iod, <b>a</b>nd 10 <b>us</b>es <b>i</b>t <b>i</b>n <b>a</b> <b>ten</b>th <b>o</b>f <b>t</b>he <b>ti</b>me. **Fast-burn alarms** <b>cat</b>ch <b>outa</b>ges, <b>a</b>nd **slow-burn alarms** <b>cat</b>ch <b>grad</b>ual <b>degrad</b>ation.

**CloudWatch Application Signals SLOs**: <b>def</b>ine SLIs (<b>late</b>ncy <b>o</b>r <b>availa</b>bility) <b>o</b>n <b>serv</b>ices <b>o</b>r <b>opera</b>tions (<b>o</b>r <b>a</b>ny CloudWatch <b>met</b>ric), <b>s</b>et <b>targ</b>ets <b>a</b>nd **intervals** (<b>roll</b>ing <b>o</b>r <b>cale</b>ndar), <b>tra</b>ck **attainment and remaining error budget**, <b>a</b>nd <b>cre</b>ate **burn-rate alarms**. <b>Dashb</b>oards <b>cov</b>er <b>a</b>ll SLOs.

**Exam trap:** "<b>Ale</b>rt <b>wh</b>en <b>t</b>he <b>chec</b>kout API <b>i</b>s <b>consu</b>ming <b>i</b>ts <b>mont</b>hly <b>err</b>or <b>bud</b>get <b>t</b>oo <b>fa</b>st" → **Application Signals SLO with a burn-rate alarm**.

---

## Task 5.4: Operational automation

### Health monitoring, capacity planning and responses (skill 5.4.1) `[also: SOA]`

**Health signals**: CloudWatch <b>ala</b>rms, ELB/<b>Rou</b>te 53 <b>hea</b>lth <b>che</b>cks, <b>Synth</b>etics, <b>Applic</b>ation <b>Sign</b>als, <b>a</b>nd **AWS Health** <b>eve</b>nts (AWS-<b>si</b>de <b>iss</b>ues <b>a</b>nd **scheduled maintenance** <b>su</b>ch <b>a</b>s EC2 <b>retir</b>ement). <b>Wi</b>th <b>t</b>he **organization view**, <b>the</b>se <b>a</b>re <b>visi</b>ble <b>acr</b>oss <b>a</b>ll <b>acco</b>unts <b>a</b>nd <b>arr</b>ive <b>i</b>n **EventBridge** <b>f</b>or <b>autom</b>ation.

**Capacity planning**
- <b>Usa</b>ge <b>tre</b>nds (CloudWatch, <b>Co</b>st <b>Expl</b>orer), <b>predi</b>ctive <b>scal</b>ing <b>forec</b>asts, <b>lo</b>ad <b>tes</b>ts.
- **Service Quotas**: <b>eve</b>ry <b>acco</b>unt <b>h</b>as <b>lim</b>its (vCPUs <b>p</b>er <b>inst</b>ance <b>fam</b>ily, ENIs, <b>Lam</b>bda <b>concur</b>rency…).
  - <b>Vi</b>ew **usage vs quota** <b>thro</b>ugh CloudWatch <b>usa</b>ge <b>metr</b>ics <b>a</b>nd <b>s</b>et **quota utilization alarms** (<b>f</b>or <b>exam</b>ple <b>a</b>t 80%).
  - **Request increases ahead** <b>o</b>f <b>laun</b>ches.
  - **Service Quotas templates**: <b>p</b>re-<b>appr</b>oved <b>incre</b>ases **applied automatically to new accounts** <b>crea</b>ted <b>i</b>n <b>t</b>he <b>o</b>rg.
- <b>Rese</b>rve <b>capa</b>city <b>f</b>or <b>plan</b>ned <b>eve</b>nts <b>a</b>nd <b>t</b>he DR <b>Reg</b>ion: <b>O</b>n-<b>Dem</b>and <b>Capa</b>city <b>Reserv</b>ations <b>a</b>nd <b>Capa</b>city <b>Blo</b>cks.

**Automated responses**: **EventBridge rules** (AWS <b>Hea</b>lth <b>eve</b>nts, <b>ala</b>rm <b>sta</b>te <b>chan</b>ges, ASG <b>a</b>nd ECS <b>eve</b>nts) → <b>Lam</b>bda, **Systems Manager Automation** <b>o</b>r <b>St</b>ep <b>Funct</b>ions. <b>Al</b>so OpsCenter OpsItems <b>a</b>nd <b>Inci</b>dent <b>Mana</b>ger.

**Exam traps**
- "<b>Avo</b>id <b>hitt</b>ing vCPU <b>lim</b>its <b>dur</b>ing <b>a</b> <b>prod</b>uct <b>lau</b>nch <b>acr</b>oss 50 <b>acco</b>unts" → **Service Quotas utilization alarms + quota templates / increase requests**.
- "<b>Automat</b>ically <b>a</b>ct <b>o</b>n <b>sched</b>uled EC2 <b>retir</b>ement <b>noti</b>ces" → **AWS Health → EventBridge → SSM Automation**.

### Safe automated remediation (skill 5.4.2)

<b>Autom</b>ation <b>th</b>at <b>fix</b>es <b>thi</b>ngs <b>c</b>an <b>al</b>so **break things at scale**. <b>A</b> <b>bug</b>gy <b>remedi</b>ation <b>o</b>n 5,000 <b>insta</b>nces <b>i</b>s <b>a</b>n <b>out</b>age. <b>Saf</b>ety <b>patt</b>erns:

- **Circuit breakers**: <b>st</b>op <b>call</b>ing <b>a</b> <b>fail</b>ing <b>depen</b>dency (<b>i</b>n <b>a</b>pp <b>libra</b>ries); <b>t</b>he ECS **deployment circuit breaker**; <b>St</b>ep <b>Funct</b>ions <b>err</b>or <b>hand</b>ling; **stop automated remediation after N failures**.
- **Rate limits / throttling**: API <b>Gate</b>way <b>throt</b>tles <b>a</b>nd <b>usa</b>ge <b>pla</b>ns, WAF <b>ra</b>te <b>rul</b>es, SQS <b>eve</b>nt <b>sou</b>rce **maximum concurrency**, <b>Lam</b>bda **reserved concurrency**. <b>F</b>or <b>autom</b>ation <b>specif</b>ically: **SSM Automation rate control** (<b>r</b>un <b>o</b>n <b>X</b> <b>targ</b>ets <b>a</b>t <b>a</b> <b>ti</b>me, <b>wi</b>th <b>a</b>n **error threshold** <b>th</b>at <b>sto</b>ps <b>every</b>thing <b>aft</b>er <b>Y</b> <b>fail</b>ures), StackSets <b>fail</b>ure <b>toler</b>ance, <b>Con</b>fig <b>remedi</b>ation <b>ret</b>ry <b>lim</b>its.
- **Bulkheads**: <b>sepa</b>rate <b>reso</b>urce <b>poo</b>ls <b>s</b>o <b>o</b>ne <b>fail</b>ure <b>doe</b>sn't <b>si</b>nk <b>every</b>thing: <b>rese</b>rved <b>concur</b>rency <b>p</b>er <b>func</b>tion, **separate queues per tenant or priority**, <b>cel</b>ls, <b>sepa</b>rate <b>acco</b>unts.
- **Retries with exponential backoff and jitter**: <b>wa</b>it 1s, 2s, 4s… <b>pl</b>us <b>rando</b>mness <b>s</b>o <b>thous</b>ands <b>o</b>f <b>clie</b>nts <b>d</b>on't <b>ret</b>ry <b>a</b>t <b>t</b>he <b>sa</b>me <b>inst</b>ant (<b>t</b>he AWS SDKs <b>d</b>o <b>th</b>is <b>b</b>y <b>defa</b>ult; <b>St</b>ep <b>Funct</b>ions `Retry` <b>h</b>as `BackoffRate` <b>a</b>nd `JitterStrategy`). <b>Ma</b>ke <b>acti</b>ons **idempotent** <b>s</b>o <b>retr</b>ies <b>a</b>re <b>sa</b>fe.
- **Human approval** <b>f</b>or <b>ris</b>ky <b>acti</b>ons (SSM `aws:approve` <b>st</b>ep, **Change Manager**), **Change Calendar** (<b>blo</b>ck <b>autom</b>ation <b>dur</b>ing <b>fre</b>eze <b>wind</b>ows), **limited blast radius** (<b>tar</b>get <b>subs</b>ets <b>b</b>y <b>t</b>ag), **dry runs**.

**Exam traps**
- "<b>Au</b>to-<b>remedi</b>ation <b>mu</b>st <b>n</b>ot <b>ta</b>ke <b>do</b>wn <b>t</b>he <b>who</b>le <b>fle</b>et <b>i</b>f <b>i</b>t <b>misbe</b>haves" → **SSM Automation rate control + error threshold**.
- "<b>Prev</b>ent <b>a</b> <b>fail</b>ing <b>downs</b>tream <b>serv</b>ice <b>fr</b>om <b>bei</b>ng <b>overwh</b>elmed <b>b</b>y <b>retr</b>ies" → **circuit breaker + exponential backoff with jitter**.

### Metric-based and scheduled scaling (skill 5.4.3) `[also: SOA]`

**EC2 Auto Scaling** <b>poli</b>cies:
- **Target tracking**: "<b>ke</b>ep <b>met</b>ric <b>X</b> <b>a</b>t <b>val</b>ue <b>Y</b>", <b>li</b>ke <b>a</b> <b>therm</b>ostat. <b>Com</b>mon <b>metr</b>ics: CPU, **ALB requests per target**, <b>o</b>r <b>a</b> <b>cus</b>tom <b>o</b>ne <b>su</b>ch <b>a</b>s **SQS backlog per instance** (<b>que</b>ue <b>len</b>gth ÷ <b>insta</b>nces).
- **Step scaling**: <b>a</b>dd <b>o</b>r <b>rem</b>ove <b>N</b> <b>insta</b>nces <b>a</b>t <b>ala</b>rm <b>thres</b>holds.
- **Scheduled actions**: <b>kno</b>wn <b>tim</b>es ("<b>a</b>t 08:00 <b>s</b>et <b>mini</b>mum <b>t</b>o 20").
- **Predictive scaling**: ML <b>forec</b>asts <b>dai</b>ly <b>a</b>nd <b>wee</b>kly <b>patt</b>erns <b>fr</b>om <b>hist</b>ory <b>a</b>nd **scales ahead** <b>o</b>f <b>t</b>he <b>lo</b>ad. <b>Sta</b>rt <b>i</b>n **forecast-only** <b>mo</b>de <b>t</b>o <b>vali</b>date.
- **Warm pools**: <b>ke</b>ep <b>p</b>re-<b>initia</b>lized (<b>stop</b>ped <b>o</b>r <b>hiber</b>nated) <b>insta</b>nces <b>rea</b>dy, <b>s</b>o <b>sl</b>ow-<b>boot</b>ing <b>ap</b>ps <b>sca</b>le <b>o</b>ut <b>quic</b>kly.
- **Instance refresh**: <b>roll</b>ing <b>replac</b>ement <b>f</b>or <b>n</b>ew AMIs.

**Application Auto Scaling** <b>do</b>es <b>t</b>he <b>sa</b>me <b>f</b>or ECS, DynamoDB, <b>Aur</b>ora <b>repl</b>icas, <b>Lam</b>bda <b>provis</b>ioned <b>concur</b>rency, SageMaker, EMR <b>a</b>nd <b>Sp</b>ot <b>Fle</b>et. <b>O</b>n EKS: **Karpenter**, **HPA**, **KEDA** (<b>Dom</b>ain 1).

**Exam trap:** "<b>Dai</b>ly <b>traf</b>fic <b>patt</b>ern; <b>insta</b>nces <b>ta</b>ke 10 <b>minu</b>tes <b>t</b>o <b>bo</b>ot" → **predictive scaling + warm pools**.

### Automated failure recovery (self-healing) (skill 5.4.4) `[also: SOA, DVA]`

| <b>Lay</b>er | <b>Se</b>lf-<b>heal</b>ing <b>mecha</b>nism |
|---|---|
| EC2 | **Auto Scaling health checks**: <b>tu</b>rn <b>o</b>n **ELB health checks** <b>s</b>o <b>insta</b>nces <b>th</b>at <b>a</b>re <b>runn</b>ing <b>b</b>ut <b>bro</b>ken (<b>a</b>pp <b>n</b>ot <b>respo</b>nding) <b>a</b>re <b>repl</b>aced, <b>n</b>ot <b>ju</b>st <b>on</b>es <b>th</b>at <b>cra</b>sh. **EC2 automatic recovery** <b>mov</b>es <b>a</b>n <b>inst</b>ance <b>t</b>o <b>n</b>ew <b>hard</b>ware |
| ECS | <b>T</b>he <b>serv</b>ice <b>sched</b>uler <b>repl</b>aces <b>stop</b>ped <b>o</b>r <b>unhea</b>lthy <b>tas</b>ks (**container health checks**, ELB <b>hea</b>lth <b>che</b>cks), <b>pl</b>us <b>t</b>he <b>deplo</b>yment <b>circ</b>uit <b>brea</b>ker |
| EKS | **Liveness probes** <b>rest</b>art <b>hu</b>ng <b>conta</b>iners. **Readiness probes** <b>rem</b>ove <b>po</b>ds <b>fr</b>om <b>traf</b>fic <b>unt</b>il <b>rea</b>dy. <b>No</b>de <b>au</b>to-<b>rep</b>air (<b>mana</b>ged <b>no</b>de <b>gro</b>ups / <b>Au</b>to <b>Mo</b>de) |
| <b>Lam</b>bda (<b>asy</b>nc) | <b>Bui</b>lt-<b>i</b>n <b>retr</b>ies (2 <b>b</b>y <b>defa</b>ult), **maximum event age**, <b>a</b>nd **on-failure destinations** (SQS/SNS/EventBridge/<b>Lam</b>bda) <b>o</b>r <b>a</b> DLQ <b>t</b>o <b>capt</b>ure <b>eve</b>nts <b>th</b>at <b>sti</b>ll <b>fa</b>il |
| <b>Lam</b>bda (<b>stre</b>ams) | **Bisect batch on error**, <b>m</b>ax <b>retr</b>ies, <b>m</b>ax <b>rec</b>ord <b>a</b>ge, <b>o</b>n-<b>fail</b>ure <b>destin</b>ation |
| SQS | **DLQ** <b>aft</b>er <b>N</b> <b>rece</b>ives, <b>th</b>en **redrive** <b>ba</b>ck <b>aft</b>er <b>fix</b>ing |
| <b>Datab</b>ases | RDS/<b>Aur</b>ora **automatic failover** |
| <b>Traf</b>fic | <b>Rou</b>te 53 / <b>Glo</b>bal <b>Accele</b>rator <b>fail</b>over, **ARC zonal autoshift** |

**Exam traps**
- "<b>Fai</b>led <b>asy</b>nc <b>Lam</b>bda <b>eve</b>nts <b>mu</b>st <b>b</b>e <b>capt</b>ured <b>f</b>or <b>reproc</b>essing" → **on-failure destination** (<b>o</b>r DLQ).
- "<b>Repl</b>ace <b>conta</b>iners <b>th</b>at <b>ha</b>ng <b>with</b>out <b>cras</b>hing" → **container health checks / liveness probes**.
- "<b>Insta</b>nces <b>pa</b>ss EC2 <b>sta</b>tus <b>che</b>cks <b>b</b>ut <b>t</b>he <b>a</b>pp <b>i</b>s <b>do</b>wn" → **ELB health checks on the ASG**.

### Automated runbooks for patching, remediation and scaling (skill 5.4.5) `[also: SOA]`

**AWS Systems Manager (SSM)** <b>i</b>s <b>t</b>he <b>opera</b>tions <b>tool</b>box. <b>Mana</b>ged <b>insta</b>nces <b>r</b>un <b>t</b>he **SSM Agent**.
- **Automation runbooks**: <b>mul</b>ti-<b>st</b>ep <b>workf</b>lows (<b>docum</b>ents).
  - **AWS-managed** <b>on</b>es <b>exi</b>st <b>f</b>or <b>com</b>mon <b>tas</b>ks: `AWS-RestartEC2Instance`, `AWS-UpdateLinuxAmi`, `AWSSupport-*` <b>troubles</b>hooting, `AWSConfigRemediation-*` <b>fix</b>es.
  - **Custom** <b>runb</b>ooks <b>supp</b>ort <b>appro</b>vals, <b>branc</b>hing <b>a</b>nd <b>scri</b>pts.
- **Run Command**: <b>r</b>un <b>a</b> <b>comm</b>and <b>o</b>n <b>ma</b>ny <b>insta</b>nces <b>a</b>t <b>on</b>ce, <b>wi</b>th <b>n</b>o SSH.
- **State Manager**: <b>ke</b>ep <b>insta</b>nces <b>i</b>n <b>a</b> <b>defi</b>ned <b>configu</b>ration (<b>r</b>e-<b>appl</b>ied <b>o</b>n <b>a</b> <b>sche</b>dule).
- **Patch Manager**: <b>basel</b>ines <b>pl</b>us **patch policies via Quick Setup** <b>acr</b>oss <b>t</b>he <b>o</b>rg, <b>dur</b>ing **Maintenance Windows**, <b>wi</b>th <b>compl</b>iance <b>repor</b>ting.
- **Change Manager** (<b>appro</b>vals) + **Change Calendar** (<b>fre</b>eze <b>wind</b>ows), **Incident Manager** <b>runb</b>ooks, **OpsCenter** (<b>operat</b>ional <b>wo</b>rk <b>ite</b>ms).
- **Triggers**: EventBridge <b>rul</b>es, **Config remediation**, CloudWatch <b>ala</b>rms, <b>sched</b>ules. <b>Ru</b>ns **multi-account and multi-Region** <b>fr</b>om <b>a</b> <b>deleg</b>ated <b>adm</b>in.

**Scaling runbooks**: **EventBridge Scheduler → Automation** <b>t</b>o <b>adj</b>ust ASG, ECS <b>o</b>r <b>Aur</b>ora <b>capa</b>city, <b>f</b>or <b>exam</b>ple <b>p</b>re-<b>scal</b>ing <b>bef</b>ore <b>a</b> <b>kno</b>wn <b>eve</b>nt.

**Exam traps**
- "<b>Mont</b>hly <b>patc</b>hing <b>acr</b>oss <b>a</b>ll <b>acco</b>unts <b>wi</b>th <b>appro</b>vals <b>a</b>nd <b>repor</b>ting" → **Patch Manager patch policies + Change Manager**.
- "<b>Automat</b>ically <b>f</b>ix <b>noncom</b>pliant <b>secu</b>rity <b>gro</b>ups" → **Config rule + SSM Automation remediation**.

---

## Gotchas and exam traps

- CDK **synthesizes CloudFormation** (<b>deplo</b>yment <b>i</b>s <b>sti</b>ll <b>declar</b>ative). **CDK Aspects** = <b>pol</b>icy <b>a</b>s <b>co</b>de <b>i</b>n CDK.
- **CloudFormation Hooks** <b>blo</b>ck <b>n</b>on-<b>compl</b>iant <b>resou</b>rces **before** <b>provis</b>ioning. **Config** <b>dete</b>cts **after**.
- <b>Secr</b>ets → **dynamic references** / **`ManageMasterUserPassword`**. <b>Nev</b>er <b>i</b>n <b>param</b>eters <b>o</b>r <b>us</b>er <b>da</b>ta.
- **Service-managed StackSets** <b>au</b>to-<b>dep</b>loy <b>t</b>o <b>n</b>ew <b>acco</b>unts <b>i</b>n <b>tar</b>get OUs.
- <b>Cro</b>ss-<b>acco</b>unt <b>pipel</b>ines <b>ne</b>ed **cross-account roles + a customer managed KMS key for the artifact bucket**.
- **Build once, promote** <b>t</b>he <b>sa</b>me <b>arti</b>fact.
- **Signer + Notation** <b>f</b>or <b>ima</b>ges. <b>Lam</b>bda **code signing configurations**.
- **Bedrock Evaluations** <b>a</b>s <b>qual</b>ity <b>gat</b>es <b>f</b>or <b>prom</b>pts, <b>mod</b>els <b>a</b>nd <b>Knowl</b>edge <b>Bas</b>es.
- **ADOT** = <b>ven</b>dor-<b>neut</b>ral <b>instrume</b>ntation. **Application Signals** = <b>autom</b>atic <b>gol</b>den <b>sign</b>als + SLOs + <b>bu</b>rn-<b>ra</b>te <b>ala</b>rms.
- **Composite alarms** <b>red</b>uce <b>noi</b>se. **Incident Manager** <b>f</b>or <b>pag</b>ing <b>a</b>nd <b>escal</b>ation.
- **Synthetics** = <b>scri</b>pted <b>che</b>cks. **RUM** = <b>re</b>al <b>use</b>rs.
- **SSM rate control + error thresholds** <b>f</b>or <b>sa</b>fe <b>remedi</b>ation. <b>Circ</b>uit <b>brea</b>kers, <b>bulkh</b>eads, <b>back</b>off <b>wi</b>th <b>jit</b>ter.
- **Service Quotas** <b>ala</b>rms <b>a</b>nd <b>templ</b>ates <b>bef</b>ore <b>b</b>ig <b>laun</b>ches.
- ASG <b>mu</b>st <b>u</b>se **ELB health checks** <b>t</b>o <b>cat</b>ch <b>bro</b>ken-<b>b</b>ut-<b>runn</b>ing <b>insta</b>nces.

## Quick-recall summary

- **IaC**: <b>declar</b>ative <b>v</b>s <b>imper</b>ative, CloudFormation <b>feat</b>ures (<b>cha</b>nge <b>se</b>ts, <b>dri</b>ft, <b>poli</b>cies, <b>cus</b>tom <b>resou</b>rces, IaC <b>gener</b>ator), CDK (<b>const</b>ructs, <b>boots</b>trap, <b>Pipel</b>ines), <b>pol</b>icy <b>a</b>s <b>co</b>de <b>b</b>y <b>sta</b>ge (<b>li</b>nt/<b>Gua</b>rd/<b>Aspe</b>cts → <b>Hoo</b>ks → SCPs → <b>Con</b>fig → <b>dri</b>ft), <b>secr</b>ets <b>v</b>ia <b>dyna</b>mic <b>refer</b>ences, StackSets.
- **CI/CD**: CodePipeline V2 / CodeBuild / CodeDeploy / CodeConnections, <b>scan</b>ning (<b>Inspe</b>ctor, SAST/DAST) <b>a</b>nd <b>sign</b>ing (<b>Sig</b>ner, <b>Nota</b>tion, <b>Lam</b>bda <b>co</b>de <b>sign</b>ing), <b>cro</b>ss-<b>acco</b>unt <b>promo</b>tion, <b>Bedr</b>ock <b>evalu</b>ation <b>gat</b>es, <b>bl</b>ue/<b>gre</b>en / <b>can</b>ary / <b>lin</b>ear / <b>roll</b>ing <b>wi</b>th <b>roll</b>back.
- **Observability**: <b>metr</b>ics/<b>lo</b>gs/<b>tra</b>ces, ADOT, CloudWatch, <b>X</b>-<b>R</b>ay, <b>Applic</b>ation <b>Sign</b>als, <b>Conta</b>iner <b>Insi</b>ghts, <b>cro</b>ss-<b>acco</b>unt <b>l</b>og <b>aggreg</b>ation + S3 <b>tie</b>rs, <b>ala</b>rms → SNS/<b>Inci</b>dent <b>Mana</b>ger, AI/ML <b>metr</b>ics (<b>Mod</b>el <b>Moni</b>tor, AgentCore <b>Observa</b>bility, <b>Bedr</b>ock <b>metr</b>ics), <b>Synth</b>etics <b>v</b>s RUM, SLI/SLO/SLA, <b>err</b>or <b>budg</b>ets <b>a</b>nd <b>bu</b>rn <b>rat</b>es.
- **Automation**: AWS <b>Hea</b>lth + <b>Serv</b>ice <b>Quo</b>tas, <b>sa</b>fe <b>remedi</b>ation <b>patt</b>erns, <b>tar</b>get <b>trac</b>king / <b>predi</b>ctive / <b>sched</b>uled <b>scal</b>ing, <b>se</b>lf-<b>heal</b>ing <b>p</b>er <b>lay</b>er, SSM <b>runb</b>ooks <b>f</b>or <b>patc</b>hing, <b>remedi</b>ation <b>a</b>nd <b>scal</b>ing.
