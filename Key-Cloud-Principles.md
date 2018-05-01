## 1. CDA: Cattle Driven Architecture, Make things replaceable! ![](https://github.com/alerios/cloud-design-patterns/blob/master/img/CDA.png)

Randy Bias from Cloudscaling talks about a cattle vs pets approach to development and operations(1): Sometimes servers are so business critical that we try to heal them when they fail and patch them or adjust their configuration, we even name them as if they were pets.

In a Cattle Driven Architecture servers are replaceable, like cattle, configuration is never “adjusted” after deployment, if it fails, just terminate it and start a new instance. This is easier to deploy, cheaper to operate, more resilient to failure and scalable.

## 2. DRY: Don't repeat yourself ![](https://github.com/alerios/cloud-design-patterns/blob/master/img/dry.png)

By having numerous implementation of the same classes, libraries etc., we might be repeating the same mistakes everywhere. Also exposing ourselves to hardships in case of a patch to be applied, since it has to be tested everywhere it has been repeated.

Instead, if every piece of knowledge has a single, unambiguous, authoritative representation within a system, we can write code once and use it everywhere. DRY also means to have a single source of truth for both application and configuration data.

The DRY principle was formulated by Andy Hunt and Dave Thomas in “The Pragmatic Programmer”. Also known as DIE - Duplication is Evil, it is a simple but profound principle that guides software quality and speed. A developer who learns to recognize duplication, and understands how to eliminate it through appropriate practice and proper abstraction, can produce much cleaner code than one who continuously infects the application with unnecessary repetition.

With a uniform behavior across the platform, we can work smarter and save time.

## 3. SOA: (micro)Service Oriented Architecture ![](https://github.com/alerios/cloud-design-patterns/blob/master/img/soa.png)

As application complexity increases, a desirable attribute of an IT system is that it can be broken into smaller, loosely coupled components (2).

As a goal, we want the platform to look the same regardless of the data center deployment. Components should be vendor (cloud) agnostic and support software defined networking principles: self discovery, self monitoring and provide APIs.

Furthermore, Microservices are “Small”, independent, composable services. The idea is to remove the vendor, remove technology, boil down to the essential service. You access behavior though a defined interface: libraries or APIs. That way the service is implemented once, then it is used by other internal components and public APIs.

## 4. Configuration as Code, Code as Service ![](https://github.com/alerios/cloud-design-patterns/blob/master/img/codeAaS.png)

Configuration really is like code, it needs to be managed (versioned, deployed, validated) and can be buggy (editing by hand leading to untracked changes and mysterious bugs, duplication leading to more work and mistakes).

The goal is to be able to define policies in one place, define new servers/services in one place, reduce complexity and make configuration easier to understand.

There are different types of configuration data, and each of them should be managed differently:

- System
- Static
- Dynamic

You can apply techniques, practices, and tools from software development to make your whole infrastructure reusable, maintainable, extensible, and testable.

For example, the deployment service instantiates new Components using a minimal boot strap for start up, then dynamic configuration is accessed via a service. That way configuration of a component is mutable, but the service it provides is immutable.

## 5. CI: Continuous Integration ![](https://github.com/alerios/cloud-design-patterns/blob/master/img/ci.png)

CI is a software development practice where members of a team integrate their work frequently, usually each person integrates at least daily – leading to multiple integrations per day. Each integration is verified by an automated build (including test) to detect integration errors as quickly as possible (3).

Main practices of Continuous Integration include:

* Automating the build process

* Make your build self-testing: unit tests should not be required to run in any order, each test should be able to be run independent from any other test in the test suite.

* Every commit should build on an integration environment, with integration tests.

* Keep the build fast

* Make it easy for anyone to get the latest executable

* Make it easy for everyone to see what’s happening


---
# Cloud Design Patterns
![](https://github.com/alerios/cloud-design-patterns/blob/master/img/design-pattern.png)
##What is a Design Pattern?
* Is an optimized, reusable solution
* Is not vendor/technology specific
* It is a template that has to be implemented in the correct situation in order to prove useful and effective
* Each pattern has a context of the problem, the solution, implementation examples and reference patterns

Each of the following patterns describes the problem it addresses, considerations for applying the pattern, and an example based on Opensips, but applicable to any other technology used in cloud contact center system: 



---

(1)Randy Bias, Pets vs. Cattle: The Elastic Cloud Story. Feb 2014. http://cloudscaling.com/blog/cloud-computing/pets-vs-cattle-the-elastic-cloud-story/

(2) Architecting for the Cloud: AWS Best Practices. Amazon Web Services. February 2016

(3) Fowler, Martin. “Continuous Integration.” MartinFowler, 01 May 2006, https://www.martinfowler.com/articles/continuousIntegration.html