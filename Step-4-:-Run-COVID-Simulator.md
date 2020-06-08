NOTE: Please check the Setup page before running these steps.

1. Run `covid_simulator.py` file
2. The output files of the simulator will be produced at `simulator_output` (for CSV output) and `covid_plot` (for the graph) directory
* 2.1. `simulator_output/simulations_after_adjust_at_<date>.csv` is the output after adjust the government intervention to stop after a certain date.
* 2.2. `simulator_output/simulations_before_adjust_at_<date>.csv` is the output before adjust the government intervention to stop after a certain date. The government intervention is active throughout the time of the simulation.
* 2.3. `simulator_output/simulations_compare<date>.csv` is the output to compare the number of simulated positive, removed, susceptible population before and after the government intervention adjustment.
* 2.4. `covid_plot/covid_plot_compare_<location_name>_<date>.csv` is the output graph that compare the effect (difference of after-before adjustment) of each location.
