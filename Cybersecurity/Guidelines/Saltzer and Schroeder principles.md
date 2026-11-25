#IndotelCourse 
Un 1975 an article called "The Protection of Information in Computer Systems" was written by JEROME H. SALTZER (SENIOR MEMBER, IEEE), and MICHAEL D. SCHROEDER (MEMBER, IEEE). These authors argue that security should not be an afterthought or an added layer. Instead, it must be **integrated into the fundamental design** of a computer system.

This article was written to present information security principles and the primary concern of security measures should be the information on computers and not the computers itself. This article was written during the early era of **time-sharing computers** (where multiple users shared the same hardware resources) to address a growing crisis: **how to keep user data private and secure in a shared environment**.

At the time, systems like **Multics** (developed at MIT) were pioneering the concept of utility computing, but there was no standardized framework for building secure software. Jerome Saltzer and Michael Schroeder wrote this paper to synthesize years of research into a practical, comprehensive guide for computer architects.

Even though these principles may be old, the are still relevant today.
#### Principles

1. **Economy of mechanism**: Keep the design as simple and small as possible.
2. **Fail-safe defaults**: Base access decisions on permission rather than exclusion.
3. **Complete mediation**: Every access to every object must be checked for authority.
4. **Open design**: The design should not be secret.
5. **Separation of privilege**: Where feasible, a protection mechanism that requires two keys to unlock it is more robust and flexible than one that allows access to the presenter of only a single key.
6. **Least privilege**: Every program and every user of the system should operate using the least set of privileges necessary to complete the job.
7. **Least common mechanism**: Minimize the amount of mechanism common to more than one user and depended on by all users.
8. **Psychological acceptability**: It is essential that the human interface be designed for ease of use, so that users routinely and automatically apply the protection mechanisms correctly.
9. **Work factor**: Compare the cost of circumventing the mechanism with the resources of a potential attacker.
10. **Compromise recording**: It is sometimes suggested that mechanisms that reliably record that a compromise of information has occurred can be used in place of more elaborate mechanisms that completely prevent loss.