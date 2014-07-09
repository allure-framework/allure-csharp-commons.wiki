# AttributeManager

Attribute manager provide methods **Update(TestSuiteStartedEvent evt)** and **Update(TestCaseStartedEvent evt)** to update events base on following attributes:
 - AllureTitleAttribute
 - AllureDescriptionAttribute
 - AllureSeverityAttribute

To instantiate **AttributeManager** list of attributes has to be passed to constructor.

Example:
``` csharp
    [AllureTitle("Suite title")]
    [AllureDescription("Suite description", descriptiontype.text)]
    [AllureSeverity(severitylevel.critical)]     
    [TestFixture]
    public class AttachmentsTests
    {
        [AllureTitle("Test case title")]
        [AllureDescription("Test case description", descriptiontype.html)]
        [AllureSeverity(severitylevel.critical)]
        [Test]
        public void AttachmentsTest(string extension, string mime) {/* ... */}
    }
```