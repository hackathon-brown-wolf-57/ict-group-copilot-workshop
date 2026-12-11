# Stack starters

[Overview](README.md) · [Cheat sheet](cheatsheet.md)

Prompts to take back to your own work. Each one follows the pattern from [Lab 2](instructions/2-prompting-fundamentals.md): a goal, context, constraints and a way to verify the result. Replace the parts in angle brackets with your own files, names and requirements, and use Plan mode for anything that changes more than a couple of files.

> [!IMPORTANT]
> Follow your company's and your client's policies for AI tools. Don't put client code, data or documents in this workshop organization: its repositories are public.

## Any stack

**Understand unfamiliar code**

```plaintext
Explain what <file or folder> does, what calls it and what would break if it changed. Draw a Mermaid diagram of the main flow, and cite file names and line numbers for every claim. Don't change anything.
```

**Pin down behaviour before a refactor**

```plaintext
Before we refactor <module>, add characterization tests that capture its current behaviour, including edge cases and error paths, using the same test framework and style as <existing tests>. Don't change the implementation. Run the tests and list the behaviours they cover.
```

**Release notes**

```plaintext
Write release notes for the pull requests merged into main since <tag or date>. Group them into features, fixes and documentation, write for operators rather than developers, and link each item to its pull request.
```

**Security review**

```plaintext
Review <file or folder> for input validation, injection, authentication and secrets handling. For each finding, give a severity, the line, why it matters and a suggested fix. Don't change any files, and list anything you couldn't check.
```

## PLC and SCADA

Copilot reads text, not binary project files. Work on a text export, such as Structured Text or PLCopen XML from CODESYS or TwinCAT, SCL sources from TIA Portal, or L5X from Studio 5000.

**Explain a function block**

```plaintext
Explain <function block> to a colleague who knows <C# or Java> but not Structured Text: the inputs and outputs, the state machine, the interlocks, and how alarms are raised and reset. Cite line numbers. Don't change anything.
```

**Review against requirements**

```plaintext
Compare <function block file> with <requirements file>. For each requirement, say whether the code implements it fully, partly or not at all, cite the lines, and describe the risk of each gap. Don't change any files.
```

**Traceability matrix**

```plaintext
Create a traceability matrix in <file> that maps each requirement ID in <requirements file> to the code that implements it and the test that verifies it. Mark anything without code or a test as a gap, and cite line numbers for every claim.
```

**FAT test cases**

```plaintext
Write factory acceptance test cases for <requirement IDs> in <file>, with preconditions, steps and expected results, following each requirement's verification method. Flag any requirement that can't be tested as written.
```

**Alarm and tag consistency**

```plaintext
List every alarm and status bit in <function block or folder> with its meaning, where it's set and where it's reset. Compare the list with <SCADA tag list or interface specification> and report mismatches, such as missing tags, different bit numbers or alarms that never reset. Don't change anything.
```

## C# and .NET

**Upgrade plan**

```plaintext
Plan the upgrade of <project> from <current .NET version> to <target .NET version>. List the breaking changes that affect our code, the packages that need new versions and the order of the steps. Each step must build and pass the tests on its own. Don't change anything until I approve the plan.
```

**Unit tests**

```plaintext
Add unit tests for <class> using the same framework and style as <existing test project>. Cover the edge cases and error paths, don't change the class, and run dotnet test.
```

## Java

**Modernize deprecated APIs**

```plaintext
Find code in <module> that uses APIs deprecated in Java <version> and propose replacements. Group the changes so that each group compiles and passes the tests on its own. Don't change anything until I approve the groups.
```

**Tests for untested code**

```plaintext
Find the public methods in <package> without tests. Add JUnit tests for the three with the most branches, following the style of our existing tests, and run them with <mvn test or gradle test>.
```

## C and C++ (embedded)

**Coding-standard review**

```plaintext
Review <file> against <MISRA C:2012 or our coding standard>, focusing on <rules your project enforces>. For each finding, give the rule, the line and a suggested fix. Don't change anything.
```

Copilot isn't a certified static analyser: confirm findings with your project's analysis tools.

**Hardware assumptions**

```plaintext
Explain how <driver file> talks to the hardware: registers, interrupts and timing assumptions. List anything that isn't safe to call from an interrupt handler. Don't change anything.
```

## Python

**Test and data tooling**

```plaintext
Write a Python script in <folder> that parses <log or CSV format> and reports <what you need>. Use only the standard library, add pytest tests with a small sample file, and run them.
```
