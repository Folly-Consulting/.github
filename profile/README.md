<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Folly-Consulting/.github/main/profile/logo-dark.png">
    <img src="https://raw.githubusercontent.com/Folly-Consulting/.github/main/profile/logo-light.png" alt="Folly Consulting logo" width="160">
  </picture>
</p>

# Folly Consulting

Technology consulting for networks, AV and integration. This is where our development work lives: tools, automation and web projects, built in the open where we can.

## What we build

- **Automation**: scripts and workflows that take repetitive network and AV tasks off your plate
- **Integrations**: small tools and APIs that connect systems that don't talk to each other
- **Swift packages**: reusable API connectors, published as open source
- **Dashboards and internal tools**: simple views of the information that matters
- **Websites and web apps**: clean, maintainable sites. Our own is a Jekyll site on GitHub Pages, built from the [Website](https://github.com/Folly-Consulting/Website) repository.

## Open source

We're building Swift packages that make connecting to APIs simpler: usable, documented connectors that other developers can drop into their own projects. Issues and ideas are welcome.

**Featured: [SimpleMDMSwift](https://github.com/Folly-Consulting/SimpleMDMSwift)**, a Swift wrapper for the SimpleMDM API. It supports macOS 12 and iOS 15 or later, and Linux. Add it to your `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/Folly-Consulting/SimpleMDMSwift", from: "1.0.0"),
],
targets: [
    .target(name: "YourApp", dependencies: ["SimpleMDMSwift"]),
]
```

Requires Swift 6.4.

## Projects

Our public repositories are listed on this page and on the [Development page](https://follyconsulting.com/development/) of our website.

## Working with us

Have something you'd like built, or systems that need connecting? [Get in touch](https://follyconsulting.com/contact/) or email [hello@follyconsulting.com](mailto:hello@follyconsulting.com). If a project is outside what we build, we'll point you to someone who can help.

[Website](https://follyconsulting.com) · [Services](https://follyconsulting.com/services/) · [Development](https://follyconsulting.com/development/)
