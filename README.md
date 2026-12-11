# housing_ABM_simulator
Housing ABM Simulator - real interest rate, mortgage loans and house prices
Overview
The Agent-Based Housing Market Simulator (ABM) translates decade-long empirical housing research, econometric models, and microeconomic foundations into an interactive web tool and Python simulation framework.It adopts a 4-Dimensional Strategy (Teaching, Research, Advocacy, Application):
    Teaching: Empowers students to visually explore how macroeconomic shocks emerge as market trends.
    Research: Provides open-source Python (Mesa) code for Monte Carlo experiments and parameter calibration.
    Advocacy: Demystifies conventional myths like "supply-shortage narrative" using empirical data.
    Application: Assists property agents, financial analysts, and practitioners in forecasting market turning points.
Core Theoretical Framework
    Real Interest Rate Hypothesis: Property valuation ($V_i$) depends on the real discount rate r_{real} = i - pi + RP. Negative real interest rates reduce the user cost of housing, surging buyer valuations.
    Demand-Side Credit Expansion & Jericho Predictive Model: Mortgage surges are driven by buyer borrowing demand under low real rates, not bank supply rationing. The annual change in new mortgage originations (M_demand) leads house price indices (HPI) by 2 to 6 months.
    Supply Dynamics with Construction Lag: High property prices stimulate construction in the short term (Price -> Supply). 
    Upon delivery (tau approx 18 months), increased inventory dampens rental yields and deflates price bubbles.
Getting Started
Live Demo: Visit the deployed GitHub Pages App.Local Web App: Download index.html and open it in any web browser.Python (Mesa) Script:pip install mesa matplotlib pandas numpy
python abm_simulator.py
Citation & AttributionIf you use this simulator or codebase in your academic research or teaching materials, please cite:
Yiu, C.Y. (2026). Agent-Based Housing Market Simulator: Real Interest Rate Theory & Mortgage Lead Models.Developed with the assistance of AI Workbench for Educational & Empirical Research.
