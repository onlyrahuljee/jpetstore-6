# Upgrade record: Java 17 to Java 25

## Job
- Application: dontet
- Component: dontet
- Stack: Java
- Build tool: Maven (wrapper 3.9.12)
- Current version: Java 17
- Target version: Java 25

## Analysis summary
- totalIssues 0 (critical 0, high 0, medium 0, low 0)
- estimatedEffort: 0-1 hours
- upgradeComplexity: Simple
- deprecatedApisFound 0, breakingChanges 0, compatibilityScore 98
- Recommendations: the project already builds on Java 25 (Spring Framework 6.2.16, Mockito 5.21.0, Byte Buddy 1.18.4, Dockerfile on openjdk:25). Raising java.version and java.release.version from 17 to 25 is optional. Aligning spring-web with Spring 6 and the jakarta servlet move is optional.

## Analysis issues
None. The analysis report lists no issues.

## Dependencies
- Incompatible: none.
- Upgradeable (none names a CVE):
  - org.springframework:spring-web 5.3.39, recommended 6.2.16. It is pinned on purpose for the javax servlet namespace. Not needed for Java 25.
  - jakarta.servlet:jakarta.servlet-api 4.0.4, recommended 6.0.0. It is still the javax.servlet namespace. Not needed for Java 25.
  - net.sourceforge.stripes:stripes 1.6.0. It is old but works, and the recommended version is the same.
- Build tool analysis: Maven 3.9.12 wrapper, no compatibility issues. Build with JDK 25 using ./mvnw.

## Transformation summary
- updatesCompleted: 2
- updatesFailed: 2
- filesModified: 6 (pom.xml, .github/workflows/support.yaml, M-UPGRADE.md, and three files the build itself rewrote: see Files changed)
- successRate: 50
- Description: raised the compiler level (main and test) from 17 to 25 in pom.xml, and the container-support CI job's JDK from 17 to 25. Nothing else needed to change.

## Changes made
1. Compiler level raised to Java 25 (pom.xml, Line 52-55). High, Build configuration. The main and test code now compile with release 25, because the mybatis-parent compiles tests with `java.test.release.version`, which was still 17. Original: `java.version` 17, `java.release.version` 17. Fixed: `java.version` 25, `java.release.version` 25, `java.test.version` 25, `java.test.release.version` 25. No issue ids.
2. Container Support CI job on JDK 25 (.github/workflows/support.yaml, Line 36). Medium, CI configuration. The job builds the project with `./mvnw package`, which now needs JDK 25 because of release 25. Original: `java: [17]`. Fixed: `java: [25]`. No issue ids.

## Changes not made
1. Not needed: spring-web 5.3.39 and jakarta.servlet-api 4.0.4 stay (pom.xml). Low, Dependencies. Failure reason: Not needed: the code builds and all 84 tests pass on Java 25 with them. They hold the javax.servlet namespace that Stripes and the action beans use. Suggested approach: move to jakarta.servlet 6 and spring-web 6.2.x together with a Stripes replacement, when the project moves to Jakarta EE. No issue ids.
2. Not needed: stripes 1.6.0 stays (pom.xml). Low, Dependencies. Failure reason: Not needed: the library is old, but it works and no Java 25 failure was found. Suggested approach: plan a move to a maintained web framework separately. No issue ids.

## Files changed
- pom.xml
- .github/workflows/support.yaml
- M-UPGRADE.md
- src/main/java/org/mybatis/jpetstore/web/actions/CartActionBean.java and src/test/java/org/mybatis/jpetstore/web/actions/CartActionBeanTest.java: the parent's license plugin (license:format) updated the copyright year in the header to 2026 during the build; no code changed.
- .mvn/wrapper/maven-wrapper.jar: re-downloaded by ./mvnw; same wrapper version 3.3.4.

## Build, tests and target
- `./mvnw -B -U clean test-compile -Dmaven.test.skip=false` compiled the main and test code with release 25. The installed `mvn` is 3.8.4 and the project's enforcer rule needs 3.9.11 or later, so the wrapper (3.9.12) was used.
- `./mvnw -B -fae verify`: 84 tests run, 0 failures, 0 errors, BUILD SUCCESS.
- check_target: all 42 compiled classes are at class file version 69 (Java 25).
- Not run here: the cargo container profiles and the Selenide integration test (ScreenTransitionIT) against a running container. The cargo plugin is disabled in the pom, and the integration test is compiled but not run. The Dockerfile already uses openjdk:25.
- The build output (target/) was removed.

## After the upgrade
- Java 17 is no longer supported by this build (release 25). Use JDK 25 or later for local builds and CI.
- Use the Maven wrapper (./mvnw): the parent's enforcer rule needs Maven 3.9.11 or later.
- The jakarta.servlet migration (spring-web 6, servlet API 6, Stripes) is still open as a follow-up. Java 25 does not need it.
