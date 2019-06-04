Welcome to the ENIAC wiki!

The ENIAC Numerical Weather Prediction model and challenge

Tag 1.x.x is for building codes that implement the first successful Numerical Weather Prediction model -- (Charney, Fjørtoft and Von Neumann, 1950) [[https://onlinelibrary.wiley.com/doi/abs/10.1111/j.2153-3490.1950.tb00336.x]]. Fortran 77, Fortran 90, and C are already in place. There is also a reference result and a program to check differences between your run and the Fortran 77 standard results. It's also the case that the answers are unlikely to match exactly. The boundary conditions are unconditionally unstable, blowing up after approximately 2.5 days, and the model is very subject to the butterfly effect, so that even minor changes in numerics (compiler settings, languages, ...) produce observable differences in the results within the first day.

Tag 2.x.x is for the challenge -- writing a model that is better than the ENIAC model without using any more computing power. As a very rough ballpark estimate, you have easily 30 million times the computing power of the ENIAC, on one processor. The original calculation required almost 24 hours to carry out a 24 hour forecast (about 86,400 seconds). On one processor on my desk, it's about 86 milliseconds for 3 days (ballpart 1 ms compute per 1 hour of simulated time).

* [Teweles and Wobus 1954](https://journals.ametsoc.org/doi/abs/10.1175/1520-0477-35.10.455) S1 Skill Score
* [Bolin 1956](https://www.tandfonline.com/doi/abs/10.3402/tellusa.v8i1.8941) Barotropic Model, Balance Equation
* [Shuman 1957 i](https://journals.ametsoc.org/doi/abs/10.1175/1520-0493(1957)085%3C0329:NMIWPI%3E2.0.CO%3B2) part 1 Balance Equation
* [Shuman 1957 ii](ftp://ftp.library.noaa.gov/docs.lib/htdocs/rescue/mwr/085/mwr-085-11-0357.pdf) part 2 Smoothing and Filtering
* [Cressman 1958](https://pdfs.semanticscholar.org/4b6b/5cff6127a1fc83aa6d5f4a56004f631fcc23.pdf) Divergence and Very Long Atmospheric Waves
* [Cressman 1959](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.479.4795&rep=rep1&type=pdf) Objective Analysis

