# Impact of Behavioral Nudges on Recycling Rates in the Bronx

This repository contains the full analysis, simulations, and documentation for a randomized controlled experiment evaluating whether behavioral nudges can increase household recycling rates in Bronx Districts 7 and 9. The study tests two nudges: weekly SMS and email reminders, and school-based environmental education programs. All simulation work, statistical testing, and power analysis were implemented in R using the Simitation and pwr packages.

## Project Overview

New York City’s recycling rate remains well below national benchmarks, particularly in the Bronx. This project evaluates whether targeted interventions can shift behavior at the household level. The study design includes two parallel randomized controlled trials: weekly reminders on proper recycling practices, and partnerships with local schools delivering recycling education to students and families. Both interventions were evaluated over a three-month period using barcoded waste collection bags to track recycling percentages per household.

## Research Questions

1. Do weekly reminders increase the average percentage of recyclables collected per household compared to no reminders?  
2. Does participation in a school recycling awareness program increase the average percentage of recyclables collected compared to no participation?  

## Methods

Study design elements include randomized samples of 760 households for reminders and 430 households for school programs, baseline recycling measurement, weekly data collection using barcoded trash bags, Monte Carlo simulations to estimate power and effect distributions, and one-sided t-tests to evaluate directional hypotheses. All simulated treatment effects are based on DSNY’s baseline recycling rate of 17 percent.

## Repository Structure

data/ (optional datasets)  
scripts/ RD Simulation Fin.Rmd (full R simulation and analysis code)  
figures/ (plots, if generated)  
README.md  

## Key Findings

Weekly reminders produce a simulated improvement of approximately 1.04 lbs of recyclables per household per week. School education programs produce an improvement of approximately 1.39 lbs per household per week. Achieved power for detecting treatment effects is 81.8 percent for reminders and 82.8 percent for education programs, with low false positive rates across both experiments. These results suggest that behavioral nudges can meaningfully influence recycling participation in dense urban neighborhoods.

## How to Run the Code

Install required R packages (simitation, pwr, data.table, knitr), open the RD Simulation Fin.Rmd file, and knit to HTML or PDF to reproduce all simulations, statistical tests, and tables.

## Dependencies

R, simitation, pwr, data.table, knitr

## Contact

For questions or clarifications about this project, please reach out via the repository or LinkedIn.
