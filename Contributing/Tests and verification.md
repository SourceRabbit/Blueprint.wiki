<a name="tests-and-verification"></a>

Test consumer behavior through public APIs. Do not expose implementation details or add public library hooks solely to support tests. Keep temporary test database setup and cleanup isolated from application data.

Follow the required database lifecycle when adding a test to the Windows Forms runner. [Blueprint Tests](https://github.com/SourceRabbit/Blueprint/wiki/Blueprint-Tests#test-lifecycle)

Run checks appropriate to the change. For documentation examples, verify that the code compiles and that relative links work. Update the relevant manual page when consumer behavior changes.

[Contributing](https://github.com/SourceRabbit/Blueprint/wiki/Contributing)
