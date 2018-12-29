Welcome to the interview-questions wiki!
1. Implement Promise.all

The Promise.all(iterable) method returns a single Promise that resolves when all of the promises in the iterable argument have resolved or when the iterable argument contains no promises.
It rejects with the reason of the first promise that rejects.

step 1: considering all are promise
```
function promiseAll(promsieArray) {
  let numberOfPromise = promsieArray.length;
  const promiseValues = new Array(numberOfPromise);

  return new Promise(function (resolve, reject) {
    promsieArray.forEach((eachPromsie, index) => {
      eachPromsie
        .then((data) => {
          promiseValues[index] = data;
          numberOfPromise--;
          if (numberOfPromise === 0) {
            resolve(promiseValues)
          }
        })
        .catch((err) => {
          reject(err);
        });
    });
  });
}

function createPromiseArray(times, options) {
  return times.map((time, index) => {
    return new Promise(function (resolve, reject) {
      setTimeout(function () {
        if (options[index]) {
          resolve(time);
        } else {
          reject("rejected==" + time);
        }
      }, time);
    });
  });
}
```

Example 1
```
promiseAll(createPromiseArray([200, 300, 100, 10], [true, true, true, true]))
  .then(data => {
    console.log(data);
  })
  .catch(error => console.log(error));
```
Example 2
```
promiseAll(createPromiseArray([200, 300, 100, 10], [true, false, true, true]))
  .then(data => {
    console.log(data);
  })
  .catch(error => console.log(error));
```

step 2: considering all are combination of promise and static value
```
function promiseAllV2(promsieArray) {
  let numberOfPromise = promsieArray.length;
  const promiseValues = new Array(numberOfPromise);

  return new Promise(function (resolve, reject) {
    promsieArray.forEach((eachPromsie, index) => {
      if (typeof eachPromsie.then !== "function") {
        promiseValues[index] = eachPromsie;
        numberOfPromise--;
        if (numberOfPromise === 0) {
          resolve(promiseValues)
        }
        return eachPromsie;
      }
      eachPromsie
        .then((data) => {
          promiseValues[index] = data;
          numberOfPromise--;
          if (numberOfPromise === 0) {
            resolve(promiseValues)
          }
        })
        .catch((err) => {
          reject(err);
        });
    });
  });
}
```
example 1
```
var promise1 = Promise.resolve("sanjoy");
var promise2 = "sanjoy";
var promise3 = new Promise(function (resolve, reject) {
  setTimeout(resolve, 100, 'foo');
});

promiseAllV2([promise1, promise2, promise3])
  .then(values => { console.log(values) })
  .catch(error => { console.log(error) });
```
Example 2
```
var promise1 = Promise.resolve("sanjoy");
var promise2 = "sanjoy";
var promise3 = new Promise(function (resolve, reject) {
  setTimeout(resolve, 100, 'foo');
});
var promise4 = Promise.reject("sanjoy");

promiseAllV2([promise1, promise2, promise3, promise4])
  .then(values => { console.log(values) })
  .catch(error => { console.log(error) });
```
2. a. console.log(console.log("sanjoy"));
   b. console.log(console.log(20));
3. How to download an image if image position is in viewport.
4. difference between async and defer, and how parsing happens if file loaded in both the way.
Read [this article](https://flaviocopes.com/javascript-async-defer/) and make an example
5. difference between HTTP1 and HTTP2
6. Difference between preload and prefetch



