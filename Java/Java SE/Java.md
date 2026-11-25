#Index

Java is a high-level, general-purpose, memory-safe, object-oriented programming language. It is intended to let programmers write once, run anywhere (WORA), meaning that compiled Java code can run on all platforms that support Java without the need to recompile. Java can be used as a platform in itself. It is a fast, secure, reliable programming language for coding everything from mobile apps and enterprise software to big data applications and server-side technologies.
 
Java is a programming language focused in the development of big enterprise systems and applications. This language has characteristics that make it differentiate from another languages:

1) Object Oriented Programming
2) Multiplatform
3) Automatic memory management 
4) Scalability

The standard developing version is the J2SE (Java2 Standard Edition). For enterprise development is the JEE (Java2 Enterprise Edition) for api consuming, interconnections and many enterprise system operations.

To work with Java is imprescindible to have an **IDE**, the **JRE (Java Runtime Environment)** a group of utils that allows to execute Java programs and finally a **JDK (Java Development Kit)** which is the software that provides development tools for the creation of Java programs.
### Syntax

Java is a Case Sensitive language. If something is created in a capital letter, it needs to stay the same, it cannot be written without capital letter in the future. 

Java opening and closing of structures is defined by `{ }` (curly brackets). 

Java statements end correctly by adding `;`. A single statement can span multiple physical lines and only needs a single semicolon at the very end to signal its completion to the compiler. This applies to action statements like: Variable declarations and assignments (e.g., `int x = 5;`), method calls (e.g., `System.out.println("Hello");`), object creation (e.g., `Car myCar = new Car();`) and control flow adjustments (`break;`, `continue;`, `return;`).
### Java Strengths

The Java ecosystem has several strengths that make it a popular choice for software development:

1. **Platform independence**: One of the biggest strengths of the Java platform is its ability to run on different operating systems and hardware architectures without requiring any modifications to the code. This is achieved through the use of the Java Virtual Machine (JVM), which translates the Java code into bytecode that can be executed on any system with a JVM installed.
    
2. **Object-oriented programming**: Java is an object-oriented programming language, which means that it is designed around the concept of objects that contain data and methods. This makes it easier to write and maintain complex software systems.
    
3. **Robustness**: Java was designed from the ground up to be a robust language that can handle errors and exceptions gracefully. It has a built-in mechanism for managing memory, which reduces the likelihood of crashes and memory leaks.
    
4. **Large and active community**: The Java community is one of the largest and most active in the software development world. This means that there is a wealth of resources available, including libraries, frameworks, and tools, that can be used to speed up development and improve the quality of code.
    
5. **Security**: Java has a strong focus on security, with built-in mechanisms for handling things like encryption, authentication, and access control. This makes it a popular choice for developing applications that require a high level of security, such as financial systems and healthcare applications.
    
6. **Scalability**: Java is a highly scalable language, which means that it can handle large and complex software systems with ease. It is commonly used in the development of enterprise-level applications, such as e-commerce platforms and supply chain management systems.
    
7. **Compatibility**: Java has a strong backwards compatibility policy, which means that code written for older versions of Java can still be run on newer versions of the platform. This ensures that software developed using Java will continue to work as expected for years to come.
## How does Java work?

All programming languages are a means to communicate with machines. Machine hardware only responds to electronic communication. High-level programming languages like Java act as a bridge between human language and hardware language. To use Java, a developer needs to understand two things:

### 1. Java language and APIs

This is the front-end communication between the developer and the Java platform.

Java defines the syntax and semantics of the Java programming language.

APIs are important software components bundled with the Java Platform. A Java APIs are pre-written Java programs that can plug and play existing functionality into your own code. For example, you could use Java APIs to get the date and time, perform mathematical operations, or manipulate text. 

Any Java application code written by a developer will typically combine new and pre-existing code from Java APIs and Java libraries.
### 2. Java Virtual Machine

This is the back-end communication between the Java platform and the underlying hardware. Let’s look at each of these in detail below.

The Java program was the first language to combine both methods compiled (the language transforms the entire code into machine code and then the compiled code is then run on the hardware) and interpreted (code is interpreted into machine code and run immediately by the hardware before looking at the next statement) above using a Java Virtual Machine (JVM).

The Java code compiler is called the Java Virtual Machine. Any Java file is first compiled into bytecode. Java bytecode can only run in the JVM. The JVM then interprets the bytecode to run it on the underlying hardware platform. So if the application is running on a Windows machine, the JVM will interpret it for Windows. But if it is running on an open-source platform like Linux, the JVM will interpret it for Linux.

The Java Virtual Machine acts as an additional abstraction layer between the Java platform and the underlying machine hardware. Java source code can run only on those machines that have JVM installed on them. The answer to why the Java Virtual Machine is needed lies in the history of programming.

Links

[[Operators]]
[[Input and Output]]
[[Variables and Data Types (and wrapper classes)]]
[[Project configuration]]