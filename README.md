# The Price of Exchangeability in Prediction Set Size

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/iid-exchangeable-prediction-set-size.html) | [DOI](https://doi.org/10.5281/zenodo.25678306)

How much smaller can prediction sets be under independent sampling than under exchangeability alone?

The paper compares optimal expected set sizes at a fixed reference distribution, requiring marginal coverage for every law in each sampling model. With n calibration examples and a regular inverse-density boundary, both validity requirements have the same leading excess cost over the population optimum, of order 1/n. A gap at the coverage quantile changes the comparison: the exchangeable excess has order 1/√n, while the independent and identically distributed excess has order 1/√(n log n). The analysis gives sharp constants, a binary coverage threshold for zero excess and a procedure using a learned score under uniform accuracy conditions.

Keywords: conformal prediction, exchangeability, prediction set size, marginal coverage, distribution-free inference, calibration

[Supplementary material](supplement.zip)
