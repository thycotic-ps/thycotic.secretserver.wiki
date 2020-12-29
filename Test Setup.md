## Introduction

Test framework for this module includes both unit and integration tests. Integration tests require a Secret Server installation to be up and running.

## Prerequisites

The tests require a specific folder to exists and are part of the export XML file included in the repository. The XML file is in the repository's root tests folder and can be imported into your Secret Server installation. I would recommend any account you use to test against Secret Server restricted to the root test folder noted below.

The root folder: `tss_module_testing`. All child folders exist for each function that requires a specific test secret.

<img src="https://user-images.githubusercontent.com/11204251/103263755-64b8e080-496e-11eb-8e63-2c02c225f504.png" width="188" height="125" alt="test folder structure">

## Pester

The test is written for Pester 5.1, minimum, version and will not run on a lower version due to syntax and framework changes made to that module. Documentation for Pester can be found [here](https://pester.dev).
