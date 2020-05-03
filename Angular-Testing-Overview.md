**Topics Covered**

* [Overview](https://codecraft.tv/courses/angular/unit-testing/overview)
* [Jasmine & Karma](https://codecraft.tv/courses/angular/unit-testing/jasmine-and-karma#_learning_objectives)
* [Testing Classes & Pipes](https://codecraft.tv/courses/angular/unit-testing/classes-and-pipes/#_learning_objectives)
* [Testing with Mocks & Spies](https://codecraft.tv/courses/angular/unit-testing/mocks-and-spies#_learning_objectives)
* [Angular Test Bed](https://codecraft.tv/courses/angular/unit-testing/angular-test-bed#_learning_objectives)
* [Testing Change Detection](https://codecraft.tv/courses/angular/unit-testing/change-detection#_learning_objectives)
* [Testing Asynchronous Code](https://codecraft.tv/courses/angular/unit-testing/asynchronous#_learning_objectives)
* [Testing Dependency Injection](https://codecraft.tv/courses/angular/unit-testing/dependency-injection#_learning_objectives)
* [Testing Components](https://codecraft.tv/courses/angular/unit-testing/components#_learning_objectives)
* [Testing Directives](https://codecraft.tv/courses/angular/unit-testing/directives#_learning_objectives)
* [Testing Model-Driven Forms](https://codecraft.tv/courses/angular/unit-testing/model-driven-forms#_learning_objectives)
* [Testing Http](https://codecraft.tv/courses/angular/unit-testing/http-and-jsonp#_learning_objectives)
* [Testing Routing](https://codecraft.tv/courses/angular/unit-testing/routing#_learning_objectives)

***

Follow these principles:
1. **Arrange**: all necessary preconditions and inputs {set initial state}
2. **Act**: on object or class under test {change initial state}
3. **Assert**: that the expected test  results have occurred {check new state is correct}

***

Ignore given test case: append it with `x`
```js
xdescribe('', () => {
   xit('', () => {});
});
```

Run only single test case: append it with `f`
```js
fdescribe('', () => {
   fit('', () => {});
});
```