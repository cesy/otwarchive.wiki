It is critical to write automated tests for as much of your back-end code as possible. We use rspec and cucumber tests. The rspec tests are in the spec folder and the cucumber tests are in the features folder. 

Ideally, you will first write tests for your code, and THEN write your code. This is called Test-Driven Development (TDD). 

# Code Coverage

[Coveralls](https://coveralls.io/r/otwcode/otwarchive) indicates how much of the codebase is actually being tested.

# Unit Tests

Use RSpec for unit testing Ruby code. Unit tests match to code functionality and not to features, and run quickly. They are helpful to ensure that you're not changing behavior accidentally when refactoring or adding new functionality, and that your code is working the way you'd expect it to. 

Writing unit tests makes it easier to catch mistakes before checking them in, and reduces the burden on manual testing (human tester volunteers). 

Resources on writing good tests with RSpec:

* [Everyday Rails Testing with RSpec](http://everydayrails.com/2012/03/12/testing-series-intro.html)

# Continuous Integration

We write specification in [Cucumber](http://cukes.info/). These specify behavior and are easy to understand if you're not a developer. 

They run much more slowly than rspecs; don't introduce too many unnecessary steps, and be mindful of unnecessary database calls!

We use [Travis CI](https://travis-ci.com/) to run tests automatically on branches. 

Resources on writing good tests with Cucumber:
* Coming Soon!

# Known Test Failures

Some tests currently fail when run locally, but not in CI, due to environment differences. These include:

* LogfileReader with some logfiles reads rows correctly with various patterns (OS specific)
* WorkSearch tests (can't convert SearchResult to Array) 

# Pending Tests

Mark failing tests pending (using xit in rspec) if you need to merge something urgently, a test is written but isn't working for known reasons, and you don't want to break the build. 