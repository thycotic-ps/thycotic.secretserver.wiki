## Introduction

Test framework for this module includes both unit and integration tests. Integration tests obviously require a Secret Server installation to be up and running.

## Prerequisites

The tests require a specific folder to exists and is part of the export XML file included in the repository. This can be used if desired by importing into your Secret Server instance and lock it down where the account used to run the Pester tests can only access this folder.

The root folder: `tss_module_testing`. All child folders exists for each function that requires a specific test secret.

<img src="https://user-images.githubusercontent.com/11204251/103263755-64b8e080-496e-11eb-8e63-2c02c225f504.png" width="188" height="125" alt="test folder structure">

## Pester

The test are written for Pester 5.1, minimum, version and will not run on a lower version due to syntax and framework changes made to that module. Documentation for Pester can be found [here](https://pester.dev).
