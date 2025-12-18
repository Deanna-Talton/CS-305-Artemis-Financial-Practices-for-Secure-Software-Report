# CS-305-Artemis-Financial-Practices-for-Secure-Software-Report

This repository contains a portfolio artifact from CS 305: Software Security at Southern New Hampshire University. The artifact included demonstrates my ability to assess software vulnerabilities, apply secure coding practices, and refactor an application to meet industry security standards. The project focuses on identifying risks, implementing cryptographic controls, enforcing secure communications, and validating security through testing.

The included report highlights a security-first approach to software development and reflects the use of industry-recognized tools and best practices to protect sensitive financial data.

Skills Demonstrated: Secure Software Development · Vulnerability Assessment · Cryptography · Secure Communications · OWASP Dependency-Check · Risk Mitigation · Java Security Practices

---

## Reflection Journal

The client for this project was Artemis Financial, a financial services company seeking to modernize its software while addressing critical security concerns. The company required protections for sensitive financial data, secure communication between clients and servers, and mechanisms to verify data integrity. The primary goal was to identify potential vulnerabilities and refactor the application to comply with secure software development standards.

One area where I performed particularly well was identifying security vulnerabilities and applying appropriate mitigation strategies. By implementing HTTPS using SSL/TLS and adding a SHA-256 checksum mechanism, I strengthened both data-in-transit protection and data integrity verification. Coding securely is essential because insecure software can expose sensitive information, damage user trust, and create legal and financial risks for an organization. Strong software security adds long-term value by protecting assets, supporting regulatory compliance, and improving overall system reliability.

The vulnerability assessment process was especially helpful in understanding how security risks map to different layers of an application. Reviewing dependency vulnerabilities using OWASP Dependency-Check reinforced the importance of third-party risk management. One of the more challenging aspects was ensuring that security improvements did not negatively impact functionality, which required careful testing after refactoring.

Security was strengthened by adding multiple layers of defense rather than relying on a single control. Encryption, secure configuration, dependency analysis, and functional testing were all used together to create defense in depth. In the future, I would continue to use automated tools such as OWASP Dependency-Check alongside manual code reviews and established security frameworks to assess vulnerabilities and select appropriate mitigation techniques.

To ensure the application remained functional and secure after refactoring, I performed both static and functional testing. The application was executed to confirm correct behavior over HTTPS, and checksum generation was validated to ensure data integrity. After refactoring, dependency scans were rerun to verify that no new vulnerabilities were introduced, confirming that security improvements did not compromise stability.

Throughout this project, I used several tools and practices that will be valuable in future work, including Java’s built-in cryptographic libraries, SSL certificate management with Keytool, OWASP Dependency-Check, and secure configuration practices. These tools support secure development without introducing unnecessary complexity.

From this assignment, I would show future employers my ability to evaluate software security risks, implement cryptographic protections, enforce secure communications, and validate security through testing. This project demonstrates practical experience applying secure coding principles and industry standards to real-world software scenarios.

