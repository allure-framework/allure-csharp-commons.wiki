# Allure C# Commons

C# implementation of [Allure](https://github.com/allure-framework/allure-core) core events.

This library is intended to be used to create so-called adapters for different C# testing frameworks, for example [NUnit](http://www.nunit.org/), [XUnit](https://github.com/xunit/xunit). The purpose of the adapter is to produce special **xml** files which are nesessary to generate a report using, for example, [Allure command line interface](https://github.com/allure-framework/allure-core/tree/master/allure-cli). 

Example of the adapter can be found in [Allure NUnit adapter](https://github.com/allure-framework/allure-nunit) repo.

## Public API

Public API of this implementation is quite similar to [Java API](https://github.com/allure-framework/allure-core/tree/master/allure-java-commons).

* [Allure](Allure)
* [Events](Events)
* [AllureConfig](AllureConfig)
* [AttributeManager](AttributeManager)
* [AllureResultsUtils](AllureResultsUtils)