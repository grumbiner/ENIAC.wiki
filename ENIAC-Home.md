Welcome to the ENIAC wiki!

The ENIAC Numerical Weather Prediction model and challenge

Challenge1 is for building codes that implement the first successful Numerical Weather Prediction model -- (Charney, Fjørtoft and Von Neumann, 1950) [[https://onlinelibrary.wiley.com/doi/abs/10.1111/j.2153-3490.1950.tb00336.x]]. Fortran 77, Fortran 90, and C are already in place. There is also a reference result and a program to check differences between your run and the Fortran 77 standard results. It's also the case that the answers are unlikely to match exactly. The boundary conditions are unconditionally unstable, blowing up after approximately 2.5 days, and the model is very subject to the butterfly effect, so that even minor changes in numerics (compiler settings, languages, ...) produce observable differences in the results within the first day.

For historic views, see 
* Platzman, 1979 [[The ENIAC Computations of 1950 -- Gateway to Numerical Weather Prediction | https://journals.ametsoc.org/view/journals/bams/60/4/1520-0477_1979_060_0302_tecotn_2_0_co_2.xml]]  
* Lynch, 2008 [[The ENIAC Forecasts: A Re-creation | https://journals.ametsoc.org/view/journals/bams/89/1/bams-89-1-45.xml ]]

Challenge2 is for the more substantial ****challenge -- writing the best model that takes only 10, or 1000, or 1 million, ... times as much compute as ENIAC. As a very rough ballpark estimate, you have easily 30 million times the computing power of the ENIAC, on one processor. The original calculation required almost 24 hours to carry out a 24 hour forecast (about 86,400 seconds). On one processor on my desk, it's about 86 milliseconds for 3 days, for something like 3 million times the speed.

On Model Evaluation and initialization:
* [Teweles and Wobus 1954](https://journals.ametsoc.org/doi/abs/10.1175/1520-0477-35.10.455) S1 Skill Score
* [Bolin 1956](https://www.tandfonline.com/doi/abs/10.3402/tellusa.v8i1.8941) Barotropic Model, Balance Equation
* [Shuman 1957 i](https://journals.ametsoc.org/doi/abs/10.1175/1520-0493(1957)085%3C0329:NMIWPI%3E2.0.CO%3B2) part 1 Balance Equation
* [Shuman 1957 ii](ftp://ftp.library.noaa.gov/docs.lib/htdocs/rescue/mwr/085/mwr-085-11-0357.pdf) part 2 Smoothing and Filtering
* [Cressman 1958](https://pdfs.semanticscholar.org/4b6b/5cff6127a1fc83aa6d5f4a56004f631fcc23.pdf) Divergence and Very Long Atmospheric Waves
* [Cressman 1959](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.479.4795&rep=rep1&type=pdf) Objective Analysis

