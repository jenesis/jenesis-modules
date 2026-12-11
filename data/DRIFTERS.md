# Module ownership drifters

Generated 2026-12-11. A module *drifts* when more than one groupId publishes the name and its `owners.tsv` does not yet name every publisher (no `owners.tsv`, or one that leaves some publishing groupId neither `allowed` nor `rejected`). Resolving a drift means deciding each groupId via `SetOwners` (which writes `allowed`/`rejected`); a fully-named module drops off this list.

| Category | Unresolved | Resolved via owners.tsv |
|---|---:|---:|
| explicit-rules | 178 | 567 |
| republisher | 6 | 12 |
| migration | 67 | 684 |
| fork | 277 | 259 |
| shaded | 178 | 1215 |
| tld-dropped | 17 | 69 |
| two-segments | 68 | 0 |
| unclassified | 358 | 81 |
| **total** | **1149** | **2887** |

The table covers all **4036** multi-owner modules (of **43113** modules scanned).

Timeline axis spans 2017-01 .. 2026-12 (today). Per group: decision `A`=allowed `R`=rejected `?`=undecided, `*`=current owner, then the publication range, latest version, and a `=` activity bar across the axis.

## explicit-rules (178)

Hand-curated overrides: a module matching an explicit rule is assigned to a fixed owner groupId regardless of the heuristic.

- The module name equals, or falls under, a hand-curated prefix in the explicit-owner map.
- Allow every publisher whose groupId falls under the mapped owner prefix; reject all other publishers.

| count | current owner | new owner(s) |
|---:|---|---|
| 3 | `org.jetbrains.kotlinx` | `org.jetbrains.kotlinx, org.jetbrains.intellij.deps.kotlinx` |
| 3 | `org.jetbrains.kotlinx` | `org.jetbrains.kotlinx, org.jetbrains.kotlin` |
| 1 | `com.github.ljun20160606` | `com.squareup.okhttp3` |
| 1 | `org.jetbrains.kotlinx` | `org.jetbrains.kotlinx, org.jetbrains.dokka, org.jetbrains.intellij.deps.kotlinx, org.jetbrains.kotlin` |
| 1 | `org.jetbrains.kotlinx` | `org.jetbrains.kotlinx, org.jetbrains.kotlinx.dataframe` |
| 1 | `org.springframework.security.experimental` | `org.springframework.security.experimental, org.springframework.security` |
| 1 | `ru.tinkoff.kora` | `ru.tinkoff.kora, io.koraframework` |
| 1 | `ru.tinkoff.kora.experimental` | `ru.tinkoff.kora.experimental, io.koraframework` |

```
kotlin.stdlib  [explicit rule: owned by `org.jetbrains.kotlin`; 239 other group(s) rejected]
  A * org.jetbrains.kotlin                 2019-01..2026-12 2.5.0                |....================|
  ?   se.liu.research.hefquin              2026-08..2026-12 0.0.15               |..................==|
  R   com.rudderstack.sdk.java.analytics   2023-01..2026-12 3.1.8                |...........=========|
  ?   zip.trev.trevrpc                     2026-08..2026-12 1.14.1               |..................==|
  R   dev.robocode.tankroyale              2026-01..2026-12 1.5.0                |.................===|
  R   ca.acendas                           2025-10..2026-11 2.1.1                |.................===|
    + 234 more: dev.otherlode, org.virtuslab, net.corda, com.easemob.im, org.pgpainless, org.apache.seatunnel, dev.bmcreations, io.github.ghosthack, com.tidbcloud, org.jetbrains, com.nhncloud.android, de.darkatra.injector, (+222 more)
com.google.common  [explicit rule: owned by `com.google.guava`; 89 other group(s) rejected]
  A * com.google.guava                     2017-07..2026-11 33.8.0-android       |.===================|
  ?   com.google.cloud                     2026-11..2026-12 3.54.0               |...................=|
  ?   dk.tbsalling                         2026-12..2026-12 2.0.0                |...................=|
  R   io.digiexpress                       2025-10..2026-12 6.0.46               |.................===|
  ?   org.finos.legend.pure                2026-09..2026-12 5.115.0              |...................=|
  ?   io.vitess                            2026-12..2026-12 23.0.9               |...................=|
    + 84 more: org.python, io.github.rroyoo.mockjdbc, org.conductoross, org.zowe.client.java.sdk, org.bridgedb, io.github.spechurkin, eu.rssw.sonar.openedge, org.apache.seatunnel, net.sourceforge.plantuml, org.talend.sdk.component.sample.feature, io.github.yuku123, io.github.bdezonia, (+72 more)
com.google.gson  [explicit rule: owned by `com.google.code.gson`; 552 other group(s) rejected]
  A * com.google.code.gson                 2019-10..2026-10 2.15.0               |.....===============|
  R   com.aliyun                           2021-09..2026-12 1.12.0               |.........===========|
  R   com.pinterest.v5.sdk                 2024-11..2026-12 0.0.23-alpha         |...............=====|
  R   com.tencent.polaris                  2022-09..2026-12 2.2.0.1              |...........=========|
  ?   com.ayvacs                           2026-12..2026-12 1.2.2                |...................=|
  R   org.sonarsource.sonarlint.core       2022-04..2026-12 12.5.0.88532         |..........==========|
    + 547 more: org.sonarsource.dotnet, io.github.carstenartur, io.github.lambdatest, io.logz.logback, io.logz.sender, org.apache.doris, com.adobe.aem.guides, org.sonarsource.java, org.apache.flink, io.quarkus, org.biojava, br.com.smartverse, (+535 more)
org.objectweb.asm  [explicit rule: owned by `org.ow2.asm`; 171 other group(s) rejected]
  A * org.ow2.asm                          2017-07..2026-10 9.11.1               |.===================|
  R   org.teavm                            2023-03..2026-12 0.17.1               |............========|
  ?   io.github.jarrunner.teavm            2026-10..2026-12 0.17.0-jr.1          |...................=|
  ?   com.aliyun.openservices.aiservice    2026-12..2026-12 1.3.1                |...................=|
  R   com.datadoghq                        2020-02..2026-11 4.4.6                |......==============|
  R   com.github.jnr                       2019-10..2026-11 0.39.10              |.....===============|
    + 166 more: org.virtuslab.scala-cli, com.arinits.nullguard, org.fitnesse, io.spicelabs, se.swedenconnect.keycloak, gg.ginco.hytest, com.ibm.ta.sdk, be.ugent.idlab.knows, org.virtuslab, org.tiatesting, edu.berkeley.cs.jqf, org.apache.iotdb, (+154 more)
org.objectweb.asm.commons  [explicit rule: owned by `org.ow2.asm`; 43 other group(s) rejected]
  A * org.ow2.asm                          2017-07..2026-10 9.11.1               |.===================|
  R   org.teavm                            2023-03..2026-12 0.17.1               |............========|
  ?   io.github.jarrunner.teavm            2026-10..2026-12 0.17.0-jr.1          |...................=|
  ?   io.micronaut.scala                   2026-11..2026-11 1.0.0-M2             |...................=|
  R   com.appdynamics                      2024-01..2026-11 26.11.0              |.............=======|
  R   io.debezium                          2026-02..2026-11 3.8.0.Alpha2         |.................===|
    + 38 more: org.copper-engine, org.gephi, com.apollographql.apollo, io.github.vesselloader, com.lealceldeiro, io.joern, cn.iservicego, org.tango-controls, com.apollographql.apollo3, de.firemage.autograder, com.yugabyte, com.newrelic.agent.android, (+26 more)
org.objectweb.asm.tree  [explicit rule: owned by `org.ow2.asm`; 22 other group(s) rejected]
  A * org.ow2.asm                          2017-07..2026-10 9.11.1               |.===================|
  R   org.teavm                            2023-03..2026-12 0.17.1               |............========|
  ?   io.github.jarrunner.teavm            2026-10..2026-12 0.17.0-jr.1          |...................=|
  R   org.jetbrains.compose.hot-reload     2025-10..2026-11 1.3.0                |.................===|
  R   com.scylladb                         2025-12..2026-11 2.1.1                |.................===|
  ?   dev.protsenko.jpamutator             2026-10..2026-10 0.1.0                |...................=|
    + 17 more: io.github.lnyo-cly, io.joynr.tools.generator, org.opennms.newts, ch.exense.step, io.killedkenny.crossfuzz, com.lihaoyi, io.joern, io.github.llmagentbuilder, com.jordansamhi, com.liferay, com.uber.nullaway, com.houxinlin, (+5 more)
org.objectweb.asm.tree.analysis  [explicit rule: owned by `org.ow2.asm`; 17 other group(s) rejected]
  A * org.ow2.asm                          2018-01..2026-10 9.11.1               |..==================|
  R   org.teavm                            2023-03..2026-12 0.17.1               |............========|
  ?   io.github.jarrunner.teavm            2026-10..2026-12 0.17.0-jr.1          |...................=|
  R   org.bonitasoft.bpm                   2025-03..2026-11 10.0.5               |................====|
  ?   ch.exense.step                       2026-09..2026-09 3.30.4               |...................=|
  ?   org.apache.aries.spifly              2026-09..2026-09 1.3.8                |..................=.|
    + 12 more: com.codenameone, org.openidentityplatform.openidm.tools, org.mock-server, io.github.moliholy, com.webforj, com.weedow, org.noear, fish.payara.extras, za.co.absa.hermes, com.yotpo, org.apache.felix, build.please
org.objectweb.asm.util  [explicit rule: owned by `org.ow2.asm`; 21 other group(s) rejected]
  A * org.ow2.asm                          2017-07..2026-10 9.11.1               |.===================|
  R   org.teavm                            2023-03..2026-12 0.17.1               |............========|
  ?   io.github.jarrunner.teavm            2026-10..2026-12 0.17.0-jr.1          |...................=|
  R   io.camunda                           2025-09..2026-12 8.9.31               |.................===|
  ?   com.javasolver                       2026-11..2026-11 3.0.0                |...................=|
  ?   org.wso2.orbit.org.openjdk.nashorn   2026-09..2026-09 15.7.0.wso2v1        |...................=|
    + 16 more: io.jactl, com.vmlens, com.webforj, io.joynr.tools.generator, io.joern, com.rookout, io.btrace, com.codacy, org.soot-oss, org.activecomponents.jadex, com.github.luxlang, org.geneweaver, (+4 more)
com.google.common.util.concurrent.internal  [explicit rule: owned by `com.google.guava`; 21 other group(s) rejected]
  A * com.google.guava                     2023-10..2025-03 1.0.3                |.............====...|
  ?   org.opennms.alec.wrap                2026-09..2026-12 3.0.5                |..................==|
  ?   com.intergral.deep                   2026-12..2026-12 1.2.9                |...................=|
  ?   com.datastrato                       2026-09..2026-12 experimental-1.13.1  |...................=|
  ?   io.github.seogineer                  2026-10..2026-12 4.16.0               |...................=|
  ?   co.luminositylabs.oss.org.jboss.shrinkwrap.resolver 2026-11..2026-12 3.3.8.1              |...................=|
    + 16 more: com.instaclustr, com.huaweicloud.dws, org.apache.flink, com.ironcorelabs, com.google.turbine, io.github.mahmoudimus, io.openliberty.tools, org.sonarsource.python, com.spiraldb, org.apache.shenyu, org.apache.pinot, com.google.errorprone, (+4 more)
spring.boot  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.test  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.test.autoconfigure  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.actuator  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.actuator.autoconfigure  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.antlib  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.autoconfigure  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.autoconfigure.processor  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.buildpack.platform  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2020-05..2026-11 4.0.10               |......==============|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.configuration.metadata  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.configuration.processor  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.devtools  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.gradle.plugin  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.boot             2020-05..2026-11 4.0.10               |......==============|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
spring.boot.jarmode.layertools  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2020-05..2024-11 3.2.12               |......==========....|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.loader  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.loader.tools  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.maven.plugin  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.properties.migrator  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.activemq  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.actuator  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.amqp  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.aop  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-06 3.5.16               |..=================.|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.artemis  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.batch  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.cache  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.cassandra  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.cassandra.reactive  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.couchbase  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.couchbase.reactive  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.elasticsearch  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.jdbc  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-10..2026-11 4.0.10               |...=================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.jpa  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.ldap  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.1.3                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.mongodb  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.mongodb.reactive  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.neo4j  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.r2dbc  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2020-05..2026-11 4.0.10               |......==============|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.redis  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.redis.reactive  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.data.rest  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.freemarker  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.graphql  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2022-05..2026-11 4.0.10               |..........==========|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.groovy.templates  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.hateoas  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.integration  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.jdbc  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.jersey  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.jetty  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.jooq  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.json  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.jta.atomikos  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2023-11 2.7.18               |..============......|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.log4j2  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.logging  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.mail  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.mustache  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.oauth2.client  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-10..2026-11 4.0.10               |...=================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.oauth2.resource.server  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-10..2026-11 4.0.10               |...=================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.quartz  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.reactor.netty  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.rsocket  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2019-10..2026-11 4.0.10               |.....===============|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.security  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.test  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.thymeleaf  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.tomcat  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.undertow  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-06 3.5.16               |..=================.|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.validation  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.web  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.1.3                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.web.services  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.2.0                |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.webflux  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.boot.starter.websocket  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.2             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
com.sun.xml.txw2  [explicit rule: owned by `org.glassfish.jaxb`; 9 other group(s) rejected]
  A * org.glassfish.jaxb                   2018-07..2026-05 4.0.9                |...================.|
  R   org.uma.jmetal                       2025-12..2026-12 8.0.1                |.................===|
  ?   ch.exense.step                       2026-08..2026-09 3.30.4               |..................==|
  R   io.github.jeff-tian                  2026-02..2026-02 2.4.1                |.................=..|
  R   ai.starlake                          2022-04..2025-05 1.3.5                |..........=======...|
  R   com.jordansamhi                      2024-08..2024-08 1.1.8                |..............=.....|
    + 4 more: org.soot-oss, com.yotpo, cn.lzgabel.jaxb, org.apache.servicemix.bundles
kotlinx.serialization.core  [explicit rule: owned by `org.jetbrains`; 29 other group(s) rejected]
  A * org.jetbrains.kotlinx                2021-09..2026-11 1.13.0               |.........===========|
  R   love.forte.plugin.suspend-transform  2025-04..2026-12 2.5.0-0.15.0         |................====|
  ?   org.jetbrains.kotlin                 2026-10..2026-12 2.5.0                |...................=|
  R   dev.robocode.tankroyale              2026-01..2026-12 1.5.0                |.................===|
  ?   lol.simeon                           2026-06..2026-11 2.0.0                |..................==|
  ?   io.github.kscripting.amiops          2026-10..2026-11 7.5.0                |...................=|
    + 25 more: io.github.oewntk, dev.sebastiano.spectre, io.github.wangbax, com.squareup.wire, org.ldemetrios, io.github.lumamontes, dev.zacsweers.metro, io.typst, io.availe, dev.oglass, io.github.lexa-diky, com.toasttab.expediter, (+13 more)
kotlin.stdlib.jdk8  [explicit rule: owned by `org.jetbrains.kotlin`; 247 other group(s) rejected]
  A * org.jetbrains.kotlin                 2019-01..2026-12 2.5.0                |....================|
  R   com.google.genai                     2026-04..2026-12 2.7.0                |..................==|
  ?   io.github.falllazy                   2026-11..2026-12 2.11.0               |...................=|
  R   com.aliyun                           2026-01..2026-11 3.14.3               |.................===|
  R   com.aliyun.odps                      2026-03..2026-11 3.10.19              |..................==|
  ?   org.apache.flink                     2026-06..2026-11 2.3.1                |..................==|
    + 242 more: com.newrelic.agent.android, net.corda, cn.ctyun, ai.realitydefender, org.apache.seatunnel, eu.rekawek.coffeegb, com.squareup.okhttp3, com.airbnb.viaduct, com.cyberark, io.github.graphdsl, io.github.infocusmodereal, org.apache.dolphinscheduler, (+230 more)
spring.boot.cli  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.boot             2018-03..2026-11 4.0.10               |..==================|
  ?   io.github.ltsboot.boot               2026-12..2026-12 2.7.18.1             |...................=|
  R   net.xdob.springframework.boot        2025-03..2026-04 2.7.22               |................===.|
spring.context  [explicit rule: owned by `org.springframework`; 7 other group(s) rejected]
  A * org.springframework                  2017-09..2026-11 7.0.11               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   org.gov4j.thirdparty.org.springframework 2024-12..2025-05 5.3.39-gov4j-2       |...............==...|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
    + 2 more: com.succsoft, com.liferay
spring.core  [explicit rule: owned by `org.springframework`; 7 other group(s) rejected]
  A * org.springframework                  2017-09..2026-11 7.0.11               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.2.19-ltslab.1      |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   org.gov4j.thirdparty.org.springframework 2024-12..2025-05 5.3.39-gov4j-2       |...............==...|
    + 2 more: net.xdob.springframework, com.succsoft
spring.jdbc  [explicit rule: owned by `org.springframework`; 5 other group(s) rejected]
  A * org.springframework                  2017-09..2026-11 7.0.11               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   org.gov4j.thirdparty.org.springframework 2024-12..2025-05 5.3.39-gov4j-2       |...............==...|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
spring.messaging  [explicit rule: owned by `org.springframework`; 5 other group(s) rejected]
  A * org.springframework                  2017-09..2026-11 7.0.11               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.2.19-ltslab.1      |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
spring.orm  [explicit rule: owned by `org.springframework`; 5 other group(s) rejected]
  A * org.springframework                  2017-09..2026-11 7.0.11               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   com.liferay                          2022-03..2025-05 5.3.39.LIFERAY-PATCHED-1.JAKARTA-LIFERAY-PATCHED-1 |..........=======...|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
spring.r2dbc  [explicit rule: owned by `org.springframework`; 4 other group(s) rejected]
  A * org.springframework                  2020-10..2026-11 7.0.11               |.......=============|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
spring.security.saml2.service.provider  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.security         2019-09..2026-11 7.0.9                |.....===============|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
spring.security.test  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.security         2017-11..2026-11 7.0.9                |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
spring.security.web  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  ? * org.springframework.security         2017-11..2026-11 7.0.9                |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.11-ltslab.2      |...................=|
spring.test  [explicit rule: owned by `org.springframework`; 7 other group(s) rejected]
  A * org.springframework                  2017-09..2026-11 7.1.0                |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   org.gov4j.thirdparty.org.springframework 2024-12..2025-05 5.3.39-gov4j-2       |...............==...|
  R   com.liferay                          2025-05..2025-05 5.3.39.JAKARTA-LIFERAY-PATCHED-1 |................=...|
    + 2 more: net.xdob.springframework, com.succsoft
spring.tx  [explicit rule: owned by `org.springframework`; 7 other group(s) rejected]
  A * org.springframework                  2017-09..2026-11 7.0.11               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
  R   com.succsoft                         2024-12..2024-12 5.3.42               |...............=....|
    + 2 more: com.liferay, com.labun
spring.web  [explicit rule: owned by `org.springframework`; 10 other group(s) rejected]
  A * org.springframework                  2017-09..2026-11 7.0.11               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.2.19-ltslab.1      |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   org.gov4j.thirdparty.org.springframework 2024-12..2025-05 5.3.39-gov4j-2       |...............==...|
    + 5 more: com.liferay, net.xdob.springframework, com.succsoft, io.github.redteamobile, io.github.tfedyanin.springframework
spring.webflux  [explicit rule: owned by `org.springframework`; 6 other group(s) rejected]
  A * org.springframework                  2017-09..2026-11 7.0.11               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.2.19-ltslab.1      |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   org.gov4j.thirdparty.org.springframework 2024-12..2025-05 5.3.39-gov4j-2       |...............==...|
    + 1 more: net.xdob.springframework
spring.webmvc  [explicit rule: owned by `org.springframework`; 7 other group(s) rejected]
  A * org.springframework                  2017-09..2026-11 7.0.11               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.2.19-ltslab.1      |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   org.gov4j.thirdparty.org.springframework 2024-12..2025-05 5.3.39-gov4j-2       |...............==...|
    + 2 more: net.xdob.springframework, com.succsoft
spring.websocket  [explicit rule: owned by `org.springframework`; 5 other group(s) rejected]
  A * org.springframework                  2017-09..2026-11 7.0.11               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   org.gov4j.thirdparty.org.springframework 2024-12..2025-05 5.3.39-gov4j-2       |...............==...|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
spring.aop  [explicit rule: owned by `org.springframework`; 5 other group(s) rejected]
  A * org.springframework                  2017-09..2026-11 7.0.11               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
  R   com.succsoft                         2024-12..2024-12 5.3.42               |...............=....|
spring.aspects  [explicit rule: owned by `org.springframework`; 4 other group(s) rejected]
  A * org.springframework                  2017-09..2026-11 7.0.11               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
spring.beans  [explicit rule: owned by `org.springframework`; 7 other group(s) rejected]
  A * org.springframework                  2017-09..2026-11 7.0.11               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   org.gov4j.thirdparty.org.springframework 2024-12..2025-05 5.3.39-gov4j-2       |...............==...|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
    + 2 more: com.succsoft, com.liferay
spring.context.indexer  [explicit rule: owned by `org.springframework`; 4 other group(s) rejected]
  A * org.springframework                  2017-09..2026-11 7.0.11               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
spring.context.support  [explicit rule: owned by `org.springframework`; 7 other group(s) rejected]
  A * org.springframework                  2017-09..2026-11 7.0.11               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.2.19-ltslab.1      |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   org.gov4j.thirdparty.org.springframework 2024-12..2025-05 5.3.39-gov4j-2       |...............==...|
    + 2 more: net.xdob.springframework, com.succsoft
spring.expression  [explicit rule: owned by `org.springframework`; 7 other group(s) rejected]
  A * org.springframework                  2017-09..2026-11 7.0.11               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.2.19-ltslab.1      |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   org.gov4j.thirdparty.org.springframework 2024-12..2025-05 5.3.39-gov4j-2       |...............==...|
    + 2 more: net.xdob.springframework, com.succsoft
spring.instrument  [explicit rule: owned by `org.springframework`; 4 other group(s) rejected]
  A * org.springframework                  2017-09..2026-11 7.0.11               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
spring.jcl  [explicit rule: owned by `org.springframework`; 4 other group(s) rejected]
  A * org.springframework                  2017-09..2026-06 6.2.19               |.==================.|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
spring.jms  [explicit rule: owned by `org.springframework`; 5 other group(s) rejected]
  A * org.springframework                  2017-09..2026-11 7.0.11               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   org.gov4j.thirdparty.org.springframework 2024-12..2025-05 5.3.39-gov4j-2       |...............==...|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
spring.kafka  [explicit rule: owned by `org.springframework`; 3 other group(s) rejected]
  A * org.springframework.kafka            2017-09..2026-11 4.0.9                |.===================|
  ?   io.github.ltsboot.kafka              2026-12..2026-12 2.8.11.1             |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 3.3.16-ltslab.1      |...................=|
  R   ai.superstream                       2024-04..2024-05 2.8.4-alpha6         |..............=.....|
spring.kafka.test  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.kafka            2017-09..2026-11 4.0.9                |.===================|
  ?   io.github.ltsboot.kafka              2026-12..2026-12 2.8.11.1             |...................=|
spring.oxm  [explicit rule: owned by `org.springframework`; 5 other group(s) rejected]
  A * org.springframework                  2017-09..2026-11 7.0.11               |.===================|
  ?   io.github.ltsboot.framework          2026-12..2026-12 5.3.39.1             |...................=|
  ?   org.nordix                           2026-11..2026-11 5.3.39-est-2         |...................=|
  ?   io.github.duanluan.springframework   2026-06..2026-06 5.3.42               |..................=.|
  R   net.xdob.springframework             2025-03..2025-03 5.3.41               |................=...|
  R   com.succsoft                         2024-12..2024-12 5.3.42               |...............=....|
spring.security.acl  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.security         2017-11..2026-11 7.0.9                |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
spring.security.aspects  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.security         2017-11..2026-11 7.0.9                |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
spring.security.cas  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.security         2017-11..2026-11 7.0.9                |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
spring.security.config  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  ? * org.springframework.security         2017-11..2026-11 7.0.9                |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.11-ltslab.2      |...................=|
spring.security.core  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  ? * org.springframework.security         2017-11..2026-11 7.0.9                |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.11-ltslab.2      |...................=|
spring.security.crypto  [explicit rule: owned by `org.springframework`; 3 other group(s) rejected]
  A * org.springframework.security         2017-11..2026-11 7.0.9                |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.11-ltslab.2      |...................=|
  R   org.gov4j.thirdparty.org.springframework.security 2025-04..2025-04 5.8.16-gov4j-1       |................=...|
spring.security.data  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.security         2017-11..2026-11 7.0.9                |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
spring.security.ldap  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  ? * org.springframework.security         2017-11..2026-11 7.0.9                |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.11-ltslab.2      |...................=|
spring.security.messaging  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.security         2017-11..2026-11 7.0.9                |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
spring.security.oauth2.client  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.security         2017-11..2026-11 7.0.9                |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
spring.security.oauth2.core  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  ? * org.springframework.security         2017-11..2026-11 7.0.9                |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.11-ltslab.2      |...................=|
spring.security.oauth2.jose  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  ? * org.springframework.security         2017-11..2026-11 7.0.9                |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.11-ltslab.2      |...................=|
spring.security.oauth2.resource.server  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  ? * org.springframework.security         2018-09..2026-11 7.0.9                |...=================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.11-ltslab.2      |...................=|
spring.security.openid  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.security         2017-11..2024-11 5.7.14               |..==============....|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
spring.security.remoting  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.security         2017-11..2024-11 5.7.14               |..==============....|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
spring.security.rsocket  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.security         2019-09..2026-11 7.0.9                |.....===============|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
spring.security.taglibs  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.security         2017-11..2026-11 7.0.9                |..==================|
  ?   io.github.ltsboot.security           2026-12..2026-12 5.7.14.1             |...................=|
kotlinx.serialization.json  [explicit rule: owned by `org.jetbrains`; 37 other group(s) rejected]
  A * org.jetbrains.kotlinx                2021-09..2026-11 1.13.0               |.........===========|
  R   com.google.devtools.ksp              2024-07..2026-12 2.3.15               |..............======|
  R   top.e404.statimg                     2026-05..2026-11 6.0.3                |..................==|
  ?   dev.sebastiano.spectre               2026-09..2026-09 0.6.0                |...................=|
  R   ch.ubique.uniffi                     2025-07..2026-07 1.0.16               |................===.|
  R   com.emergetools                      2026-05..2026-05 4.4.1                |..................=.|
    + 33 more: com.github.skydoves, io.github.ruxbit.ksp, dev.mtctx.library, io.github.adokky, co.touchlab.skie, com.hadisatrio.libs.android, io.portone, com.pinterest.ktlint, community.flock.wirespec.plugin.cli, io.johnsonlee.kx, io.johnsonlee.exec, io.specmatic, (+21 more)
javafx.base  [explicit rule: owned by `org.openjfx`; 9 other group(s) rejected]
  A * org.openjfx                          2018-07..2026-11 25.0.5.1             |...=================|
  ?   io.github.palexdev                   2026-11..2026-12 27.2                 |...................=|
  R   org.glavo.hmcl.openjfx               2022-08..2026-08 25.0.4-linux-riscv64 |...........========.|
  R   com.googlecode.blaisemath            2022-08..2023-02 0.5.4                |...........==.......|
  R   org.jfxcore                          2020-12..2022-07 18-ea+1              |.......=====........|
  R   it.unibo.tuprolog.argumentation      2021-01..2021-10 0.5.1                |........==..........|
    + 4 more: it.unibo.tuprolog, com.github.nkb03, com.vwo.sdk, xyz.gianlu.librespot
javafx.baseEmpty  [explicit rule: owned by `org.openjfx`; 3 other group(s) rejected]
  A * org.openjfx                          2018-08..2026-11 25.0.5.1             |...=================|
  ?   io.github.palexdev                   2026-11..2026-12 27.2                 |...................=|
  R   org.glavo.hmcl.openjfx               2022-08..2026-08 25.0.4-linux-riscv64 |...........========.|
  R   org.jfxcore                          2022-06..2022-07 18-ea+1              |..........==........|
javafx.controls  [explicit rule: owned by `org.openjfx`; 8 other group(s) rejected]
  A * org.openjfx                          2018-07..2026-11 25.0.5.1             |...=================|
  ?   io.github.palexdev                   2026-11..2026-12 27.2                 |...................=|
  ?   org.jrebirth.af                      2026-11..2026-11 12.0.1               |...................=|
  R   org.glavo.hmcl.openjfx               2022-08..2026-08 25.0.4-linux-riscv64 |...........========.|
  R   com.sta-soft                         2025-09..2026-06 1.2                  |.................==.|
  R   pro.verron.office-stamper            2026-03..2026-03 3.2                  |..................=.|
    + 3 more: org.jfxcore, org.jetbrains.lets-plot, io.github.martinheywang
javafx.controlsEmpty  [explicit rule: owned by `org.openjfx`; 3 other group(s) rejected]
  A * org.openjfx                          2018-08..2026-11 25.0.5.1             |...=================|
  ?   io.github.palexdev                   2026-11..2026-12 27.2                 |...................=|
  R   org.glavo.hmcl.openjfx               2022-08..2026-08 25.0.4-linux-riscv64 |...........========.|
  R   org.jfxcore                          2022-06..2022-07 18-ea+1              |..........==........|
javafx.fxml  [explicit rule: owned by `org.openjfx`; 5 other group(s) rejected]
  A * org.openjfx                          2018-07..2026-11 25.0.5.1             |...=================|
  ?   io.github.palexdev                   2026-11..2026-12 27.2                 |...................=|
  R   org.glavo.hmcl.openjfx               2022-08..2026-08 25.0.4-linux-riscv64 |...........========.|
  R   de.fraunhofer.iosb.ilt               2022-03..2025-05 0.37                 |..........=======...|
  R   org.jfxcore                          2020-12..2022-07 18-ea+1              |.......=====........|
  R   de.ipk-gatersleben                   2020-07..2020-07 3.0.2                |.......=............|
javafx.fxmlEmpty  [explicit rule: owned by `org.openjfx`; 3 other group(s) rejected]
  A * org.openjfx                          2018-08..2026-11 25.0.5.1             |...=================|
  ?   io.github.palexdev                   2026-11..2026-12 27.2                 |...................=|
  R   org.glavo.hmcl.openjfx               2022-08..2026-08 25.0.4-linux-riscv64 |...........========.|
  R   org.jfxcore                          2022-06..2022-07 18-ea+1              |..........==........|
javafx.graphics  [explicit rule: owned by `org.openjfx`; 8 other group(s) rejected]
  A * org.openjfx                          2018-07..2026-11 25.0.5.1             |...=================|
  ?   io.github.palexdev                   2026-11..2026-12 27.2                 |...................=|
  ?   org.jrebirth.af                      2026-11..2026-11 12.0.0               |...................=|
  R   org.glavo.hmcl.openjfx               2022-08..2026-08 25.0.4-linux-riscv64 |...........========.|
  R   io.github.makbn                      2025-10..2025-10 2.0.0                |.................=..|
  R   de.wenzlaff.twbibel                  2022-05..2024-12 0.1.1                |..........======....|
    + 3 more: de.pirckheimer-gymnasium, org.jfxcore, com.robotaccomplice
javafx.graphicsEmpty  [explicit rule: owned by `org.openjfx`; 3 other group(s) rejected]
  A * org.openjfx                          2018-08..2026-11 25.0.5.1             |...=================|
  ?   io.github.palexdev                   2026-11..2026-12 27.2                 |...................=|
  R   org.glavo.hmcl.openjfx               2022-08..2026-08 25.0.4-linux-riscv64 |...........========.|
  R   org.jfxcore                          2020-12..2022-07 18-ea+1              |.......=====........|
javafx.swing  [explicit rule: owned by `org.openjfx`; 4 other group(s) rejected]
  A * org.openjfx                          2018-07..2026-11 25.0.5.1             |...=================|
  ?   io.github.palexdev                   2026-11..2026-12 27.2                 |...................=|
  R   org.glavo.hmcl.openjfx               2022-08..2026-08 25.0.4-linux-riscv64 |...........========.|
  R   org.jfxcore                          2022-06..2022-07 18-ea+1              |..........==........|
  R   de.ipk-gatersleben                   2021-05..2021-05 3.0.3                |........=...........|
javafx.swingEmpty  [explicit rule: owned by `org.openjfx`; 3 other group(s) rejected]
  A * org.openjfx                          2018-08..2026-11 25.0.5.1             |...=================|
  ?   io.github.palexdev                   2026-11..2026-12 27.2                 |...................=|
  R   org.glavo.hmcl.openjfx               2022-08..2026-08 25.0.4-linux-riscv64 |...........========.|
  R   org.jfxcore                          2022-06..2022-07 18-ea+1              |..........==........|
kotlin.reflect  [explicit rule: owned by `org.jetbrains.kotlin`; 68 other group(s) rejected]
  A * org.jetbrains.kotlin                 2019-01..2026-12 2.5.0                |....================|
  R   org.apache.pinot                     2025-09..2026-10 1.6.0                |.................===|
  ?   io.microservices.tools.canvas        2026-10..2026-10 0.15.0.RELEASE       |...................=|
  ?   com.utopia-rise                      2026-08..2026-10 1.0.0-rc3            |..................==|
  ?   org.octopusden.octopus.infrastructure 2026-07..2026-07 3.0.8                |..................=.|
  ?   io.github.barqdb.kotlin              2026-07..2026-07 4.1.0                |..................=.|
    + 63 more: io.github.rodrigotimoteo, com.airbnb.viaduct, io.github.abdullahkhan118, io.github.tobi-laa, io.github.kshulzh.kefir, io.github.xilinjia.krdb, io.github.snow1026, com.browserstack, com.simprints.realm.kotlin, org.pkl-lang, com.statsig, com.infomaniak.realm.kotlin, (+51 more)
kotlin.stdlib.jdk7  [explicit rule: owned by `org.jetbrains.kotlin`; 23 other group(s) rejected]
  A * org.jetbrains.kotlin                 2019-01..2026-12 2.5.0                |....================|
  ?   org.octopusden.octopus.jira          2026-06..2026-10 2.1.3                |..................==|
  ?   me.bechberger                        2026-06..2026-10 0.0.10               |..................==|
  R   com.github.shynixn.mccoroutine       2024-08..2026-09 2.23.0               |..............======|
  R   io.pyroscope                         2025-04..2026-09 2.9.2                |................====|
  ?   net.maizegenetics                    2026-08..2026-08 5.2.98               |..................=.|
    + 18 more: io.github.zawarka03, com.kroegerama.openapi-kgen, io.github.team-sneakymouse, com.seanshubin.code.structure, me.xcue, org.partiql, io.github.wadoon.key, org.btmonier, com.slothiesmooth, com.slothiesmooth.links-detektor, hu.bme.mit.theta, dev.nelmin.spigot, (+6 more)
kotlinx.collections.immutable  [explicit rule: owned by `org.jetbrains`; 1 other group(s) rejected]
  ? * org.jetbrains.kotlinx                2026-07..2026-08 0.5.2                |..................=.|
  ?   org.jetbrains.kotlin                 2026-07..2026-12 2.5.0                |..................==|
  ?   com.salesforce.revoman               2026-08..2026-08 0.90.0               |..................=.|
kotlinx.coroutines.core  [explicit rule: owned by `org.jetbrains`; 24 other group(s) rejected]
  A * org.jetbrains.kotlinx                2023-03..2026-05 1.11.0               |............=======.|
  ?   org.jetbrains.kotlin                 2026-10..2026-12 2.5.0                |...................=|
  ?   org.scip-code                        2026-11..2026-11 0.14.2               |...................=|
  A   org.jetbrains.dokka                  2024-10..2026-11 2.3.0                |...............=====|
  R   com.airbnb.viaduct                   2026-05..2026-10 3.0.0                |..................==|
  ?   io.github.eilinwis                   2026-10..2026-10 1.0.0                |...................=|
    + 22 more: ca.acendas, love.forte.plugin.suspend-transform, org.jetbrains.intellij.deps.kotlinx, com.eygraber, org.openprojectx.java.dns, com.krillforge, org.openprojectx.hadoop.win, io.github.danbeldev, io.johnsonlee.kx, io.github.zimoyin, io.johnsonlee.exec, io.github.saumya-bhatt, (+10 more)
kotlinx.serialization.protobuf  [explicit rule: owned by `org.jetbrains`; 1 other group(s) rejected]
  A * org.jetbrains.kotlinx                2021-09..2026-11 1.13.0               |.........===========|
  ?   org.jetbrains.kotlin                 2026-01..2026-12 2.5.0                |.................===|
  R   org.danbrough.kotlinx                2022-09..2023-03 1.5.0                |...........==.......|
feign.slf4j  [explicit rule: owned by `io.github.openfeign`; 1 other group(s) rejected]
  ? * io.github.openfeign                  2023-02..2026-12 13.19                |............========|
  ?   org.apache.james                     2026-09..2026-09 3.9.1                |...................=|
feign.gson  [explicit rule: owned by `io.github.openfeign`; 2 other group(s) rejected]
  A * io.github.openfeign                  2023-02..2026-12 13.19                |............========|
  ?   com.licensespring                    2026-10..2026-11 2.32.0               |...................=|
  R   com.appdynamics                      2025-10..2025-10 25.08.1524           |.................=..|
kotlinx.serialization.cbor  [explicit rule: owned by `org.jetbrains`; 3 other group(s) rejected]
  A * org.jetbrains.kotlinx                2021-09..2026-11 1.13.0               |.........===========|
  ?   dev.sebastiano.spectre               2026-09..2026-11 0.10.0               |...................=|
  R   org.danbrough.kotlinx                2022-09..2023-03 1.5.0                |...........==.......|
  R   io.github.pluginloader               2022-01..2022-01 1.0.0                |..........=.........|
scala.library  [explicit rule: owned by `org.scala-lang`; 3 other group(s) rejected]
  A * org.scala-lang                       2018-03..2026-11 3.10.2-RC2           |..==================|
  ?   dev.propensive                       2026-08..2026-10 3.9.1-dev-p20        |..................==|
  ?   ch.epfl.lara                         2026-06..2026-09 3.10.1-RC1-bin-20260903-e1f9361-NIGHTLY |..................=.|
  R   com.github.xuwei-k                   2021-01..2021-01 2.13.3-bin-1ca7d14   |........=...........|
okhttp3  [explicit rule: owned by `com.squareup.okhttp3`; 11 other group(s) rejected]
  R * com.github.ljun20160606              2018-02..2018-02 3.10.0               |..=.................|
  R   org.eclipse.csi                      2026-03..2026-11 0.11.0               |..................==|
  ?   ai.suvir                             2026-11..2026-11 1.0.3                |...................=|
  ?   com.arcadedb                         2026-09..2026-11 26.11.1              |..................==|
  A   com.squareup.okhttp3                 2018-02..2026-10 4.12.1               |..==================|
  ?   com.huaweicloud                      2026-10..2026-10 3.26.9               |...................=|
    + 6 more: com.squareup.wire, org.testcontainers, io.github.mashanshui, com.huanli233.okhttp3-compat, io.github.sunny-chung, com.datadoghq.okhttp3
spring.batch.core  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.batch            2023-11..2026-11 6.1.0                |.............=======|
  ?   io.github.ltslab                     2026-10..2026-10 5.2.6-ltslab.2       |...................=|
spring.batch.infrastructure  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.batch            2023-11..2026-11 6.1.0                |.............=======|
  ?   io.github.ltslab                     2026-10..2026-10 5.2.6-ltslab.2       |...................=|
spring.integration.zip  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.integration      2023-05..2026-11 7.0.8                |............========|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.10-ltslab.1      |...................=|
spring.integration.ip  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.integration      2017-11..2026-11 7.2.0                |..==================|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.10-ltslab.1      |...................=|
spring.integration.jms  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.integration      2017-11..2026-11 7.0.8                |..==================|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.10-ltslab.1      |...................=|
spring.integration.syslog  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.integration      2017-11..2026-11 7.0.8                |..==================|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.10-ltslab.1      |...................=|
spring.integration.core  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.integration      2017-11..2026-11 7.0.8                |..==================|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.10-ltslab.1      |...................=|
spring.integration.file  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.integration      2017-11..2026-11 7.0.8                |..==================|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.10-ltslab.1      |...................=|
spring.integration.http  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.integration      2017-11..2026-11 7.0.8                |..==================|
  ?   io.github.ltslab                     2026-10..2026-10 6.5.10-ltslab.1      |...................=|
spring.security.oauth2.authorization.server  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.security.experimental 2020-08..2021-07 0.1.2                |.......===..........|
  A   org.springframework.security         2021-08..2026-11 7.0.9                |.........===========|
  ?   io.github.ltslab                     2026-10..2026-10 1.5.8-ltslab.2       |...................=|
  R   io.springboot.security               2022-06..2022-06 0.3.0                |..........=.........|
spring.amqp  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.amqp             2017-10..2026-11 4.1.3                |.===================|
  ?   io.github.ltslab                     2026-10..2026-10 3.2.12-ltslab.1      |...................=|
spring.rabbit  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.amqp             2017-10..2026-11 4.0.7                |.===================|
  ?   io.github.ltslab                     2026-10..2026-10 3.2.12-ltslab.1      |...................=|
spring.rabbit.junit  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.amqp             2017-10..2026-11 4.0.7                |.===================|
  ?   io.github.ltslab                     2026-10..2026-10 3.2.12-ltslab.1      |...................=|
spring.data.jpa  [explicit rule: owned by `org.springframework`; 2 other group(s) rejected]
  A * org.springframework.data             2017-10..2026-11 4.0.9                |.===================|
  ?   io.github.ltslab                     2026-10..2026-10 3.5.13-ltslab.2      |...................=|
  R   com.github.iherasymenko              2020-10..2020-11 2.3.4.2.RELEASE      |.......=............|
spring.data.rest.webmvc  [explicit rule: owned by `org.springframework`; 1 other group(s) rejected]
  ? * org.springframework.data             2017-10..2026-11 5.0.9                |.===================|
  ?   io.github.ltslab                     2026-10..2026-10 4.5.13-ltslab.2      |...................=|
reactor.core  [explicit rule: owned by `io.projectreactor`; 2 other group(s) rejected]
  ? * io.projectreactor                    2019-09..2026-11 3.8.9                |.....===============|
  ?   com.guicedee.modules.services        2026-08..2026-11 2.5.1                |..................==|
  ?   io.github.ltslab                     2026-10..2026-10 3.7.19-ltslab.1      |...................=|
reactor.netty.core  [explicit rule: owned by `io.projectreactor`; 2 other group(s) rejected]
  A * io.projectreactor.netty              2020-10..2026-11 1.4.0                |.......=============|
  ?   io.github.ltslab                     2026-10..2026-10 1.2.18-ltslab.1      |...................=|
  R   io.github.sunny-chung                2024-06..2024-06 1.1.20-patch1        |..............=.....|
reactor.netty.http  [explicit rule: owned by `io.projectreactor`; 2 other group(s) rejected]
  A * io.projectreactor.netty              2020-10..2026-11 1.4.0                |.......=============|
  ?   io.github.ltslab                     2026-10..2026-10 1.2.18-ltslab.1      |...................=|
  R   io.github.sunny-chung                2024-06..2024-06 1.1.20-patch1        |..............=.....|
reactor.netty.http.brave  [explicit rule: owned by `io.projectreactor`; 1 other group(s) rejected]
  ? * io.projectreactor.netty              2020-10..2026-11 1.3.9                |.......=============|
  ?   io.github.ltslab                     2026-10..2026-10 1.2.18-ltslab.1      |...................=|
kora.konvert.ksp.extension  [explicit rule: owned by `ru.tinkoff.kora`, `io.koraframework`; 0 other group(s) rejected]
  ? * ru.tinkoff.kora                      2026-07..2026-11 1.2.26               |..................==|
  ?   io.koraframework                     2026-08..2026-10 2.0.0.RC2            |..................==|
kora.s3.client.aws  [explicit rule: owned by `ru.tinkoff.kora`, `io.koraframework`; 0 other group(s) rejected]
  ? * ru.tinkoff.kora.experimental         2025-01..2026-11 1.2.26               |...............=====|
  ?   io.koraframework                     2026-08..2026-10 2.0.0.RC2            |..................==|
jul.to.slf4j  [explicit rule: owned by `org.slf4j`; 18 other group(s) rejected]
  A * org.slf4j                            2019-02..2026-09 2.0.20               |....================|
  ?   com.zonzonzon                        2026-09..2026-11 1.1.9                |...................=|
  R   net.finmath                          2025-11..2026-08 3.0.0                |.................==.|
  ?   io.github.zhouzhoucoder              2026-07..2026-07 6.0                  |..................=.|
  ?   xyz.hldev.libra-common               2026-06..2026-06 1.0.1                |..................=.|
  R   de.codecentric                       2024-01..2026-02 3.3.0                |.............=====..|
    + 13 more: io.github.davincilll, io.github.daone-dadp, io.kestra.plugin, io.github.tky0065, com.itxk.maven, io.github.srilathakarri, de.fraunhofer.iosb.ilt.faaast.registry, org.easypeelsecurity, io.github.tracedin, com.github.kaklakariada, com.tencent.cloud, org.conductoross, (+1 more)
com.sun.jna.platform  [explicit rule: owned by `net.java.dev.jna`; 2 other group(s) rejected]
  A * net.java.dev.jna                     2018-10..2026-06 5.19.1               |...================.|
  ?   com.guicedee.modules.services        2026-10..2026-11 2.5.1                |...................=|
  R   ch.reportingsoft.birt                2025-04..2025-07 5.17.0               |................=...|
org.dataloader  [explicit rule: owned by `com.graphql-java`; 2 other group(s) rejected]
  A * com.graphql-java                     2022-06..2026-11 0.0.0-2026-11-01T06-25-28-9a28f7d |..........==========|
  ?   com.guicedee.modules.services        2026-07..2026-11 2.5.1                |..................==|
  R   com.liferay                          2025-05..2025-05 3.2.0.JAKARTA-LIFERAY-PATCHED-1 |................=...|
kotlinx.coroutines.slf4j  [explicit rule: owned by `org.jetbrains`; 5 other group(s) rejected]
  A * org.jetbrains.kotlinx                2023-03..2026-05 1.11.0               |............=======.|
  ?   io.github.erenalpaslan               2026-08..2026-11 0.4.0                |..................==|
  A   org.jetbrains.intellij.deps.kotlinx  2025-09..2026-09 1.11.0-intellij-1    |.................===|
  R   jp.co.gahojin.thrifty                2025-02..2025-05 4.6.3                |................=...|
  R   io.github.vooft                      2024-09..2025-02 0.5.4                |...............=....|
  R   dev.suresh.kmp                       2024-06..2024-07 0.15.0               |..............=.....|
    + 1 more: xyz.block
kotlinx.coroutines.test.artifact_disambiguating_module  [explicit rule: owned by `org.jetbrains`; 0 other group(s) rejected]
  ? * org.jetbrains.kotlinx                2026-04..2026-05 1.11.0               |..................=.|
  ?   org.jetbrains.intellij.deps.kotlinx  2026-09..2026-09 1.11.0-intellij-1    |...................=|
kotlinx.coroutines.core.artifact_disambiguating_module  [explicit rule: owned by `org.jetbrains`; 0 other group(s) rejected]
  ? * org.jetbrains.kotlinx                2026-04..2026-05 1.11.0               |..................=.|
  ?   org.jetbrains.intellij.deps.kotlinx  2026-09..2026-09 1.11.0-intellij-1    |...................=|
imgui.app  [explicit rule: owned by `io.github.spair`; 1 other group(s) rejected]
  ? * io.github.spair                      2022-12..2026-07 1.92.7.1             |...........========.|
  ?   io.github.lionblazer                 2026-08..2026-08 1.92.5.1             |..................=.|
com.sun.tools.xjc  [explicit rule: owned by `org.glassfish.jaxb`; 4 other group(s) rejected]
  A * org.glassfish.jaxb                   2018-07..2019-01 2.3.2                |...==...............|
  ?   gov.nasa.pds                         2026-06..2026-06 3.2.1                |..................=.|
  R   com.sun.xml.bind                     2018-07..2026-05 4.0.9                |...================.|
  R   cn.lzgabel.jaxb.xml.bind             2022-03..2022-03 4.0.0                |..........=.........|
  R   com.github.shynixn                   2019-02..2019-02 1.0                  |....=...............|
```

## republisher (6)

Earliest owner is foreign to the module name while a natural-namespace owner is also present (shaded / repackaged jars).

- The earliest (current) owner's groupId is foreign to the module name: the name does not fall under it.
- A natural-namespace owner - a publisher whose groupId the module name does fall under - is also present.
- The foreign earliest owner is still globally active (a dormant one would be a relocation, see migration).
- Allow the natural owner; reject the foreign republisher.

| count | current owner | new owner(s) |
|---:|---|---|
| 1 | `com.github.ppodgorsek.email` | `org.apache.commons` |
| 1 | `com.sun.mail` | `jakarta.mail` |
| 1 | `io.github.pustike` | `org.apache.commons` |
| 1 | `io.github.shafthq` | `io.qameta.allure` |
| 1 | `io.sdks` | `com.univapay` |
| 1 | `org.glassfish.jaxb` | `com.sun.xml.bind` |

```
io.qameta.allure.cucumber8jvm  [republished by `io.github.shafthq` (still active); belongs to `io.qameta.allure`]
  ? * io.github.shafthq                    2026-10..2026-11 10.4.20261102        |...................=|
  ?   io.qameta.allure                     2026-11..2026-12 3.2.0                |...................=|
com.sun.xml.bind  [republished by `org.glassfish.jaxb` (still active); belongs to `com.sun.xml.bind`]
  R * org.glassfish.jaxb                   2018-07..2019-01 2.3.2                |...==...............|
  R   com.helger.schematron                2021-09..2026-12 11.2.0               |.........===========|
  ?   org.mock-server                      2026-11..2026-12 9.4.1                |...................=|
  R   gov.nasa.pds                         2021-10..2026-10 4.0.1                |.........===========|
  R   int.esa.ccsds.mo                     2025-08..2026-08 14.2                 |................===.|
  ?   com.checkmarx                        2026-06..2026-06 2026.2.32            |..................=.|
    + 33 more: com.sun.xml.bind, com.exasol, com.intuit.quickbooks-online, com.google.tsunami, io.github.azagniotov, com.liferay, org.opengis.cite, org.duracloud, edu.iris.dmc, br.com.swconsultoria, one.gfw, org.xtce, (+21 more)
org.apache.commons.csv  [republished by `io.github.pustike` (still active); belongs to `org.apache.commons`]
  ? * io.github.pustike                    2019-01..2019-07 1.7.0                |....==..............|
  ?   org.sonarsource.scanner.engine       2026-05..2026-11 13.23.0.7057         |..................==|
  ?   com.orientechnologies                2026-03..2026-11 3.2.58               |..................==|
  ?   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   org.apache.pinot                     2024-08..2026-10 1.6.0                |...............=====|
  ?   be.ugent.idlab.knows                 2025-09..2026-09 5.0.0                |.................===|
    + 10 more: org.testingisdocumenting.znai, io.kestra.plugin, org.apache.commons, xyz.ottr.lutra, org.jetbrains.kotlinx, com.wizzdi, io.telicent.jena.graphql, io.telicent.jena, org.apache.jena, com.guicedee.services
org.apache.commons.mail  [republished by `com.github.ppodgorsek.email` (still active); belongs to `org.apache.commons`]
  ? * com.github.ppodgorsek.email          2023-06..2023-06 2.0.0                |............=.......|
  ?   com.walmartlabs.concord.plugins.basic 2026-11..2026-11 2.47.0               |...................=|
  ?   io.prophecy                          2024-08..2026-09 4.0.0-ml-9.6.0       |...............====.|
  ?   org.apache.commons                   2023-12..2023-12 1.6.0                |.............=......|
jakarta.mail  [republished by `com.sun.mail` (still active); belongs to `jakarta.mail`]
  R * com.sun.mail                         2018-11..2025-07 2.0.2                |...==============...|
  ?   com.uchicom                          2026-11..2026-11 0.2.2                |...................=|
  ?   org.tinystruct                       2026-08..2026-09 1.7.32               |..................==|
  R   io.github.noeltoy                    2024-10..2026-08 1.2                  |...............====.|
  ?   org.cibseven.community.mail          2026-08..2026-08 2.2.0                |..................=.|
  ?   org.apache.manifoldcf                2026-07..2026-07 2.31                 |..................=.|
    + 8 more: com.randomnoun.db, org.eclipse.angus, jakarta.mail, org.camunda.bpm.extension, name.bychkov, io.gravitee.apim.rest.api.standalone, com.krux, com.guicedee.services
com.univapay.api  [republished by `io.sdks` (still active); belongs to `com.univapay`]
  ? * io.sdks                              2026-07..2026-09 1.0.3                |..................==|
  ?   com.univapay                         2026-08..2026-09 1.2.3                |..................==|
```

## migration (67)

The publishing groupId handed off over time (a rename or a relocation), so both coordinates are kept.

- Rename: a more-recent successor is the same project as the owner (a shared groupId prefix, or two shared leading segments).
- Relocation: the owner stopped at or before a credible successor took over (or the owner went globally dormant), and that successor itself owns the module namespace.
- Allow both old and new so history stays resolvable and `latest` is current.

| count | current owner | new owner(s) |
|---:|---|---|
| 12 | `org.hibernate` | `org.hibernate, org.hibernate.orm` |
| 11 | `org.graceframework` | `org.graceframework, org.graceframework.data` |
| 5 | `io.github.octofleet` | `io.github.octofleet, io.github.wordyarc` |
| 4 | `dev.langchain4j.cdi.mcp` | `dev.langchain4j.cdi.mcp, dev.langchain4j.cdi` |
| 4 | `dev.mohterbaord` | `dev.mohterbaord, dev.mohterbaord.fp4j` |
| 3 | `io.github.humbleui.skija` | `io.github.humbleui.skija, io.github.humbleui` |
| 3 | `software.visionary` | `software.visionary, software.visionary.spex` |
| 2 | `app.oreshkov.delva` | `app.oreshkov.delva, app.oreshkov.clikit` |
| 2 | `com.rainccup` | `com.rainccup, com.rainccup.jwkt` |
| 2 | `io.github.weir2010` | `io.github.weir2010, io.github.openfeign.querydsl` |
| 2 | `love.forte.simbot.logger` | `love.forte.simbot.logger, love.forte.simbot` |
| 1 | `com.aliyun.polardb2` | `com.aliyun.polardb2, com.aliyun` |
| 1 | `com.atlassian.commonmark` | `com.atlassian.commonmark, org.commonmark` |
| 1 | `com.pambrose` | `com.pambrose, com.pambrose.jev4k` |
| 1 | `com.peruncs.odbjca` | `com.peruncs.odbjca, com.peruncs` |

```
io.ekbatan.graalvm  [renamed `io.github.zyraz-io` -> `io.github.ekbatan-io` (latest 1.2.0)]
  ? * io.github.zyraz-io                   2026-05..2026-08 1.0.0                |..................=.|
  ?   io.github.ekbatan-io                 2026-08..2026-12 1.2.0                |..................==|
jakarta.activation  [relocated `com.sun.activation` -> `jakarta.activation` (latest 2.2.0-M3)]
  R * com.sun.activation                   2018-11..2021-02 2.0.1                |...======...........|
  A   jakarta.activation                   2018-11..2026-12 2.2.0-M3             |...=================|
  R   com.eed3si9n                         2025-04..2026-12 0.9.9                |................====|
  R   org.uma.jmetal                       2025-12..2026-12 8.0.1                |.................===|
  R   com.cognite.spark.datasource         2022-01..2026-12 3.26.1252            |..........==========|
  R   com.github.xeroapi                   2025-06..2026-12 19.0.0               |................====|
    + 40 more: org.tinystruct, com.newrelic.labs, com.typesafe.play, org.playframework, net.anotheria, org.kill-bill.billing, com.helger.schematron, org.takes, org.hpccsystems, ch.exense.step, io.github.dimabarbul, org.opengis.cite, (+28 more)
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
io.smallrye.common.annotation  [renamed `io.smallrye.common` -> `io.smallrye.reactive` (latest 4.1.2)]
  A * io.smallrye.common                   2022-05..2026-11 2.22.1               |..........==========|
  ?   io.smallrye.reactive                 2026-11..2026-12 4.1.2                |...................=|
  ?   org.tinystruct                       2026-10..2026-11 1.1.4                |...................=|
  R   io.quarkus                           2024-11..2025-07 3.25.0               |...............==...|
  R   dev.ikm.jpms                         2024-01..2024-08 1.8.0-r5             |.............===....|
  R   ch.nerdin                            2023-03..2023-03 1.0.0-alpha2         |............=.......|
    + 1 more: com.abavilla
com.pambrose.jev4k  [renamed `com.pambrose` -> `com.pambrose.jev4k` (latest 0.4.2)]
  ? * com.pambrose                         2026-09..2026-09 0.1.0                |...................=|
  ?   com.pambrose.jev4k                   2026-09..2026-11 0.4.2                |...................=|
com.querydsl.sql.vector  [renamed `io.github.weir2010` -> `io.github.openfeign.querydsl` (latest 7.8)]
  ? * io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
  ?   io.github.openfeign.querydsl         2026-11..2026-11 7.8                  |...................=|
com.querydsl.vector  [renamed `io.github.weir2010` -> `io.github.openfeign.querydsl` (latest 7.8)]
  ? * io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
  ?   io.github.openfeign.querydsl         2026-11..2026-11 7.8                  |...................=|
org.apache.commons.compress  [renamed `org.apache.commons` -> `org.apache.flink` (latest 1.20.6)]
  A * org.apache.commons                   2017-10..2025-07 1.28.0               |.================...|
  R   org.apache.flink                     2024-03..2026-11 1.20.6               |..............======|
  R   org.onebusaway                       2026-01..2026-11 2.7.3                |.................===|
  R   org.apache.beam                      2024-06..2026-11 2.78.0               |..............======|
  R   com.mobidevelop.robovm               2024-02..2026-11 3.0.1                |..............======|
  R   org.apache.druid.extensions          2024-02..2026-11 39.0.0               |..............======|
    + 40 more: org.apache.parquet, org.apache.pinot, io.spicelabs, com.alibaba.ververica, org.apache.grails, com.alibaba.hologres, com.io7m.montarre, io.github.trethore, com.google.cloud.flink, com.github.broadinstitute, org.eclipse.tahu, com.codenameone, (+28 more)
org.hibernate.orm.envers  [renamed `org.hibernate` -> `org.hibernate.orm` (latest 8.0.0.CR2)]
  A * org.hibernate                        2018-01..2026-06 5.3.39.Final         |..=================.|
  A   org.hibernate.orm                    2019-11..2026-11 8.0.0.CR2            |.....===============|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
org.hibernate.orm.hikaricp  [renamed `org.hibernate` -> `org.hibernate.orm` (latest 8.0.0.CR2)]
  A * org.hibernate                        2018-01..2026-06 5.3.39.Final         |..=================.|
  A   org.hibernate.orm                    2018-12..2026-11 8.0.0.CR2            |....================|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
org.hibernate.orm.jcache  [renamed `org.hibernate` -> `org.hibernate.orm` (latest 8.0.0.CR2)]
  A * org.hibernate                        2018-01..2026-06 5.3.39.Final         |..=================.|
  A   org.hibernate.orm                    2019-11..2026-11 8.0.0.CR2            |.....===============|
  R   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
  R   com.guicedee.services                2019-11..2022-02 1.2.2.1-jre17        |.....======.........|
org.hibernate.orm.micrometer  [renamed `org.hibernate` -> `org.hibernate.orm` (latest 8.0.0.CR2)]
  A * org.hibernate                        2020-12..2023-02 5.6.15.Final         |.......======.......|
  A   org.hibernate.orm                    2021-03..2026-11 8.0.0.CR2            |........============|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
org.hibernate.orm.spatial  [renamed `org.hibernate` -> `org.hibernate.orm` (latest 8.0.0.CR2)]
  A * org.hibernate                        2018-01..2026-06 5.3.39.Final         |..=================.|
  A   org.hibernate.orm                    2021-10..2026-11 8.0.0.CR2            |.........===========|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
org.hibernate.orm.testing  [renamed `org.hibernate` -> `org.hibernate.orm` (latest 8.0.0.CR2)]
  A * org.hibernate                        2018-01..2026-06 5.3.39.Final         |..=================.|
  A   org.hibernate.orm                    2018-12..2026-11 8.0.0.CR2            |....================|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
org.hibernate.orm.agroal  [renamed `org.hibernate` -> `org.hibernate.orm` (latest 8.0.0.CR2)]
  A * org.hibernate                        2018-02..2026-06 5.3.39.Final         |..=================.|
  A   org.hibernate.orm                    2018-12..2026-11 8.0.0.CR2            |....================|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
org.hibernate.orm.c3p0  [renamed `org.hibernate` -> `org.hibernate.orm` (latest 8.0.0.CR2)]
  A * org.hibernate                        2018-01..2026-06 5.3.39.Final         |..=================.|
  A   org.hibernate.orm                    2018-12..2026-11 8.0.0.CR2            |....================|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
  R   com.guicedee.modules.services        2026-04..2026-04 2.0.0-RC10           |..................=.|
  R   com.guicedee.services                2020-07..2022-02 1.2.2.1-jre17        |.......====.........|
org.hibernate.orm.graalvm  [renamed `org.hibernate` -> `org.hibernate.orm` (latest 8.0.0.CR2)]
  A * org.hibernate                        2020-02..2023-02 5.6.15.Final         |......=======.......|
  A   org.hibernate.orm                    2020-04..2026-11 8.0.0.CR2            |......==============|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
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
com.aliyun.polardb2.jdbc  [renamed `com.aliyun.polardb2` -> `com.aliyun` (latest 42.5.7.0.16.3)]
  ? * com.aliyun.polardb2                  2026-07..2026-07 42.5.7.0.15          |..................=.|
  ?   com.aliyun                           2026-07..2026-11 42.5.7.0.16.3        |..................==|
dev.kaiquebt.anycall  [renamed `dev.kaiquebt` -> `dev.kaiquebt.anycall` (latest 0.11.0)]
  ? * dev.kaiquebt                         2026-06..2026-06 0.1.1                |..................=.|
  ?   dev.kaiquebt.anycall                 2026-08..2026-11 0.11.0               |..................==|
grace.datastore.gorm.bson  [renamed `org.graceframework` -> `org.graceframework.data` (latest 2025.0.0-M2)]
  ? * org.graceframework                   2026-11..2026-11 2024.2.0             |...................=|
  ?   org.graceframework.data              2026-11..2026-11 2025.0.0-M2          |...................=|
grace.datastore.gorm.mongodb  [renamed `org.graceframework` -> `org.graceframework.data` (latest 2025.0.0-M2)]
  ? * org.graceframework                   2026-11..2026-11 2024.2.0             |...................=|
  ?   org.graceframework.data              2026-11..2026-11 2025.0.0-M2          |...................=|
grace.datastore.gorm.hibernate  [renamed `org.graceframework` -> `org.graceframework.data` (latest 2025.0.0-M1)]
  ? * org.graceframework                   2026-11..2026-11 2024.2.0             |...................=|
  ?   org.graceframework.data              2026-11..2026-11 2025.0.0-M1          |...................=|
grace.datastore.core  [renamed `org.graceframework` -> `org.graceframework.data` (latest 2025.0.0-M2)]
  ? * org.graceframework                   2026-11..2026-11 2024.2.0             |...................=|
  ?   org.graceframework.data              2026-11..2026-11 2025.0.0-M2          |...................=|
grace.datastore.gorm  [renamed `org.graceframework` -> `org.graceframework.data` (latest 2025.0.0-M2)]
  ? * org.graceframework                   2026-11..2026-11 2024.2.0             |...................=|
  ?   org.graceframework.data              2026-11..2026-11 2025.0.0-M2          |...................=|
grace.datastore.gorm.async  [renamed `org.graceframework` -> `org.graceframework.data` (latest 2025.0.0-M2)]
  ? * org.graceframework                   2026-11..2026-11 2024.2.0             |...................=|
  ?   org.graceframework.data              2026-11..2026-11 2025.0.0-M2          |...................=|
grace.datastore.gorm.support  [renamed `org.graceframework` -> `org.graceframework.data` (latest 2025.0.0-M2)]
  ? * org.graceframework                   2026-11..2026-11 2024.2.0             |...................=|
  ?   org.graceframework.data              2026-11..2026-11 2025.0.0-M2          |...................=|
grace.datastore.gorm.tck  [renamed `org.graceframework` -> `org.graceframework.data` (latest 2025.0.0-M2)]
  ? * org.graceframework                   2026-11..2026-11 2024.2.0             |...................=|
  ?   org.graceframework.data              2026-11..2026-11 2025.0.0-M2          |...................=|
grace.datastore.gorm.test  [renamed `org.graceframework` -> `org.graceframework.data` (latest 2025.0.0-M2)]
  ? * org.graceframework                   2026-11..2026-11 2024.2.0             |...................=|
  ?   org.graceframework.data              2026-11..2026-11 2025.0.0-M2          |...................=|
grace.datastore.gorm.validation  [renamed `org.graceframework` -> `org.graceframework.data` (latest 2025.0.0-M2)]
  ? * org.graceframework                   2026-11..2026-11 2024.2.0             |...................=|
  ?   org.graceframework.data              2026-11..2026-11 2025.0.0-M2          |...................=|
grace.datastore.web  [renamed `org.graceframework` -> `org.graceframework.data` (latest 2025.0.0-M2)]
  ? * org.graceframework                   2026-11..2026-11 2024.2.0             |...................=|
  ?   org.graceframework.data              2026-11..2026-11 2025.0.0-M2          |...................=|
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
org.apache.wicket.metrics  [renamed `org.apache.wicket.experimental.wicket9` -> `org.apache.wicket.experimental.wicket11` (latest 11.0.0)]
  A * org.apache.wicket.experimental.wicket9 2019-04..2026-10 0.37                 |....================|
  ?   org.apache.wicket.experimental.wicket11 2026-11..2026-11 11.0.0               |...................=|
  A   org.apache.wicket.experimental.wicket10 2024-05..2026-10 10.12.0              |..............======|
simbot.logger.slf4j2impl  [renamed `love.forte.simbot.logger` -> `love.forte.simbot` (latest 5.0.0-Alpha2)]
  ? * love.forte.simbot.logger             2024-01..2026-05 5.0.0-Preview2       |.............======.|
  ?   love.forte.simbot                    2026-06..2026-10 5.0.0-Alpha2         |..................==|
simbot.logger  [renamed `love.forte.simbot.logger` -> `love.forte.simbot` (latest 5.0.0-Alpha2)]
  ? * love.forte.simbot.logger             2024-01..2026-05 5.0.0-Preview2       |.............======.|
  ?   love.forte.simbot                    2026-06..2026-10 5.0.0-Alpha2         |..................==|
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
dev.langchain4j.cdi.mcp.server  [renamed `dev.langchain4j.cdi.mcp` -> `dev.langchain4j.cdi` (latest 1.5.1)]
  ? * dev.langchain4j.cdi.mcp              2026-10..2026-10 1.5.0                |...................=|
  ?   dev.langchain4j.cdi                  2026-10..2026-10 1.5.1                |...................=|
dev.langchain4j.cdi.mcp.buildcompatible  [renamed `dev.langchain4j.cdi.mcp` -> `dev.langchain4j.cdi` (latest 1.5.1)]
  ? * dev.langchain4j.cdi.mcp              2026-10..2026-10 1.5.0                |...................=|
  ?   dev.langchain4j.cdi                  2026-10..2026-10 1.5.1                |...................=|
dev.langchain4j.cdi.mcp.invoker.cdi41  [renamed `dev.langchain4j.cdi.mcp` -> `dev.langchain4j.cdi` (latest 1.5.1)]
  ? * dev.langchain4j.cdi.mcp              2026-10..2026-10 1.5.0                |...................=|
  ?   dev.langchain4j.cdi                  2026-10..2026-10 1.5.1                |...................=|
dev.langchain4j.cdi.mcp.portable  [renamed `dev.langchain4j.cdi.mcp` -> `dev.langchain4j.cdi` (latest 1.5.1)]
  ? * dev.langchain4j.cdi.mcp              2026-10..2026-10 1.5.0                |...................=|
  ?   dev.langchain4j.cdi                  2026-10..2026-10 1.5.1                |...................=|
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

## fork (277)

A cross-org coordinate publishes the same name while the original owner is still active.

- A more-recent cross-org coordinate (a successor) publishes the same name while the original is still active.
- The earliest publisher is itself a credible owner: it owns the module namespace, or is the closest groupId to it.
- Keep the original owner; reject the fork.

_Showing the 200 most recently active of 277. For the full list, emit the SetOwners file: `-Djenesis.crawler.drift.emit=fork`._

```
com.fasterxml.jackson.core  [fork: keep `com.fasterxml.jackson.core`, `org.evomaster` still publishes the name]
  A * com.fasterxml.jackson.core           2017-09..2026-11 2.21.9               |.===================|
  R   org.evomaster                        2024-04..2026-12 6.3.0                |..............======|
  R   com.google.cloud.bigdataoss          2021-11..2026-12 hadoop3-2.2.36       |.........===========|
  R   com.treasuredata                     2024-05..2026-12 1.3.0                |..............======|
  R   org.wso2.am.microgw                  2022-08..2026-12 3.2.13               |...........=========|
  R   org.wildfly.security                 2022-07..2026-12 2.10.0.CR1           |...........=========|
    + 416 more: com.algolia, org.jboss.pnc.maven-manipulator, io.orqueio.spin, io.deephaven, org.incenp, com.aliyun.lindorm, org.apache.flink, com.liquibase.ext, org.eximeebpms.spin, tech.streamfusion, org.cibseven.spin, org.operaton.spin, (+404 more)
org.jsoup  [fork: keep `org.jsoup`, `io.get-coursier` still publishes the name]
  A * org.jsoup                            2018-04..2026-11 1.24.1               |..==================|
  R   io.get-coursier                      2024-02..2026-12 2.1.16               |..............======|
  R   com.sonatype.clm                     2026-04..2026-12 3.1.0-01             |..................==|
  ?   com.testzombie                       2026-09..2026-12 1.4.1                |..................==|
  ?   io.crysknife.ui                      2026-08..2026-12 0.12                 |..................==|
  ?   dev.jbang                            2026-11..2026-11 0.144.0              |...................=|
    + 51 more: org.scala-sbt, io.github.shafthq, ai.askamerica, io.github.algomaster99, org.apache.tika, software.amazon.jdbc, io.yupiik.maven, com.github.tsantalis, io.github.cmu-phil, org.jetbrains.dokka, org.graylog2, org.jboss.pnc.ant-manipulator, (+39 more)
com.fasterxml.jackson.databind  [fork: keep `com.fasterxml.jackson.core`, `com.icegreen` still publishes the name]
  A * com.fasterxml.jackson.core           2017-09..2026-11 2.21.9               |.===================|
  R   com.icegreen                         2023-11..2026-12 2.1.17               |.............=======|
  ?   io.youtrackdb                        2026-10..2026-12 0.5.0-beta-2026-12-05 |...................=|
  ?   io.github.memran                     2026-12..2026-12 1.0.0                |...................=|
  ?   org.finos.legend.engine              2026-10..2026-12 5.5.1                |...................=|
  ?   org.wildfly.galleon-plugins          2026-09..2026-12 8.2.4.Final          |..................==|
    + 490 more: io.github.nanofuzz, cz.bliksoft.java, io.github.jarredhj0214, io.github.quantumquestx, com.debugbundle, com.oceanbase, org.apache.tinkerpop, org.apache.tika, org.jboss.galleon, uk.co.spudsoft, org.kendar.llm, org.apache.seatunnel, (+478 more)
org.slf4j  [fork: keep `org.slf4j`, `io.github.tomas-samek` still publishes the name]
  A * org.slf4j                            2017-04..2026-09 2.0.20               |====================|
  ?   io.github.tomas-samek                2026-10..2026-12 0.8.1                |...................=|
  ?   com.github.oshi                      2026-11..2026-12 7.8.2                |...................=|
  ?   io.github.davidarthurcole.daetekt    2026-11..2026-12 2.1.1-dae.2.5.0      |...................=|
  ?   com.axondatabase                     2026-09..2026-12 1.0.4                |..................==|
  R   org.craftercms.mariaDB4j             2024-04..2026-12 3.4.0.0              |..............======|
    + 343 more: dev.jdogo, org.eclipse.jetty.ee9, org.eclipse.jetty.ee8, org.eclipse.jetty.ee10, com.launchdarkly, org.wildfly.core, enterprises.iwakura, io.github.martinhickson, com.helger.phoxtrot, com.github.nhenneaux.jersey.jetty.http2, com.databricks, com.sportradar.livedata.sdk, (+331 more)
org.apache.xmlgraphics.fop.core  [fork: keep `org.apache.xmlgraphics`, `org.docx4j` still publishes the name]
  ? * org.apache.xmlgraphics               2024-10..2026-10 2.12                 |...............=====|
  ?   org.docx4j                           2026-09..2026-12 2.12-docx4j.3        |...................=|
org.apache.xmlgraphics.fop  [fork: keep `org.apache.xmlgraphics`, `org.docx4j` still publishes the name]
  ? * org.apache.xmlgraphics               2024-10..2026-10 2.12                 |...............=====|
  ?   org.docx4j                           2026-09..2026-12 2.12-docx4j.3        |...................=|
org.apache.xmlgraphics.fop.events  [fork: keep `org.apache.xmlgraphics`, `org.docx4j` still publishes the name]
  ? * org.apache.xmlgraphics               2024-10..2026-10 2.12                 |...............=====|
  ?   org.docx4j                           2026-09..2026-12 2.12-docx4j.3        |...................=|
org.apache.xmlgraphics.fop.util  [fork: keep `org.apache.xmlgraphics`, `org.docx4j` still publishes the name]
  ? * org.apache.xmlgraphics               2024-10..2026-10 2.12                 |...............=====|
  ?   org.docx4j                           2026-09..2026-12 2.12-docx4j.3        |...................=|
org.graalvm.js  [fork: keep `org.graalvm.js`, `io.youtrackdb` still publishes the name]
  A * org.graalvm.js                       2018-10..2026-11 25.6.5.1             |...=================|
  ?   io.youtrackdb                        2026-10..2026-12 0.5.0-beta-2026-12-05 |...................=|
  R   org.hl7.fhir.publisher               2025-02..2026-12 3.0.9                |................====|
  R   de.caluga                            2026-01..2026-11 6.3.17               |.................===|
  R   io.vertx                             2026-05..2026-11 5.2.3                |..................==|
  R   ca.ibodrov.concord                   2023-10..2026-10 2.0.6                |.............=======|
    + 15 more: lat.sofis.biobpm, com.walmartlabs.concord.runtime.v2, com.walmartlabs.concord, com.walmartlabs.concord.k8s, com.walmartlabs.concord.runtime.v1, org.cibseven.bpm, dev.ybrig.ck8s.cli, org.noear, io.hyperfoil.tools, com.soartech, io.github.neofreko, org.graphwalker, (+3 more)
io.netty.internal.tcnative  [fork: keep `io.netty`, `com.google.cloud` still publishes the name]
  A * io.netty                             2021-10..2026-11 2.0.86.Final         |.........===========|
  R   com.google.cloud                     2025-06..2026-12 2.51.0               |................====|
  R   org.finos.legend.engine              2026-01..2026-12 5.5.1                |.................===|
  R   app.cash.backfila                    2025-04..2026-12 2026.12.03.182512-22fe058 |................====|
  ?   org.finos.timebase-ce                2026-12..2026-12 6.2.36               |...................=|
  R   com.google.cloud.bigdataoss          2025-10..2026-12 3.0.25               |.................===|
    + 95 more: io.github.fahara02, com.google.api-ads, com.datastrato, io.milvus, com.graftcode, io.camunda.connector, com.instaclustr, com.google.cloud.bigtable, com.google.appengine, com.tsurugidb.iceaxe, com.tsurugidb.tsubakuro, org.apache.flink, (+83 more)
org.jspecify  [fork: keep `org.jspecify`, `com.snowflake` still publishes the name]
  A * org.jspecify                         2021-07..2026-07 1.0.1                |.........==========.|
  ?   com.snowflake                        2026-11..2026-12 4.5.0                |...................=|
  R   io.cryostat                          2025-03..2026-12 0.8.0                |................====|
  ?   io.zeebe.redis                       2026-12..2026-12 8.10.1               |...................=|
  R   org.jboss.elemento                   2025-10..2026-12 2.6.1                |.................===|
  R   org.wiremock.extensions              2025-02..2026-12 0.11.0               |................====|
    + 74 more: dev.zacsweers.metro, io.crysknife, io.crysknife.ui, tech.ytsaurus.flyt.connectors.ytsaurus, org.treblereel.gwt.json.mapper, io.github.openfeign.querydsl, com.power4j.fist4, io.sapl, io.github.openfeign.fluentq, org.souther-lang, io.camunda, com.vertispan.tsdefs, (+62 more)
com.carrotsearch.hppc  [fork: keep `com.carrotsearch`, `org.teavm` still publishes the name]
  A * com.carrotsearch                     2020-12..2026-11 0.13.0               |.......=============|
  R   org.teavm                            2024-12..2026-12 0.17.1               |...............=====|
  ?   io.github.jarrunner.teavm            2026-10..2026-12 0.17.0-jr.1          |...................=|
org.mozilla.rhino  [fork: keep `org.mozilla`, `org.teavm` still publishes the name]
  A * org.mozilla                          2021-11..2026-10 1.9.2                |.........===========|
  ?   org.teavm                            2026-10..2026-12 0.17.1               |...................=|
  ?   io.github.jarrunner.teavm            2026-10..2026-12 0.17.0-jr.1          |...................=|
  R   org.mock-server                      2026-05..2026-10 9.2.0                |..................==|
  R   org.bidib.com.github.markusbernhardt 2026-02..2026-02 2.0.0                |.................=..|
  R   org.meeuw                            2025-12..2025-12 1.0                  |.................=..|
org.jetbrains.annotations  [fork: keep `org.jetbrains`, `com.kinetica` still publishes the name]
  A * org.jetbrains                        2018-09..2026-02 26.1.0               |...===============..|
  R   com.kinetica                         2025-09..2026-12 7.2.3.35             |.................===|
  R   com.qcloud.cos                       2024-03..2026-12 1.6.2.2              |..............======|
  ?   io.split                             2026-06..2026-11 1.0.0-beta4          |..................==|
  ?   net.finmath                          2026-08..2026-11 4.0.4                |..................==|
  R   com.microsoft.azure.kusto            2025-10..2026-11 7.1.5                |.................===|
    + 78 more: systems.manifold, io.deephaven, me.bechberger, de.fraunhofer.iosb.ilt.FROST-Server, io.github.4rg0n, de.tubyoub, beer.devs, io.github.alepandocr, io.github.nbauma109, io.github.happybavarian07, org.jam4s, io.streamthoughts, (+66 more)
com.fasterxml.jackson.annotation  [fork: keep `com.fasterxml.jackson.core`, `com.kinetica` still publishes the name]
  A * com.fasterxml.jackson.core           2017-09..2026-11 2.23                 |.===================|
  R   com.kinetica                         2024-08..2026-12 7.2.3.35             |..............======|
  ?   io.github.damienmiheev               2026-11..2026-12 0.1.8                |...................=|
  R   io.github.techelliiptica             2026-02..2026-12 4.0.27               |.................===|
  R   io.orangebeard                       2023-04..2026-12 3.0.3                |............========|
  R   com.gu.play-secret-rotation          2021-12..2026-12 23.0.1               |.........===========|
    + 476 more: com.yahoo.vespa, com.smartystreets.api, org.modeljars, ch.admin.swiyu, org.mock-server, com.silanis.esl, com.heroku, io.orqueio.bpm, com.adobe.cq, com.deployagram, net.masterthought, software.xdev.mockserver, (+464 more)
io.netty.buffer  [fork: keep `io.netty`, `org.opendaylight.controller` still publishes the name]
  A * io.netty                             2017-12..2026-11 4.1.141.Final        |..==================|
  R   org.opendaylight.controller          2025-07..2026-12 11.0.7               |................====|
  ?   com.datastrato                       2026-09..2026-12 experimental-1.13.1  |...................=|
  R   org.apache.flink                     2026-01..2026-11 2.3.1                |.................===|
  R   org.apache.polaris                   2025-07..2026-11 1.9.1                |................====|
  ?   com.buralotech.oss.identifier        2026-10..2026-11 3.3.0                |...................=|
    + 27 more: com.github.marks-yag, org.apache.tika, org.apache.arrow, cn.itsub, io.krabka, com.spiraldb, com.urbanairship, net.neoforged.jst, org.opendaylight.jsonrpc, org.apache.iceberg, com.exness, top.shouldbe, (+15 more)
io.netty.handler  [fork: keep `io.netty`, `eu.michael-simons.neo4j` still publishes the name]
  A * io.netty                             2017-12..2026-11 4.1.141.Final        |..==================|
  R   eu.michael-simons.neo4j              2025-07..2026-12 4.4.0                |................====|
  ?   io.vitess                            2026-09..2026-12 24.0.6               |..................==|
  ?   io.camunda.connector                 2026-06..2026-12 8.6.41               |..................==|
  R   org.apache.flink                     2026-01..2026-11 3.8.8-21.1           |.................===|
  ?   io.github.ktestify                   2026-11..2026-11 1.2.10               |...................=|
    + 9 more: org.apache.tika, eu.exeris, org.apache.storm, org.openidentityplatform.opendj, org.apache.fluss, io.github.ousatov-ua, io.kestra.plugin, org.lucee, com.luhuiguo.netty
info.picocli  [fork: keep `info.picocli`, `com.helger.schematron` still publishes the name]
  A * info.picocli                         2017-10..2025-04 4.7.7                |.================...|
  ?   com.helger.schematron                2026-11..2026-12 11.2.0               |...................=|
  R   org.primefaces                       2021-09..2026-12 16.0.4               |.........===========|
  ?   com.julien-dubois.bootui             2026-09..2026-11 2.6.0                |..................==|
  ?   run.endive                           2026-06..2026-11 1.3.0                |..................==|
  ?   ru.curs                              2026-07..2026-11 4.1                  |..................==|
    + 173 more: org.eclipse.csi, org.apache.tika, com.log10x, com.github.toolarium, com.cedzlabs.java.ctx, com.cedzlabs, io.github.a-n-o-d-e-r, com.helger, org.keycloak, com.bioinceptionlabs, io.github.pgdro, gg.jte, (+161 more)
org.graalvm.truffle  [fork: keep `org.graalvm.truffle`, `io.camunda.connectors.community` still publishes the name]
  A * org.graalvm.truffle                  2018-10..2026-11 25.6.5.1             |...=================|
  R   io.camunda.connectors.community      2024-11..2026-12 2.3.1                |...............=====|
  ?   org.workflomics                      2026-11..2026-11 2.7.0                |...................=|
  ?   ai.ravenroot                         2026-09..2026-11 0.9.0-alpha.1        |..................==|
  ?   cn.itrondi.plugin                    2026-10..2026-10 23.1.6-ap2           |...................=|
  R   com.arcadedb                         2025-12..2026-10 26.10.1              |.................===|
    + 32 more: ai.mindconnect, ai.looktech, org.helixflo, com.liquibase.ext, com.walmartlabs.concord.k8s, com.walmartlabs.concord, com.walmartlabs.concord.runtime.v1, com.walmartlabs.concord.runtime.v2, io.knish, io.hyperfoil.tools, org.opensearch.migrations.trafficcapture, sh.oso, (+20 more)
com.google.errorprone.annotations  [fork: keep `com.google.errorprone`, `io.github.dfa1.vortex` still publishes the name]
  A * com.google.errorprone                2019-12..2026-11 2.53.0               |.....===============|
  ?   io.github.dfa1.vortex                2026-10..2026-12 0.21.2               |...................=|
  R   org.checkerframework                 2024-10..2026-12 4.5.0                |...............=====|
  R   io.okdp                              2025-01..2026-11 1.4.4                |...............=====|
  R   org.apache.seatunnel                 2024-10..2026-11 3.1.0                |...............=====|
  R   com.facebook.presto                  2025-02..2026-11 0.300                |...............=====|
    + 61 more: com.jasonwjones.hyperion.vess, edu.uky.cs.nil.tt, com.salesforce.multicloudj, org.apache.spark, io.github.iztou, edu.uky.cs.nil, com.palantir.hadoop-crypto2, au.com.integradev.samples, io.github.ai-dos-tr, com.google.googlejavaformat, io.github.de-tu-dresden-inf-lat, com.clickzetta, (+49 more)
org.htmlunit.csp  [fork: keep `org.htmlunit`, `com.nordstrom.ui-tools` still publishes the name]
  ? * org.htmlunit                         2026-05..2026-11 5.9.0                |..................==|
  ?   com.nordstrom.ui-tools               2026-12..2026-12 4.54.0               |...................=|
com.samskivert.jmustache  [fork: keep `com.samskivert`, `dev.getelements.elements` still publishes the name]
  A * com.samskivert                       2019-07..2026-12 1.17                 |.....===============|
  ?   dev.getelements.elements             2026-08..2026-12 3.8.17-rc-7          |..................==|
  R   io.swagger.codegen.v3                2022-02..2023-02 3.0.41               |..........===.......|
  R   io.garam                             2020-11..2020-11 0.4                  |.......=............|
io.netty.codec.http2  [fork: keep `io.netty`, `com.applitools` still publishes the name]
  A * io.netty                             2017-12..2026-11 4.1.141.Final        |..==================|
  R   com.applitools                       2026-05..2026-12 5.96.1               |..................==|
  ?   com.google.cloud.spark               2026-12..2026-12 0.27.2               |...................=|
  ?   com.datastrato                       2026-09..2026-12 experimental-1.13.1  |...................=|
  ?   org.openjproxy                       2026-08..2026-12 1.2.0-M2             |..................==|
  ?   io.camunda.connector                 2026-06..2026-12 8.7.37               |..................==|
    + 16 more: org.opendaylight.gnmi, io.etcd, com.spiraldb, org.apache.spark, org.apache.iceberg, org.apache.gravitino, org.eclipse.ditto, io.github.jdbc-armour, io.github.cstopyak, it.neckar.open, net.xdob.ratly, io.micronaut.testresources, (+4 more)
com.fasterxml.jackson.jakarta.rs.json  [fork: keep `com.fasterxml.jackson.jakarta.rs`, `org.finos.legend.depot` still publishes the name]
  A * com.fasterxml.jackson.jakarta.rs     2021-07..2026-11 2.21.9               |.........===========|
  ?   org.finos.legend.depot               2026-11..2026-12 3.1.0                |...................=|
  ?   org.finos.legend.sdlc                2026-10..2026-11 1.1.0                |...................=|
  ?   io.smartdatalake                     2026-10..2026-10 8.2.0                |...................=|
  R   org.apache.tika                      2023-12..2026-10 3.3.3                |.............=======|
  R   ch.exense.step                       2022-10..2026-09 3.30.4               |...........=========|
    + 16 more: ch.exense.step.library, com.inteligr8.activiti, com.phonepe.sentinel-ai, org.eclipse.tractusx.edc, org.ow2.petals.samples.rest.edm, dev.getelements.elements, org.eclipse.edc.huawei, org.eclipse.edc.aws, org.eclipse.edc, io.nflow, com.brightsparklabs, io.trino.gateway, (+4 more)
ch.randelshofer.fastdoubleparser  [fork: keep `ch.randelshofer`, `org.jruby` still publishes the name]
  A * ch.randelshofer                      2022-11..2024-11 2.0.1                |...........=====....|
  ?   org.jruby                            2026-07..2026-12 10.1.3.1             |..................==|
  R   za.co.absa.spline.agent.spark        2023-06..2026-08 2.4.0                |............=======.|
  R   org.apache.inlong                    2023-10..2026-08 2.4.0                |.............======.|
  R   com.clickzetta                       2024-08..2026-07 2.0.1                |...............====.|
  R   software.amazon.smithy.java          2026-05..2026-06 1.4.0                |..................=.|
    + 33 more: io.github.solven-eu.pepper, org.metafacture, org.jetbrains.kotlinx.dataframe, com.cjbooms, io.github.cmu-phil, io.github.hkarthik7, io.kestra.plugin, io.trino, org.apache.arrow, com.databricks, org.sonarsource.text, org.openrewrite, (+21 more)
org.apache.commons.lang3  [fork: keep `org.apache.commons`, `org.finos.timebase-ce` still publishes the name]
  A * org.apache.commons                   2017-06..2026-11 3.22.0               |.===================|
  ?   org.finos.timebase-ce                2026-12..2026-12 6.2.36               |...................=|
  R   org.tillerino.jagger                 2026-04..2026-12 0.10.2               |..................==|
  ?   com.power4j.fist4                    2026-12..2026-12 4.0.0-rc4            |...................=|
  R   edu.kit.kastel.sdq                   2025-10..2026-12 0.8.7                |.................===|
  R   org.polypheny                        2024-05..2026-12 3.3                  |..............======|
    + 115 more: com.aliyun.odps, org.conductoross, com.sngular, io.crysknife.ui, com.ubs-hainer, com.equinor.neqsim, org.apache.flink, com.blazemeter.jmeter, com.liquibase.ext, no.entur, org.commonjava.atlas, com.ascentstream.pulsar, (+103 more)
org.junit.jupiter.params  [fork: keep `org.junit.jupiter`, `org.uma.jmetal` still publishes the name]
  ? * org.junit.jupiter                    2017-07..2026-11 5.14.5               |.===================|
  ?   org.uma.jmetal                       2026-09..2026-12 3.0                  |...................=|
  ?   io.github.lightdataframe             2026-09..2026-11 2.0.0                |...................=|
org.apache.commons.text  [fork: keep `org.apache.commons`, `org.bonitasoft.engine.data` still publishes the name]
  A * org.apache.commons                   2018-03..2025-12 1.15.0               |..================..|
  R   org.bonitasoft.engine.data           2026-01..2026-12 11.1.5               |.................===|
  ?   io.github.liquid-java                2026-09..2026-11 0.0.38               |...................=|
  ?   com.nanolaba                         2026-11..2026-11 1.4                  |...................=|
  ?   de.fraunhofer.iosb.ilt.FROST-Server  2026-07..2026-07 2.8.0                |..................=.|
  R   com.telamin.fluxtion                 2026-05..2026-06 1.0.9                |..................=.|
    + 20 more: net.officefloor.tutorial, com.vmlens, ru.biosoft.diagrams, io.github.venkateshamurthy, dev.jbang, io.github.davidwhitlock.joy, io.github.pro4d, org.bidib.com.github.markusbernhardt, fr.lirmm.graphik, io.github.noeltoy, io.github.mderevyankoaqa, com.salesforce.functions, (+8 more)
org.yaml.snakeyaml  [fork: keep `org.yaml`, `org.conductoross` still publishes the name]
  A * org.yaml                             2019-02..2026-08 2.7                  |....===============.|
  R   org.conductoross                     2026-03..2026-12 3.32.6               |..................==|
  R   com.nvidia                           2023-04..2026-12 26.10.4              |............========|
  R   com.sparkutils                       2024-12..2026-11 0.2.2-RC2            |...............=====|
  R   org.apache.flink                     2025-03..2026-11 2.3.1                |................====|
  R   io.vertigo                           2024-07..2026-11 4.5.0                |..............======|
    + 87 more: io.swagger, com.huaweicloud.sdk, com.google.errorprone, io.github.psm8, com.arcmutate, com.aerospike, io.vertx, com.vunetsystems.tools.android, io.github.thedistortedwajdan.jarbase, org.htcom, dev.feit, com.deftdevs, (+75 more)
org.bytedeco.lz4  [fork: keep `org.bytedeco`, `com.aliyun.odps` still publishes the name]
  ? * org.bytedeco                         2021-11..2022-10 1.9.4-1.5.8          |.........===........|
  ?   com.aliyun.odps                      2026-12..2026-12 3.10.20              |...................=|
org.bouncycastle.pkix  [fork: keep `org.bouncycastle`, `com.github.toolarium` still publishes the name]
  A * org.bouncycastle                     2018-07..2026-11 1.87                 |...=================|
  R   com.github.toolarium                 2023-12..2026-12 1.2.10               |.............=======|
  R   org.jetbrains                        2021-03..2026-10 0.1.45               |........============|
  R   de.trustable.cmp.client              2020-07..2026-10 3.2.4                |.......=============|
  R   com.exasol                           2024-03..2026-10 26.2.10              |..............======|
  R   net.maritimeconnectivity.pki         2020-10..2026-09 1.4.4                |.......=============|
    + 58 more: org.apache.inlong, com.alibaba.ververica, com.datarobot, com.github.melin, de.tk.opensource, org.apache.pinot, io.streamnative.connectors, org.hyperledger.fabric, org.finos.legend.engine, io.kestra.plugin, org.lucee, com.nhn.gameanvil, (+46 more)
ch.qos.logback.classic  [fork: keep `ch.qos.logback`, `com.daml` still publishes the name]
  A * ch.qos.logback                       2018-01..2026-11 1.6.8                |..==================|
  R   com.daml                             2022-10..2026-12 3.9.0-snapshot.20261202.14956.0.ve8d5dd21 |...........=========|
  ?   org.jboss.pnc.maven-manipulator      2026-07..2026-12 5.11                 |..................==|
  R   com.deltaproto                       2026-03..2026-11 1.8.10               |..................==|
  R   de.gematik.test                      2025-04..2026-11 5.0.0                |................====|
  ?   org.eclipse.hawkbit                  2026-11..2026-11 1.2.1                |...................=|
    + 98 more: org.apache.iotdb, tools.vitruv, org.apache.zookeeper, org.openldes.ldio, org.jboss.pnc.npm-manipulator, org.chenile, org.springframework.cloud, io.smallrye.reactive, io.camunda, org.alfasoftware, ch.exense.step, org.commonjava.atlas, (+86 more)
com.googlecode.javaewah  [fork: keep `com.googlecode.javaewah`, `io.github.carstenartur` still publishes the name]
  A * com.googlecode.javaewah              2023-03..2023-03 1.2.3                |............=.......|
  ?   io.github.carstenartur               2026-12..2026-12 1.3.11               |...................=|
  ?   io.github.baokhang83.blastradius     2026-07..2026-11 0.4.0                |..................==|
  R   org.meyvn                            2023-07..2026-05 1.9.4                |............=======.|
  R   org.liquibase.ext                    2024-02..2025-01 0.4.0                |..............==....|
  R   io.kestra.plugin                     2023-07..2024-08 0.17.2               |............===.....|
com.fasterxml.jackson.datatype.jsonorg  [fork: keep `com.fasterxml.jackson.datatype`, `io.github.shroman` still publishes the name]
  A * com.fasterxml.jackson.datatype       2017-10..2026-11 2.21.9               |.===================|
  ?   io.github.shroman                    2026-12..2026-12 1.1.0                |...................=|
  R   io.apicurio                          2021-12..2022-04 2.2.3.Final          |.........==.........|
io.vertx.core  [fork: keep `io.vertx`, `org.pipelineframework` still publishes the name]
  A * io.vertx                             2020-05..2026-11 4.5.36               |......==============|
  ?   org.pipelineframework                2026-12..2026-12 26.12.2              |...................=|
  ?   io.quarkus                           2026-11..2026-11 4.0.1                |...................=|
  ?   org.frankframework                   2026-10..2026-10 10.3.0               |...................=|
  ?   io.dekorate                          2026-09..2026-09 5.0.0                |...................=|
  ?   io.fabric8                           2026-09..2026-09 8.0.0                |...................=|
    + 4 more: io.etcd, io.sirix, io.github.crac.io.vertx, one.gfw
codes.rafael.asmjdkbridge  [fork: keep `codes.rafael.asmjdkbridge`, `co.hyperprobe` still publishes the name]
  ? * codes.rafael.asmjdkbridge            2025-01..2026-10 0.0.14               |...............=====|
  ?   co.hyperprobe                        2026-07..2026-12 1.2.34               |..................==|
org.apache.datasketches.memory  [fork: keep `org.apache.datasketches`, `com.datastrato` still publishes the name]
  A * org.apache.datasketches              2021-09..2024-10 3.0.2                |.........=======....|
  ?   com.datastrato                       2026-09..2026-12 experimental-1.13.1  |...................=|
  A   org.apache.paimon                    2024-09..2026-11 2.1.1                |...............=====|
  A   org.apache.seatunnel                 2025-09..2026-11 3.1.0                |.................===|
  ?   com.spiraldb                         2026-11..2026-11 1.13.0-spiral.1      |...................=|
  A   org.apache.doris                     2024-10..2026-10 4.1.0                |...............=====|
    + 11 more: org.apache.flink, org.apache.iceberg, org.apache.pinot, com.facebook.presto, org.apache.fluss, io.github.pl-buiquang, com.alibaba.fluss, uk.gov.gchq.gaffer, io.kestra.plugin, org.locationtech.geomesa, com.gelerion.spark.sketches
io.netty.handler.proxy  [fork: keep `io.netty`, `com.datastrato` still publishes the name]
  A * io.netty                             2017-12..2026-11 4.1.141.Final        |..==================|
  ?   com.datastrato                       2026-09..2026-12 experimental-1.13.1  |...................=|
  R   io.kestra                            2025-08..2026-12 1.3.50               |.................===|
  ?   io.neonbee                           2026-06..2026-11 0.37.39              |..................==|
  ?   com.spiraldb                         2026-11..2026-11 1.13.0-spiral.1      |...................=|
  R   com.facebook.presto                  2026-04..2026-11 0.300                |..................==|
    + 9 more: org.apache.grails, org.apache.iceberg, org.apache.gravitino, io.micronaut.starter, io.github.norby99, io.sirix, io.kestra.plugin, com.frog-development.consul-populate, io.kestra.storage
net.bytebuddy  [fork: keep `net.bytebuddy`, `com.atlassian.bamboo` still publishes the name]
  A * net.bytebuddy                        2017-05..2026-11 1.18.17              |.===================|
  ?   com.atlassian.bamboo                 2026-12..2026-12 13.0.3               |...................=|
  ?   io.github.maksoud13                  2026-11..2026-12 1.2.2                |...................=|
  R   org.lucee                            2026-04..2026-11 5.6.15.24-RC         |..................==|
  R   de.gematik.test                      2024-08..2026-11 5.0.0                |...............=====|
  R   com.graphql-java                     2024-03..2026-11 24.5                 |..............======|
    + 131 more: io.github.chaoking320, cn.itcraft, io.github.martinhickson, io.github.lucientong, pub.ihub.integration, com.mysticalrzc, io.github.praveenkpandu, com.logitags, com.jcabi, dev.jorel, io.github.rocketbunny727, io.github.smallfast, (+119 more)
org.openapitools.jackson.nullable  [fork: keep `org.openapitools`, `io.airlift` still publishes the name]
  A * org.openapitools                     2023-02..2026-10 0.2.13               |............========|
  R   io.airlift                           2026-04..2026-12 463                  |..................==|
  ?   io.github.giis-uniovi                2026-07..2026-10 2.2.2                |..................==|
org.signal.libsignal  [fork: keep `org.signal`, `im.molly` still publishes the name]
  A * org.signal                           2023-09..2025-11 0.86.5               |.............=====..|
  ?   im.molly                             2026-11..2026-12 0.105.4-1            |...................=|
  R   io.github.wanggenlin                 2026-02..2026-10 0.87.7               |.................===|
  ?   com.securegroupchat                  2026-07..2026-07 0.96.3               |..................=.|
org.checkerframework.checker.qual  [fork: keep `org.checkerframework`, `de.redsix` still publishes the name]
  A * org.checkerframework                 2018-08..2026-12 4.5.0                |...=================|
  ?   de.redsix                            2026-12..2026-12 1.5.1                |...................=|
  ?   org.jetbrains.kotlin                 2026-09..2026-12 2.5.0                |...................=|
  ?   com.silanis.esl                      2026-07..2026-11 11.72.0              |..................==|
  R   io.github.eisop                      2019-05..2026-11 3.55.1-eisop1        |....================|
  R   org.mpi-sws.jmc                      2025-07..2026-11 0.2.0                |................====|
    + 35 more: com.facebook.business.sdk, io.valkyrja, com.dslplatform, com.google.cloud, com.daml, org.docshare, io.vitess, io.boxlang, io.joynr.java.core, io.smallrye.reactive, com.webforj, io.github.imonja, (+23 more)
com.fasterxml.aalto  [fork: keep `com.fasterxml`, `org.jetbrains.kotlin` still publishes the name]
  A * com.fasterxml                        2018-04..2026-05 1.4.0                |..=================.|
  ?   org.jetbrains.kotlin                 2023-12..2026-12 2.5.0                |.............=======|
  R   org.jetbrains.dokka                  2022-06..2023-03 1.8.10               |..........===.......|
org.opentest4j  [fork: keep `org.opentest4j`, `org.jetbrains.kotlin` still publishes the name]
  A * org.opentest4j                       2017-07..2023-07 1.3.0                |.============.......|
  ?   org.jetbrains.kotlin                 2026-07..2026-12 2.5.0                |..................==|
  ?   com.eatthepath                       2026-08..2026-08 1.0.0                |..................=.|
  R   org.tiatesting                       2024-12..2026-08 0.1.19               |...............====.|
  R   berlin.yuna                          2025-11..2026-06 2026.06.1562143      |.................==.|
  R   org.ndviet                           2026-04..2026-04 4.42.0               |..................=.|
    + 9 more: com.adobe.cq, io.pravega, org.caseine, io.github.origin-energy, com.hurence.logisland, io.github.thxno, io.github.osvalda, net.corda, com.github.tandronicus
com.fasterxml.jackson.jaxrs.json  [fork: keep `com.fasterxml.jackson.jaxrs`, `org.lance` still publishes the name]
  A * com.fasterxml.jackson.jaxrs          2017-10..2026-11 2.21.9               |.===================|
  R   org.lance                            2025-12..2026-12 0.9.0                |.................===|
  R   com.ascentstream.pulsar              2026-05..2026-11 4.0.15.0             |..................==|
  R   org.onebusaway                       2024-11..2026-11 2.7.3                |...............=====|
  R   org.apache.seatunnel                 2024-07..2026-11 3.1.0                |..............======|
  R   org.apache.pinot                     2024-08..2026-10 1.6.0                |...............=====|
    + 55 more: com.alibaba.ververica, org.apache.pulsar, org.apache.flink, org.apache.hudi, ru.moysklad.api, org.devlive.connector, io.simpleishard, ai.askamerica, org.apache.phoenix, org.apache.hbase.thirdparty, dev.henneberger, io.github.giis-uniovi, (+43 more)
com.fasterxml.jackson.dataformat.cbor  [fork: keep `com.fasterxml.jackson.dataformat`, `net.snowflake` still publishes the name]
  A * com.fasterxml.jackson.dataformat     2017-10..2026-11 2.21.9               |.===================|
  R   net.snowflake                        2023-06..2026-12 4.4.7                |............========|
  ?   software.amazon.glue                 2026-10..2026-11 3.0.0                |...................=|
  R   org.apache.dolphinscheduler          2025-03..2026-09 3.4.3                |................===.|
  R   org.eclipse.ditto                    2022-03..2026-08 1.2.3                |..........=========.|
  R   com.amazonaws                        2020-09..2025-12 1.12.797             |.......===========..|
    + 18 more: org.apache.jackrabbit, software.amazon.neptune, org.elasticsearch.plugin, com.hazelcast.jet, org.duracloud, org.alluxio, org.apache.beam, com.liferay.portal, io.kestra.plugin, org.apache.flink, edu.internet2.middleware.grouper, org.apache.pinot, (+6 more)
com.h2database  [fork: keep `com.h2database`, `io.vidocq.runtime.extensions.module.repackaged` still publishes the name]
  A * com.h2database                       2019-02..2026-09 2.5.252              |....================|
  ?   io.vidocq.runtime.extensions.module.repackaged 2026-08..2026-12 0.5.0                |..................==|
  R   ai.platon.pulsar                     2026-01..2026-01 1.4.197              |.................=..|
  R   net.xdob.h2db                        2022-06..2023-02 2.1.1                |..........===.......|
  R   org.lucee                            2023-01..2023-01 2.1.214.0001L        |...........=........|
io.opentelemetry.api  [fork: keep `io.opentelemetry`, `io.vidocq.humboldt` still publishes the name]
  ? * io.opentelemetry                     2020-03..2026-11 1.68.0               |......==============|
  ?   io.vidocq.humboldt                   2026-06..2026-12 0.5.0                |..................==|
io.opentelemetry.context  [fork: keep `io.opentelemetry`, `io.vidocq.humboldt` still publishes the name]
  ? * io.opentelemetry                     2020-11..2026-11 1.68.0               |.......=============|
  ?   io.vidocq.humboldt                   2026-06..2026-12 0.5.0                |..................==|
io.opentelemetry.instrumentation_annotations  [fork: keep `io.opentelemetry.instrumentation`, `io.vidocq.humboldt` still publishes the name]
  ? * io.opentelemetry.instrumentation     2023-10..2026-11 2.34.0               |.............=======|
  ?   io.vidocq.humboldt                   2026-06..2026-12 0.5.0                |..................==|
org.eclipse.microprofile.config  [fork: keep `org.eclipse.microprofile.config`, `io.vidocq.ravel` still publishes the name]
  ? * org.eclipse.microprofile.config      2026-01..2026-10 3.1.3                |.................===|
  ?   io.vidocq.ravel                      2026-05..2026-12 0.5.0                |..................==|
com.formdev.flatlaf  [fork: keep `com.formdev`, `dev.robocode.tankroyale` still publishes the name]
  A * com.formdev                          2019-10..2026-11 3.8                  |.....===============|
  R   dev.robocode.tankroyale              2026-05..2026-12 1.5.0                |..................==|
  ?   net.thevpc.nuts.installers           2026-11..2026-11 1.1.0                |...................=|
  ?   eu.rekawek.coffeegb                  2026-08..2026-11 2.1.8                |..................==|
  R   com.suckatcoding                     2025-11..2026-10 1.23.1               |.................===|
  ?   org.graphper                         2026-08..2026-09 1.5.5                |..................==|
    + 5 more: ca.corbett, de.florianreuth, de.florianmichael, io.github.harvardpl, com.github.sundev79.MineBootFramework
com.google.j2objc.annotations  [fork: keep `com.google.j2objc`, `de.arbeitsagentur.opdt` still publishes the name]
  A * com.google.j2objc                    2024-03..2025-08 3.1                  |..............===...|
  R   de.arbeitsagentur.opdt               2025-06..2026-12 6.2.4                |................====|
  ?   org.devlive.metaforge                2026-11..2026-11 2026.0.0             |...................=|
  ?   org.fcrepo.migration                 2026-10..2026-10 7.0.0                |...................=|
  ?   org.fcrepo                           2026-10..2026-10 7.0.0                |...................=|
  R   org.apache.cassandra                 2025-02..2026-09 4.19.4               |...............=====|
    + 18 more: dev.zacsweers.metro, com.scylladb, com.intergral.deep, io.dingodb, io.github.erroraway, com.apivolve, nl.markv, io.edurt.datacap, com.google.cloud, org.liquibase.ext, com.yugabyte, com.google.api, (+6 more)
io.netty.transport  [fork: keep `io.netty`, `io.camunda.connector` still publishes the name]
  A * io.netty                             2017-12..2026-11 4.1.141.Final        |..==================|
  ?   io.camunda.connector                 2026-08..2026-12 8.7.37               |..................==|
  R   com.arcadedb                         2025-04..2026-11 26.11.1              |................====|
  R   com.sportradar.unifiedodds.sdk       2026-02..2026-10 5.0.0                |.................===|
  ?   org.reactivemongo                    2026-08..2026-10 1.1.0-RC22           |..................==|
  R   io.github.lukaszsamson               2026-04..2026-07 0.2.0                |..................=.|
    + 2 more: io.github.qbsstg, io.karatelabs
io.netty.codec.http  [fork: keep `io.netty`, `io.camunda.connector` still publishes the name]
  A * io.netty                             2017-12..2026-11 4.1.141.Final        |..==================|
  ?   io.camunda.connector                 2026-06..2026-12 8.6.41               |..................==|
  ?   org.apache.flink                     2026-06..2026-11 2.3.1                |..................==|
  R   org.apache.tika                      2026-03..2026-11 3.4.0                |..................==|
  R   com.amazonaws                        2026-02..2026-10 2026.43.1            |.................===|
  R   dev.zio                              2025-05..2026-09 3.11.6               |................====|
    + 6 more: io.github.shafthq, com.liquibase.ext, com.xuxueli, org.eclipse.ditto, io.sapl, de.fraunhofer.iosb.ilt.faaast.service
io.netty.internal.tcnative.openssl.linux.x86_64  [fork: keep `io.netty`, `io.camunda.connector` still publishes the name]
  A * io.netty                             2022-05..2026-11 2.0.86.Final         |..........==========|
  ?   io.camunda.connector                 2026-06..2026-12 8.6.41               |..................==|
  ?   com.github.gwr3n                     2026-11..2026-11 1.0.3                |...................=|
  ?   com.viveworks.appbase                2026-11..2026-11 1.0.0                |...................=|
  R   io.smallrye                          2026-04..2026-11 0.2.3+tcnative-2.0.86.Final |..................==|
  R   org.apache.iotdb                     2026-04..2026-11 2.0.12               |..................==|
    + 8 more: com.azure.cosmos.spark, com.solacecoe.connectors, io.zipkin.dependencies, com.danielflower.apprunner, io.karatelabs, io.opentelemetry.javaagent, com.github.emc-mongoose, io.servicetalk
com.fasterxml.jackson.kotlin  [fork: keep `com.fasterxml.jackson.module`, `io.fabrikt` still publishes the name]
  A * com.fasterxml.jackson.module         2021-01..2026-11 2.21.9               |........============|
  ?   io.fabrikt                           2026-10..2026-12 29.3.0               |...................=|
  R   io.inji.certify                      2026-03..2026-11 1.0.0-rc.1           |..................==|
  R   io.github.aaiezza                    2024-08..2024-08 1.0.3                |..............=.....|
  R   com.atlan                            2023-11..2024-05 1.11.5               |.............==.....|
  R   com.expediagroup.openworld.sdk       2023-02..2023-09 2.0.0                |............==......|
    + 2 more: it.unibo.tuprolog.argumentation, com.googlecode.blaisemath
com.sun.istack.runtime  [fork: keep `com.sun.istack`, `berlin.yuna` still publishes the name]
  A * com.sun.istack                       2018-08..2023-04 4.2.0                |...==========.......|
  ?   berlin.yuna                          2026-09..2026-12 2026.12.1            |...................=|
  R   com.intuit.quickbooks-online         2025-10..2026-07 6.5.5                |.................==.|
  R   com.github.target365                 2026-04..2026-05 1.9.1                |..................=.|
  R   pro.verron.office-stamper            2026-04..2026-04 3.3                  |..................=.|
  R   io.github.hongjinqiu                 2026-02..2026-02 1.0.6                |.................=..|
    + 7 more: io.github.adrianseguraortiz, com.github.bld-commons, org.uma.jmetal, com.ibm.cics, org.uma, org.atlanmod.neoemf, net.haesleinhuepf
com.zaxxer.hikari  [fork: keep `com.zaxxer`, `solutions.a2.oracle` still publishes the name]
  A * com.zaxxer                           2018-01..2026-06 7.1.0                |..=================.|
  R   solutions.a2.oracle                  2023-05..2026-12 2.15.7.1             |............========|
  R   org.apache.seatunnel                 2022-12..2026-11 3.1.0                |...........=========|
  R   io.github.kaleert                    2026-01..2026-11 1.2.4                |.................===|
  R   org.finos.legend.depot               2025-06..2026-11 2.101.0              |................====|
  R   org.apache.hudi                      2023-02..2026-10 1.1.2                |............========|
    + 74 more: org.apache.kylin, org.apache.flink, io.github.yuku123, org.kill-bill.billing, org.apache.dolphinscheduler, org.apache.inlong, com.aliyun.schedulerx, org.quickfixj, work.noice, io.github.deathgod7, io.higson, com.scalar-labs, (+62 more)
com.fasterxml.jackson.dataformat.smile  [fork: keep `com.fasterxml.jackson.dataformat`, `io.deephaven` still publishes the name]
  A * com.fasterxml.jackson.dataformat     2017-10..2026-11 2.21.9               |.===================|
  ?   io.deephaven                         2026-10..2026-12 41.13                |...................=|
  R   org.opensearch.migrations.snapshots  2026-04..2026-11 0.3.4.2              |..................==|
  ?   org.apache.pinot                     2026-10..2026-10 1.6.0                |...................=|
  R   com.netflix.spectator                2021-10..2025-08 1.8.17               |.........========...|
  R   io.acryl                             2024-01..2025-06 1.1.0.3rc1           |.............====...|
    + 4 more: org.apache.hudi, org.pipservices, com.hazelcast.jet, io.trino
io.vertx.auth.common  [fork: keep `io.vertx`, `ai.tock` still publishes the name]
  ? * io.vertx                             2020-05..2026-11 4.5.36               |......==============|
  ?   ai.tock                              2026-07..2026-11 26.9.2               |..................==|
io.netty.tcnative.classes.openssl  [fork: keep `io.netty`, `org.pipelineframework` still publishes the name]
  A * io.netty                             2022-03..2026-11 2.0.86.Final         |..........==========|
  ?   org.pipelineframework                2026-11..2026-11 26.11.3              |...................=|
  ?   io.vertx                             2026-06..2026-11 4.5.36               |..................==|
  ?   io.fabric8                           2026-06..2026-09 7.9.0                |..................=.|
  R   org.neo4j.driver                     2024-11..2026-08 4.4.27               |...............====.|
  R   io.kestra.plugin                     2024-10..2025-06 0.23.0               |...............==...|
    + 1 more: eu.michael-simons.neo4j
org.json  [fork: keep `org.json`, `cc.synkdev` still publishes the name]
  A * org.json                             2018-08..2026-08 20260814             |...================.|
  ?   cc.synkdev                           2026-11..2026-11 2.3.0                |...................=|
  R   io.github.dasilvafg                  2024-02..2026-11 20260814             |..............======|
  ?   ai.starlake.jdbc                     2026-11..2026-11 0.10                 |...................=|
  R   org.test-charm                       2026-04..2026-11 1.0.0-alpha.31       |..................==|
  ?   org.wso2.orbit.com.hazelcast         2026-11..2026-11 5.7.0.wso2v2         |...................=|
    + 36 more: com.guicedee.modules.services, io.swagger.codegen.v3, org.openidentityplatform.openam, io.github.belmomusta, com.theoryinpractise, com.github.karsaig, org.labkey.api, io.firebolt, io.github.bareboneslib, org.primefaces, io.github.lemonjuice95, fr.milekat, (+24 more)
net.bytebuddy.agent  [fork: keep `net.bytebuddy`, `co.elastic.apm` still publishes the name]
  A * net.bytebuddy                        2017-05..2026-11 1.18.17              |.===================|
  R   co.elastic.apm                       2019-02..2026-11 1.57.2               |....================|
  R   com.google.gerrit                    2020-02..2026-11 3.13.11              |......==============|
  ?   co.hyperprobe                        2026-07..2026-07 1.2.19               |..................=.|
  R   com.macstab.chaos.jvm                2026-04..2026-04 1.0.0                |..................=.|
  R   cn.easii                             2026-04..2026-04 1.0.6                |..................=.|
    + 15 more: me.bechberger, cn.langpy, com.leanxcale, com.zto.fire, software.amazon.disco, com.nerdvision, com.idea-aedi, org.openstreetmap.atlas, com.netsensia.rivalchess, com.github.liuzhengyang, com.securenative.java, com.amazonaws, (+3 more)
com.fasterxml.jackson.datatype.jsr310  [fork: keep `com.fasterxml.jackson.datatype`, `io.github.mattiasgreen` still publishes the name]
  A * com.fasterxml.jackson.datatype       2017-10..2026-11 2.21.9               |.===================|
  ?   io.github.mattiasgreen               2026-11..2026-11 1.15.0               |...................=|
  R   org.openapitools                     2022-09..2026-11 7.28.0               |...........=========|
  R   org.opencds.cqf.cql.ls               2026-03..2026-11 5.1.0                |..................==|
  R   org.apache.xtable                    2025-05..2026-11 0.5.0-incubating     |................====|
  ?   io.teknek.reckoning                  2026-11..2026-11 0.0.17               |...................=|
    + 87 more: com.linkedin.iceberg, org.camunda.connector, io.camunda.filestorage, io.openlineage, org.apache.hudi, org.apache.knox, io.github.yuku123, org.apache.gravitino, org.octopusden.octopus.reporting-service, io.teknek.deliverance, org.apache.doris, com.github.twitch4j, (+75 more)
org.snakeyaml.engine.v2  [fork: keep `org.snakeyaml`, `io.btrace` still publishes the name]
  A * org.snakeyaml                        2019-10..2025-07 2.10                 |.....============...|
  ?   io.btrace                            2026-07..2026-11 0.30.0               |..................==|
  ?   io.github.baokhang83.mnemo           2026-07..2026-11 0.2.1                |..................==|
  R   dev.dejvokep                         2024-07..2026-10 1.3.8                |..............======|
  R   org.frankframework                   2025-01..2026-10 9.4.5                |...............=====|
  R   io.github.ethanz0x0                  2025-08..2026-08 2.0.4                |................===.|
    + 29 more: com.walmartlabs.concord.k8s, com.datadoghq, org.wildfly.glow, org.apache.zeppelin, io.acryl, io.fabric8, io.strimzi, io.github.phompang, eu.koboo, io.dscope.camel, org.workflomics, org.sonarsource.iac, (+17 more)
org.apache.logging.log4j.core  [fork: keep `org.apache.logging.log4j`, `me.bechberger` still publishes the name]
  A * org.apache.logging.log4j             2017-11..2026-11 2.25.6               |..==================|
  R   me.bechberger                        2026-03..2026-11 0.2.2                |..................==|
  R   app.freerouting                      2026-05..2026-11 2.6.0                |..................==|
  ?   io.github.jseqa                      2026-11..2026-11 0.1.0                |...................=|
  R   io.openems                           2026-02..2026-10 3.4.0-openems.2      |.................===|
  R   com.ghgande                          2025-12..2026-09 3.4.0                |.................==.|
    + 21 more: dk.dma.ais.lib, org.lucee, nl.tno.org.portico, org.beilstein, com.kount, com.github.aquality-automation, com.github.bilderherunterlader, com.gemecosystem.gemjar, io.github.alien-tools, com.webforj, io.github.egonw, com.liferay, (+9 more)
com.networknt.schema  [fork: keep `com.networknt`, `xyz.tcheeric` still publishes the name]
  A * com.networknt                        2023-04..2026-11 3.0.9                |............========|
  ?   xyz.tcheeric                         2026-08..2026-11 2.4.5                |..................==|
  ?   io.krabka                            2026-08..2026-11 1.4.3                |..................==|
  ?   org.apache.flink                     2026-10..2026-10 0.4.0                |...................=|
  R   dev.dokimos                          2026-05..2026-05 0.15.0               |..................=.|
  R   io.github.jdbcx                      2026-01..2026-05 1.1.1                |.................==.|
    + 8 more: com.intuit.isl, org.wiremock, org.sonarsource.text, org.wiremock.extensions, com.github.nagyesta.abort-mission.reports, org.wiremock.integrations, xyz.block, com.github.tomakehurst
com.fasterxml.jackson.dataformat.yaml  [fork: keep `com.fasterxml.jackson.dataformat`, `io.simpleishard` still publishes the name]
  A * com.fasterxml.jackson.dataformat     2017-10..2026-11 2.21.9               |.===================|
  ?   io.simpleishard                      2026-07..2026-11 0.131.1              |..................==|
  R   org.apache.flink                     2022-04..2026-11 20.1                 |..........==========|
  R   net.corda                            2024-07..2026-11 4.13.5               |..............======|
  R   dev.skyramp                          2025-02..2026-11 1.3.56               |................====|
  ?   io.github.hasanyelaldi               2026-11..2026-11 0.2.0                |...................=|
    + 69 more: ai.chalk, org.geneontology.obographs, io.openlineage, org.wildfly.prospero, org.incenp, io.fabrikt, org.apache.plc4x.extras, org.apiaddicts.apitools.dosonarapi, org.apache.dolphinscheduler, io.fabric8, dev.itara, com.helpchoice, (+57 more)
com.azure.json  [fork: keep `com.azure`, `com.microsoft.azure.kusto` still publishes the name]
  A * com.azure                            2022-09..2026-01 1.5.1                |...........=======..|
  R   com.microsoft.azure.kusto            2026-04..2026-11 8.0.2                |..................==|
  ?   io.indextables                       2026-07..2026-07 0.6.0-rc2_spark_4.0.3 |..................=.|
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
com.querydsl.core  [fork: keep `com.querydsl`, `io.github.openfeign.querydsl` still publishes the name]
  A * com.querydsl                         2021-06..2024-01 5.1.0                |........======......|
  R   io.github.openfeign.querydsl         2023-10..2026-11 5.1.2                |.............=======|
  ?   io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
com.querydsl.sql  [fork: keep `com.querydsl`, `io.github.openfeign.querydsl` still publishes the name]
  A * com.querydsl                         2021-06..2024-01 5.1.0                |........======......|
  R   io.github.openfeign.querydsl         2023-10..2026-11 5.1.2                |.............=======|
  ?   io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
com.querydsl.apt  [fork: keep `com.querydsl`, `io.github.openfeign.querydsl` still publishes the name]
  A * com.querydsl                         2021-06..2024-01 5.1.0                |........======......|
  R   io.github.openfeign.querydsl         2023-10..2026-11 5.1.2                |.............=======|
  ?   io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
  R   io.github.mingeun0507                2023-12..2023-12 5.0.1                |.............=......|
com.querydsl.jpa  [fork: keep `com.querydsl`, `io.github.openfeign.querydsl` still publishes the name]
  A * com.querydsl                         2021-06..2024-01 5.1.0                |........======......|
  R   io.github.openfeign.querydsl         2023-10..2026-11 5.1.2                |.............=======|
  ?   io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
com.querydsl.mongodb  [fork: keep `com.querydsl`, `io.github.openfeign.querydsl` still publishes the name]
  A * com.querydsl                         2021-06..2024-01 5.1.0                |........======......|
  R   io.github.openfeign.querydsl         2023-10..2026-11 5.1.2                |.............=======|
  ?   io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
com.querydsl.spatial  [fork: keep `com.querydsl`, `io.github.openfeign.querydsl` still publishes the name]
  A * com.querydsl                         2021-06..2024-01 5.1.0                |........======......|
  R   io.github.openfeign.querydsl         2023-10..2026-11 8.0-alpha2           |.............=======|
  ?   io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
com.querydsl.codegen  [fork: keep `com.querydsl`, `io.github.openfeign.querydsl` still publishes the name]
  A * com.querydsl                         2021-06..2024-01 5.1.0                |........======......|
  R   io.github.openfeign.querydsl         2023-10..2026-11 8.0-alpha2           |.............=======|
  ?   io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
com.querydsl.codegen.utils  [fork: keep `com.querydsl`, `io.github.openfeign.querydsl` still publishes the name]
  A * com.querydsl                         2021-06..2024-01 5.1.0                |........======......|
  R   io.github.openfeign.querydsl         2023-10..2026-11 8.0-alpha2           |.............=======|
  ?   io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
com.querydsl.collections  [fork: keep `com.querydsl`, `io.github.openfeign.querydsl` still publishes the name]
  A * com.querydsl                         2021-06..2024-01 5.1.0                |........======......|
  R   io.github.openfeign.querydsl         2023-10..2026-11 8.0-alpha2           |.............=======|
  ?   io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
com.querydsl.core.group.guava  [fork: keep `com.querydsl`, `io.github.openfeign.querydsl` still publishes the name]
  A * com.querydsl                         2021-06..2024-01 5.1.0                |........======......|
  R   io.github.openfeign.querydsl         2023-10..2026-11 8.0-alpha2           |.............=======|
  ?   io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
com.querydsl.jpa.codegen  [fork: keep `com.querydsl`, `io.github.openfeign.querydsl` still publishes the name]
  A * com.querydsl                         2021-06..2024-01 5.1.0                |........======......|
  R   io.github.openfeign.querydsl         2023-10..2026-11 8.0-alpha2           |.............=======|
  ?   io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
com.querydsl.sql.codegen  [fork: keep `com.querydsl`, `io.github.openfeign.querydsl` still publishes the name]
  A * com.querydsl                         2021-06..2024-01 5.1.0                |........======......|
  R   io.github.openfeign.querydsl         2023-10..2026-11 7.8                  |.............=======|
  ?   io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
com.querydsl.sql.spatial  [fork: keep `com.querydsl`, `io.github.openfeign.querydsl` still publishes the name]
  A * com.querydsl                         2021-06..2024-01 5.1.0                |........======......|
  R   io.github.openfeign.querydsl         2023-10..2026-11 7.8                  |.............=======|
  ?   io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
com.hazelcast.core  [fork: keep `com.hazelcast`, `org.craftercms.hazelcast` still publishes the name]
  ? * com.hazelcast                        2018-08..2026-05 5.7.0                |...================.|
  ?   org.craftercms.hazelcast             2026-11..2026-11 5.7.0-craftercms-1   |...................=|
  ?   io.github.sharding-db                2026-10..2026-10 5.5.0-hf.1           |...................=|
tools.jackson.core  [fork: keep `tools.jackson.core`, `org.pragmatica-lite` still publishes the name]
  A * tools.jackson.core                   2025-03..2026-11 3.1.9                |................====|
  ?   org.pragmatica-lite                  2026-08..2026-11 0.7.5                |..................==|
  ?   com.zonzonzon                        2026-09..2026-11 1.1.9                |...................=|
  ?   org.apache.cayenne                   2026-06..2026-10 5.0-RC1              |..................==|
  ?   fish.payara.tools                    2026-06..2026-10 1.0.0-Alpha5         |..................==|
  R   com.erudika                          2025-11..2026-10 1.43.2               |.................===|
    + 25 more: io.github.dfa1.typesafe-java, com.phonepe.sentinel-ai, org.opentripplanner, org.meeuw, org.pragmatica-lite.aether, ru.tinkoff.piapi, software.xdev.mockserver, com.ibm.jsonata4java, com.playtika.reactivefeign, io.github.ignf, media.barney, org.sonarsource.sonarlint.ls, (+13 more)
com.github.wnameless.json.base  [fork: keep `com.github.wnameless.json`, `com.kubling` still publishes the name]
  ? * com.github.wnameless.json            2020-06..2025-11 3.0.0                |......============..|
  ?   com.kubling                          2026-11..2026-11 26.6                 |...................=|
jakarta.annotation  [fork: keep `jakarta.annotation`, `io.quarkus` still publishes the name]
  A * jakarta.annotation                   2020-01..2024-02 3.0.0                |......=========.....|
  R   io.quarkus                           2024-08..2026-11 3.40.2               |...............=====|
  ?   org.apache.iotdb                     2026-09..2026-11 2.0.12               |...................=|
  ?   org.eclipse.hawkbit                  2026-11..2026-11 1.2.0                |...................=|
  R   org.apache.tomcat                    2020-09..2026-11 10.1.62              |.......=============|
  R   com.heroku                           2024-10..2026-11 10.1.61.0            |...............=====|
    + 20 more: io.github.n1ckl0sk0rtge, se.swedenconnect.keycloak, com.datadoghq, org.tinystruct, org.apache.james, com.intuit.quickbooks-online, com.segment.analytics.java, org.eclipse.ecsp, com.jcabi, com.affinidi.tdk, net.welen.jmole, de.fraunhofer.sit.sse.flowdroid, (+8 more)
org.tukaani.xz  [fork: keep `org.tukaani`, `io.anserini` still publishes the name]
  A * org.tukaani                          2018-01..2026-03 1.12                 |..=================.|
  R   io.anserini                          2022-01..2026-11 2.4.0                |..........==========|
  R   org.sonarsource.javascript           2023-09..2026-11 14.6.0.46571         |.............=======|
  R   de.m3y.parquet                       2025-01..2026-11 1.18.2               |...............=====|
  ?   app.keve.jsubleqvm                   2026-11..2026-11 0.1.0                |...................=|
  R   org.apache.syncope.fit               2025-11..2026-10 4.0.9                |.................===|
    + 26 more: com.timecho.timechodb, org.apache.iotdb, org.incenp, io.github.treebolic, net.algart, io.github.peterdowdy, com.timecho.iotdb, com.sonatype.clm, net.neoforged.installertools, io.archivesunleashed, org.apache.parquet, io.github.seabow, (+14 more)
com.github.benmanes.caffeine  [fork: keep `com.github.ben-manes.caffeine`, `io.pebbletemplates` still publishes the name]
  A * com.github.ben-manes.caffeine        2017-12..2026-10 3.3.1                |..==================|
  R   io.pebbletemplates                   2025-12..2026-11 4.2.0                |.................===|
  R   org.openprovenance.prov              2024-10..2026-11 2.5.0                |...............=====|
  ?   org.openldes.ldio                    2026-11..2026-11 3.2.2                |...................=|
  R   nl.basjes.parse.useragent            2022-01..2026-10 8.3.0                |..........==========|
  R   net.wirelabs                         2026-02..2026-08 1.4.6                |.................==.|
    + 17 more: com.janeluo, io.zeebe.redis, org.kill-bill.billing, org.apache.tinkerpop, com.google.errorprone, org.odftoolkit, io.tileverse.pmtiles, org.opengis.cite, nl.goodbytes.xmpp.xep, org.igniterealtime.whack, be.vlaanderen.informatievlaanderen.ldes.ldio, com.aerospike, (+5 more)
org.hibernate.orm.core  [fork: keep `org.hibernate`, `org.beangle.hibernate` still publishes the name]
  A * org.hibernate                        2018-01..2026-06 5.3.39.Final         |..=================.|
  R   org.beangle.hibernate                2020-06..2026-11 7.4.17.Final         |......==============|
  A   org.hibernate.orm                    2018-12..2026-11 8.0.0.CR2            |....================|
  R   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
  R   io.github.vmodi001                   2026-03..2026-03 5.6.16.Final         |..................=.|
    + 2 more: com.liferay, com.guicedee.services
org.apache.commons.pool2  [fork: keep `org.apache.commons`, `com.liquibase.ext` still publishes the name]
  A * org.apache.commons                   2020-07..2025-12 2.13.1               |.......===========..|
  ?   com.liquibase.ext                    2026-06..2026-11 6.0.3                |..................==|
  R   org.apache.druid.extensions.contrib  2024-06..2026-11 39.0.0               |..............======|
  R   org.apache.directory.api             2023-10..2026-09 2.1.9                |.............=======|
  R   org.openjproxy                       2026-03..2026-07 0.5.3-beta           |..................=.|
  R   io.github.caobahuong                 2026-05..2026-05 0.1.1                |..................=.|
    + 5 more: com.redis, org.noear, io.github.hexsook, org.apache.storm, com.vlkan.log4j2
com.github.jinahya.assertj.validation  [fork: keep `com.github.jinahya`, `io.github.jinahya` still publishes the name]
  ? * com.github.jinahya                   2022-04..2023-07 0.5.2                |..........===.......|
  ?   io.github.jinahya                    2026-11..2026-11 0.7.2                |...................=|
io.netty.common  [fork: keep `io.netty`, `org.apache.tinkerpop` still publishes the name]
  A * io.netty                             2017-12..2026-11 4.1.141.Final        |..==================|
  ?   org.apache.tinkerpop                 2026-11..2026-11 4.0.0-beta.4         |...................=|
  R   org.apache.arrow                     2026-03..2026-11 20.0.0               |..................==|
  R   org.frankframework                   2026-04..2026-10 10.2.1               |..................==|
  R   org.opendaylight.netconf             2026-04..2026-10 12.0.2               |..................==|
  ?   io.gravitee.singularitee             2026-08..2026-09 1.6.0                |..................==|
    + 6 more: io.quarkiverse.roq, com.scylladb, com.github.tonivade, de.codecentric, com.google.cloud, software.amazon.jdbc
io.netty.pkitesting  [fork: keep `io.netty`, `dev.zio` still publishes the name]
  ? * io.netty                             2024-12..2026-11 4.2.21.Final         |...............=====|
  ?   dev.zio                              2026-11..2026-11 3.12.0               |...................=|
org.bouncycastle.provider  [fork: keep `org.bouncycastle`, `io.gitee.maluole` still publishes the name]
  A * org.bouncycastle                     2018-07..2026-11 1.87                 |...=================|
  ?   io.gitee.maluole                     2026-06..2026-11 1.4.2.RELEASE        |..................==|
  R   org.apache.seatunnel                 2024-07..2026-11 3.1.0                |..............======|
  R   org.terracotta                       2022-02..2026-11 3.3.50               |..........==========|
  R   io.takamaka.crypto                   2022-11..2026-11 1.0.1                |...........=========|
  R   org.openeuler                        2021-11..2026-11 2.0.5                |.........===========|
    + 84 more: org.apache.pinot, org.apache.knox, net.maritimeconnectivity.pki, org.apache.dolphinscheduler, org.wso2.charon, org.dcache, org.exploit, de.moritzpetersen, de.splatgames.aether.pack, io.github.swiyu-admin-ch, org.hyperledger.fabric, io.kestra.storage, (+72 more)
org.bytedeco.opencv.platform  [fork: keep `org.bytedeco`, `io.github.extractpdf4j` still publishes the name]
  A * org.bytedeco                         2019-04..2026-08 4.14.0-1.5.14        |....===============.|
  R   io.github.extractpdf4j               2025-12..2026-11 2.3.1                |.................===|
  ?   io.github.mullerhai                  2026-07..2026-09 4.14.0-1.5.14-GA-1.0 |..................=.|
  R   io.github.mehulimukherjee            2025-08..2025-09 0.1.1                |................==..|
  R   us.ihmc                              2023-06..2023-06 4.7.0-1.5.9          |............=.......|
net.dv8tion.jda  [fork: keep `net.dv8tion`, `dev.mineking` still publishes the name]
  A * net.dv8tion                          2021-11..2026-09 6.7.0                |.........===========|
  ?   dev.mineking                         2026-11..2026-11 6.7.0-extension      |...................=|
  R   net.astr4y                           2026-02..2026-05 0.0.4-alpha_DEV      |.................==.|
org.osgi.framework  [fork: keep `org.osgi`, `org.apache.karaf` still publishes the name]
  ? * org.osgi                             2020-12..2020-12 1.10.0               |.......=............|
  ?   org.apache.karaf                     2025-08..2026-11 4.5.0                |................====|
io.netty.codec.unused  [fork: keep `io.netty`, `com.github.marks-yag` still publishes the name]
  A * io.netty                             2024-10..2026-11 4.2.21.Final         |...............=====|
  ?   com.github.marks-yag                 2026-09..2026-11 0.32.0               |...................=|
  ?   io.github.oewntk                     2026-09..2026-09 3.0.2                |...................=|
  R   io.acryl                             2026-05..2026-07 1.6.0.16rc7          |..................=.|
  R   com.arcadedb                         2025-07..2026-02 26.2.2               |................==..|
  R   org.apache.ignite                    2025-10..2025-10 3.1.0                |.................=..|
    + 1 more: de.bwaldvogel
com.gizmodata.quack.jdbc  [fork: keep `com.gizmodata`, `dev.brikk.duckdb` still publishes the name]
  ? * com.gizmodata                        2026-05..2026-11 1.0.1                |..................==|
  ?   dev.brikk.duckdb                     2026-07..2026-11 0.14.1               |..................==|
org.xerial.sqlitejdbc  [fork: keep `org.xerial`, `io.github.slayyyyer` still publishes the name]
  A * org.xerial                           2021-06..2026-10 3.54.1.0             |........============|
  ?   io.github.slayyyyer                  2026-11..2026-11 0.2.0                |...................=|
  R   org.apache.tika                      2023-01..2026-11 3.4.0                |............========|
  ?   tech.molecules                       2026-08..2026-11 0.4.2                |..................==|
  ?   int.esa.nmf                          2026-09..2026-09 5.1                  |...................=|
  ?   int.esa.nmf.sdk                      2026-07..2026-09 5.1                  |..................==|
    + 22 more: io.github.treebolic, dev.mintychochip, com.codenameone, at.hugob.plugin.library, io.github.zhyt1985, com.clapbxt, dev.aga.sqlite, io.toxicity.sqlite-mc, io.github.frame-dev, org.apache.sedona, nz.co.gregs, app.cash.sqldelight, (+10 more)
ch.qos.logback.core  [fork: keep `ch.qos.logback`, `org.openmicroscopy` still publishes the name]
  A * ch.qos.logback                       2018-01..2026-11 1.6.8                |..==================|
  ?   org.openmicroscopy                   2026-11..2026-11 9.0.0-rc5            |...................=|
  R   com.expediagroup                     2026-04..2026-11 3.6.9                |..................==|
  R   org.ton.ton4j                        2025-11..2026-10 2.2.0                |.................===|
  R   com.effacy.jui                       2024-12..2026-10 0.4.4                |...............=====|
  R   com.deltaproto                       2026-04..2026-09 1.7.0                |..................==|
    + 31 more: ch.exense.step, de.gematik.test, io.camunda, club.dawdler, com.yetanalytics, net.ladenthin, org.eclipse.hawkbit, io.smallrye.reactive, org.springframework.cloud, com.limemojito.oss.aws, io.spicelabs, org.chenile, (+19 more)
org.bytedeco.javacpp.linux.ppc64le  [fork: keep `org.bytedeco`, `org.apache.tika` still publishes the name]
  A * org.bytedeco                         2020-04..2026-08 1.5.14               |......=============.|
  R   org.apache.tika                      2025-01..2026-11 3.4.0                |...............=====|
  ?   io.github.mullerhai                  2026-07..2026-08 1.5.14-GA-1.0        |..................=.|
io.opentelemetry.javaagent  [fork: keep `io.opentelemetry.javaagent`, `com.vaadin` still publishes the name]
  A * io.opentelemetry.javaagent           2023-10..2026-11 2.34.0               |.............=======|
  R   com.vaadin                           2024-12..2026-11 3.1.1                |...............=====|
  ?   ai.tasktrooper                       2026-11..2026-11 0.1.0                |...................=|
  R   dev.agenttel                         2026-03..2026-10 0.4.0-alpha          |..................==|
org.apache.tomcat.embed.core  [fork: keep `org.apache.tomcat.embed`, `org.tinystruct` still publishes the name]
  A * org.apache.tomcat.embed              2019-09..2026-11 10.1.62              |.....===============|
  ?   org.tinystruct                       2026-10..2026-11 1.1.13               |...................=|
  R   com.heroku                           2020-09..2026-10 10.1.60.0            |.......=============|
  R   io.github.haiphamcoder               2025-09..2026-03 1.0.8                |.................==.|
  R   io.github.huangchengsir              2024-11..2026-02 1.0.5                |...............===..|
  R   io.github.typecoh                    2025-07..2025-07 1.0.2                |................=...|
    + 6 more: com.talenteca, io.github.crac.org.apache.tomcat.embed, com.codedx, de.gematik.test, su.boleyn.oj, org.ops4j.pax.tipi
jakarta.json  [fork: keep `jakarta.json`, `io.github.qudtlib` still publishes the name]
  A * jakarta.json                         2020-01..2026-11 2.2.0-M1             |......==============|
  R   io.github.qudtlib                    2026-02..2026-11 7.3.0                |.................===|
  R   com.arangodb                         2025-08..2026-09 1.10.0               |................====|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
  R   org.eclipse.parsson                  2021-06..2026-05 1.1.9                |........===========.|
  R   io.quarkus                           2024-10..2025-02 3.18.4               |...............==...|
    + 9 more: org.openpreservation.jhove, zone.cogni.semanticz, com.exasol, io.github.changebooks, com.atomgraph.etl.csv, org.avaje.experiment, org.spdx, org.glassfish, com.mparticle
jakarta.ws.rs  [fork: keep `jakarta.ws.rs`, `io.github.tblsoft.solr` still publishes the name]
  A * jakarta.ws.rs                        2020-02..2026-10 5.0.0-M1             |......==============|
  R   io.github.tblsoft.solr               2025-07..2026-11 4.9                  |................====|
  R   nl.mirila.cli                        2025-11..2026-11 3.22.0               |.................===|
  R   org.jboss.narayana.lra               2024-12..2026-10 2.0.1.Final          |...............=====|
  ?   com.exasol                           2026-06..2026-09 5.7.5                |..................==|
  R   com.bluecirclesoft.open              2025-09..2026-08 1.11                 |.................==.|
    + 14 more: com.inteligr8.activiti, com.affinidi.tdk, me.chrissw-r1, com.biit-solutions, com.github.xeroapi, com.liferay, no.telenor.sdk, org.opengis.cite, com.documents4j, com.github.estuaryoss, com.jcabi, com.datadoghq, (+2 more)
com.github.victools.jsonschema.generator  [fork: keep `com.github.victools`, `com.scivicslab` still publishes the name]
  A * com.github.victools                  2023-03..2026-02 5.0.0                |............======..|
  ?   com.scivicslab                       2026-09..2026-11 4.8.0                |..................==|
  R   org.drools                           2023-05..2026-03 10.2.0               |............=======.|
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
com.github.javaparser.core  [fork: keep `com.github.javaparser`, `org.mvel.javaparser` still publishes the name]
  A * com.github.javaparser                2017-12..2026-05 3.28.2               |..=================.|
  R   org.mvel.javaparser                  2026-02..2026-11 3.25.5-mvel3-2       |.................===|
  ?   org.key-project.proofjava            2026-06..2026-07 3.28.0-K13.6         |..................=.|
  R   org.checkerframework                 2023-09..2026-05 3.28.1               |.............======.|
  R   io.joern                             2022-06..2022-06 3.24.3-SL3           |..........=.........|
com.github.javaparser.core.serialization  [fork: keep `com.github.javaparser`, `org.mvel.javaparser` still publishes the name]
  A * com.github.javaparser                2018-11..2026-05 3.28.2               |...================.|
  R   org.mvel.javaparser                  2026-02..2026-11 3.25.5-mvel3-2       |.................===|
  ?   org.key-project.proofjava            2026-06..2026-07 3.28.0-K13.6         |..................=.|
  R   io.joern                             2022-06..2022-06 3.24.3-SL3           |..........=.........|
com.github.javaparser.symbolsolver.core  [fork: keep `com.github.javaparser`, `org.mvel.javaparser` still publishes the name]
  A * com.github.javaparser                2018-01..2026-05 3.28.2               |..=================.|
  R   org.mvel.javaparser                  2026-02..2026-11 3.25.5-mvel3-2       |.................===|
  ?   org.key-project.proofjava            2026-06..2026-07 3.28.0-K13.6         |..................=.|
  R   io.joern                             2022-06..2022-06 3.24.3-SL3           |..........=.........|
org.codehaus.janino  [fork: keep `org.codehaus.janino`, `io.github.janino-lts` still publishes the name]
  ? * org.codehaus.janino                  2023-07..2024-02 3.1.12               |............===.....|
  ?   io.github.janino-lts                 2026-10..2026-11 3.1.21               |...................=|
  ?   io.github.digitalgust                2026-10..2026-11 4.0.1                |...................=|
org.codehaus.commons.compiler  [fork: keep `org.codehaus.janino`, `io.github.janino-lts` still publishes the name]
  ? * org.codehaus.janino                  2023-07..2024-02 3.1.12               |............===.....|
  ?   io.github.janino-lts                 2026-10..2026-11 3.1.21               |...................=|
  ?   io.github.digitalgust                2026-10..2026-11 4.0.1                |...................=|
org.codehaus.commons.compiler.jdk  [fork: keep `org.codehaus.janino`, `io.github.janino-lts` still publishes the name]
  ? * org.codehaus.janino                  2023-07..2024-02 3.1.12               |............===.....|
  ?   io.github.janino-lts                 2026-10..2026-11 3.1.21               |...................=|
  ?   io.github.digitalgust                2026-10..2026-11 4.0.1                |...................=|
nl.basjes.parse.useragent  [fork: keep `nl.basjes.parse.useragent`, `io.github.deepcitizen` still publishes the name]
  ? * nl.basjes.parse.useragent            2021-10..2026-10 8.3.0                |.........===========|
  ?   io.github.deepcitizen                2026-11..2026-11 8.5.0                |...................=|
org.bouncycastle.util  [fork: keep `org.bouncycastle`, `net.maritimeconnectivity.pki` still publishes the name]
  A * org.bouncycastle                     2021-06..2026-11 1.87                 |........============|
  R   net.maritimeconnectivity.pki         2024-12..2026-11 1.4.5                |...............=====|
  ?   org.apache.pinot                     2026-10..2026-10 1.6.0                |...................=|
  R   org.hyperledger.fabric               2026-05..2026-05 1.11.0               |..................=.|
  R   com.liferay                          2021-10..2023-04 6.1.1                |.........====.......|
  R   com.luhuiguo.bouncycastle            2022-01..2022-02 1.70.GM              |..........=.........|
org.apache.commons.exec  [fork: keep `org.apache.commons`, `cn.net.pap.md5.jmh` still publishes the name]
  ? * org.apache.commons                   2024-01..2025-11 1.6.0                |.............=====..|
  ?   cn.net.pap.md5.jmh                   2026-07..2026-11 0.0.5                |..................==|
  ?   com.github.zhkl0228                  2026-03..2026-03 2.0.2                |..................=.|
jakarta.inject  [fork: keep `jakarta.inject`, `com.google.gerrit` still publishes the name]
  A * jakarta.inject                       2020-04..2021-10 2.0.1                |......====..........|
  R   com.google.gerrit                    2023-10..2026-11 3.13.11              |.............=======|
  ?   org.openidentityplatform.openig      2026-06..2026-10 6.2.0                |..................==|
  R   io.joynr.java.core                   2026-01..2026-09 1.24.10              |.................===|
  R   io.github.jolt-community.jolt        2025-09..2026-08 1.3.0                |.................==.|
  ?   org.kill-bill.billing                2026-06..2026-07 0.42.2               |..................=.|
    + 13 more: dev.getelements.elements, it.netgrid, network.sloud.hytale, com.uchicom, com.google.tsunami, io.github.avistotelecom, org.apache.opennlp, com.google.template, io.github.openfeign.querydsl, org.reploop, com.guicedee.services, io.github.jbock-java, (+1 more)
org.apache.commons.jexl3  [fork: keep `org.apache.commons`, `org.hotrodorm.hotrod` still publishes the name]
  ? * org.apache.commons                   2024-06..2026-10 3.7.1                |..............======|
  ?   org.hotrodorm.hotrod                 2025-07..2026-11 5.1.28               |................====|
org.slf4j.simple  [fork: keep `org.slf4j`, `com.atomgraph.etl.json` still publishes the name]
  A * org.slf4j                            2017-04..2026-09 2.0.20               |====================|
  ?   com.atomgraph.etl.json               2026-11..2026-11 1.0.9                |...................=|
  ?   de.uniks                             2026-10..2026-11 4.8.1405             |...................=|
  R   io.github.huaweicloud                2023-08..2026-10 1.2.0                |.............=======|
  R   eu.maveniverse.maven.plugins         2024-05..2026-02 0.15.4               |..............====..|
  R   io.btrace                            2025-12..2026-02 0.14.0               |.................=..|
    + 25 more: dev.neovoxel.jarflow, io.github.mario-bezerra, com.vajrapulse, no.elixir, com.mineplex.studio.sdk, se.bjurr.gitchangelog, io.github.eschizoid, cz.o2.proxima, dev.lukebemish, io.github.lizhi404, io.opentelemetry.contrib, io.github.qsy7.java.examples, (+13 more)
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
org.reactivestreams  [fork: keep `org.reactivestreams`, `com.guicedee.modules.services` still publishes the name]
  A * org.reactivestreams                  2017-12..2022-05 1.0.4                |..=========.........|
  ?   com.guicedee.modules.services        2026-07..2026-11 2.5.1                |..................==|
  R   dev.ikm.jpms                         2024-01..2024-08 1.0.3-r6             |.............===....|
com.google.guice  [fork: keep `com.google.inject`, `com.guicedee.modules.services` still publishes the name]
  A * com.google.inject                    2018-02..2023-05 7.0.0                |..===========.......|
  R   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   com.carrotsearch.thirdparty.google.inject 2026-09..2026-09 7.0.1                |...................=|
  ?   io.airlift                           2026-08..2026-08 10                   |..................=.|
  R   ru.vyarus.guice.jakarta              2023-04..2023-04 5.1.0-rc.2           |............=.......|
  R   com.guicedee.services                2019-11..2022-02 1.2.2.1-jre17        |.....======.........|
    + 4 more: io.forestframework, ca.stellardrift.guice-backport, com.jwebmp.inject, org.sonatype.sisu
com.google.guice.extensions.assistedinject  [fork: keep `com.google.inject.extensions`, `com.guicedee.modules.services` still publishes the name]
  A * com.google.inject.extensions         2018-02..2023-05 7.0.0                |..===========.......|
  R   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   io.airlift                           2026-08..2026-08 10                   |..................=.|
  R   ru.vyarus.guice.jakarta              2023-04..2023-04 5.1.0-rc.2           |............=.......|
  R   com.guicedee.services                2020-06..2022-02 1.2.2.1-jre17        |......=====.........|
  R   io.forestframework                   2021-06..2021-06 5.0.1.1              |........=...........|
    + 4 more: ca.stellardrift.guice-backport.extensions, com.guicedee.services.extensions, com.jwebmp.inject.extensions, org.sonatype.sisu.inject
com.google.guice.extensions.grapher  [fork: keep `com.google.inject.extensions`, `com.guicedee.modules.services` still publishes the name]
  A * com.google.inject.extensions         2018-02..2023-05 7.0.0                |..===========.......|
  R   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   io.airlift                           2026-08..2026-08 10                   |..................=.|
  R   ru.vyarus.guice.jakarta              2023-04..2023-04 5.1.0-rc.2           |............=.......|
  R   com.guicedee.services                2020-07..2022-02 1.2.2.1-jre17        |.......====.........|
  R   io.forestframework                   2021-06..2021-06 5.0.1.1              |........=...........|
    + 4 more: ca.stellardrift.guice-backport.extensions, com.guicedee.services.extensions, com.jwebmp.inject.extensions, org.sonatype.sisu.inject
com.google.guice.extensions.jmx  [fork: keep `com.google.inject.extensions`, `com.guicedee.modules.services` still publishes the name]
  A * com.google.inject.extensions         2018-02..2023-05 7.0.0                |..===========.......|
  R   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   io.airlift                           2026-08..2026-08 10                   |..................=.|
  R   ru.vyarus.guice.jakarta              2023-04..2023-04 5.1.0-rc.2           |............=.......|
  R   com.guicedee.services                2020-07..2022-02 1.2.2.1-jre17        |.......====.........|
  R   io.forestframework                   2021-06..2021-06 5.0.1.1              |........=...........|
    + 4 more: ca.stellardrift.guice-backport.extensions, com.guicedee.services.extensions, com.jwebmp.inject.extensions, org.sonatype.sisu.inject
org.apache.commons.collections4  [fork: keep `org.apache.commons`, `com.guicedee.modules.services` still publishes the name]
  A * org.apache.commons                   2018-07..2026-08 4.6.0                |...================.|
  R   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   org.apache.directory.api             2026-05..2026-09 2.1.9                |..................==|
  R   io.github.qudtlib                    2024-12..2025-10 7.1.1                |...............===..|
  R   de.jball                             2025-07..2025-07 0.9.0                |................=...|
  R   com.guicedee.services                2019-11..2022-02 1.2.2.1-jre17        |.....======.........|
    + 1 more: com.jwebmp.jpms.commons
org.apache.poi.poi  [fork: keep `org.apache.poi`, `com.guicedee.modules.services` still publishes the name]
  A * org.apache.poi                       2021-01..2026-10 6.0.0                |........============|
  R   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   ai.platon.pulsar                     2026-08..2026-10 4.14.3               |..................==|
  ?   io.github.mahendranchinnaiah         2026-10..2026-10 1.0.0                |...................=|
  R   io.github.itgemini                   2024-12..2026-02 2.2.5                |...............===..|
  R   io.github.daichangya                 2025-12..2025-12 5.1.1                |.................=..|
    + 15 more: com.jsdiff, io.gitee.tikadoc, io.github.geminit-it, io.github.mianalysis, com.liferay, com.crealytics, com.codoid.products, ch.exense.step.library, com.guicedee.services, io.github.rocketmadev, org.datakurator, org.lucee, (+3 more)
dev.dirs  [fork: keep `dev.dirs`, `io.get-coursier.util` still publishes the name]
  ? * dev.dirs                             2020-06..2021-04 26                   |......===...........|
  ?   io.get-coursier.util                 2026-11..2026-11 0.2.0                |...................=|
org.apache.sis.referencing  [fork: keep `org.apache.sis.core`, `org.openldes.ldio` still publishes the name]
  A * org.apache.sis.core                  2019-09..2026-10 1.7                  |.....===============|
  ?   org.openldes.ldio                    2026-11..2026-11 3.2.2                |...................=|
  R   be.vlaanderen.informatievlaanderen.ldes.ldio 2024-12..2024-12 2.12.0               |...............=....|
org.jboss.logging  [fork: keep `org.jboss.logging`, `org.openldes.ldio` still publishes the name]
  A * org.jboss.logging                    2018-02..2026-03 3.6.3.Final          |..=================.|
  ?   org.openldes.ldio                    2026-11..2026-11 3.2.2                |...................=|
  R   io.quarkus                           2024-09..2026-10 4.0.0.Beta2          |...............=====|
  R   org.jboss.ironjacamar                2026-05..2026-08 1.5.28.Final         |..................=.|
  R   io.appform.ranger                    2025-11..2026-08 2.0.0-RC6            |.................==.|
  R   org.tinystruct                       2026-05..2026-08 1.0.9                |..................=.|
    + 5 more: be.vlaanderen.informatievlaanderen.ldes.ldio, io.mvnpm, ch.nerdin, com.abavilla, com.guicedee.services
com.azure.storage.blob  [fork: keep `com.azure`, `org.openldes.ldio` still publishes the name]
  A * com.azure                            2020-06..2026-11 12.38.0-beta.1       |......==============|
  ?   org.openldes.ldio                    2026-11..2026-11 3.2.2                |...................=|
  R   org.apache.jackrabbit                2026-04..2026-07 2.4.0                |..................=.|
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
app.photofox.vipsffm  [fork: keep `app.photofox.vips-ffm`, `com.lopcode.vips-ffm` still publishes the name]
  ? * app.photofox.vips-ffm                2024-09..2026-11 1.10.0               |...............=====|
  ?   com.lopcode.vips-ffm                 2026-11..2026-11 1.11.1               |...................=|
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
com.headius.invokebinder  [fork: keep `com.headius`, `org.sahli.asciidoc.confluence.publisher` still publishes the name]
  A * com.headius                          2017-10..2026-07 1.16                 |.==================.|
  R   org.sahli.asciidoc.confluence.publisher 2026-03..2026-10 0.36.0               |..................==|
  R   org.springframework.cloud            2024-11..2026-06 4.3.4                |...............====.|
  R   com.lealceldeiro                     2025-02..2026-03 2.3.1                |...............====.|
  R   ch.ifocusit.livingdoc                2025-05..2025-05 2.16                 |................=...|
  R   de.jcup.asp                          2021-09..2022-04 1.4.1                |.........==.........|
    + 2 more: org.asciidoctor, org.jruby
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
  ? * org.seleniumhq.selenium              2026-08..2026-09 4.49.0               |..................==|
  ?   com.github.aquality-automation       2026-08..2026-09 4.26.0               |..................==|
com.microsoft.credentialstorage  [fork: keep `com.microsoft`, `io.alapierre` still publishes the name]
  ? * com.microsoft                        2022-05..2024-09 1.0.3                |..........======....|
  ?   io.alapierre                         2026-09..2026-09 1.0.4                |...................=|
org.locationtech.jts  [fork: keep `org.locationtech.jts`, `org.datasyslab` still publishes the name]
  ? * org.locationtech.jts                 2018-06..2024-08 1.20.0               |...=============....|
  ?   org.datasyslab                       2026-09..2026-09 1.21.0-datasyslab-1  |...................=|
com.dlsc.atlantafx.themes  [fork: keep `com.dlsc.atlantafx`, `io.xpipe` still publishes the name]
  ? * com.dlsc.atlantafx                   2026-05..2026-05 1.9.0                |..................=.|
  ?   io.xpipe                             2026-09..2026-09 1.9.1                |..................=.|
org.hsqldb  [fork: keep `org.hsqldb`, `io.synclite` still publishes the name]
  A * org.hsqldb                           2021-04..2024-11 2.7.4                |........========....|
  ?   io.synclite                          2026-07..2026-09 1.1.0                |..................=.|
  R   com.github.massamany                 2025-08..2025-09 1.2.3                |.................=..|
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
org.bytedeco.cpython.platform  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  A * org.bytedeco                         2019-04..2026-08 3.14.7-1.5.14        |....===============.|
  ?   io.github.mullerhai                  2026-07..2026-09 3.14.7-1.5.14-GA-1.0 |..................=.|
  R   cn.wangshuyi                         2023-10..2023-10 3.10.2-1.5.7         |.............=......|
org.bytedeco.cuda.platform.redist  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2020-09..2026-08 13.3-9.25-1.5.14     |.......============.|
  ?   io.github.mullerhai                  2026-07..2026-09 13.3-9.25-1.5.14-GA-1.0 |..................=.|
org.bytedeco.cuda.redist  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-07..2026-09 13.3-9.25-1.5.14-GA-1.0 |..................=.|
org.bytedeco.cuda  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  A * org.bytedeco                         2019-04..2026-08 13.3-9.25-1.5.14     |....===============.|
  ?   io.github.mullerhai                  2026-07..2026-09 13.3-9.25-1.5.14-GA-1.0 |..................=.|
  R   us.ihmc                              2025-01..2025-01 12.6-9.5-1.5.11-ihmc-2 |...............=....|
org.bytedeco.cuda.platform  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2019-04..2026-08 13.3-9.25-1.5.14     |....===============.|
  ?   io.github.mullerhai                  2026-07..2026-09 13.3-9.25-1.5.14-GA-1.0 |..................=.|
org.bytedeco.ffmpeg.platform  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  A * org.bytedeco                         2019-04..2026-08 8.1.2-1.5.14         |....===============.|
  ?   io.github.mullerhai                  2026-07..2026-09 8.1.2-1.5.14-GA-1.0  |..................=.|
  R   us.ihmc                              2023-06..2023-06 6.0-1.5.9            |............=.......|
org.bytedeco.ffmpeg  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  A * org.bytedeco                         2019-04..2026-08 8.1.2-1.5.14         |....===============.|
  ?   io.github.mullerhai                  2026-07..2026-09 8.1.2-1.5.14-GA-1.0  |..................=.|
  R   us.ihmc                              2023-06..2025-01 7.1-1.5.11-ihmc-2    |............====....|
  R   com.github.javacpp-nogpl             2020-09..2020-09 4.3.1-1.5.4          |.......=............|
org.bytedeco.cpython  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  A * org.bytedeco                         2019-04..2026-08 3.14.7-1.5.14        |....===============.|
  ?   io.github.mullerhai                  2026-07..2026-09 3.14.7-1.5.14-GA-1.0 |..................=.|
  R   us.ihmc                              2025-02..2025-02 3.11.3-1.5.11-ihmc-2 |...............=....|
  R   cn.wangshuyi                         2023-10..2023-10 3.10.13-1.5.7.2      |.............=......|
org.bytedeco.javacpp.platform  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  A * org.bytedeco                         2020-04..2026-08 1.5.14               |......=============.|
  ?   io.github.mullerhai                  2026-07..2026-09 1.5.14-GA-1.0        |..................=.|
  R   org.apache.tika                      2024-07..2024-10 3.0.0                |..............==....|
  R   us.ihmc                              2023-06..2023-06 1.5.9                |............=.......|
org.bytedeco.openblas.platform  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  A * org.bytedeco                         2019-04..2026-08 0.3.34-1.5.14        |....===============.|
  ?   io.github.mullerhai                  2026-07..2026-09 0.3.34-1.5.14-GA-1.0 |..................=.|
  R   us.ihmc                              2023-06..2023-06 0.3.23-1.5.9         |............=.......|
  R   de.uni-mannheim.informatik.dws.melt  2022-06..2022-06 3.3                  |..........=.........|
org.bytedeco.numpy  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2019-04..2026-08 2.5.1-1.5.14         |....===============.|
  ?   io.github.mullerhai                  2026-07..2026-09 2.5.1-1.5.14-GA-1.0  |..................=.|
org.bytedeco.numpy.platform  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2019-04..2026-08 2.5.1-1.5.14         |....===============.|
  ?   io.github.mullerhai                  2026-07..2026-09 2.5.1-1.5.14-GA-1.0  |..................=.|
org.bytedeco.javacpp  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  A * org.bytedeco                         2019-04..2026-08 1.5.14               |....===============.|
  ?   io.github.mullerhai                  2026-07..2026-09 1.5.14-GA-1.0        |..................=.|
  R   us.ihmc                              2023-06..2025-01 1.5.11-ihmc-2        |............====....|
  R   ai.polus.utils                       2024-06..2024-06 2.0.7                |..............=.....|
  R   com.github.vinhkhuc                  2023-05..2023-05 0.5                  |............=.......|
  R   com.alibaba.alink                    2021-10..2022-10 0.2.0-0.6            |.........===........|
    + 5 more: cn.langpy, org.flinkextended, org.deeplearning4j, org.nd4j, io.github.carschno
org.bytedeco.openblas  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  A * org.bytedeco                         2019-04..2026-08 0.3.34-1.5.14        |....===============.|
  ?   io.github.mullerhai                  2026-07..2026-09 0.3.34-1.5.14-GA-1.0 |..................=.|
  R   us.ihmc                              2023-06..2025-02 0.3.23-1.5.11-ihmc-2 |............====....|
org.bytedeco.tensorrt  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2019-04..2026-08 11.2-1.5.14          |....===============.|
  ?   io.github.mullerhai                  2026-08..2026-09 11.2-1.5.14-GA-1.0   |..................=.|
org.bytedeco.opencv  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  A * org.bytedeco                         2019-04..2026-08 4.14.0-1.5.14        |....===============.|
  ?   io.github.mullerhai                  2026-07..2026-09 4.14.0-1.5.14-GA-1.0 |..................=.|
  R   us.ihmc                              2023-06..2025-02 4.7.0-1.5.11-ihmc-2  |............====....|
org.bytedeco.tritonserver  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2022-02..2026-08 2.71.0-1.5.14        |..........=========.|
  ?   io.github.mullerhai                  2026-08..2026-09 2.71.0-1.5.14-GA-1.0 |..................=.|
org.bytedeco.cuda.redist.npp.linux.x86_64  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-07..2026-09 13.3-9.25-1.5.14-GA-1.0 |..................=.|
org.bytedeco.cuda.redist.npp.windows.x86_64  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-07..2026-09 13.3-9.25-1.5.14-GA-1.0 |..................=.|
org.bytedeco.cuda.redist.cusparse.linux.x86_64  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-08..2026-09 13.3-9.25-1.5.14-GA-1.0 |..................=.|
org.bytedeco.cuda.redist.cusparse.windows.x86_64  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-08..2026-09 13.3-9.25-1.5.14-GA-1.0 |..................=.|
org.bytedeco.cuda.redist.cusolver.linux.x86_64  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-08..2026-09 13.3-9.25-1.5.14-GA-1.0 |..................=.|
org.bytedeco.cuda.redist.cusolver.windows.x86_64  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-08..2026-09 13.3-9.25-1.5.14-GA-1.0 |..................=.|
org.bytedeco.cuda.redist.cudnn.linux.x86_64  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-08..2026-08 13.3-9.25-1.5.14-GA-1.0 |..................=.|
org.bytedeco.cuda.redist.cudnn.windows.x86_64  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-08..2026-08 13.3-9.25-1.5.14-GA-1.0 |..................=.|
org.bytedeco.cuda.redist.cublas.linux.x86_64  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-08..2026-08 13.3-9.25-1.5.14-GA-1.0 |..................=.|
org.bytedeco.cuda.redist.cublas.windows.x86_64  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-08..2026-08 13.3-9.25-1.5.14-GA-1.0 |..................=.|
org.bytedeco.cuda.redist.linux.arm64  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-07..2026-08 13.3-9.25-1.5.14-GA-1.0 |..................=.|
org.bytedeco.cuda.redist.linux.x86_64  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-07..2026-08 13.3-9.25-1.5.14-GA-1.0 |..................=.|
org.bytedeco.cuda.redist.windows.x86_64  [fork: keep `org.bytedeco`, `io.github.mullerhai` still publishes the name]
  ? * org.bytedeco                         2025-10..2026-08 13.3-9.25-1.5.14     |.................==.|
  ?   io.github.mullerhai                  2026-07..2026-08 13.3-9.25-1.5.14-GA-1.0 |..................=.|
```

## shaded (178)

The natural-namespace owner is the earliest and most-recent publisher; every other group merely shades or bundles the name. Resolution is unchanged; this just records the decision so the module drops off the report.

- The owner is also the most-recent publisher (there is no later successor).
- The owner is the closest groupId to the module name: it shares the longest leading-segment prefix (hyphens ignored), even if the name is not strictly under it.
- Allow the natural owner; reject every group that merely shades the name.

| count | current owner | new owner(s) |
|---:|---|---|
| 2 | `org.opendaylight.yangtools` | `org.opendaylight.yangtools, org.opendaylight.netconf` |
| 1 | `com.github.librepdf` | `com.github.librepdf, com.github.kwart.jsign` |
| 1 | `io.github.classgraph` | `io.github.classgraph, io.github.it-gorillaz, io.github.mtrevisan, io.github.shenbinglife, io.github.eisop, io.github.azodox, io.github.kojiv, io.github.openfeign.querydsl, io.github.mingeun0507, io.github.alabijak, io.github.api-ghost-agent` |
| 1 | `io.github.pdvrieze.xmlutil` | `io.github.pdvrieze.xmlutil, io.github.pdvrieze` |
| 1 | `org.apache.arrow` | `org.apache.arrow, org.apache.pinot` |
| 1 | `org.apache.fory` | `org.apache.fory, org.apache.pinot` |
| 1 | `org.apache.logging.log4j` | `org.apache.logging.log4j, org.apache.meecrowave, org.apache.storm, org.apache.hadoop, org.apache.pulsar, org.apache.hbase.operator.tools, org.apache.pinot, org.apache.flink, org.apache.jena, org.apache.tika, org.apache.calcite.avatica, org.apache.seatunnel, org.apache.servicemix.bundles, org.apache.bahir, org.apache.inlong, org.apache.hudi, org.apache.knox, org.apache.kylin, org.apache.doris, org.apache.hive` |
| 1 | `org.apache.logging.log4j` | `org.apache.logging.log4j, org.apache.tika` |
| 1 | `org.apache.maven.resolver` | `org.apache.maven.resolver, org.apache.druid` |
| 1 | `org.flywaydb` | `org.flywaydb, org.flywaydb.pro, org.flywaydb.enterprise` |
| 1 | `org.junit.jupiter` | `org.junit.jupiter, org.junit.platform` |
| 1 | `org.neo4j` | `org.neo4j, org.neo4j.connectors` |
| 1 | `org.neo4j.bolt` | `org.neo4j.bolt, org.neo4j.connectors` |
| 1 | `org.neo4j.driver` | `org.neo4j.driver, org.neo4j.connectors` |
| 1 | `org.opendaylight.mdsal` | `org.opendaylight.mdsal, org.opendaylight.netconf` |

```
org.bouncycastle.lts.prov  [owned by `org.bouncycastle`; 3 other group(s) shade the name]
  A * org.bouncycastle                     2023-06..2026-12 2.73.14              |............========|
  ?   org.apache.seatunnel                 2026-09..2026-11 3.1.0                |...................=|
  R   org.brylex                           2026-05..2026-05 0.2                  |..................=.|
  R   io.kestra.plugin                     2025-06..2025-08 0.24.0               |................=...|
org.mockbukkit.mockbukkit  [owned by `org.mockbukkit.mockbukkit`; 2 other group(s) shade the name]
  A * org.mockbukkit.mockbukkit            2024-11..2026-12 4.131.0              |...............=====|
  ?   com.620cloud.server                  2026-08..2026-11 26.3-52              |..................==|
  R   com.mineplex.studio                  2024-11..2026-02 1.21.11-R0.1-43      |...............===..|
org.codehaus.plexus.interpolation  [owned by `org.codehaus.plexus`; 2 other group(s) shade the name]
  A * org.codehaus.plexus                  2025-11..2026-12 1.30.1               |.................===|
  ?   org.pipelineframework                2026-10..2026-10 26.10.1              |...................=|
  R   me.chrissw-r1                        2025-11..2025-12 1.2.5                |.................=..|
com.azure.http.netty  [owned by `com.azure`; 1 other group(s) shade the name]
  ? * com.azure                            2019-11..2026-12 1.18.0               |.....===============|
  ?   io.lakefs                            2026-06..2026-11 0.26.0               |..................==|
org.teavm.jso.apis  [owned by `org.teavm`; 2 other group(s) shade the name]
  A * org.teavm                            2022-04..2026-12 0.17.1               |..........==========|
  ?   io.github.jarrunner.teavm            2026-10..2026-12 0.17.0-jr.1          |...................=|
  R   com.fermyon                          2022-09..2023-02 0.2.8                |...........==.......|
org.teavm.jso  [owned by `org.teavm`; 2 other group(s) shade the name]
  A * org.teavm                            2022-04..2026-12 0.17.1               |..........==========|
  ?   io.github.jarrunner.teavm            2026-10..2026-12 0.17.0-jr.1          |...................=|
  R   com.fermyon                          2022-09..2023-02 0.2.8                |...........==.......|
io.github.classgraph  [owned by `io.github.classgraph`; 73 other group(s) shade the name]
  A * io.github.classgraph                 2018-08..2026-12 4.8.201              |...=================|
  ?   eu.europa.ted.eforms                 2026-09..2026-11 0.14.0               |...................=|
  R   io.github.openfeign.querydsl         2023-10..2026-11 5.1.2                |.............=======|
  R   org.javastro.vodsl                   2022-02..2026-11 0.4.11               |..........==========|
  R   org.finos.legend.engine              2025-10..2026-11 4.152.3              |.................===|
  R   software.amazon.glue                 2021-06..2026-09 2.0.0                |.........===========|
    + 78 more: org.dominokit, com.datarobot, dev.sixpack, tech.neander, org.finos.legend.sdlc, org.paramixel, dev.getelements.elements.crossfire, com.netgrif, org.plumelib, com.google.tsunami, org.finos.legend.depot, io.github.api-ghost-agent, (+66 more)
io.github.classgraph.vfs  [owned by `io.github.classgraph`; 1 other group(s) shade the name]
  ? * io.github.classgraph                 2026-10..2026-12 5.0.3                |...................=|
  ?   de.redsix                            2026-11..2026-11 1.5.0                |...................=|
org.eclipse.jetty.server  [owned by `org.eclipse.jetty`; 11 other group(s) shade the name]
  A * org.eclipse.jetty                    2018-11..2026-12 12.1.16              |...=================|
  ?   org.robotframework                   2026-11..2026-11 4.1.3                |...................=|
  R   org.sonatype.nexus.common.components 2026-02..2026-08 3.90.5-01            |.................==.|
  R   com.yahoo.vespa                      2026-03..2026-05 8.683.24             |..................=.|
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
org.eclipse.jetty.http  [owned by `org.eclipse.jetty`; 2 other group(s) shade the name]
  ? * org.eclipse.jetty                    2018-11..2026-12 12.1.16              |...=================|
  ?   io.debezium                          2026-11..2026-11 3.8.0.Alpha2         |...................=|
  ?   com.olexyn.min.http.server           2026-10..2026-10 0.3.0                |...................=|
org.eclipse.jetty.security  [owned by `org.eclipse.jetty`; 4 other group(s) shade the name]
  A * org.eclipse.jetty                    2018-11..2026-12 12.1.16              |...=================|
  ?   io.debezium                          2026-07..2026-11 3.7.1.Final          |..................==|
  R   org.sonatype.nexus.common.components 2026-02..2026-09 3.95.4-01            |.................===|
  ?   ch.exense.step                       2026-06..2026-07 3.30.1               |..................=.|
  R   org.sonatype.nexus.jetty             2025-09..2026-01 3.87.2-01            |.................=..|
org.eclipse.jetty.http2.common  [owned by `org.eclipse.jetty.http2`; 1 other group(s) shade the name]
  ? * org.eclipse.jetty.http2              2018-11..2026-12 12.1.16              |...=================|
  ?   com.yahoo.vespa                      2026-10..2026-10 8.763.13             |...................=|
org.eclipse.jetty.http2.hpack  [owned by `org.eclipse.jetty.http2`; 1 other group(s) shade the name]
  ? * org.eclipse.jetty.http2              2018-11..2026-12 12.1.16              |...=================|
  ?   com.yahoo.vespa                      2026-10..2026-12 8.797.12             |...................=|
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
org.mongodb.bson  [owned by `org.mongodb`; 1 other group(s) shade the name]
  ? * org.mongodb                          2018-04..2026-12 5.16.0               |..==================|
  ?   com.guicedee.modules.services        2026-08..2026-11 2.5.1                |..................==|
org.mongodb.driver.core  [owned by `org.mongodb`; 1 other group(s) shade the name]
  ? * org.mongodb                          2018-04..2026-12 5.16.0               |..==================|
  ?   com.guicedee.modules.services        2026-08..2026-11 2.5.1                |..................==|
org.mongodb.driver.reactivestreams  [owned by `org.mongodb`; 1 other group(s) shade the name]
  ? * org.mongodb                          2020-01..2026-12 5.16.0               |......==============|
  ?   com.guicedee.modules.services        2026-08..2026-11 2.5.1                |..................==|
org.mongodb.bson.record.codec  [owned by `org.mongodb`; 1 other group(s) shade the name]
  ? * org.mongodb                          2022-04..2026-12 5.16.0               |..........==========|
  ?   com.guicedee.modules.services        2026-08..2026-11 2.5.1                |..................==|
jakarta.el  [owned by `jakarta.el`; 7 other group(s) shade the name]
  A * jakarta.el                           2020-08..2026-12 6.1.0-M3             |.......=============|
  R   org.open-metadata                    2026-05..2026-11 1.12.15              |..................==|
  R   org.apache.tomcat                    2020-11..2026-11 10.1.62              |.......=============|
  ?   dev.thihup.joel                      2026-11..2026-11 6.1.0-M2             |...................=|
  R   com.heroku                           2024-05..2026-07 10.1.56.0            |..............=====.|
  R   org.jboss.spec.jakarta.el            2020-12..2025-11 6.0.2.Final          |.......===========..|
    + 2 more: com.guicedee.services, org.tomitribe.jamira
com.github.librepdf.openpdf  [owned by `com.github.librepdf`; 6 other group(s) shade the name]
  A * com.github.librepdf                  2018-09..2026-12 4.0.0                |...=================|
  R   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   io.github.icarius4iu                 2026-06..2026-06 0.1.0                |..................=.|
  R   net.ioze                             2026-01..2026-01 1.0.9                |.................=..|
  R   org.computate                        2023-11..2024-02 2.0.2                |.............==.....|
  R   io.github.darkxanter                 2023-10..2023-10 1.3.31               |.............=......|
    + 2 more: com.github.kwart.jsign, com.guicedee.services
org.opendaylight.mdsal.dom.api  [owned by `org.opendaylight.mdsal`; 0 other group(s) shade the name]
  ? * org.opendaylight.mdsal               2019-07..2026-12 14.0.23              |.....===============|
  ?   org.opendaylight.netconf             2026-09..2026-09 12.0.1               |...................=|
org.opendaylight.yangtools.yang.model.export  [owned by `org.opendaylight.yangtools`; 0 other group(s) shade the name]
  ? * org.opendaylight.yangtools           2019-04..2026-12 14.0.26              |....================|
  ?   org.opendaylight.netconf             2026-08..2026-08 11.0.1               |..................=.|
org.opendaylight.yangtools.rfc6536.model.api  [owned by `org.opendaylight.yangtools`; 0 other group(s) shade the name]
  ? * org.opendaylight.yangtools           2019-04..2026-12 14.0.26              |....================|
  ?   org.opendaylight.netconf             2026-10..2026-10 12.0.2               |...................=|
com.clickhouse.jdbc  [owned by `com.clickhouse`; 4 other group(s) shade the name]
  A * com.clickhouse                       2021-12..2026-12 0.11.3               |.........===========|
  ?   io.github.tridog                     2026-07..2026-07 0.7.3-2              |..................=.|
  R   org.apache.seatunnel                 2023-10..2024-10 1.0.2                |.............===....|
  R   io.kestra.plugin                     2022-04..2023-03 0.6.1                |..........===.......|
  R   ru.yandex.clickhouse                 2021-12..2021-12 0.3.2                |.........=..........|
org.eclipse.milo.opcua.sdk.server  [owned by `org.eclipse.milo`; 1 other group(s) shade the name]
  ? * org.eclipse.milo                     2020-01..2026-11 1.2.0-RC4            |......==============|
  ?   cn.iocoder.boot                      2026-11..2026-11 1.2.0-RC3-preview-20261123 |...................=|
org.eclipse.milo.opcua.stack.core  [owned by `org.eclipse.milo`; 1 other group(s) shade the name]
  ? * org.eclipse.milo                     2020-01..2026-11 1.2.0-RC4            |......==============|
  ?   cn.iocoder.boot                      2026-11..2026-11 1.2.0-RC3-preview-20261123 |...................=|
org.eclipse.milo.examples.client  [owned by `org.eclipse.milo`; 1 other group(s) shade the name]
  ? * org.eclipse.milo                     2020-01..2026-11 1.2.0-RC4            |......==============|
  ?   cn.iocoder.boot                      2026-11..2026-11 1.2.0-RC3-preview-20261123-jdk8 |...................=|
org.eclipse.milo.examples.server  [owned by `org.eclipse.milo`; 1 other group(s) shade the name]
  ? * org.eclipse.milo                     2020-09..2026-11 1.2.0-RC4            |.......=============|
  ?   cn.iocoder.boot                      2026-11..2026-11 1.2.0-RC3-preview-20261123 |...................=|
org.eclipse.milo.opcua.sdk.client  [owned by `org.eclipse.milo`; 1 other group(s) shade the name]
  ? * org.eclipse.milo                     2020-01..2026-11 1.2.0-RC4            |......==============|
  ?   cn.iocoder.boot                      2026-11..2026-11 1.2.0-RC3-preview-20261123 |...................=|
org.eclipse.milo.opcua.sdk.core  [owned by `org.eclipse.milo`; 1 other group(s) shade the name]
  ? * org.eclipse.milo                     2020-01..2026-11 1.2.0-RC4            |......==============|
  ?   cn.iocoder.boot                      2026-11..2026-11 1.2.0-RC3-preview-20261123 |...................=|
org.eclipse.milo.opcua.sdk.dtd.core  [owned by `org.eclipse.milo`; 1 other group(s) shade the name]
  ? * org.eclipse.milo                     2025-04..2026-11 1.2.0-RC4            |................====|
  ?   cn.iocoder.boot                      2026-11..2026-11 1.2.0-RC3-preview-20261123-jdk8 |...................=|
org.eclipse.milo.opcua.sdk.dtd.manager  [owned by `org.eclipse.milo`; 1 other group(s) shade the name]
  ? * org.eclipse.milo                     2025-04..2026-11 1.2.0-RC4            |................====|
  ?   cn.iocoder.boot                      2026-11..2026-11 1.2.0-RC3-preview-20261123-jdk8 |...................=|
org.eclipse.milo.opcua.sdk.dtd.reader  [owned by `org.eclipse.milo`; 1 other group(s) shade the name]
  ? * org.eclipse.milo                     2025-04..2026-11 1.2.0-RC4            |................====|
  ?   cn.iocoder.boot                      2026-11..2026-11 1.2.0-RC3-preview-20261123-jdk8 |...................=|
org.eclipse.milo.opcua.stack.encoding.json  [owned by `org.eclipse.milo`; 1 other group(s) shade the name]
  ? * org.eclipse.milo                     2025-04..2026-11 1.2.0-RC4            |................====|
  ?   cn.iocoder.boot                      2026-11..2026-11 1.2.0-RC3-preview-20261123-jdk8 |...................=|
org.eclipse.milo.opcua.stack.encoding.xml  [owned by `org.eclipse.milo`; 1 other group(s) shade the name]
  ? * org.eclipse.milo                     2025-04..2026-11 1.2.0-RC4            |................====|
  ?   cn.iocoder.boot                      2026-11..2026-11 1.2.0-RC3-preview-20261123-jdk8 |...................=|
org.eclipse.milo.opcua.stack.transport  [owned by `org.eclipse.milo`; 1 other group(s) shade the name]
  ? * org.eclipse.milo                     2025-04..2026-11 1.2.0-RC4            |................====|
  ?   cn.iocoder.boot                      2026-11..2026-11 1.2.0-RC3-preview-20261123 |...................=|
com.qoder.sdk  [owned by `com.qoder.sdk`; 1 other group(s) shade the name]
  ? * com.qoder.sdk                        2026-10..2026-11 0.2.5                |...................=|
  ?   cn.qoder.sdk                         2026-10..2026-11 0.2.5                |...................=|
com.nimbusds.jose.jwt  [owned by `com.nimbusds`; 12 other group(s) shade the name]
  A * com.nimbusds                         2020-08..2026-11 10.11                |.......=============|
  R   com.vaadin                           2025-07..2026-11 3.1.6                |................====|
  ?   ai.starlake.qod                      2026-11..2026-11 19.0.0               |...................=|
  ?   org.ligoj.plugin                     2026-07..2026-07 2.0.0                |..................=.|
  R   fish.payara.security.connectors      2024-05..2026-04 2.9.0                |..............=====.|
  R   org.bonitasoft.connectors            2026-04..2026-04 1.0.0-beta.1         |..................=.|
    + 7 more: org.apache.hadoop, com.waveinformatica.skysso, io.github.swiyu-admin-ch, io.okdp, org.project-kessel, com.liferay, com.thetransactioncompany
org.neo4j.driver  [owned by `org.neo4j.driver`; 1 other group(s) shade the name]
  A * org.neo4j.driver                     2018-02..2026-11 6.4.0                |..==================|
  ?   org.neo4j.connectors                 2026-10..2026-11 6.2.0-s_2.13         |...................=|
  R   org.geneweaver                       2025-06..2025-08 1.7.11               |................==..|
org.junit.jupiter.engine  [owned by `org.junit.jupiter`; 10 other group(s) shade the name]
  A * org.junit.jupiter                    2017-07..2026-11 5.14.5               |.===================|
  ?   io.github.rpost                      2026-07..2026-07 6.0.0-M2             |..................=.|
  R   org.apache.tika                      2024-07..2026-06 4.0.0-beta-1         |..............=====.|
  R   com.janeluo                          2026-04..2026-04 1.0.0                |..................=.|
  R   org.eclipse.pass                     2023-06..2024-01 1.3.0                |............==......|
  R   com.quantego                         2023-11..2023-11 0.6.5                |.............=......|
    + 6 more: com.salesforce.kafka.test, com.trendyol, org.caseine, org.eclipse.rdf4j, com.github.jnr, org.junit.platform
org.junit.platform.launcher  [owned by `org.junit.platform`; 5 other group(s) shade the name]
  A * org.junit.platform                   2017-07..2026-11 1.14.5               |.===================|
  ?   org.apache.tika                      2026-10..2026-10 4.2.0                |...................=|
  R   be.vlaanderen.informatievlaanderen.ldes.ldio 2024-12..2024-12 2.12.0               |...............=....|
  R   com.yascribe                         2023-10..2023-10 1.0.1                |.............=......|
  R   de.gematik                           2021-03..2021-07 0.9.0                |........==..........|
  R   org.epics                            2020-06..2020-06 1.3.2                |.......=............|
org.neo4j.cypherdsl.core  [owned by `org.neo4j`; 0 other group(s) shade the name]
  ? * org.neo4j                            2020-07..2026-11 2025.4.0             |.......=============|
  ?   org.neo4j.connectors                 2026-06..2026-07 6.0.0-s_2.13         |..................=.|
org.jline.terminal.jni  [owned by `org.jline`; 1 other group(s) shade the name]
  ? * org.jline                            2023-10..2026-11 4.7.1                |.............=======|
  ?   fish.payara.extras                   2026-08..2026-11 7.2026.11            |..................==|
org.apache.logging.log4j  [owned by `org.apache.logging.log4j`; 317 other group(s) shade the name]
  A * org.apache.logging.log4j             2017-11..2026-11 2.25.6               |..==================|
  ?   org.biojava                          2021-10..2026-11 7.4.0                |.........===========|
  ?   org.springframework.cloud            2026-08..2026-11 5.0.5                |..................==|
  ?   io.github.jseqa                      2026-11..2026-11 0.1.1                |...................=|
  R   org.apache.seatunnel                 2022-03..2026-11 3.1.0                |..........==========|
  R   com.mobius-software.protocols.sip    2024-01..2026-11 10.1.0-35            |.............=======|
    + 331 more: dev.mauch, nl.basjes.parse.useragent, com.ibm.galasa, io.github.egonw, org.wordinator, com.alibaba.ververica, io.github.yuku123, io.github.liangqinxin, dk.dma.ais.lib, io.github.beehive-lab, com.alibaba.dts.client, io.kroxylicious, (+319 more)
org.apache.logging.log4j.slf4j.impl  [owned by `org.apache.logging.log4j`; 3 other group(s) shade the name]
  A * org.apache.logging.log4j             2017-11..2026-11 2.25.6               |..==================|
  ?   io.github.basilapi                   2026-11..2026-11 1.0.0                |...................=|
  R   sk.annotation.projects.signito       2025-09..2025-10 1.14.0               |.................=..|
  R   org.foundationdb                     2025-02..2025-09 4.6.5.0              |...............===..|
org.apache.logging.log4j.slf4j2.impl  [owned by `org.apache.logging.log4j`; 6 other group(s) shade the name]
  A * org.apache.logging.log4j             2023-10..2026-11 2.25.6               |.............=======|
  R   org.apache.tika                      2025-04..2026-11 3.4.0                |................====|
  R   net.corda                            2024-07..2026-11 4.14.4               |..............======|
  ?   org.beilstein                        2026-07..2026-11 1.4.4                |..................==|
  R   io.kroxylicious                      2024-12..2026-07 0.23.0               |...............====.|
  R   io.github.alien-tools                2025-07..2025-07 0.2.0                |................=...|
    + 2 more: xyz.gianlu.librespot, io.github.giis-uniovi
org.apache.bcel  [owned by `org.apache.bcel`; 5 other group(s) shade the name]
  A * org.apache.bcel                      2017-09..2026-11 6.14.1               |.===================|
  R   com.github.kwart.jd                  2025-10..2026-11 1.3.0-RC-1           |.................===|
  ?   io.spicelabs                         2026-08..2026-08 0.17.4               |..................=.|
  R   com.github.spotbugs                  2024-10..2026-07 4.7.0                |...............====.|
  R   org.checkerframework.annotatedlib    2018-02..2020-10 6.5.0                |..======............|
  R   org.checkerframework                 2018-02..2018-02 0.0.1                |..=.................|
com.graphqljava  [owned by `com.graphql-java`; 3 other group(s) shade the name]
  A * com.graphql-java                     2020-11..2026-11 0.0.0-2026-11-25T10-03-49-c3ac876 |.......=============|
  ?   com.guicedee.modules.services        2026-07..2026-11 2.5.1                |..................==|
  R   com.liferay                          2025-05..2025-05 19.11.JAKARTA-LIFERAY-PATCHED-1 |................=...|
  R   io.github.my-workforce               2022-07..2023-07 19.6                 |...........==.......|
com.github.luben.zstd_jni  [owned by `com.github.luben`; 23 other group(s) shade the name]
  A * com.github.luben                     2018-06..2026-11 1.6.0-1              |...=================|
  R   com.snowflake                        2024-12..2026-11 3.5.7                |...............=====|
  R   org.chipsalliance                    2024-02..2026-11 2.2.0                |..............======|
  R   org.apache.iotdb                     2024-11..2026-11 2.0.12               |...............=====|
  ?   cc.xiangshan                         2026-11..2026-11 2.2.0                |...................=|
  ?   ru.playa.keycloak                    2026-11..2026-11 26.8.2.1             |...................=|
    + 18 more: org.apache.amoro, com.scylladb, org.apache.tsfile, com.lucasluqui, io.github.kpn-dsh, com.timecho.timechodb, ai.h2o, org.apache.celeborn, com.aliyun.openservices.eas, com.timecho.iotdb, io.moderne, io.spicelabs, (+6 more)
tools.jackson.dataformat.yaml  [owned by `tools.jackson.dataformat`; 2 other group(s) shade the name]
  A * tools.jackson.dataformat             2025-03..2026-11 3.1.9                |................====|
  ?   com.jordansamhi                      2026-10..2026-10 2.0.0                |...................=|
  R   de.fraunhofer.sit.sse.flowdroid      2026-02..2026-02 2.15.1               |.................=..|
tools.jackson.databind  [owned by `tools.jackson.core`; 5 other group(s) shade the name]
  A * tools.jackson.core                   2025-03..2026-11 3.1.9                |................====|
  ?   org.telegram                         2026-11..2026-11 10.4.0               |...................=|
  ?   de.codelix.commandapi                2026-08..2026-08 4.4.0                |..................=.|
  R   com.smartystreets.api                2026-01..2026-07 7.2.0                |.................==.|
  R   software.xdev.mockserver             2026-03..2026-03 2.0.4                |..................=.|
  R   io.github.koinsaari                  2025-11..2025-11 0.1.0                |.................=..|
com.fasterxml.jackson.datatype.joda  [owned by `com.fasterxml.jackson.datatype`; 4 other group(s) shade the name]
  A * com.fasterxml.jackson.datatype       2017-10..2026-11 2.21.9               |.===================|
  R   io.kestra.plugin                     2024-06..2024-08 0.18.1               |..............==....|
  R   org.apache.beam                      2022-05..2023-05 2.48.0               |..........===.......|
  ?   io.siddhi                            2022-11..2023-02 5.1.28               |...........==.......|
  R   com.seeq                             2021-12..2022-08 55.4.9-v202208021422 |.........===........|
com.fasterxml.jackson.datatype.jdk8  [owned by `com.fasterxml.jackson.datatype`; 40 other group(s) shade the name]
  A * com.fasterxml.jackson.datatype       2017-10..2026-11 2.21.9               |.===================|
  R   com.networknt                        2022-08..2026-11 2.5.0                |...........=========|
  ?   org.sonarsource.sonar-lits-plugin    2026-11..2026-11 0.13.0.16223         |...................=|
  ?   io.github.yuku123                    2026-10..2026-10 1.0.50               |...................=|
  ?   sh.oso                               2026-10..2026-10 0.1.6                |...................=|
  R   io.github.unmeshjoshi                2025-10..2026-10 0.1.0-beta.4         |.................===|
    + 35 more: org.octopusden.octopus.cvevalidationservice, org.octopusden.octopus.automation.cve, org.ic4j, org.apache.grails, io.github.tansuasici, ai.onehouse, com.atlan, io.github.demiourgoi, io.kestra.plugin, com.tencent.cloud, hu.webarticum.miniconnect, io.openlineage, (+23 more)
com.fasterxml.jackson.module.paramnames  [owned by `com.fasterxml.jackson.module`; 11 other group(s) shade the name]
  A * com.fasterxml.jackson.module         2017-10..2026-11 2.21.9               |.===================|
  R   com.infobip                          2026-03..2026-08 4.0.0                |..................=.|
  ?   org.realityforge.proton              2026-06..2026-07 0.74                 |..................=.|
  ?   org.realityforge.sting               2026-06..2026-06 0.39                 |..................=.|
  ?   org.realityforge.router.fu           2026-06..2026-06 0.47                 |..................=.|
  ?   org.realityforge.react4j             2026-06..2026-06 0.226                |..................=.|
    + 6 more: org.realityforge.arez, io.kestra, com.araksis, com.araksis.sjd, io.github.codgen, io.micronaut.example
com.fasterxml.jackson.dataformat.toml  [owned by `com.fasterxml.jackson.dataformat`; 7 other group(s) shade the name]
  A * com.fasterxml.jackson.dataformat     2021-04..2026-11 2.21.9               |........============|
  ?   io.github.leasegate                  2026-10..2026-11 0.3                  |...................=|
  R   org.monarchinitiative.vitt           2026-01..2026-01 0.1.0                |.................=..|
  R   com.github.jobservice                2024-02..2024-02 7.0.0-334            |..............=.....|
  R   com.github.cafapi.util.flywayinstaller 2024-02..2024-02 2.0.0-184            |..............=.....|
  R   com.cefoler.configuration            2022-04..2022-05 1.2.4                |..........=.........|
    + 2 more: dev.madetobuild.typedconfig, com.github.nanodeath
com.fasterxml.jackson.module.jaxb  [owned by `com.fasterxml.jackson.module`; 97 other group(s) shade the name]
  A * com.fasterxml.jackson.module         2017-10..2026-11 2.21.9               |.===================|
  ?   com.liquibase                        2026-06..2026-11 6.0.3                |..................==|
  R   com.seeq                             2022-07..2026-11 65.2.7-v202611182040 |..........==========|
  R   com.rovio.ingest                     2024-10..2026-11 1.1.0_spark_3.5.8    |...............=====|
  R   org.apache.seatunnel                 2022-09..2026-11 3.1.0                |...........=========|
  ?   org.apache.gravitino                 2026-06..2026-09 1.3.1                |..................==|
    + 92 more: org.apache.dolphinscheduler, com.solacecoe.connectors, com.oceanbase, io.github.solven-eu.cleanthat, com.datastax.oss, io.cdap.cdap, com.facebook.presto.spark, org.apache.pulsar, com.ascentstream.pulsar, io.github.dodogeny, io.streamnative.connectors, org.apache.phoenix, (+80 more)
org.htmlunit  [owned by `org.htmlunit`; 1 other group(s) shade the name]
  ? * org.htmlunit                         2026-05..2026-11 5.9.0                |..................==|
  ?   com.nordstrom.ui-tools               2026-07..2026-07 4.46.0               |..................=.|
org.htmlunit.corejs  [owned by `org.htmlunit`; 1 other group(s) shade the name]
  ? * org.htmlunit                         2026-05..2026-11 5.9.0                |..................==|
  ?   com.nordstrom.ui-tools               2026-10..2026-10 4.51.0               |...................=|
org.htmlunit.websocket.client  [owned by `org.htmlunit`; 1 other group(s) shade the name]
  ? * org.htmlunit                         2026-05..2026-11 5.9.0                |..................==|
  ?   org.wetator                          2026-06..2026-06 5.2.0                |..................=.|
org.htmlunit.cyberneko  [owned by `org.htmlunit`; 2 other group(s) shade the name]
  ? * org.htmlunit                         2026-05..2026-11 5.9.0                |..................==|
  ?   com.nordstrom.ui-tools               2026-07..2026-11 4.52.0               |..................==|
  ?   org.seleniumhq.selenium              2026-06..2026-06 4.45.0               |..................=.|
org.htmlunit.cssparser  [owned by `org.htmlunit`; 2 other group(s) shade the name]
  ? * org.htmlunit                         2026-05..2026-11 5.9.0                |..................==|
  ?   com.nordstrom.ui-tools               2026-09..2026-09 4.48.0               |..................=.|
  ?   org.seleniumhq.selenium              2026-07..2026-07 4.46.0               |..................=.|
org.hibernate.orm.community.dialects  [owned by `org.hibernate.orm`; 1 other group(s) shade the name]
  ? * org.hibernate.orm                    2022-05..2026-11 8.0.0.CR2            |..........==========|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
org.hibernate.orm.jfr  [owned by `org.hibernate.orm`; 1 other group(s) shade the name]
  ? * org.hibernate.orm                    2023-11..2026-11 8.0.0.CR2            |.............=======|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
org.hibernate.orm.ucp  [owned by `org.hibernate.orm`; 1 other group(s) shade the name]
  ? * org.hibernate.orm                    2024-03..2026-11 8.0.0.CR2            |..............======|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
org.hibernate.orm.vector  [owned by `org.hibernate.orm`; 1 other group(s) shade the name]
  ? * org.hibernate.orm                    2023-11..2026-11 8.0.0.CR2            |.............=======|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
org.hibernate.orm.ant  [owned by `org.hibernate.orm`; 1 other group(s) shade the name]
  ? * org.hibernate.orm                    2021-10..2026-11 8.0.0.CR2            |.........===========|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
org.graalvm.truffle.runtime  [owned by `org.graalvm.truffle`; 1 other group(s) shade the name]
  ? * org.graalvm.truffle                  2023-09..2026-11 25.6.5.1             |.............=======|
  ?   org.kendar.llm                       2026-11..2026-11 1.1.0-jllm           |...................=|
org.graalvm.shadowed.xz  [owned by `org.graalvm.shadowed`; 1 other group(s) shade the name]
  ? * org.graalvm.shadowed                 2024-03..2026-11 25.6.5.1             |..............======|
  ?   io.github.sfali23                    2026-10..2026-10 0.6.0                |...................=|
org.seleniumhq.selenium.devtools_latest  [owned by `org.seleniumhq.selenium`; 1 other group(s) shade the name]
  ? * org.seleniumhq.selenium              2026-06..2026-11 4.54.0               |..................==|
  ?   com.github.aquality-automation       2026-10..2026-10 5.0.1                |...................=|
org.seleniumhq.selenium.grid  [owned by `org.seleniumhq.selenium`; 1 other group(s) shade the name]
  ? * org.seleniumhq.selenium              2019-09..2026-11 4.54.0               |.....===============|
  ?   com.infotel.seleniumRobot            2022-09..2022-09 5.0.4                |...........=........|
org.seleniumhq.selenium.api  [owned by `org.seleniumhq.selenium`; 3 other group(s) shade the name]
  A * org.seleniumhq.selenium              2019-09..2026-11 4.54.0               |.....===============|
  ?   com.github.aquality-automation       2026-08..2026-08 7.5.0                |..................=.|
  R   com.github.saikrishna321             2023-12..2024-01 14.0.4               |.............=......|
  R   ru.sbtqa.tag.pagefactory             2022-09..2023-08 21.0.1               |...........===......|
org.springdoc.openapi.common  [owned by `org.springdoc`; 2 other group(s) shade the name]
  A * org.springdoc                        2020-12..2026-11 2.10.1               |.......=============|
  ?   io.github.vpelikh                    2026-06..2026-08 5.1.0                |..................=.|
  R   io.github.lisi9988                   2025-07..2025-12 2.8.14               |................==..|
org.springdoc.openapi.ui  [owned by `org.springdoc`; 3 other group(s) shade the name]
  A * org.springdoc                        2020-12..2026-11 2.10.1               |.......=============|
  ?   io.github.branislavmalo              2026-08..2026-11 3.2.0-jackson3       |..................==|
  ?   io.github.vpelikh                    2026-06..2026-08 5.1.0                |..................=.|
  R   io.github.lisi9988                   2025-07..2025-12 2.8.14               |................==..|
org.springdoc.openapi.webflux.core  [owned by `org.springdoc`; 2 other group(s) shade the name]
  A * org.springdoc                        2020-12..2026-11 2.10.1               |.......=============|
  ?   io.github.vpelikh                    2026-06..2026-08 5.1.0                |..................=.|
  R   io.github.lisi9988                   2025-08..2025-12 2.8.14               |................==..|
org.springdoc.openapi.webflux.scalar  [owned by `org.springdoc`; 2 other group(s) shade the name]
  A * org.springdoc                        2025-09..2026-11 2.10.1               |.................===|
  ?   io.github.vpelikh                    2026-06..2026-08 5.1.0                |..................=.|
  R   io.github.lisi9988                   2025-12..2025-12 2.8.14               |.................=..|
org.springdoc.openapi.webflux.ui  [owned by `org.springdoc`; 2 other group(s) shade the name]
  A * org.springdoc                        2020-12..2026-11 2.10.1               |.......=============|
  ?   io.github.vpelikh                    2026-06..2026-08 5.1.0                |..................=.|
  R   io.github.lisi9988                   2025-08..2025-12 2.8.14               |................==..|
org.springdoc.openapi.webmvc.core  [owned by `org.springdoc`; 2 other group(s) shade the name]
  A * org.springdoc                        2020-12..2026-11 2.10.1               |.......=============|
  ?   io.github.vpelikh                    2026-06..2026-08 5.1.0                |..................=.|
  R   io.github.lisi9988                   2025-07..2025-12 2.8.14               |................==..|
org.springdoc.openapi.webmvc.scalar  [owned by `org.springdoc`; 2 other group(s) shade the name]
  A * org.springdoc                        2025-09..2026-11 2.10.1               |.................===|
  ?   io.github.vpelikh                    2026-06..2026-08 5.1.0                |..................=.|
  R   io.github.lisi9988                   2025-12..2025-12 2.8.14               |.................=..|
org.springdoc.openapi.ai.common  [owned by `org.springdoc`; 1 other group(s) shade the name]
  ? * org.springdoc                        2026-04..2026-11 3.2.1                |..................==|
  ?   io.github.vpelikh                    2026-06..2026-08 5.1.0                |..................=.|
org.springdoc.openapi.webmvc.ai  [owned by `org.springdoc`; 1 other group(s) shade the name]
  ? * org.springdoc                        2026-04..2026-11 3.2.1                |..................==|
  ?   io.github.vpelikh                    2026-06..2026-08 5.1.0                |..................=.|
org.springdoc.openapi.webflux.ai  [owned by `org.springdoc`; 1 other group(s) shade the name]
  ? * org.springdoc                        2026-04..2026-11 3.2.1                |..................==|
  ?   io.github.vpelikh                    2026-06..2026-08 5.1.0                |..................=.|
org.locationtech.proj4j  [owned by `org.locationtech.proj4j`; 1 other group(s) shade the name]
  ? * org.locationtech.proj4j              2026-06..2026-11 1.5.0                |..................==|
  ?   io.github.emilevictor.neoproj4j      2026-08..2026-08 2.3.0                |..................=.|
org.locationtech.proj4j.epsg  [owned by `org.locationtech.proj4j`; 1 other group(s) shade the name]
  ? * org.locationtech.proj4j              2026-06..2026-11 1.5.0                |..................==|
  ?   io.github.emilevictor.neoproj4j      2026-08..2026-08 2.3.0                |..................=.|
org.locationtech.proj4j.geoapi  [owned by `org.locationtech.proj4j`; 1 other group(s) shade the name]
  ? * org.locationtech.proj4j              2026-05..2026-11 1.5.0                |..................==|
  ?   io.github.emilevictor.neoproj4j      2026-08..2026-08 2.3.0                |..................=.|
org.flywaydb.core  [owned by `org.flywaydb`; 4 other group(s) shade the name]
  A * org.flywaydb                         2017-12..2026-11 13.13.0              |..==================|
  ?   io.github.wu9007                     2026-08..2026-08 9.9.9                |..................=.|
  R   io.github.coolbeevip                 2023-03..2026-01 9.15.2.5             |............======..|
  R   io.gitee.gbase8s                     2025-01..2025-01 6.5.7                |...............=....|
  A   org.flywaydb.enterprise              2020-04..2022-07 9.0.0                |......======........|
  R   io.github.linceln                    2021-07..2021-08 5.0.8                |.........=..........|
    + 1 more: org.flywaydb.pro
org.apache.maven.resolver.spi  [owned by `org.apache.maven.resolver`; 1 other group(s) shade the name]
  ? * org.apache.maven.resolver            2017-06..2026-11 2.0.26               |.===================|
  ?   org.apache.druid                     2026-11..2026-11 39.0.0               |...................=|
  ?   org.jboss.pnc.maven-manipulator      2026-10..2026-10 5.10                 |...................=|
org.apache.maven.resolver  [owned by `org.apache.maven.resolver`; 1 other group(s) shade the name]
  ? * org.apache.maven.resolver            2017-06..2026-11 2.0.26               |.===================|
  ?   com.jcabi                            2026-11..2026-11 0.17.2               |...................=|
org.apache.jena.querybuilder  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2020-05..2026-11 6.3.0                |......==============|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.commonsrdf  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2020-05..2026-11 6.3.0                |......==============|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.fuseki.main  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-12..2026-11 6.3.0                |....================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.fuseki.access  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-12..2026-11 6.3.0                |....================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.fuseki.core  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-12..2026-11 6.3.0                |....================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.geosparql  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2019-09..2026-11 6.3.0                |.....===============|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.text  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-06..2026-11 6.3.0                |...=================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.cmds  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-06..2026-11 6.3.0                |...=================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.tdb2  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-06..2026-11 6.3.0                |...=================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.tdb  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-06..2026-11 6.3.0                |...=================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.dboe.storage  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2019-10..2026-11 6.3.0                |.....===============|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.dboe.trans.data  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-12..2026-11 6.3.0                |....================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.dboe.index.test  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-12..2026-11 6.3.0                |....================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.dboe.index  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-12..2026-11 6.3.0                |....================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.dboe.transaction  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-12..2026-11 6.3.0                |....================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.dboe.base  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2020-01..2026-11 6.3.0                |......==============|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.rdfconnection  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-06..2026-11 6.3.0                |...=================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.shex  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2021-09..2026-11 6.3.0                |.........===========|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.shacl  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2019-10..2026-11 6.3.0                |.....===============|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.arq  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-06..2026-11 6.3.0                |...=================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.core  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-06..2026-11 6.3.0                |...=================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.base  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2018-06..2026-11 6.3.0                |...=================|
  ?   com.vaimee                           2026-06..2026-06 4.3.2                |..................=.|
org.apache.jena.iri3986x  [owned by `org.apache.jena`; 1 other group(s) shade the name]
  ? * org.apache.jena                      2026-01..2026-11 6.3.0                |.................===|
  ?   be.ugent.idlab.knows                 2026-08..2026-08 1.5.1                |..................=.|
org.apache.arrow.flight.core  [owned by `org.apache.arrow`; 1 other group(s) shade the name]
  ? * org.apache.arrow                     2024-04..2026-11 20.0.0               |..............======|
  ?   io.mishmash.stacks.patches           2026-03..2026-11 19.0.0-mmio.1.4      |..................==|
org.apache.arrow.vector  [owned by `org.apache.arrow`; 3 other group(s) shade the name]
  A * org.apache.arrow                     2024-04..2026-11 20.0.0               |..............======|
  ?   io.mishmash.stacks.patches           2026-03..2026-11 19.0.0-mmio.1.4      |..................==|
  ?   io.indextables                       2026-07..2026-07 0.6.0-rc2_spark_4.1.2 |..................=.|
  A   org.apache.pinot                     2025-09..2025-09 1.4.0                |.................=..|
  R   com.salesforce.datacloud             2025-05..2025-08 0.34.0               |................=...|
org.apache.arrow.memory.unsafe  [owned by `org.apache.arrow`; 1 other group(s) shade the name]
  ? * org.apache.arrow                     2024-04..2026-11 20.0.0               |..............======|
  ?   io.mishmash.stacks.patches           2026-03..2026-11 19.0.0-mmio.1.4      |..................==|
org.apache.arrow.memory.core  [owned by `org.apache.arrow`; 1 other group(s) shade the name]
  ? * org.apache.arrow                     2024-04..2026-11 20.0.0               |..............======|
  ?   io.mishmash.stacks.patches           2026-03..2026-11 19.0.0-mmio.1.4      |..................==|
org.apache.arrow.format  [owned by `org.apache.arrow`; 1 other group(s) shade the name]
  ? * org.apache.arrow                     2024-04..2026-11 20.0.0               |..............======|
  ?   io.mishmash.stacks.patches           2026-03..2026-11 19.0.0-mmio.1.4      |..................==|
io.netty.transport.unix.common  [owned by `io.netty`; 1 other group(s) shade the name]
  ? * io.netty                             2017-12..2026-11 4.1.141.Final        |..==================|
  ?   org.reactivemongo                    2026-08..2026-10 1.1.0-RC22           |..................==|
io.netty.transport.epoll.linux.x86_64  [owned by `io.netty`; 4 other group(s) shade the name]
  A * io.netty                             2022-05..2026-11 4.1.141.Final        |..........==========|
  R   org.apache.storm                     2025-05..2026-11 3.2.0                |................====|
  ?   io.camunda.connector                 2026-06..2026-08 8.7.23               |..................=.|
  R   com.atscale.opensource               2026-01..2026-01 1.14                 |.................=..|
  R   org.readutf.orchestrator             2025-02..2025-02 2.0.0                |................=...|
com.microsoft.onnxruntime  [owned by `com.microsoft.onnxruntime`; 1 other group(s) shade the name]
  ? * com.microsoft.onnxruntime            2020-06..2026-11 1.32.0               |.......=============|
  ?   io.github.eduramiba                  2026-06..2026-06 1.26.0               |..................=.|
org.apache.fory.core  [owned by `org.apache.fory`; 0 other group(s) shade the name]
  ? * org.apache.fory                      2025-06..2026-11 1.7.8                |................====|
  ?   org.apache.pinot                     2026-10..2026-10 1.6.0                |...................=|
dev.tamboui.toolkit  [owned by `dev.tamboui`; 2 other group(s) shade the name]
  ? * dev.tamboui                          2026-02..2026-11 0.7.0                |.................===|
  ?   dev.jbang                            2026-07..2026-10 0.143.0              |..................==|
  ?   com.steeplesoft                      2026-08..2026-08 1.0.0                |..................=.|
dev.tamboui.widgets  [owned by `dev.tamboui`; 1 other group(s) shade the name]
  ? * dev.tamboui                          2026-02..2026-11 0.7.0                |.................===|
  ?   com.github.jlangch                   2026-06..2026-10 1.13.14              |..................==|
com.azure.storage.common  [owned by `com.azure`; 2 other group(s) shade the name]
  A * com.azure                            2019-09..2026-11 12.37.0-beta.1       |.....===============|
  R   org.gaul                             2025-11..2026-07 3.3.0                |.................==.|
  ?   org.tomitribe.s3proxy                2026-06..2026-06 3.0.1                |..................=.|
org.eclipse.jgit.pgm  [owned by `org.eclipse.jgit`; 1 other group(s) shade the name]
  ? * org.eclipse.jgit                     2017-12..2026-11 7.8.1.202611041320-r |..==================|
  ?   org.openl.jgit                       2022-01..2023-12 6.8.0.202311291450-openl |..........====......|
de.agilecoders.wicket.webjars  [owned by `de.agilecoders.wicket.webjars`; 1 other group(s) shade the name]
  ? * de.agilecoders.wicket.webjars        2023-10..2026-11 5.0.0                |.............=======|
  ?   io.github.arieslab                   2026-06..2026-06 2.4.2                |..................=.|
io.vertx.web.common  [owned by `io.vertx`; 1 other group(s) shade the name]
  ? * io.vertx                             2020-05..2026-11 4.5.36               |......==============|
  ?   io.quarkus                           2026-09..2026-09 4.0.0.Beta1          |...................=|
io.vertx.circuitbreaker  [owned by `io.vertx`; 1 other group(s) shade the name]
  ? * io.vertx                             2020-05..2026-11 4.5.36               |......==============|
  ?   io.github.the-infinite               2026-07..2026-09 1.0.53               |..................==|
io.vertx.core.logging  [owned by `io.vertx`; 1 other group(s) shade the name]
  ? * io.vertx                             2024-11..2026-11 5.2.3                |...............=====|
  ?   io.quarkus                           2026-10..2026-10 4.0.0.Beta2          |...................=|
io.vertx.codegen.api  [owned by `io.vertx`; 1 other group(s) shade the name]
  ? * io.vertx                             2024-11..2026-11 5.2.3                |...............=====|
  ?   io.smallrye.reactive                 2026-09..2026-09 4.0.2                |...................=|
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
com.github.jknack.handlebars  [owned by `com.github.jknack`; 3 other group(s) shade the name]
  A * com.github.jknack                    2024-03..2026-10 4.5.8                |..............======|
  R   org.craftercms                       2026-04..2026-10 4.7.10               |..................==|
  R   me.bechberger                        2026-01..2026-08 0.1.2                |.................==.|
  ?   org.openidentityplatform.openidm.tools 2026-07..2026-07 7.1.2                |..................=.|
com.aayushatharva.brotli4j  [owned by `com.aayushatharva.brotli4j`; 2 other group(s) shade the name]
  A * com.aayushatharva.brotli4j           2022-12..2026-10 1.24.0               |...........=========|
  ?   net.sourceforge.plantuml             2026-06..2026-06 1.2026.6             |..................=.|
  R   org.apache.orc                       2024-11..2026-01 2.1.4                |...............===..|
org.hibernate.orm.enhance.maven.plugin  [owned by `org.hibernate.orm.tooling`; 1 other group(s) shade the name]
  ? * org.hibernate.orm.tooling            2022-05..2026-10 6.6.59.Final         |..........==========|
  ?   io.github.martinhickson              2026-08..2026-08 6.6.7-bravura-1      |..................=.|
org.jgroups  [owned by `org.jgroups`; 1 other group(s) shade the name]
  ? * org.jgroups                          2022-12..2026-10 5.5.8.Final          |...........=========|
  ?   io.github.martinhickson              2026-09..2026-09 5.3.18-bravura-3     |...................=|
org.threeten.extra  [owned by `org.threeten`; 5 other group(s) shade the name]
  A * org.threeten                         2018-01..2026-10 1.11.0               |..==================|
  R   org.yupana                           2022-01..2026-10 0.43.2               |..........==========|
  ?   fr.insee.trevas                      2026-08..2026-09 2.7.2                |..................==|
  R   org.apache.orc                       2020-01..2026-07 1.9.9                |......=============.|
  R   org.liquibase.ext                    2023-11..2023-11 4.25.0               |.............=......|
  R   com.netease.arctic                   2022-12..2022-12 0.4.0                |...........=........|
org.neo4j.bolt.connection.routed  [owned by `org.neo4j.bolt`; 0 other group(s) shade the name]
  ? * org.neo4j.bolt                       2025-03..2026-10 12.2.2               |................====|
  ?   org.neo4j.connectors                 2026-06..2026-06 6.0.0-RC01-s_2.13    |..................=.|
org.tinylog.api.slf4j  [owned by `org.tinylog`; 1 other group(s) shade the name]
  ? * org.tinylog                          2019-07..2026-10 2.8.1                |.....===============|
  ?   io.github.ynverxe                    2025-05..2025-05 1.0.0-indev          |................=...|
org.tinylog.impl  [owned by `org.tinylog`; 1 other group(s) shade the name]
  ? * org.tinylog                          2019-07..2026-10 2.8.1                |.....===============|
  ?   cn.enaium.cafully                    2023-02..2023-03 1.1.1                |............=.......|
com.apollographql.apollo.gradle.tasks  [owned by `com.apollographql.apollo`; 1 other group(s) shade the name]
  ? * com.apollographql.apollo             2025-06..2026-09 5.2.0                |................====|
  ?   no.beint.apollo                      2026-09..2026-09 5.1.0-beint.2        |..................=.|
io.vavr.test  [owned by `io.vavr`; 1 other group(s) shade the name]
  ? * io.vavr                              2017-11..2026-09 1.0.0                |..==================|
  ?   com.guizmaii                         2026-09..2026-09 1.0.1                |...................=|
org.mavai.punit.examples  [owned by `org.mavai`; 1 other group(s) shade the name]
  ? * org.mavai                            2026-05..2026-09 0.8.0                |..................==|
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
  A * org.roaringbitmap                    2023-09..2026-12 1.6.31               |.............=======|
  R   org.apache.celeborn                  2024-06..2026-08 0.7.0                |..............=====.|
  ?   com.atomgraph.etl.csv                2026-06..2026-07 2.2.1                |..................=.|
  R   org.bitlap                           2023-10..2023-10 1.0.1.0              |.............=......|
koog.spring.boot.starter.jvm  [owned by `ai.koog` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * ai.koog                              2025-07..2026-11 1.4.0-beta           |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
koog.agents.jvm  [owned by `ai.koog` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * ai.koog                              2025-05..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
koog.ktor.jvm  [owned by `ai.koog` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * ai.koog                              2025-08..2026-11 1.4.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
koog.spring.ai.common.jvm  [owned by `ai.koog` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * ai.koog                              2026-04..2026-11 1.4.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
koog.spring.ai.starter.chat.memory.jvm  [owned by `ai.koog` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * ai.koog                              2026-04..2026-11 1.4.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
koog.spring.ai.starter.model.chat.jvm  [owned by `ai.koog` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * ai.koog                              2026-03..2026-11 1.4.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
koog.spring.ai.starter.model.embedding.jvm  [owned by `ai.koog` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * ai.koog                              2026-03..2026-11 1.4.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
koog.spring.ai.starter.vector.store.jvm  [owned by `ai.koog` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * ai.koog                              2026-04..2026-11 1.4.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
koog.spring.ai.v2.common.jvm  [owned by `ai.koog` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * ai.koog                              2026-07..2026-11 1.4.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
koog.spring.ai.v2.starter.chat.memory.jvm  [owned by `ai.koog` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * ai.koog                              2026-07..2026-11 1.4.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
koog.spring.ai.v2.starter.model.chat.jvm  [owned by `ai.koog` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * ai.koog                              2026-07..2026-11 1.4.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
koog.spring.ai.v2.starter.model.embedding.jvm  [owned by `ai.koog` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * ai.koog                              2026-07..2026-11 1.4.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
koog.spring.ai.v2.starter.vector.store.jvm  [owned by `ai.koog` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * ai.koog                              2026-07..2026-11 1.4.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
koog.agents.additions.jvm  [owned by `ai.koog` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * ai.koog                              2026-05..2026-11 1.4.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
r2dbc.postgresql  [owned by `io.r2dbc` (groupId minus TLD is the module prefix); 3 other group(s) shade the name]
  A * io.r2dbc                             2019-11..2022-09 0.8.13.RELEASE       |.....=======........|
  R   org.postgresql                       2021-02..2026-09 1.1.3.RELEASE        |........============|
  ?   com.aliyun                           2026-08..2026-08 1.2.1                |..................=.|
  R   com.yugabyte                         2023-12..2026-04 1.1.0-yb-2           |.............======.|
osgi.core  [owned by `org.osgi` (groupId minus TLD is the module prefix); 2 other group(s) shade the name]
  ? * org.osgi                             2020-12..2020-12 8.0.0                |.......=............|
  A   org.apache.karaf                     2022-04..2025-01 4.4.7                |..........======....|
  A   org.apache.felix.atomos              2021-02..2021-02 8.0.0                |........=...........|
```

## two-segments (68)

The dominant owner's groupId with its first two segments dropped is the module-name prefix.

- The owner's groupId with its first two segments removed is a prefix of the module name.
- Allow that owner; reject the rest.

| count | current owner | new owner(s) |
|---:|---|---|
| 1 | `com.ibm.zertjsse` | `com.ibm.zertjsse, com.ibm.semeru-zjavasecurity` |
| 1 | `com.telenav.cactus` | `com.telenav.cactus, com.telenav.lexakai` |

```
dagger  [owned by `com.google.dagger` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * com.google.dagger                    2021-06..2026-12 2.61                 |........============|
  ?   io.github.licy5352.dagger            2022-02..2026-03 2.55-kim-rc1         |..........=========.|
  ?   me.gulya.dagger                      2025-08..2025-08 2.56.2-workaround10  |.................=..|
  ?   io.github.jbock-java                 2021-10..2022-03 2.41.2               |.........==.........|
jackson.datatype.pcollections  [owned by `com.fasterxml.jackson.datatype` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * com.fasterxml.jackson.datatype       2019-07..2026-11 2.21.9               |.....===============|
  ?   tools.jackson.datatype               2025-03..2026-11 3.1.9                |................====|
zertjsse  [owned by `com.ibm.zertjsse` (groupId minus two segments is the module prefix); 0 other group(s) shade the name]
  ? * com.ibm.zertjsse                     2026-05..2026-09 11.0.32.0            |..................==|
  ?   com.ibm.semeru-zjavasecurity         2026-05..2026-09 11.0.32.0            |..................==|
tuweni.bytes  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.consensys.tuweni                  2025-02..2026-08 2.8.0                |................===.|
  ?   io.consensys.protocols               2025-02..2025-02 2.6.0                |................=...|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.concurrent  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.consensys.tuweni                  2025-02..2026-08 2.8.0                |................===.|
  ?   io.consensys.protocols               2025-02..2025-02 2.6.0                |................=...|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.concurrent_coroutines  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.consensys.tuweni                  2025-02..2026-08 2.8.0                |................===.|
  ?   io.consensys.protocols               2025-02..2025-02 2.6.0                |................=...|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.config  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.consensys.tuweni                  2025-02..2026-08 2.8.0                |................===.|
  ?   io.consensys.protocols               2025-02..2025-02 2.6.0                |................=...|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.crypto  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.consensys.tuweni                  2025-02..2026-08 2.8.0                |................===.|
  ?   io.consensys.protocols               2025-02..2025-02 2.6.0                |................=...|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.devp2p  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.consensys.tuweni                  2025-02..2026-08 2.8.0                |................===.|
  ?   io.consensys.protocols               2025-02..2025-02 2.6.0                |................=...|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.io  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.consensys.tuweni                  2025-02..2026-08 2.8.0                |................===.|
  ?   io.consensys.protocols               2025-02..2025-02 2.6.0                |................=...|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.junit  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.consensys.tuweni                  2025-02..2026-08 2.8.0                |................===.|
  ?   io.consensys.protocols               2025-02..2025-02 2.6.0                |................=...|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.kademlia  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.consensys.tuweni                  2025-02..2026-08 2.8.0                |................===.|
  ?   io.consensys.protocols               2025-02..2025-02 2.6.0                |................=...|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.net  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.consensys.tuweni                  2025-02..2026-08 2.8.0                |................===.|
  ?   io.consensys.protocols               2025-02..2025-02 2.6.0                |................=...|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.rlp  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.consensys.tuweni                  2025-02..2026-08 2.8.0                |................===.|
  ?   io.consensys.protocols               2025-02..2025-02 2.6.0                |................=...|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.ssz  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.consensys.tuweni                  2025-02..2026-08 2.8.0                |................===.|
  ?   io.consensys.protocols               2025-02..2025-02 2.6.0                |................=...|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.toml  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.consensys.tuweni                  2025-02..2026-08 2.8.0                |................===.|
  ?   io.consensys.protocols               2025-02..2025-02 2.6.0                |................=...|
  ?   io.tmio                              2023-05..2023-07 2.4.2                |............=.......|
tuweni.units  [owned by `org.apache.tuweni` (groupId minus two segments is the module prefix); 3 other group(s) shade the name]
  ? * org.apache.tuweni                    2022-03..2022-11 2.3.1                |..........==........|
  ?   io.consensys.tuweni                  2025-02..2026-08 2.8.0                |................===.|
  ?   io.consensys.protocols               2025-02..2025-02 2.6.0                |................=...|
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
  ? * co.tunan.tucache                     2024-02..2024-02 1.0.4.RELEASE        |..............=.....|
  ?   io.github.tri5m                      2024-12..2026-04 1.0.6                |...............====.|
tucache.spring.boot.autoconfigure  [owned by `co.tunan.tucache` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * co.tunan.tucache                     2024-02..2024-02 1.0.4.RELEASE        |..............=.....|
  ?   io.github.tri5m                      2024-12..2026-04 1.0.6                |...............====.|
tucache.spring.boot.starter  [owned by `co.tunan.tucache` (groupId minus two segments is the module prefix); 1 other group(s) shade the name]
  ? * co.tunan.tucache                     2024-02..2024-02 1.0.4.RELEASE        |..............=.....|
  ?   io.github.tri5m                      2024-12..2026-04 1.0.6                |...............====.|
glide.api  [owned by `software.amazon.glide` (groupId minus two segments is the module prefix); 2 other group(s) shade the name]
  ? * software.amazon.glide                2024-06..2024-06 0.4.3                |..............=.....|
  ?   io.valkey                            2024-07..2025-10 2.1.1                |..............====..|
  ?   io.github.gumpacg                    2024-08..2024-08 0.1.0                |...............=....|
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

## unclassified (358)

Multiple publishers with no natural-namespace owner present: a genuine collision the heuristic cannot settle.

- More than one publisher, and none is a credible owner: no natural-namespace owner is present and the earliest is not the closest groupId.
- Left unresolved - no owners.tsv is written - for a later hand decision.

_Showing the 200 most recently active of 358. For the full list, emit the SetOwners file: `-Djenesis.crawler.drift.emit=unclassified`._

```
jcef  [no clear owner; `me.friwi` is earliest and most recent]
  ? * me.friwi                             2021-12..2026-09 jcef-17e805a+cef-152.0.6+g708dc14+chromium-152.0.7977.83 |.........===========|
  ?   org.daviante.kromium                 2026-12..2026-12 1.0.1.150-b21        |...................=|
  ?   dev.daviante                         2026-09..2026-09 3.0.150-b11          |...................=|
  ?   io.github.trethore                   2026-02..2026-08 jcef-3d0026d+cef-146.0.10+g8219561+chromium-146.0.7680.179 |.................==.|
org.apache.commons.io  [no clear owner; `commons-io` is earliest and most recent]
  ? * commons-io                           2017-10..2026-04 2.22.0               |.==================.|
  ?   io.youtrackdb                        2026-10..2026-12 0.5.0-beta-2026-12-05 |...................=|
  ?   io.boxlang                           2024-09..2026-12 1.20.0               |...............=====|
  ?   com.mifiel                           2026-08..2026-12 2.1.1                |..................==|
  ?   org.jboss.pnc.ant-manipulator        2026-12..2026-12 0.6                  |...................=|
  ?   no.entur                             2024-03..2026-12 1.153.0              |..............======|
    + 104 more: org.apache.flink, io.swagger.codegen.v3, com.enioka.jqm, org.apache.tika, com.jfrog, org.datakurator, org.apache.seatunnel, io.openliberty.tools, org.ysb33r.gradle, com.networknt, io.github.dawnuu, com.github.cafdataprocessing.workers.languagedetection, (+92 more)
bus.spring  [no clear owner; `io.github.rassafel` is earliest and most recent]
  ? * io.github.rassafel                   2026-04..2026-04 0.0.4                |..................=.|
  ?   org.miaixz                           2026-08..2026-12 8.8.51               |..................==|
bus.starter  [no clear owner; `org.miaixz` is earliest and most recent]
  ? * org.miaixz                           2025-05..2026-12 8.8.51               |................====|
  ?   io.github.rassafel                   2025-07..2025-07 0.0.1                |................=...|
org.apache.commons.codec  [no clear owner; `commons-codec` is earliest and most recent]
  ? * commons-codec                        2017-10..2026-10 1.23.0               |.===================|
  ?   software.amazon.awssdk               2024-07..2026-12 2.60.0               |..............======|
  ?   com.solacecoe.connectors             2026-12..2026-12 4.0.1                |...................=|
  ?   io.prophecy                          2026-10..2026-12 4.1.0-onprem-9.9.0   |...................=|
  ?   cn.ctyun                             2025-10..2026-12 2.0.2                |.................===|
  ?   com.liquibase.ext.vaults             2026-06..2026-11 6.0.3                |..................==|
    + 82 more: software.amazon.glue, org.apache.tika, org.wso2.orbit.org.opensaml, com.mirakl, com.clickhouse.spark, org.operaton.bpm.extension, org.apache.pinot, de.knightsoft-net, io.gitlab.cupofcode, org.apache.jackrabbit, com.alibaba.ververica, edu.stanford.protege, (+70 more)
VirtualizedFX  [no clear owner; `io.github.palexdev` is earliest and most recent]
  ? * io.github.palexdev                   2022-03..2026-12 25.5.2               |..........==========|
  ?   org.glavo.materialfx                 2022-04..2022-04 11.2.6               |..........=.........|
jdplus.sdmx.base.api  [no clear owner; `com.github.nbbrd.jdplus-sdmx` is earliest and most recent]
  ? * com.github.nbbrd.jdplus-sdmx         2023-06..2026-09 3.5.0                |............=======.|
  ?   eu.europa.ec.joinup.sat              2026-12..2026-12 3.10.0               |...................=|
java.ws.rs  [no clear owner; `javax.ws.rs` is earliest and most recent]
  ? * javax.ws.rs                          2017-06..2018-08 2.1.1                |.===................|
  ?   org.opennms.alec                     2026-09..2026-12 3.0.5                |..................==|
  ?   org.jboss.pnc.build-agent            2021-07..2026-10 4.0.0                |.........===========|
  ?   org.apache.opennlp                   2020-07..2026-06 1.9.5                |.......============.|
  ?   org.apache.hadoop                    2026-03..2026-03 3.5.0                |..................=.|
  ?   net.oneandone.ioc-unit               2021-09..2025-11 2.0.51               |.........=========..|
    + 55 more: com.scylladb, org.opencb.opencga, io.streamnative, io.github.willena, com.liferay, com.inteligr8.activiti, cn.langpy, io.github.fernandolopes, com.epam.reportportal, com.github.openstack4j.core, org.moskito, com.mailintegrate, (+43 more)
com.ctc.wstx  [no clear owner; `com.fasterxml.woodstox` is earliest and most recent]
  ? * com.fasterxml.woodstox               2018-03..2026-09 7.3.0                |..==================|
  ?   com.twilio.sdk                       2026-08..2026-12 13.3.0               |..................==|
  ?   org.uma.jmetal                       2025-12..2026-12 8.0.1                |.................===|
  ?   gov.nih.ncats                        2022-01..2026-11 1.0.28               |..........==========|
  ?   org.bidib.jbidib                     2021-12..2026-09 2.0.45               |.........===========|
  ?   org.apache.bigtop.itest              2026-07..2026-07 3.6.0                |..................=.|
    + 19 more: org.hpccsystems, com.backpackcloud, com.liferay.portal, de.fraunhofer.iosb.ilt.FROST-Server, com.ibm.jsonata4java, se.signatureservice.support, com.liferay, net.pincette, org.opengis.cite, org.immregistries, com.testdroid, org.sonarsource.slang, (+7 more)
jcifs  [no clear owner; `org.codelibs` is earliest and most recent]
  ? * org.codelibs                         2022-04..2026-12 3.0.5                |..........==========|
  ?   io.gitee.pickled_vegetables          2023-05..2023-05 2.2.0                |............=.......|
org.dnsjava  [no clear owner; `dnsjava` is earliest and most recent]
  ? * dnsjava                              2019-05..2026-11 3.7.1                |....================|
  ?   com.alibaba.polardbx                 2025-05..2026-12 2.2.17               |................====|
  ?   io.github.littleproxy                2024-09..2026-11 2.11.0               |...............=====|
  ?   io.simpleishard                      2026-07..2026-11 0.131.1              |..................==|
  ?   org.apache.kudu                      2025-06..2026-11 1.18.3               |................====|
  ?   org.apache.paimon                    2026-04..2026-11 2.1.1                |..................==|
    + 22 more: org.apache.beam, com.testingbot, org.apache.pinot, ai.askamerica, com.helger.peppol.mcp, org.apache.fluss, org.apache.knox, org.apache.hbase, org.apache.avro, io.jikkou, ai.platon.gora, org.apache.phoenix, (+10 more)
org.apache.commons.beanutils  [no clear owner; `com.guicedee.services` is earliest and most recent]
  ? * com.guicedee.services                2020-06..2022-02 1.2.2.1-jre17        |......=====.........|
  ?   org.wildfly                          2025-06..2026-12 42.0.1.Final         |................====|
  ?   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   io.github.stoyank7                   2026-06..2026-06 1.0.2                |..................=.|
  ?   org.jvnet.jaxb                       2025-09..2026-06 2.0.16               |.................==.|
  ?   com.github.bld-commons               2026-01..2026-05 3.0.19               |.................==.|
    + 4 more: kg.apc, com.github.bordertech.wcomponents, commons-beanutils, org.onebusaway
com.jcraft.jsch  [no clear owner; `com.github.mwiede` is earliest and most recent]
  ? * com.github.mwiede                    2021-08..2026-12 2.28.9               |.........===========|
  ?   com.pesitwizard.connector            2026-02..2026-02 1.2.1                |.................=..|
  ?   io.github.luigidemasi                2026-01..2026-01 2.27.7               |.................=..|
  ?   com.opendatadsl                      2025-08..2026-01 1.1.29               |................==..|
  ?   com.testingbot                       2025-08..2025-08 4.3                  |................=...|
  ?   io.kestra.plugin                     2024-04..2025-03 0.20.1               |..............===...|
    + 1 more: com.jcabi
net.sf.jsqlparser  [no clear owner; `com.github.jsqlparser` is earliest and most recent]
  ? * com.github.jsqlparser                2024-03..2026-09 5.4                  |..............======|
  ?   com.manticore-projects.jsqlformatter 2025-12..2026-12 5.4.312              |.................===|
  ?   ca.denisab85                         2026-11..2026-11 5.4.166              |...................=|
  ?   se.alipsa                            2025-12..2025-12 1.2.0                |.................=..|
  ?   ai.starlake                          2024-09..2024-10 1.3.0                |...............=....|
jbase  [no clear owner; `net.sf.xtext-jbase` is earliest and most recent]
  ? * net.sf.xtext-jbase                   2018-09..2021-10 0.12.2               |...=======..........|
  ?   io.github.lorenzobettini.jbase       2021-12..2026-12 1.2.0                |.........===========|
jbase.mwe2  [no clear owner; `net.sf.xtext-jbase` is earliest and most recent]
  ? * net.sf.xtext-jbase                   2018-09..2021-10 0.12.2               |...=======..........|
  ?   io.github.lorenzobettini.jbase       2021-12..2026-12 1.2.0                |.........===========|
jbase.lib  [no clear owner; `net.sf.xtext-jbase` is earliest and most recent]
  ? * net.sf.xtext-jbase                   2018-09..2021-10 0.12.2               |...=======..........|
  ?   io.github.lorenzobettini.jbase       2021-12..2026-12 1.2.0                |.........===========|
lombok  [no clear owner; `org.projectlombok` is earliest and most recent]
  ? * org.projectlombok                    2018-05..2026-09 1.18.48              |...================.|
  ?   net.polyv                            2020-09..2026-12 2.2.11               |.......=============|
  ?   io.inji.certify.sunbirdrc            2026-03..2026-11 1.0.0-rc.1           |..................==|
  ?   io.github.devlibx.easy               2022-12..2026-10 0.0.162              |...........=========|
  ?   io.github.valuya                     2026-07..2026-10 1.18.48.1            |..................==|
  ?   dev.alllexey                         2025-10..2026-10 1.8.2                |.................===|
    + 98 more: net.dryuf, com.scanoss, io.mosip.esignet.plugin.sunbirdrc, org.eclipse.hawkbit, com.huaweicloud.dws, net.wirelabs, cn.fyupeng, io.github.alllexey123, io.mosip.esignet.sunbirdrc, io.mosip.certify.sunbirdrc, io.github.opentelekomcloud, io.github.version-pulse, (+86 more)
org.apache.commons.logging  [no clear owner; `org.slf4j` is earliest and most recent]
  ? * org.slf4j                            2017-04..2026-09 2.0.20               |====================|
  ?   com.helger.scuba                     2026-11..2026-11 1.2.0                |...................=|
  ?   org.open-metadata                    2025-11..2026-11 1.12.15              |.................===|
  ?   org.apache.tika                      2022-09..2026-11 3.4.0                |...........=========|
  ?   com.helger.kaltblut                  2026-08..2026-11 1.0.0                |..................==|
  ?   org.kendar.llm                       2026-11..2026-11 1.1.0-jllm           |...................=|
    + 46 more: org.apache.openjpa, de.redsix, com.helger.zugferd2peppol, com.helger.phlox, com.ibm.cos, org.operaton.bpm.extension, io.github.mini-software, org.beangle.bas, org.beangle.sas, org.cibseven.community.keycloak, org.jolokia, io.github.peterdowdy, (+34 more)
org.bukkit  [no clear owner; `com.uroria.curepur` is earliest and most recent]
  ? * com.uroria.curepur                   2024-07..2024-07 1.21-R0.1            |..............=.....|
  ?   io.github.xucy10                     2026-08..2026-11 26.2-R0.2            |..................==|
  ?   com.620cloud.server                  2026-06..2026-10 26.3.build.374-stable |..................==|
  ?   com.mineplex.studio.server           2024-10..2026-04 26.1.2-357           |...............====.|
  ?   com.uroria.latest                    2024-07..2024-07 1.21-R0.1-2d776710d6 |..............=.....|
  ?   com.uroria                           2024-07..2024-07 1.21-R0.1            |..............=.....|
serialization.jackson.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-03..2026-11 1.4.0                |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
skills.jvm  [no clear owner; `com.kreoh.kroog` is earliest and most recent]
  ? * com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   ai.koog                              2026-08..2026-11 1.4.0-beta           |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
utils.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-09..2026-11 1.4.0                |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.xml.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
rag.base.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-07..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
rag.vector.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-04..2026-11 1.4.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
serialization.core.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-03..2026-11 1.4.0                |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.structure.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.tokenizer.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-06..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.processor.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-12..2026-11 1.4.0                |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.llm.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.markdown.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.model.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.executor.openai.client.base.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-09..2026-11 1.4.0                |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.executor.openai.client.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.executor.openrouter.client.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.executor.llms.all.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-11 1.4.0-beta           |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
prompt.executor.mistralai.client.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-10..2026-11 1.4.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
prompt.executor.model.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.executor.ollama.client.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.executor.dashscope.client.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-10..2026-11 1.4.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
prompt.executor.deepseek.client.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-08..2026-11 1.4.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
prompt.executor.google.client.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-11 1.4.0-beta           |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
prompt.executor.litert.client.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-05..2026-11 1.4.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
prompt.executor.anthropic.client.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.executor.bedrock.client.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-07..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.executor.cached.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.executor.clients.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.cache.files.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.cache.model.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
prompt.cache.redis.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-11 1.4.0-beta           |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
koog.bedrock.agentcore.runtime.jvm  [no clear owner; `com.kreoh.kroog` is earliest and most recent]
  ? * com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   ai.koog                              2026-08..2026-11 1.4.0-beta           |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
embeddings.llm.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
http.client.core.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-10..2026-11 1.4.0                |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
http.client.java.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-03..2026-11 1.4.0                |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
http.client.ktor.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-10..2026-11 1.4.0                |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
http.client.okhttp.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-03..2026-11 1.4.0                |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
http.client.spring.webclient.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-07..2026-11 1.4.0                |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.test.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.tools.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.utils.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
embeddings.base.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.features.trace.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.mcp.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-11 1.4.0-beta           |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
agents.mcp.metadata.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-03..2026-11 1.4.0                |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.mcp.server.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-09..2026-11 1.4.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
agents.planner.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-12..2026-11 1.4.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
agents.features.opentelemetry.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-07..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.features.persistence.jdbc.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-03..2026-11 1.4.0                |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.features.snapshot.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-07..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.features.sql.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-09..2026-11 1.4.0                |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.features.tokenizer.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-06..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.features.event.handler.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.features.longterm.memory.aws.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-05..2026-11 1.4.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
agents.features.longterm.memory.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-03..2026-11 1.4.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
agents.features.memory.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.features.acp.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-12..2026-11 1.4.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
agents.features.chat.history.aws.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-04..2026-11 1.4.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
agents.features.chat.history.jdbc.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-03..2026-11 1.4.0                |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.features.chat.memory.sql.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-03..2026-11 1.4.0                |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.core.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-11 1.4.0                |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-kroog.10       |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0                |...................=|
agents.ext.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-05..2026-11 1.4.0-beta           |................====|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
agents.features.a2a.client.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-10..2026-11 1.4.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
agents.features.a2a.core.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-10..2026-11 1.4.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
agents.features.a2a.server.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-10..2026-11 1.4.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
a2a.transport.core.jsonrpc.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-10..2026-11 1.4.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
a2a.transport.server.jsonrpc.http.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-10..2026-11 1.4.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
agents.cli.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2026-07..2026-11 1.4.0-beta           |..................==|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
a2a.client.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-10..2026-11 1.4.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
a2a.core.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-10..2026-11 1.4.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
a2a.server.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-10..2026-11 1.4.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
a2a.transport.client.jsonrpc.http.jvm  [no clear owner; `ai.koog` is earliest and most recent]
  ? * ai.koog                              2025-10..2026-11 1.4.0-beta           |.................===|
  ?   com.kreoh.kroog                      2026-08..2026-11 1.3.0-beta-kroog.10  |..................==|
  ?   moe.tlaster.koog                     2026-11..2026-11 1.3.0-beta           |...................=|
com.querydsl.sql.json  [no clear owner; `io.github.openfeign.querydsl` is earliest and most recent]
  ? * io.github.openfeign.querydsl         2024-08..2026-11 7.8                  |..............======|
  ?   io.github.weir2010                   2026-10..2026-10 8.0                  |...................=|
org.scala.lang.scala3.presentation.compiler  [no clear owner; `org.scala-lang` is earliest and most recent]
  ? * org.scala-lang                       2023-07..2026-11 3.10.2-RC2           |............========|
  ?   dev.propensive                       2026-08..2026-10 3.9.1-dev-p20        |..................==|
org.scala.lang.scala3.interfaces  [no clear owner; `org.scala-lang` is earliest and most recent]
  ? * org.scala-lang                       2021-06..2026-11 3.10.2-RC2           |........============|
  ?   dev.propensive                       2026-08..2026-10 3.9.1-dev-p20        |..................==|
org.scala.lang.scala3.library  [no clear owner; `org.scala-lang` is earliest and most recent]
  ? * org.scala-lang                       2021-06..2026-11 3.10.2-RC2           |........============|
  ?   dev.propensive                       2026-08..2026-10 3.9.1-dev-p20        |..................==|
java.xml.bind  [no clear owner; `javax.xml.bind` is earliest and most recent]
  ? * javax.xml.bind                       2017-07..2018-09 2.3.1                |.===................|
  ?   org.apache.flink                     2020-02..2026-11 2.3.1                |......==============|
  ?   int.esa.ccsds.mo                     2021-12..2026-11 15.1                 |.........===========|
  ?   org.apache.tika                      2018-09..2026-11 3.4.0                |...=================|
  ?   io.inji.certify                      2026-03..2026-11 1.0.0-rc.1           |..................==|
  ?   org.apache.paimon                    2023-05..2026-11 2.1.1                |............========|
    + 187 more: org.icij.extract, org.verapdf.apps, com.alibaba.dts.client, edu.stanford.swrl, org.apache.pinot, com.github.thinker0, io.github.cobble-project, org.wso2.msf4j.perftest.echo, org.wso2.msf4j, org.wso2.msf4j.samples, org.wso2.msf4j.sample, eu.rssw.pct, (+175 more)
JUring  [no clear owner; `com.manticore-projects.tools` is earliest and most recent]
  ? * com.manticore-projects.tools         2026-03..2026-03 0.5                  |..................=.|
  ?   io.github.davidtos                   2026-11..2026-11 0.1.0                |...................=|
com.oracle.truffle.truffle_nfi_panama  [no clear owner; `org.graalvm.truffle` is earliest and most recent]
  ? * org.graalvm.truffle                  2023-09..2026-11 25.6.5.1             |.............=======|
  ?   com.liquibase.ext                    2026-09..2026-11 6.0.3                |...................=|
com.oracle.truffle.regex  [no clear owner; `org.graalvm.regex` is earliest and most recent]
  ? * org.graalvm.regex                    2018-10..2026-11 25.6.5.1             |...=================|
  ?   org.noear                            2024-09..2025-07 1.9.6                |...............==...|
  ?   com.syncloop.middleware              2025-01..2025-01 1.7.1                |...............=....|
com.oracle.truffle.tools.profiler  [no clear owner; `org.graalvm.tools` is earliest and most recent]
  ? * org.graalvm.tools                    2018-10..2026-11 25.6.5.1             |...=================|
  ?   com.orientechnologies                2025-12..2026-11 3.2.58               |.................===|
io.github.bucket4j.mysql  [no clear owner; `com.github.vladimir-bukhtoyarov` is earliest and most recent]
  ? * com.github.vladimir-bukhtoyarov      2022-03..2024-04 8.0.1                |..........=====.....|
  ?   com.bucket4j                         2022-07..2026-11 8.23.0               |...........=========|
io.github.bucket4j.postgresql  [no clear owner; `com.github.vladimir-bukhtoyarov` is earliest and most recent]
  ? * com.github.vladimir-bukhtoyarov      2022-03..2024-04 8.0.1                |..........=====.....|
  ?   com.bucket4j                         2022-07..2026-11 8.23.0               |...........=========|
io.github.bucket4j.caffeine  [no clear owner; `com.github.vladimir-bukhtoyarov` is earliest and most recent]
  ? * com.github.vladimir-bukhtoyarov      2022-03..2024-04 8.0.1                |..........=====.....|
  ?   com.bucket4j                         2022-07..2026-11 8.23.0               |...........=========|
io.github.bucket4j.coherence  [no clear owner; `com.github.vladimir-bukhtoyarov` is earliest and most recent]
  ? * com.github.vladimir-bukhtoyarov      2019-11..2024-04 8.0.1                |.....==========.....|
  ?   com.bucket4j                         2022-07..2026-11 8.23.0               |...........=========|
io.github.bucket4j.core  [no clear owner; `com.github.vladimir-bukhtoyarov` is earliest and most recent]
  ? * com.github.vladimir-bukhtoyarov      2019-11..2024-04 8.0.1                |.....==========.....|
  ?   com.bucket4j                         2022-07..2026-11 8.23.0               |...........=========|
io.github.bucket4j.hazelcast  [no clear owner; `com.github.vladimir-bukhtoyarov` is earliest and most recent]
  ? * com.github.vladimir-bukhtoyarov      2019-11..2024-04 8.0.1                |.....==========.....|
  ?   com.bucket4j                         2022-07..2026-11 8.23.0               |...........=========|
io.github.bucket4j.ignite  [no clear owner; `com.github.vladimir-bukhtoyarov` is earliest and most recent]
  ? * com.github.vladimir-bukhtoyarov      2019-11..2024-04 8.0.1                |.....==========.....|
  ?   com.bucket4j                         2022-07..2026-11 8.23.0               |...........=========|
io.github.bucket4j.jcache  [no clear owner; `com.github.vladimir-bukhtoyarov` is earliest and most recent]
  ? * com.github.vladimir-bukhtoyarov      2019-11..2024-04 8.0.1                |.....==========.....|
  ?   com.bucket4j                         2022-07..2026-11 8.23.0               |...........=========|
flying.saucer.pdf  [no clear owner; `org.xhtmlrenderer` is earliest and most recent]
  ? * org.xhtmlrenderer                    2024-09..2026-11 10.8.0               |...............=====|
  ?   io.github.openpdfsaucer              2025-03..2025-05 2.0.9                |................=...|
org.apache.commons.net  [no clear owner; `commons-net` is earliest and most recent]
  ? * commons-net                          2020-08..2026-03 3.13.0               |.......============.|
  ?   int.esa.ccsds.mo                     2025-05..2026-11 15.1                 |................====|
  ?   com.nordstrom.ui-tools               2024-08..2024-08 4.23.0               |...............=....|
  ?   io.kestra.plugin                     2024-02..2024-03 0.15.1               |..............=.....|
  ?   org.apache.pinot                     2024-03..2024-03 1.1.0                |..............=.....|
  ?   com.jkoolcloud.tnt4j.streams         2023-11..2023-11 2.0.0                |.............=......|
org.girod.javafx.svgimage  [no clear owner; `se.alipsa` is earliest and most recent]
  ? * se.alipsa                            2026-01..2026-02 1.5.1                |.................=..|
  ?   com.sparrowwallet                    2026-11..2026-11 1.1                  |...................=|
org.newsclub.net.unix  [no clear owner; `com.kohlschutter.junixsocket` is earliest and most recent]
  ? * com.kohlschutter.junixsocket         2018-12..2026-08 2.11.1               |....===============.|
  ?   net.corda                            2025-09..2026-11 4.14.4               |.................===|
  ?   com.sbbsystems.flink                 2026-01..2026-08 3.5.0                |.................==.|
  ?   net.blahajcloud                      2026-06..2026-06 1.0                  |..................=.|
  ?   org.jam4s                            2025-10..2026-06 0.7.2-M1             |.................==.|
  ?   io.nosqlbench                        2020-02..2020-03 3.12.47              |......=.............|
    + 1 more: io.engineblock
org.fife.RSyntaxTextArea  [no clear owner; `com.fifesoft` is earliest and most recent]
  ? * com.fifesoft                         2022-03..2026-11 4.0.2                |..........==========|
  ?   io.github.d3af90d                    2026-06..2026-06 3.6.3-burp1          |..................=.|
org.quartz  [no clear owner; `org.quartz-scheduler` is earliest and most recent]
  ? * org.quartz-scheduler                 2024-11..2025-12 2.5.2                |...............===..|
  ?   com.neolama                          2026-09..2026-11 1.0.0-rc7            |...................=|
jdk.internal.vm.compiler  [no clear owner; `org.graalvm.compiler` is earliest and most recent]
  ? * org.graalvm.compiler                 2018-10..2026-11 21.3.20.1            |...=================|
  ?   io.vertx                             2022-11..2026-11 4.5.36               |...........=========|
  ?   org.linuxforhealth.fhir              2022-08..2022-12 5.1.1                |...........=........|
atlantafx.base  [no clear owner; `io.github.mkpaz` is earliest and most recent]
  ? * io.github.mkpaz                      2022-09..2026-09 3.0.0                |...........=========|
  ?   io.xpipe                             2026-07..2026-11 2.1.5                |..................==|
java.xml.soap  [no clear owner; `javax.xml.soap` is earliest and most recent]
  ? * javax.xml.soap                       2017-06..2017-06 1.4.0                |.=..................|
  ?   mx.com.sw                            2026-01..2026-11 0.1.0.1              |.................===|
  ?   org.hpccsystems                      2022-02..2025-10 9.8.126-1            |..........========..|
  ?   org.apache.servicemix.specs          2019-12..2020-03 1.4_2                |......=.............|
  ?   jakarta.xml.soap                     2018-12..2020-01 1.4.2                |....===.............|
  ?   org.jboss.spec.javax.xml.soap        2019-09..2020-01 1.0.2.Final          |.....==.............|
javaobjectivecbridge  [no clear owner; `ca.weblite` is earliest and most recent]
  ? * ca.weblite                           2022-01..2026-11 1.3.0                |..........==========|
  ?   org.glavo.hmcl.mmachina              2022-09..2022-09 1.1.0-mmachina.1     |...........=........|
org.apache.commons.cli  [no clear owner; `commons-cli` is earliest and most recent]
  ? * commons-cli                          2023-10..2025-11 1.11.0               |.............=====..|
  ?   org.imixs.bpmn                       2025-05..2026-11 1.3.1                |................====|
  ?   com.nanolaba                         2025-07..2026-11 1.3                  |................====|
  ?   io.github.706412584                  2026-01..2026-10 1.5.3                |.................===|
  ?   org.apache.james                     2025-09..2026-09 3.9.1                |.................===|
  ?   com.legsem.legstar                   2025-12..2026-09 2.1.5                |.................===|
    + 25 more: org.apache.meecrowave, org.apktool, org.teavm, io.github.vdaburon, com.ericsson.bss.cassandra.ecaudit, io.github.gvergine, com.amazonaws, dev.walgo, org.apache.phoenix.thirdparty, net.thisptr, us.poliscore, com.github.oboehm, (+13 more)
com.manticore.jsqlformatter  [no clear owner; `com.manticore-projects.jsqlformatter` is earliest and most recent]
  ? * com.manticore-projects.jsqlformatter 2025-06..2026-10 5.4.3                |................====|
  ?   ca.denisab85                         2026-11..2026-11 5.4.3.1              |...................=|
org.eclipse.osgi  [no clear owner; `org.eclipse.tycho` is earliest and most recent]
  ? * org.eclipse.tycho                    2018-05..2018-05 3.13.0.v20180226-1711 |...=................|
  ?   org.bonitasoft.bpm                   2023-10..2026-11 10.0.5               |.............=======|
  ?   net.kieker-monitoring                2026-04..2026-11 2.0.4                |..................==|
  ?   io.joynr.tools.generator             2025-01..2026-09 1.26.7               |...............=====|
  ?   org.eclipse.platform                 2018-06..2026-09 3.24.300             |...=================|
  ?   org.alfasoftware                     2021-05..2026-04 2.7.0                |........===========.|
    + 22 more: de.funfried.libraries, io.github.alien-tools, org.tango-controls, org.tango-controls.pogo, ch.reportingsoft.birt, com.liferay, net.revelc.code.formatter, org.kie.j2cl.tools.external, io.github.dogla, com.vertispan.j2cl.external, fr.inria.gforge.spirals, org.geneweaver, (+10 more)
jakarta.security.auth.message  [no clear owner; `jakarta.authentication` is earliest and most recent]
  ? * jakarta.authentication               2020-11..2024-05 3.1.0                |.......========.....|
  ?   org.apache.tomcat                    2020-11..2026-11 10.1.62              |.......=============|
java.security.auth.message  [no clear owner; `jakarta.security.auth.message` is earliest and most recent]
  ? * jakarta.security.auth.message        2018-12..2020-02 2.0.0-RC1            |....===.............|
  ?   org.apache.tomcat                    2020-11..2026-11 9.0.124              |.......=============|
  ?   org.jboss.spec.javax.security.auth.message 2019-08..2019-09 2.0.1.Final          |.....=..............|
java.servlet  [no clear owner; `jakarta.servlet` is earliest and most recent]
  ? * jakarta.servlet                      2019-08..2020-07 5.0.0-M2             |.....===............|
  ?   org.apache.tomcat                    2020-11..2026-11 9.0.124              |.......=============|
  ?   com.heroku                           2026-08..2026-08 9.0.120.0            |..................=.|
  ?   org.apache.felix                     2022-02..2022-10 2.1.0                |..........==........|
  ?   com.guicedee.services                2020-05..2022-02 1.2.2.1-jre17        |......=====.........|
  ?   org.jboss.spec.javax.servlet         2019-08..2019-09 2.0.0.Final          |.....=..............|
java.servlet.jsp  [no clear owner; `org.apache.tomcat` is earliest and most recent]
  ? * org.apache.tomcat                    2020-11..2026-11 9.0.124              |.......=============|
  ?   com.heroku                           2024-05..2026-08 9.0.120.0            |..............=====.|
java.el  [no clear owner; `org.apache.tomcat` is earliest and most recent]
  ? * org.apache.tomcat                    2020-11..2026-11 9.0.124              |.......=============|
  ?   com.heroku                           2024-10..2026-09 9.0.121.0            |...............====.|
java.annotation  [no clear owner; `javax.annotation` is earliest and most recent]
  ? * javax.annotation                     2017-09..2018-02 1.3.2                |.==.................|
  ?   org.apache.tomcat                    2020-09..2026-11 9.0.124              |.......=============|
  ?   com.heroku                           2024-10..2026-04 9.0.117.0            |...............====.|
  ?   one.gfw                              2023-03..2023-03 1.3.5                |............=.......|
  ?   org.rationalityfrontline.workaround  2021-02..2021-02 1.3.2-3.0.2          |........=...........|
  ?   com.guicedee.services                2019-11..2020-11 1.1.0.1-jre15        |.....===............|
    + 3 more: no.ssb.jpms, org.jboss.spec.javax.annotation, jakarta.annotation
net.sf.uadetector.core  [no clear owner; `com.jwebmp.jre11` is earliest and most recent]
  ? * com.jwebmp.jre11                     2018-11..2018-12 0.63.0.19            |...==...............|
  ?   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   com.guicedee.services                2019-11..2022-02 1.2.2.1-jre17        |.....======.........|
  ?   com.jwebmp.thirdparty                2019-04..2019-08 0.68.0.1             |....==..............|
  ?   com.jwebmp                           2019-01..2019-04 0.66.0.1             |....=...............|
net.sf.uadetector.resources  [no clear owner; `com.jwebmp.jre11` is earliest and most recent]
  ? * com.jwebmp.jre11                     2018-11..2018-12 0.63.0.19            |...==...............|
  ?   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   com.guicedee.services                2019-11..2022-02 1.2.2.1-jre17        |.....======.........|
  ?   com.jwebmp.thirdparty                2019-04..2019-08 0.68.0.1             |....==..............|
  ?   com.jwebmp                           2019-01..2019-04 0.66.0.1             |....=...............|
aopalliance  [no clear owner; `com.jwebmp.jre11` is earliest and most recent]
  ? * com.jwebmp.jre11                     2018-12..2018-12 0.63.0.19            |....=...............|
  ?   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   com.guicedee.services                2019-11..2022-02 1.2.2.1-jre17        |.....======.........|
  ?   com.jwebmp.thirdparty                2019-04..2019-08 0.68.0.1             |....==..............|
  ?   com.jwebmp                           2019-01..2019-04 0.66.0.1             |....=...............|
cache.annotations.ri.common  [no clear owner; `com.jwebmp.thirdparty.jcache` is earliest and most recent]
  ? * com.jwebmp.thirdparty.jcache         2019-05..2019-08 0.68.0.1             |....==..............|
  ?   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   com.guicedee.services                2019-11..2022-02 1.2.2.1-jre17        |.....======.........|
cache.annotations.ri.guice  [no clear owner; `com.jwebmp.thirdparty.jcache` is earliest and most recent]
  ? * com.jwebmp.thirdparty.jcache         2019-05..2019-08 0.68.0.1             |....==..............|
  ?   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   com.guicedee.services                2019-11..2022-02 1.2.2.1-jre17        |.....======.........|
cache.api  [no clear owner; `com.jwebmp.thirdparty.jcache` is earliest and most recent]
  ? * com.jwebmp.thirdparty.jcache         2019-05..2019-08 0.68.0.1             |....==..............|
  ?   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   com.guicedee.services                2019-11..2022-02 1.2.2.1-jre17        |.....======.........|
org.apache.commons.fileupload  [no clear owner; `com.jwebmp.jre11` is earliest and most recent]
  ? * com.jwebmp.jre11                     2018-12..2018-12 0.63.0.19            |....=...............|
  ?   com.guicedee.modules.services        2026-04..2026-11 2.5.1                |..................==|
  ?   org.wiremock                         2025-06..2026-04 4.0.0-beta.32        |................===.|
  ?   org.openidentityplatform.openam.agents 2025-11..2026-03 5.0.3                |.................==.|
  ?   commons-fileupload                   2025-06..2025-06 1.6.0                |................=...|
  ?   com.guicedee.services                2019-11..2022-02 1.2.2.1-jre17        |.....======.........|
    + 2 more: com.jwebmp.jpms.commons, com.jwebmp
net.jbock.compiler  [no clear owner; `com.github.h908714124` is earliest and most recent]
  ? * com.github.h908714124                2018-11..2021-05 4.4.000              |...======...........|
  ?   io.github.jbock-java                 2021-06..2026-11 6.3.1                |........============|
net.jbock  [no clear owner; `com.github.h908714124` is earliest and most recent]
  ? * com.github.h908714124                2017-10..2021-05 4.4                  |.========...........|
  ?   io.github.jbock-java                 2021-06..2026-11 6.3                  |........============|
jakarta.messaging  [no clear owner; `jakarta.jms` is earliest and most recent]
  ? * jakarta.jms                          2022-03..2022-03 3.1.0                |..........=.........|
  ?   org.openldes.ldio                    2026-11..2026-11 3.2.2                |...................=|
  ?   org.apache.storm                     2025-05..2026-07 3.0.0                |................===.|
  ?   be.vlaanderen.informatievlaanderen.ldes.ldio 2024-12..2024-12 2.12.0               |...............=....|
vault.java.driver  [no clear owner; `com.bettercloud` is earliest and most recent]
  ? * com.bettercloud                      2019-06..2019-12 5.1.0                |.....==.............|
  ?   io.github.jopenlibs                  2022-10..2026-11 7.0.0                |...........=========|
  ?   io.axual.utilities.config.providers  2020-06..2026-10 1.1.2                |.......=============|
  ?   edu.utexas.tacc.tapis                2021-10..2021-10 5.1.2                |.........=..........|
graphql.java.tools  [no clear owner; `com.graphql-java-kickstart` is earliest and most recent]
  ? * com.graphql-java-kickstart           2023-08..2025-04 14.0.1               |.............====...|
  ?   io.github.graphql-java-kickstart     2026-03..2026-11 15.0.0               |..................==|
common.json  [no clear owner; `cn.brk2outside` is earliest and most recent]
  ? * cn.brk2outside                       2023-09..2024-11 1.0.3.5-jdk17-release |.............===....|
  ?   io.github.piotr-janczukowicz         2026-10..2026-10 8                    |...................=|
ij  [no clear owner; `net.imagej` is earliest and most recent]
  ? * net.imagej                           2019-03..2025-02 1.54p                |....=============...|
  ?   org.tango-controls                   2022-10..2026-10 8.1                  |...........=========|
  ?   org.tango-controls.atk               2022-06..2026-10 10.0.5               |..........==========|
io.swagger.petstore3  [no clear owner; `io.sdks` is earliest and most recent]
  ? * io.sdks                              2026-01..2026-02 1.0.2                |.................=..|
  ?   io.github.hassansattar-301           2026-10..2026-10 1.5.2                |...................=|
api  [no clear owner; `org.apereo.cas` is earliest and most recent]
  ? * org.apereo.cas                       2018-11..2026-03 7.2.7.1              |...================.|
  ?   de.fkkaiser                          2026-10..2026-10 0.11.3               |...................=|
library  [no clear owner; `build.buf.prototype` is earliest and most recent]
  ? * build.buf.prototype                  2023-01..2023-01 v0.0.0-test0120      |............=.......|
  ?   com.connectrpc                       2023-09..2026-10 0.10.0               |.............=======|
  ?   build.buf                            2023-01..2023-09 0.1.10               |............==......|
okhttp  [no clear owner; `build.buf` is earliest and most recent]
  ? * build.buf                            2023-02..2023-09 0.1.10               |............==......|
  ?   com.connectrpc                       2023-09..2026-10 0.10.0               |.............=======|
org.scala.lang.scala3.compiler  [no clear owner; `org.scala-lang` is earliest and most recent]
  ? * org.scala-lang                       2021-06..2026-10 3.3.9                |........============|
  ?   dev.propensive                       2026-08..2026-10 3.9.1-dev-p20        |..................==|
  ?   com.michaelpollmeier                 2022-10..2022-11 3.2.2-RC1-bin-20221101-d84007c-NIGHTLY+1-extensible-repl |...........=........|
org.scala.lang.scala3.sbt.bridge  [no clear owner; `org.scala-lang` is earliest and most recent]
  ? * org.scala-lang                       2021-06..2026-10 3.3.9                |........============|
  ?   dev.propensive                       2026-08..2026-10 3.9.1-dev-p20        |..................==|
org.scala.lang.scala3.staging  [no clear owner; `org.scala-lang` is earliest and most recent]
  ? * org.scala-lang                       2021-06..2026-10 3.3.9                |........============|
  ?   dev.propensive                       2026-08..2026-10 3.9.1-dev-p20        |..................==|
org.scala.lang.scala3.tasty.inspector  [no clear owner; `org.scala-lang` is earliest and most recent]
  ? * org.scala-lang                       2021-06..2026-10 3.3.9                |........============|
  ?   dev.propensive                       2026-08..2026-10 3.9.1-dev-p20        |..................==|
org.scala.lang.tasty.core  [no clear owner; `org.scala-lang` is earliest and most recent]
  ? * org.scala-lang                       2021-06..2026-10 3.3.9                |........============|
  ?   dev.propensive                       2026-08..2026-10 3.9.1-dev-p20        |..................==|
com.drew.metadata  [no clear owner; `com.github.dalet-oss` is earliest and most recent]
  ? * com.github.dalet-oss                 2024-03..2024-03 0.0.6                |..............=.....|
  ?   com.drewnoakes                       2026-04..2026-10 2.22.0               |..................==|
jpms_dss_specs_asic_manifest  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2021-10..2025-11 6.2.d4j.1            |.........=========..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_specs_jades  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2021-10..2025-11 6.2.d4j.1            |.........=========..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_specs_jws  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2021-10..2025-11 6.2.d4j.1            |.........=========..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_specs_saml_assertion  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2020-11..2025-11 6.2.d4j.1            |.......===========..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_specs_trusted_list  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_specs_validation_report  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_specs_xades  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_specs_xmldsig  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_specs_xmlers  [no clear owner; `eu.europa.ec.joinup.sd-dss` is earliest and most recent]
  ? * eu.europa.ec.joinup.sd-dss           2023-11..2026-10 6.5.1                |.............=======|
  ?   org.digidoc4j.dss                    2024-02..2025-11 6.2.d4j.1            |..............====..|
jpms_dss_validation  [no clear owner; `eu.europa.ec.joinup.sd-dss` is earliest and most recent]
  ? * eu.europa.ec.joinup.sd-dss           2024-07..2026-10 6.5.1                |..............======|
  ?   org.digidoc4j.dss                    2025-11..2025-11 6.2.d4j.1            |.................=..|
jpms_dss_xades  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_xml  [no clear owner; `eu.europa.ec.joinup.sd-dss` is earliest and most recent]
  ? * eu.europa.ec.joinup.sd-dss           2023-11..2026-10 6.5.1                |.............=======|
  ?   org.digidoc4j.dss                    2024-02..2025-11 6.2.d4j.1            |..............====..|
jpms_dss_xml_common  [no clear owner; `eu.europa.ec.joinup.sd-dss` is earliest and most recent]
  ? * eu.europa.ec.joinup.sd-dss           2023-11..2026-10 6.5.1                |.............=======|
  ?   org.digidoc4j.dss                    2024-02..2025-11 6.2.d4j.1            |..............====..|
dss_pki_factory_jaxb  [no clear owner; `eu.europa.ec.joinup.sd-dss` is earliest and most recent]
  ? * eu.europa.ec.joinup.sd-dss           2023-11..2026-10 6.5.1                |.............=======|
  ?   org.digidoc4j.dss                    2024-02..2025-11 6.2.d4j.1            |..............====..|
jpms_dss_model  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_pades  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_pades_pdfbox  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_pki_factory  [no clear owner; `eu.europa.ec.joinup.sd-dss` is earliest and most recent]
  ? * eu.europa.ec.joinup.sd-dss           2023-11..2026-10 6.5.1                |.............=======|
  ?   org.digidoc4j.dss                    2024-02..2025-11 6.2.d4j.1            |..............====..|
jpms_dss_policy  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_service  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_simple_certificate_report  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_simple_report  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_spi  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_test  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_token  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_tsl_validation  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_utils  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_utils_apache_commons  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_utils_google_guava  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_ws_server_signing_common  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_ws_server_signing_dto  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_ws_server_signing_rest  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_ws_server_signing_rest_client  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_ws_server_signing_soap  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_ws_server_signing_soap_client  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_ws_signature_dto  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_ws_signature_remote  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_ws_signature_rest  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_ws_signature_rest_client  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_ws_signature_soap  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_ws_signature_soap_client  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_ws_timestamp_dto  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2020-11..2025-11 6.2.d4j.1            |.......===========..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_ws_timestamp_remote  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2020-11..2025-11 6.2.d4j.1            |.......===========..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_ws_timestamp_remote_rest  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2020-11..2025-11 6.2.d4j.1            |.......===========..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_ws_timestamp_remote_rest_client  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2020-11..2025-11 6.2.d4j.1            |.......===========..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_ws_timestamp_remote_soap  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2020-11..2025-11 6.2.d4j.1            |.......===========..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_ws_timestamp_remote_soap_client  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2020-11..2025-11 6.2.d4j.1            |.......===========..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
jpms_dss_ws_validation_common  [no clear owner; `org.digidoc4j.dss` is earliest and most recent]
  ? * org.digidoc4j.dss                    2019-12..2025-11 6.2.d4j.1            |.....=============..|
  ?   eu.europa.ec.joinup.sd-dss           2022-10..2026-10 6.5.1                |...........=========|
```

## Reassigned and widened ownership

Modules whose resolved owner differs from the implicit first-publisher owner once `owners.tsv` is applied. 🔀 reassigned (237): the first publisher was replaced by a different owner. ➕ widened (193): extra legal owners were allowed alongside the first publisher (e.g. a groupId migration or a co-maintained project). Modules where `owners.tsv` only confirms the first publisher are not listed. Submodules that share the same transition are collapsed into a single `prefix.*` row; the count in braces after the name is how many modules that row covers. The Rejected owner(s) column names the publishers excluded for the name (empty for a pure widening).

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
| `org.commonmark.ext.*` (2) 🔀 | `com.atlassian.commonmark` | `org.commonmark` | `com.atlassian.commonmark, com.adobe.aem, io.github.dfengwei, org.aya-prover, +1 more` |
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

