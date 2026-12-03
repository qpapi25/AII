
# SAST — Static Application Security Testing

Tools: SonarQube / Checkmarx

## Interview Answer

Coming to source code security, whenever a developer
commits code, we trigger a SAST scan through our
centralized Jenkins pipeline.

For example, suppose a developer constructs an SQL
query directly using customer input.

That could introduce an SQL injection vulnerability.

SonarQube can identify such insecure coding patterns
and highlight the affected source code.

We evaluate the findings against our approved Quality
Gate, and if the application fails the gate, Jenkins
blocks further promotion.

We advise the development team to fix the vulnerable
code, and once they commit the changes, the pipeline
automatically validates it again.

This is our shift-left security approach.

---

## Example — SQL Injection

### Vulnerable Code

```java
String customerId = request.getParameter("id");

String sql = "SELECT * FROM customers WHERE id = '"
             + customerId + "'";

Statement stmt = connection.createStatement();
ResultSet rs = stmt.executeQuery(sql);
```

The problem is that user input becomes part of the
SQL statement.

### Secure Code

```java
String customerId = request.getParameter("id");

String sql = "SELECT * FROM customers WHERE id = ?";

PreparedStatement stmt = connection.prepareStatement(sql);

stmt.setString(1, customerId);

ResultSet rs = stmt.executeQuery();
```

We recommend parameterized queries so that user input
is treated as data rather than executable SQL.

Customer-level authorization must also be enforced.

---

## Jenkins Integration

```groovy
stage('SAST Scan') {
    steps {
        withSonarQubeEnv('Enterprise-SonarQube') {
            sh 'mvn clean verify sonar:sonar'
        }
    }
}

stage('Quality Gate') {
    steps {
        timeout(time: 10, unit: 'MINUTES') {
            waitForQualityGate abortPipeline: true
        }
    }
}
```

The SonarQube webhook and approved Quality Gate
must be configured for this integration.

## Where Are Policies Configured?

SonarQube Quality Profiles define applicable analysis rules.

Quality Gates determine whether the analysis meets
the required acceptance conditions.

## What Can SAST Detect?

- SQL injection.
- Cross-site scripting.
- Insecure cryptography.
- Path traversal.
- Improper input validation.
- Insecure coding patterns.

## Key Terminology

Shift-Left Security, Secure Coding Governance,
Quality Gates and Static Code Analysis.
