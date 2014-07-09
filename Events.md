# Events

There are 4 different groups of events:
 - **Test suite events**
  - TestSuiteStartedEvent
  - TestSuiteFinishedEvent
 - **Test case events**
  - TestCaseStartedEvent
  - TestCasePendingEvent
  - TestCaseCanceledEvent
  - TestCaseFailureEvent
  - TestCaseFinishedEvent
 - **Step events**
  - StepStartedEvent
  - StepCanceledEvent
  - StepFailureEvent
  - StepFinishedEvent
 - **Attachment events**
  - MakeAttachmentEvent
  - RemoveAttachmentsEvent

After event creation it should be processed using **Allure.Lifecycle.Fire(IEvent evt)**.

Usage of all types of events can be found in tests, for example [IntegrationTests](https://github.com/allure-framework/allure-csharp-commons/blob/master/AllureCSharpCommons.Tests/IntegrationTests.cs).