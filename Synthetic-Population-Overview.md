Our model explicitly represents people and places. For example, we often simulate using a synthetic population for the state of Florida including:
* 20.6 million people
* 11.2 million households
* 2.3 million workplaces
* 7.6 thousand schools
* 3.8 thousand long-term care facilities
* 300 health facilities (e.g., hospitals)

## Human Synthetic Population
The human synthetic population for this ABM is assumed to have a constant size and age structure in order to reduce computational complexity. Individuals have fixed age, gender, and household assignment.
Within the ABM's daily simulation cycle, humans move between their designated home, a daytime location (either a workplace or a school), and "extracurricular" locations (other locations that people visit periodically every day as patrons).
