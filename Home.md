Welcome to the cleanarchitecture-unidirectional wiki!

This project is meant to demonstrate an implementation of the CLEAN architecture on Android. It uses unidirectional data flow to make state management easy and error-prone. The project is built upon a firebase backend, so the first thing you'll want to do is to read the [Setup](https://github.com/sztomek/cleanarchitecture-unidirectional/wiki/Setup) page.

I've used Retrofit to communicate with the firebase database via REST. RxJava2 + RxAndroid provide reactive stream operations. Dagger2 is responsible to inject dependencies to where they are needed.