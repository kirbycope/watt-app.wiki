# Web Automation Testing Tool

## Description
Web Automation Testing Tool (WATT) is a side-project created by [Timothy Cope](http://timothycope.com/about). The app was written to further knowledge of [Chrome Apps](https://developer.chrome.com/apps/about_apps) as well as a HTML/CSS/JS. The app is designed to function much like [Selenium IDE](http://www.seleniumhq.org/projects/ide) for Firefox. A few additional features have been added like “Test as a Step” and “Continue on Failure“. While not a complete 1-to-1 with Selenium IDE, tests can be imported from Selenium IDE to WATT and vise-versa. See the "Test Case Anatomy" section for more details

## Installation
Download from the [Chrome Web Store](https://chrome.google.com/webstore/detail/watt-web-automation-testi/omhpefblbbnaaihikabagneaabjmjphf).

## Getting Started
Once the app is opened, you will see its default state; minimal. The minimal view is handy for opening tests and executing them without the overhead of rendering the site being tested (all HTML/CSS/JS still apply to your DOM).

## Application Layout
All buttons in the app contain title attributes so that when the user hovers over each there is a reminder of what each does.

### Test Step Panel
The left side of the app is called the Test Step Panel. This is the panel is the default panel shown when the app launches.

#### Toolbar
*  🗋 – New Test
   * Clears any existing test data so that a new Test Case can be created
* 🗀 – Open Test
   * Opens an existing Selenium IDE or WATT Test Case
*  ⤓  – Save Test
   * Saves the current Test Case as a Selenese HTML file
   * See the Test Case Anatomy section for more details
* ⍈ – Expand WebView
   * Opens the WebView panel to the right of the Test Steps panel
* ⍇ – Collapse WebView
   * Hides the WebView panel to the right of the Test Steps panel

#### Action Bar
*  ► – Play
   * Plays the current Test Case
      * If you have a step marked as “Continue on Failure”, then that step will be skipped and logged as such.
      * If you are using Test as Step, then you will be prompted to select the referenced files (only once).
   * A “[Log]” link appears next to the play button when a test has been executed
* ◾ – Stop
   * Stops the execution of the Test Case on the current Test Step and marks that Test Step as a “Fail” with a note indicating its execution was aborted.
*  ●  – Record
   * Turn on and off recording of your actions in the WebView
   * Recording is automatically turned off when the play button is selected
*  x  – Clear Results
   * Clears the results of a previous test execution
   * The “[Log]” link next to the ► (play) button is removed
   * The color formatting is removed from each Test Step
   * Results are automatically cleared with each new execution

#### Global Bar
* ☑ Deselect All Test Steps
   * When a Test Step is deselected, it will not be executed
* ☐ – Select All Test Steps
   * When a Test Step is selected, it will be executed
* Base URL (optional)
   * Enter your domain so that each Test Step is built using a relative URL
   * This makes it much easier to switch environments
   * Best Practice: Do not end a Base URL with a trailing “/”
      * You could end up with a navigation to “http://www.google.com//” if your Base URL is “http://www.google.com/” and your Test Step is Navigate to “/”
* ✚ Expand All Test Steps
   * Expands each Test Step so that its Command, Target, Value, and Continue on Failure attributes can be seen
* ➖ Collapse All Test Steps
   * Collapses each Test Step so that on the Description and Exxcute Test Step attributes can be seen
* ✖ Remove All Test Steps
   * Removes all Test Steps, leaving the Base URL attribute as-is

#### Test Step Builder
* Description (optional)
   * Add a concise comment
* Command (required)
   * The WATT and/or Selenium command to be performed
* Target (optional)
   * The element that is targeted by the Command (above)
* Value (optional)
   * Dependent on the Command, see Selenium Reference
* Add Step – Add the entered data as a Test Step
   * The form is cleared if the Test Step is successfully added to the Test Steps panel
* Clear Form – Clear all data in the Test Step Builder

### WebView Panel
The right side of the app is called the WebView panel. This panel is home to the webview and where the Test Steps are executed.

#### Navigation Bar
* ← – Back
   * Performs the browser’s Back command (if possible)
   * Action is added to Test Steps if Recording is enabled
* → – Forward
   * Performs the browser’s Forward command (if possible)
   * Action is added to Test Steps if Recording is enabled
* ⟳ – Reload
   * Performs the browser’s Reload/Refresh command
   * Action is added to Test Steps if Recording is enabled
* URL
   * Navigate to the entered URL upon [Enter] keypress
   * Action is added to Test Steps if Recording is enabled
* ☰ – Menu
   * A Drop-down menu is opened/closed when selected

#### WebView Menu
**Commands**
* Verify Location
   * Adds a Test Step to verify the current URL
   * This Test Step is added regardless of whether recording is enabled or not
* Verify Title
   * Adds a Test Step to verify the current page title
   * This Test Step is added regardless of whether recording is enabled or not
**Data**
* Clear All Caches
   * Clears local storage for all domains
   * This Test Step is added regardless of whether recording is enabled or not
* Clear All Cookies
   * Clears cookies for all domains
   * This Test Step is added regardless of whether recording is enabled or not
**Resize**
A carry-over of functionality from the WATT Chrome extension.
* Mobile
   * Resize the WebView’s viewport to 320px wide
* Mobile-Wide
   * Resize the WebView’s viewport to 480px wide
* Tablet
   * Resize the WebView’s viewport to 640px wide
* Desktop
   * Resize the WebView’s viewport to 960px wide
* Desktop-Wide
   * Resize the WebView’s viewport to 1280px wide

#### Context Menu
* Wait for Element Present
   * Adds a test step with the following:
      * Command – waitForElementPresent
      * Target – The ‘selector’ of the element where the right-click occurred
   * Wait for Test
      * Adds a test step with the following:
         * Command – waitForText
         * Target – The ‘selector’ of the element where the right-click occurred
         * Value – The text content of the Target element
   * Store Value
      * Adds a test step with the following:
         * Command – store
         * Target – The text content of the Target element
         * Value – variableName
            * variableName is just a placeholder, change this to something meaningful for you

## Your First Test Case
To begin, we will walk through the steps needed to make a Test Case with a couple common Test Steps.

### Create a Test Case
1. Open WATT
   1. If already open, select the 🗋 (New) button
1. In the Base URL field enter, “http://timothycope.com”
   1. Best Practice reminder: Do not end Base URLs with a trailing “/”
1. Expand the WebView panel by clicking ⍈ (Expand Browser Window)
1. Click the ● (Record) button to begin recording
1. In the address bar type, “http://timothycope.com/html-test-page/” and then press the [Enter] key
   1. Your first Test Step should be added directly to the Test Steps panel
   1. By default any navigation triggered by the address bar is saved as an openAndWait
      1. See The “AndWait” Commands documentation
1. Click the ● (Record) button to stop recording
1. Click the ☰ (WebView Menu) button and select “Verify Location”
   1. The Test Step should be added directly to the Test Steps panel
   1. By default this is saved as a “waitFor”
      1. See the last paragraph (about “waitFor”) in the Selenium Commands – “Selenese” documentation
1. Click the ⤓ (Save) button
   1. Name your file “example” and leave the file type as HTML

### Run a Test Case
1. Open WATT
1. Click the 🗀 (Open) button
1. Select your Test Case
   1. Named “example.html” if following along from the previous section
1. Click the ► (Play) button
   1. After the Test Case has fully executed, you should now see a status message and a “[Log]” link to the left of the ► (Play) button
   1. Click the “[Log]” link to view the Test Execution details
   1. Each Test Step is highlighted in green (passed), red (failed), or gray (skipped) in the Test Steps panel
      1. Failed Test Steps are automatically expanded for your inspection

### Test Case Anatomy
As mentioned previously, WATT tests are saved in Selenese. For the most part you can open a WATT test in Selenium IDE and vice-versa.
In the <head>:
   * Base URL in the <link>’s href attribute
In the <body>
   * A <table> houses the Test Case and each <tr> represents a Test Step
      * Each <tr> can have a comment before it
         * In WATT: If present, is considered the “Description” of the following Test Step
         * In Selenium IDE: If present, is considered a global comment (coming before the next Test Step)
      * Each <tr> can have data-* attributes
         * In WATT:
            * data-continueOnFailure – the Continue on Failure setting
               * If true, then the test will continue if this Test Step fails
               * If false/non-present, then the test will stop if this Test Step fails
            * data-execute – the Execute Test Step setting
               * If true, then the test will run this Test Step
               * If false/non-present, then the test will skip this Test Step
         * In Selenium-IDE: Ignored

## Advanced Topics
This section covers more advanced usage and unique functionality (compared to Selenium IDE) of the app.

### Continue on Failure
This option allows you to continue with test execution if the step fails. If you navigate to a page and do a series of checks, then you will likely want to check for all elements without stopping on the first failure.

### Run Test as Step
Use this to make your Test Case(s) into a Test Plan. The concept is simple, write one Test Case that can be used in subsequent Test Cases to avoid redundant code. A common use case is writing a login Test Case that can be called by another test that aims at updating some profile information. In the following example, we will write a very simple module and then call that module in another test case.

## Run Test as Step Example
**Create the Modular Test Case**
1. Open WATT
   1. If already open, select the 🗋 (New) button
1. Expand the WebView panel by clicking ⍈ (Expand Browser Window)
1. Click the ☰ (WebView Menu) button to open the menu
1. Select “Clear All Caches” and “Clear All Cookies”
1. Click the ☰ (WebView Menu) button to close the menu
1. Close the WebView panel by clicking ⍇ (Collapse Browser Window)
1. Click the ⤓ (Save) button
   1. Name your file “example01” and leave the file type as HTML
**Create the other Test Case**
1. Click the 🗋 (New) button
1. Enter a Base URL of “http://timothycope.com”
1. In the Test Step Builder section, input/select:
   1. Description – “Run example module”
   1. Command – runTestAsStep
   1. Target – “example01.html”
1. Click the “Add Step” button
1. Expand the WebView panel by clicking ⍈ (Expand Browser Window)
1. Click the ● (Record) button to begin recording
1. In the address bar type, “http://timothycope.com/html-test-page/” and then press the [Enter] key
1. Click the ● (Record) button to stop recording
1. Click the ⤓ (Save) button
   1. Name your file “example02” and leave the file type as HTML
**Run the Test Cases**
1. Restart the app
   1. This is only needed for this example, no need to do it every time.
      1. As a security measure of JavaScript, the app cannot open whatever files it wants/needs, so the user is asked to open the file.
      1. Do reload the app if you make changes to the refrenced files as the app copies the Test Case to memory when loaded.
1. Click the 🗀 (Open) button
1. Select your Test Case
   1. Named “example01.html” if following along from the previous section
1. Click the ► (Play) button
   1. A prompt should appear asking to select “example01.html”
1. Click the 🔍 (Search) button
1. Find and select the file “example01.html”
   1. If a file with the same name is selected, then a green check mark will display to the right of the search button
   1. If a file with a different name is selected, then a red x will display to the right of the search button
1. Click the “Close” button at the top of the prompt
   1. The test should execute automatically
**View Execution Results**
1. Click the “[Log]” link, to the left of the ► (Play) button
   - Note that the Test Steps from the referenced Test Case file are indented and prefixed with the file name