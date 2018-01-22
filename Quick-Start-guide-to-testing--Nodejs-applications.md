This is a quick start guide for writing test suite for nodejs applications using Mocha, Chai and Cucumberjs. But first let us understand what software testing is and its importance in development process.

### What is Software Testing?
Software testing is a procedure to investigate the quality of a software product in different scenarios. It can also be stated as the process of verifying and validating that a software program or application works as expected and meets the business and technical requirements that guided design and development.

### Why Software Testing?
Software testing is required to point out the defects and errors that were made during different development phases. Software testing also ensures that the product under test works as expected in all different cases – stronger the test suite, stronger is our confidence in the product that we have built. One important benefit of software testing is that it facilitates the developers to make incremental changes to source code and make sure that the current changes are not breaking the functionality of the previously existing code.

### Testing in NodeJS.
Testing in NodeJS is can become tricky because of its asynchronous nature. But, We have testing frameworks like _**Mocha**_ and Jasmine which has made testing nodejs applications increasing easy. _**Mocha**_ is the most widely used testing framework which is used along with **_Chai_**, an assertion library. We use **_Cucumber_** framework for BDD tests to test a feature of the application.
Before we dive into each one of these testing frameworks, let us understand what TDD and BDD mean.

### What is TDD?
TDD stands for **“Test Driven Development”**. It is a software development process that relies on the repetition of a very short development cycle: first the developer writes an (initially failing) automated test case that defines a desired improvement or new function, then produces the minimum amount of code to pass that test, and finally refactors the new code to acceptable standards. The goal of TDD  can be view as specification and not validation. In other words, it’s one way to think through your requirements or design before your write your functional code.

![tdd-flow](http://www.agiledata.org/images/tddSteps.jpg)


### What is BDD?
BDD stands for **“Behaviour Driven Development”**. It is a software development process that emerged from TDD. It includes the practice of writing tests first, but focuses on tests which describe behavior, rather than tests which test a unit of implementation. This provides software development and management teams with shared tools and a shared process to collaborate on software development. BDD is largely facilitated through the use of a simple domain-specific language (DSL) using natural language constructs (e.g., English-like sentences) that can express the behavior and the expected outcomes. Mocha and Cucumber are built around the concepts of BDD.

### Mocha Testing Framework with Chai
Mocha is a feature-rich JavaScript test framework running on Node.js and in the browser, making asynchronous testing simple. Mocha tests run serially, allowing for flexible and accurate reporting, while mapping uncaught exceptions to the correct test cases.

#### Installation
Install Mocha as dev-dependency -

`$ npm install --save-dev mocha`

Install Chai also as dev-dependency -

`$ npm install chai`

In your editor create a new file named test.js.
Import Chai and get the expect function out of it.

`const { expect } = require('chai')`

This uses ES6 destructuring.

Write your first test case as below:

```javascript
describe('for Array #indexOf()', function() {
    it('should return -1 when the value is not present', function() {
      expect([1,2,3].indexOf(4)).to.equal(-1);
    });
});
```
The **describe** function takes a string for describing the intent of the succeeding test cases as the first argument and a callback function as a second argument. This callback function contains **it** blocks which contain the actual test cases. 
The first argument for **it** is a string which describes what the test case is testing. The second argument is a callback function that contains the steps for testing. Here we are testing the indexof() function using the **expect** function from Chai library.

Back in terminal run:

`$ ./node_modules/mocha/bin/mocha test.js`

Mocha will run the test and show that the result is passing.

#### Testing Asynchronous Code

Mocha gives us a very simple way to test asynchronous code. All we need to do is pass an optional callback to **it** and call it when an asynchronous code executes in order to end the test.

```javascript
it('should save without error', function(done) {
      var user = new User('Luna');
      user.save(function(err) {
        if (err) done(err);
        else done();
      });
});
```
Here we are passing a callback (named _done()_ ) to the it block which indicates the end of the test when called. We save the user, which is an asynchronous operation and pass a callback which then call _done()_ on success. If done is called with an Error object this indicates that the test has failed.

#### Working with Promises
Alternately, instead of using the _done()_ callback, you may return a **Promise**. This is useful if the APIs you are testing return promises instead of taking callbacks:

```javascript
describe('#find()', function() {
  it('respond with matching records', function() {
    return db.find({ type: 'User' }).should.eventually.have.length(3);
  });
});
```
This uses Chai-as-Promised library for fluent promise assertions.

#### Using async / await
If your JS environment supports async / await you can also write asynchronous tests like this:


```javascript
describe('#find()', function() {
  it('responds with matching records', async function() {
    const users = await db.find({ type: 'User' });
    users.should.have.length(3);
  });
});
```
#### Hooks

With its default “BDD”-style interface, Mocha provides the hooks _before(), after(), beforeEach()_, and _afterEach()_. These should be used to set up preconditions and clean up after your tests.

```javascript
describe('hooks', function() {

  before(function() {
    // runs before all tests in this block
  });

  after(function() {
    // runs after all tests in this block
  });

  beforeEach(function() {
    // runs before each test in this block
  });

  afterEach(function() {
    // runs after each test in this block
  });

  // test cases
});

```


