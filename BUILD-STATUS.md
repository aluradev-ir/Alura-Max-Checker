# Build & Release Status

## Current state

- Product identity: **AluraDev Lite Checker**
- Repository: initialized with bilingual product documentation and branding.
- Source baseline: AluraDev System Checker v1.0.5 source archive.
- Static validation: **passed** (XML/XAML parsing, diagnostic declarations, event-handler references, duplicate named-control checks, and branding/text checks).
- Windows x64 WPF compilation: **not yet verified**.
- Runtime smoke test on Windows: **not yet verified**.
- Signed release executable: **not published**.

## Release gate

A release may be marked stable only after:

1. Build on a clean Windows 10/11 x64 runner with the supported .NET SDK.
2. Publish self-contained, single-file x64 output.
3. Apply and test a .NET obfuscation step.
4. Verify startup, every diagnostic section, report export, and unavailable-value handling.
5. Confirm that diagnostics do not make unauthorized system changes.
6. Check the output for source files, symbols, secrets, debug files, and temporary artifacts.
7. Generate SHA-256 checksums and publish the exact tested executable.

## Obfuscation note

.NET obfuscation increases the effort required to inspect managed assemblies, but it is **not encryption** and cannot guarantee that code is impossible to reverse engineer. Never embed API keys, private signing keys, passwords, or other secrets in the application.

## Current limitation

The current working environment has no Windows WPF build runner and no usable .NET SDK download route. Therefore no executable is claimed to have been compiled or runtime-tested. A placeholder executable will not be published.
