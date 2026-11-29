# Bayesplay

Bayesplay is a playground for learning how Bayes factors work. Choose a likelihood for your data, specify a prior for each of two models, and compare how well the models predicted what you observed. Changing a prior and repeating the comparison shows how that assumption affects the Bayes factor.

[Try the web app](https://bayesplay.colling.net.nz/) · [Work through an example in R](https://bayesplay.github.io/bayesplay/articles/basic.html)

## Repositories

| Repository | What it does |
| --- | --- |
| [bayesplay](https://github.com/bayesplay/bayesplay) | The R package for calculating Bayes factors for one-parameter models. It also provides functions to plot priors, likelihoods, model predictions, and posteriors. |
| [bayesplay-web](https://github.com/bayesplay/bayesplay-web) | The browser-based companion to the R package. Use it to specify models and calculate Bayes factors without writing code. |
| [bayesplay-rs](https://github.com/bayesplay/bayesplay-rs) | The Rust implementation of Bayesplay. It combines priors and likelihoods into models and computes posterior distributions and marginal likelihoods for model comparison. |
| [bayesplay-wasm](https://github.com/bayesplay/bayesplay-wasm) | WebAssembly bindings for the Rust library. They let JavaScript call the Rust routines to calculate Bayes factors and generate data for plots. |
| [bayesplay-js](https://github.com/bayesplay/bayesplay-js) | A TypeScript interface to `bayesplay-wasm`. It provides typed priors and likelihoods, a Bayes factor function, and plot data for JavaScript and TypeScript applications. |
