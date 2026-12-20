# Solstice Terminal Pradyun Kalagara

Monte Carlo simulation platform for modeling uncertainty and probabilistic outcomes across any domain.

Main methods: Bayesian inference, MCMC sampling, and hypothesis testing, with 3D model visualization built with physics-based entropy. 

Paper Citations:  

Weather: ensembles, uncertainty, and verification (14)
    
    1. Lorenz, E. N. (1963). Deterministic nonperiodic flow. Journal of the Atmospheric Sciences, 20(2), 130-141. https://doi.org/10.1175/1520-0469(1963)020<0130:DNF>2.0.CO;2
   
    2. Leith, C. E. (1974). Theoretical skill of Monte Carlo forecasts. Monthly Weather Review, 102(6), 409-418. https://doi.org/10.1175/1520-0493(1974)102<0409:TSOMCF>2.0.CO;2
   
    3. Toth, Z., & Kalnay, E. (1993). Ensemble forecasting at NMC: The generation of perturbations. Bulletin of the American Meteorological Society, 74(12), 2317-2330. https://doi.org/10.1175/1520-0477(1993)074<2317:EFANTG>2.0.CO;2
  
    4. Evensen, G. (1994). Sequential data assimilation with a nonlinear quasi-geostrophic model using Monte Carlo methods to forecast error statistics. Journal of Geophysical Research, 99(C5), 10143-10162. https://doi.org/10.1029/94JC00572
  
    5. Brier, G. W. (1950). Verification of forecasts expressed in terms of probability. Monthly Weather Review, 78(1), 1-3. https://doi.org/10.1175/1520-0493(1950)078<0001:VOFEIT>2.0.CO;2
 
    6. Murphy, A. H. (1993). What is a good forecast? An essay on the nature of goodness in weather forecasting. Weather and Forecasting, 8(2), 281-293. https://doi.org/10.1175/1520-0434(1993)008<0281:WIAGFA>2.0.CO;2
  
    7. Gneiting, T., & Raftery, A. E. (2007). Strictly proper scoring rules, prediction, and estimation. Journal of the American Statistical Association, 102(477), 359-378. https://doi.org/10.1198/016214506000001437
  
    8. Gneiting, T., Balabdaoui, F., & Raftery, A. E. (2007). Probabilistic forecasts, calibration and sharpness. Journal of the Royal Statistical Society: Series B, 69(2), 243-268. https://doi.org/10.1111/j.1467-9868.2007.00587.x
 
    9. Hamill, T. M. (2001). Interpretation of rank histograms for verifying ensemble forecasts. Monthly Weather Review, 129(3), 550-560. https://doi.org/10.1175/1520-0493(2001)129<0550:IORHFV>2.0.CO;2
 
    10. Hersbach, H. (2000). Decomposition of the continuous ranked probability score for ensemble prediction systems. Weather and Forecasting, 15(5), 559-570. https://doi.org/10.1175/1520-0434(2000)015<0559:DOTCRP>2.0.CO;2
  
    11. Raftery, A. E., Gneiting, T., Balabdaoui, F., & Polakowski, M. (2005). Using Bayesian model averaging to calibrate forecast ensembles. Monthly Weather Review, 133(5), 1155-1174. https://doi.org/10.1175/MWR2906.1
   
    12. Gneiting, T., Raftery, A. E., Westveld, A. H., & Goldman, T. (2005). Calibrated probabilistic forecasting using ensemble model output statistics and minimum CRPS estimation. Monthly Weather Review, 133(5), 1098-1118. https://doi.org/10.1175/MWR2904.1
  
    13. Palmer, T. N. (2000). Predicting uncertainty in forecasts of weather and climate. Reports on Progress in Physics, 63(2), 71-116. https://doi.org/10.1088/0034-4885/63/2/201
  
    14. Bauer, P., Thorpe, A., & Brunet, G. (2015). The quiet revolution of numerical weather prediction. Nature, 525, 47-55. https://doi.org/10.1038/nature14956

Machine-learning weather models (3)
  
    15. Lam, R., et al. (2023). Learning skillful medium-range global weather forecasting. Science, 382(6677), 1416-1421. https://doi.org/10.1126/science.adi2336
  
    16. Bi, K., et al. (2023). Accurate medium-range global weather forecasting with 3D neural networks. Nature, 619, 533-538. https://doi.org/10.1038/s41586-023-06185-3
  
    17. Price, I., et al. (2025). Probabilistic weather forecasting with machine learning. Nature, 637(8044), 84-90. https://doi.org/10.1038/s41586-024-08252-9

Bridges from forecasting to finance (3)
   
    18. Diebold, F. X., Gunther, T. A., & Tay, A. S. (1998). Evaluating density forecasts with applications to financial risk management. International Economic Review, 39(4), 863-883. https://doi.org/10.2307/2527342
   
    19. Gneiting, T., & Katzfuss, M. (2014). Probabilistic forecasting. Annual Review of Statistics and Its Application, 1, 125-151. https://doi.org/10.1146/annurev-statistics-062713-085831
  
    20. Bailey, D. H., & López de Prado, M. (2014). The Deflated Sharpe Ratio: Correcting for selection bias, backtest overfitting, and non-normality. Journal of Portfolio Management, 40(5), 94-107. https://doi.org/10.3905/jpm.2014.40.5.094

Physics and chemistry foundations of the sampling math (4)
  
    21. Metropolis, N., Rosenbluth, A. W., Rosenbluth, M. N., Teller, A. H., & Teller, E. (1953). Equation of state calculations by fast computing machines. Journal of Chemical Physics, 21(6), 1087-1092. https://doi.org/10.1063/1.1699114
  
    22. Hastings, W. K. (1970). Monte Carlo sampling methods using Markov chains and their applications. Biometrika, 57(1), 97-109. https://doi.org/10.1093/biomet/57.1.97
  
    23. Duane, S., Kennedy, A. D., Pendleton, B. J., & Roweth, D. (1987). Hybrid Monte Carlo. Physics Letters B, 195(2), 216-222. https://doi.org/10.1016/0370-2693(87)91197-X
  
    24. Jaynes, E. T. (1957). Information theory and statistical mechanics. Physical Review, 106(4), 620-630. https://doi.org/10.1103/PhysRev.106.620

## Structure

```
solstice-terminal/
├── README.md
├── requirements.txt
├── backend/
│   └── app.py              # Flask server (all computation server-side)
├── frontend/
│   ├── index.html           # Landing page
│   ├── login.html           # Login form (posts to server, SHA-256 hashed)
│   └── terminal.html        # Terminal UI (calls API endpoints, no local computation)
├── engine/
│   └── src/
│       ├── mc/              # Monte Carlo engine
│       │   ├── gbm.py       # Geometric Brownian Motion (stock/crypto simulation)
│       │   ├── sampler.py   # MCMC, importance sampling
│       │   ├── cards.py     # Deck simulation, poker probabilities
│       │   └── sports.py    # Poisson match outcomes, Elo ratings
│       └── prob/            # Probability & statistics
│           ├── bayes.py     # Beta-Bernoulli conjugate Bayesian updating
│           ├── hypothesis.py # Probabilistic/Deflated Sharpe Ratio
│           ├── calibration.py # Brier score, reliability diagrams
│           └── distributions.py # Normal fitting, KDE, mixture models
└── templates/               # HTML templates for Flask
    ├── index.html
    ├── login.html
    └── terminal.html

Uses

Currently, I have expanded the terminal to test and predict:

- Climate: Weather patterns, temperature changes, and rainfall probabilities.
- Economics & Finance: Market trends, portfolio risk, and possible economic outcomes.
- Sports & Games: Game outcomes, player performance, and win probabilities.
- Mathematics: Hypothesis testing, probability distributions, and how changing inputs affect results.
- Model Training: Training and testing predictive models to improve their accuracy.

All computation runs in Python.
