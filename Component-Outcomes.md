# Component Outcomes

JUnit test cases have three possible outcomes. They can either be passed, failed or ignored. In contrast, BDD components can have four different results. A component can either pass, fail, be skipped or be pending, which means it isn't defined yet. Test-Bddy offers all of these and more.
This document describes each status and how each is depicted in the report.

Outline:
* [Pass](#pass)
* [Failure](#failure)
  * [Exception](#exception)
  * [Error](#error)
* [Skip](#skip)
  * [Pending](#pending)
* [Tags](#tags)
  * [Skip-Tag](#skip-tag)
  * [Ignore-Tag](#ignore-tag)
  * [WIP-Tag](#wip-tag)

***
<a name="pass">

## Pass

In the report, a passed step is marked green and means that it worked.
If all steps of a scenario passed, the scenario passed and if all scenarios of a feature passed, the feature passed and is marked as such.

<a name="failure">

## Failure

A test case either fails because of an error or exception. The former means that an unexpected problem was encountered. The latter may imply that your test would pass, but the criteria aren't fulfilled, e.g. an assertion failed.

<a name="exception">

### Exception

If an exception occurs, the corresponding step is coloured in a dark red and it's status is `Fatal`. Since the step threw an exception, its scenario is also marked as such and the feature, too.
This may look like the following:

![/wiki/Exception.png](https://github.com/ckeiner/Test-Bddy/blob/master/wiki/Exception.png)

<a name="error">

### Error

If an error occurs, the corresponding step is coloured in a light red and it's status is `Fail`. Since the step failed, its scenario is also marked with `Fail`. Yet the associated feature is only reported as such if no other scenario is `Fatal`.
A failed feature looks as follows:

![/wiki/Error.png](https://github.com/ckeiner/Test-Bddy/blob/master/wiki/Error.png)

<a name="skip">

## Skip

For a feature or scenario to be skipped, all of their children have to be skipped or the component itself has the skip-tag.
If a step is skipped, either a previous step has a failure or the component itself has the skip-tag. Such steps are coloured in blue. A fully skipped feature is depicted as follows:

![/wiki/Skip.png](https://github.com/ckeiner/Test-Bddy/blob/master/wiki/Skip.png)

<a name="pending">

### Pending

A special kind of a skipped component is a pending component. In BDD, pending means that the component is defined but it has no implementation yet. Since the employed reporting framework, ExtentReports, does not yet support this outcome, such components are treated as skipped, but have the tag `PENDING`. This looks as follows:

![/wiki/Pending.png](https://github.com/ckeiner/Test-Bddy/blob/master/wiki/Pending.png)

To define a pending feature or scenario, it's children mustn't be defined, i.e.
```java
feature("A pending feature");
feature("A feature with a pending scenario,
    () -> scenario("A pending scenario")
);
```
In order to define a pending step, Test-Bddy offers a `PendingRunnable` and `PendingConsumer`. An example looks like the following:
```java
feature("A step is pending",
    () -> scenario("Eating less cucumbers than I have",
        given("I have 12 cucumbers", () -> {
            cucumberEater = new CucumberEater(12);
        })
        .when("I eat 5 cucumbers", new PendingRunnable())
        .then("I have 7 cucumbers left", () -> {
            Assert.assertEquals(7, cucumberEater.cucumbers());
        })
    )
);
```
This may look cumbersome, but this allows writers to use a `PendingConsumer` if test data is expected to be used and a `PendingRunnable` otherwise.

<a name="tags">

## Tags

Sometimes you may only want to execute a single component or skip a certain feature, scenario or step. Further, you may not want it to appear in the report. To this end, Test-Bddy comes with a few tags. They are defined after the definition of the component. For example:
```
feature("Feature is WIP",
    () -> scenario("Eating less cucumbers than I have",
        given("I have 12 cucumbers", () -> {
            cucumberEater = new CucumberEater(12);
        })
        .when("I eat 5 cucumbers", () -> {
            cucumberEater.eat(5);
        })
        .skip()
        .then("I have 7 cucumbers left", () -> {
            Assert.assertEquals(7, cucumberEater.cucumbers());
        })
        .ignore()
    ).wip()
).wip().test();
```

This defines a feature tagged with `WIP`. It has a scenario also tagged with `WIP`. This scenario contains three steps. The second one is skipped and the third one is ignored.
The report shows each tag as "Category" and looks as follows:

![/wiki/Tags.png](https://github.com/ckeiner/Test-Bddy/blob/master/wiki/Tags.png)

Unfortunately, while features can have categories, the report does not depict them.

<a name="skip-Tag">

### Skip-Tag

A component tagged with `SKIP` is not executed, but appears in the report. The component and its children appear in the report and have the status `skip`. Nonetheless, only the component with the tag has a `SKIP`-tag in the report.

<a name="ignore-Tag">

### Ignore-Tag

A component tagged with `ignore` is not executed. The component and its children do not appear in the report.

<a name="wip-Tag">

### WIP-Tag

A component tagged with `WIP` (Work in Progress) does not change the execution and only adds the "WIP" tag to the report.