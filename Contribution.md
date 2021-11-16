Dear contributors,

We are really pleased to see you interested in contributing.

There are many ways to contribute to Drill4J's development, just find the one that best fits with your skills. Examples of contributions we would love to receive include:

* Code patches
* Documentation improvements
* Bug reports
* Patch reviews
* UI enhancements
Big features are also welcome, but if you want to see your contributions included in Report Portal codebase we strongly recommend you start by initiating a chat though our Team.

# Review Then Commit
Currently, we follow **Review Then Commit (RTC)** philosophy.

> Review Then Commit (RTC) is more restrictive and demands a mandatory review of all changes before they are committed to the GitHub. The advocates of this model suggest this drill improves the quality of new contributions.

Drill4j has a dedicated team of server side and front-end developers, along with QA, BA and UI/UX teams. Our team members will review merge requests, comment and accept in order to follow best practices and improve quality.

With collected respect, top contributors will be granted as gatekeepers, to be able to make commits without review. And review commits of other contributors.

# Test
We encourage using Test-Driven Development (TDD), so for every new feature or bug fix, please also implement unit or integration tests. For every of our active projects we have a CI build pipeline which build and test it. There is no chance to pass review if any of these tests fail.

# Repository structure
This repository structure will help you understand which repository to refer to.
### Backend

#### Jvm repositories

* [admin](https://github.com/Drill4J/admin) - backend (Ktor)
* [test2code](https://github.com/Drill4J/test2code-plugin) - code coverage plugin
* [dms](https://github.com/Drill4J/dsm) - Drill storage management Project
* [intellij-plugin](https://github.com/Drill4J/intellij-plugin) - intellij-plugin mapping coverage from test to source code
* [state-watcher](https://github.com/Drill4J/state-watcher-plugin) - real-time metrics plugin (in progress)
* [browser-proxy](https://github.com/Drill4J/browser-proxy) - (obsolete) converts cookies into drill headers 
* [kodux](https://github.com/Drill4J/kodux) - (obsolete) kotlin serialization-based ORM for Xodus database.

#### Multiplatform repositories

* [drill](https://github.com/Drill4J/drill) - plugin and admin/agent API
* [java-agent](https://github.com/Drill4J/java-agent) - native agent used to profile a java application
    * [Launch params](https://drill4j.github.io/docs/configuration/launch-parameters#java-agent)
* [autotest-agent](https://github.com/Drill4J/autotest-agent) - native agent for JVM autotest (JUnit, TestNG and Cucumber)
    * [Launch-params](https://drill4j.github.io/docs/configuration/launch-parameters#java-agent)
* [http-clients-instrumentation](https://github.com/Drill4J/http-clients-instrumentation) - contains common instrumentation for http clients
* [knasm](https://github.com/Drill4J/knasm) - the port of Java ASM library to Kotlin native
* [jvmapi](https://github.com/Drill4J/jvmapi)
* [logger-api](https://github.com/Drill4J/logger-api) 
* [logger](https://github.com/Drill4J/logger)

#### Native repositories

* [agent](https://github.com/Drill4J/agent) - contains the abstract agent core used to create platform specific agents (Java, .NET)
* [native-agent-connector](https://github.com/Drill4J/native-agent-connector) - managing communication between .Net agent and a Drill Admin.
* [transport](https://github.com/Drill4J/d-transport) - responsible for backend communications (agents <-> admin)
* [interceptor](https://github.com/Drill4J/interceptor) - responsible for intercepting http protocols calls

#### Gradle/Maven plugins

* [agent-runner](https://github.com/Drill4J/agent-runner) - provides dsl to run java agent and autotest agent
* [kni](https://github.com/Drill4J/kni) - gradle plugin for generation bridge function native -> java and java -> native

#### JS

* [js-agent](https://github.com/Drill4J/js-agent)
* [js-auto-test-agent](https://github.com/Drill4J/js-auto-test-agent)
* [browser-extension](https://github.com/Drill4J/browser-extension) - for manual testing with Drill4J
* [js-ast-parser](https://github.com/Drill4J/js-ast-parser)
* [pwad](https://github.com/Drill4J/pwad) - wrapper over Newman CLI that enables Drill4J metrics for Postman collection runs.

### Frontend

#### Micro Frontends

* [admin-ui-root-config](https://github.com/Drill4J/admin-ui-root-config) 
* [test2code-ui](https://github.com/Drill4J/test2code-ui) 
* [state-watcher-ui ](https://github.com/Drill4J/state-watcher-ui) 

#### Monolith (Obsolete)
* [admin-ui](https://github.com/Drill4J/admin-ui) - frontend (React)
