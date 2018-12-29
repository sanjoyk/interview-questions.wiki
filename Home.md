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
5. difference between HTTP1 and HTTP2:

a. HTTP/2 is binary, instead of textual.

b. It is fully multiplexed, sending multiple requests in parallel over a single TCP connection.

c. It uses header compression HPACK to reduce overhead.

d. It allows servers to “push” responses proactively into client caches instead of waiting for a new request for each resource

e. It uses the new ALPN extension which allows for faster-encrypted connections since the application protocol is determined during the initial connection.

f. It reduces additional round trip times (RTT), making your website load faster without any optimization.

g. Domain sharding and asset concatenation is no longer needed with HTTP/2.

and read [deference between http1 and http2](https://medium.com/@factoryhr/http-2-the-difference-between-http-1-1-benefits-and-how-to-use-it-38094fa0e95b)

6. Difference between preload and prefetch



