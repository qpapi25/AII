
# SCA — Software Composition Analysis

Tools: Snyk / Mend

## Interview Answer

SAST primarily focuses on the code written by our
developers. However, applications also depend on
many third-party and open-source libraries.

For example, a Java application might be using an
older version of Log4j.

Even if the application source code is secure, that
dependency could introduce a critical vulnerability.

We integrate SCA into our Jenkins pipeline to identify
vulnerable direct and transitive dependencies.

When a vulnerability is identified, we analyze the
dependency hierarchy and advise the development team
to upgrade to an approved patched version.

If the security threshold is breached, the pipeline
blocks further promotion.

---

## Example — Log4j Vulnerability

Historical vulnerable dependency:

```xml
<dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-core</artifactId>
    <version>2.14.1</version>
</dependency>
```

Associated vulnerability: CVE-2021-44228.

We recommend upgrading to an approved, currently
patched and compatible version.

```xml
<version>${approved.log4j.version}</version>
```

## Direct vs Transitive Dependencies

```mermaid
flowchart TD
    A[Java Application]
    B[Framework Dependency]
    C[Logging Library]
    D[Vulnerable Log4j Version]

    A --> B --> C --> D
```

The developer may not have explicitly declared Log4j.
It could have been introduced through another library.

## Troubleshooting

```bash
mvn dependency:tree
```

## Jenkins Integration

```groovy
stage('SCA Scan') {
    steps {
        sh 'snyk test --severity-threshold=high'
    }
}
```

The scanner requires approved authentication and
organization-level policy configuration.

## Dependency Files

| Technology | Dependency Configuration |
|---|---|
| Java | pom.xml |
| Python | requirements.txt / lockfiles |
| Node.js | package.json / package-lock.json |

## Key Terminology

Dependency Governance, Open-Source Security,
Transitive Dependencies and Software Supply Chain.
