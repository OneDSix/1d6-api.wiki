# Official SDKs

The API has two maintained SDKs;

- one for the Javascript ecosystem (Node.JS and Browsers specifically)
- and one for the JVM (Java, Kotlin, Scala, Groovy, etc.)

They are both used by 1D6 itself, the core game uses the JVM version, and the Website and Launcher use the Browser version.\
Both are very work in progress, currently only the JVM one actually works, but we're getting there.\
They're also licensed under AGPL-3.0; All contributions welcome.

## JavaScript/Typescript SDK

_[Located Here](https://github.com/OneDSix/1d6-api/tree/main/js)_

### Compiling
First make sure you have at least npm `>=10.7.X`, node `>=18.17.X`, and git `>=2.XX.X`,
Then run;

```
git clone https://github.com/OneDSix/1d6-api.git
cd ./1d6-api/js
npm i
npm run build
```

Lastly, grab the distributable from ./dist/bundle.*.js; either bundle.node.js or bundle.web.js.

### Examples
TODO

### Contributing
I recommend using [LiveServer](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) and opening [test.html](https://github.com/OneDSix/1d6-api/blob/main/js/test.html) in your browser, as this contains the SDK and will attempt to log in with a given username/password combo.
You can also use test.html as a starting point for anything you make, just link back here in the code.

## SDK for JVM Languages

_[Located Here](https://github.com/OneDSix/1d6-api/tree/main/jvm)_

### Installing

#### Jitpack

Add this line to your `build.gradle` file;
```groovy
implementation 'com.github.OneDSix:1d6-api:jvm:[VERSION]'
```
Check the `[VERSION]` to the newest one and you're done.

#### Compiling

TODO

### Examples

All examples are in at least Java, some examples are in Kotlin and Scala as well.

#### Logging in

<details><summary>Java</summary>

```java

```

</details>
<details><summary>Kotlin</summary>

```kotlin

```

</details>

### Contributing

TODO

## What if I dont want to use an SDK?

You could always use raw HTTP requests and save cookies in a file or the program itself.\
The REST API is explained [here](https://github.com/OneDSix/1d6-api/wiki/REST-API).