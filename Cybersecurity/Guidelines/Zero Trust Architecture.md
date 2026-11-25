#IndotelCourse 

The traditional security architecture, based on static network perimeters protected by firewalls, has become obsolete. The proliferation of remote workers, BYOD devices, and multi-cloud architectures have dissolved the corporate network perimeter, giving rise to the Zero Trust philosophy: "never trust, always verify".

Zero Trust focuses on hiding absolutely everything keeping all the communications private and protected inside or outside the network. Always verifying the identity of every person in the network. 

#### Zero Trust Implementation according to NIST

| **NIST Principle**            | **Description**                                                         | **Cloud Application**                                                                                                                                                                   |
| ----------------------------- | ----------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Assume Breach**             | Operate under the assumption that malicious actors are already present. | Granular microsegmentation to limit lateral movement.                                                                                                                                   |
| **Continuous Authentication** | Trust is never implicit and must be continuously verified.              | MFA and risk-based adaptive authentication.                                                                                                                                             |
| **Least Privilege**           | Grant only the minimum level of access necessary.                       | IAM controls and Role-Based Access Control (RBAC). **This is the core control that needs to be implemented** because misleading it causes the majority of vulnerabilities in the cloud. |
| **Total Visibility**          | Log and monitor all interactions.                                       | Centralized logs and monitoring to detect anomalies.                                                                                                                                    |
#### Cloud Data Encryption

Encryption is an essential line of defense that converts plaintext into ciphertext, unreadable to unauthorized users. It protects data even in the event of a leak, as an attacker will not be able to read the information without the corresponding decryption key. Applying encryption comes with different types of strategies:

- **Encryption at Rest:** Applied to data stored in cloud infrastructure such as databases or storage services. Its common standard is AES-256, a fast and secure symmetric algorithm for large datasets.

- **Encryption in Transit:** Protects data during movement between users and applications or between services. Achieved through HTTPS/TLS 1.2 or higher, establishing secure, encrypted communication channels.

- **Key Management:** Involves secure storage in dedicated systems, periodic key rotation, and comprehensive documentation of encryption and recovery processes.
#### Challenges in Distributed Systems a.k.a Microservices

Distributed systems and cloud-native architectures introduce unique challenges that differ from centralized environments. Decentralization massively expands the attack surface, spreading data and processes across multiple environments including public clouds, private clouds, and on-premises infrastructure.

Multi-cloud adoption creates considerable complexity, leading to "data silos" that complicate management, synchronization, accessibility, integration, visibility, security, and regulatory compliance.
#### Microservices Security

- **01. Strong Authentication and Authorization:** Establish strict controls over who can access a microservice and what actions they can perform. Authentication verifies identity, while authorization grants access rights.
    
- **02. Full Data Encryption:** Encrypt all data at rest and in transit. For service-to-service communication, use mTLS (mutual TLS), which requires mutual authentication between client and server.
    
- **03. Input Validation and Encoding:** Validate all inputs to prevent malicious data. Encode outputs to protect against attacks such as cross-site scripting (XSS) in web applications.
    
- **04. Resource Limits:** Establish rate limiting and throttling to prevent excessive resource consumption and distributed denial-of-service (DDoS) attacks.

## Attack Vectors in IoT and Edge Computing

IoT and Edge Computing systems expose a massive attack surface due to the proliferation of connected devices and the decentralization of processing nodes. The ubiquitous nature of these devices and their resource limitations make them particularly vulnerable to persistent attacks. Some of the attack categories in IoT/Edge are:

- **Software Attacks:** Exploit vulnerabilities in code or applications running on devices. They can expose sensitive data, compromise integrity, and cause operating system failures.
    
- **Hardware Attacks:** Require physical access to the system to steal information or modify behavior. Edge nodes in locations with low supervision are particularly susceptible.
    
- **Network Attacks:** Exploit vulnerabilities in communication protocols and infrastructure. They include MITM, sniffing, spoofing, and DoS attacks to gain full system control.
    
- **Insider Attacks:** Authorized users intentionally abuse privileges. They are difficult to detect and prevent because the attacker has legitimate access to the organizational ecosystem.

To avoid these issues we apply Security Protocols for IoT:

| **Protocol** | **Description**                                                         | **Security Mechanism**                   | **Considerations**                                                                                  |
| ------------ | ----------------------------------------------------------------------- | ---------------------------------------- | --------------------------------------------------------------------------------------------------- |
| **MQTT**     | Publish/subscribe for M2M communication and data collection.            | MQTTS (MQTT over TLS/SSL)                | **Pro:** Robust encryption.<br><br>  <br><br>**Con:** Non-intrinsic security.                       |
| **CoAP**     | RESTful API for resource-constrained devices in low-power environments. | DTLS (Datagram Transport Layer Security) | **Pro:** Secure channel over UDP.<br><br>  <br><br>**Con:** Heavy overhead for constrained devices. |

Research focuses on proposing improved and lighter versions of DTLS for CoAP, reducing the computational overhead of the handshake protocol for highly constrained devices.
#### Cloud Access Security Broker (CASB)

A CASB is a tool that acts as an intermediary between an organization's on-premises infrastructure and cloud service providers. Its main function is to extend and enforce enterprise security policies in SaaS, PaaS, and IaaS environments.

It has become an indispensable tool for managing risks inherent to cloud adoption, especially where the shared responsibility model leaves data protection in the hands of the customer.

We need to make a precise revision of all the assets connected to the network and all the risks to align with the standard procedures of course depending on the sector. For example, if we are working with health information we use HIPPA, transactions use PCI, using data loss prevention to prevent any data loss and using anti-malware to detect any issues and protect the endpoints from threats.

>Learn to use OpenStack

