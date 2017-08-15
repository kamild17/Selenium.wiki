# Getting Started with Selenium

WebDriver is a tool for automating testing web applications, and in particular to verify that they work as expected. It aims to provide a friendly API that's easy to explore and understand, which will help make your tests easier to read and maintain. It's not tied to any particular test framework, so it can be used equally well with JUnit, TestNG or from a plain old "main" method. This "Getting Started" guide introduces you to WebDriver's Java API and helps get you started becoming familiar with it.

## Requirements

[Selenium Downloads](http://selenium-release.storage.googleapis.com/index.html) 
A safe choice is the latest version of selenium-server-standalone
-x.y.z.jar x, y and z will be digits e.g. 2.4.0 at the time of writing. From now on, we'll refer to this directory as $WEBDRIVER_HOME.
Now, open your IDE ([Eclipse for Java Developers](http://www.eclipse.org/downloads/packages/eclipse-ide-java-developers/keplersr1))

1. Start a new Java project in your IDE
2. Add all the JAR files under $WEBDRIVER_HOME to the CLASSPATH
![Java Path](https://camo.githubusercontent.com/e32b1c3fb8359910c8055bef662aca56a7ef380d/687474703a2f2f7777772e6164656d70696572652e636f6d2f696d616765732f632f63652f436c617373706174685f7661722e504e47)

You can see that WebDriver acts just as a normal Java library does: it's entirely self-contained, and you don't need to remember to start any additional processes or run any installers before using it.

You're now ready to write some code. An easy way to get started is this example, which searches for the term "Cheese" on Google and then outputs the result page's title to the console. You'll start by using the HtmlUnitDriver. This is a pure Java driver that runs entirely in-memory. Because of this, you won't see a new browser window open.

```
package org.openqa.selenium.example;`
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.htmlunit.HtmlUnitDriver;
public class Example  {
public static void main(String[] args) {
    // Create a new instance of the html unit driver
    // Notice that the remainder of the code relies on the interface,
    // not the implementation.
    WebDriver driver = new HtmlUnitDriver();
    // And now use this to visit Google
    driver.get("http://www.google.com");
    // Find the text input element by its name
    WebElement element = driver.findElement(By.name("q"));
    // Enter something to search for
    element.sendKeys("Cheese!");
    // Now submit the form. WebDriver will find the form for us from the element
    element.submit();
    // Check the title of the page
    System.out.println("Page title is: " + driver.getTitle());
    driver.quit();
 }
} 
```

## Sample projects that you can use as a reference

Please send me a mail and i will forward you some of the projects that i've worked on.


## Mobile Automation

![Chrome Mobile Example](https://hadoautomation.files.wordpress.com/2017/01/mobile_mode.gif?w=619&zoom=2)

```
public static void main(String[] args) {
 
// DeviceName = "Google Nexus 5";
// DeviceName = "Samsung Galaxy S4";
// DeviceName = "Samsung Galaxy Note 3";
// DeviceName = "Samsung Galaxy Note II";
// DeviceName = "Apple iPhone 4";
DeviceName = "Apple iPhone 5";
// DeviceName = "Apple iPad 3 / 4";
// String ChromeDriverPath = System.getProperty("user.dir") + "/lib/chromedriver.exe";
// System.setProperty("webdriver.chrome.driver", ChromeDriverPath);
 
Map<String, String> mobileEmulation = new HashMap<String, String>();
mobileEmulation.put("deviceName", DeviceName);
 
Map<String, Object> chromeOptions = new HashMap<String, Object>();
chromeOptions.put("mobileEmulation", mobileEmulation);
 
capabilities = DesiredCapabilities.chrome();
capabilities.setCapability(ChromeOptions.CAPABILITY, chromeOptions);
WebDriver driver = new ChromeDriver(capabilities);
driver.manage().window().maximize();
driver.navigate().to("http://www.google.com");
 
}
```
