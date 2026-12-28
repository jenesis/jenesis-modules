# Module ownership drifters

Generated 2026-12-28. A module *drifts* when more than one groupId publishes the name and its `owners.tsv` does not yet name every publisher (no `owners.tsv`, or one that leaves some publishing groupId neither `allowed` nor `rejected`). Resolving a drift means deciding each groupId via `SetOwners` (which writes `allowed`/`rejected`); a fully-named module drops off this list.

| Category | Unresolved | Resolved via owners.tsv |
|---|---:|---:|
| explicit-rules | 181 | 564 |
| republisher | 8 | 16 |
| migration | 84 | 742 |
| fork | 305 | 253 |
| shaded | 174 | 1213 |
| tld-dropped | 17 | 69 |
| two-segments | 70 | 0 |
| unclassified | 369 | 16 |
| **total** | **1208** | **2873** |

The table covers all **4081** multi-owner modules (of **44550** modules scanned).

Timeline axis spans 2017-01 .. 2026-12 (today). Per group: decision `A`=allowed `R`=rejected `?`=undecided, `*`=current owner, then the publication range, latest version, and a `=` activity bar across the axis.

## explicit-rules (181)

Hand-curated overrides: a module matching an explicit rule is assigned to a fixed owner groupId regardless of the heuristic.

- The module name equals, or falls under, a hand-curated prefix in the explicit-owner map.
- Allow every publisher whose groupId falls under the mapped owner prefix; reject all other publishers.

| count | current owner | new owner(s) |
|---:|---|---|
| 3 | `org.jetbrains.kotlinx` | `org.jetbrains.kotlinx, org.jetbrains.intellij.deps.kotlinx` |
| 3 | `org.jetbrains.kotlinx` | `org.jetbrains.kotlinx, org.jetbrains.kotlin` |
| 1 | `com.github.ljun20160606` | `com.squareup.okhttp3` |
| 1 | `io.dropwizard.metrics5` | `io.dropwizard.metrics5, io.dropwizard.metrics` |
| 1 | `org.jetbrains.kotlinx` | `org.jetbrains.kotlinx, org.jetbrains.dokka, org.jetbrains.intellij.deps.kotlinx, org.jetbrains.kotlin` |
| 1 | `org.jetbrains.kotlinx` | `org.jetbrains.kotlinx, org.jetbrains.kotlinx.dataframe` |
| 1 | `org.springframework.security.experimental` | `org.springframework.security.experimental, org.springframework.security` |
| 1 | `ru.tinkoff.kora` | `ru.tinkoff.kora, io.koraframework` |
| 1 | `ru.tinkoff.kora.experimental` | `ru.tinkoff.kora.experimental, io.koraframework` |

```
org.objectweb.asm.commons  [explicit rule: owned by `org.ow2.asm`; 44 other group(s) rejected]
  A * org.ow2.asm                          2017-07..2026-10 9.11.1               |.===================|
  ?   io.micronaut.scala                   2026-11..2026-12 1.0.0-M6             |...................=|
  ?   org.ngengine                         2026-12..2026-12 0.18.2               |...................=|
  R   io.debezium                          2026-02..2026-12 3.8.0.Final          |.................===|
  R   org.teavm                            2023-03..2026-12 0.17.1               |............========|
  ?   io.github.jarrunner.teavm            2026-10..2026-12 0.17.0-jr.1          |...................=|
    + 39 more: com.appdynamics, org.copper-engine, org.gephi, com.apollographql.apollo, io.github.vesselloader, com.lealceldeiro, io.joern, cn.iservicego, org.tango-controls, com.apollographql.apollo3, de.firemage.autograder, com.yugabyte, (+27 more)
org.objectweb.asm  [explicit rule: owned by `org.ow2.asm`; 172 other group(s) rejected]
  A * org.ow2.asm                          2017-07..2026-10 9.11.1               |.===================|
  ?   org.ngengine                         2026-12..2026-12 0.18.2               |...................=|
  R   org.virtuslab.scala-cli              2023-05..2026-12 1.20.0               |............========|
  R   org.teavm                            2023-03..2026-12 0.17.1               |............========|
  ?   io.github.jarrunner.teavm            2026-10..2026-12 0.17.0-jr.1          |...................=|
  ?   com.aliyun.openservices.aiservice    2026-12..2026-12 1.3.1                |...................=|
    + 167 more: com.datadoghq, com.github.jnr, com.arinits.nullguard, org.fitnesse, io.spicelabs, se.swedenconnect.keycloak, gg.ginco.hytest, com.ibm.ta.sdk, be.ugent.idlab.knows, org.virtuslab, org.tiatesting, edu.berkeley.cs.jqf, (+155 more)
org.objectweb.asm.tree  [explicit rule: owned by `org.ow2.asm`; 23 other group(s) rejected]
  A * org.ow2.asm                          2017-07..2026-10 9.11.1               |.===================|
  ?   org.ngengine                         2026-12..2026-12 0.18.2               |...................=|
  R   org.jetbrains.compose.hot-reload     2025-10..2026-12 1.4.0-alpha01        |.................===|
  R   org.teavm                            2023-03..2026-12 0.17.1               |............========|
  ?   io.github.jarrunner.teavm            2026-10..2026-12 0.17.0-jr.1          |...................=|
  R   com.scylladb                         2025-12..2026-11 2.1.1                |.................===|
    + 18 more: dev.protsenko.jpamutator, io.github.lnyo-cly, io.joynr.tools.generator, org.opennms.newts, ch.exense.step, io.killedkenny.crossfuzz, com.lihaoyi, io.joern, io.github.llmagentbuilder, com.jordansamhi, com.liferay, com.uber.nullaway, (+6 more)
org.objectweb.asm.tree.analysis  [explicit rule: owned by `org.ow2.asm`; 18 other group(s) rejected]
  A * org.ow2.asm                          2018-01..2026-10 9.11.1               |..==================|
  ?   org.ngengine                         2026-12..2026-12 0.18.2               |...................=|
  R   org.teavm                            2023-03..2026-12 0.17.1               |............========|
  ?   io.github.jarrunner.teavm            2026-10..2026-12 0.17.0-jr.1          |...................=|
  R   org.bonitasoft.bpm                   2025-03..2026-11 10.0.5               |................====|
  ?   ch.exense.step                       2026-09..2026-09 3.30.4               |..................=.|
    + 13 more: org.apache.aries.spifly, com.codenameone, org.openidentityplatform.openidm.tools, org.mock-server, io.github.moliholy, com.webforj, com.weedow, org.noear, fish.payara.extras, za.co.absa.hermes, com.yotpo, org.apache.felix, (+1 more)
org.objectweb.asm.util  [explicit rule: owned by `org.ow2.asm`; 22 other group(s) rejected]
  A * org.ow2.asm                          2017-07..2026-10 9.11.1               |.===================|
  ?   org.ngengine                         2026-12..2026-12 0.18.2               |...................=|
  R   io.camunda                           2025-09..2026-12 8.8.51               |.................===|
  R   org.teavm                            2023-03..2026-12 0.17.1               |............========|
  ?   io.github.jarrunner.teavm            2026-10..2026-12 0.17.0-jr.1          |...................=|
  ?   com.javasolver                       2026-11..2026-11 3.0.0                |...................=|
    + 17 more: org.wso2.orbit.org.openjdk.nashorn, io.jactl, com.vmlens, com.webforj, io.joynr.tools.generator, io.joern, com.rookout, io.btrace, com.codacy, org.soot-oss, org.activecomponents.jadex, com.github.luxlang, (+5 more)
com.google.gson  [explicit rule: owned by `com.google.code.gson`; 556 other group(s) rejected]
  A * com.google.code.gson                 2019-10..2026-10 2.15.0               |.....===============|
  ?   org.meyvn                            2026-12..2026-12 1.9.6                |...................=|
  R   org.testng.testng-remote             2023-06..2026-12 1.8.1                |............========|
  R   com.aliyun                           2021-09..2026-12 12.3.4               |.........===========|
  ?   com.sap.oss.smart-test-picker        2026-12..2026-12 0.3.0                |...................=|
  ?   com.conaxgames                       2026-06..2026-12 2.0.10               |..................==|
    + 551 more: com.alibaba.ververica, io.jooby, int.esa.nmf.sdk, org.sonarsource.sonarlint.ls, org.operaton.bpm, org.sonarsource.sonarlint.core, com.github.jelmerk, com.aliyun.dts, io.github.scalapb-json, nl.trusttech, io.github.remix-pc, io.quarkus, (+539 more)
com.google.common  [explicit rule: owned by `com.google.guava`; 93 other group(s) rejected]
  A * com.google.guava                     2017-07..2026-11 33.8.0-android       |.===================|
  ?   io.github.vaquarkhan                 2026-12..2026-12 3.0.5                |...................=|
  ?   org.orbisgis.geoclimate              2026-12..2026-12 1.3.0                |...................=|
  ?   io.valkyrja                          2026-12..2026-12 26.6.4               |...................=|
  ?   org.openmicroscopy                   2026-12..2026-12 9.0.0                |...................=|
  ?   io.github.rroyoo.mockjdbc            2026-11..2026-12 0.1.0-beta.2         |...................=|
    + 88 more: dk.tbsalling, org.finos.legend.pure, org.apache.calcite.avatica, org.opendaylight.aaa, org.zowe.client.java.sdk, com.google.cloud, io.digiexpress, io.vitess, org.python, org.conductoross, org.bridgedb, io.github.spechurkin, (+76 more)
kora.konvert.ksp.extension  [explicit rule: owned by `ru.tinkoff.kora`, `io.koraframework`; 0 other group(s) rejected]
  ? * ru.tinkoff.kora                      2026-07..2026-12 1.2.27               |..................==|
  ?   io.koraframework                     2026-08..2026-10 2.0.0.RC2            |..................==|
kora.s3.client.aws  [explicit rule: owned by `ru.tinkoff.kora`, `io.koraframework`; 0 other group(s) rejected]
  ? * ru.tinkoff.kora.experimental         2025-01..2026-12 1.2.27               |...............=====|
  ?   io.koraframework                     2026-08..2026-10 2.0.0.RC2            |..................==|
kotlin.stdlib  [explicit rule: owned by `org.jetbrains.kotlin`; 242 other group(s) rejected]
  A * org.jetbrains.kotlin                 2019-01..2026-12 2.5.20-Beta1         |....================|
  ?   org.treblereel.j2cl                  2026-12..2026-12 v20261224-1          |...................=|
  ?   dev.otherlode                        2026-11..2026-12 0.1.2                |...................=|
  R   dev.robocode.tankroyale              2026-01..2026-12 1.7.0                |.................===|
  R   dev.hsbrysk                          2024-05..2026-12 1.3.1                |..............======|
  ?   com.halotukozak                      2026-12..2026-12 1.0.0-RC2            |...................=|
    + 237 more: de.darkatra.injector, net.corda, se.liu.research.hefquin, io.github.uulm-janbaudisch, com.rudderstack.sdk.java.analytics, zip.trev.trevrpc, ca.acendas, org.virtuslab, com.easemob.im, org.pgpainless, org.apache.seatunnel, dev.bmcreations, (+225 more)
com.google.common.util.concurrent.internal  [explicit rule: owned by `com.google.guava`; 27 other group(s) rejected]
  A * com.google.guava                     2023-10..2025-03 1.0.3                |.............====...|
  ?   io.crysknife.extensions              2026-12..2026-12 0.14                 |...................=|
  ?   io.github.davidwhitlock.joy.original 2026-12..2026-12 2.3.7                |...................=|
  ?   lv.ailab.morphotranscriber           2026-12..2026-12 1.202701.0           |...................=|
  ?   org.sonarsource.python               2026-08..2026-12 5.35.0.51447         |..................==|
  ?   io.github.mahmoudimus                2026-11..2026-12 0.11.2               |...................=|
    + 22 more: org.opendaylight.aaa, io.github.seogineer, io.github.mrdolch.formatter, org.apache.pinot, org.apache.hbase, com.ironcorelabs, org.opennms.alec.wrap, com.intergral.deep, com.datastrato, co.luminositylabs.oss.org.jboss.shrinkwrap.resolver, com.instaclustr, com.huaweicloud.dws, (+10 more)
feign.slf4j  [explicit rule: owned by `io.github.openfeign`; 1 other group(s) rejected]
  ? * io.github.openfeign                  2023-02..2026-12 14.0-alpha2          |............========|
  ?   org.apache.james                     2026-09..2026-09 3.9.1                |...................=|
feign.gson  [explicit rule: owned by `io.github.openfeign`; 2 other group(s) rejected]
  A * io.github.openfeign                  2023-02..2026-12 14.0-alpha2          |............========|
  ?   com.licensespring                    2026-10..2026-12 2.33.0               |...................=|
  R   com.appdynamics                      2025-10..2025-10 25.08.1524           |.................=..|
kotlin.stdlib.jdk8  [explicit rule: owned by `org.jetbrains.kotlin`; 247 other group(s) rejected]
  A * org.jetbrains.kotlin                 2019-01..2026-12 2.5.20-Beta1         |....================|
  R   com.gradleup                         2024-11..2026-12 0.11.3               |...............=====|
  R   com.google.genai                     2026-04..2026-12 2.12.0               |..................==|
  R   pl.wtx.symfonia                      2025-09..2026-12 0.1.9                |.................===|
  ?   io.github.falllazy                   2026-11..2026-12 2.12.0               |...................=|
  R   cn.ctyun                             2025-10..2026-12 1.0.4                |.................===|
    + 242 more: net.corda, com.aliyun.odps, com.aliyun, org.apache.flink, com.newrelic.agent.android, ai.realitydefender, org.apache.seatunnel, eu.rekawek.coffeegb, com.squareup.okhttp3, com.airbnb.viaduct, com.cyberark, io.github.graphdsl, (+230 more)
okio  [explicit rule: owned by `com.squareup.okio`; 4 other group(s) rejected]
  A * com.squareup.okio                    2018-02..2026-12 3.19.0               |..==================|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
  R   com.datadoghq.okio                   2023-09..2023-09 1.17.6               |.............=......|
  R   org.danbrough.okio                   2022-11..2022-11 3.3.0-alpha01        |...........=........|
  R   io.github.fabianterhorst             2021-08..2021-08 3.0.0                |.........=..........|
kotlinx.serialization.core  [explicit rule: owned by `org.jetbrains`; 29 other group(s) rejected]
  A * org.jetbrains.kotlinx                2021-09..2026-11 1.13.0               |.........===========|
  ?   org.jetbrains.kotlin                 2026-10..2026-12 2.5.20-Beta1         |...................=|
  R   dev.robocode.tankroyale              2026-01..2026-12 1.7.0                |.................===|
  R   love.forte.plugin.suspend-transform  2025-04..2026-12 2.5.0-0.15.0         |................====|
  ?   lol.simeon                           2026-06..2026-11 2.0.0                |..................==|
  ?   io.github.kscripting.amiops          2026-10..2026-11 7.5.0                |...................=|
    + 25 more: io.github.oewntk, dev.sebastiano.spectre, io.github.wangbax, com.squareup.wire, org.ldemetrios, io.github.lumamontes, dev.zacsweers.metro, io.typst, io.availe, dev.oglass, io.github.lexa-diky, com.toasttab.expediter, (+13 more)
kotlin.reflect  [explicit rule: owned by `org.jetbrains.kotlin`; 68 other group(s) rejected]
  A * org.jetbrains.kotlin                 2019-01..2026-12 2.5.20-Beta1         |....================|
  R   org.apache.pinot                     2025-09..2026-12 1.6.1                |.................===|
  ?   io.microservices.tools.canvas        2026-10..2026-10 0.15.0.RELEASE       |...................=|
  ?   com.utopia-rise                      2026-08..2026-10 1.0.0-rc3            |..................==|
  ?   org.octopusden.octopus.infrastructure 2026-07..2026-07 3.0.8                |..................=.|
  ?   io.github.barqdb.kotlin              2026-07..2026-07 4.1.0                |..................=.|
    + 63 more: io.github.rodrigotimoteo, com.airbnb.viaduct, io.github.abdullahkhan118, io.github.tobi-laa, io.github.kshulzh.kefir, io.github.xilinjia.krdb, io.github.snow1026, com.browserstack, com.simprints.realm.kotlin, org.pkl-lang, com.statsig, com.infomaniak.realm.kotlin, (+51 more)
kotlin.stdlib.jdk7  [explicit rule: owned by `org.jetbrains.kotlin`; 23 other group(s) rejected]
  A * org.jetbrains.kotlin                 2019-01..2026-12 2.5.20-Beta1         |....================|
  R   io.pyroscope                         2025-04..2026-12 2.10.0               |................====|
  ?   org.octopusden.octopus.jira          2026-06..2026-10 2.1.3                |..................==|
  ?   me.bechberger                        2026-06..2026-10 0.0.10               |..................==|
  R   com.github.shynixn.mccoroutine       2024-08..2026-09 2.23.0               |..............=====.|
  ?   net.maizegenetics                    2026-08..2026-08 5.2.98               |..................=.|
    + 18 more: io.github.zawarka03, com.kroegerama.openapi-kgen, io.github.team-sneakymouse, com.seanshubin.code.structure, me.xcue, org.partiql, io.github.wadoon.key, org.btmonier, com.slothiesmooth, com.slothiesmooth.links-detektor, hu.bme.mit.theta, dev.nelmin.spigot, (+6 more)
kotlinx.collections.immutable  [explicit rule: owned by `org.jetbrains`; 1 other group(s) rejected]
  ? * org.jetbrains.kotlinx                2026-07..2026-08 0.5.2                |..................=.|
  ?   org.jetbrains.kotlin                 2026-07..2026-12 2.5.20-Beta1         |..................==|
  ?   com.salesforce.revoman               2026-08..2026-08 0.90.0               |..................=.|
kotlinx.coroutines.core  [explicit rule: owned by `org.jetbrains`; 24 other group(s) rejected]
  A * org.jetbrains.kotlinx                2023-03..2026-12 1.12.0-rc01          |............========|
  ?   org.jetbrains.kotlin                 2026-10..2026-12 2.5.20-Beta1         |...................=|
  A   org.jetbrains.dokka                  2024-10..2026-12 2.3.1                |...............=====|
  ?   org.scip-code                        2026-11..2026-11 0.14.2               |...................=|
  R   com.airbnb.viaduct                   2026-05..2026-10 3.0.0                |..................==|
  ?   io.github.eilinwis                   2026-10..2026-10 1.0.0                |...................=|
    + 22 more: ca.acendas, love.forte.plugin.suspend-transform, org.jetbrains.intellij.deps.kotlinx, com.eygraber, org.openprojectx.java.dns, com.krillforge, org.openprojectx.hadoop.win, io.github.danbeldev, io.johnsonlee.kx, io.github.zimoyin, io.johnsonlee.exec, io.github.saumya-bhatt, (+10 more)
kotlinx.serialization.protobuf  [explicit rule: owned by `org.jetbrains`; 1 other group(s) rejected]
  A * org.jetbrains.kotlinx                2021-09..2026-11 1.13.0               |.........===========|
  ?   org.jetbrains.kotlin                 2026-01..2026-12 2.5.20-Beta1         |.................===|
  R   org.danbrough.kotlinx                2022-09..2023-03 1.5.0                |...........==.......|
com.codahale.metrics  [explicit rule: owned by `io.dropwizard`; 2 other group(s) rejected]
  A * io.dropwizard.metrics5               2018-02..2026-08 5.0.8                |..=================.|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
  R   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  A   io.dropwizard.metrics                2018-03..2026-08 4.2.40               |..=================.|
reactor.core  [explicit rule: owned by `io.projectreactor`; 3 other group(s) rejected]
  ? * io.projectreactor                    2019-09..2026-12 3.8.10               |.....===============|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
  ?   com.guicedee.modules.services        2026-08..2026-11 2.5.1                |..................==|
  ?   io.github.ltslab                     2026-10..2026-10 3.7.19-ltslab.1      |...................=|
com.sun.jna.platform  [explicit rule: owned by `net.java.dev.jna`; 3 other group(s) rejected]
  A * net.java.dev.jna                     2018-10..2026-06 5.19.1               |...================.|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
  ?   com.guicedee.modules.services        2026-10..2026-11 2.5.1                |...................=|
  R   ch.reportingsoft.birt                2025-04..2025-07 5.17.0               |................=...|
org.dataloader  [explicit rule: owned by `com.graphql-java`; 3 other group(s) rejected]
  A * com.graphql-java                     2022-06..2026-11 0.0.0-2026-11-01T06-25-28-9a28f7d |..........==========|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
  ?   com.guicedee.modules.services        2026-07..2026-11 2.5.1                |..................==|
  R   com.liferay                          2025-05..2025-05 3.2.0.JAKARTA-LIFERAY-PATCHED-1 |................=...|
com.sun.tools.xjc  [explicit rule: owned by `org.glassfish.jaxb`; 4 other group(s) rejected]
  A * org.glassfish.jaxb                   2018-07..2019-01 2.3.2                |...==...............|
  R   com.sun.xml.bind                     2018-07..2026-12 4.1.0-M1             |...=================|
  ?   gov.nasa.pds                         2026-06..2026-06 3.2.1                |..................=.|
  R   cn.lzgabel.jaxb.xml.bind             2022-03..2022-03 4.0.0                |..........=.........|
  R   com.github.shynixn                   2019-02..2019-02 1.0                  |....=...............|
com.sun.xml.txw2  [explicit rule: owned by `org.glassfish.jaxb`; 9 other group(s) rejected]
  A * org.glassfish.jaxb                   2018-07..2026-12 4.1.0-M1             |...=================|
  R   org.uma.jmetal                       2025-12..2026-12 8.0.1                |.................===|
  ?   ch.exense.step                       2026-08..2026-09 3.30.4               |..................=.|
  R   io.github.jeff-tian                  2026-02..2026-02 2.4.1                |.................=..|
  R   ai.starlake                          2022-04..2025-05 1.3.5                |..........=======...|
  R   com.jordansamhi                      2024-08..2024-08 1.1.8                |..............=.....|
    + 4 more: org.soot-oss, com.yotpo, cn.lzgabel.jaxb, org.apache.servicemix.bundles
kotlinx.coroutines.test.artifact_disambiguating_module  [explicit rule: owned by `org.jetbrains`; 0 other group(s) rejected]
  ? * org.jetbrains.kotlinx                2026-04..2026-12 1.12.0-rc01          |..................==|
  ?   org.jetbrains.intellij.deps.kotlinx  2026-09..2026-09 1.11.0-intellij-1    |..................=.|
kotlinx.coroutines.core.artifact_disambiguating_module  [explicit rule: owned by `org.jetbrains`; 0 other group(s) rejected]
  ? * org.jetbrains.kotlinx                2026-04..2026-12 1.12.0-rc01          |..................==|
  ?   org.jetbrains.intellij.deps.kotlinx  2026-09..2026-09 1.11.0-intellij-1    |..................=.|
kotlinx.coroutines.slf4j  [explicit rule: owned by `org.jetbrains`; 5 other group(s) rejected]
  A * org.jetbrains.kotlinx                2023-03..2026-12 1.12.0-rc01          |............========|
  ?   io.github.erenalpaslan               2026-08..2026-11 0.4.0                |..................==|
  A   org.jetbrains.intellij.deps.kotlinx  2025-09..2026-09 1.11.0-intellij-1    |.................==.|
  R   jp.co.gahojin.thrifty                2025-02..2025-05 4.6.3                |...............==...|
  R   io.github.vooft                      2024-09..2025-02 0.5.4                |...............=....|
  R   dev.suresh.kmp                       2024-06..2024-07 0.15.0               |..............=.....|
    + 1 more: xyz.block
spring.boot  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.test  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.2.1                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.websocket  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.2.1                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.test.autoconfigure  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.validation  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.web  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.web.services  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.webflux  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.rsocket  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2019-10..2026-12 4.2.1                |.....===============|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.security  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.test  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.thymeleaf  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.tomcat  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.mustache  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.oauth2.client  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-10..2026-12 4.1.4                |...=================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.oauth2.resource.server  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-10..2026-12 4.1.4                |...=================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.quartz  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.reactor.netty  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.jooq  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.json  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.log4j2  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.logging  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.mail  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.hateoas  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.integration  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.jdbc  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.jersey  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.jetty  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.neo4j  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.2.1                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.r2dbc  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2020-05..2026-12 4.1.4                |......==============|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.redis  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.redis.reactive  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.rest  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.freemarker  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.graphql  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2022-05..2026-12 4.1.4                |..........==========|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.groovy.templates  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.cassandra  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.couchbase  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.couchbase.reactive  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.elasticsearch  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.jdbc  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-10..2026-12 4.1.4                |...=================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.jpa  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.ldap  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.mongodb  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.mongodb.reactive  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.artemis  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.2.1                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.batch  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.cache  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.cassandra.reactive  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.activemq  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.actuator  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.amqp  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.properties.migrator  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.loader  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.maven.plugin  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.loader.tools  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.2.1                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.devtools  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.gradle.plugin  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.boot             2020-05..2026-12 4.1.4                |......==============|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
spring.boot.cli  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.1             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.configuration.metadata  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.configuration.processor  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.actuator  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.actuator.autoconfigure  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.antlib  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.autoconfigure  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.autoconfigure.processor  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-12 4.1.4                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.buildpack.platform  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2020-05..2026-12 4.1.4                |......==============|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.jdbc  [explicit rule: owned by `org.springframework`; 5 other group(s) rejected]
  A * org.springframework                  2017-09..2026-12 7.1.1                |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   org.gov4j.thirdparty.org.springframework 2024-12..2025-05 5.3.39-gov4j-2       |...............==...|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
spring.messaging  [explicit rule: owned by `org.springframework`; 5 other group(s) rejected]
  A * org.springframework                  2017-09..2026-12 7.0.12               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.2.19-ltslab.1      |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
spring.orm  [explicit rule: owned by `org.springframework`; 5 other group(s) rejected]
  A * org.springframework                  2017-09..2026-12 7.0.12               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   com.liferay                          2022-03..2025-05 5.3.39.LIFERAY-PATCHED-1.JAKARTA-LIFERAY-PATCHED-1 |..........=======...|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
spring.oxm  [explicit rule: owned by `org.springframework`; 5 other group(s) rejected]
  A * org.springframework                  2017-09..2026-12 7.0.12               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
  R   com.succsoft                         2024-12..2024-12 5.3.42               |...............=....|
spring.r2dbc  [explicit rule: owned by `org.springframework`; 4 other group(s) rejected]
  A * org.springframework                  2020-10..2026-12 7.0.12               |.......=============|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
spring.test  [explicit rule: owned by `org.springframework`; 7 other group(s) rejected]
  A * org.springframework                  2017-09..2026-12 7.0.12               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   org.gov4j.thirdparty.org.springframework 2024-12..2025-05 5.3.39-gov4j-2       |...............==...|
  R   com.liferay                          2025-05..2025-05 5.3.39.JAKARTA-LIFERAY-PATCHED-1 |................=...|
    + 2 more: net.xdob.springframework, com.succsoft
spring.tx  [explicit rule: owned by `org.springframework`; 7 other group(s) rejected]
  A * org.springframework                  2017-09..2026-12 7.0.12               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
  R   com.succsoft                         2024-12..2024-12 5.3.42               |...............=....|
    + 2 more: com.liferay, com.labun
spring.web  [explicit rule: owned by `org.springframework`; 10 other group(s) rejected]
  A * org.springframework                  2017-09..2026-12 7.0.12               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.2.19-ltslab.1      |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   org.gov4j.thirdparty.org.springframework 2024-12..2025-05 5.3.39-gov4j-2       |...............==...|
    + 5 more: com.liferay, net.xdob.springframework, com.succsoft, io.github.redteamobile, io.github.tfedyanin.springframework
spring.webflux  [explicit rule: owned by `org.springframework`; 6 other group(s) rejected]
  A * org.springframework                  2017-09..2026-12 7.0.12               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.2.19-ltslab.1      |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   org.gov4j.thirdparty.org.springframework 2024-12..2025-05 5.3.39-gov4j-2       |...............==...|
    + 1 more: net.xdob.springframework
spring.webmvc  [explicit rule: owned by `org.springframework`; 7 other group(s) rejected]
  A * org.springframework                  2017-09..2026-12 7.0.12               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.2.19-ltslab.1      |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   org.gov4j.thirdparty.org.springframework 2024-12..2025-05 5.3.39-gov4j-2       |...............==...|
    + 2 more: net.xdob.springframework, com.succsoft
spring.websocket  [explicit rule: owned by `org.springframework`; 5 other group(s) rejected]
  A * org.springframework                  2017-09..2026-12 7.0.12               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   org.gov4j.thirdparty.org.springframework 2024-12..2025-05 5.3.39-gov4j-2       |...............==...|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
spring.aop  [explicit rule: owned by `org.springframework`; 5 other group(s) rejected]
  A * org.springframework                  2017-09..2026-12 7.0.12               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
  R   com.succsoft                         2024-12..2024-12 5.3.42               |...............=....|
spring.aspects  [explicit rule: owned by `org.springframework`; 4 other group(s) rejected]
  A * org.springframework                  2017-09..2026-12 7.0.12               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
spring.beans  [explicit rule: owned by `org.springframework`; 7 other group(s) rejected]
  A * org.springframework                  2017-09..2026-12 7.0.12               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   org.gov4j.thirdparty.org.springframework 2024-12..2025-05 5.3.39-gov4j-2       |...............==...|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
    + 2 more: com.succsoft, com.liferay
spring.context  [explicit rule: owned by `org.springframework`; 7 other group(s) rejected]
  A * org.springframework                  2017-09..2026-12 7.0.12               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   org.gov4j.thirdparty.org.springframework 2024-12..2025-05 5.3.39-gov4j-2       |...............==...|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
    + 2 more: com.succsoft, com.liferay
spring.context.indexer  [explicit rule: owned by `org.springframework`; 4 other group(s) rejected]
  A * org.springframework                  2017-09..2026-12 7.0.12               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
spring.context.support  [explicit rule: owned by `org.springframework`; 7 other group(s) rejected]
  A * org.springframework                  2017-09..2026-12 7.0.12               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.2.19-ltslab.1      |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   org.gov4j.thirdparty.org.springframework 2024-12..2025-05 5.3.39-gov4j-2       |...............==...|
    + 2 more: net.xdob.springframework, com.succsoft
spring.core  [explicit rule: owned by `org.springframework`; 7 other group(s) rejected]
  A * org.springframework                  2017-09..2026-12 7.0.12               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.2.19-ltslab.1      |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   org.gov4j.thirdparty.org.springframework 2024-12..2025-05 5.3.39-gov4j-2       |...............==...|
    + 2 more: net.xdob.springframework, com.succsoft
spring.expression  [explicit rule: owned by `org.springframework`; 7 other group(s) rejected]
  A * org.springframework                  2017-09..2026-12 7.0.12               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.2.19-ltslab.1      |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   org.gov4j.thirdparty.org.springframework 2024-12..2025-05 5.3.39-gov4j-2       |...............==...|
    + 2 more: net.xdob.springframework, com.succsoft
spring.instrument  [explicit rule: owned by `org.springframework`; 4 other group(s) rejected]
  A * org.springframework                  2017-09..2026-12 7.0.12               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
spring.jms  [explicit rule: owned by `org.springframework`; 5 other group(s) rejected]
  A * org.springframework                  2017-09..2026-12 7.0.12               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   org.gov4j.thirdparty.org.springframework 2024-12..2025-05 5.3.39-gov4j-2       |...............==...|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
spring.security.oauth2.client  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.security         2017-11..2026-12 7.1.4                |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
spring.security.saml2.service.provider  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.security         2019-09..2026-12 7.0.10               |.....===============|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
spring.security.taglibs  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.security         2017-11..2026-12 7.2.1                |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
spring.security.test  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.security         2017-11..2026-12 7.0.10               |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
spring.security.web  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  ? * org.springframework.security         2017-11..2026-12 7.0.10               |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.11-ltslab.2      |...................=|
spring.security.config  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  ? * org.springframework.security         2017-11..2026-12 7.0.10               |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.11-ltslab.2      |...................=|
spring.security.core  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  ? * org.springframework.security         2017-11..2026-12 7.0.10               |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.11-ltslab.2      |...................=|
spring.security.crypto  [explicit rule: owned by `org.springframework`; 3 other group(s) rejected]
  A * org.springframework.security         2017-11..2026-12 7.0.10               |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.11-ltslab.2      |...................=|
  R   org.gov4j.thirdparty.org.springframework.security 2025-04..2025-04 5.8.16-gov4j-1       |................=...|
spring.security.data  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.security         2017-11..2026-12 7.0.10               |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
spring.security.ldap  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  ? * org.springframework.security         2017-11..2026-12 7.0.10               |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.11-ltslab.2      |...................=|
spring.security.messaging  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.security         2017-11..2026-12 7.0.10               |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
spring.security.oauth2.authorization.server  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.security.experimental 2020-08..2021-07 0.1.2                |.......===..........|
  A   org.springframework.security         2021-08..2026-12 7.0.10               |.........===========|
  ?   io.github.ltslab                     2026-10..2026-10 1.5.8-ltslab.2       |...................=|
  R   io.springboot.security               2022-06..2022-06 0.3.0                |..........=.........|
spring.security.oauth2.core  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  ? * org.springframework.security         2017-11..2026-12 7.0.10               |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.11-ltslab.2      |...................=|
spring.security.oauth2.jose  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  ? * org.springframework.security         2017-11..2026-12 7.0.10               |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.11-ltslab.2      |...................=|
spring.security.oauth2.resource.server  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  ? * org.springframework.security         2018-09..2026-12 7.0.10               |...=================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.11-ltslab.2      |...................=|
spring.security.rsocket  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.security         2019-09..2026-12 7.0.10               |.....===============|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
spring.security.acl  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.security         2017-11..2026-12 7.0.10               |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
spring.security.aspects  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.security         2017-11..2026-12 7.0.10               |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
spring.security.cas  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.security         2017-11..2026-12 7.0.10               |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
spring.integration.zip  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.integration      2023-05..2026-12 7.0.9                |............========|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.10-ltslab.1      |...................=|
spring.kafka  [explicit rule: owned by `org.springframework`; 3 other group(s) rejected]
  A * org.springframework.kafka            2017-09..2026-12 4.0.10               |.===================|
  ?   io.github.ltsboot.kafka              2026-12..2026-12 2.8.11.1             |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 3.3.16-ltslab.1      |...................=|
  R   ai.superstream                       2024-04..2024-05 2.8.4-alpha6         |..............=.....|
spring.kafka.test  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.kafka            2017-09..2026-12 4.0.10               |.===================|
  ?   io.github.ltsboot.kafka              2026-12..2026-12 2.8.11.1             |...................=|
spring.integration.ip  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.integration      2017-11..2026-12 7.1.4                |..==================|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.10-ltslab.1      |...................=|
spring.integration.syslog  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.integration      2017-11..2026-12 7.0.9                |..==================|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.10-ltslab.1      |...................=|
spring.integration.core  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.integration      2017-11..2026-12 7.0.9                |..==================|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.10-ltslab.1      |...................=|
spring.integration.file  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.integration      2017-11..2026-12 7.0.9                |..==================|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.10-ltslab.1      |...................=|
spring.integration.http  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.integration      2017-11..2026-12 7.0.9                |..==================|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.10-ltslab.1      |...................=|
spring.integration.jms  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.integration      2017-11..2026-12 7.0.9                |..==================|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.10-ltslab.1      |...................=|
spring.data.jpa  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.data             2017-10..2026-12 4.0.10               |.===================|
  ?   io.github.ltslab                     2026-10..2026-10 3.5.13-ltslab.2      |...................=|
  R   com.github.iherasymenko              2020-10..2020-11 2.3.4.2.RELEASE      |.......=............|
spring.data.rest.webmvc  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.data             2017-10..2026-12 5.0.10               |.===================|
  ?   io.github.ltslab                     2026-10..2026-10 4.5.13-ltslab.2      |...................=|
spring.batch.core  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.batch            2023-11..2026-12 6.0.7                |.............=======|
  ?   io.github.ltslab                     2026-10..2026-10 5.2.6-ltslab.2       |...................=|
spring.batch.infrastructure  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.batch            2023-11..2026-12 6.0.7                |.............=======|
  ?   io.github.ltslab                     2026-10..2026-10 5.2.6-ltslab.2       |...................=|
spring.rabbit  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.amqp             2017-10..2026-12 4.0.8                |.===================|
  ?   io.github.ltslab                     2026-10..2026-10 3.2.12-ltslab.1      |...................=|
spring.amqp  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.amqp             2017-10..2026-12 4.0.8                |.===================|
  ?   io.github.ltslab                     2026-10..2026-10 3.2.12-ltslab.1      |...................=|
spring.rabbit.junit  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.amqp             2017-10..2026-12 4.0.8                |.===================|
  ?   io.github.ltslab                     2026-10..2026-10 3.2.12-ltslab.1      |...................=|
reactor.netty.core  [explicit rule: owned by `io.projectreactor`; 2 other group(s) rejected]
  A * io.projectreactor.netty              2020-10..2026-12 1.3.10               |.......=============|
  ?   io.github.ltslab                     2026-10..2026-10 1.2.18-ltslab.1      |...................=|
  R   io.github.sunny-chung                2024-06..2024-06 1.1.20-patch1        |..............=.....|
reactor.netty.http  [explicit rule: owned by `io.projectreactor`; 2 other group(s) rejected]
  A * io.projectreactor.netty              2020-10..2026-12 1.3.10               |.......=============|
  ?   io.github.ltslab                     2026-10..2026-10 1.2.18-ltslab.1      |...................=|
  R   io.github.sunny-chung                2024-06..2024-06 1.1.20-patch1        |..............=.....|
reactor.netty.http.brave  [explicit rule: owned by `io.projectreactor`; 1 other group(s) rejected]
  ? * io.projectreactor.netty              2020-10..2026-12 1.3.10               |.......=============|
  ?   io.github.ltslab                     2026-10..2026-10 1.2.18-ltslab.1      |...................=|
kotlinx.serialization.json  [explicit rule: owned by `org.jetbrains`; 37 other group(s) rejected]
  A * org.jetbrains.kotlinx                2021-09..2026-11 1.13.0               |.........===========|
  R   com.google.devtools.ksp              2024-07..2026-12 2.3.16               |..............======|
  R   top.e404.statimg                     2026-05..2026-11 6.0.3                |..................==|
  ?   dev.sebastiano.spectre               2026-09..2026-09 0.6.0                |..................=.|
  R   ch.ubique.uniffi                     2025-07..2026-07 1.0.16               |................===.|
  R   com.emergetools                      2026-05..2026-05 4.4.1                |..................=.|
    + 33 more: com.github.skydoves, io.github.ruxbit.ksp, dev.mtctx.library, io.github.adokky, co.touchlab.skie, com.hadisatrio.libs.android, io.portone, com.pinterest.ktlint, community.flock.wirespec.plugin.cli, io.johnsonlee.kx, io.johnsonlee.exec, io.specmatic, (+21 more)
kotlinx.atomicfu  [explicit rule: owned by `org.jetbrains`; 2 other group(s) rejected]
  A * org.jetbrains.kotlinx                2021-11..2026-05 0.33.0               |.........==========.|
  ?   org.opencds.cqf.cql.ls               2026-12..2026-12 5.2.0                |...................=|
  R   org.danbrough.kotlinx                2022-08..2023-01 0.19.0a              |...........=........|
scala.library  [explicit rule: owned by `org.scala-lang`; 3 other group(s) rejected]
  A * org.scala-lang                       2018-03..2026-12 3.9.1-RC1            |..==================|
  ?   ch.epfl.lara                         2026-06..2026-12 3.11.0-RC1-bin-20261213-84c455a-NIGHTLY |..................==|
  ?   dev.propensive                       2026-08..2026-10 3.9.1-dev-p20        |..................==|
  R   com.github.xuwei-k                   2021-01..2021-01 2.13.3-bin-1ca7d14   |........=...........|
javafx.base  [explicit rule: owned by `org.openjfx`; 9 other group(s) rejected]
  A * org.openjfx                          2018-07..2026-11 25.0.5.1             |...=================|
  ?   io.github.palexdev                   2026-11..2026-12 27.3                 |...................=|
  R   org.glavo.hmcl.openjfx               2022-08..2026-08 25.0.4-linux-riscv64 |...........========.|
  R   com.googlecode.blaisemath            2022-08..2023-02 0.5.4                |...........==.......|
  R   org.jfxcore                          2020-12..2022-07 18-ea+1              |.......====.........|
  R   it.unibo.tuprolog.argumentation      2021-01..2021-10 0.5.1                |........==..........|
    + 4 more: it.unibo.tuprolog, com.github.nkb03, com.vwo.sdk, xyz.gianlu.librespot
javafx.controls  [explicit rule: owned by `org.openjfx`; 8 other group(s) rejected]
  A * org.openjfx                          2018-07..2026-11 25.0.5.1             |...=================|
  ?   io.github.palexdev                   2026-11..2026-12 27.3                 |...................=|
  ?   org.jrebirth.af                      2026-11..2026-11 12.0.1               |...................=|
  R   org.glavo.hmcl.openjfx               2022-08..2026-08 25.0.4-linux-riscv64 |...........========.|
  R   com.sta-soft                         2025-09..2026-06 1.2                  |.................==.|
  R   pro.verron.office-stamper            2026-03..2026-03 3.2                  |.................=..|
    + 3 more: org.jfxcore, org.jetbrains.lets-plot, io.github.martinheywang
javafx.graphics  [explicit rule: owned by `org.openjfx`; 8 other group(s) rejected]
  A * org.openjfx                          2018-07..2026-11 25.0.5.1             |...=================|
  ?   io.github.palexdev                   2026-11..2026-12 27.3                 |...................=|
  ?   org.jrebirth.af                      2026-11..2026-11 12.0.0               |...................=|
  R   org.glavo.hmcl.openjfx               2022-08..2026-08 25.0.4-linux-riscv64 |...........========.|
  R   io.github.makbn                      2025-10..2025-10 2.0.0                |.................=..|
  R   de.wenzlaff.twbibel                  2022-05..2024-12 0.1.1                |..........======....|
    + 3 more: de.pirckheimer-gymnasium, org.jfxcore, com.robotaccomplice
javafx.baseEmpty  [explicit rule: owned by `org.openjfx`; 3 other group(s) rejected]
  A * org.openjfx                          2018-08..2026-11 25.0.5.1             |...=================|
  ?   io.github.palexdev                   2026-11..2026-12 27.3                 |...................=|
  R   org.glavo.hmcl.openjfx               2022-08..2026-08 25.0.4-linux-riscv64 |...........========.|
  R   org.jfxcore                          2022-06..2022-07 18-ea+1              |..........=.........|
javafx.controlsEmpty  [explicit rule: owned by `org.openjfx`; 3 other group(s) rejected]
  A * org.openjfx                          2018-08..2026-11 25.0.5.1             |...=================|
  ?   io.github.palexdev                   2026-11..2026-12 27.3                 |...................=|
  R   org.glavo.hmcl.openjfx               2022-08..2026-08 25.0.4-linux-riscv64 |...........========.|
  R   org.jfxcore                          2022-06..2022-07 18-ea+1              |..........=.........|
javafx.fxml  [explicit rule: owned by `org.openjfx`; 5 other group(s) rejected]
  A * org.openjfx                          2018-07..2026-11 25.0.5.1             |...=================|
  ?   io.github.palexdev                   2026-11..2026-12 27.3                 |...................=|
  R   org.glavo.hmcl.openjfx               2022-08..2026-08 25.0.4-linux-riscv64 |...........========.|
  R   de.fraunhofer.iosb.ilt               2022-03..2025-05 0.37                 |..........=======...|
  R   org.jfxcore                          2020-12..2022-07 18-ea+1              |.......====.........|
  R   de.ipk-gatersleben                   2020-07..2020-07 3.0.2                |.......=............|
javafx.fxmlEmpty  [explicit rule: owned by `org.openjfx`; 3 other group(s) rejected]
  A * org.openjfx                          2018-08..2026-11 25.0.5.1             |...=================|
  ?   io.github.palexdev                   2026-11..2026-12 27.3                 |...................=|
  R   org.glavo.hmcl.openjfx               2022-08..2026-08 25.0.4-linux-riscv64 |...........========.|
  R   org.jfxcore                          2022-06..2022-07 18-ea+1              |..........=.........|
javafx.graphicsEmpty  [explicit rule: owned by `org.openjfx`; 3 other group(s) rejected]
  A * org.openjfx                          2018-08..2026-11 25.0.5.1             |...=================|
  ?   io.github.palexdev                   2026-11..2026-12 27.3                 |...................=|
  R   org.glavo.hmcl.openjfx               2022-08..2026-08 25.0.4-linux-riscv64 |...........========.|
  R   org.jfxcore                          2020-12..2022-07 18-ea+1              |.......====.........|
javafx.swing  [explicit rule: owned by `org.openjfx`; 4 other group(s) rejected]
  A * org.openjfx                          2018-07..2026-11 25.0.5.1             |...=================|
  ?   io.github.palexdev                   2026-11..2026-12 27.3                 |...................=|
  R   org.glavo.hmcl.openjfx               2022-08..2026-08 25.0.4-linux-riscv64 |...........========.|
  R   org.jfxcore                          2022-06..2022-07 18-ea+1              |..........=.........|
  R   de.ipk-gatersleben                   2021-05..2021-05 3.0.3                |........=...........|
javafx.swingEmpty  [explicit rule: owned by `org.openjfx`; 3 other group(s) rejected]
  A * org.openjfx                          2018-08..2026-11 25.0.5.1             |...=================|
  ?   io.github.palexdev                   2026-11..2026-12 27.3                 |...................=|
  R   org.glavo.hmcl.openjfx               2022-08..2026-08 25.0.4-linux-riscv64 |...........========.|
  R   org.jfxcore                          2022-06..2022-07 18-ea+1              |..........=.........|
okhttp3  [explicit rule: owned by `com.squareup.okhttp3`; 11 other group(s) rejected]
  R * com.github.ljun20160606              2018-02..2018-02 3.10.0               |..=.................|
  ?   com.arcadedb                         2026-09..2026-12 26.12.1              |..................==|
  R   org.eclipse.csi                      2026-03..2026-11 0.11.0               |.................===|
  ?   ai.suvir                             2026-11..2026-11 1.0.3                |...................=|
  A   com.squareup.okhttp3                 2018-02..2026-10 4.12.1               |..==================|
  ?   com.huaweicloud                      2026-10..2026-10 3.26.9               |...................=|
    + 6 more: com.squareup.wire, org.testcontainers, io.github.mashanshui, com.huanli233.okhttp3-compat, io.github.sunny-chung, com.datadoghq.okhttp3
spring.boot.jarmode.layertools  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2020-05..2024-11 3.2.12               |......==========....|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.aop  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-06 3.5.16               |..=================.|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.jta.atomikos  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2023-11 2.7.18               |..============......|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.undertow  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-06 3.5.16               |..=================.|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.jcl  [explicit rule: owned by `org.springframework`; 4 other group(s) rejected]
  A * org.springframework                  2017-09..2026-06 6.2.19               |.==================.|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
spring.security.openid  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.security         2017-11..2024-11 5.7.14               |..==============....|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
spring.security.remoting  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.security         2017-11..2024-11 5.7.14               |..==============....|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
kotlinx.serialization.cbor  [explicit rule: owned by `org.jetbrains`; 3 other group(s) rejected]
  A * org.jetbrains.kotlinx                2021-09..2026-11 1.13.0               |.........===========|
  ?   dev.sebastiano.spectre               2026-09..2026-11 0.10.0               |..................==|
  R   org.danbrough.kotlinx                2022-09..2023-03 1.5.0                |...........==.......|
  R   io.github.pluginloader               2022-01..2022-01 1.0.0                |..........=.........|
jul.to.slf4j  [explicit rule: owned by `org.slf4j`; 18 other group(s) rejected]
  A * org.slf4j                            2019-02..2026-09 2.0.20               |....===============.|
  ?   com.zonzonzon                        2026-09..2026-11 1.1.9                |...................=|
  R   net.finmath                          2025-11..2026-08 3.0.0                |.................==.|
  ?   io.github.zhouzhoucoder              2026-07..2026-07 6.0                  |..................=.|
  ?   xyz.hldev.libra-common               2026-06..2026-06 1.0.1                |..................=.|
  R   de.codecentric                       2024-01..2026-02 3.3.0                |.............=====..|
    + 13 more: io.github.davincilll, io.github.daone-dadp, io.kestra.plugin, io.github.tky0065, com.itxk.maven, io.github.srilathakarri, de.fraunhofer.iosb.ilt.faaast.registry, org.easypeelsecurity, io.github.tracedin, com.github.kaklakariada, com.tencent.cloud, org.conductoross, (+1 more)
imgui.app  [explicit rule: owned by `io.github.spair`; 1 other group(s) rejected]
  ? * io.github.spair                      2022-12..2026-07 1.92.7.1             |...........========.|
  ?   io.github.lionblazer                 2026-08..2026-08 1.92.5.1             |..................=.|
```

## republisher (8)

Earliest owner is foreign to the module name while a natural-namespace owner is also present (shaded / repackaged jars).

- The earliest (current) owner's groupId is foreign to the module name: the name does not fall under it.
- A natural-namespace owner - a publisher whose groupId the module name does fall under - is also present.
- The foreign earliest owner is still globally active (a dormant one would be a relocation, see migration).
- Allow the natural owner; reject the foreign republisher.

| count | current owner | new owner(s) |
|---:|---|---|
| 1 | `com.atlassian.commonmark` | `org.commonmark` |
| 1 | `com.github.ppodgorsek.email` | `org.apache.commons` |
| 1 | `com.sun.activation` | `jakarta.activation` |
| 1 | `com.sun.mail` | `jakarta.mail` |
| 1 | `io.github.pustike` | `org.apache.commons` |
| 1 | `io.github.shafthq` | `io.qameta.allure` |
| 1 | `io.sdks` | `com.univapay` |
| 1 | `org.glassfish.jaxb` | `com.sun.xml.bind` |

```
jakarta.activation  [republished by `com.sun.activation` (still active); belongs to `jakarta.activation`]
  R * com.sun.activation                   2018-11..2021-02 2.0.1                |...======...........|
  R   org.tinystruct                       2025-09..2026-12 1.1.21               |.................===|
  ?   org.apache.geronimo.specs            2026-12..2026-12 1.2.0                |...................=|
  A   jakarta.activation                   2018-11..2026-12 2.2.0-M3             |...=================|
  R   com.eed3si9n                         2025-04..2026-12 0.9.9                |................====|
  R   org.uma.jmetal                       2025-12..2026-12 8.0.1                |.................===|
    + 41 more: com.cognite.spark.datasource, com.github.xeroapi, com.newrelic.labs, com.typesafe.play, org.playframework, net.anotheria, org.kill-bill.billing, com.helger.schematron, org.takes, org.hpccsystems, ch.exense.step, io.github.dimabarbul, (+29 more)
com.sun.xml.bind  [republished by `org.glassfish.jaxb` (still active); belongs to `com.sun.xml.bind`]
  R * org.glassfish.jaxb                   2018-07..2019-01 2.3.2                |...==...............|
  R   gov.nasa.pds                         2021-10..2026-12 4.1.1                |.........===========|
  A   com.sun.xml.bind                     2018-07..2026-12 4.1.0-M1             |...=================|
  ?   org.takes                            2026-12..2026-12 1.26.1               |...................=|
  R   com.helger.schematron                2021-09..2026-12 11.2.0               |.........===========|
  ?   org.mock-server                      2026-11..2026-12 9.4.1                |...................=|
    + 34 more: int.esa.ccsds.mo, com.checkmarx, com.exasol, com.intuit.quickbooks-online, com.google.tsunami, io.github.azagniotov, com.liferay, org.opengis.cite, org.duracloud, edu.iris.dmc, br.com.swconsultoria, one.gfw, (+22 more)
org.apache.commons.csv  [republished by `io.github.pustike` (still active); belongs to `org.apache.commons`]
  ? * io.github.pustike                    2019-01..2019-07 1.7.0                |....==..............|
  ?   com.guicedee.services                2020-01..2026-12 2.8.0                |......==============|
  ?   org.sonarsource.scanner.engine       2026-05..2026-12 13.27.0.7386         |..................==|
  ?   org.apache.pinot                     2024-08..2026-12 1.6.1                |..............======|
  ?   com.orientechnologies                2026-03..2026-11 3.2.58               |..................==|
  ?   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
    + 10 more: be.ugent.idlab.knows, org.testingisdocumenting.znai, io.kestra.plugin, org.apache.commons, xyz.ottr.lutra, org.jetbrains.kotlinx, com.wizzdi, io.telicent.jena.graphql, io.telicent.jena, org.apache.jena
com.univapay.api  [republished by `io.sdks` (still active); belongs to `com.univapay`]
  ? * io.sdks                              2026-07..2026-09 1.0.3                |..................=.|
  ?   com.univapay                         2026-08..2026-12 1.2.6                |..................==|
org.apache.commons.mail  [republished by `com.github.ppodgorsek.email` (still active); belongs to `org.apache.commons`]
  ? * com.github.ppodgorsek.email          2023-06..2023-06 2.0.0                |............=.......|
  ?   com.walmartlabs.concord.plugins.basic 2026-11..2026-12 2.48.0               |...................=|
  ?   io.prophecy                          2024-08..2026-09 4.0.0-ml-9.6.0       |...............====.|
  ?   org.apache.commons                   2023-12..2023-12 1.6.0                |.............=......|
org.commonmark.ext.gfm.tables  [republished by `com.atlassian.commonmark` (still active); belongs to `org.commonmark`]
  R * com.atlassian.commonmark             2018-01..2021-01 0.17.0               |..=======...........|
  ?   org.apache.manifoldcf                2026-12..2026-12 2.32                 |...................=|
  A   org.commonmark                       2021-01..2026-11 0.33.0               |........============|
  R   se.alipsa.gi                         2025-04..2026-08 0.4.0                |................===.|
  R   io.github.dfengwei                   2025-09..2026-05 2.0.5                |.................==.|
  R   org.aya-prover                       2021-12..2022-12 0.21.1               |.........===........|
jakarta.mail  [republished by `com.sun.mail` (still active); belongs to `jakarta.mail`]
  R * com.sun.mail                         2018-11..2025-07 2.0.2                |...==============...|
  ?   org.lucee                            2026-12..2026-12 1.6.1                |...................=|
  ?   com.uchicom                          2026-11..2026-11 0.2.2                |...................=|
  ?   org.tinystruct                       2026-08..2026-09 1.7.32               |..................=.|
  R   io.github.noeltoy                    2024-10..2026-08 1.2                  |...............====.|
  ?   org.cibseven.community.mail          2026-08..2026-08 2.2.0                |..................=.|
    + 9 more: org.apache.manifoldcf, com.randomnoun.db, org.eclipse.angus, jakarta.mail, org.camunda.bpm.extension, name.bychkov, io.gravitee.apim.rest.api.standalone, com.krux, com.guicedee.services
io.qameta.allure.cucumber8jvm  [republished by `io.github.shafthq` (still active); belongs to `io.qameta.allure`]
  ? * io.github.shafthq                    2026-10..2026-11 10.4.20261102        |...................=|
  ?   io.qameta.allure                     2026-11..2026-12 3.2.0                |...................=|
```

## migration (84)

The publishing groupId handed off over time (a rename or a relocation), so both coordinates are kept.

- Rename: a more-recent successor is the same project as the owner (a shared groupId prefix, or two shared leading segments).
- Relocation: the owner stopped at or before a credible successor took over (or the owner went globally dormant), and that successor itself owns the module namespace.
- Allow both old and new so history stays resolvable and `latest` is current.

| count | current owner | new owner(s) |
|---:|---|---|
| 18 | `com.guicedee.modules.services` | `com.guicedee.modules.services, com.guicedee.services` |
| 11 | `org.hibernate` | `org.hibernate, org.hibernate.orm` |
| 5 | `io.github.octofleet` | `io.github.octofleet, io.github.wordyarc` |
| 4 | `dev.langchain4j.cdi.mcp` | `dev.langchain4j.cdi.mcp, dev.langchain4j.cdi` |
| 4 | `dev.mohterbaord` | `dev.mohterbaord, dev.mohterbaord.fp4j` |
| 4 | `io.github.mkpaz` | `io.github.mkpaz, io.github.aevorineon.atlantafxpuls, io.github.aevorineon.atlantafxplus` |
| 3 | `com.guicedee.modules.representations` | `com.guicedee.modules.representations, com.guicedee.representations` |
| 3 | `io.github.humbleui.skija` | `io.github.humbleui.skija, io.github.humbleui` |
| 3 | `software.visionary` | `software.visionary, software.visionary.spex` |
| 2 | `app.oreshkov.delva` | `app.oreshkov.delva, app.oreshkov.clikit` |
| 2 | `com.guicedee.microprofile` | `com.guicedee.microprofile, com.guicedee` |
| 2 | `com.rainccup` | `com.rainccup, com.rainccup.jwkt` |
| 2 | `io.github.weir2010` | `io.github.weir2010, io.github.openfeign.querydsl` |
| 1 | `com.aliyun.polardb2` | `com.aliyun.polardb2, com.aliyun` |
| 1 | `com.atlassian.commonmark` | `com.atlassian.commonmark, org.commonmark` |

```
org.statementkit  [renamed `io.github.heshiming` -> `io.github.grossrisk` (latest 0.7.11)]
  ? * io.github.heshiming                  2026-11..2026-12 0.7.6                |...................=|
  ?   io.github.grossrisk                  2026-12..2026-12 0.7.11               |...................=|
com.querydsl.sql.vector  [renamed `io.github.weir2010` -> `io.github.openfeign.querydsl` (latest 7.9)]
  ? * io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
  ?   io.github.openfeign.querydsl         2026-11..2026-12 7.9                  |...................=|
com.querydsl.vector  [renamed `io.github.weir2010` -> `io.github.openfeign.querydsl` (latest 7.9)]
  ? * io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
  ?   io.github.openfeign.querydsl         2026-11..2026-12 7.9                  |...................=|
io.github.oshai.kotlinlogging  [renamed `io.github.oshai` -> `io.github.davidarthurcole.daetekt` (latest 2.1.2-dae.2.5.20)]
  ? * io.github.oshai                      2023-02..2026-11 8.0.7                |............========|
  ?   io.github.davidarthurcole.daetekt    2026-12..2026-12 2.1.2-dae.2.5.20     |...................=|
atlantafx.base  [renamed `io.github.mkpaz` -> `io.github.aevorineon.atlantafxplus` (latest 3.0.1)]
  ? * io.github.mkpaz                      2022-09..2026-09 3.0.0                |...........=========|
  ?   io.github.aevorineon.atlantafxplus   2026-12..2026-12 3.0.1                |...................=|
  ?   io.github.aevorineon.atlantafxpuls   2026-12..2026-12 3.0.0                |...................=|
  ?   io.xpipe                             2026-07..2026-11 2.1.5                |..................==|
atlantafx.decorations  [renamed `io.github.mkpaz` -> `io.github.aevorineon.atlantafxplus` (latest 3.0.1)]
  ? * io.github.mkpaz                      2026-09..2026-09 3.0.0                |...................=|
  ?   io.github.aevorineon.atlantafxplus   2026-12..2026-12 3.0.1                |...................=|
  ?   io.github.aevorineon.atlantafxpuls   2026-12..2026-12 3.0.0                |...................=|
atlantafx.spins  [renamed `io.github.mkpaz` -> `io.github.aevorineon.atlantafxplus` (latest 3.0.1)]
  ? * io.github.mkpaz                      2026-09..2026-09 3.0.0                |...................=|
  ?   io.github.aevorineon.atlantafxplus   2026-12..2026-12 3.0.1                |...................=|
  ?   io.github.aevorineon.atlantafxpuls   2026-12..2026-12 3.0.0                |...................=|
atlantafx.validation  [renamed `io.github.mkpaz` -> `io.github.aevorineon.atlantafxplus` (latest 3.0.1)]
  ? * io.github.mkpaz                      2026-09..2026-09 3.0.0                |...................=|
  ?   io.github.aevorineon.atlantafxplus   2026-12..2026-12 3.0.1                |...................=|
  ?   io.github.aevorineon.atlantafxpuls   2026-12..2026-12 3.0.0                |...................=|
org.keycloak.api  [renamed `com.guicedee.modules.services` -> `com.guicedee.services` (latest 2.8.0)]
  ? * com.guicedee.modules.services        2026-09..2026-11 2.5.1                |...................=|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
io.vertx.mutiny  [renamed `com.guicedee.modules.services` -> `com.guicedee.services` (latest 2.8.0)]
  ? * com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
oauth2.oidc.sdk  [renamed `com.guicedee.modules.services` -> `com.guicedee.services` (latest 2.8.0)]
  ? * com.guicedee.modules.services        2026-09..2026-11 2.5.1                |..................==|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
org.testcontainers  [renamed `com.guicedee.modules.services` -> `com.guicedee.services` (latest 2.8.0)]
  ? * com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
com.ehcache  [renamed `com.guicedee.modules.services` -> `com.guicedee.services` (latest 2.8.0)]
  ? * com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
com.guicedee.modules.services.openapi  [renamed `com.guicedee.modules.services` -> `com.guicedee.services` (latest 2.8.0)]
  ? * com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
com.guicedee.modules.services.opentelemetry  [renamed `com.guicedee.modules.services` -> `com.guicedee.services` (latest 2.8.0)]
  ? * com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
io.vertx.rabbitmq  [renamed `com.guicedee.modules.services` -> `com.guicedee.services` (latest 2.8.0)]
  ? * com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
com.guicedee.modules.services.faulttolerance  [renamed `com.guicedee.modules.services` -> `com.guicedee.services` (latest 2.8.0)]
  ? * com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
com.guicedee.modules.services.health  [renamed `com.guicedee.modules.services` -> `com.guicedee.services` (latest 2.8.0)]
  ? * com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
io.cloudevents  [renamed `com.guicedee.modules.services` -> `com.guicedee.services` (latest 2.8.0)]
  ? * com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
io.smallrye.config.core  [renamed `com.guicedee.modules.services` -> `com.guicedee.services` (latest 2.8.0)]
  ? * com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
microprofile.jwt.auth.api  [renamed `com.guicedee.modules.services` -> `com.guicedee.services` (latest 2.8.0)]
  ? * com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
org.apache.cxf.rest  [renamed `com.guicedee.modules.services` -> `com.guicedee.services` (latest 2.8.0)]
  ? * com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
org.apache.cxf.rest.openapi  [renamed `com.guicedee.modules.services` -> `com.guicedee.services` (latest 2.8.0)]
  ? * com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
org.apache.cxf.rt.security  [renamed `com.guicedee.modules.services` -> `com.guicedee.services` (latest 2.8.0)]
  ? * com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
org.apache.cxf.rt.transports.http  [renamed `com.guicedee.modules.services` -> `com.guicedee.services` (latest 2.8.0)]
  ? * com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
org.hibernate.reactive  [renamed `com.guicedee.modules.services` -> `com.guicedee.services` (latest 2.8.0)]
  ? * com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
com.guicedee.excelrepresentation  [renamed `com.guicedee.modules.representations` -> `com.guicedee.representations` (latest 2.8.0)]
  ? * com.guicedee.modules.representations 2026-04..2026-11 2.5.1                |..................==|
  ?   com.guicedee.representations         2026-12..2026-12 2.8.0                |...................=|
com.guicedee.jsonrepresentation  [renamed `com.guicedee.modules.representations` -> `com.guicedee.representations` (latest 2.8.0)]
  ? * com.guicedee.modules.representations 2026-04..2026-11 2.5.1                |..................==|
  ?   com.guicedee.representations         2026-12..2026-12 2.8.0                |...................=|
com.guicedee.microprofile.config  [renamed `com.guicedee.microprofile` -> `com.guicedee` (latest 2.8.0)]
  ? * com.guicedee.microprofile            2026-04..2026-11 2.5.1                |..................==|
  ?   com.guicedee                         2026-12..2026-12 2.8.0                |...................=|
com.guicedee.microprofile.jwt  [renamed `com.guicedee.microprofile` -> `com.guicedee` (latest 2.8.0)]
  ? * com.guicedee.microprofile            2026-04..2026-11 2.5.1                |..................==|
  ?   com.guicedee                         2026-12..2026-12 2.8.0                |...................=|
com.guicedee.xmlrepresentation  [renamed `com.guicedee.modules.representations` -> `com.guicedee.representations` (latest 2.8.0)]
  ? * com.guicedee.modules.representations 2026-04..2026-11 2.5.1                |..................==|
  ?   com.guicedee.representations         2026-12..2026-12 2.8.0                |...................=|
com.pambrose.jev4k  [renamed `com.pambrose` -> `com.pambrose.jev4k` (latest 0.5.1)]
  ? * com.pambrose                         2026-09..2026-09 0.1.0                |..................=.|
  ?   com.pambrose.jev4k                   2026-09..2026-12 0.5.1                |...................=|
io.ekbatan.graalvm  [renamed `io.github.zyraz-io` -> `io.github.ekbatan-io` (latest 1.3.0)]
  ? * io.github.zyraz-io                   2026-05..2026-08 1.0.0                |..................=.|
  ?   io.github.ekbatan-io                 2026-08..2026-12 1.3.0                |..................==|
dev.langchain4j.cdi.mcp.buildcompatible  [renamed `dev.langchain4j.cdi.mcp` -> `dev.langchain4j.cdi` (latest 1.6.0)]
  ? * dev.langchain4j.cdi.mcp              2026-10..2026-10 1.5.0                |...................=|
  ?   dev.langchain4j.cdi                  2026-10..2026-12 1.6.0                |...................=|
dev.langchain4j.cdi.mcp.invoker.cdi41  [renamed `dev.langchain4j.cdi.mcp` -> `dev.langchain4j.cdi` (latest 1.6.0)]
  ? * dev.langchain4j.cdi.mcp              2026-10..2026-10 1.5.0                |...................=|
  ?   dev.langchain4j.cdi                  2026-10..2026-12 1.6.0                |...................=|
dev.langchain4j.cdi.mcp.portable  [renamed `dev.langchain4j.cdi.mcp` -> `dev.langchain4j.cdi` (latest 1.6.0)]
  ? * dev.langchain4j.cdi.mcp              2026-10..2026-10 1.5.0                |...................=|
  ?   dev.langchain4j.cdi                  2026-10..2026-12 1.6.0                |...................=|
dev.langchain4j.cdi.mcp.server  [renamed `dev.langchain4j.cdi.mcp` -> `dev.langchain4j.cdi` (latest 1.6.0)]
  ? * dev.langchain4j.cdi.mcp              2026-10..2026-10 1.5.0                |...................=|
  ?   dev.langchain4j.cdi                  2026-10..2026-12 1.6.0                |...................=|
com.aliyun.polardb2.jdbc  [renamed `com.aliyun.polardb2` -> `com.aliyun` (latest 42.7.15.1)]
  ? * com.aliyun.polardb2                  2026-07..2026-07 42.5.7.0.15          |..................=.|
  ?   com.aliyun                           2026-07..2026-12 42.7.15.1            |..................==|
org.apache.fory.core  [renamed `org.apache.fory` -> `org.apache.pinot` (latest 1.6.1)]
  ? * org.apache.fory                      2025-06..2026-11 1.7.8                |................====|
  ?   org.apache.pinot                     2026-10..2026-12 1.6.1                |...................=|
org.apache.wicket.metrics  [renamed `org.apache.wicket.experimental.wicket9` -> `org.apache.wicket.experimental.wicket10` (latest 10.13.0)]
  A * org.apache.wicket.experimental.wicket9 2019-04..2026-10 0.37                 |....================|
  A   org.apache.wicket.experimental.wicket10 2024-05..2026-12 10.13.0              |..............======|
  ?   org.apache.wicket.experimental.wicket11 2026-11..2026-12 11.1.0               |...................=|
org.hibernate.orm.envers  [renamed `org.hibernate` -> `org.hibernate.orm` (latest 8.0.0.CR3)]
  A * org.hibernate                        2018-01..2026-06 5.3.39.Final         |..=================.|
  A   org.hibernate.orm                    2019-11..2026-12 8.0.0.CR3            |.....===============|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
org.hibernate.orm.spatial  [renamed `org.hibernate` -> `org.hibernate.orm` (latest 8.0.0.CR3)]
  A * org.hibernate                        2018-01..2026-06 5.3.39.Final         |..=================.|
  A   org.hibernate.orm                    2021-10..2026-12 8.0.0.CR3            |.........===========|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
org.hibernate.orm.testing  [renamed `org.hibernate` -> `org.hibernate.orm` (latest 8.0.0.CR3)]
  A * org.hibernate                        2018-01..2026-06 5.3.39.Final         |..=================.|
  A   org.hibernate.orm                    2018-12..2026-12 8.0.0.CR3            |....================|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
org.hibernate.orm.agroal  [renamed `org.hibernate` -> `org.hibernate.orm` (latest 8.0.0.CR3)]
  A * org.hibernate                        2018-02..2026-06 5.3.39.Final         |..=================.|
  A   org.hibernate.orm                    2018-12..2026-12 8.0.0.CR3            |....================|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
org.hibernate.orm.c3p0  [renamed `org.hibernate` -> `org.hibernate.orm` (latest 8.0.0.CR3)]
  A * org.hibernate                        2018-01..2026-06 5.3.39.Final         |..=================.|
  A   org.hibernate.orm                    2018-12..2026-12 8.0.0.CR3            |....================|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
  R   com.guicedee.modules.services        2026-04..2026-04 2.0.0-RC10           |..................=.|
  R   com.guicedee.services                2020-07..2022-02 1.2.2.1-jre17        |.......====.........|
org.hibernate.orm.graalvm  [renamed `org.hibernate` -> `org.hibernate.orm` (latest 8.0.0.CR3)]
  A * org.hibernate                        2020-02..2023-02 5.6.15.Final         |......=======.......|
  A   org.hibernate.orm                    2020-04..2026-12 8.0.0.CR3            |......==============|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
org.hibernate.orm.hikaricp  [renamed `org.hibernate` -> `org.hibernate.orm` (latest 8.0.0.CR3)]
  A * org.hibernate                        2018-01..2026-06 5.3.39.Final         |..=================.|
  A   org.hibernate.orm                    2018-12..2026-12 8.0.0.CR3            |....================|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
org.hibernate.orm.micrometer  [renamed `org.hibernate` -> `org.hibernate.orm` (latest 8.0.0.CR3)]
  A * org.hibernate                        2020-12..2023-02 5.6.15.Final         |.......======.......|
  A   org.hibernate.orm                    2021-03..2026-12 8.0.0.CR3            |........============|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
org.pageseeder.psml  [renamed `org.pageseeder` -> `org.pageseeder.psml` (latest 1.9.0)]
  ? * org.pageseeder                       2026-11..2026-12 1.8.7                |...................=|
  ?   org.pageseeder.psml                  2026-12..2026-12 1.9.0                |...................=|
artemis.jni  [renamed `org.apache.activemq` -> `org.apache.artemis` (latest 3.0.0)]
  ? * org.apache.activemq                  2018-03..2022-07 2.0.0                |..=========.........|
  ?   org.apache.artemis                   2026-12..2026-12 3.0.0                |...................=|
com.nvidia.cuvs  [renamed `com.nvidia.cuvs` -> `com.nvidia.cuvs.lucene` (latest 26.12.0)]
  ? * com.nvidia.cuvs                      2025-06..2026-12 26.12.0              |................====|
  ?   com.nvidia.cuvs.lucene               2026-12..2026-12 26.12.0              |...................=|
org.eclipse.osgi  [renamed `org.eclipse.tycho` -> `org.eclipse.platform` (latest 3.25.0)]
  ? * org.eclipse.tycho                    2018-05..2018-05 3.13.0.v20180226-1711 |...=................|
  ?   org.eclipse.platform                 2018-06..2026-12 3.25.0               |...=================|
  ?   org.bonitasoft.bpm                   2023-10..2026-11 10.0.5               |.............=======|
  ?   net.kieker-monitoring                2026-04..2026-11 2.0.4                |..................==|
  ?   io.joynr.tools.generator             2025-01..2026-09 1.26.7               |...............====.|
  ?   org.alfasoftware                     2021-05..2026-04 2.7.0                |........===========.|
    + 22 more: de.funfried.libraries, io.github.alien-tools, org.tango-controls, org.tango-controls.pogo, ch.reportingsoft.birt, com.liferay, net.revelc.code.formatter, org.kie.j2cl.tools.external, io.github.dogla, com.vertispan.j2cl.external, fr.inria.gforge.spirals, org.geneweaver, (+10 more)
io.akki.core  [renamed `io.github.octofleet` -> `io.github.wordyarc` (latest 0.4.4)]
  ? * io.github.octofleet                  2026-09..2026-09 0.1.0                |...................=|
  ?   io.github.wordyarc                   2026-09..2026-12 0.4.4                |...................=|
io.akki.test  [renamed `io.github.octofleet` -> `io.github.wordyarc` (latest 0.4.4)]
  ? * io.github.octofleet                  2026-09..2026-09 0.1.0                |...................=|
  ?   io.github.wordyarc                   2026-09..2026-12 0.4.4                |...................=|
io.akki.coroutines  [renamed `io.github.octofleet` -> `io.github.wordyarc` (latest 0.4.4)]
  ? * io.github.octofleet                  2026-09..2026-09 0.1.0                |...................=|
  ?   io.github.wordyarc                   2026-09..2026-12 0.4.4                |...................=|
io.akki.slf4j  [renamed `io.github.octofleet` -> `io.github.wordyarc` (latest 0.4.4)]
  ? * io.github.octofleet                  2026-09..2026-09 0.1.0                |...................=|
  ?   io.github.wordyarc                   2026-09..2026-12 0.4.4                |...................=|
io.akki.test.coroutines  [renamed `io.github.octofleet` -> `io.github.wordyarc` (latest 0.4.4)]
  ? * io.github.octofleet                  2026-09..2026-09 0.1.0                |...................=|
  ?   io.github.wordyarc                   2026-09..2026-12 0.4.4                |...................=|
io.github.humbleui.skija.macos.arm64  [renamed `io.github.humbleui.skija` -> `io.github.humbleui` (latest 0.145.0)]
  A * io.github.humbleui.skija             2021-11..2021-11 0.96.0               |.........=..........|
  A   io.github.humbleui                   2021-12..2026-12 0.145.0              |.........===========|
  ?   com.behemiron.engine                 2026-06..2026-06 0.143.17             |..................=.|
io.github.humbleui.skija.macos.x64  [renamed `io.github.humbleui.skija` -> `io.github.humbleui` (latest 0.145.0)]
  A * io.github.humbleui.skija             2021-11..2021-11 0.96.0               |.........=..........|
  A   io.github.humbleui                   2021-12..2026-12 0.145.0              |.........===========|
  ?   com.behemiron.engine                 2026-06..2026-06 0.143.17             |..................=.|
io.github.humbleui.skija.shared  [renamed `io.github.humbleui.skija` -> `io.github.humbleui` (latest 0.145.0)]
  A * io.github.humbleui.skija             2021-11..2021-11 0.96.0               |.........=..........|
  A   io.github.humbleui                   2021-12..2026-12 0.145.0              |.........===========|
  ?   com.behemiron.engine                 2026-06..2026-06 0.143.17             |..................=.|
org.eclipse.yasson  [renamed `org.eclipse` -> `org.eclipse.yasson` (latest 1.0.12)]
  A * org.eclipse                          2017-06..2024-07 3.0.4                |.==============.....|
  ?   org.eclipse.yasson                   2026-07..2026-12 1.0.12               |..................==|
  R   com.charlyghislain.keycloak          2022-08..2022-08 19.0.1               |...........=........|
org.commonmark  [relocated `com.atlassian.commonmark` -> `org.commonmark` (latest 0.33.0)]
  R * com.atlassian.commonmark             2018-01..2021-01 0.17.0               |..=======...........|
  A   org.commonmark                       2021-01..2026-11 0.33.0               |........============|
  ?   org.apache.tika                      2026-08..2026-09 4.1.0                |..................==|
  R   com.qainsights                       2026-05..2026-05 0.0.1                |..................=.|
  R   se.alipsa.gmd                        2025-09..2025-09 3.0.1                |.................=..|
  R   org.lucee                            2024-05..2024-05 0.22.0               |..............=.....|
    + 1 more: org.aya-prover
app.oreshkov.clikit  [renamed `app.oreshkov.delva` -> `app.oreshkov.clikit` (latest 0.5.0)]
  ? * app.oreshkov.delva                   2026-10..2026-10 0.1.0                |...................=|
  ?   app.oreshkov.clikit                  2026-10..2026-11 0.5.0                |...................=|
app.oreshkov.clikit.testing  [renamed `app.oreshkov.delva` -> `app.oreshkov.clikit` (latest 0.5.0)]
  ? * app.oreshkov.delva                   2026-10..2026-10 0.1.0                |...................=|
  ?   app.oreshkov.clikit                  2026-10..2026-11 0.5.0                |...................=|
software.visionary.versions  [renamed `software.visionary` -> `software.visionary.versioning` (latest 2026.10.13)]
  ? * software.visionary                   2026-08..2026-08 2026.08.20           |..................=.|
  ?   software.visionary.versioning        2026-11..2026-11 2026.10.13           |...................=|
software.visionary.spex.files  [renamed `software.visionary` -> `software.visionary.spex` (latest 2026.10.13)]
  ? * software.visionary                   2026-05..2026-05 2026.05.10           |..................=.|
  ?   software.visionary.spex              2026-11..2026-11 2026.10.13           |...................=|
software.visionary.spex.junit  [renamed `software.visionary` -> `software.visionary.spex` (latest 2026.10.13)]
  ? * software.visionary                   2026-05..2026-05 2026.05.10           |..................=.|
  ?   software.visionary.spex              2026-11..2026-11 2026.10.13           |...................=|
dev.kaiquebt.anycall  [renamed `dev.kaiquebt` -> `dev.kaiquebt.anycall` (latest 0.11.0)]
  ? * dev.kaiquebt                         2026-06..2026-06 0.1.1                |..................=.|
  ?   dev.kaiquebt.anycall                 2026-08..2026-11 0.11.0               |..................==|
software.visionary.spex  [renamed `software.visionary` -> `software.visionary.spex` (latest 2026.10.13)]
  ? * software.visionary                   2026-05..2026-05 2026.05.10           |..................=.|
  ?   software.visionary.spex              2026-11..2026-11 2026.10.13           |...................=|
cad.builder.cad.dsl.main  [renamed `org.taack.cad` -> `org.taack` (latest 0.7)]
  ? * org.taack.cad                        2026-04..2026-04 0.1                  |..................=.|
  ?   org.taack                            2026-10..2026-11 0.7                  |...................=|
org.eclipse.paho.mqttv5.client  [renamed `org.geckoprojects.messaging` -> `org.geckoprojects.paho` (latest 1.3.0)]
  A * org.geckoprojects.messaging          2024-08..2024-12 1.2.7                |...............=....|
  ?   org.geckoprojects.paho               2026-11..2026-11 1.3.0                |...................=|
  A   org.geckoprojects.libraries          2024-12..2024-12 1.2.6.202412111240   |...............=....|
org.apache.commons.dbcp2  [renamed `org.apache.commons` -> `org.apache.tomee` (latest 10.3.0)]
  ? * org.apache.commons                   2023-08..2025-12 2.14.0               |.............=====..|
  ?   org.apache.tomee                     2023-12..2026-11 10.3.0               |.............=======|
  ?   org.apache.meecrowave                2025-10..2025-10 2.0.0                |.................=..|
  ?   net.ontopia                          2025-04..2025-07 5.5.2                |................=...|
  ?   org.apache.openjpa                   2024-09..2025-05 4.1.1                |...............==...|
  ?   org.ikasan                           2024-07..2024-07 1.0.0                |..............=.....|
com.rainccup.jwkt  [renamed `com.rainccup` -> `com.rainccup.jwkt` (latest 0.1.0)]
  ? * com.rainccup                         2026-11..2026-11 0.1.0                |...................=|
  ?   com.rainccup.jwkt                    2026-11..2026-11 0.1.0                |...................=|
com.rainccup.jwkt.spring  [renamed `com.rainccup` -> `com.rainccup.jwkt` (latest 0.1.0)]
  ? * com.rainccup                         2026-11..2026-11 0.1.0                |...................=|
  ?   com.rainccup.jwkt                    2026-11..2026-11 0.1.0                |...................=|
org.hibernate.orm.jpamodelgen  [renamed `org.hibernate` -> `org.hibernate.orm` (latest 6.6.59.Final)]
  A * org.hibernate                        2018-01..2026-06 5.3.39.Final         |..=================.|
  A   org.hibernate.orm                    2018-12..2026-10 6.6.59.Final         |....================|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
  R   com.guicedee.services                2019-11..2022-02 1.2.2.1-jre17        |.....======.........|
org.hibernate.orm.proxool  [renamed `org.hibernate` -> `org.hibernate.orm` (latest 6.6.59.Final)]
  A * org.hibernate                        2018-01..2026-06 5.3.39.Final         |..=================.|
  A   org.hibernate.orm                    2018-12..2026-10 6.6.59.Final         |....================|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
org.hibernate.orm.vibur  [renamed `org.hibernate` -> `org.hibernate.orm` (latest 6.6.59.Final)]
  A * org.hibernate                        2018-01..2026-06 5.3.39.Final         |..=================.|
  A   org.hibernate.orm                    2018-12..2026-10 6.6.59.Final         |....================|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
dev.mohterbaord.fp4j.apf  [renamed `dev.mohterbaord` -> `dev.mohterbaord.fp4j` (latest 0.6.0)]
  ? * dev.mohterbaord                      2026-05..2026-05 0.5.0                |..................=.|
  ?   dev.mohterbaord.fp4j                 2026-08..2026-08 0.6.0                |..................=.|
dev.mohterbaord.fp4j.core  [renamed `dev.mohterbaord` -> `dev.mohterbaord.fp4j` (latest 0.6.0)]
  ? * dev.mohterbaord                      2026-05..2026-05 0.5.0                |..................=.|
  ?   dev.mohterbaord.fp4j                 2026-08..2026-08 0.6.0                |..................=.|
dev.mohterbaord.fp4j.scope  [renamed `dev.mohterbaord` -> `dev.mohterbaord.fp4j` (latest 0.6.0)]
  ? * dev.mohterbaord                      2026-05..2026-05 0.5.0                |..................=.|
  ?   dev.mohterbaord.fp4j                 2026-08..2026-08 0.6.0                |..................=.|
dev.mohterbaord.fp4j.util  [renamed `dev.mohterbaord` -> `dev.mohterbaord.fp4j` (latest 0.6.0)]
  ? * dev.mohterbaord                      2026-05..2026-05 0.5.0                |..................=.|
  ?   dev.mohterbaord.fp4j                 2026-08..2026-08 0.6.0                |..................=.|
mutable.alignment  [renamed `io.github.beast2-dev` -> `io.github.compevol` (latest 0.1.1)]
  ? * io.github.beast2-dev                 2026-08..2026-08 0.1.0                |..................=.|
  ?   io.github.compevol                   2026-08..2026-08 0.1.1                |..................=.|
bento.fx  [renamed `software.coley` -> `software.coley.bento-fx` (latest 0.16.0)]
  ? * software.coley                       2025-04..2026-01 0.15.1               |................==..|
  ?   software.coley.bento-fx              2026-07..2026-07 0.16.0               |..................=.|
com.peruncs.odbjca.api  [renamed `com.peruncs.odbjca` -> `com.peruncs` (latest 0.0.2)]
  ? * com.peruncs.odbjca                   2018-11..2018-11 0.0.1                |...=................|
  ?   com.peruncs                          2018-11..2018-11 0.0.2                |...=................|
```

## fork (305)

A cross-org coordinate publishes the same name while the original owner is still active.

- A more-recent cross-org coordinate (a successor) publishes the same name while the original is still active.
- The earliest publisher is itself a credible owner: it owns the module namespace, or is the closest groupId to it.
- Keep the original owner; reject the fork.

_Showing the 200 most recently active of 305. For the full list, emit the SetOwners file: `-Djenesis.crawler.drift.emit=fork`._

```
com.carrotsearch.hppc  [fork: keep `com.carrotsearch`, `org.ngengine` still publishes the name]
  A * com.carrotsearch                     2020-12..2026-11 0.13.0               |.......=============|
  ?   org.ngengine                         2026-12..2026-12 0.18.2               |...................=|
  R   org.teavm                            2024-12..2026-12 0.17.1               |...............=====|
  ?   io.github.jarrunner.teavm            2026-10..2026-12 0.17.0-jr.1          |...................=|
org.mozilla.rhino  [fork: keep `org.mozilla`, `org.ngengine` still publishes the name]
  A * org.mozilla                          2021-11..2026-12 1.9.3                |.........===========|
  ?   org.ngengine                         2026-12..2026-12 0.18.2               |...................=|
  ?   org.teavm                            2026-10..2026-12 0.17.1               |...................=|
  ?   io.github.jarrunner.teavm            2026-10..2026-12 0.17.0-jr.1          |...................=|
  R   org.mock-server                      2026-05..2026-10 9.2.0                |..................==|
  R   org.bidib.com.github.markusbernhardt 2026-02..2026-02 2.0.0                |.................=..|
    + 1 more: org.meeuw
org.teavm.jso  [fork: keep `org.teavm`, `org.ngengine` still publishes the name]
  A * org.teavm                            2022-04..2026-12 0.17.1               |..........==========|
  ?   org.ngengine                         2026-12..2026-12 0.18.2               |...................=|
  ?   io.github.jarrunner.teavm            2026-10..2026-12 0.17.0-jr.1          |...................=|
  R   com.fermyon                          2022-09..2023-02 0.2.8                |...........==.......|
org.teavm.jso.apis  [fork: keep `org.teavm`, `org.ngengine` still publishes the name]
  A * org.teavm                            2022-04..2026-12 0.17.1               |..........==========|
  ?   org.ngengine                         2026-12..2026-12 0.18.2               |...................=|
  ?   io.github.jarrunner.teavm            2026-10..2026-12 0.17.0-jr.1          |...................=|
  R   com.fermyon                          2022-09..2023-02 0.2.8                |...........==.......|
com.fasterxml.jackson.annotation  [fork: keep `com.fasterxml.jackson.core`, `org.modeljars` still publishes the name]
  A * com.fasterxml.jackson.core           2017-09..2026-12 2.18.13              |.===================|
  ?   org.modeljars                        2026-08..2026-12 0.1.85               |..................==|
  ?   io.github.damienmiheev               2026-11..2026-12 0.2.1                |...................=|
  R   com.sbbsystems.flink                 2026-01..2026-12 3.6.0                |.................===|
  R   com.taosdata.jdbc                    2024-10..2026-12 3.8.5                |...............=====|
  ?   com.yourock-bg                       2026-12..2026-12 1.1.0                |...................=|
    + 479 more: io.orangebeard, com.vwo.sdk, com.wingify.sdk, top.bella, com.yahoo.vespa, com.here.account, com.dolphindb, com.kinetica, com.brightedge, org.taxilang, com.chartiq.finsemble, za.co.absa.spline, (+467 more)
com.fasterxml.jackson.databind  [fork: keep `com.fasterxml.jackson.core`, `com.sngular` still publishes the name]
  A * com.fasterxml.jackson.core           2017-09..2026-12 2.23.1               |.===================|
  R   com.sngular                          2024-01..2026-12 5.8.0                |.............=======|
  R   com.icegreen                         2023-11..2026-12 2.1.19               |.............=======|
  ?   com.debugbundle                      2026-07..2026-12 3.4.0                |..................==|
  ?   org.jboot                            2026-12..2026-12 4.1.0                |...................=|
  ?   org.finos.legend.engine              2026-10..2026-12 5.7.0                |...................=|
    + 492 more: io.github.jarredhj0214, org.apache.activemq.tooling, com.amazonaws, org.tauasa, io.modelcontextprotocol.sdk, org.openidentityplatform.opendj, io.github.kathukyabrian, org.thepalaceproject.webpub, org.apache.calcite.avatica, io.github.memran, io.youtrackdb, org.wildfly.galleon-plugins, (+480 more)
com.fasterxml.jackson.dataformat.yaml  [fork: keep `com.fasterxml.jackson.dataformat`, `io.github.hasanyelaldi` still publishes the name]
  A * com.fasterxml.jackson.dataformat     2017-10..2026-12 2.23.1               |.===================|
  ?   io.github.hasanyelaldi               2026-11..2026-12 0.5.0                |...................=|
  ?   com.dahuatech.harriet.icc            2026-12..2026-12 1.0.1.5              |...................=|
  ?   org.incenp                           2026-10..2026-12 1.1.1                |...................=|
  R   dev.skyramp                          2025-02..2026-12 1.3.57               |...............=====|
  ?   org.neo4j.connectors                 2026-12..2026-12 6.3.0-s_2.13         |...................=|
    + 72 more: io.openlineage, io.fabric8, net.corda, org.fcrepo.camel, io.simpleishard, org.apache.flink, ai.chalk, org.geneontology.obographs, org.wildfly.prospero, io.fabrikt, org.apache.plc4x.extras, org.apiaddicts.apitools.dosonarapi, (+60 more)
org.slf4j  [fork: keep `org.slf4j`, `com.github.oshi` still publishes the name]
  A * org.slf4j                            2017-04..2026-09 2.0.20               |===================.|
  ?   com.github.oshi                      2026-11..2026-12 7.9.1                |...................=|
  ?   dev.jdogo                            2026-12..2026-12 3.1.1                |...................=|
  ?   io.github.vaquarkhan                 2026-12..2026-12 3.0.4                |...................=|
  R   net.webtide.tools                    2025-06..2026-12 1.3                  |................====|
  ?   com.liquibase                        2026-09..2026-12 6.0.4                |...................=|
    + 348 more: net.openhft, org.apache.activemq, org.jdbi, enterprises.iwakura, com.databricks, com.sportradar.livedata.sdk, com.launchdarkly, com.ionutbanu, org.apache.artemis, org.opensearch, org.wildfly.core, org.apache.flink, (+336 more)
org.graalvm.js  [fork: keep `org.graalvm.js`, `org.hl7.fhir.publisher` still publishes the name]
  A * org.graalvm.js                       2018-10..2026-11 25.6.5.1             |...=================|
  R   org.hl7.fhir.publisher               2025-02..2026-12 3.0.12               |...............=====|
  R   io.vertx                             2026-05..2026-12 5.2.5                |..................==|
  R   de.caluga                            2026-01..2026-12 6.3.18               |.................===|
  ?   io.youtrackdb                        2026-10..2026-12 0.5.0-beta-2026-12-05 |...................=|
  R   ca.ibodrov.concord                   2023-10..2026-10 2.0.6                |.............=======|
    + 15 more: lat.sofis.biobpm, com.walmartlabs.concord.runtime.v2, com.walmartlabs.concord, com.walmartlabs.concord.k8s, com.walmartlabs.concord.runtime.v1, org.cibseven.bpm, dev.ybrig.ck8s.cli, org.noear, io.hyperfoil.tools, com.soartech, io.github.neofreko, org.graphwalker, (+3 more)
com.fasterxml.jackson.jaxrs.json  [fork: keep `com.fasterxml.jackson.jaxrs`, `org.onebusaway` still publishes the name]
  A * com.fasterxml.jackson.jaxrs          2017-10..2026-12 2.23.1               |.===================|
  R   org.onebusaway                       2024-11..2026-12 2.7.4                |...............=====|
  R   com.alibaba.ververica                2022-10..2026-12 1.20-vvr-11.10.0-1-jdk11 |...........=========|
  R   org.apache.pulsar                    2024-09..2026-12 4.0.15               |...............=====|
  R   org.lance                            2025-12..2026-12 0.9.0                |.................===|
  R   org.apache.hbase.thirdparty          2022-03..2026-11 4.1.15               |..........==========|
    + 55 more: com.ascentstream.pulsar, org.apache.seatunnel, org.apache.pinot, org.apache.flink, org.apache.hudi, ru.moysklad.api, org.devlive.connector, io.simpleishard, ai.askamerica, org.apache.phoenix, dev.henneberger, io.github.giis-uniovi, (+43 more)
org.apache.commons.compress  [fork: keep `org.apache.commons`, `org.onebusaway` still publishes the name]
  A * org.apache.commons                   2017-10..2025-07 1.28.0               |.================...|
  R   org.onebusaway                       2026-01..2026-12 2.7.4                |.................===|
  R   com.alibaba.ververica                2025-08..2026-12 1.20-vvr-11.10.0-1-jdk11 |................====|
  R   org.apache.beam                      2024-06..2026-12 2.79.0               |..............======|
  R   org.apache.grails                    2026-04..2026-12 7.0.18               |..................==|
  R   com.mobidevelop.robovm               2024-02..2026-12 3.0.2                |..............======|
    + 40 more: org.apache.flink, org.apache.druid.extensions, org.apache.parquet, org.apache.pinot, io.spicelabs, com.alibaba.hologres, com.io7m.montarre, io.github.trethore, com.google.cloud.flink, com.github.broadinstitute, org.eclipse.tahu, com.codenameone, (+28 more)
io.netty.internal.tcnative  [fork: keep `io.netty`, `io.finmsg.dmn` still publishes the name]
  A * io.netty                             2021-10..2026-12 2.0.87.Final         |.........===========|
  ?   io.finmsg.dmn                        2026-12..2026-12 1.7.0                |...................=|
  R   com.statsig                          2025-03..2026-12 3.2.2                |................====|
  ?   com.salesforce.multicloudj           2026-11..2026-12 0.5.1                |...................=|
  R   org.finos.legend.engine              2026-01..2026-12 5.7.0                |.................===|
  ?   com.liquibase.ext                    2026-06..2026-12 6.0.4                |..................==|
    + 97 more: app.cash.backfila, com.google.api, com.google.cloud, org.apache.beam, com.graftcode, com.spotify.confidence, org.apache.flink, io.weaviate, com.google.api-ads, io.milvus, com.arcadedb, io.temporal, (+85 more)
ch.qos.logback.classic  [fork: keep `ch.qos.logback`, `com.deltaproto` still publishes the name]
  A * ch.qos.logback                       2018-01..2026-12 1.6.10               |..==================|
  R   com.deltaproto                       2026-03..2026-12 1.8.16               |..................==|
  R   com.daml                             2022-10..2026-12 2.10.7-adhoc.20261217.13214.0.vf644a31e |...........=========|
  ?   org.jboss.pnc.maven-manipulator      2026-07..2026-12 5.11                 |..................==|
  R   de.gematik.test                      2025-04..2026-11 5.0.0                |................====|
  ?   org.eclipse.hawkbit                  2026-11..2026-11 1.2.1                |...................=|
    + 98 more: org.apache.iotdb, tools.vitruv, org.apache.zookeeper, org.openldes.ldio, org.jboss.pnc.npm-manipulator, org.chenile, org.springframework.cloud, io.smallrye.reactive, io.camunda, org.alfasoftware, ch.exense.step, org.commonjava.atlas, (+86 more)
net.bytebuddy  [fork: keep `net.bytebuddy`, `org.lucee` still publishes the name]
  A * net.bytebuddy                        2017-05..2026-11 1.18.17              |.===================|
  R   org.lucee                            2026-04..2026-12 5.6.15.24            |..................==|
  R   net.aivory                           2026-02..2026-12 1.1.0                |.................===|
  ?   com.atlassian.bamboo                 2026-12..2026-12 13.0.3               |...................=|
  ?   io.github.maksoud13                  2026-11..2026-12 1.2.2                |...................=|
  R   de.gematik.test                      2024-08..2026-11 5.0.0                |...............=====|
    + 131 more: com.graphql-java, io.github.chaoking320, cn.itcraft, io.github.martinhickson, io.github.lucientong, pub.ihub.integration, com.mysticalrzc, io.github.praveenkpandu, com.logitags, com.jcabi, dev.jorel, io.github.rocketbunny727, (+119 more)
org.apache.commons.numbers.complex  [fork: keep `org.apache.commons`, `io.github.parrot-forest` still publishes the name]
  ? * org.apache.commons                   2020-04..2026-04 1.3                  |......=============.|
  ?   io.github.parrot-forest              2026-12..2026-12 0.3.1                |...................=|
io.netty.codec.http2  [fork: keep `io.netty`, `org.openjproxy` still publishes the name]
  A * io.netty                             2017-12..2026-12 4.1.142.Final        |..==================|
  ?   org.openjproxy                       2026-08..2026-12 1.2.0-M4             |..................==|
  R   com.applitools                       2026-05..2026-12 5.96.3               |..................==|
  ?   io.camunda.connector                 2026-06..2026-12 8.6.42               |..................==|
  ?   com.google.cloud.spark               2026-12..2026-12 0.27.2               |...................=|
  ?   com.datastrato                       2026-09..2026-12 experimental-1.13.1  |...................=|
    + 16 more: org.opendaylight.gnmi, io.etcd, com.spiraldb, org.apache.spark, org.apache.iceberg, org.apache.gravitino, org.eclipse.ditto, io.github.jdbc-armour, io.github.cstopyak, it.neckar.open, net.xdob.ratly, io.micronaut.testresources, (+4 more)
org.apache.commons.lang3  [fork: keep `org.apache.commons`, `com.deployagram` still publishes the name]
  A * org.apache.commons                   2017-06..2026-11 3.22.0               |.===================|
  ?   com.deployagram                      2026-12..2026-12 0.1.1                |...................=|
  ?   io.crysknife                         2026-12..2026-12 0.14                 |...................=|
  R   org.frankframework                   2023-12..2026-12 10.4.0               |.............=======|
  ?   com.condation.cms                    2026-12..2026-12 9.0.1                |...................=|
  ?   io.github.xdstorage                  2026-12..2026-12 2.3.0                |...................=|
    + 120 more: com.liquibase.ext, com.sqream, io.github.davidwhitlock.joy, com.equinor.neqsim, io.vertx, com.aliyun.openservices, de.sero-systems, org.apache.pulsar, io.openlineage, com.ubs-hainer, edu.kit.kastel.sdq, de.grobmeier.json, (+108 more)
org.jspecify  [fork: keep `org.jspecify`, `eu.rekawek.coffeegb` still publishes the name]
  A * org.jspecify                         2021-07..2026-07 1.0.1                |.........==========.|
  ?   eu.rekawek.coffeegb                  2026-11..2026-12 2.1.11               |...................=|
  R   io.crysknife.ui                      2025-10..2026-12 0.14                 |.................===|
  ?   io.github.openfeign.fluentq          2026-11..2026-12 8.0-alpha3           |...................=|
  R   io.github.openfeign.querydsl         2026-05..2026-12 8.0-alpha3           |..................==|
  ?   io.pebbletemplates                   2026-12..2026-12 4.2.2                |...................=|
    + 78 more: org.treblereel.gwt.xml.mapper, org.treblereel.gwt.jakarta.rest, net.flectone, org.springframework.cloud, com.google.cloud, io.github.kg-construct, io.sapl, com.helger.schematron, tech.ytsaurus.flyt.connectors.ytsaurus, io.crysknife, org.treblereel.gwt.json.mapper, org.jboss.elemento, (+66 more)
org.yaml.snakeyaml  [fork: keep `org.yaml`, `com.huaweicloud.sdk` still publishes the name]
  A * org.yaml                             2019-02..2026-08 2.7                  |....===============.|
  R   com.huaweicloud.sdk                  2024-01..2026-12 3.1.228              |.............=======|
  R   com.nvidia                           2023-04..2026-12 26.12.0              |............========|
  R   io.github.spah1879                   2024-10..2026-12 1.4.2                |...............=====|
  R   com.sparkutils                       2024-12..2026-12 0.3.0-lazyCSE_inc_0_2_2_RC3 |...............=====|
  R   io.vertigo                           2024-07..2026-12 4.6.0                |..............======|
    + 88 more: com.arcmutate, io.vertx, com.google.errorprone, io.github.psm8, org.conductoross, io.yupiik, io.github.krisner94, com.deftdevs, org.apache.flink, io.swagger, com.aerospike, com.vunetsystems.tools.android, (+76 more)
info.picocli  [fork: keep `info.picocli`, `org.primefaces` still publishes the name]
  A * info.picocli                         2017-10..2025-04 4.7.7                |.================...|
  R   org.primefaces                       2021-09..2026-12 17.0.0-M3            |.........===========|
  ?   io.github.amosquety                  2026-12..2026-12 1.1.0                |...................=|
  R   org.keycloak                         2024-06..2026-12 26.8.4               |..............======|
  ?   io.github.kubyk01                    2026-12..2026-12 0.0.4                |...................=|
  ?   com.helger.xmlperm                   2026-12..2026-12 0.0.1                |...................=|
    + 178 more: com.helger.schematron, com.helger, com.helger.schotspot, com.cedzlabs.java.ctx, run.endive, io.carml.jar, com.julien-dubois.bootui, ru.curs, org.eclipse.csi, org.apache.tika, com.log10x, com.github.toolarium, (+166 more)
com.headius.invokebinder  [fork: keep `com.headius`, `org.sahli.asciidoc.confluence.publisher` still publishes the name]
  A * com.headius                          2017-10..2026-07 1.16                 |.==================.|
  R   org.sahli.asciidoc.confluence.publisher 2026-03..2026-12 0.37.0               |.................===|
  R   org.springframework.cloud            2024-11..2026-06 4.3.4                |...............====.|
  R   com.lealceldeiro                     2025-02..2026-03 2.3.1                |...............===..|
  R   ch.ifocusit.livingdoc                2025-05..2025-05 2.16                 |................=...|
  R   de.jcup.asp                          2021-09..2022-04 1.4.1                |.........==.........|
    + 2 more: org.asciidoctor, org.jruby
org.json  [fork: keep `org.json`, `org.primefaces` still publishes the name]
  A * org.json                             2018-08..2026-12 20261213             |...=================|
  R   org.primefaces                       2024-03..2026-12 14.0.20              |..............======|
  R   com.guicedee.services                2019-11..2026-12 2.8.0                |.....===============|
  R   io.firebolt                          2024-02..2026-12 3.11.0               |..............======|
  ?   ai.starlake.jdbc                     2026-11..2026-12 0.11                 |...................=|
  R   io.github.projectunified             2025-08..2026-12 4.2.1                |................====|
    + 36 more: cc.synkdev, io.github.dasilvafg, org.test-charm, org.wso2.orbit.com.hazelcast, com.guicedee.modules.services, io.swagger.codegen.v3, org.openidentityplatform.openam, io.github.belmomusta, com.theoryinpractise, com.github.karsaig, org.labkey.api, io.github.bareboneslib, (+24 more)
com.fasterxml.jackson.datatype.jsr310  [fork: keep `com.fasterxml.jackson.datatype`, `org.openapitools` still publishes the name]
  A * com.fasterxml.jackson.datatype       2017-10..2026-12 2.23.1               |.===================|
  R   org.openapitools                     2022-09..2026-12 7.29.0               |...........=========|
  R   org.openapitools.openapidiff         2022-06..2026-12 2.1.8                |..........==========|
  ?   io.github.mattiasgreen               2026-11..2026-11 1.15.0               |...................=|
  R   org.opencds.cqf.cql.ls               2026-03..2026-11 5.1.0                |..................==|
  R   org.apache.xtable                    2025-05..2026-11 0.5.0-incubating     |................====|
    + 87 more: io.teknek.reckoning, com.linkedin.iceberg, org.camunda.connector, io.camunda.filestorage, io.openlineage, org.apache.hudi, org.apache.knox, io.github.yuku123, org.apache.gravitino, org.octopusden.octopus.reporting-service, io.teknek.deliverance, org.apache.doris, (+75 more)
org.jsoup  [fork: keep `org.jsoup`, `io.crysknife.ui` still publishes the name]
  A * org.jsoup                            2018-04..2026-11 1.24.1               |..==================|
  ?   io.crysknife.ui                      2026-08..2026-12 0.14                 |..................==|
  R   org.scala-sbt                        2024-12..2026-12 2.1.4                |...............=====|
  R   net.serenity-bdd                     2025-11..2026-12 5.4.3                |.................===|
  R   software.amazon.jdbc                 2025-09..2026-12 4.8.0                |.................===|
  ?   org.jetbrains.dokka                  2026-09..2026-12 2.3.1                |..................==|
    + 51 more: dev.jbang, io.get-coursier, com.sonatype.clm, com.testzombie, io.github.shafthq, ai.askamerica, io.github.algomaster99, org.apache.tika, io.yupiik.maven, com.github.tsantalis, io.github.cmu-phil, org.graylog2, (+39 more)
com.fasterxml.jackson.core  [fork: keep `com.fasterxml.jackson.core`, `org.metabit.platform.support.config` still publishes the name]
  A * com.fasterxml.jackson.core           2017-09..2026-12 2.23.1               |.===================|
  R   org.metabit.platform.support.config  2026-02..2026-12 0.9.1                |.................===|
  ?   org.objectspace.gocfl                2026-12..2026-12 0.0.7                |...................=|
  ?   com.liquibase.ext                    2026-09..2026-12 6.0.4                |...................=|
  R   org.incenp                           2024-12..2026-12 1.13.4               |...............=====|
  R   org.operaton.spin                    2024-10..2026-12 2.3.0-M1             |...............=====|
    + 418 more: net.quasardb, software.amazon.msk, com.plivo, com.algolia, org.apache.flink, org.wildfly.security, dev.fasti.platform.spin, io.orqueio.spin, org.evomaster, com.google.cloud.bigdataoss, com.treasuredata, org.wso2.am.microgw, (+406 more)
com.nimbusds.jose.jwt  [fork: keep `com.nimbusds`, `com.webfrolic.sdk` still publishes the name]
  A * com.nimbusds                         2020-08..2026-12 10.11.1              |.......=============|
  ?   com.webfrolic.sdk                    2026-12..2026-12 1.2.7                |...................=|
  R   com.vaadin                           2025-07..2026-12 2.13.12              |................====|
  ?   io.trino.gateway                     2026-12..2026-12 23                   |...................=|
  ?   ai.starlake.qod                      2026-11..2026-11 19.0.0               |...................=|
  ?   org.ligoj.plugin                     2026-07..2026-07 2.0.0                |..................=.|
    + 9 more: fish.payara.security.connectors, org.bonitasoft.connectors, org.apache.hadoop, com.waveinformatica.skysso, io.github.swiyu-admin-ch, io.okdp, org.project-kessel, com.liferay, com.thetransactioncompany
com.querydsl.core  [fork: keep `com.querydsl`, `io.github.openfeign.querydsl` still publishes the name]
  A * com.querydsl                         2021-06..2024-01 5.1.0                |........======......|
  R   io.github.openfeign.querydsl         2023-10..2026-12 8.0-alpha3           |.............=======|
  ?   io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
com.querydsl.jpa  [fork: keep `com.querydsl`, `io.github.openfeign.querydsl` still publishes the name]
  A * com.querydsl                         2021-06..2024-01 5.1.0                |........======......|
  R   io.github.openfeign.querydsl         2023-10..2026-12 8.0-alpha3           |.............=======|
  ?   io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
com.querydsl.mongodb  [fork: keep `com.querydsl`, `io.github.openfeign.querydsl` still publishes the name]
  A * com.querydsl                         2021-06..2024-01 5.1.0                |........======......|
  R   io.github.openfeign.querydsl         2023-10..2026-12 8.0-alpha3           |.............=======|
  ?   io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
com.querydsl.spatial  [fork: keep `com.querydsl`, `io.github.openfeign.querydsl` still publishes the name]
  A * com.querydsl                         2021-06..2024-01 5.1.0                |........======......|
  R   io.github.openfeign.querydsl         2023-10..2026-12 8.0-alpha3           |.............=======|
  ?   io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
com.querydsl.sql  [fork: keep `com.querydsl`, `io.github.openfeign.querydsl` still publishes the name]
  A * com.querydsl                         2021-06..2024-01 5.1.0                |........======......|
  R   io.github.openfeign.querydsl         2023-10..2026-12 8.0-alpha3           |.............=======|
  ?   io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
com.querydsl.sql.codegen  [fork: keep `com.querydsl`, `io.github.openfeign.querydsl` still publishes the name]
  A * com.querydsl                         2021-06..2024-01 5.1.0                |........======......|
  R   io.github.openfeign.querydsl         2023-10..2026-12 8.0-alpha3           |.............=======|
  ?   io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
com.querydsl.sql.spatial  [fork: keep `com.querydsl`, `io.github.openfeign.querydsl` still publishes the name]
  A * com.querydsl                         2021-06..2024-01 5.1.0                |........======......|
  R   io.github.openfeign.querydsl         2023-10..2026-12 8.0-alpha3           |.............=======|
  ?   io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
com.querydsl.apt  [fork: keep `com.querydsl`, `io.github.openfeign.querydsl` still publishes the name]
  A * com.querydsl                         2021-06..2024-01 5.1.0                |........======......|
  R   io.github.openfeign.querydsl         2023-10..2026-12 8.0-alpha3           |.............=======|
  ?   io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
  R   io.github.mingeun0507                2023-12..2023-12 5.0.1                |.............=......|
com.querydsl.codegen  [fork: keep `com.querydsl`, `io.github.openfeign.querydsl` still publishes the name]
  A * com.querydsl                         2021-06..2024-01 5.1.0                |........======......|
  R   io.github.openfeign.querydsl         2023-10..2026-12 8.0-alpha3           |.............=======|
  ?   io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
com.querydsl.codegen.utils  [fork: keep `com.querydsl`, `io.github.openfeign.querydsl` still publishes the name]
  A * com.querydsl                         2021-06..2024-01 5.1.0                |........======......|
  R   io.github.openfeign.querydsl         2023-10..2026-12 8.0-alpha3           |.............=======|
  ?   io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
com.querydsl.collections  [fork: keep `com.querydsl`, `io.github.openfeign.querydsl` still publishes the name]
  A * com.querydsl                         2021-06..2024-01 5.1.0                |........======......|
  R   io.github.openfeign.querydsl         2023-10..2026-12 8.0-alpha3           |.............=======|
  ?   io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
com.querydsl.core.group.guava  [fork: keep `com.querydsl`, `io.github.openfeign.querydsl` still publishes the name]
  A * com.querydsl                         2021-06..2024-01 5.1.0                |........======......|
  R   io.github.openfeign.querydsl         2023-10..2026-12 8.0-alpha3           |.............=======|
  ?   io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
com.querydsl.jpa.codegen  [fork: keep `com.querydsl`, `io.github.openfeign.querydsl` still publishes the name]
  A * com.querydsl                         2021-06..2024-01 5.1.0                |........======......|
  R   io.github.openfeign.querydsl         2023-10..2026-12 8.0-alpha3           |.............=======|
  ?   io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
com.azure.json  [fork: keep `com.azure`, `com.microsoft.azure.kusto` still publishes the name]
  A * com.azure                            2022-09..2026-01 1.5.1                |...........=======..|
  R   com.microsoft.azure.kusto            2026-04..2026-12 0.0.4-beta           |..................==|
  ?   io.indextables                       2026-07..2026-07 0.6.0-rc2_spark_4.0.3 |..................=.|
io.vertx.core  [fork: keep `io.vertx`, `org.frankframework` still publishes the name]
  A * io.vertx                             2020-05..2026-12 5.2.5                |......==============|
  ?   org.frankframework                   2026-10..2026-12 10.4.0               |...................=|
  ?   io.quarkus                           2026-11..2026-12 4.0.2.1              |...................=|
  ?   org.pipelineframework                2026-12..2026-12 26.12.4              |...................=|
  ?   io.dekorate                          2026-09..2026-09 5.0.0                |...................=|
  ?   io.fabric8                           2026-09..2026-09 8.0.0                |...................=|
    + 4 more: io.etcd, io.sirix, io.github.crac.io.vertx, one.gfw
org.bytedeco.opencv.platform  [fork: keep `org.bytedeco`, `io.github.extractpdf4j` still publishes the name]
  A * org.bytedeco                         2019-04..2026-08 4.14.0-1.5.14        |....===============.|
  R   io.github.extractpdf4j               2025-12..2026-12 2.3.2                |.................===|
  ?   io.github.mullerhai                  2026-07..2026-09 4.14.0-1.5.14-GA-1.0 |..................=.|
  R   io.github.mehulimukherjee            2025-08..2025-09 0.1.1                |................=...|
  R   us.ihmc                              2023-06..2023-06 4.7.0-1.5.9          |............=.......|
net.sf.saxon  [fork: keep `net.sf.saxon`, `com.schubert-consulting` still publishes the name]
  ? * net.sf.saxon                         2026-10..2026-10 13.1                 |...................=|
  ?   com.schubert-consulting              2026-12..2026-12 13.1.1-BETA          |...................=|
com.fasterxml.jackson.kotlin  [fork: keep `com.fasterxml.jackson.module`, `io.fabrikt` still publishes the name]
  A * com.fasterxml.jackson.module         2021-01..2026-12 2.23.1               |........============|
  ?   io.fabrikt                           2026-10..2026-12 30.1.0               |...................=|
  R   io.inji.certify                      2026-03..2026-11 1.0.0-rc.1           |..................==|
  R   io.github.aaiezza                    2024-08..2024-08 1.0.3                |..............=.....|
  R   com.atlan                            2023-11..2024-05 1.11.5               |.............==.....|
  R   com.expediagroup.openworld.sdk       2023-02..2023-09 2.0.0                |............==......|
    + 2 more: it.unibo.tuprolog.argumentation, com.googlecode.blaisemath
com.github.benmanes.caffeine  [fork: keep `com.github.ben-manes.caffeine`, `nl.basjes.parse.useragent` still publishes the name]
  A * com.github.ben-manes.caffeine        2017-12..2026-10 3.3.1                |..==================|
  R   nl.basjes.parse.useragent            2022-01..2026-12 8.4.0                |..........==========|
  R   org.openprovenance.prov              2024-10..2026-12 2.6.0                |...............=====|
  R   io.pebbletemplates                   2025-12..2026-12 4.2.1                |.................===|
  R   nl.goodbytes.xmpp.xep                2025-06..2026-12 2.0.2                |................====|
  R   org.igniterealtime.whack             2025-06..2026-12 3.2.0                |................====|
    + 17 more: org.openldes.ldio, net.wirelabs, com.janeluo, io.zeebe.redis, org.kill-bill.billing, org.apache.tinkerpop, com.google.errorprone, org.odftoolkit, io.tileverse.pmtiles, org.opengis.cite, be.vlaanderen.informatievlaanderen.ldes.ldio, com.aerospike, (+5 more)
org.apache.logging.log4j  [fork: keep `org.apache.logging.log4j`, `nl.basjes.parse.useragent` still publishes the name]
  A * org.apache.logging.log4j             2017-11..2026-11 2.25.6               |..==================|
  R   nl.basjes.parse.useragent            2020-06..2026-12 8.4.0                |......==============|
  R   com.ibm.galasa                       2026-02..2026-12 3.0.0                |.................===|
  R   com.mobius-software.protocols.sip    2024-01..2026-12 10.1.0-36            |.............=======|
  R   dev.mauch                            2024-12..2026-12 3.2.4_0.34.1         |...............=====|
  R   org.lucee                            2021-12..2026-12 2.26.1               |.........===========|
    + 331 more: org.biojava, org.springframework.cloud, io.github.jseqa, org.apache.seatunnel, io.github.egonw, org.wordinator, com.alibaba.ververica, io.github.yuku123, io.github.liangqinxin, dk.dma.ais.lib, io.github.beehive-lab, com.alibaba.dts.client, (+319 more)
org.antlr.antlr4.runtime  [fork: keep `org.antlr`, `me.sunlan` still publishes the name]
  ? * org.antlr                            2018-12..2024-08 4.13.2               |....===========.....|
  ?   me.sunlan                            2026-12..2026-12 4.13.2.24            |...................=|
io.netty.handler.proxy  [fork: keep `io.netty`, `io.kestra` still publishes the name]
  A * io.netty                             2017-12..2026-12 4.1.142.Final        |..==================|
  R   io.kestra                            2025-08..2026-12 1.3.53               |................====|
  R   org.apache.grails                    2026-05..2026-12 8.0.2                |..................==|
  ?   com.datastrato                       2026-09..2026-12 experimental-1.13.1  |...................=|
  ?   io.neonbee                           2026-06..2026-11 0.37.39              |..................==|
  ?   com.spiraldb                         2026-11..2026-11 1.13.0-spiral.1      |...................=|
    + 9 more: com.facebook.presto, org.apache.iceberg, org.apache.gravitino, io.micronaut.starter, io.github.norby99, io.sirix, io.kestra.plugin, com.frog-development.consul-populate, io.kestra.storage
org.bouncycastle.provider  [fork: keep `org.bouncycastle`, `org.dcache` still publishes the name]
  A * org.bouncycastle                     2018-07..2026-11 1.87                 |...=================|
  R   org.dcache                           2025-12..2026-12 3.4.4                |.................===|
  ?   io.bitdive                           2026-12..2026-12 1.3.24               |...................=|
  R   org.apache.pinot                     2025-02..2026-12 1.6.1                |...............=====|
  ?   io.gitee.maluole                     2026-06..2026-12 1.4.3.RELEASE        |..................==|
  R   org.apache.seatunnel                 2024-07..2026-11 3.1.0                |..............======|
    + 85 more: org.terracotta, io.takamaka.crypto, org.openeuler, org.apache.knox, net.maritimeconnectivity.pki, org.apache.dolphinscheduler, org.wso2.charon, org.exploit, de.moritzpetersen, de.splatgames.aether.pack, io.github.swiyu-admin-ch, org.hyperledger.fabric, (+73 more)
com.fasterxml.jackson.datatype.jdk8  [fork: keep `com.fasterxml.jackson.datatype`, `com.dahuatech.harriet.icc` still publishes the name]
  A * com.fasterxml.jackson.datatype       2017-10..2026-12 2.23.1               |.===================|
  ?   com.dahuatech.harriet.icc            2026-12..2026-12 1.0.1.5              |...................=|
  R   io.openlineage                       2024-02..2026-12 1.56.0               |..............======|
  R   com.networknt                        2022-08..2026-12 2.4.2                |...........=========|
  ?   org.sonarsource.sonar-lits-plugin    2026-11..2026-11 0.13.0.16223         |...................=|
  ?   io.github.yuku123                    2026-10..2026-10 1.0.50               |...................=|
    + 36 more: sh.oso, io.github.unmeshjoshi, org.octopusden.octopus.cvevalidationservice, org.octopusden.octopus.automation.cve, org.ic4j, org.apache.grails, io.github.tansuasici, ai.onehouse, com.atlan, io.github.demiourgoi, io.kestra.plugin, com.tencent.cloud, (+24 more)
org.apache.logging.log4j.core  [fork: keep `org.apache.logging.log4j`, `com.github.bilderherunterlader` still publishes the name]
  A * org.apache.logging.log4j             2017-11..2026-11 2.25.6               |..==================|
  R   com.github.bilderherunterlader       2025-10..2026-12 1.0.3                |.................===|
  R   org.lucee                            2022-03..2026-12 2.26.1               |..........==========|
  R   me.bechberger                        2026-03..2026-11 0.2.2                |..................==|
  R   app.freerouting                      2026-05..2026-11 2.6.0                |..................==|
  ?   io.github.jseqa                      2026-11..2026-11 0.1.0                |...................=|
    + 21 more: io.openems, com.ghgande, dk.dma.ais.lib, nl.tno.org.portico, org.beilstein, com.kount, com.github.aquality-automation, com.gemecosystem.gemjar, io.github.alien-tools, com.webforj, io.github.egonw, com.liferay, (+9 more)
org.apache.commons.text  [fork: keep `org.apache.commons`, `org.bonitasoft.engine.data` still publishes the name]
  A * org.apache.commons                   2018-03..2025-12 1.15.0               |..================..|
  R   org.bonitasoft.engine.data           2026-01..2026-12 11.1.6               |.................===|
  ?   io.github.liquid-java                2026-09..2026-11 0.0.38               |..................==|
  ?   com.nanolaba                         2026-11..2026-11 1.4                  |...................=|
  ?   de.fraunhofer.iosb.ilt.FROST-Server  2026-07..2026-07 2.8.0                |..................=.|
  R   com.telamin.fluxtion                 2026-05..2026-06 1.0.9                |..................=.|
    + 20 more: net.officefloor.tutorial, com.vmlens, ru.biosoft.diagrams, io.github.venkateshamurthy, dev.jbang, io.github.davidwhitlock.joy, io.github.pro4d, org.bidib.com.github.markusbernhardt, fr.lirmm.graphik, io.github.noeltoy, io.github.mderevyankoaqa, com.salesforce.functions, (+8 more)
com.fasterxml.aalto  [fork: keep `com.fasterxml`, `org.jetbrains.kotlin` still publishes the name]
  A * com.fasterxml                        2018-04..2026-05 1.4.0                |..=================.|
  ?   org.jetbrains.kotlin                 2023-12..2026-12 2.5.20-Beta1         |.............=======|
  R   org.jetbrains.dokka                  2022-06..2023-03 1.8.10               |..........===.......|
org.opentest4j  [fork: keep `org.opentest4j`, `org.jetbrains.kotlin` still publishes the name]
  A * org.opentest4j                       2017-07..2023-07 1.3.0                |.============.......|
  ?   org.jetbrains.kotlin                 2026-07..2026-12 2.5.20-Beta1         |..................==|
  ?   com.eatthepath                       2026-08..2026-08 1.0.0                |..................=.|
  R   org.tiatesting                       2024-12..2026-08 0.1.19               |...............====.|
  R   berlin.yuna                          2025-11..2026-06 2026.06.1562143      |.................==.|
  R   org.ndviet                           2026-04..2026-04 4.42.0               |..................=.|
    + 9 more: com.adobe.cq, io.pravega, org.caseine, io.github.origin-energy, com.hurence.logisland, io.github.thxno, io.github.osvalda, net.corda, com.github.tandronicus
org.checkerframework.checker.qual  [fork: keep `org.checkerframework`, `org.jetbrains.kotlin` still publishes the name]
  A * org.checkerframework                 2018-08..2026-12 4.5.0                |...=================|
  ?   org.jetbrains.kotlin                 2026-09..2026-12 2.5.20-Beta1         |..................==|
  R   com.daml                             2024-09..2026-12 2.10.7-adhoc.20261217.13214.0.vf644a31e |...............=====|
  R   com.facebook.business.sdk            2025-02..2026-12 27.0.1               |...............=====|
  ?   io.valkyrja                          2026-07..2026-12 26.6.1               |..................==|
  ?   dev.detekt                           2026-12..2026-12 2.0.0-alpha.8        |...................=|
    + 36 more: de.redsix, com.silanis.esl, io.github.eisop, org.mpi-sws.jmc, com.dslplatform, com.google.cloud, org.docshare, io.vitess, io.boxlang, io.joynr.java.core, io.smallrye.reactive, com.webforj, (+24 more)
org.apache.poi.poi  [fork: keep `org.apache.poi`, `io.camunda` still publishes the name]
  A * org.apache.poi                       2021-01..2026-12 6.0.1                |........============|
  ?   io.camunda                           2026-12..2026-12 8.10.4               |...................=|
  R   com.guicedee.services                2021-01..2026-12 2.8.0                |........============|
  R   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   ai.platon.pulsar                     2026-08..2026-10 4.14.3               |..................==|
  ?   io.github.mahendranchinnaiah         2026-10..2026-10 1.0.0                |...................=|
    + 16 more: io.github.itgemini, io.github.daichangya, com.jsdiff, io.gitee.tikadoc, io.github.geminit-it, io.github.mianalysis, com.liferay, com.crealytics, com.codoid.products, ch.exense.step.library, io.github.rocketmadev, org.datakurator, (+4 more)
com.github.luben.zstd_jni  [fork: keep `com.github.luben`, `com.guicedee.services` still publishes the name]
  A * com.github.luben                     2018-06..2026-12 1.6.0-3              |...=================|
  R   com.guicedee.services                2020-09..2026-12 2.8.0                |.......=============|
  R   org.apache.tsfile                    2024-11..2026-12 2.5.1                |...............=====|
  R   com.snowflake                        2024-12..2026-11 3.5.7                |...............=====|
  R   org.chipsalliance                    2024-02..2026-11 2.2.0                |..............======|
  R   org.apache.iotdb                     2024-11..2026-11 2.0.12               |...............=====|
    + 18 more: cc.xiangshan, ru.playa.keycloak, org.apache.amoro, com.scylladb, com.lucasluqui, io.github.kpn-dsh, com.timecho.timechodb, ai.h2o, org.apache.celeborn, com.aliyun.openservices.eas, com.timecho.iotdb, io.moderne, (+6 more)
com.github.librepdf.openpdf  [fork: keep `com.github.librepdf`, `com.guicedee.services` still publishes the name]
  A * com.github.librepdf                  2018-09..2026-12 4.0.1                |...=================|
  R   com.guicedee.services                2020-06..2026-12 2.8.0                |.......=============|
  R   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   io.github.icarius4iu                 2026-06..2026-06 0.1.0                |..................=.|
  R   net.ioze                             2026-01..2026-01 1.0.9                |.................=..|
  R   org.computate                        2023-11..2024-02 2.0.2                |.............==.....|
    + 2 more: io.github.darkxanter, com.github.kwart.jsign
com.google.guice  [fork: keep `com.google.inject`, `com.guicedee.services` still publishes the name]
  A * com.google.inject                    2018-02..2023-05 7.0.0                |..===========.......|
  R   com.guicedee.services                2019-11..2026-12 2.8.0                |.....===============|
  R   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   com.carrotsearch.thirdparty.google.inject 2026-09..2026-09 7.0.1                |..................=.|
  ?   io.airlift                           2026-08..2026-08 10                   |..................=.|
  R   ru.vyarus.guice.jakarta              2023-04..2023-04 5.1.0-rc.2           |............=.......|
    + 4 more: io.forestframework, ca.stellardrift.guice-backport, com.jwebmp.inject, org.sonatype.sisu
com.graphqljava  [fork: keep `com.graphql-java`, `com.guicedee.services` still publishes the name]
  A * com.graphql-java                     2020-11..2026-12 0.0.0-2026-12-16T22-54-32-9822bec |.......=============|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
  ?   com.guicedee.modules.services        2026-07..2026-11 2.5.1                |..................==|
  R   com.liferay                          2025-05..2025-05 19.11.JAKARTA-LIFERAY-PATCHED-1 |................=...|
  R   io.github.my-workforce               2022-07..2023-07 19.6                 |...........==.......|
io.vertx.cassandra.client  [fork: keep `io.vertx`, `com.guicedee.services` still publishes the name]
  A * io.vertx                             2024-11..2026-12 5.2.5                |...............=====|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
  R   com.guicedee.modules.services        2026-05..2026-11 2.5.1                |..................==|
io.vertx.client.kafka  [fork: keep `io.vertx`, `com.guicedee.services` still publishes the name]
  A * io.vertx                             2020-05..2026-12 4.5.38               |......==============|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
  R   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  R   io.arenadata.vertx                   2022-01..2024-04 4.2.3-arenadata2     |..........=====.....|
io.vertx.clustermanager.hazelcast  [fork: keep `io.vertx`, `com.guicedee.services` still publishes the name]
  A * io.vertx                             2020-05..2026-12 5.2.5                |......==============|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
  R   com.guicedee.modules.services        2026-05..2026-11 2.5.1                |..................==|
org.apache.commons.collections4  [fork: keep `org.apache.commons`, `com.guicedee.services` still publishes the name]
  A * org.apache.commons                   2018-07..2026-08 4.6.0                |...================.|
  R   com.guicedee.services                2019-11..2026-12 2.8.0                |.....===============|
  R   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   org.apache.directory.api             2026-05..2026-09 2.1.9                |..................==|
  R   io.github.qudtlib                    2024-12..2025-10 7.1.1                |...............===..|
  R   de.jball                             2025-07..2025-07 0.9.0                |................=...|
    + 1 more: com.jwebmp.jpms.commons
org.hibernate.orm.core  [fork: keep `org.hibernate`, `com.guicedee.services` still publishes the name]
  A * org.hibernate                        2018-01..2026-06 5.3.39.Final         |..=================.|
  R   com.guicedee.services                2019-11..2026-12 2.8.0                |.....===============|
  A   org.hibernate.orm                    2018-12..2026-12 8.0.0.CR3            |....================|
  R   org.beangle.hibernate                2020-06..2026-11 7.4.17.Final         |......==============|
  R   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
    + 2 more: io.github.vmodi001, com.liferay
org.mongodb.driver.core  [fork: keep `org.mongodb`, `com.guicedee.services` still publishes the name]
  ? * org.mongodb                          2018-04..2026-12 5.17.0               |..==================|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
  ?   com.guicedee.modules.services        2026-08..2026-11 2.5.1                |..................==|
org.mongodb.driver.reactivestreams  [fork: keep `org.mongodb`, `com.guicedee.services` still publishes the name]
  ? * org.mongodb                          2020-01..2026-12 5.17.0               |......==============|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
  ?   com.guicedee.modules.services        2026-08..2026-11 2.5.1                |..................==|
org.postgresql.jdbc  [fork: keep `org.postgresql`, `com.guicedee.services` still publishes the name]
  A * org.postgresql                       2019-09..2026-12 42.5.7               |.....===============|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
  ?   cn.com.vastdata                      2026-12..2026-12 5.0.2p               |...................=|
  R   com.enterprisedb                     2024-05..2026-12 42.7.15.1            |..............======|
  R   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  R   com.yugabyte                         2021-10..2026-09 42.7.3-yb-7          |.........===========|
    + 4 more: cn.com.kingbase, com.alibaba.hologres, com.highgo, software.aws.rds
org.reactivestreams  [fork: keep `org.reactivestreams`, `com.guicedee.services` still publishes the name]
  A * org.reactivestreams                  2017-12..2022-05 1.0.4                |..=========.........|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
  ?   com.guicedee.modules.services        2026-07..2026-11 2.5.1                |..................==|
  R   dev.ikm.jpms                         2024-01..2024-08 1.0.3-r6             |.............==.....|
com.google.guice.extensions.assistedinject  [fork: keep `com.google.inject.extensions`, `com.guicedee.services` still publishes the name]
  A * com.google.inject.extensions         2018-02..2023-05 7.0.0                |..===========.......|
  R   com.guicedee.services                2020-06..2026-12 2.8.0                |......==============|
  R   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   io.airlift                           2026-08..2026-08 10                   |..................=.|
  R   ru.vyarus.guice.jakarta              2023-04..2023-04 5.1.0-rc.2           |............=.......|
  R   io.forestframework                   2021-06..2021-06 5.0.1.1              |........=...........|
    + 4 more: ca.stellardrift.guice-backport.extensions, com.guicedee.services.extensions, com.jwebmp.inject.extensions, org.sonatype.sisu.inject
com.google.guice.extensions.grapher  [fork: keep `com.google.inject.extensions`, `com.guicedee.services` still publishes the name]
  A * com.google.inject.extensions         2018-02..2023-05 7.0.0                |..===========.......|
  R   com.guicedee.services                2020-07..2026-12 2.8.0                |.......=============|
  R   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   io.airlift                           2026-08..2026-08 10                   |..................=.|
  R   ru.vyarus.guice.jakarta              2023-04..2023-04 5.1.0-rc.2           |............=.......|
  R   io.forestframework                   2021-06..2021-06 5.0.1.1              |........=...........|
    + 4 more: ca.stellardrift.guice-backport.extensions, com.guicedee.services.extensions, com.jwebmp.inject.extensions, org.sonatype.sisu.inject
com.google.guice.extensions.jmx  [fork: keep `com.google.inject.extensions`, `com.guicedee.services` still publishes the name]
  A * com.google.inject.extensions         2018-02..2023-05 7.0.0                |..===========.......|
  R   com.guicedee.services                2020-07..2026-12 2.8.0                |.......=============|
  R   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   io.airlift                           2026-08..2026-08 10                   |..................=.|
  R   ru.vyarus.guice.jakarta              2023-04..2023-04 5.1.0-rc.2           |............=.......|
  R   io.forestframework                   2021-06..2021-06 5.0.1.1              |........=...........|
    + 4 more: ca.stellardrift.guice-backport.extensions, com.guicedee.services.extensions, com.jwebmp.inject.extensions, org.sonatype.sisu.inject
org.apache.httpcomponents.httpclient  [fork: keep `org.apache.httpcomponents`, `com.guicedee.services` still publishes the name]
  A * org.apache.httpcomponents            2018-07..2022-11 4.5.14               |...=========........|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
  R   org.lucee                            2022-04..2022-11 4.5.13               |..........==........|
org.apache.httpcomponents.httpcore  [fork: keep `org.apache.httpcomponents`, `com.guicedee.services` still publishes the name]
  A * org.apache.httpcomponents            2018-06..2022-11 4.4.16               |...=========........|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
  R   org.lucee                            2022-11..2022-11 4.4.13               |...........=........|
org.hibernate.orm.jcache  [fork: keep `org.hibernate`, `com.guicedee.services` still publishes the name]
  A * org.hibernate                        2018-01..2026-06 5.3.39.Final         |..=================.|
  R   com.guicedee.services                2019-11..2026-12 2.8.0                |.....===============|
  A   org.hibernate.orm                    2019-11..2026-12 8.0.0.CR3            |.....===============|
  R   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
org.mongodb.bson  [fork: keep `org.mongodb`, `com.guicedee.services` still publishes the name]
  ? * org.mongodb                          2018-04..2026-12 5.17.0               |..==================|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
  ?   com.guicedee.modules.services        2026-08..2026-11 2.5.1                |..................==|
org.mongodb.bson.record.codec  [fork: keep `org.mongodb`, `com.guicedee.services` still publishes the name]
  ? * org.mongodb                          2022-04..2026-12 5.17.0               |..........==========|
  ?   com.guicedee.services                2026-12..2026-12 2.8.0                |...................=|
  ?   com.guicedee.modules.services        2026-08..2026-11 2.5.1                |..................==|
org.apache.commons.pool2  [fork: keep `org.apache.commons`, `com.liquibase.ext` still publishes the name]
  A * org.apache.commons                   2020-07..2025-12 2.13.1               |.......===========..|
  ?   com.liquibase.ext                    2026-06..2026-12 6.0.4                |..................==|
  R   org.apache.druid.extensions.contrib  2024-06..2026-11 39.0.0               |..............======|
  R   org.apache.directory.api             2023-10..2026-09 2.1.9                |.............=======|
  R   org.openjproxy                       2026-03..2026-07 0.5.3-beta           |.................==.|
  R   io.github.caobahuong                 2026-05..2026-05 0.1.1                |..................=.|
    + 5 more: com.redis, org.noear, io.github.hexsook, org.apache.storm, com.vlkan.log4j2
com.fasterxml.jackson.module.jaxb  [fork: keep `com.fasterxml.jackson.module`, `com.liquibase` still publishes the name]
  A * com.fasterxml.jackson.module         2017-10..2026-12 2.23.1               |.===================|
  ?   com.liquibase                        2026-06..2026-12 6.0.4                |..................==|
  R   org.apache.beam                      2022-10..2026-12 2.79.0               |...........=========|
  R   com.seeq                             2022-07..2026-11 65.2.7-v202611182040 |..........==========|
  R   com.rovio.ingest                     2024-10..2026-11 1.1.0_spark_3.5.8    |...............=====|
  R   org.apache.seatunnel                 2022-09..2026-11 3.1.0                |...........=========|
    + 92 more: org.apache.gravitino, org.apache.dolphinscheduler, com.solacecoe.connectors, com.oceanbase, io.github.solven-eu.cleanthat, com.datastax.oss, io.cdap.cdap, com.facebook.presto.spark, org.apache.pulsar, com.ascentstream.pulsar, io.github.dodogeny, io.streamnative.connectors, (+80 more)
io.netty.buffer  [fork: keep `io.netty`, `org.apache.polaris` still publishes the name]
  A * io.netty                             2017-12..2026-12 4.1.142.Final        |..==================|
  R   org.apache.polaris                   2025-07..2026-12 1.10.0               |................====|
  ?   com.buralotech.oss.identifier        2026-10..2026-12 3.3.1                |...................=|
  R   org.opendaylight.controller          2025-07..2026-12 14.0.5               |................====|
  ?   com.github.marks-yag                 2026-09..2026-12 0.34.0               |...................=|
  ?   org.apache.pinot                     2026-12..2026-12 1.6.1                |...................=|
    + 28 more: org.apache.kyuubi, com.datastrato, org.apache.flink, org.apache.tika, org.apache.arrow, cn.itsub, io.krabka, com.spiraldb, com.urbanairship, net.neoforged.jst, org.opendaylight.jsonrpc, org.apache.iceberg, (+16 more)
com.formdev.flatlaf  [fork: keep `com.formdev`, `dev.robocode.tankroyale` still publishes the name]
  A * com.formdev                          2019-10..2026-11 3.8                  |.....===============|
  R   dev.robocode.tankroyale              2026-05..2026-12 1.7.0                |..................==|
  ?   net.thevpc.nuts.installers           2026-11..2026-11 1.1.0                |...................=|
  ?   eu.rekawek.coffeegb                  2026-08..2026-11 2.1.8                |..................==|
  R   com.suckatcoding                     2025-11..2026-10 1.23.1               |.................===|
  ?   org.graphper                         2026-08..2026-09 1.5.5                |..................=.|
    + 5 more: ca.corbett, de.florianreuth, de.florianmichael, io.github.harvardpl, com.github.sundev79.MineBootFramework
com.fasterxml.jackson.module.paramnames  [fork: keep `com.fasterxml.jackson.module`, `com.infobip` still publishes the name]
  A * com.fasterxml.jackson.module         2017-10..2026-12 2.23.1               |.===================|
  R   com.infobip                          2026-03..2026-12 4.1.0                |..................==|
  ?   org.realityforge.proton              2026-06..2026-07 0.74                 |..................=.|
  ?   org.realityforge.sting               2026-06..2026-06 0.39                 |..................=.|
  ?   org.realityforge.router.fu           2026-06..2026-06 0.47                 |..................=.|
  ?   org.realityforge.react4j             2026-06..2026-06 0.226                |..................=.|
    + 6 more: org.realityforge.arez, io.kestra, com.araksis, com.araksis.sjd, io.github.codgen, io.micronaut.example
jakarta.json  [fork: keep `jakarta.json`, `uk.co.srfsoftware.blazegraph3` still publishes the name]
  A * jakarta.json                         2020-01..2026-11 2.2.0-M1             |......==============|
  ?   uk.co.srfsoftware.blazegraph3        2026-12..2026-12 3.0.2                |...................=|
  R   io.github.qudtlib                    2026-02..2026-11 7.3.0                |.................===|
  R   com.arangodb                         2025-08..2026-09 1.10.0               |................====|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
  R   org.eclipse.parsson                  2021-06..2026-05 1.1.9                |........===========.|
    + 10 more: io.quarkus, org.openpreservation.jhove, zone.cogni.semanticz, com.exasol, io.github.changebooks, com.atomgraph.etl.csv, org.avaje.experiment, org.spdx, org.glassfish, com.mparticle
com.google.j2objc.annotations  [fork: keep `com.google.j2objc`, `de.arbeitsagentur.opdt` still publishes the name]
  A * com.google.j2objc                    2024-03..2025-08 3.1                  |..............===...|
  R   de.arbeitsagentur.opdt               2025-06..2026-12 6.3.0                |................====|
  ?   org.devlive.metaforge                2026-11..2026-11 2026.0.0             |...................=|
  ?   org.fcrepo.migration                 2026-10..2026-10 7.0.0                |...................=|
  ?   org.fcrepo                           2026-10..2026-10 7.0.0                |...................=|
  R   org.apache.cassandra                 2025-02..2026-09 4.19.4               |...............=====|
    + 18 more: dev.zacsweers.metro, com.scylladb, com.intergral.deep, io.dingodb, io.github.erroraway, com.apivolve, nl.markv, io.edurt.datacap, com.google.cloud, org.liquibase.ext, com.yugabyte, com.google.api, (+6 more)
com.fasterxml.jackson.dataformat.xml  [fork: keep `com.fasterxml.jackson.dataformat`, `org.pitest` still publishes the name]
  A * com.fasterxml.jackson.dataformat     2017-10..2026-12 2.23.1               |.===================|
  R   org.pitest                           2024-05..2026-12 1.31.1               |..............======|
  R   ai.onehouse                          2026-01..2026-12 0.34.0               |.................===|
  ?   org.apache.pinot                     2026-12..2026-12 1.6.1                |...................=|
  R   com.pawtograder.org.pitest           2026-05..2026-09 2.0.1                |..................==|
  R   com.spectralogic.ds3                 2023-05..2026-06 6.0.0                |............=======.|
    + 26 more: com.aliyun, org.jetbrains.dokka, org.testingisdocumenting.znai, com.github.nagyesta.file-barj, io.kestra.plugin, it.unibo.alchemist, io.github.wangminan, com.marklogic, com.feylesoft, io.kestra.storage, com.atlan, org.projectnessie.nessie-integrations, (+14 more)
org.eclipse.jetty.http2.hpack  [fork: keep `org.eclipse.jetty.http2`, `com.yahoo.vespa` still publishes the name]
  ? * org.eclipse.jetty.http2              2018-11..2026-12 12.1.16              |...=================|
  ?   com.yahoo.vespa                      2026-10..2026-12 8.806.16             |...................=|
io.javalin  [fork: keep `io.javalin`, `org.kobol-lang` still publishes the name]
  A * io.javalin                           2018-10..2026-11 7.3.0                |...=================|
  ?   org.kobol-lang                       2026-12..2026-12 0.1.6                |...................=|
  R   co.dotarch.paper                     2024-12..2025-04 0.3.4.4              |...............==...|
  R   world.convex                         2023-07..2024-05 0.7.13               |............===.....|
  R   ee.repl                              2023-08..2023-08 0.0.1                |.............=......|
org.xerial.sqlitejdbc  [fork: keep `org.xerial`, `int.esa.nmf.sdk` still publishes the name]
  A * org.xerial                           2021-06..2026-12 3.55.0.0             |........============|
  ?   int.esa.nmf                          2026-09..2026-12 6.0                  |...................=|
  ?   int.esa.nmf.sdk                      2026-07..2026-12 6.0                  |..................==|
  ?   io.github.slayyyyer                  2026-11..2026-11 0.2.0                |...................=|
  R   org.apache.tika                      2023-01..2026-11 3.4.0                |............========|
  ?   tech.molecules                       2026-08..2026-11 0.4.2                |..................==|
    + 22 more: io.github.treebolic, dev.mintychochip, com.codenameone, at.hugob.plugin.library, io.github.zhyt1985, com.clapbxt, dev.aga.sqlite, io.toxicity.sqlite-mc, io.github.frame-dev, org.apache.sedona, nz.co.gregs, app.cash.sqldelight, (+10 more)
org.jetbrains.annotations  [fork: keep `org.jetbrains`, `io.github.4rg0n` still publishes the name]
  A * org.jetbrains                        2018-09..2026-02 26.1.0               |...===============..|
  ?   io.github.4rg0n                      2026-07..2026-12 0.2.4                |..................==|
  R   com.qcloud.cos                       2024-03..2026-12 2.0.1.1              |..............======|
  R   com.kinetica                         2025-09..2026-12 7.2.3.36             |................====|
  ?   io.split                             2026-06..2026-11 1.0.0-beta4          |..................==|
  ?   net.finmath                          2026-08..2026-11 4.0.4                |..................==|
    + 78 more: com.microsoft.azure.kusto, systems.manifold, io.deephaven, me.bechberger, de.fraunhofer.iosb.ilt.FROST-Server, de.tubyoub, beer.devs, io.github.alepandocr, io.github.nbauma109, io.github.happybavarian07, org.jam4s, io.streamthoughts, (+66 more)
org.osgi.framework  [fork: keep `org.osgi`, `org.apache.karaf` still publishes the name]
  ? * org.osgi                             2020-12..2020-12 1.10.0               |.......=............|
  ?   org.apache.karaf                     2025-08..2026-12 4.4.14               |................====|
io.netty.codec.http  [fork: keep `io.netty`, `dev.zio` still publishes the name]
  A * io.netty                             2017-12..2026-12 4.1.142.Final        |..==================|
  R   dev.zio                              2025-05..2026-12 3.12.1               |................====|
  ?   org.apache.flink                     2026-06..2026-12 2.4.0                |..................==|
  ?   io.github.weisanju                   2026-12..2026-12 0.1.1                |...................=|
  ?   org.apache.pinot                     2026-12..2026-12 1.6.1                |...................=|
  R   de.fraunhofer.iosb.ilt.faaast.service 2025-10..2026-12 2.0.0                |.................===|
    + 8 more: com.amazonaws, io.camunda.connector, org.apache.tika, io.github.shafthq, com.liquibase.ext, com.xuxueli, org.eclipse.ditto, io.sapl
org.tukaani.xz  [fork: keep `org.tukaani`, `org.apache.syncope.fit` still publishes the name]
  A * org.tukaani                          2018-01..2026-12 1.13                 |..==================|
  R   org.apache.syncope.fit               2025-11..2026-12 4.1.5                |.................===|
  R   org.sonarsource.javascript           2023-09..2026-12 14.7.0.46738         |.............=======|
  R   io.anserini                          2022-01..2026-11 2.4.0                |.........===========|
  R   de.m3y.parquet                       2025-01..2026-11 1.18.2               |...............=====|
  ?   app.keve.jsubleqvm                   2026-11..2026-11 0.1.0                |...................=|
    + 26 more: com.timecho.timechodb, org.apache.iotdb, org.incenp, io.github.treebolic, net.algart, io.github.peterdowdy, com.timecho.iotdb, com.sonatype.clm, net.neoforged.installertools, io.archivesunleashed, org.apache.parquet, io.github.seabow, (+14 more)
org.apache.commons.jexl3  [fork: keep `org.apache.commons`, `org.hotrodorm.hotrod` still publishes the name]
  ? * org.apache.commons                   2024-06..2026-10 3.7.1                |..............======|
  ?   org.hotrodorm.hotrod                 2025-07..2026-12 5.1.29               |................====|
org.apache.bcel  [fork: keep `org.apache.bcel`, `dev.robocode.tankroyale` still publishes the name]
  A * org.apache.bcel                      2017-09..2026-11 6.14.1               |.===================|
  ?   dev.robocode.tankroyale              2026-12..2026-12 1.1.0                |...................=|
  R   com.github.kwart.jd                  2025-10..2026-11 1.3.0-RC-1           |.................===|
  ?   io.spicelabs                         2026-08..2026-08 0.17.4               |..................=.|
  R   com.github.spotbugs                  2024-10..2026-07 4.7.0                |...............====.|
  R   org.checkerframework.annotatedlib    2018-02..2020-10 6.5.0                |..======............|
    + 1 more: org.checkerframework
io.vertx.auth.common  [fork: keep `io.vertx`, `ai.tock` still publishes the name]
  ? * io.vertx                             2020-05..2026-12 5.2.5                |......==============|
  ?   ai.tock                              2026-07..2026-12 26.9.3               |..................==|
org.openapitools.jackson.nullable  [fork: keep `org.openapitools`, `io.airlift` still publishes the name]
  A * org.openapitools                     2023-02..2026-10 0.2.13               |............========|
  R   io.airlift                           2026-04..2026-12 467                  |..................==|
  ?   io.github.giis-uniovi                2026-07..2026-10 2.2.2                |..................==|
info.picocli.shell.jline3  [fork: keep `info.picocli`, `org.apache.grails` still publishes the name]
  ? * info.picocli                         2019-01..2025-04 4.7.7                |....=============...|
  ?   org.apache.grails                    2026-12..2026-12 8.1.1                |...................=|
  ?   org.modeljars                        2026-08..2026-08 0.1.17               |..................=.|
org.slf4j.jdk.platform.logging  [fork: keep `org.slf4j`, `org.neo4j.connectors` still publishes the name]
  A * org.slf4j                            2021-08..2026-09 2.0.20               |.........==========.|
  ?   org.neo4j.connectors                 2026-12..2026-12 6.3.0-s_2.13         |...................=|
  R   io.kroxylicious                      2025-10..2025-11 0.18.0               |.................=..|
io.netty.tcnative.classes.openssl  [fork: keep `io.netty`, `io.vertx` still publishes the name]
  A * io.netty                             2022-03..2026-12 2.0.87.Final         |..........==========|
  ?   io.vertx                             2026-06..2026-12 4.5.38               |..................==|
  ?   io.fabric8                           2026-06..2026-12 7.9.1                |..................==|
  R   org.neo4j.driver                     2024-11..2026-12 4.4.28               |...............=====|
  ?   org.pipelineframework                2026-11..2026-11 26.11.3              |...................=|
  R   io.kestra.plugin                     2024-10..2025-06 0.23.0               |...............==...|
    + 1 more: eu.michael-simons.neo4j
org.eclipse.jetty.http  [fork: keep `org.eclipse.jetty`, `io.debezium` still publishes the name]
  ? * org.eclipse.jetty                    2018-11..2026-12 12.1.16              |...=================|
  ?   io.debezium                          2026-11..2026-12 3.8.0.Final          |...................=|
  ?   com.olexyn.min.http.server           2026-10..2026-10 0.3.0                |...................=|
org.apache.xmlgraphics.fop.core  [fork: keep `org.apache.xmlgraphics`, `org.docx4j` still publishes the name]
  ? * org.apache.xmlgraphics               2024-10..2026-10 2.12                 |...............=====|
  ?   org.docx4j                           2026-09..2026-12 2.12-docx4j.5        |...................=|
org.apache.xmlgraphics.fop  [fork: keep `org.apache.xmlgraphics`, `org.docx4j` still publishes the name]
  ? * org.apache.xmlgraphics               2024-10..2026-10 2.12                 |...............=====|
  ?   org.docx4j                           2026-09..2026-12 2.12-docx4j.5        |...................=|
org.apache.xmlgraphics.fop.events  [fork: keep `org.apache.xmlgraphics`, `org.docx4j` still publishes the name]
  ? * org.apache.xmlgraphics               2024-10..2026-10 2.12                 |...............=====|
  ?   org.docx4j                           2026-09..2026-12 2.12-docx4j.5        |...................=|
org.apache.xmlgraphics.fop.util  [fork: keep `org.apache.xmlgraphics`, `org.docx4j` still publishes the name]
  ? * org.apache.xmlgraphics               2024-10..2026-10 2.12                 |...............=====|
  ?   org.docx4j                           2026-09..2026-12 2.12-docx4j.5        |...................=|
io.netty.handler  [fork: keep `io.netty`, `org.apache.beam` still publishes the name]
  A * io.netty                             2017-12..2026-12 4.1.142.Final        |..==================|
  ?   org.apache.beam                      2026-12..2026-12 2.79.0               |...................=|
  ?   org.apache.pinot                     2026-12..2026-12 1.6.1                |...................=|
  ?   org.openidentityplatform.opendj      2026-06..2026-12 5.2.1                |..................==|
  ?   io.camunda.connector                 2026-06..2026-12 8.6.42               |..................==|
  R   eu.michael-simons.neo4j              2025-07..2026-12 4.4.0                |................====|
    + 11 more: io.vitess, org.apache.flink, io.github.ktestify, org.apache.tika, eu.exeris, org.apache.storm, org.apache.fluss, io.github.ousatov-ua, io.kestra.plugin, org.lucee, com.luhuiguo.netty
io.netty.codec.quic.linux.x86_64  [fork: keep `io.netty`, `org.apache.beam` still publishes the name]
  ? * io.netty                             2025-07..2026-12 4.2.22.Final         |................====|
  ?   org.apache.beam                      2026-12..2026-12 2.79.0               |...................=|
org.bouncycastle.util  [fork: keep `org.bouncycastle`, `net.maritimeconnectivity.pki` still publishes the name]
  A * org.bouncycastle                     2021-06..2026-11 1.87                 |........============|
  R   net.maritimeconnectivity.pki         2024-12..2026-12 1.4.6                |...............=====|
  ?   org.apache.pinot                     2026-10..2026-10 1.6.0                |...................=|
  R   org.hyperledger.fabric               2026-05..2026-05 1.11.0               |..................=.|
  R   com.liferay                          2021-10..2023-04 6.1.1                |.........====.......|
  R   com.luhuiguo.bouncycastle            2022-01..2022-02 1.70.GM              |..........=.........|
com.zaxxer.hikari  [fork: keep `com.zaxxer`, `com.aliyun.schedulerx` still publishes the name]
  A * com.zaxxer                           2018-01..2026-06 7.1.0                |..=================.|
  R   com.aliyun.schedulerx                2020-08..2026-12 1.14.4               |.......=============|
  R   solutions.a2.oracle                  2023-05..2026-12 2.15.7.1             |............========|
  R   org.apache.seatunnel                 2022-12..2026-11 3.1.0                |...........=========|
  R   io.github.kaleert                    2026-01..2026-11 1.2.4                |.................===|
  R   org.finos.legend.depot               2025-06..2026-11 2.101.0              |................====|
    + 74 more: org.apache.hudi, org.apache.kylin, org.apache.flink, io.github.yuku123, org.kill-bill.billing, org.apache.dolphinscheduler, org.apache.inlong, org.quickfixj, work.noice, io.github.deathgod7, io.higson, com.scalar-labs, (+62 more)
io.opentelemetry.javaagent  [fork: keep `io.opentelemetry.javaagent`, `io.github.elven-observability` still publishes the name]
  A * io.opentelemetry.javaagent           2023-10..2026-11 2.34.0               |.............=======|
  ?   io.github.elven-observability        2026-12..2026-12 0.2.3                |...................=|
  R   com.vaadin                           2024-12..2026-11 3.1.1                |...............=====|
  ?   ai.tasktrooper                       2026-11..2026-11 0.1.0                |...................=|
  R   dev.agenttel                         2026-03..2026-10 0.4.0-alpha          |.................===|
com.networknt.schema  [fork: keep `com.networknt`, `org.wiremock` still publishes the name]
  A * com.networknt                        2023-04..2026-11 3.0.9                |............========|
  R   org.wiremock                         2023-07..2026-12 3.13.3               |............========|
  ?   xyz.tcheeric                         2026-08..2026-11 2.4.5                |..................==|
  ?   io.krabka                            2026-08..2026-11 1.4.3                |..................==|
  ?   org.apache.flink                     2026-10..2026-10 0.4.0                |...................=|
  R   dev.dokimos                          2026-05..2026-05 0.15.0               |..................=.|
    + 8 more: io.github.jdbcx, com.intuit.isl, org.sonarsource.text, org.wiremock.extensions, com.github.nagyesta.abort-mission.reports, org.wiremock.integrations, xyz.block, com.github.tomakehurst
org.jboss.logging  [fork: keep `org.jboss.logging`, `io.appform.ranger` still publishes the name]
  A * org.jboss.logging                    2018-02..2026-03 3.6.3.Final          |..=================.|
  R   io.appform.ranger                    2025-11..2026-12 2.0.0-RC8            |.................===|
  ?   org.openldes.ldio                    2026-11..2026-11 3.2.2                |...................=|
  R   io.quarkus                           2024-09..2026-10 4.0.0.Beta2          |...............=====|
  R   org.jboss.ironjacamar                2026-05..2026-08 1.5.28.Final         |..................=.|
  R   org.tinystruct                       2026-05..2026-08 1.0.9                |..................=.|
    + 5 more: be.vlaanderen.informatievlaanderen.ldes.ldio, io.mvnpm, ch.nerdin, com.abavilla, com.guicedee.services
com.google.errorprone.annotations  [fork: keep `com.google.errorprone`, `au.com.integradev.samples` still publishes the name]
  A * com.google.errorprone                2019-12..2026-12 2.54.0               |.....===============|
  R   au.com.integradev.samples            2024-10..2026-12 1.22.0               |...............=====|
  ?   io.github.dfa1.vortex                2026-10..2026-12 0.23.0               |...................=|
  ?   org.wiremock.extensions              2026-12..2026-12 0.11.1               |...................=|
  ?   edu.uky.cs.nil.tt                    2026-10..2026-12 1.0.0                |...................=|
  R   org.checkerframework                 2024-10..2026-12 4.5.0                |...............=====|
    + 62 more: io.okdp, org.apache.seatunnel, com.facebook.presto, com.jasonwjones.hyperion.vess, com.salesforce.multicloudj, org.apache.spark, io.github.iztou, edu.uky.cs.nil, com.palantir.hadoop-crypto2, io.github.ai-dos-tr, com.google.googlejavaformat, io.github.de-tu-dresden-inf-lat, (+50 more)
com.googlecode.javaewah  [fork: keep `com.googlecode.javaewah`, `io.github.carstenartur` still publishes the name]
  A * com.googlecode.javaewah              2023-03..2023-03 1.2.3                |............=.......|
  ?   io.github.carstenartur               2026-12..2026-12 1.3.12               |...................=|
  ?   io.gitlab.khangbao.blastradius       2026-12..2026-12 0.4.1                |...................=|
  ?   io.github.baokhang83.blastradius     2026-07..2026-11 0.4.0                |..................==|
  R   org.meyvn                            2023-07..2026-05 1.9.4                |............=======.|
  R   org.liquibase.ext                    2024-02..2025-01 0.4.0                |.............===....|
    + 1 more: io.kestra.plugin
jakarta.annotation  [fork: keep `jakarta.annotation`, `io.quarkus` still publishes the name]
  A * jakarta.annotation                   2020-01..2024-02 3.0.0                |......=========.....|
  R   io.quarkus                           2024-08..2026-12 3.33.5.1             |..............======|
  ?   org.eclipse.hawkbit                  2026-11..2026-12 1.2.2                |...................=|
  R   com.intuit.quickbooks-online         2023-11..2026-12 6.6.4                |.............=======|
  R   com.datadoghq                        2022-08..2026-12 2.63.0               |...........=========|
  R   org.apache.tomcat                    2020-09..2026-12 10.1.63              |.......=============|
    + 20 more: org.apache.iotdb, com.heroku, io.github.n1ckl0sk0rtge, se.swedenconnect.keycloak, org.tinystruct, org.apache.james, com.segment.analytics.java, org.eclipse.ecsp, com.jcabi, com.affinidi.tdk, net.welen.jmole, de.fraunhofer.sit.sse.flowdroid, (+8 more)
com.fasterxml.jackson.jakarta.rs.json  [fork: keep `com.fasterxml.jackson.jakarta.rs`, `org.finos.legend.depot` still publishes the name]
  A * com.fasterxml.jackson.jakarta.rs     2021-07..2026-12 2.23.1               |.........===========|
  ?   org.finos.legend.depot               2026-11..2026-12 3.2.1                |...................=|
  ?   org.finos.legend.sdlc                2026-10..2026-12 1.2.1                |...................=|
  ?   io.smartdatalake                     2026-10..2026-10 8.2.0                |...................=|
  R   org.apache.tika                      2023-12..2026-10 3.3.3                |.............=======|
  R   ch.exense.step                       2022-10..2026-09 3.30.4               |...........========.|
    + 16 more: ch.exense.step.library, com.inteligr8.activiti, com.phonepe.sentinel-ai, org.eclipse.tractusx.edc, org.ow2.petals.samples.rest.edm, dev.getelements.elements, org.eclipse.edc.huawei, org.eclipse.edc.aws, org.eclipse.edc, io.nflow, com.brightsparklabs, io.trino.gateway, (+4 more)
io.netty.codec.unused  [fork: keep `io.netty`, `com.github.marks-yag` still publishes the name]
  A * io.netty                             2024-10..2026-12 4.2.22.Final         |...............=====|
  ?   com.github.marks-yag                 2026-09..2026-12 0.34.0               |...................=|
  ?   io.github.oewntk                     2026-09..2026-09 3.0.2                |..................=.|
  R   io.acryl                             2026-05..2026-07 1.6.0.16rc7          |..................=.|
  R   com.arcadedb                         2025-07..2026-02 26.2.2               |................==..|
  R   org.apache.ignite                    2025-10..2025-10 3.1.0                |.................=..|
    + 1 more: de.bwaldvogel
org.snakeyaml.engine.v2  [fork: keep `org.snakeyaml`, `io.btrace` still publishes the name]
  A * org.snakeyaml                        2019-10..2025-07 2.10                 |.....============...|
  ?   io.btrace                            2026-07..2026-12 0.31.0               |..................==|
  ?   io.gitlab.khangbao.mnemo             2026-12..2026-12 0.3.0                |...................=|
  ?   io.github.baokhang83.mnemo           2026-07..2026-11 0.2.1                |..................==|
  R   dev.dejvokep                         2024-07..2026-10 1.3.8                |..............======|
  R   org.frankframework                   2025-01..2026-10 9.4.5                |...............=====|
    + 30 more: io.github.ethanz0x0, com.walmartlabs.concord.k8s, com.datadoghq, org.wildfly.glow, org.apache.zeppelin, io.acryl, io.fabric8, io.strimzi, io.github.phompang, eu.koboo, io.dscope.camel, org.workflomics, (+18 more)
app.photofox.vipsffm  [fork: keep `app.photofox.vips-ffm`, `com.lopcode.vips-ffm` still publishes the name]
  ? * app.photofox.vips-ffm                2024-09..2026-11 1.10.0               |...............=====|
  ?   com.lopcode.vips-ffm                 2026-11..2026-12 1.11.2               |...................=|
org.threeten.extra  [fork: keep `org.threeten`, `fr.insee.trevas` still publishes the name]
  A * org.threeten                         2018-01..2026-10 1.11.0               |..==================|
  ?   fr.insee.trevas                      2026-08..2026-12 2.8.0                |..................==|
  R   org.yupana                           2022-01..2026-12 0.44.0               |..........==========|
  R   org.apache.orc                       2020-01..2026-07 1.9.9                |......=============.|
  R   org.liquibase.ext                    2023-11..2023-11 4.25.0               |.............=......|
  R   com.netease.arctic                   2022-12..2022-12 0.4.0                |...........=........|
net.jqwik  [fork: keep `net.jqwik`, `io.github.eoliphan` still publishes the name]
  ? * net.jqwik                            2018-01..2026-10 1.10.2               |..==================|
  ?   io.github.eoliphan                   2026-12..2026-12 1.11.0-RC2           |...................=|
  ?   io.github.monadrome                  2026-12..2026-12 1.10.2-noagentmsg    |...................=|
net.jqwik.api  [fork: keep `net.jqwik`, `io.github.eoliphan` still publishes the name]
  ? * net.jqwik                            2019-01..2026-10 1.10.2               |....================|
  ?   io.github.eoliphan                   2026-12..2026-12 1.11.0-RC2           |...................=|
  ?   io.github.monadrome                  2026-12..2026-12 1.10.2-noagentmsg    |...................=|
net.jqwik.engine  [fork: keep `net.jqwik`, `io.github.eoliphan` still publishes the name]
  ? * net.jqwik                            2019-01..2026-10 1.10.2               |....================|
  ?   io.github.eoliphan                   2026-12..2026-12 1.11.0-RC2           |...................=|
  ?   io.github.monadrome                  2026-12..2026-12 1.10.2-noagentmsg    |...................=|
net.jqwik.kotlin  [fork: keep `net.jqwik`, `io.github.eoliphan` still publishes the name]
  ? * net.jqwik                            2021-11..2026-10 1.10.2               |.........===========|
  ?   io.github.eoliphan                   2026-12..2026-12 1.11.0-RC2           |...................=|
  ?   io.github.monadrome                  2026-12..2026-12 1.10.2-noagentmsg    |...................=|
net.jqwik.testing  [fork: keep `net.jqwik`, `io.github.eoliphan` still publishes the name]
  ? * net.jqwik                            2021-07..2026-10 1.10.2               |.........===========|
  ?   io.github.eoliphan                   2026-12..2026-12 1.11.0-RC2           |...................=|
  ?   io.github.monadrome                  2026-12..2026-12 1.10.2-noagentmsg    |...................=|
net.jqwik.time  [fork: keep `net.jqwik`, `io.github.eoliphan` still publishes the name]
  ? * net.jqwik                            2021-07..2026-10 1.10.2               |.........===========|
  ?   io.github.eoliphan                   2026-12..2026-12 1.11.0-RC2           |...................=|
  ?   io.github.monadrome                  2026-12..2026-12 1.10.2-noagentmsg    |...................=|
net.jqwik.web  [fork: keep `net.jqwik`, `io.github.eoliphan` still publishes the name]
  ? * net.jqwik                            2021-07..2026-10 1.10.2               |.........===========|
  ?   io.github.eoliphan                   2026-12..2026-12 1.11.0-RC2           |...................=|
  ?   io.github.monadrome                  2026-12..2026-12 1.10.2-noagentmsg    |...................=|
io.netty.transport.unix.common  [fork: keep `io.netty`, `org.apache.pinot` still publishes the name]
  ? * io.netty                             2017-12..2026-12 4.1.142.Final        |..==================|
  ?   org.apache.pinot                     2026-12..2026-12 1.6.1                |...................=|
  ?   org.reactivemongo                    2026-08..2026-10 1.1.0-RC22           |..................==|
io.netty.resolver  [fork: keep `io.netty`, `org.apache.pinot` still publishes the name]
  ? * io.netty                             2017-12..2026-12 4.1.142.Final        |..==================|
  ?   org.apache.pinot                     2026-12..2026-12 1.6.1                |...................=|
io.netty.transport.epoll.linux.x86_64  [fork: keep `io.netty`, `org.apache.pinot` still publishes the name]
  A * io.netty                             2022-05..2026-12 4.1.142.Final        |..........==========|
  ?   org.apache.pinot                     2026-12..2026-12 1.6.1                |...................=|
  R   org.apache.storm                     2025-05..2026-11 3.2.0                |................====|
  ?   io.camunda.connector                 2026-06..2026-08 8.7.23               |..................=.|
  R   com.atscale.opensource               2026-01..2026-01 1.14                 |.................=..|
  R   org.readutf.orchestrator             2025-02..2025-02 2.0.0                |...............=....|
org.apache.logging.log4j.slf4j2.impl  [fork: keep `org.apache.logging.log4j`, `org.biojava` still publishes the name]
  A * org.apache.logging.log4j             2023-10..2026-11 2.25.6               |.............=======|
  ?   org.biojava                          2026-12..2026-12 7.5.0                |...................=|
  R   net.corda                            2024-07..2026-12 4.13.6               |..............======|
  R   org.apache.tika                      2025-04..2026-11 3.4.0                |................====|
  ?   org.beilstein                        2026-07..2026-11 1.4.4                |..................==|
  R   io.kroxylicious                      2024-12..2026-07 0.23.0               |...............====.|
    + 3 more: io.github.alien-tools, xyz.gianlu.librespot, io.github.giis-uniovi
com.azure.http.netty  [fork: keep `com.azure`, `io.lakefs` still publishes the name]
  ? * com.azure                            2019-11..2026-12 1.18.0               |.....===============|
  ?   io.lakefs                            2026-06..2026-12 0.27.0               |..................==|
io.netty.internal.tcnative.openssl.linux.x86_64  [fork: keep `io.netty`, `com.intergral.deep` still publishes the name]
  A * io.netty                             2022-05..2026-12 2.0.87.Final         |..........==========|
  ?   com.intergral.deep                   2026-12..2026-12 1.2.11               |...................=|
  R   io.smallrye                          2026-04..2026-12 0.2.3+tcnative-2.0.87.Final |..................==|
  ?   io.camunda.connector                 2026-06..2026-12 8.6.42               |..................==|
  ?   com.github.gwr3n                     2026-11..2026-11 1.0.3                |...................=|
  ?   com.viveworks.appbase                2026-11..2026-11 1.0.0                |...................=|
    + 9 more: org.apache.iotdb, com.azure.cosmos.spark, com.solacecoe.connectors, io.zipkin.dependencies, com.danielflower.apprunner, io.karatelabs, io.opentelemetry.javaagent, com.github.emc-mongoose, io.servicetalk
org.slf4j.simple  [fork: keep `org.slf4j`, `de.uniks` still publishes the name]
  A * org.slf4j                            2017-04..2026-09 2.0.20               |===================.|
  ?   de.uniks                             2026-10..2026-12 4.8.1427             |...................=|
  ?   org.apache.grails                    2026-12..2026-12 9.0.0-M1             |...................=|
  ?   com.profesorfalken                   2026-12..2026-12 4.0.1                |...................=|
  ?   com.atomgraph.etl.json               2026-11..2026-11 1.0.9                |...................=|
  R   io.github.huaweicloud                2023-08..2026-10 1.2.0                |.............=======|
    + 27 more: eu.maveniverse.maven.plugins, io.btrace, dev.neovoxel.jarflow, io.github.mario-bezerra, com.vajrapulse, no.elixir, com.mineplex.studio.sdk, se.bjurr.gitchangelog, io.github.eschizoid, cz.o2.proxima, dev.lukebemish, io.github.lizhi404, (+15 more)
org.signal.libsignal  [fork: keep `org.signal`, `io.github.wanggenlin` still publishes the name]
  A * org.signal                           2023-09..2025-11 0.86.5               |.............=====..|
  R   io.github.wanggenlin                 2026-02..2026-12 0.87.8               |.................===|
  ?   im.molly                             2026-11..2026-12 0.105.4-1            |...................=|
  ?   com.securegroupchat                  2026-07..2026-07 0.96.3               |..................=.|
org.graalvm.truffle  [fork: keep `org.graalvm.truffle`, `org.lockss.laaws` still publishes the name]
  A * org.graalvm.truffle                  2018-10..2026-11 25.6.5.1             |...=================|
  ?   org.lockss.laaws                     2026-12..2026-12 2.14.1               |...................=|
  R   io.camunda.connectors.community      2024-11..2026-12 2.3.1                |...............=====|
  ?   org.workflomics                      2026-11..2026-11 2.7.0                |...................=|
  ?   ai.ravenroot                         2026-09..2026-11 0.9.0-alpha.1        |..................==|
  ?   cn.itrondi.plugin                    2026-10..2026-10 23.1.6-ap2           |...................=|
    + 33 more: com.arcadedb, ai.mindconnect, ai.looktech, org.helixflo, com.liquibase.ext, com.walmartlabs.concord.k8s, com.walmartlabs.concord, com.walmartlabs.concord.runtime.v1, com.walmartlabs.concord.runtime.v2, io.knish, io.hyperfoil.tools, org.opensearch.migrations.trafficcapture, (+21 more)
org.apache.lucene.core  [fork: keep `org.apache.lucene`, `com.nvidia.cuvs.lucene` still publishes the name]
  A * org.apache.lucene                    2021-12..2026-12 10.6.1               |.........===========|
  ?   com.nvidia.cuvs.lucene               2026-12..2026-12 26.12.0              |...................=|
  R   com.infinilabs.easysearch            2026-03..2026-11 2.5.2                |..................==|
  R   org.wso2.orbit.org.apache.solr       2024-03..2026-11 9.11.0.wso2v1        |..............======|
  A   org.apache.jackrabbit                2026-02..2026-08 2.6.0                |.................==.|
  R   org.geckoprojects.libraries          2024-12..2024-12 9.12.0               |...............=....|
    + 2 more: org.geckoprojects.search, io.anserini
org.apache.tomcat.embed.core  [fork: keep `org.apache.tomcat.embed`, `org.tinystruct` still publishes the name]
  A * org.apache.tomcat.embed              2019-09..2026-12 10.1.63              |.....===============|
  ?   org.tinystruct                       2026-10..2026-12 1.1.15               |...................=|
  R   com.heroku                           2020-09..2026-10 10.1.60.0            |.......=============|
  R   io.github.haiphamcoder               2025-09..2026-03 1.0.8                |.................==.|
  R   io.github.huangchengsir              2024-11..2026-02 1.0.5                |...............===..|
  R   io.github.typecoh                    2025-07..2025-07 1.0.2                |................=...|
    + 6 more: com.talenteca, io.github.crac.org.apache.tomcat.embed, com.codedx, de.gematik.test, su.boleyn.oj, org.ops4j.pax.tipi
org.jline.terminal.jni  [fork: keep `org.jline`, `fish.payara.extras` still publishes the name]
  ? * org.jline                            2023-10..2026-11 4.7.1                |.............=======|
  ?   fish.payara.extras                   2026-08..2026-12 7.2026.12            |..................==|
io.netty.transport  [fork: keep `io.netty`, `com.arcadedb` still publishes the name]
  A * io.netty                             2017-12..2026-12 4.1.142.Final        |..==================|
  R   com.arcadedb                         2025-04..2026-12 26.12.1              |................====|
  ?   io.camunda.connector                 2026-08..2026-12 8.6.42               |..................==|
  R   com.sportradar.unifiedodds.sdk       2026-02..2026-10 5.0.0                |.................===|
  ?   org.reactivemongo                    2026-08..2026-10 1.1.0-RC22           |..................==|
  R   io.github.lukaszsamson               2026-04..2026-07 0.2.0                |..................=.|
    + 2 more: io.github.qbsstg, io.karatelabs
org.bytedeco.lz4  [fork: keep `org.bytedeco`, `com.aliyun.odps` still publishes the name]
  ? * org.bytedeco                         2021-11..2022-10 1.9.4-1.5.8          |.........===........|
  ?   com.aliyun.odps                      2026-12..2026-12 3.10.21              |...................=|
com.github.victools.jsonschema.generator  [fork: keep `com.github.victools`, `com.scivicslab` still publishes the name]
  A * com.github.victools                  2023-03..2026-02 5.0.0                |............======..|
  ?   com.scivicslab                       2026-09..2026-12 5.0.0                |..................==|
  R   org.drools                           2023-05..2026-03 10.2.0               |............=======.|
org.junit.platform.launcher  [fork: keep `org.junit.platform`, `org.apache.tika` still publishes the name]
  A * org.junit.platform                   2017-07..2026-11 1.14.5               |.===================|
  ?   org.apache.tika                      2026-10..2026-12 4.3.0                |...................=|
  R   be.vlaanderen.informatievlaanderen.ldes.ldio 2024-12..2024-12 2.12.0               |...............=....|
  R   com.yascribe                         2023-10..2023-10 1.0.1                |.............=......|
  R   de.gematik                           2021-03..2021-07 0.9.0                |........==..........|
  R   org.epics                            2020-06..2020-06 1.3.2                |.......=............|
jakarta.el  [fork: keep `jakarta.el`, `org.apache.tomcat` still publishes the name]
  A * jakarta.el                           2020-08..2026-12 6.1.0-M3             |.......=============|
  R   org.apache.tomcat                    2020-11..2026-12 10.1.63              |.......=============|
  R   org.open-metadata                    2026-05..2026-11 1.12.15              |..................==|
  ?   dev.thihup.joel                      2026-11..2026-11 6.1.0-M2             |...................=|
  R   com.heroku                           2024-05..2026-07 10.1.56.0            |..............=====.|
  R   org.jboss.spec.jakarta.el            2020-12..2025-11 6.0.2.Final          |.......===========..|
    + 2 more: com.guicedee.services, org.tomitribe.jamira
com.samskivert.jmustache  [fork: keep `com.samskivert`, `dev.getelements.elements` still publishes the name]
  A * com.samskivert                       2019-07..2026-12 1.17                 |.....===============|
  ?   dev.getelements.elements             2026-08..2026-12 3.8.17-rc-7          |..................==|
  R   io.swagger.codegen.v3                2022-02..2023-02 3.0.41               |..........===.......|
  R   io.garam                             2020-11..2020-11 0.4                  |.......=............|
ch.randelshofer.fastdoubleparser  [fork: keep `ch.randelshofer`, `org.jruby` still publishes the name]
  A * ch.randelshofer                      2022-11..2024-11 2.0.1                |...........=====....|
  ?   org.jruby                            2026-07..2026-12 10.1.3.1             |..................==|
  R   za.co.absa.spline.agent.spark        2023-06..2026-08 2.4.0                |............=======.|
  R   org.apache.inlong                    2023-10..2026-08 2.4.0                |.............======.|
  R   com.clickzetta                       2024-08..2026-07 2.0.1                |...............====.|
  R   software.amazon.smithy.java          2026-05..2026-06 1.4.0                |..................=.|
    + 33 more: io.github.solven-eu.pepper, org.metafacture, org.jetbrains.kotlinx.dataframe, com.cjbooms, io.github.cmu-phil, io.github.hkarthik7, io.kestra.plugin, io.trino, org.apache.arrow, com.databricks, org.sonarsource.text, org.openrewrite, (+21 more)
org.junit.jupiter.params  [fork: keep `org.junit.jupiter`, `org.uma.jmetal` still publishes the name]
  ? * org.junit.jupiter                    2017-07..2026-11 5.14.5               |.===================|
  ?   org.uma.jmetal                       2026-09..2026-12 3.0                  |...................=|
  ?   io.github.lightdataframe             2026-09..2026-11 2.0.0                |...................=|
org.bouncycastle.pkix  [fork: keep `org.bouncycastle`, `com.github.toolarium` still publishes the name]
  A * org.bouncycastle                     2018-07..2026-11 1.87                 |...=================|
  R   com.github.toolarium                 2023-12..2026-12 1.2.10               |.............=======|
  R   org.jetbrains                        2021-03..2026-10 0.1.45               |........============|
  R   de.trustable.cmp.client              2020-07..2026-10 3.2.4                |.......=============|
  R   com.exasol                           2024-03..2026-10 26.2.10              |..............======|
  R   net.maritimeconnectivity.pki         2020-10..2026-09 1.4.4                |.......============.|
    + 58 more: org.apache.inlong, com.alibaba.ververica, com.datarobot, com.github.melin, de.tk.opensource, org.apache.pinot, io.streamnative.connectors, org.hyperledger.fabric, org.finos.legend.engine, io.kestra.plugin, org.lucee, com.nhn.gameanvil, (+46 more)
codes.rafael.asmjdkbridge  [fork: keep `codes.rafael.asmjdkbridge`, `co.hyperprobe` still publishes the name]
  ? * codes.rafael.asmjdkbridge            2025-01..2026-10 0.0.14               |...............=====|
  ?   co.hyperprobe                        2026-07..2026-12 1.2.34               |..................==|
org.apache.datasketches.memory  [fork: keep `org.apache.datasketches`, `com.datastrato` still publishes the name]
  A * org.apache.datasketches              2021-09..2024-10 3.0.2                |.........=======....|
  ?   com.datastrato                       2026-09..2026-12 experimental-1.13.1  |...................=|
  A   org.apache.paimon                    2024-09..2026-11 2.1.1                |...............=====|
  A   org.apache.seatunnel                 2025-09..2026-11 3.1.0                |................====|
  ?   com.spiraldb                         2026-11..2026-11 1.13.0-spiral.1      |...................=|
  A   org.apache.doris                     2024-10..2026-10 4.1.0                |...............=====|
    + 11 more: org.apache.flink, org.apache.iceberg, org.apache.pinot, com.facebook.presto, org.apache.fluss, io.github.pl-buiquang, com.alibaba.fluss, uk.gov.gchq.gaffer, io.kestra.plugin, org.locationtech.geomesa, com.gelerion.spark.sketches
io.opentelemetry.instrumentation_annotations  [fork: keep `io.opentelemetry.instrumentation`, `io.vidocq.humboldt` still publishes the name]
  ? * io.opentelemetry.instrumentation     2023-10..2026-11 2.34.0               |.............=======|
  ?   io.vidocq.humboldt                   2026-06..2026-12 0.5.0                |..................==|
org.eclipse.microprofile.config  [fork: keep `org.eclipse.microprofile.config`, `io.vidocq.ravel` still publishes the name]
  ? * org.eclipse.microprofile.config      2026-01..2026-10 3.1.3                |.................===|
  ?   io.vidocq.ravel                      2026-05..2026-12 0.5.0                |..................==|
net.bytebuddy.agent  [fork: keep `net.bytebuddy`, `co.elastic.apm` still publishes the name]
  A * net.bytebuddy                        2017-05..2026-11 1.18.17              |.===================|
  R   co.elastic.apm                       2019-02..2026-11 1.57.2               |....================|
  R   com.google.gerrit                    2020-02..2026-11 3.13.11              |......==============|
  ?   co.hyperprobe                        2026-07..2026-07 1.2.19               |..................=.|
  R   com.macstab.chaos.jvm                2026-04..2026-04 1.0.0                |..................=.|
  R   cn.easii                             2026-04..2026-04 1.0.6                |..................=.|
    + 15 more: me.bechberger, cn.langpy, com.leanxcale, com.zto.fire, software.amazon.disco, com.nerdvision, com.idea-aedi, org.openstreetmap.atlas, com.netsensia.rivalchess, com.github.liuzhengyang, com.securenative.java, com.amazonaws, (+3 more)
org.apache.derby.commons  [fork: keep `org.apache.derby`, `org.bridgedb` still publishes the name]
  ? * org.apache.derby                     2019-03..2023-11 10.17.1.0            |....==========......|
  ?   org.bridgedb                         2026-11..2026-11 4.0.1                |...................=|
org.lwjgl  [fork: keep `org.lwjgl`, `org.eclipse.rdf4j` still publishes the name]
  A * org.lwjgl                            2017-09..2026-08 3.4.3                |.==================.|
  ?   org.eclipse.rdf4j                    2026-11..2026-11 6.2.0-M4             |...................=|
  R   io.github.lego-eden                  2025-10..2026-10 0.2.5                |.................===|
  R   com.io7m.jcoronado                   2024-12..2026-09 2.1.0                |...............=====|
  R   org.collebol                         2025-01..2025-11 0.2.8                |...............===..|
  R   io.github.ranchordo                  2022-02..2022-02 1.0.2                |..........=.........|
    + 1 more: org.lwjgl.osgi
com.hazelcast.core  [fork: keep `com.hazelcast`, `org.craftercms.hazelcast` still publishes the name]
  ? * com.hazelcast                        2018-08..2026-05 5.7.0                |...================.|
  ?   org.craftercms.hazelcast             2026-11..2026-11 5.7.0-craftercms-1   |...................=|
  ?   io.github.sharding-db                2026-10..2026-10 5.5.0-hf.1           |...................=|
com.github.jinahya.assertj.validation  [fork: keep `com.github.jinahya`, `io.github.jinahya` still publishes the name]
  ? * com.github.jinahya                   2022-04..2023-07 0.5.2                |..........===.......|
  ?   io.github.jinahya                    2026-11..2026-11 0.7.2                |...................=|
com.gizmodata.quack.jdbc  [fork: keep `com.gizmodata`, `dev.brikk.duckdb` still publishes the name]
  ? * com.gizmodata                        2026-05..2026-11 1.0.1                |..................==|
  ?   dev.brikk.duckdb                     2026-07..2026-11 0.14.1               |..................==|
org.bytedeco.javacpp.linux.ppc64le  [fork: keep `org.bytedeco`, `org.apache.tika` still publishes the name]
  A * org.bytedeco                         2020-04..2026-08 1.5.14               |......=============.|
  R   org.apache.tika                      2025-01..2026-11 3.4.0                |...............=====|
  ?   io.github.mullerhai                  2026-07..2026-08 1.5.14-GA-1.0        |..................=.|
io.matthewnelson.kmp.tor.resource.lib.tor  [fork: keep `io.matthewnelson.kmp-tor`, `com.sparrowwallet` still publishes the name]
  ? * io.matthewnelson.kmp-tor             2024-11..2026-02 409.5.0              |...............===..|
  ?   com.sparrowwallet                    2026-11..2026-11 409.16.0             |...................=|
  ?   io.github.rodvar.kmp-tor             2026-09..2026-11 409.16.0             |...................=|
io.matthewnelson.kmp.tor.resource.exec.tor  [fork: keep `io.matthewnelson.kmp-tor`, `com.sparrowwallet` still publishes the name]
  ? * io.matthewnelson.kmp-tor             2024-11..2026-02 409.5.0              |...............===..|
  ?   com.sparrowwallet                    2026-11..2026-11 409.16.0             |...................=|
  ?   io.github.rodvar.kmp-tor             2026-09..2026-11 409.16.0             |...................=|
io.matthewnelson.kmp.tor.resource.geoip  [fork: keep `io.matthewnelson.kmp-tor`, `com.sparrowwallet` still publishes the name]
  ? * io.matthewnelson.kmp-tor             2024-11..2026-02 409.5.0              |...............===..|
  ?   com.sparrowwallet                    2026-11..2026-11 409.16.0             |...................=|
  ?   io.github.rodvar.kmp-tor             2026-09..2026-11 409.16.0             |...................=|
com.ethlo.time  [fork: keep `com.ethlo.time`, `io.github.adorsys-gis` still publishes the name]
  ? * com.ethlo.time                       2023-06..2026-10 1.17.0               |............========|
  ?   io.github.adorsys-gis                2026-07..2026-11 1.4.5                |..................==|
org.codehaus.janino  [fork: keep `org.codehaus.janino`, `io.github.janino-lts` still publishes the name]
  ? * org.codehaus.janino                  2023-07..2024-02 3.1.12               |............==......|
  ?   io.github.janino-lts                 2026-10..2026-11 3.1.21               |...................=|
  ?   io.github.digitalgust                2026-10..2026-11 4.0.1                |...................=|
org.codehaus.commons.compiler  [fork: keep `org.codehaus.janino`, `io.github.janino-lts` still publishes the name]
  ? * org.codehaus.janino                  2023-07..2024-02 3.1.12               |............==......|
  ?   io.github.janino-lts                 2026-10..2026-11 3.1.21               |...................=|
  ?   io.github.digitalgust                2026-10..2026-11 4.0.1                |...................=|
org.codehaus.commons.compiler.jdk  [fork: keep `org.codehaus.janino`, `io.github.janino-lts` still publishes the name]
  ? * org.codehaus.janino                  2023-07..2024-02 3.1.12               |............==......|
  ?   io.github.janino-lts                 2026-10..2026-11 3.1.21               |...................=|
  ?   io.github.digitalgust                2026-10..2026-11 4.0.1                |...................=|
org.apache.commons.exec  [fork: keep `org.apache.commons`, `cn.net.pap.md5.jmh` still publishes the name]
  ? * org.apache.commons                   2024-01..2025-11 1.6.0                |.............=====..|
  ?   cn.net.pap.md5.jmh                   2026-07..2026-11 0.0.5                |..................==|
  ?   com.github.zhkl0228                  2026-03..2026-03 2.0.2                |.................=..|
jakarta.inject  [fork: keep `jakarta.inject`, `com.google.gerrit` still publishes the name]
  A * jakarta.inject                       2020-04..2021-10 2.0.1                |......====..........|
  R   com.google.gerrit                    2023-10..2026-11 3.13.11              |.............=======|
  ?   org.openidentityplatform.openig      2026-06..2026-10 6.2.0                |..................==|
  R   io.joynr.java.core                   2026-01..2026-09 1.24.10              |.................==.|
  R   io.github.jolt-community.jolt        2025-09..2026-08 1.3.0                |.................==.|
  ?   org.kill-bill.billing                2026-06..2026-07 0.42.2               |..................=.|
    + 13 more: dev.getelements.elements, it.netgrid, network.sloud.hytale, com.uchicom, com.google.tsunami, io.github.avistotelecom, org.apache.opennlp, com.google.template, io.github.openfeign.querydsl, org.reploop, com.guicedee.services, io.github.jbock-java, (+1 more)
io.matthewnelson.kmp.tor.resource.noexec.tor  [fork: keep `io.matthewnelson.kmp-tor`, `io.github.rodvar.kmp-tor` still publishes the name]
  ? * io.matthewnelson.kmp-tor             2024-11..2026-02 409.5.0              |...............===..|
  ?   io.github.rodvar.kmp-tor             2026-09..2026-11 409.16.0             |...................=|
org.apache.commons.configuration2  [fork: keep `org.apache.commons`, `io.github.zqxxjs` still publishes the name]
  A * org.apache.commons                   2017-10..2026-05 2.15.1               |.==================.|
  ?   io.github.zqxxjs                     2026-11..2026-11 1.0.0                |...................=|
  ?   org.wso2.orbit.org.apache.commons    2026-06..2026-06 2.15.1.wso2v1        |..................=.|
  R   org.neo4j.procedure                  2024-04..2026-01 4.4.0.40             |..............====..|
  R   com.databricks.labs                  2025-05..2026-01 0.6.17               |................==..|
  R   software.amazon.s3tables             2024-12..2025-08 0.1.8                |...............==...|
    + 3 more: com.sonatype.central.testing.amazon, org.bidib.com.github.markusbernhardt, consulting.freiheitsgrade.patched
dev.dirs  [fork: keep `dev.dirs`, `io.get-coursier.util` still publishes the name]
  ? * dev.dirs                             2020-06..2021-04 26                   |......===...........|
  ?   io.get-coursier.util                 2026-11..2026-11 0.2.0                |...................=|
org.apache.sis.referencing  [fork: keep `org.apache.sis.core`, `org.openldes.ldio` still publishes the name]
  A * org.apache.sis.core                  2019-09..2026-10 1.7                  |.....===============|
  ?   org.openldes.ldio                    2026-11..2026-11 3.2.2                |...................=|
  R   be.vlaanderen.informatievlaanderen.ldes.ldio 2024-12..2024-12 2.12.0               |...............=....|
fr.lirmm.integraal.rule_analysis  [fork: keep `fr.lirmm.graphik`, `fr.inria.rules` still publishes the name]
  ? * fr.lirmm.graphik                     2023-11..2025-06 2.0.7                |.............====...|
  ?   fr.inria.rules                       2026-06..2026-11 3.2.7                |..................==|
cafe.cryptography.curve25519_elisabeth  [fork: keep `cafe.cryptography`, `com.weavechain` still publishes the name]
  ? * cafe.cryptography                    2019-05..2019-05 0.1.0                |....=...............|
  ?   com.weavechain                       2023-06..2026-11 0.1.7                |............========|
org.jctools.core  [fork: keep `org.jctools`, `net.kieker-monitoring` still publishes the name]
  A * org.jctools                          2020-11..2026-08 4.0.7                |.......============.|
  R   net.kieker-monitoring                2024-09..2026-11 2.0.4                |...............=====|
  ?   io.monix                             2026-08..2026-10 3.5.2                |..................==|
  R   io.xdag                              2025-10..2025-12 0.1.6                |.................=..|
  R   io.github.shangor                    2025-07..2025-08 1.1.3                |................=...|
  R   io.actor4j                           2025-06..2025-06 2.4.0-beta.3         |................=...|
    + 1 more: io.github.jponge.jct
org.snakeyaml.engine  [fork: keep `org.snakeyaml`, `org.yamlstar` still publishes the name]
  ? * org.snakeyaml                        2025-11..2026-10 3.2                  |.................===|
  ?   org.yamlstar                         2026-10..2026-11 3.2.1                |...................=|
com.thoughtworks.qdox  [fork: keep `com.thoughtworks.qdox`, `com.github.shalousun` still publishes the name]
  A * com.thoughtworks.qdox                2017-08..2024-11 2.2.0                |.===============....|
  ?   com.github.shalousun                 2026-10..2026-10 2.2.0                |...................=|
  R   com.ly.smart-doc                     2024-01..2024-01 2.0.3.4              |.............=......|
org.update4j  [fork: keep `org.update4j`, `de.rpgframework` still publishes the name]
  A * org.update4j                         2018-06..2022-02 1.5.9                |...========.........|
  ?   de.rpgframework                      2026-10..2026-10 2.0.0                |...................=|
  R   io.github.vadimpikha                 2022-08..2022-08 1.5.12               |...........=........|
info.picocli.codegen  [fork: keep `info.picocli`, `io.xpipe` still publishes the name]
  ? * info.picocli                         2018-10..2025-04 4.7.7                |...==============...|
  ?   io.xpipe                             2026-10..2026-10 4.7.7-jdk21          |...................=|
org.apache.commons.beanutils2  [fork: keep `org.apache.commons`, `org.onebusaway` still publishes the name]
  ? * org.apache.commons                   2024-12..2025-05 2.0.0-M2             |...............==...|
  ?   org.onebusaway                       2025-05..2026-10 15.0.0               |................====|
  ?   com.github.bordertech.wcomponents    2025-12..2026-01 1.5.39               |.................=..|
org.bytedeco.javacpp.ios.arm64  [fork: keep `org.bytedeco`, `org.apache.tika` still publishes the name]
  A * org.bytedeco                         2020-04..2026-08 1.5.14               |......=============.|
  R   org.apache.tika                      2025-08..2026-10 3.3.3                |................====|
  ?   io.github.mullerhai                  2026-07..2026-08 1.5.14-GA-1.0        |..................=.|
net.bis5.mattermost4j.core  [fork: keep `net.bis5.mattermost4j`, `io.github.ug23` still publishes the name]
  ? * net.bis5.mattermost4j                2020-02..2023-01 1.0.0-beta.1         |......======........|
  ?   io.github.ug23                       2026-10..2026-10 0.25.1               |...................=|
net.bis5.mattermost4j.models  [fork: keep `net.bis5.mattermost4j`, `io.github.ug23` still publishes the name]
  ? * net.bis5.mattermost4j                2020-02..2023-01 1.0.0-beta.1         |......======........|
  ?   io.github.ug23                       2026-10..2026-10 0.25.1               |...................=|
org.seleniumhq.selenium.devtools_v151  [fork: keep `org.seleniumhq.selenium`, `com.github.aquality-automation` still publishes the name]
  ? * org.seleniumhq.selenium              2026-08..2026-09 4.49.0               |..................=.|
  ?   com.github.aquality-automation       2026-08..2026-09 4.26.0               |..................==|
com.microsoft.credentialstorage  [fork: keep `com.microsoft`, `io.alapierre` still publishes the name]
  ? * com.microsoft                        2022-05..2024-09 1.0.3                |..........======....|
  ?   io.alapierre                         2026-09..2026-09 1.0.4                |..................=.|
org.locationtech.jts  [fork: keep `org.locationtech.jts`, `org.datasyslab` still publishes the name]
  ? * org.locationtech.jts                 2018-06..2024-08 1.20.0               |...=============....|
  ?   org.datasyslab                       2026-09..2026-09 1.21.0-datasyslab-1  |..................=.|
com.dlsc.atlantafx.themes  [fork: keep `com.dlsc.atlantafx`, `io.xpipe` still publishes the name]
  ? * com.dlsc.atlantafx                   2026-05..2026-05 1.9.0                |..................=.|
  ?   io.xpipe                             2026-09..2026-09 1.9.1                |..................=.|
org.hsqldb  [fork: keep `org.hsqldb`, `io.synclite` still publishes the name]
  A * org.hsqldb                           2021-04..2024-11 2.7.4                |........========....|
  ?   io.synclite                          2026-07..2026-09 1.1.0                |..................=.|
  R   com.github.massamany                 2025-08..2025-09 1.2.3                |................==..|
  ?   ch.zizka.csvcruncher                 2021-11..2023-09 2.7.0                |.........=====......|
  R   org.lucee                            2023-06..2023-06 2.7.2.jdk11          |............=.......|
org.bytedeco.pytorch  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2021-08..2026-08 2.13.0-1.5.14        |.........==========.|
  ?   io.github.mullerhai                  2026-07..2026-09 2.13.0-1.5.14-GA-1.10 |..................=.|
org.bytedeco.cuda.redist.cublas  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-08..2026-09 13.3-9.25-1.5.14-GA-1.0 |..................=.|
org.bytedeco.cuda.redist.cudnn  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-08..2026-09 13.3-9.25-1.5.14-GA-1.0 |..................=.|
org.bytedeco.cuda.redist.cusparse  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-08..2026-09 13.3-9.25-1.5.14-GA-1.0 |..................=.|
org.bytedeco.cuda.redist.nvcomp  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-07..2026-09 13.3-9.25-1.5.14-GA-1.0 |..................=.|
org.bytedeco.cuda.redist.cusolver  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-08..2026-09 13.3-9.25-1.5.14-GA-1.0 |..................=.|
org.bytedeco.cuda.redist.npp  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-07..2026-09 13.3-9.25-1.5.14-GA-1.0 |..................=.|
org.bytedeco.cuda.redist.nccl  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-07..2026-09 13.3-9.25-1.5.14-GA-1.0 |..................=.|
org.bytedeco.pytorch.linux.x86_64  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2021-08..2026-08 2.13.0-1.5.14        |.........==========.|
  ?   io.github.mullerhai                  2026-08..2026-09 2.13.0-1.5.14-GA-1.10 |..................=.|
org.bytedeco.cuda.redist.nccl.linux.x86_64  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-08..2026-09 13.3-9.25-1.5.14-GA-1.0 |..................=.|
org.bytedeco.cuda.redist.nccl.windows.x86_64  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-07..2026-09 13.3-9.25-1.5.14-GA-1.0 |..................=.|
org.bytedeco.cuda.redist.nvcomp.linux.x86_64  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-07..2026-09 13.3-9.25-1.5.14-GA-1.0 |..................=.|
org.bytedeco.cuda.redist.nvcomp.windows.x86_64  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-07..2026-09 13.3-9.25-1.5.14-GA-1.0 |..................=.|
```

## shaded (174)

The natural-namespace owner is the earliest and most-recent publisher; every other group merely shades or bundles the name. Resolution is unchanged; this just records the decision so the module drops off the report.

- The owner is also the most-recent publisher (there is no later successor).
- The owner is the closest groupId to the module name: it shares the longest leading-segment prefix (hyphens ignored), even if the name is not strictly under it.
- Allow the natural owner; reject every group that merely shades the name.

| count | current owner | new owner(s) |
|---:|---|---|
| 2 | `org.opendaylight.yangtools` | `org.opendaylight.yangtools, org.opendaylight.netconf` |
| 1 | `io.github.classgraph` | `io.github.classgraph, io.github.it-gorillaz, io.github.mtrevisan, io.github.shenbinglife, io.github.eisop, io.github.azodox, io.github.kojiv, io.github.openfeign.querydsl, io.github.mingeun0507, io.github.alabijak, io.github.api-ghost-agent` |
| 1 | `io.github.pdvrieze.xmlutil` | `io.github.pdvrieze.xmlutil, io.github.pdvrieze` |
| 1 | `io.smallrye.common` | `io.smallrye.common, io.smallrye.reactive` |
| 1 | `org.apache.arrow` | `org.apache.arrow, org.apache.pinot` |
| 1 | `org.apache.maven.resolver` | `org.apache.maven.resolver, org.apache.druid` |
| 1 | `org.flywaydb` | `org.flywaydb, org.flywaydb.pro, org.flywaydb.enterprise` |
| 1 | `org.junit.jupiter` | `org.junit.jupiter, org.junit.platform` |
| 1 | `org.neo4j` | `org.neo4j, org.neo4j.connectors` |
| 1 | `org.neo4j.bolt` | `org.neo4j.bolt, org.neo4j.connectors` |
| 1 | `org.neo4j.driver` | `org.neo4j.driver, org.neo4j.connectors` |
| 1 | `org.opendaylight.mdsal` | `org.opendaylight.mdsal, org.opendaylight.netconf` |
| 1 | `tools.jackson.core` | `tools.jackson.core, tools.jackson.jr` |

```
io.github.willena.sqlitejdbc  [owned by `io.github.willena`; 1 other group(s) shade the name]
  ? * io.github.willena                    2021-11..2026-12 3.53.4.2             |.........===========|
  ?   com.codenameone                      2026-08..2026-08 7.0.267              |..................=.|
org.jgroups  [owned by `org.jgroups`; 1 other group(s) shade the name]
  ? * org.jgroups                          2022-12..2026-12 5.5.9.Final          |...........=========|
  ?   io.github.martinhickson              2026-09..2026-09 5.3.18-bravura-3     |..................=.|
io.github.classgraph  [owned by `io.github.classgraph`; 73 other group(s) shade the name]
  A * io.github.classgraph                 2018-08..2026-12 4.8.202              |...=================|
  ?   eu.europa.ted.eforms                 2026-09..2026-12 0.15.0               |..................==|
  R   io.github.openfeign.querydsl         2023-10..2026-11 5.1.2                |.............=======|
  R   org.javastro.vodsl                   2022-02..2026-11 0.4.11               |..........==========|
  R   org.finos.legend.engine              2025-10..2026-11 4.152.3              |.................===|
  R   software.amazon.glue                 2021-06..2026-09 2.0.0                |........===========.|
    + 78 more: org.dominokit, com.datarobot, dev.sixpack, tech.neander, org.finos.legend.sdlc, org.paramixel, dev.getelements.elements.crossfire, com.netgrif, org.plumelib, com.google.tsunami, org.finos.legend.depot, io.github.api-ghost-agent, (+66 more)
io.github.classgraph.vfs  [owned by `io.github.classgraph`; 1 other group(s) shade the name]
  ? * io.github.classgraph                 2026-10..2026-12 6.0.4                |...................=|
  ?   de.redsix                            2026-11..2026-11 1.5.0                |...................=|
org.springdoc.openapi.ai.common  [owned by `org.springdoc`; 1 other group(s) shade the name]
  ? * org.springdoc                        2026-04..2026-12 3.3.1                |..................==|
  ?   io.github.vpelikh                    2026-06..2026-08 5.1.0                |..................=.|
org.springdoc.openapi.common  [owned by `org.springdoc`; 2 other group(s) shade the name]
  A * org.springdoc                        2020-12..2026-12 3.3.1                |.......=============|
  ?   io.github.vpelikh                    2026-06..2026-08 5.1.0                |..................=.|
  R   io.github.lisi9988                   2025-07..2025-12 2.8.14               |................==..|
org.springdoc.openapi.ui  [owned by `org.springdoc`; 3 other group(s) shade the name]
  A * org.springdoc                        2020-12..2026-12 3.3.1                |.......=============|
  ?   io.github.branislavmalo              2026-08..2026-11 3.2.0-jackson3       |..................==|
  ?   io.github.vpelikh                    2026-06..2026-08 5.1.0                |..................=.|
  R   io.github.lisi9988                   2025-07..2025-12 2.8.14               |................==..|
org.springdoc.openapi.webflux.ai  [owned by `org.springdoc`; 1 other group(s) shade the name]
  ? * org.springdoc                        2026-04..2026-12 3.3.1                |..................==|
  ?   io.github.vpelikh                    2026-06..2026-08 5.1.0                |..................=.|
org.springdoc.openapi.webflux.core  [owned by `org.springdoc`; 2 other group(s) shade the name]
  A * org.springdoc                        2020-12..2026-12 3.3.1                |.......=============|
  ?   io.github.vpelikh                    2026-06..2026-08 5.1.0                |..................=.|
  R   io.github.lisi9988                   2025-08..2025-12 2.8.14               |................==..|
org.springdoc.openapi.webflux.scalar  [owned by `org.springdoc`; 2 other group(s) shade the name]
  A * org.springdoc                        2025-09..2026-12 3.3.1                |.................===|
  ?   io.github.vpelikh                    2026-06..2026-08 5.1.0                |..................=.|
  R   io.github.lisi9988                   2025-12..2025-12 2.8.14               |.................=..|
org.springdoc.openapi.webflux.ui  [owned by `org.springdoc`; 2 other group(s) shade the name]
  A * org.springdoc                        2020-12..2026-12 3.3.1                |.......=============|
  ?   io.github.vpelikh                    2026-06..2026-08 5.1.0                |..................=.|
  R   io.github.lisi9988                   2025-08..2025-12 2.8.14               |................==..|
org.springdoc.openapi.webmvc.ai  [owned by `org.springdoc`; 1 other group(s) shade the name]
  ? * org.springdoc                        2026-04..2026-12 3.3.1                |..................==|
  ?   io.github.vpelikh                    2026-06..2026-08 5.1.0                |..................=.|
org.springdoc.openapi.webmvc.core  [owned by `org.springdoc`; 2 other group(s) shade the name]
  A * org.springdoc                        2020-12..2026-12 3.3.1                |.......=============|
  ?   io.github.vpelikh                    2026-06..2026-08 5.1.0                |..................=.|
  R   io.github.lisi9988                   2025-07..2025-12 2.8.14               |................==..|
org.springdoc.openapi.webmvc.scalar  [owned by `org.springdoc`; 2 other group(s) shade the name]
  A * org.springdoc                        2025-09..2026-12 3.3.1                |.................===|
  ?   io.github.vpelikh                    2026-06..2026-08 5.1.0                |..................=.|
  R   io.github.lisi9988                   2025-12..2025-12 2.8.14               |.................=..|
nl.basjes.parse.useragent  [owned by `nl.basjes.parse.useragent`; 1 other group(s) shade the name]
  ? * nl.basjes.parse.useragent            2021-10..2026-12 8.4.0                |.........===========|
  ?   io.github.deepcitizen                2026-11..2026-11 8.5.0                |...................=|
com.h2database  [owned by `com.h2database`; 5 other group(s) shade the name]
  A * com.h2database                       2019-02..2026-12 2.6.260              |....================|
  ?   com.sparrowwallet                    2026-12..2026-12 2.1.214.1            |...................=|
  ?   io.vidocq.runtime.extensions.module.repackaged 2026-08..2026-12 0.5.0                |..................==|
  R   ai.platon.pulsar                     2026-01..2026-01 1.4.197              |.................=..|
  R   net.xdob.h2db                        2022-06..2023-02 2.1.1                |..........===.......|
  R   org.lucee                            2023-01..2023-01 2.1.214.0001L        |...........=........|
de.agilecoders.wicket.webjars  [owned by `de.agilecoders.wicket.webjars`; 1 other group(s) shade the name]
  ? * de.agilecoders.wicket.webjars        2023-10..2026-12 4.0.17               |.............=======|
  ?   io.github.arieslab                   2026-06..2026-06 2.4.2                |..................=.|
ch.qos.logback.core  [owned by `ch.qos.logback`; 36 other group(s) shade the name]
  A * ch.qos.logback                       2018-01..2026-12 1.6.10               |..==================|
  ?   org.openmicroscopy                   2026-11..2026-11 9.0.0-rc5            |...................=|
  R   com.expediagroup                     2026-04..2026-11 3.6.9                |..................==|
  R   org.ton.ton4j                        2025-11..2026-10 2.2.0                |.................===|
  R   com.effacy.jui                       2024-12..2026-10 0.4.4                |...............=====|
  R   com.deltaproto                       2026-04..2026-09 1.7.0                |..................=.|
    + 31 more: ch.exense.step, de.gematik.test, io.camunda, club.dawdler, com.yetanalytics, net.ladenthin, org.eclipse.hawkbit, io.smallrye.reactive, org.springframework.cloud, com.limemojito.oss.aws, io.spicelabs, org.chenile, (+19 more)
io.opentelemetry.api  [owned by `io.opentelemetry`; 1 other group(s) shade the name]
  ? * io.opentelemetry                     2020-03..2026-12 1.69.1               |......==============|
  ?   io.vidocq.humboldt                   2026-06..2026-12 0.5.0                |..................==|
io.opentelemetry.context  [owned by `io.opentelemetry`; 1 other group(s) shade the name]
  ? * io.opentelemetry                     2020-11..2026-12 1.69.1               |.......=============|
  ?   io.vidocq.humboldt                   2026-06..2026-12 0.5.0                |..................==|
org.neo4j.bolt.connection.routed  [owned by `org.neo4j.bolt`; 0 other group(s) shade the name]
  ? * org.neo4j.bolt                       2025-03..2026-12 12.3.1               |................====|
  ?   org.neo4j.connectors                 2026-06..2026-06 6.0.0-RC01-s_2.13    |..................=.|
io.vertx.web.common  [owned by `io.vertx`; 1 other group(s) shade the name]
  ? * io.vertx                             2020-05..2026-12 5.2.5                |......==============|
  ?   io.quarkus                           2026-09..2026-09 4.0.0.Beta1          |...................=|
io.vertx.core.logging  [owned by `io.vertx`; 1 other group(s) shade the name]
  ? * io.vertx                             2024-11..2026-12 5.2.5                |...............=====|
  ?   io.quarkus                           2026-10..2026-10 4.0.0.Beta2          |...................=|
io.vertx.circuitbreaker  [owned by `io.vertx`; 1 other group(s) shade the name]
  ? * io.vertx                             2020-05..2026-12 4.5.38               |......==============|
  ?   io.github.the-infinite               2026-07..2026-09 1.0.53               |..................=.|
io.vertx.codegen.api  [owned by `io.vertx`; 1 other group(s) shade the name]
  ? * io.vertx                             2024-11..2026-12 5.2.5                |...............=====|
  ?   io.smallrye.reactive                 2026-09..2026-09 4.0.2                |..................=.|
com.qoder.sdk  [owned by `com.qoder.sdk`; 1 other group(s) shade the name]
  ? * com.qoder.sdk                        2026-10..2026-12 0.3.0                |...................=|
  ?   cn.qoder.sdk                         2026-10..2026-12 0.3.0                |...................=|
org.opendaylight.mdsal.dom.api  [owned by `org.opendaylight.mdsal`; 0 other group(s) shade the name]
  ? * org.opendaylight.mdsal               2019-07..2026-12 17.0.3               |.....===============|
  ?   org.opendaylight.netconf             2026-09..2026-09 12.0.1               |...................=|
org.htmlunit  [owned by `org.htmlunit`; 1 other group(s) shade the name]
  ? * org.htmlunit                         2026-05..2026-12 5.10.0               |..................==|
  ?   com.nordstrom.ui-tools               2026-07..2026-07 4.46.0               |..................=.|
org.htmlunit.corejs  [owned by `org.htmlunit`; 1 other group(s) shade the name]
  ? * org.htmlunit                         2026-05..2026-12 5.10.0               |..................==|
  ?   com.nordstrom.ui-tools               2026-10..2026-10 4.51.0               |...................=|
org.opendaylight.yangtools.yang.model.export  [owned by `org.opendaylight.yangtools`; 0 other group(s) shade the name]
  ? * org.opendaylight.yangtools           2019-04..2026-12 16.2.0               |....================|
  ?   org.opendaylight.netconf             2026-08..2026-08 11.0.1               |..................=.|
org.opendaylight.yangtools.rfc6536.model.api  [owned by `org.opendaylight.yangtools`; 0 other group(s) shade the name]
  ? * org.opendaylight.yangtools           2019-04..2026-12 16.2.0               |....================|
  ?   org.opendaylight.netconf             2026-10..2026-10 12.0.2               |...................=|
org.htmlunit.cssparser  [owned by `org.htmlunit`; 2 other group(s) shade the name]
  ? * org.htmlunit                         2026-05..2026-12 5.10.0               |..................==|
  ?   com.nordstrom.ui-tools               2026-09..2026-09 4.48.0               |..................=.|
  ?   org.seleniumhq.selenium              2026-07..2026-07 4.46.0               |..................=.|
org.htmlunit.cyberneko  [owned by `org.htmlunit`; 2 other group(s) shade the name]
  ? * org.htmlunit                         2026-05..2026-12 5.10.0               |..................==|
  ?   com.nordstrom.ui-tools               2026-07..2026-11 4.52.0               |..................==|
  ?   org.seleniumhq.selenium              2026-06..2026-06 4.45.0               |..................=.|
org.htmlunit.csp  [owned by `org.htmlunit`; 1 other group(s) shade the name]
  ? * org.htmlunit                         2026-05..2026-12 5.10.0               |..................==|
  ?   com.nordstrom.ui-tools               2026-12..2026-12 4.54.1               |...................=|
org.htmlunit.websocket.client  [owned by `org.htmlunit`; 1 other group(s) shade the name]
  ? * org.htmlunit                         2026-05..2026-12 5.10.0               |..................==|
  ?   org.wetator                          2026-06..2026-06 5.2.0                |..................=.|
com.github.javaparser.core  [owned by `com.github.javaparser`; 4 other group(s) shade the name]
  A * com.github.javaparser                2017-12..2026-12 3.29.0               |..==================|
  R   org.mvel.javaparser                  2026-02..2026-11 3.25.5-mvel3-2       |.................===|
  ?   org.key-project.proofjava            2026-06..2026-07 3.28.0-K13.6         |..................=.|
  R   org.checkerframework                 2023-09..2026-05 3.28.1               |.............======.|
  R   io.joern                             2022-06..2022-06 3.24.3-SL3           |..........=.........|
com.github.javaparser.symbolsolver.core  [owned by `com.github.javaparser`; 3 other group(s) shade the name]
  A * com.github.javaparser                2018-01..2026-12 3.29.0               |..==================|
  R   org.mvel.javaparser                  2026-02..2026-11 3.25.5-mvel3-2       |.................===|
  ?   org.key-project.proofjava            2026-06..2026-07 3.28.0-K13.6         |..................=.|
  R   io.joern                             2022-06..2022-06 3.24.3-SL3           |..........=.........|
com.github.javaparser.core.serialization  [owned by `com.github.javaparser`; 3 other group(s) shade the name]
  A * com.github.javaparser                2018-11..2026-12 3.29.0               |...=================|
  R   org.mvel.javaparser                  2026-02..2026-11 3.25.5-mvel3-2       |.................===|
  ?   org.key-project.proofjava            2026-06..2026-07 3.28.0-K13.6         |..................=.|
  R   io.joern                             2022-06..2022-06 3.24.3-SL3           |..........=.........|
net.dv8tion.jda  [owned by `net.dv8tion`; 2 other group(s) shade the name]
  A * net.dv8tion                          2021-11..2026-12 6.8.0                |.........===========|
  ?   dev.mineking                         2026-11..2026-11 6.7.0-extension      |...................=|
  R   net.astr4y                           2026-02..2026-05 0.0.4-alpha_DEV      |.................==.|
org.codehaus.plexus.interpolation  [owned by `org.codehaus.plexus`; 2 other group(s) shade the name]
  A * org.codehaus.plexus                  2025-11..2026-12 1.30.2               |.................===|
  ?   org.pipelineframework                2026-10..2026-10 26.10.1              |...................=|
  R   me.chrissw-r1                        2025-11..2025-12 1.2.5                |.................=..|
com.github.jknack.handlebars  [owned by `com.github.jknack`; 3 other group(s) shade the name]
  A * com.github.jknack                    2024-03..2026-12 4.6.1                |..............======|
  ?   org.openidentityplatform.openidm.tools 2026-07..2026-12 7.2.0                |..................==|
  R   org.craftercms                       2026-04..2026-10 4.7.10               |..................==|
  R   me.bechberger                        2026-01..2026-08 0.1.2                |.................==.|
tools.jackson.dataformat.yaml  [owned by `tools.jackson.dataformat`; 2 other group(s) shade the name]
  A * tools.jackson.dataformat             2025-03..2026-12 3.3.1                |................====|
  ?   com.jordansamhi                      2026-10..2026-10 2.0.0                |...................=|
  R   de.fraunhofer.sit.sse.flowdroid      2026-02..2026-02 2.15.1               |.................=..|
tools.jackson.databind  [owned by `tools.jackson.core`; 5 other group(s) shade the name]
  A * tools.jackson.core                   2025-03..2026-12 3.3.1                |................====|
  ?   org.telegram                         2026-11..2026-11 10.4.0               |...................=|
  ?   de.codelix.commandapi                2026-08..2026-08 4.4.0                |..................=.|
  R   com.smartystreets.api                2026-01..2026-07 7.2.0                |.................==.|
  R   software.xdev.mockserver             2026-03..2026-03 2.0.4                |.................=..|
  R   io.github.koinsaari                  2025-11..2025-11 0.1.0                |.................=..|
tools.jackson.core  [owned by `tools.jackson.core`; 29 other group(s) shade the name]
  A * tools.jackson.core                   2025-03..2026-12 3.3.1                |................====|
  ?   org.pragmatica-lite                  2026-08..2026-11 0.7.5                |..................==|
  ?   com.zonzonzon                        2026-09..2026-11 1.1.9                |...................=|
  ?   org.apache.cayenne                   2026-06..2026-10 5.0-RC1              |..................==|
  ?   fish.payara.tools                    2026-06..2026-10 1.0.0-Alpha5         |..................==|
  R   com.erudika                          2025-11..2026-10 1.43.2               |.................===|
    + 25 more: io.github.dfa1.typesafe-java, com.phonepe.sentinel-ai, org.opentripplanner, org.meeuw, org.pragmatica-lite.aether, ru.tinkoff.piapi, software.xdev.mockserver, com.ibm.jsonata4java, com.playtika.reactivefeign, io.github.ignf, media.barney, org.sonarsource.sonarlint.ls, (+13 more)
com.fasterxml.jackson.datatype.joda  [owned by `com.fasterxml.jackson.datatype`; 4 other group(s) shade the name]
  A * com.fasterxml.jackson.datatype       2017-10..2026-12 2.23.1               |.===================|
  R   io.kestra.plugin                     2024-06..2024-08 0.18.1               |..............==....|
  R   org.apache.beam                      2022-05..2023-05 2.48.0               |..........===.......|
  ?   io.siddhi                            2022-11..2023-02 5.1.28               |...........==.......|
  R   com.seeq                             2021-12..2022-08 55.4.9-v202208021422 |.........===........|
com.fasterxml.jackson.datatype.jsonorg  [owned by `com.fasterxml.jackson.datatype`; 2 other group(s) shade the name]
  A * com.fasterxml.jackson.datatype       2017-10..2026-12 2.23.1               |.===================|
  ?   io.github.shroman                    2026-12..2026-12 1.1.0                |...................=|
  R   io.apicurio                          2021-12..2022-04 2.2.3.Final          |.........==.........|
com.fasterxml.jackson.dataformat.cbor  [owned by `com.fasterxml.jackson.dataformat`; 23 other group(s) shade the name]
  A * com.fasterxml.jackson.dataformat     2017-10..2026-12 2.23.1               |.===================|
  R   net.snowflake                        2023-06..2026-12 4.4.7                |............========|
  ?   software.amazon.glue                 2026-10..2026-11 3.0.0                |...................=|
  R   org.apache.dolphinscheduler          2025-03..2026-09 3.4.3                |................===.|
  R   org.eclipse.ditto                    2022-03..2026-08 1.2.3                |..........=========.|
  R   com.amazonaws                        2020-09..2025-12 1.12.797             |.......===========..|
    + 18 more: org.apache.jackrabbit, software.amazon.neptune, org.elasticsearch.plugin, com.hazelcast.jet, org.duracloud, org.alluxio, org.apache.beam, com.liferay.portal, io.kestra.plugin, org.apache.flink, edu.internet2.middleware.grouper, org.apache.pinot, (+6 more)
com.fasterxml.jackson.dataformat.smile  [owned by `com.fasterxml.jackson.dataformat`; 9 other group(s) shade the name]
  A * com.fasterxml.jackson.dataformat     2017-10..2026-12 2.23.1               |.===================|
  ?   org.apache.pinot                     2026-10..2026-12 1.6.1                |...................=|
  ?   io.deephaven                         2026-10..2026-12 41.13                |...................=|
  R   org.opensearch.migrations.snapshots  2026-04..2026-11 0.3.4.2              |..................==|
  R   com.netflix.spectator                2021-10..2025-08 1.8.17               |.........========...|
  R   io.acryl                             2024-01..2025-06 1.1.0.3rc1           |.............====...|
    + 4 more: org.apache.hudi, org.pipservices, com.hazelcast.jet, io.trino
com.fasterxml.jackson.dataformat.toml  [owned by `com.fasterxml.jackson.dataformat`; 7 other group(s) shade the name]
  A * com.fasterxml.jackson.dataformat     2021-04..2026-12 2.23.1               |........============|
  ?   io.github.leasegate                  2026-10..2026-11 0.3                  |...................=|
  R   org.monarchinitiative.vitt           2026-01..2026-01 0.1.0                |.................=..|
  R   com.github.jobservice                2024-02..2024-02 7.0.0-334            |.............=......|
  R   com.github.cafapi.util.flywayinstaller 2024-02..2024-02 2.0.0-184            |.............=......|
  R   com.cefoler.configuration            2022-04..2022-05 1.2.4                |..........=.........|
    + 2 more: dev.madetobuild.typedconfig, com.github.nanodeath
com.github.wnameless.json.base  [owned by `com.github.wnameless.json`; 1 other group(s) shade the name]
  ? * com.github.wnameless.json            2020-06..2026-12 3.2.0                |......==============|
  ?   com.kubling                          2026-11..2026-12 26.7.2               |...................=|
org.eclipse.milo.opcua.sdk.client  [owned by `org.eclipse.milo`; 1 other group(s) shade the name]
  ? * org.eclipse.milo                     2020-01..2026-12 1.2.0                |......==============|
  ?   cn.iocoder.boot                      2026-11..2026-11 1.2.0-RC3-preview-20261123 |...................=|
org.eclipse.milo.opcua.sdk.server  [owned by `org.eclipse.milo`; 1 other group(s) shade the name]
  ? * org.eclipse.milo                     2020-01..2026-12 1.2.0                |......==============|
  ?   cn.iocoder.boot                      2026-11..2026-11 1.2.0-RC3-preview-20261123 |...................=|
org.eclipse.milo.opcua.stack.core  [owned by `org.eclipse.milo`; 1 other group(s) shade the name]
  ? * org.eclipse.milo                     2020-01..2026-12 1.2.0                |......==============|
  ?   cn.iocoder.boot                      2026-11..2026-11 1.2.0-RC3-preview-20261123 |...................=|
org.eclipse.milo.examples.client  [owned by `org.eclipse.milo`; 1 other group(s) shade the name]
  ? * org.eclipse.milo                     2020-01..2026-12 1.2.0                |......==============|
  ?   cn.iocoder.boot                      2026-11..2026-11 1.2.0-RC3-preview-20261123-jdk8 |...................=|
org.eclipse.milo.examples.server  [owned by `org.eclipse.milo`; 1 other group(s) shade the name]
  ? * org.eclipse.milo                     2020-09..2026-12 1.2.0                |.......=============|
  ?   cn.iocoder.boot                      2026-11..2026-11 1.2.0-RC3-preview-20261123 |...................=|
org.eclipse.milo.opcua.sdk.core  [owned by `org.eclipse.milo`; 1 other group(s) shade the name]
  ? * org.eclipse.milo                     2020-01..2026-12 1.2.0                |......==============|
  ?   cn.iocoder.boot                      2026-11..2026-11 1.2.0-RC3-preview-20261123 |...................=|
org.eclipse.milo.opcua.sdk.dtd.core  [owned by `org.eclipse.milo`; 1 other group(s) shade the name]
  ? * org.eclipse.milo                     2025-04..2026-12 1.2.0                |................====|
  ?   cn.iocoder.boot                      2026-11..2026-11 1.2.0-RC3-preview-20261123-jdk8 |...................=|
org.eclipse.milo.opcua.sdk.dtd.manager  [owned by `org.eclipse.milo`; 1 other group(s) shade the name]
  ? * org.eclipse.milo                     2025-04..2026-12 1.2.0                |................====|
  ?   cn.iocoder.boot                      2026-11..2026-11 1.2.0-RC3-preview-20261123-jdk8 |...................=|
org.eclipse.milo.opcua.sdk.dtd.reader  [owned by `org.eclipse.milo`; 1 other group(s) shade the name]
  ? * org.eclipse.milo                     2025-04..2026-12 1.2.0                |................====|
  ?   cn.iocoder.boot                      2026-11..2026-11 1.2.0-RC3-preview-20261123-jdk8 |...................=|
org.eclipse.milo.opcua.stack.encoding.json  [owned by `org.eclipse.milo`; 1 other group(s) shade the name]
  ? * org.eclipse.milo                     2025-04..2026-12 1.2.0                |................====|
  ?   cn.iocoder.boot                      2026-11..2026-11 1.2.0-RC3-preview-20261123-jdk8 |...................=|
org.eclipse.milo.opcua.stack.encoding.xml  [owned by `org.eclipse.milo`; 1 other group(s) shade the name]
  ? * org.eclipse.milo                     2025-04..2026-12 1.2.0                |................====|
  ?   cn.iocoder.boot                      2026-11..2026-11 1.2.0-RC3-preview-20261123-jdk8 |...................=|
org.eclipse.milo.opcua.stack.transport  [owned by `org.eclipse.milo`; 1 other group(s) shade the name]
  ? * org.eclipse.milo                     2025-04..2026-12 1.2.0                |................====|
  ?   cn.iocoder.boot                      2026-11..2026-11 1.2.0-RC3-preview-20261123 |...................=|
com.azure.storage.blob  [owned by `com.azure`; 3 other group(s) shade the name]
  A * com.azure                            2020-06..2026-12 12.37.3              |......==============|
  ?   org.openldes.ldio                    2026-11..2026-11 3.2.2                |...................=|
  R   org.apache.jackrabbit                2026-04..2026-07 2.4.0                |..................=.|
  R   be.vlaanderen.informatievlaanderen.ldes.ldio 2024-12..2024-12 2.12.0               |...............=....|
com.azure.storage.common  [owned by `com.azure`; 2 other group(s) shade the name]
  A * com.azure                            2019-09..2026-12 12.36.3              |.....===============|
  R   org.gaul                             2025-11..2026-07 3.3.0                |.................==.|
  ?   org.tomitribe.s3proxy                2026-06..2026-06 3.0.1                |..................=.|
org.apache.jena.querybuilder  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2020-05..2026-12 6.4.0                |......==============|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.commonsrdf  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2020-05..2026-12 6.4.0                |......==============|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.fuseki.main  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-12..2026-12 6.4.0                |....================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.fuseki.access  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-12..2026-12 6.4.0                |....================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.fuseki.core  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-12..2026-12 6.4.0                |....================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.geosparql  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2019-09..2026-12 6.4.0                |.....===============|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.text  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-06..2026-12 6.4.0                |...=================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.cmds  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-06..2026-12 6.4.0                |...=================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.tdb2  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-06..2026-12 6.4.0                |...=================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.tdb  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-06..2026-12 6.4.0                |...=================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.dboe.storage  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2019-10..2026-12 6.4.0                |.....===============|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.dboe.trans.data  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-12..2026-12 6.4.0                |....================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.dboe.index.test  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-12..2026-12 6.4.0                |....================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.dboe.index  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-12..2026-12 6.4.0                |....================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.dboe.transaction  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-12..2026-12 6.4.0                |....================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.dboe.base  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2020-01..2026-12 6.4.0                |......==============|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.rdfconnection  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-06..2026-12 6.4.0                |...=================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.shex  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2021-09..2026-12 6.4.0                |.........===========|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.shacl  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2019-10..2026-12 6.4.0                |.....===============|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.arq  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-06..2026-12 6.4.0                |...=================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.core  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-06..2026-12 6.4.0                |...=================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.base  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-06..2026-12 6.4.0                |...=================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.iri3986x  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2026-01..2026-12 6.4.0                |.................===|
  ?   be.ugent.idlab.knows                 2026-08..2026-08 1.5.1                |..................=.|
io.smallrye.common.annotation  [owned by `io.smallrye.common`; 5 other group(s) shade the name]
  A * io.smallrye.common                   2022-05..2026-12 2.22.2               |..........==========|
  ?   org.tinystruct                       2026-10..2026-12 1.1.6                |...................=|
  ?   io.smallrye.reactive                 2026-11..2026-12 4.1.2                |...................=|
  R   io.quarkus                           2024-11..2025-07 3.25.0               |...............==...|
  R   dev.ikm.jpms                         2024-01..2024-08 1.8.0-r5             |.............==.....|
  R   ch.nerdin                            2023-03..2023-03 1.0.0-alpha2         |............=.......|
    + 1 more: com.abavilla
org.neo4j.cypherdsl.core  [owned by `org.neo4j`; 0 other group(s) shade the name]
  ? * org.neo4j                            2020-07..2026-12 2026.0.0             |.......=============|
  ?   org.neo4j.connectors                 2026-06..2026-07 6.0.0-s_2.13         |..................=.|
org.neo4j.driver  [owned by `org.neo4j.driver`; 1 other group(s) shade the name]
  A * org.neo4j.driver                     2018-02..2026-12 4.4.28               |..==================|
  ?   org.neo4j.connectors                 2026-10..2026-11 6.2.0-s_2.13         |...................=|
  R   org.geneweaver                       2025-06..2025-08 1.7.11               |................=...|
org.hibernate.orm.community.dialects  [owned by `org.hibernate.orm`; 1 other group(s) shade the name]
  ? * org.hibernate.orm                    2022-05..2026-12 8.0.0.CR3            |..........==========|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
org.hibernate.orm.ucp  [owned by `org.hibernate.orm`; 1 other group(s) shade the name]
  ? * org.hibernate.orm                    2024-03..2026-12 8.0.0.CR3            |..............======|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
org.hibernate.orm.vector  [owned by `org.hibernate.orm`; 1 other group(s) shade the name]
  ? * org.hibernate.orm                    2023-11..2026-12 8.0.0.CR3            |.............=======|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
org.hibernate.orm.ant  [owned by `org.hibernate.orm`; 1 other group(s) shade the name]
  ? * org.hibernate.orm                    2021-10..2026-12 8.0.0.CR3            |.........===========|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
org.hibernate.orm.jfr  [owned by `org.hibernate.orm`; 1 other group(s) shade the name]
  ? * org.hibernate.orm                    2023-11..2026-12 8.0.0.CR3            |.............=======|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
org.seleniumhq.selenium.devtools_latest  [owned by `org.seleniumhq.selenium`; 1 other group(s) shade the name]
  ? * org.seleniumhq.selenium              2026-06..2026-12 4.55.0               |..................==|
  ?   com.github.aquality-automation       2026-10..2026-10 5.0.1                |...................=|
org.seleniumhq.selenium.grid  [owned by `org.seleniumhq.selenium`; 1 other group(s) shade the name]
  ? * org.seleniumhq.selenium              2019-09..2026-12 4.55.0               |.....===============|
  ?   com.infotel.seleniumRobot            2022-09..2022-09 5.0.4                |...........=........|
org.seleniumhq.selenium.api  [owned by `org.seleniumhq.selenium`; 3 other group(s) shade the name]
  A * org.seleniumhq.selenium              2019-09..2026-12 4.55.0               |.....===============|
  ?   com.github.aquality-automation       2026-08..2026-08 7.5.0                |..................=.|
  R   com.github.saikrishna321             2023-12..2024-01 14.0.4               |.............=......|
  R   ru.sbtqa.tag.pagefactory             2022-09..2023-08 21.0.1               |...........===......|
org.flywaydb.core  [owned by `org.flywaydb`; 4 other group(s) shade the name]
  A * org.flywaydb                         2017-12..2026-12 13.14.0              |..==================|
  ?   io.github.wu9007                     2026-08..2026-08 9.9.9                |..................=.|
  R   io.github.coolbeevip                 2023-03..2026-01 9.15.2.5             |............======..|
  R   io.gitee.gbase8s                     2025-01..2025-01 6.5.7                |...............=....|
  A   org.flywaydb.enterprise              2020-04..2022-07 9.0.0                |......=====.........|
  R   io.github.linceln                    2021-07..2021-08 5.0.8                |.........=..........|
    + 1 more: org.flywaydb.pro
jakarta.ws.rs  [owned by `jakarta.ws.rs`; 19 other group(s) shade the name]
  A * jakarta.ws.rs                        2020-02..2026-12 5.0.0-M2             |......==============|
  R   io.github.tblsoft.solr               2025-07..2026-11 4.9                  |................====|
  R   nl.mirila.cli                        2025-11..2026-11 3.22.0               |.................===|
  R   org.jboss.narayana.lra               2024-12..2026-10 2.0.1.Final          |...............=====|
  ?   com.exasol                           2026-06..2026-09 5.7.5                |..................=.|
  R   com.bluecirclesoft.open              2025-09..2026-08 1.11                 |................===.|
    + 14 more: com.inteligr8.activiti, com.affinidi.tdk, me.chrissw-r1, com.biit-solutions, com.github.xeroapi, com.liferay, no.telenor.sdk, org.opengis.cite, com.documents4j, com.github.estuaryoss, com.jcabi, com.datadoghq, (+2 more)
org.mockbukkit.mockbukkit  [owned by `org.mockbukkit.mockbukkit`; 2 other group(s) shade the name]
  A * org.mockbukkit.mockbukkit            2024-11..2026-12 4.134.1              |...............=====|
  ?   com.620cloud.server                  2026-08..2026-11 26.3-52              |..................==|
  R   com.mineplex.studio                  2024-11..2026-02 1.21.11-R0.1-43      |...............===..|
com.sun.istack.runtime  [owned by `com.sun.istack`; 12 other group(s) shade the name]
  A * com.sun.istack                       2018-08..2026-12 4.1.3                |...=================|
  R   com.intuit.quickbooks-online         2025-10..2026-12 6.5.6                |.................===|
  ?   berlin.yuna                          2026-09..2026-12 2026.12.1            |..................==|
  R   com.github.target365                 2026-04..2026-05 1.9.1                |..................=.|
  R   pro.verron.office-stamper            2026-04..2026-04 3.3                  |..................=.|
  R   io.github.hongjinqiu                 2026-02..2026-02 1.0.6                |.................=..|
    + 7 more: io.github.adrianseguraortiz, com.github.bld-commons, org.uma.jmetal, com.ibm.cics, org.uma, org.atlanmod.neoemf, net.haesleinhuepf
org.eclipse.jgit.pgm  [owned by `org.eclipse.jgit`; 1 other group(s) shade the name]
  ? * org.eclipse.jgit                     2017-12..2026-12 8.0.0.202612020050-r |..==================|
  ?   org.openl.jgit                       2022-01..2023-12 6.8.0.202311291450-openl |.........=====......|
io.netty.common  [owned by `io.netty`; 11 other group(s) shade the name]
  A * io.netty                             2017-12..2026-12 4.1.142.Final        |..==================|
  ?   org.apache.tinkerpop                 2026-11..2026-11 4.0.0-beta.4         |...................=|
  R   org.apache.arrow                     2026-03..2026-11 20.0.0               |.................===|
  R   org.frankframework                   2026-04..2026-10 10.2.1               |..................==|
  R   org.opendaylight.netconf             2026-04..2026-10 12.0.2               |..................==|
  ?   io.gravitee.singularitee             2026-08..2026-09 1.6.0                |..................=.|
    + 6 more: io.quarkiverse.roq, com.scylladb, com.github.tonivade, de.codecentric, com.google.cloud, software.amazon.jdbc
io.netty.pkitesting  [owned by `io.netty`; 1 other group(s) shade the name]
  ? * io.netty                             2024-12..2026-12 4.2.22.Final         |...............=====|
  ?   dev.zio                              2026-11..2026-11 3.12.0               |...................=|
org.apache.maven.resolver.spi  [owned by `org.apache.maven.resolver`; 1 other group(s) shade the name]
  ? * org.apache.maven.resolver            2017-06..2026-12 2.0.27               |.===================|
  ?   org.apache.druid                     2026-11..2026-11 39.0.0               |...................=|
  ?   org.jboss.pnc.maven-manipulator      2026-10..2026-10 5.10                 |...................=|
org.apache.maven.resolver  [owned by `org.apache.maven.resolver`; 1 other group(s) shade the name]
  ? * org.apache.maven.resolver            2017-06..2026-12 2.0.27               |.===================|
  ?   com.jcabi                            2026-11..2026-11 0.17.2               |...................=|
org.bouncycastle.lts.prov  [owned by `org.bouncycastle`; 3 other group(s) shade the name]
  A * org.bouncycastle                     2023-06..2026-12 2.73.14              |............========|
  ?   org.apache.seatunnel                 2026-09..2026-11 3.1.0                |..................==|
  R   org.brylex                           2026-05..2026-05 0.2                  |..................=.|
  R   io.kestra.plugin                     2025-06..2025-08 0.24.0               |................=...|
org.eclipse.jetty.server  [owned by `org.eclipse.jetty`; 11 other group(s) shade the name]
  A * org.eclipse.jetty                    2018-11..2026-12 12.1.16              |...=================|
  ?   org.robotframework                   2026-11..2026-11 4.1.3                |...................=|
  R   org.sonatype.nexus.common.components 2026-02..2026-08 3.90.5-01            |.................==.|
  R   com.yahoo.vespa                      2026-03..2026-05 8.683.24             |.................==.|
  R   org.sonatype.nexus.jetty             2025-09..2026-01 3.87.2-01            |.................=..|
  R   ch.exense.step                       2024-01..2025-10 3.28.4               |.............=====..|
    + 6 more: nl.goodbytes.xmpp.xep, io.github.nilwurtz, com.unblu.tools, io.nosqlbench, com.jnngl, de.acosix.alfresco.transform
org.eclipse.jetty.xml  [owned by `org.eclipse.jetty`; 1 other group(s) shade the name]
  ? * org.eclipse.jetty                    2018-11..2026-12 12.1.16              |...=================|
  ?   org.apache.tika                      2026-10..2026-10 3.3.3                |...................=|
org.eclipse.jetty.client  [owned by `org.eclipse.jetty`; 2 other group(s) shade the name]
  A * org.eclipse.jetty                    2018-11..2026-12 12.1.16              |...=================|
  ?   ch.exense.step                       2026-06..2026-07 3.30.1               |..................=.|
  R   org.exploit                          2024-10..2026-04 1.0.9                |...............====.|
org.eclipse.jetty.security  [owned by `org.eclipse.jetty`; 4 other group(s) shade the name]
  A * org.eclipse.jetty                    2018-11..2026-12 12.1.16              |...=================|
  ?   io.debezium                          2026-07..2026-11 3.7.1.Final          |..................==|
  R   org.sonatype.nexus.common.components 2026-02..2026-09 3.95.4-01            |.................==.|
  ?   ch.exense.step                       2026-06..2026-07 3.30.1               |..................=.|
  R   org.sonatype.nexus.jetty             2025-09..2026-01 3.87.2-01            |.................=..|
org.eclipse.jetty.http2.common  [owned by `org.eclipse.jetty.http2`; 1 other group(s) shade the name]
  ? * org.eclipse.jetty.http2              2018-11..2026-12 12.1.16              |...=================|
  ?   com.yahoo.vespa                      2026-10..2026-10 8.763.13             |...................=|
org.eclipse.jetty.compression.gzip  [owned by `org.eclipse.jetty.compression`; 1 other group(s) shade the name]
  ? * org.eclipse.jetty.compression        2024-12..2026-12 12.1.16              |...............=====|
  ?   ch.exense.step                       2026-08..2026-08 3.30.3               |..................=.|
io.github.humbleui.skija.android.arm64  [owned by `io.github.humbleui`; 1 other group(s) shade the name]
  ? * io.github.humbleui                   2026-01..2026-12 0.145.0              |.................===|
  ?   com.behemiron.engine                 2026-06..2026-06 0.143.17             |..................=.|
io.github.humbleui.skija.android.x64  [owned by `io.github.humbleui`; 1 other group(s) shade the name]
  ? * io.github.humbleui                   2026-01..2026-12 0.145.0              |.................===|
  ?   com.behemiron.engine                 2026-06..2026-06 0.143.17             |..................=.|
io.github.humbleui.skija.linux.arm64  [owned by `io.github.humbleui`; 1 other group(s) shade the name]
  ? * io.github.humbleui                   2025-11..2026-12 0.145.0              |.................===|
  ?   com.behemiron.engine                 2026-06..2026-06 0.143.17             |..................=.|
io.github.humbleui.skija.linux.x64  [owned by `io.github.humbleui`; 1 other group(s) shade the name]
  ? * io.github.humbleui                   2022-12..2026-12 0.145.0              |...........=========|
  ?   com.behemiron.engine                 2026-06..2026-06 0.143.17             |..................=.|
io.github.humbleui.skija.windows.arm64  [owned by `io.github.humbleui`; 1 other group(s) shade the name]
  ? * io.github.humbleui                   2026-05..2026-12 0.145.0              |..................==|
  ?   com.behemiron.engine                 2026-06..2026-06 0.143.17             |..................=.|
io.github.humbleui.skija.windows.x64  [owned by `io.github.humbleui`; 1 other group(s) shade the name]
  ? * io.github.humbleui                   2022-12..2026-12 0.145.0              |...........=========|
  ?   com.behemiron.engine                 2026-06..2026-06 0.143.17             |..................=.|
com.clickhouse.jdbc  [owned by `com.clickhouse`; 4 other group(s) shade the name]
  A * com.clickhouse                       2021-12..2026-12 0.11.3               |.........===========|
  ?   io.github.tridog                     2026-07..2026-07 0.7.3-2              |..................=.|
  R   org.apache.seatunnel                 2023-10..2024-10 1.0.2                |.............===....|
  R   io.kestra.plugin                     2022-04..2023-03 0.6.1                |..........===.......|
  R   ru.yandex.clickhouse                 2021-12..2021-12 0.3.2                |.........=..........|
org.junit.jupiter.engine  [owned by `org.junit.jupiter`; 10 other group(s) shade the name]
  A * org.junit.jupiter                    2017-07..2026-11 5.14.5               |.===================|
  ?   io.github.rpost                      2026-07..2026-07 6.0.0-M2             |..................=.|
  R   org.apache.tika                      2024-07..2026-06 4.0.0-beta-1         |..............=====.|
  R   com.janeluo                          2026-04..2026-04 1.0.0                |..................=.|
  R   org.eclipse.pass                     2023-06..2024-01 1.3.0                |............==......|
  R   com.quantego                         2023-11..2023-11 0.6.5                |.............=......|
    + 6 more: com.salesforce.kafka.test, com.trendyol, org.caseine, org.eclipse.rdf4j, com.github.jnr, org.junit.platform
org.apache.logging.log4j.slf4j.impl  [owned by `org.apache.logging.log4j`; 3 other group(s) shade the name]
  A * org.apache.logging.log4j             2017-11..2026-11 2.25.6               |..==================|
  ?   io.github.basilapi                   2026-11..2026-11 1.0.0                |...................=|
  R   sk.annotation.projects.signito       2025-09..2025-10 1.14.0               |.................=..|
  R   org.foundationdb                     2025-02..2025-09 4.6.5.0              |...............===..|
org.graalvm.truffle.runtime  [owned by `org.graalvm.truffle`; 1 other group(s) shade the name]
  ? * org.graalvm.truffle                  2023-09..2026-11 25.6.5.1             |.............=======|
  ?   org.kendar.llm                       2026-11..2026-11 1.1.0-jllm           |...................=|
org.graalvm.shadowed.xz  [owned by `org.graalvm.shadowed`; 1 other group(s) shade the name]
  ? * org.graalvm.shadowed                 2024-03..2026-11 25.6.5.1             |..............======|
  ?   io.github.sfali23                    2026-10..2026-10 0.6.0                |...................=|
org.locationtech.proj4j  [owned by `org.locationtech.proj4j`; 1 other group(s) shade the name]
  ? * org.locationtech.proj4j              2026-06..2026-11 1.5.0                |..................==|
  ?   io.github.emilevictor.neoproj4j      2026-08..2026-08 2.3.0                |..................=.|
org.locationtech.proj4j.epsg  [owned by `org.locationtech.proj4j`; 1 other group(s) shade the name]
  ? * org.locationtech.proj4j              2026-06..2026-11 1.5.0                |..................==|
  ?   io.github.emilevictor.neoproj4j      2026-08..2026-08 2.3.0                |..................=.|
org.locationtech.proj4j.geoapi  [owned by `org.locationtech.proj4j`; 1 other group(s) shade the name]
  ? * org.locationtech.proj4j              2026-05..2026-11 1.5.0                |..................==|
  ?   io.github.emilevictor.neoproj4j      2026-08..2026-08 2.3.0                |..................=.|
org.apache.arrow.flight.core  [owned by `org.apache.arrow`; 1 other group(s) shade the name]
  ? * org.apache.arrow                     2024-04..2026-11 20.0.0               |..............======|
  ?   io.mishmash.stacks.patches           2026-03..2026-11 19.0.0-mmio.1.4      |.................===|
org.apache.arrow.vector  [owned by `org.apache.arrow`; 3 other group(s) shade the name]
  A * org.apache.arrow                     2024-04..2026-11 20.0.0               |..............======|
  ?   io.mishmash.stacks.patches           2026-03..2026-11 19.0.0-mmio.1.4      |.................===|
  ?   io.indextables                       2026-07..2026-07 0.6.0-rc2_spark_4.1.2 |..................=.|
  A   org.apache.pinot                     2025-09..2025-09 1.4.0                |.................=..|
  R   com.salesforce.datacloud             2025-05..2025-08 0.34.0               |................=...|
org.apache.arrow.memory.unsafe  [owned by `org.apache.arrow`; 1 other group(s) shade the name]
  ? * org.apache.arrow                     2024-04..2026-11 20.0.0               |..............======|
  ?   io.mishmash.stacks.patches           2026-03..2026-11 19.0.0-mmio.1.4      |.................===|
org.apache.arrow.memory.core  [owned by `org.apache.arrow`; 1 other group(s) shade the name]
  ? * org.apache.arrow                     2024-04..2026-11 20.0.0               |..............======|
  ?   io.mishmash.stacks.patches           2026-03..2026-11 19.0.0-mmio.1.4      |.................===|
org.apache.arrow.format  [owned by `org.apache.arrow`; 1 other group(s) shade the name]
  ? * org.apache.arrow                     2024-04..2026-11 20.0.0               |..............======|
  ?   io.mishmash.stacks.patches           2026-03..2026-11 19.0.0-mmio.1.4      |.................===|
com.microsoft.onnxruntime  [owned by `com.microsoft.onnxruntime`; 1 other group(s) shade the name]
  ? * com.microsoft.onnxruntime            2020-06..2026-11 1.32.0               |......==============|
  ?   io.github.eduramiba                  2026-06..2026-06 1.26.0               |..................=.|
dev.tamboui.toolkit  [owned by `dev.tamboui`; 2 other group(s) shade the name]
  ? * dev.tamboui                          2026-02..2026-11 0.7.0                |.................===|
  ?   dev.jbang                            2026-07..2026-10 0.143.0              |..................==|
  ?   com.steeplesoft                      2026-08..2026-08 1.0.0                |..................=.|
dev.tamboui.widgets  [owned by `dev.tamboui`; 1 other group(s) shade the name]
  ? * dev.tamboui                          2026-02..2026-11 0.7.0                |.................===|
  ?   com.github.jlangch                   2026-06..2026-10 1.13.14              |..................==|
com.apollographql.apollo.tooling  [owned by `com.apollographql.apollo`; 1 other group(s) shade the name]
  ? * com.apollographql.apollo             2024-07..2026-10 4.4.4                |..............======|
  ?   no.beint.apollo                      2026-09..2026-09 5.1.0-beint.2        |..................=.|
com.apollographql.apollo.runtime  [owned by `com.apollographql.apollo`; 1 other group(s) shade the name]
  ? * com.apollographql.apollo             2024-07..2026-10 4.4.4                |..............======|
  ?   no.beint.apollo                      2026-09..2026-09 5.1.0-beint.2        |..................=.|
com.apollographql.apollo.cache.normalized.api  [owned by `com.apollographql.apollo`; 1 other group(s) shade the name]
  ? * com.apollographql.apollo             2024-07..2026-10 4.4.4                |..............======|
  ?   no.beint.apollo                      2026-09..2026-09 5.1.0-beint.2        |..................=.|
com.apollographql.apollo.mpp  [owned by `com.apollographql.apollo`; 1 other group(s) shade the name]
  ? * com.apollographql.apollo             2024-07..2026-10 4.4.4                |..............======|
  ?   no.beint.apollo                      2026-09..2026-09 5.1.0-beint.2        |..................=.|
com.apollographql.apollo.gradle  [owned by `com.apollographql.apollo`; 1 other group(s) shade the name]
  ? * com.apollographql.apollo             2024-07..2026-10 4.4.4                |..............======|
  ?   no.beint.apollo                      2026-09..2026-09 5.1.0-beint.2        |..................=.|
com.apollographql.apollo.ast  [owned by `com.apollographql.apollo`; 1 other group(s) shade the name]
  ? * com.apollographql.apollo             2024-07..2026-10 4.4.4                |..............======|
  ?   no.beint.apollo                      2026-09..2026-09 5.1.0-beint.2        |..................=.|
com.apollographql.apollo.compiler  [owned by `com.apollographql.apollo`; 1 other group(s) shade the name]
  ? * com.apollographql.apollo             2024-07..2026-10 4.4.4                |..............======|
  ?   no.beint.apollo                      2026-09..2026-09 5.1.0-beint.2        |..................=.|
com.apollographql.apollo.api  [owned by `com.apollographql.apollo`; 1 other group(s) shade the name]
  ? * com.apollographql.apollo             2024-07..2026-10 4.4.4                |..............======|
  ?   no.beint.apollo                      2026-09..2026-09 5.1.0-beint.2        |..................=.|
com.apollographql.apollo.annotations  [owned by `com.apollographql.apollo`; 1 other group(s) shade the name]
  ? * com.apollographql.apollo             2024-07..2026-10 4.4.4                |..............======|
  ?   no.beint.apollo                      2026-09..2026-09 5.1.0-beint.2        |..................=.|
com.aayushatharva.brotli4j  [owned by `com.aayushatharva.brotli4j`; 2 other group(s) shade the name]
  A * com.aayushatharva.brotli4j           2022-12..2026-10 1.24.0               |...........=========|
  ?   net.sourceforge.plantuml             2026-06..2026-06 1.2026.6             |..................=.|
  R   org.apache.orc                       2024-11..2026-01 2.1.4                |...............===..|
org.hibernate.orm.enhance.maven.plugin  [owned by `org.hibernate.orm.tooling`; 1 other group(s) shade the name]
  ? * org.hibernate.orm.tooling            2022-05..2026-10 6.6.59.Final         |..........==========|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
org.tinylog.api.slf4j  [owned by `org.tinylog`; 1 other group(s) shade the name]
  ? * org.tinylog                          2019-07..2026-10 2.8.1                |.....===============|
  ?   io.github.ynverxe                    2025-05..2025-05 1.0.0-indev          |................=...|
org.tinylog.impl  [owned by `org.tinylog`; 1 other group(s) shade the name]
  ? * org.tinylog                          2019-07..2026-10 2.8.1                |.....===============|
  ?   cn.enaium.cafully                    2023-02..2023-03 1.1.1                |............=.......|
com.apollographql.apollo.gradle.tasks  [owned by `com.apollographql.apollo`; 1 other group(s) shade the name]
  ? * com.apollographql.apollo             2025-06..2026-09 5.2.0                |................===.|
  ?   no.beint.apollo                      2026-09..2026-09 5.1.0-beint.2        |..................=.|
io.vavr.test  [owned by `io.vavr`; 1 other group(s) shade the name]
  ? * io.vavr                              2017-11..2026-09 1.0.0                |..=================.|
  ?   com.guizmaii                         2026-09..2026-09 1.0.1                |..................=.|
org.mavai.punit.examples  [owned by `org.mavai`; 1 other group(s) shade the name]
  ? * org.mavai                            2026-05..2026-09 0.8.0                |..................=.|
  ?   org.javai                            2026-05..2026-05 0.6.99               |..................=.|
io.github.pdvrieze.testutil  [owned by `io.github.pdvrieze.xmlutil`; 0 other group(s) shade the name]
  ? * io.github.pdvrieze.xmlutil           2025-07..2026-08 1.0.2.1              |................===.|
  ?   io.github.pdvrieze                   2026-06..2026-06 1.0.0-rc3            |..................=.|
org.bytedeco.pytorch.linux.x86_64.gpu  [owned by `org.bytedeco`; 1 other group(s) shade the name]
  ? * org.bytedeco                         2021-08..2026-08 2.13.0-1.5.14        |.........==========.|
  ?   io.github.mullerhai                  2026-08..2026-08 2.13.0-1.5.14-beta-08.01 |..................=.|
org.bytedeco.tensorrt.linux.arm64  [owned by `org.bytedeco`; 1 other group(s) shade the name]
  ? * org.bytedeco                         2021-07..2026-08 11.2-1.5.14          |.........==========.|
  ?   io.github.mullerhai                  2026-08..2026-08 11.1-1.5.14-beta-08  |..................=.|
org.bytedeco.tensorrt.linux.x86_64  [owned by `org.bytedeco`; 1 other group(s) shade the name]
  ? * org.bytedeco                         2019-04..2026-08 11.2-1.5.14          |....===============.|
  ?   io.github.mullerhai                  2026-08..2026-08 11.1-1.5.14-beta-08  |..................=.|
org.bytedeco.tensorrt.platform  [owned by `org.bytedeco`; 1 other group(s) shade the name]
  ? * org.bytedeco                         2019-04..2026-08 11.2-1.5.14          |....===============.|
  ?   io.github.mullerhai                  2026-08..2026-08 11.1-1.5.14-beta-08  |..................=.|
org.bytedeco.tensorrt.windows.x86_64  [owned by `org.bytedeco`; 1 other group(s) shade the name]
  ? * org.bytedeco                         2020-04..2026-08 11.2-1.5.14          |......=============.|
  ?   io.github.mullerhai                  2026-08..2026-08 11.1-1.5.14-beta-08  |..................=.|
org.bytedeco.tritonserver.linux.x86_64  [owned by `org.bytedeco`; 1 other group(s) shade the name]
  ? * org.bytedeco                         2022-02..2026-08 2.71.0-1.5.14        |..........=========.|
  ?   io.github.mullerhai                  2026-08..2026-08 2.70.0-1.5.14-beta-08 |..................=.|
org.bytedeco.tritonserver.platform  [owned by `org.bytedeco`; 1 other group(s) shade the name]
  ? * org.bytedeco                         2022-02..2026-08 2.71.0-1.5.14        |..........=========.|
  ?   io.github.mullerhai                  2026-08..2026-08 2.70.0-1.5.14-beta-08 |..................=.|
org.bytedeco.cuda.redist.cudnn.linux.arm64  [owned by `org.bytedeco`; 1 other group(s) shade the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-08..2026-08 13.3-9.24-1.5.14-beta-08 |..................=.|
org.bytedeco.cuda.platform.redist.cudnn  [owned by `org.bytedeco`; 1 other group(s) shade the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-07..2026-08 13.3-9.24-1.5.14-beta-08 |..................=.|
org.bytedeco.cuda.platform.redist.cusolver  [owned by `org.bytedeco`; 1 other group(s) shade the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-07..2026-08 13.3-9.24-1.5.14-beta-08 |..................=.|
org.bytedeco.cuda.redist.cusolver.linux.arm64  [owned by `org.bytedeco`; 1 other group(s) shade the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-08..2026-08 13.3-9.24-1.5.14-beta-08 |..................=.|
org.bytedeco.cuda.platform.redist.cublas  [owned by `org.bytedeco`; 1 other group(s) shade the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-07..2026-08 13.3-9.24-1.5.14-beta-08 |..................=.|
org.bytedeco.cuda.redist.cublas.linux.arm64  [owned by `org.bytedeco`; 1 other group(s) shade the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-08..2026-08 13.3-9.24-1.5.14-beta-08 |..................=.|
org.bytedeco.cuda.platform.redist.npp  [owned by `org.bytedeco`; 1 other group(s) shade the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-07..2026-08 13.3-9.24-1.5.14-beta-08 |..................=.|
org.bytedeco.cuda.redist.npp.linux.arm64  [owned by `org.bytedeco`; 1 other group(s) shade the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-08..2026-08 13.3-9.24-1.5.14-beta-08 |..................=.|
org.bytedeco.cuda.platform.redist.nccl  [owned by `org.bytedeco`; 1 other group(s) shade the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-07..2026-08 13.3-9.24-1.5.14-beta-08 |..................=.|
org.bytedeco.cuda.redist.nccl.linux.arm64  [owned by `org.bytedeco`; 1 other group(s) shade the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-07..2026-08 13.3-9.24-1.5.14-beta-08 |..................=.|
org.bytedeco.cuda.platform.redist.cusparse  [owned by `org.bytedeco`; 1 other group(s) shade the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-07..2026-08 13.3-9.24-1.5.14-beta-08 |..................=.|
org.bytedeco.cuda.redist.cusparse.linux.arm64  [owned by `org.bytedeco`; 1 other group(s) shade the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-08..2026-08 13.3-9.24-1.5.14-beta-08 |..................=.|
org.bytedeco.cuda.platform.redist.nvcomp  [owned by `org.bytedeco`; 1 other group(s) shade the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-07..2026-08 13.3-9.24-1.5.14-beta-08 |..................=.|
org.bytedeco.cuda.redist.nvcomp.linux.arm64  [owned by `org.bytedeco`; 1 other group(s) shade the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-07..2026-08 13.3-9.24-1.5.14-beta-08 |..................=.|
```

## tld-dropped (17)

The dominant owner's groupId with its top-level domain dropped is the module-name prefix.

- The owner's groupId with its first segment (the top-level domain) removed is a prefix of the module name.
- Allow that owner; reject the rest.

```
roaringbitmap  [owned by `org.roaringbitmap` (groupId minus TLD is the module prefix); 3 other group(s) shade the name]
  A * org.roaringbitmap                    2023-09..2026-12 1.8.0                |.............=======|
  R   org.apache.celeborn                  2024-06..2026-08 0.7.0                |..............=====.|
  ?   com.atomgraph.etl.csv                2026-06..2026-07 2.2.1                |..................=.|
  R   org.bitlap                           2023-10..2023-10 1.0.1.0              |.............=......|
koog.agents.additions.jvm  [owned by `ai.koog` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * ai.koog                              2026-05..2026-12 1.5.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
koog.agents.jvm  [owned by `ai.koog` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * ai.koog                              2025-05..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
koog.ktor.jvm  [owned by `ai.koog` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * ai.koog                              2025-08..2026-12 1.5.0-beta           |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
koog.spring.ai.common.jvm  [owned by `ai.koog` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * ai.koog                              2026-04..2026-12 1.5.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
koog.spring.ai.starter.chat.memory.jvm  [owned by `ai.koog` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * ai.koog                              2026-04..2026-12 1.5.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
koog.spring.ai.starter.model.chat.jvm  [owned by `ai.koog` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * ai.koog                              2026-03..2026-12 1.5.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
koog.spring.ai.starter.model.embedding.jvm  [owned by `ai.koog` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * ai.koog                              2026-03..2026-12 1.5.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
koog.spring.ai.starter.vector.store.jvm  [owned by `ai.koog` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * ai.koog                              2026-04..2026-12 1.5.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
koog.spring.ai.v2.common.jvm  [owned by `ai.koog` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * ai.koog                              2026-07..2026-12 1.5.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
koog.spring.ai.v2.starter.chat.memory.jvm  [owned by `ai.koog` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * ai.koog                              2026-07..2026-12 1.5.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
koog.spring.ai.v2.starter.model.chat.jvm  [owned by `ai.koog` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * ai.koog                              2026-07..2026-12 1.5.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
koog.spring.ai.v2.starter.model.embedding.jvm  [owned by `ai.koog` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * ai.koog                              2026-07..2026-12 1.5.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
koog.spring.ai.v2.starter.vector.store.jvm  [owned by `ai.koog` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * ai.koog                              2026-07..2026-12 1.5.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
koog.spring.boot.starter.jvm  [owned by `ai.koog` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * ai.koog                              2025-07..2026-12 1.5.0-beta           |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
r2dbc.postgresql  [owned by `io.r2dbc` (groupId minus TLD is the module prefix); 3 other group(s) shade the name]
  A * io.r2dbc                             2019-11..2022-09 0.8.13.RELEASE       |.....=======........|
  R   org.postgresql                       2021-02..2026-12 1.1.4.RELEASE        |........============|
  ?   com.aliyun                           2026-08..2026-08 1.2.1                |..................=.|
  R   com.yugabyte                         2023-12..2026-04 1.1.0-yb-2           |.............======.|
osgi.core  [owned by `org.osgi` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * org.osgi                             2020-12..2020-12 8.0.0                |.......=............|
  A   org.apache.karaf                     2022-04..2025-01 4.4.7                |..........======....|
  A   org.apache.felix.atomos              2021-02..2021-02 8.0.0                |........=...........|
```

## two-segments (70)

The dominant owner's groupId with its first two segments dropped is the module-name prefix.

- The owner's groupId with its first two segments removed is a prefix of the module name.
- Allow that owner; reject the rest.

| count | current owner | new owner(s) |
|---:|---|---|
| 2 | `love.forte.simbot.logger` | `love.forte.simbot.logger, love.forte.simbot` |
| 1 | `com.ibm.zertjsse` | `com.ibm.zertjsse, com.ibm.semeru-zjavasecurity` |
| 1 | `com.telenav.cactus` | `com.telenav.cactus, com.telenav.lexakai` |

```
simbot.logger  [owned by `love.forte.simbot.logger` (groupId minus two segments is the module prefix); 0 other group(s) shade the name]
  ? * love.forte.simbot.logger             2024-01..2026-12 5.0.0-Alpha4         |.............=======|
  ?   love.forte.simbot                    2026-06..2026-10 5.0.0-Alpha2         |..................==|
simbot.logger.slf4j2impl  [owned by `love.forte.simbot.logger` (groupId minus two segments is the module prefix); 0 other group(s) shade the name]
  ? * love.forte.simbot.logger             2024-01..2026-12 5.0.0-Alpha4         |.............=======|
  ?   love.forte.simbot                    2026-06..2026-10 5.0.0-Alpha2         |..................==|
glide.api  [owned by `software.amazon.glide` (groupId minus two segments is the module prefix); 2 other group(s) shade the name]
  ? * software.amazon.glide                2024-06..2024-06 0.4.3                |..............=.....|
  ?   io.valkey                            2024-07..2026-12 2.1.5-rc1            |..............======|
  ?   io.github.gumpacg                    2024-08..2024-08 0.1.0                |...............=....|
zertjsse  [owned by `com.ibm.zertjsse` (groupId minus two segments is the module prefix); 0 other group(s) shade the name]
  ? * com.ibm.zertjsse                     2026-05..2026-12 11.0.33.0            |..................==|
  ?   com.ibm.semeru-zjavasecurity         2026-05..2026-12 17.0.21.0            |..................==|
jackson.datatype.pcollections  [owned by `com.fasterxml.jackson.datatype` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * com.fasterxml.jackson.datatype       2019-07..2026-12 2.23.1               |.....===============|
  ?   tools.jackson.datatype               2025-03..2026-12 3.3.1                |................====|
dagger  [owned by `com.google.dagger` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * com.google.dagger                    2021-06..2026-12 2.61                 |........============|
  ?   io.github.licy5352.dagger            2022-02..2026-03 2.55-kim-rc1         |..........========..|
  ?   me.gulya.dagger                      2025-08..2025-08 2.56.2-workaround10  |................=...|
  ?   io.github.jbock-java                 2021-10..2022-03 2.41.2               |.........==.........|
tuweni.bytes  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.consensys.tuweni                  2025-02..2026-08 2.8.0                |...............====.|
  ?   io.consensys.protocols               2025-02..2025-02 2.6.0                |...............=....|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.concurrent  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.consensys.tuweni                  2025-02..2026-08 2.8.0                |...............====.|
  ?   io.consensys.protocols               2025-02..2025-02 2.6.0                |...............=....|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.concurrent_coroutines  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.consensys.tuweni                  2025-02..2026-08 2.8.0                |...............====.|
  ?   io.consensys.protocols               2025-02..2025-02 2.6.0                |...............=....|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.config  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.consensys.tuweni                  2025-02..2026-08 2.8.0                |...............====.|
  ?   io.consensys.protocols               2025-02..2025-02 2.6.0                |...............=....|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.crypto  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.consensys.tuweni                  2025-02..2026-08 2.8.0                |...............====.|
  ?   io.consensys.protocols               2025-02..2025-02 2.6.0                |...............=....|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.devp2p  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.consensys.tuweni                  2025-02..2026-08 2.8.0                |...............====.|
  ?   io.consensys.protocols               2025-02..2025-02 2.6.0                |...............=....|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.io  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.consensys.tuweni                  2025-02..2026-08 2.8.0                |...............====.|
  ?   io.consensys.protocols               2025-02..2025-02 2.6.0                |...............=....|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.junit  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.consensys.tuweni                  2025-02..2026-08 2.8.0                |...............====.|
  ?   io.consensys.protocols               2025-02..2025-02 2.6.0                |...............=....|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.kademlia  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.consensys.tuweni                  2025-02..2026-08 2.8.0                |...............====.|
  ?   io.consensys.protocols               2025-02..2025-02 2.6.0                |...............=....|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.net  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.consensys.tuweni                  2025-02..2026-08 2.8.0                |...............====.|
  ?   io.consensys.protocols               2025-02..2025-02 2.6.0                |...............=....|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.rlp  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.consensys.tuweni                  2025-02..2026-08 2.8.0                |...............====.|
  ?   io.consensys.protocols               2025-02..2025-02 2.6.0                |...............=....|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.ssz  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.consensys.tuweni                  2025-02..2026-08 2.8.0                |...............====.|
  ?   io.consensys.protocols               2025-02..2025-02 2.6.0                |...............=....|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.toml  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.consensys.tuweni                  2025-02..2026-08 2.8.0                |...............====.|
  ?   io.consensys.protocols               2025-02..2025-02 2.6.0                |...............=....|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.units  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.consensys.tuweni                  2025-02..2026-08 2.8.0                |...............====.|
  ?   io.consensys.protocols               2025-02..2025-02 2.6.0                |...............=....|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
mosaic.animation  [owned by `com.jakewharton.mosaic` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * com.jakewharton.mosaic               2025-08..2025-08 0.18.0               |................=...|
  ?   ee.schimke.composeai.mosaic          2026-05..2026-05 0.18.0-1             |..................=.|
mosaic.runtime  [owned by `com.jakewharton.mosaic` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * com.jakewharton.mosaic               2025-08..2025-08 0.18.0               |................=...|
  ?   ee.schimke.composeai.mosaic          2026-05..2026-05 0.18.0-1             |..................=.|
mosaic.tty  [owned by `com.jakewharton.mosaic` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * com.jakewharton.mosaic               2025-08..2025-08 0.18.0               |................=...|
  ?   ee.schimke.composeai.mosaic          2026-05..2026-05 0.18.0-1             |..................=.|
mosaic.terminal  [owned by `com.jakewharton.mosaic` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * com.jakewharton.mosaic               2025-08..2025-08 0.18.0               |................=...|
  ?   ee.schimke.composeai.mosaic          2026-05..2026-05 0.18.0-1             |..................=.|
mosaic.testing  [owned by `com.jakewharton.mosaic` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * com.jakewharton.mosaic               2025-08..2025-08 0.18.0               |................=...|
  ?   ee.schimke.composeai.mosaic          2026-05..2026-05 0.18.0-1             |..................=.|
mosaic.tty.terminal  [owned by `com.jakewharton.mosaic` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * com.jakewharton.mosaic               2025-08..2025-08 0.18.0               |................=...|
  ?   ee.schimke.composeai.mosaic          2026-05..2026-05 0.18.0-1             |..................=.|
tucache.core  [owned by `co.tunan.tucache` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * co.tunan.tucache                     2024-02..2024-02 1.0.4.RELEASE        |.............==.....|
  ?   io.github.tri5m                      2024-12..2026-04 1.0.6                |...............====.|
tucache.spring.boot.autoconfigure  [owned by `co.tunan.tucache` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * co.tunan.tucache                     2024-02..2024-02 1.0.4.RELEASE        |.............==.....|
  ?   io.github.tri5m                      2024-12..2026-04 1.0.6                |...............====.|
tucache.spring.boot.starter  [owned by `co.tunan.tucache` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * co.tunan.tucache                     2024-02..2024-02 1.0.4.RELEASE        |.............==.....|
  ?   io.github.tri5m                      2024-12..2026-04 1.0.6                |...............====.|
afterburner.fx  [owned by `com.dlsc.afterburner` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * com.dlsc.afterburner                 2019-10..2023-07 2.3.0                |.....========.......|
  ?   org.jabref                           2023-09..2023-09 2.0.0                |.............=......|
tuweni.wallet  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.scuttlebutt_rpc  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.scuttlebutt_handshake  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.scuttlebutt_discovery  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.scuttlebutt_client_lib  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.scuttlebutt  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.rlpx  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.pow  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.plumtree  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.peer_repository  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.metrics  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.merkle_trie  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.les  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.kv  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.jsonrpc_app  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.jsonrpc  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.hobbits_relayer  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.hobbits  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.gossip  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.genesis  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.evm_dsl  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-09..2022-11 2.3.1                |...........=........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.evm  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.ethstats  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.eth_repository  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.eth_precompiles  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-09..2022-11 2.3.1                |...........=........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.eth_faucet  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.eth_crawler  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.eth_client_ui  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.eth_client_app  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.eth_client  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.eth_blockprocessor  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-09..2022-11 2.3.1                |...........=........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.eth  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.dns_discovery  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.devp2p_proxy  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.devp2p_eth  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.app_commons  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
cactus.maven.xml  [owned by `com.telenav.cactus` (groupId minus two segments is the module prefix); 0 other group(s) shade the name]
  ? * com.telenav.cactus                   2022-06..2022-11 1.5.49               |..........==........|
  ?   com.telenav.lexakai                  2022-09..2022-10 1.0.13               |...........=........|
telegram4j.tl.api  [owned by `io.github.telegram4j` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * io.github.telegram4j                 2022-02..2022-02 0.1.0                |..........=.........|
  ?   com.telegram4j                       2022-09..2022-09 0.1.1                |...........=........|
telegram4j.tl  [owned by `io.github.telegram4j` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * io.github.telegram4j                 2022-02..2022-02 0.1.0                |..........=.........|
  ?   com.telegram4j                       2022-09..2022-09 0.1.1                |...........=........|
stasgora.observetree  [owned by `io.github.stasgora` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * io.github.stasgora                   2019-04..2019-09 1.0.3                |....==..............|
  ?   dev.sgora                            2019-10..2019-10 1.0.3.1              |.....=..............|
```

## unclassified (369)

Multiple publishers with no natural-namespace owner present: a genuine collision the heuristic cannot settle.

- More than one publisher, and none is a credible owner: no natural-namespace owner is present and the earliest is not the closest groupId.
- Left unresolved - no owners.tsv is written - for a later hand decision.

_Showing the 200 most recently active of 369. For the full list, emit the SetOwners file: `-Djenesis.crawler.drift.emit=unclassified`._

```
uk.co.spudsoft.birt.emitters.excel  [no clear owner; `io.github.reporting-solutions` is earliest and most recent]
  ? * io.github.reporting-solutions        2019-05..2026-12 4.27.0               |....================|
  ?   org.eclipse.birt                     2022-05..2026-12 4.26.0               |..........==========|
io.github.bucket4j.coherence  [no clear owner; `com.github.vladimir-bukhtoyarov` is earliest and most recent]
  ? * com.github.vladimir-bukhtoyarov      2019-11..2024-04 8.0.1                |.....==========.....|
  ?   com.bucket4j                         2022-07..2026-12 8.24.0               |...........=========|
io.github.bucket4j.core  [no clear owner; `com.github.vladimir-bukhtoyarov` is earliest and most recent]
  ? * com.github.vladimir-bukhtoyarov      2019-11..2024-04 8.0.1                |.....==========.....|
  ?   com.bucket4j                         2022-07..2026-12 8.24.0               |...........=========|
io.github.bucket4j.hazelcast  [no clear owner; `com.github.vladimir-bukhtoyarov` is earliest and most recent]
  ? * com.github.vladimir-bukhtoyarov      2019-11..2024-04 8.0.1                |.....==========.....|
  ?   com.bucket4j                         2022-07..2026-12 8.24.0               |...........=========|
io.github.bucket4j.ignite  [no clear owner; `com.github.vladimir-bukhtoyarov` is earliest and most recent]
  ? * com.github.vladimir-bukhtoyarov      2019-11..2024-04 8.0.1                |.....==========.....|
  ?   com.bucket4j                         2022-07..2026-12 8.24.0               |...........=========|
io.github.bucket4j.jcache  [no clear owner; `com.github.vladimir-bukhtoyarov` is earliest and most recent]
  ? * com.github.vladimir-bukhtoyarov      2019-11..2024-04 8.0.1                |.....==========.....|
  ?   com.bucket4j                         2022-07..2026-12 8.24.0               |...........=========|
io.github.bucket4j.mysql  [no clear owner; `com.github.vladimir-bukhtoyarov` is earliest and most recent]
  ? * com.github.vladimir-bukhtoyarov      2022-03..2024-04 8.0.1                |..........=====.....|
  ?   com.bucket4j                         2022-07..2026-12 8.24.0               |...........=========|
io.github.bucket4j.postgresql  [no clear owner; `com.github.vladimir-bukhtoyarov` is earliest and most recent]
  ? * com.github.vladimir-bukhtoyarov      2022-03..2024-04 8.0.1                |..........=====.....|
  ?   com.bucket4j                         2022-07..2026-12 8.24.0               |...........=========|
io.github.bucket4j.caffeine  [no clear owner; `com.github.vladimir-bukhtoyarov` is earliest and most recent]
  ? * com.github.vladimir-bukhtoyarov      2022-03..2024-04 8.0.1                |..........=====.....|
  ?   com.bucket4j                         2022-07..2026-12 8.24.0               |...........=========|
org.newsclub.net.unix  [no clear owner; `com.kohlschutter.junixsocket` is earliest and most recent]
  ? * com.kohlschutter.junixsocket         2018-12..2026-08 2.11.1               |....===============.|
  ?   com.sbbsystems.flink                 2026-01..2026-12 3.6.0                |.................===|
  ?   net.corda                            2025-09..2026-12 4.13.6               |................====|
  ?   net.blahajcloud                      2026-06..2026-06 1.0                  |..................=.|
  ?   org.jam4s                            2025-10..2026-06 0.7.2-M1             |.................==.|
  ?   io.nosqlbench                        2020-02..2020-03 3.12.47              |......=.............|
    + 1 more: io.engineblock
net.sf.jsqlparser  [no clear owner; `com.github.jsqlparser` is earliest and most recent]
  ? * com.github.jsqlparser                2024-03..2026-09 5.4                  |..............=====.|
  ?   com.manticore-projects.jsqlformatter 2025-12..2026-12 5.4.371              |.................===|
  ?   ca.denisab85                         2026-11..2026-11 5.4.166              |...................=|
  ?   se.alipsa                            2025-12..2025-12 1.2.0                |.................=..|
  ?   ai.starlake                          2024-09..2024-10 1.3.0                |...............=....|
org.apache.commons.codec  [no clear owner; `commons-codec` is earliest and most recent]
  ? * commons-codec                        2017-10..2026-10 1.23.0               |.===================|
  ?   cn.ctyun                             2025-10..2026-12 2.0.3                |.................===|
  ?   software.amazon.awssdk               2024-07..2026-12 2.61.7               |..............======|
  ?   com.alibaba.ververica                2021-06..2026-12 1.20-vvr-11.10.0-1-jdk11 |........============|
  ?   com.liquibase.ext.vaults             2026-06..2026-12 6.0.4                |..................==|
  ?   com.mirakl                           2025-11..2026-12 10.25.0              |.................===|
    + 82 more: com.solacecoe.connectors, io.prophecy, software.amazon.glue, org.apache.tika, org.wso2.orbit.org.opensaml, com.clickhouse.spark, org.operaton.bpm.extension, org.apache.pinot, de.knightsoft-net, io.gitlab.cupofcode, org.apache.jackrabbit, edu.stanford.protege, (+70 more)
prompt.executor.anthropic.client.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.executor.google.client.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-12 1.5.0-beta           |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
prompt.executor.mistralai.client.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-10..2026-12 1.5.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
prompt.executor.ollama.client.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.executor.openai.client.base.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-09..2026-12 1.5.0                |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.executor.openai.client.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.executor.openrouter.client.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.llm.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.model.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.processor.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-12..2026-12 1.5.0                |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.structure.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.tokenizer.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-06..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
rag.base.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-07..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
rag.vector.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-04..2026-12 1.5.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
serialization.core.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-03..2026-12 1.5.0                |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
serialization.jackson.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-03..2026-12 1.5.0                |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
skills.jvm  [no clear owner; `com.kreoh.kroog` is earliest and most recent]
  ? * com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   ai.koog                              2026-08..2026-12 1.5.0-beta           |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
utils.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-09..2026-12 1.5.0                |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
a2a.core.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-10..2026-12 1.5.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
a2a.server.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-10..2026-12 1.5.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
a2a.transport.core.jsonrpc.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-10..2026-12 1.5.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
a2a.transport.server.jsonrpc.http.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-10..2026-12 1.5.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
agents.cli.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-07..2026-12 1.5.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
agents.core.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.ext.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-12 1.5.0-beta           |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
agents.features.a2a.client.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-10..2026-12 1.5.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
agents.features.a2a.server.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-10..2026-12 1.5.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
agents.features.acp.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-12..2026-12 1.5.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
agents.features.chat.history.aws.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-04..2026-12 1.5.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
agents.features.chat.history.jdbc.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-03..2026-12 1.5.0                |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.features.chat.memory.sql.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-03..2026-12 1.5.0                |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.features.event.handler.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.features.longterm.memory.aws.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-05..2026-12 1.5.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
agents.features.longterm.memory.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-03..2026-12 1.5.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
agents.features.memory.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.features.opentelemetry.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-07..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.features.persistence.jdbc.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-03..2026-12 1.5.0                |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.features.snapshot.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-07..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.features.sql.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-09..2026-12 1.5.0                |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.features.tokenizer.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-06..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.features.trace.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.mcp.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-12 1.5.0-beta           |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
agents.mcp.metadata.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-03..2026-12 1.5.0                |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.mcp.server.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-09..2026-12 1.5.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
agents.planner.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-12..2026-12 1.5.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
agents.test.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.tools.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.utils.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
embeddings.base.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
embeddings.llm.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
http.client.core.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-10..2026-12 1.5.0                |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
http.client.java.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-03..2026-12 1.5.0                |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
http.client.ktor.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-10..2026-12 1.5.0                |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
http.client.okhttp.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-03..2026-12 1.5.0                |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
http.client.spring.webclient.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-07..2026-12 1.5.0                |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
koog.bedrock.agentcore.runtime.jvm  [no clear owner; `com.kreoh.kroog` is earliest and most recent]
  ? * com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   ai.koog                              2026-08..2026-12 1.5.0-beta           |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
prompt.cache.files.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.cache.model.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.cache.redis.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-12 1.5.0-beta           |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
prompt.executor.bedrock.client.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-07..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.executor.cached.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.executor.clients.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.executor.dashscope.client.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-10..2026-12 1.5.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
prompt.executor.deepseek.client.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-08..2026-12 1.5.0-beta           |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
prompt.executor.litert.client.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-05..2026-12 1.5.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
prompt.executor.llms.all.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-12 1.5.0-beta           |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
prompt.executor.model.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.markdown.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.xml.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-12 1.5.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-kroog.4        |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
a2a.client.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-10..2026-12 1.5.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
a2a.transport.client.jsonrpc.http.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-10..2026-12 1.5.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
agents.features.a2a.core.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-10..2026-12 1.5.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-12 1.4.0-beta-kroog.4   |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
com.halo.jdbc  [no clear owner; `io.github.wjx20` is earliest and most recent]
  ? * io.github.wjx20                      2026-12..2026-12 2026.12.26           |...................=|
  ?   com.halodbtech                       2026-12..2026-12 1.0.16.1             |...................=|
org.dnsjava  [no clear owner; `dnsjava` is earliest and most recent]
  ? * dnsjava                              2019-05..2026-11 3.7.1                |....================|
  ?   com.alibaba.polardbx                 2025-05..2026-12 2.2.18               |................====|
  ?   io.github.littleproxy                2024-09..2026-12 2.13.0               |...............=====|
  ?   io.jikkou                            2026-05..2026-12 1.1.1                |..................==|
  ?   com.testingbot                       2026-10..2026-12 5.3                  |...................=|
  ?   org.apache.beam                      2025-01..2026-12 2.79.0               |...............=====|
    + 22 more: org.apache.pinot, org.apache.hbase, com.helger.peppol.mcp, io.simpleishard, org.apache.kudu, org.apache.paimon, ai.askamerica, org.apache.fluss, org.apache.knox, org.apache.avro, ai.platon.gora, org.apache.phoenix, (+10 more)
com.jcraft.jsch  [no clear owner; `com.github.mwiede` is earliest and most recent]
  ? * com.github.mwiede                    2021-08..2026-12 2.28.10              |.........===========|
  ?   com.pesitwizard.connector            2026-02..2026-02 1.2.1                |.................=..|
  ?   io.github.luigidemasi                2026-01..2026-01 2.27.7               |.................=..|
  ?   com.opendatadsl                      2025-08..2026-01 1.1.29               |................==..|
  ?   com.testingbot                       2025-08..2025-08 4.3                  |................=...|
  ?   io.kestra.plugin                     2024-04..2025-03 0.20.1               |..............===...|
    + 1 more: com.jcabi
com.querydsl.sql.json  [no clear owner; `io.github.openfeign.querydsl` is earliest and most recent]
  ? * io.github.openfeign.querydsl         2024-08..2026-12 8.0-alpha3           |..............======|
  ?   io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
org.java_websocket  [no clear owner; `org.java-websocket` is earliest and most recent]
  ? * org.java-websocket                   2023-07..2026-12 1.6.1                |............========|
  ?   io.github.cb-jarunmadhesh            2026-04..2026-04 1.0.0                |..................=.|
  ?   io.github.ashwithpoojary98           2026-01..2026-01 1.0.1                |.................=..|
  ?   dev.lolyay                           2025-07..2025-10 5.8.0                |................==..|
  ?   io.kestra.plugin                     2023-09..2025-08 0.24.0               |.............====...|
  ?   org.jetbrains.kotlinx                2025-07..2025-07 0.14.1-506           |................=...|
    + 3 more: io.github.gubaojian, com.taosdata.jdbc, com.enixyu
lombok  [no clear owner; `org.projectlombok` is earliest and most recent]
  ? * org.projectlombok                    2018-05..2026-09 1.18.48              |...================.|
  ?   com.dahuatech.harriet.icc            2026-12..2026-12 1.0.1.5              |...................=|
  ?   com.scanoss                          2023-06..2026-12 0.14.0               |............========|
  ?   net.polyv                            2020-09..2026-12 2.2.11               |.......=============|
  ?   io.inji.certify.sunbirdrc            2026-03..2026-11 1.0.0-rc.1           |..................==|
  ?   io.github.devlibx.easy               2022-12..2026-10 0.0.162              |...........=========|
    + 99 more: io.github.valuya, dev.alllexey, net.dryuf, io.mosip.esignet.plugin.sunbirdrc, org.eclipse.hawkbit, com.huaweicloud.dws, net.wirelabs, cn.fyupeng, io.github.alllexey123, io.mosip.esignet.sunbirdrc, io.mosip.certify.sunbirdrc, io.github.opentelekomcloud, (+87 more)
net.sf.uadetector.core  [no clear owner; `com.jwebmp.jre11` is earliest and most recent]
  ? * com.jwebmp.jre11                     2018-11..2018-12 0.63.0.19            |...==...............|
  ?   com.guicedee.services                2019-11..2026-12 2.8.0                |.....===============|
  ?   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   com.jwebmp.thirdparty                2019-04..2019-08 0.68.0.1             |....==..............|
  ?   com.jwebmp                           2019-01..2019-04 0.66.0.1             |....=...............|
net.sf.uadetector.resources  [no clear owner; `com.jwebmp.jre11` is earliest and most recent]
  ? * com.jwebmp.jre11                     2018-11..2018-12 0.63.0.19            |...==...............|
  ?   com.guicedee.services                2019-11..2026-12 2.8.0                |.....===============|
  ?   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   com.jwebmp.thirdparty                2019-04..2019-08 0.68.0.1             |....==..............|
  ?   com.jwebmp                           2019-01..2019-04 0.66.0.1             |....=...............|
cache.annotations.ri.common  [no clear owner; `com.jwebmp.thirdparty.jcache` is earliest and most recent]
  ? * com.jwebmp.thirdparty.jcache         2019-05..2019-08 0.68.0.1             |....==..............|
  ?   com.guicedee.services                2019-11..2026-12 2.8.0                |.....===============|
  ?   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
cache.annotations.ri.guice  [no clear owner; `com.jwebmp.thirdparty.jcache` is earliest and most recent]
  ? * com.jwebmp.thirdparty.jcache         2019-05..2019-08 0.68.0.1             |....==..............|
  ?   com.guicedee.services                2019-11..2026-12 2.8.0                |.....===============|
  ?   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
cache.api  [no clear owner; `com.jwebmp.thirdparty.jcache` is earliest and most recent]
  ? * com.jwebmp.thirdparty.jcache         2019-05..2019-08 0.68.0.1             |....==..............|
  ?   com.guicedee.services                2019-11..2026-12 2.8.0                |.....===============|
  ?   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
org.apache.commons.beanutils  [no clear owner; `com.guicedee.services` is earliest and most recent]
  ? * com.guicedee.services                2020-06..2026-12 2.8.0                |......==============|
  ?   org.wildfly                          2025-06..2026-12 43.0.0.Beta1         |................====|
  ?   io.github.martinhickson              2026-12..2026-12 36.0.1.12-bravura-12 |...................=|
  ?   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   io.github.stoyank7                   2026-06..2026-06 1.0.2                |..................=.|
  ?   org.jvnet.jaxb                       2025-09..2026-06 2.0.16               |.................==.|
    + 5 more: com.github.bld-commons, kg.apc, com.github.bordertech.wcomponents, commons-beanutils, org.onebusaway
org.apache.commons.fileupload  [no clear owner; `com.jwebmp.jre11` is earliest and most recent]
  ? * com.jwebmp.jre11                     2018-12..2018-12 0.63.0.19            |....=...............|
  ?   com.guicedee.services                2019-11..2026-12 2.8.0                |.....===============|
  ?   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   org.wiremock                         2025-06..2026-04 4.0.0-beta.32        |................===.|
  ?   org.openidentityplatform.openam.agents 2025-11..2026-03 5.0.3                |.................==.|
  ?   commons-fileupload                   2025-06..2025-06 1.6.0                |................=...|
    + 2 more: com.jwebmp.jpms.commons, com.jwebmp
aopalliance  [no clear owner; `com.jwebmp.jre11` is earliest and most recent]
  ? * com.jwebmp.jre11                     2018-12..2018-12 0.63.0.19            |....=...............|
  ?   com.guicedee.services                2019-11..2026-12 2.8.0                |.....===============|
  ?   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   com.jwebmp.thirdparty                2019-04..2019-08 0.68.0.1             |....==..............|
  ?   com.jwebmp                           2019-01..2019-04 0.66.0.1             |....=...............|
com.oracle.truffle.truffle_nfi_panama  [no clear owner; `org.graalvm.truffle` is earliest and most recent]
  ? * org.graalvm.truffle                  2023-09..2026-11 25.6.5.1             |.............=======|
  ?   com.liquibase.ext                    2026-09..2026-12 6.0.4                |...................=|
org.apache.commons.cli  [no clear owner; `commons-cli` is earliest and most recent]
  ? * commons-cli                          2023-10..2025-11 1.11.0               |.............=====..|
  ?   io.github.vdaburon                   2024-01..2026-12 6.0                  |.............=======|
  ?   org.imixs.bpmn                       2025-05..2026-11 1.3.1                |................====|
  ?   com.nanolaba                         2025-07..2026-11 1.3                  |................====|
  ?   io.github.706412584                  2026-01..2026-10 1.5.3                |.................===|
  ?   org.apache.james                     2025-09..2026-09 3.9.1                |.................===|
    + 25 more: com.legsem.legstar, org.apache.meecrowave, org.apktool, org.teavm, com.ericsson.bss.cassandra.ecaudit, io.github.gvergine, com.amazonaws, dev.walgo, org.apache.phoenix.thirdparty, net.thisptr, us.poliscore, com.github.oboehm, (+13 more)
api  [no clear owner; `org.apereo.cas` is earliest and most recent]
  ? * org.apereo.cas                       2018-11..2026-03 7.2.7.1              |...===============..|
  ?   de.fkkaiser                          2026-10..2026-12 0.12.1               |...................=|
org.apache.commons.io  [no clear owner; `commons-io` is earliest and most recent]
  ? * commons-io                           2017-10..2026-04 2.22.0               |.==================.|
  ?   no.entur                             2024-03..2026-12 1.156.0              |..............======|
  ?   org.apache.flink                     2024-06..2026-12 2.4.0                |..............======|
  ?   com.networknt                        2025-03..2026-12 2.4.2                |................====|
  ?   io.boxlang                           2024-09..2026-12 1.20.1               |...............=====|
  ?   org.bidib.jbidib                     2024-01..2026-12 2.0.46               |.............=======|
    + 104 more: io.youtrackdb, com.mifiel, org.jboss.pnc.ant-manipulator, io.swagger.codegen.v3, com.enioka.jqm, org.apache.tika, com.jfrog, org.datakurator, org.apache.seatunnel, io.openliberty.tools, org.ysb33r.gradle, io.github.dawnuu, (+92 more)
java.json  [no clear owner; `javax.json` is earliest and most recent]
  ? * javax.json                           2017-01..2018-11 1.1.4                |====................|
  ?   io.github.martinhickson              2026-12..2026-12 1.1.6.7-bravura-7    |...................=|
  ?   org.choco-solver                     2019-07..2026-12 6.0.5                |.....===============|
  ?   com.amihaiemil.web                   2021-02..2024-08 8.0.6                |........=======.....|
  ?   com.scalar-labs                      2019-02..2024-03 2.2.0                |....===========.....|
  ?   org.apache.sling                     2022-10..2023-11 1.1.8                |...........===......|
    + 12 more: com.atomgraph.etl.json, org.openpreservation.jhove, com.artipie, com.onespan.integration, org.odftoolkit, org.finra.herd, com.bitplan.wikifrontend, net.pincette, org.glassfish, com.phenixrts.edgeauth, jakarta.json, de.julielab
org.bukkit  [no clear owner; `com.uroria.curepur` is earliest and most recent]
  ? * com.uroria.curepur                   2024-07..2024-07 1.21-R0.1            |..............=.....|
  ?   io.github.xucy10                     2026-08..2026-12 26.3-R0.2            |..................==|
  ?   com.620cloud.server                  2026-06..2026-10 26.3.build.374-stable |..................==|
  ?   com.mineplex.studio.server           2024-10..2026-04 26.1.2-357           |...............====.|
  ?   com.uroria.latest                    2024-07..2024-07 1.21-R0.1-2d776710d6 |..............=.....|
  ?   com.uroria                           2024-07..2024-07 1.21-R0.1            |..............=.....|
jpms_dss_specs_saml_assertion  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2020-11..2025-11 6.2.d4j.1            |.......===========..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_specs_trusted_list  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_specs_validation_report  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_specs_xades  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_specs_xmldsig  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_specs_xmlers  [no clear owner; `eu.europa.ec.joinup.sd-dss` is earliest and most recent]
  ? * eu.europa.ec.joinup.sd-dss           2023-11..2026-12 6.6.RC1              |.............=======|
  ?   org.digidoc4j.dss                    2024-02..2025-11 6.2.d4j.1            |..............====..|
jpms_dss_validation  [no clear owner; `eu.europa.ec.joinup.sd-dss` is earliest and most recent]
  ? * eu.europa.ec.joinup.sd-dss           2024-07..2026-12 6.6.RC1              |..............======|
  ?   org.digidoc4j.dss                    2025-11..2025-11 6.2.d4j.1            |.................=..|
jpms_dss_xades  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_pades  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_policy  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_service  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_simple_certificate_report  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_simple_report  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_specs_asic_manifest  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2021-10..2025-11 6.2.d4j.1            |.........=========..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_specs_jades  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2021-10..2025-11 6.2.d4j.1            |.........=========..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_specs_jws  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2021-10..2025-11 6.2.d4j.1            |.........=========..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_spi  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_test  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_token  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_tsl_validation  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_utils  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_utils_apache_commons  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_utils_google_guava  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_ws_server_signing_rest  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_ws_server_signing_rest_client  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_ws_server_signing_soap  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_ws_server_signing_soap_client  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_ws_signature_dto  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_ws_signature_remote  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_ws_signature_rest  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_ws_signature_rest_client  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_ws_signature_soap  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_ws_signature_soap_client  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_ws_timestamp_dto  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2020-11..2025-11 6.2.d4j.1            |.......===========..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_ws_timestamp_remote  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2020-11..2025-11 6.2.d4j.1            |.......===========..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_ws_timestamp_remote_rest  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2020-11..2025-11 6.2.d4j.1            |.......===========..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_ws_timestamp_remote_rest_client  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2020-11..2025-11 6.2.d4j.1            |.......===========..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_ws_timestamp_remote_soap  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2020-11..2025-11 6.2.d4j.1            |.......===========..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_ws_timestamp_remote_soap_client  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2020-11..2025-11 6.2.d4j.1            |.......===========..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_ws_validation_common  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_ws_validation_dto  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_ws_validation_rest  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_ws_validation_rest_client  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_ws_validation_soap  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_ws_validation_soap_client  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_xml  [no clear owner; `eu.europa.ec.joinup.sd-dss` is earliest and most recent]
  ? * eu.europa.ec.joinup.sd-dss           2023-11..2026-12 6.6.RC1              |.............=======|
  ?   org.digidoc4j.dss                    2024-02..2025-11 6.2.d4j.1            |..............====..|
jpms_dss_xml_common  [no clear owner; `eu.europa.ec.joinup.sd-dss` is earliest and most recent]
  ? * eu.europa.ec.joinup.sd-dss           2023-11..2026-12 6.6.RC1              |.............=======|
  ?   org.digidoc4j.dss                    2024-02..2025-11 6.2.d4j.1            |..............====..|
dss_pki_factory_jaxb  [no clear owner; `eu.europa.ec.joinup.sd-dss` is earliest and most recent]
  ? * eu.europa.ec.joinup.sd-dss           2023-11..2026-12 6.6.RC1              |.............=======|
  ?   org.digidoc4j.dss                    2024-02..2025-11 6.2.d4j.1            |..............====..|
jpms_dss_cades  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_common_converter  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_common_remote_dto  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_cookbook  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_crl_parser  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_crl_parser_stream  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_crl_parser_x509crl  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_detailed_report  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_diagnostic_data  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_document  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_enumerations  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_evidence_record_asn1  [no clear owner; `eu.europa.ec.joinup.sd-dss` is earliest and most recent]
  ? * eu.europa.ec.joinup.sd-dss           2024-07..2026-12 6.6.RC1              |..............======|
  ?   org.digidoc4j.dss                    2025-11..2025-11 6.2.d4j.1            |.................=..|
jpms_dss_evidence_record_common  [no clear owner; `eu.europa.ec.joinup.sd-dss` is earliest and most recent]
  ? * eu.europa.ec.joinup.sd-dss           2023-11..2026-12 6.6.RC1              |.............=======|
  ?   org.digidoc4j.dss                    2024-02..2025-11 6.2.d4j.1            |..............====..|
jpms_dss_evidence_record_xml  [no clear owner; `eu.europa.ec.joinup.sd-dss` is earliest and most recent]
  ? * eu.europa.ec.joinup.sd-dss           2023-11..2026-12 6.6.RC1              |.............=======|
  ?   org.digidoc4j.dss                    2024-02..2025-11 6.2.d4j.1            |..............====..|
jpms_dss_i18n  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2020-11..2025-11 6.2.d4j.1            |.......===========..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_jacoco_coverage  [no clear owner; `eu.europa.ec.joinup.sd-dss` is earliest and most recent]
  ? * eu.europa.ec.joinup.sd-dss           2023-02..2026-12 6.6.RC1              |............========|
  ?   org.digidoc4j.dss                    2024-02..2025-11 6.2.d4j.1            |..............====..|
jpms_dss_jades  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2021-10..2025-11 6.2.d4j.1            |.........=========..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_jaxb_common  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2022-05..2025-11 6.2.d4j.1            |..........========..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_jaxb_parsers  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_model  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_pades_openpdf  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_pades_pdfbox  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_pdfa  [no clear owner; `eu.europa.ec.joinup.sd-dss` is earliest and most recent]
  ? * eu.europa.ec.joinup.sd-dss           2023-02..2026-12 6.6.RC1              |............========|
  ?   org.digidoc4j.dss                    2024-02..2025-11 6.2.d4j.1            |..............====..|
jpms_dss_pki_factory  [no clear owner; `eu.europa.ec.joinup.sd-dss` is earliest and most recent]
  ? * eu.europa.ec.joinup.sd-dss           2023-11..2026-12 6.6.RC1              |.............=======|
  ?   org.digidoc4j.dss                    2024-02..2025-11 6.2.d4j.1            |..............====..|
jpms_dss_ws_certificate_validation_dto  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_ws_certificate_validation_rest  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_ws_certificate_validation_rest_client  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_ws_certificate_validation_soap  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_ws_certificate_validation_soap_client  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_ws_server_signing_common  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_ws_server_signing_dto  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_alert  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2020-11..2025-11 6.2.d4j.1            |.......===========..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_asic_cades  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_asic_common  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_asic_xades  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jpms_dss_ws_certificate_validation_common  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-12 6.6.RC1              |...........=========|
jdk.internal.vm.compiler  [no clear owner; `org.graalvm.compiler` is earliest and most recent]
  ? * org.graalvm.compiler                 2018-10..2026-11 21.3.20.1            |...=================|
  ?   io.vertx                             2022-11..2026-12 4.5.38               |...........=========|
  ?   org.linuxforhealth.fhir              2022-08..2022-12 5.1.1                |...........=........|
javax.jmdns  [no clear owner; `org.jmdns` is earliest and most recent]
  ? * org.jmdns                            2022-07..2026-10 3.6.5                |..........==========|
  ?   cc.openxiot                          2026-12..2026-12 3.6.6                |...................=|
org.scala.lang.scala3.presentation.compiler  [no clear owner; `org.scala-lang` is earliest and most recent]
  ? * org.scala-lang                       2023-07..2026-12 3.9.1-RC1            |............========|
  ?   dev.propensive                       2026-08..2026-10 3.9.1-dev-p20        |..................==|
org.scala.lang.scala3.interfaces  [no clear owner; `org.scala-lang` is earliest and most recent]
  ? * org.scala-lang                       2021-06..2026-12 3.9.1-RC1            |........============|
  ?   dev.propensive                       2026-08..2026-10 3.9.1-dev-p20        |..................==|
org.scala.lang.scala3.library  [no clear owner; `org.scala-lang` is earliest and most recent]
  ? * org.scala-lang                       2021-06..2026-12 3.9.1-RC1            |........============|
  ?   dev.propensive                       2026-08..2026-10 3.9.1-dev-p20        |..................==|
mslinks  [no clear owner; `com.github.vatbub` is earliest and most recent]
  ? * com.github.vatbub                    2020-09..2021-07 1.0.6.2              |.......==...........|
  ?   org.jabref                           2026-02..2026-12 1.2.1                |.................===|
com.ctc.wstx  [no clear owner; `com.fasterxml.woodstox` is earliest and most recent]
  ? * com.fasterxml.woodstox               2018-03..2026-09 7.3.0                |..==================|
  ?   com.twilio.sdk                       2026-08..2026-12 13.3.1               |..................==|
  ?   org.bidib.jbidib                     2021-12..2026-12 2.0.46               |.........===========|
  ?   org.uma.jmetal                       2025-12..2026-12 8.0.1                |.................===|
  ?   gov.nih.ncats                        2022-01..2026-11 1.0.28               |.........===========|
  ?   org.apache.bigtop.itest              2026-07..2026-07 3.6.0                |..................=.|
    + 19 more: org.hpccsystems, com.backpackcloud, com.liferay.portal, de.fraunhofer.iosb.ilt.FROST-Server, com.ibm.jsonata4java, se.signatureservice.support, com.liferay, net.pincette, org.opengis.cite, org.immregistries, com.testdroid, org.sonarsource.slang, (+7 more)
java.xml.bind  [no clear owner; `javax.xml.bind` is earliest and most recent]
  ? * javax.xml.bind                       2017-07..2018-09 2.3.1                |.===................|
  ?   org.apache.flink                     2020-02..2026-12 2.4.0                |......==============|
  ?   org.apache.pinot                     2024-08..2026-12 1.6.1                |..............======|
  ?   int.esa.ccsds.mo                     2021-12..2026-11 15.1                 |.........===========|
  ?   org.apache.tika                      2018-09..2026-11 3.4.0                |...=================|
  ?   io.inji.certify                      2026-03..2026-11 1.0.0-rc.1           |..................==|
    + 187 more: org.apache.paimon, org.icij.extract, org.verapdf.apps, com.alibaba.dts.client, edu.stanford.swrl, com.github.thinker0, io.github.cobble-project, org.wso2.msf4j.perftest.echo, org.wso2.msf4j, org.wso2.msf4j.samples, org.wso2.msf4j.sample, eu.rssw.pct, (+175 more)
org.apache.commons.logging  [no clear owner; `org.slf4j` is earliest and most recent]
  ? * org.slf4j                            2017-04..2026-09 2.0.20               |===================.|
  ?   com.helger.peppol2zugferd            2026-12..2026-12 2.0.0                |...................=|
  ?   com.helger.zugferd2peppol            2026-11..2026-12 2.0.0                |...................=|
  ?   com.helger.phlox                     2026-10..2026-12 0.7.0                |...................=|
  ?   com.helger.scuba                     2026-11..2026-12 2.0.0                |...................=|
  ?   com.helger.kaltblut                  2026-08..2026-12 1.1.0                |..................==|
    + 47 more: org.open-metadata, org.apache.tika, org.kendar.llm, org.apache.openjpa, de.redsix, com.ibm.cos, org.operaton.bpm.extension, io.github.mini-software, org.beangle.bas, org.beangle.sas, org.cibseven.community.keycloak, org.jolokia, (+35 more)
org.fife.RSyntaxTextArea  [no clear owner; `com.fifesoft` is earliest and most recent]
  ? * com.fifesoft                         2022-03..2026-12 4.1.0                |..........==========|
  ?   io.github.d3af90d                    2026-06..2026-06 3.6.3-burp1          |..................=.|
flying.saucer.pdf  [no clear owner; `org.xhtmlrenderer` is earliest and most recent]
  ? * org.xhtmlrenderer                    2024-09..2026-12 10.9.0               |...............=====|
  ?   io.github.openpdfsaucer              2025-03..2025-05 2.0.9                |................=...|
jcifs  [no clear owner; `org.codelibs` is earliest and most recent]
  ? * org.codelibs                         2022-04..2026-12 3.0.6                |..........==========|
  ?   io.gitee.pickled_vegetables          2023-05..2023-05 2.2.0                |............=.......|
```

## Reassigned and widened ownership

Modules whose resolved owner differs from the implicit first-publisher owner once `owners.tsv` is applied. 🔀 reassigned (236): the first publisher was replaced by a different owner. ➕ widened (193): extra legal owners were allowed alongside the first publisher (e.g. a groupId migration or a co-maintained project). Modules where `owners.tsv` only confirms the first publisher are not listed. Submodules that share the same transition are collapsed into a single `prefix.*` row; the count in braces after the name is how many modules that row covers. The Rejected owner(s) column names the publishers excluded for the name (empty for a pure widening).

| Module | Implicit owner | Owner(s) | Rejected owner(s) |
|---|---|---|---|
| `com.google.auto.service` 🔀 | `com.github.sidneibjunior` | `com.google.auto.service` | `com.github.sidneibjunior, dev.ikm.jpms` |
| `com.install4j.runtime` ➕ | `com.iamsoft` | `com.iamsoft, com.install4j` | (none) |
| `dawdler.*` (68) ➕ | `io.github.dawdler-series` | `club.dawdler, io.github.dawdler-series` | (none) |
| `io.avaje.junit` ➕ | `org.avaje` | `io.avaje, org.avaje` | (none) |
| `io.ebean.*` (3) ➕ | `org.avaje` | `io.ebean, org.avaje` | (none) |
| `io.grpc` 🔀 | `io.helidon.grpc` | `io.grpc` | `io.helidon.grpc, com.clickhouse, io.github.sunny-chung` |
| `io.whitfin.siphash` 🔀 | `com.io7m.repackage.io.whitfin` | `io.whitfin` | `com.io7m.repackage.io.whitfin` |
| `jakarta.cdi.*` (3) 🔀 | `jakarta.enterprise` | `jakarta.cdi` | `jakarta.enterprise, com.abavilla` |
| `jakarta.concurrency` 🔀 | `jakarta.enterprise.concurrent` | `jakarta.concurrency` | `jakarta.enterprise.concurrent` |
| `jakarta.ejb` 🔀 | `com.guicedee.services` | `jakarta.ejb` | `com.guicedee.services, com.manorrock.flounder` |
| `jakarta.faces` ➕ | `com.guicedee.services` | `com.guicedee.services, jakarta.faces` | (none) |
| `jakarta.servlet.jsp` 🔀 | `org.apache.tomcat` | `jakarta.servlet.jsp` | `org.apache.tomcat, com.guicedee.services, com.heroku` |
| `kora.*` (80) ➕ | `ru.tinkoff.kora` | `io.koraframework, ru.tinkoff.kora` | (none) |
| `kora.*` (8) ➕ | `ru.tinkoff.kora.experimental` | `io.koraframework.experimental, ru.tinkoff.kora.experimental` | (none) |
| `net.evonit.thumbnailator2` 🔀 | `io.github.evonit` | `net.evonit` | `io.github.evonit` |
| `okhttp3.*` (7) 🔀 | `com.github.ljun20160606` | `com.squareup.okhttp3` | `com.github.ljun20160606, com.huanli233.okhttp3-compat, com.ibm.cloud` |
| `org.apache.xmlbeans` 🔀 | `com.guicedee.services` | `org.apache.xmlbeans` | `com.guicedee.services, com.github.rahulsom, com.sonsure, io.github.cdnk, +1 more` |
| `org.commonmark.*` (7) ➕ | `com.atlassian.commonmark` | `com.atlassian.commonmark, org.commonmark` | `org.aya-prover` |
| `org.commonmark.ext.front.matter` 🔀 | `com.atlassian.commonmark` | `org.commonmark` | `com.atlassian.commonmark, com.adobe.aem, org.aya-prover` |
| `org.eclipse.birt.*` (137) 🔀 | `io.github.reporting-solutions` | `org.eclipse.birt` | `io.github.reporting-solutions` |
| `org.eclipse.birt.*` (72) 🔀 | `io.github.reporting-solutions.nl` | `org.eclipse.birt.nl` | `io.github.reporting-solutions.nl` |
| `org.eclipse.emf.*` (3) ➕ | `com.innoventsolutions.birt.runtime` | `com.innoventsolutions.birt.runtime, org.eclipse.emf` | `ch.reportingsoft.birt` |
| `org.eclipse.emf.ecore.change` 🔀 | `com.innoventsolutions.birt.runtime` | `org.eclipse.emf` | `com.innoventsolutions.birt.runtime, ch.reportingsoft.birt` |
| `org.gnome.*` (7) ➕ | `io.github.jwharm.javagi` | `io.github.jwharm.javagi, org.java-gi` | (none) |
| `org.hiero.*` (9) ➕ | `com.swirlds` | `com.hedera.hashgraph, com.swirlds` | (none) |
| `org.hiero.block.protobuf.sources` 🔀 | `org.hiero.block` | `com.hedera.hashgraph, com.swirlds` | `org.hiero.block, org.hiero.block-node` |
| `org.pcollections` 🔀 | `net.pincette` | `org.pcollections` | `net.pincette` |
| `org.primefaces.extensions` ➕ | `com.guicedee.services` | `com.guicedee.services, org.primefaces.extensions` | (none) |
| `play.ws.standalone.*` (4) ➕ | `com.typesafe.play` | `com.typesafe.play, org.playframework` | (none) |
| `retrofit2.converter.jaxb3` 🔀 | `io.github.goooler.retrofit2` | `com.squareup.retrofit2` | `io.github.goooler.retrofit2, com.huanli233.retrofit2-compat, io.github.mindcomic.retrofit2` |
| `spring.security.*` (2) 🔀 | `io.spring.gradle` | `org.springframework` | `io.spring.gradle, io.spring.security.gradle` |
| `spring.security.project.plugin` 🔀 | `io.spring.security.gradle` | `org.springframework` | `io.spring.security.gradle, io.spring.gradle` |
| `zipkin2.reporter.kafka` 🔀 | `org.apache.zipkin.reporter2` | `io.zipkin.reporter2` | `org.apache.zipkin.reporter2` |

