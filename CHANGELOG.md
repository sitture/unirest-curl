# CHANGELOG

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## 1.3.0

### Updated

- Updates the Unirest Java dependency from 4.10.0 to 4.12.14.
- Updates the JUnit BOM from 6.1.0 to 6.1.3.
- Updates the Maven Compiler Plugin from 3.15.0 to 3.16.0 and the Maven Surefire Plugin from 3.5.6 to 3.6.1.
- Updates the Maven Central publishing plugin from 0.10.0 to 0.12.0.
- Updates GitHub Actions checkout from v6 to v7 and setup-java from v5 to v6.

## 1.2.0

### Updated

- Updates the Unirest Java dependency from 4.7.3 to 4.10.0.
- Updates the JUnit BOM from 6.0.2 to 6.1.0.
- Updates the Maven Compiler Plugin from 3.14.1 to 3.15.0 and the Maven Surefire Plugin from 3.5.4 to 3.5.6.

## 1.1.0

### Updated

- Updates the Unirest Java dependency from 4.5.1 to 4.7.3 and the JUnit BOM from 5.13.4 to 6.0.2.
- Updates Checkstyle, Maven plugins, and GitHub Actions.

## 1.0.0

### Updated

- Requires Java 17.
- Updates the Unirest Java dependency from 4.4.7 to 4.5.1 and the JUnit BOM from 5.13.2 to 5.13.4.
- Updates publishing to use the Maven Central Portal and refreshes build and GitHub Actions tooling.

## 0.8.0

### Added

- Marks `RequestLogger` as a functional interface.

### Updated

- Updates the Unirest Java dependency from 4.4.5 to 4.4.7 and the JUnit BOM from 5.12.1 to 5.13.2.

## 0.7.0

### Updated

- Updates the Unirest Java dependency from 4.3.1 to 4.4.5 and the JUnit BOM from 5.10.2 to 5.12.1.
- Updates Maven build plugins.

## 0.6.0

### Updated

- Updates to latest version of pmd@v7

## 0.5.0

### Updated

- Upgrades to use unirest 4.x
- requires at least Java 11

## 0.4.0

### Updated

- Updates Unirest Java from 3.13.6 to 3.14.2 and JUnit from 5.8.2 to 5.9.3.
- Updates Maven build plugins and documents both required dependencies in the README.

## 0.3.0

### Updated

- Updates Unirest Java from 3.13.0 to 3.13.6, JUnit from 5.8.1 to 5.8.2, and build plugins.
- Adds Dependabot configuration.

## 0.2.0

### Updated

- Updates to latest version of dependencies

## 0.1.2

### Fixed

- Fixes an issue with body when empty or null fields provided.

## 0.1.1

### Updated

- Adds a space between header key and value. i.e. "--header Key: Value"
- Splits query params into separate `--data` items

## 0.1.0

### Added

- Initial release of the unirest to curl interceptor.
- Adds support for extracting `methodtype`, `headers`, `simple body`, `params body`.
