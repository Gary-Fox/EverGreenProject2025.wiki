In migrating the project to Kotlin Multiplatform, there will be two parts: the _preparation_ stage and the _transition_ stage. The latter is where the program will still be written in Java, but we will do preparatory work on preparing for a rewrite in Kotlin. On the other hand, the former is where the program will now be written in Kotlin, and work will be ongoing to transition the entire project to Kotlin Multiplatform.

# Part 1 Tasks
- [ ] Replace the Maven build system with Gradle
- [ ] Drop Spring Boot

# Part 2 Tasks
- [ ] Rewrite the entire program in Kotlin
- [ ] Re-evaluate dependencies **again** (check for any Kotlin Multiplatform compatible libraries if needed, etc).
- [ ] Separate logic code from UI code
- [ ] Move to Kotlin Multiplatform