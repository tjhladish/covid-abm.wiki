To avoid the complexity of modeling all three vaccines currently in use in the United States, we instead choose to simulate a hypothetical vaccine that represents a generalization of both mRNA vaccines used in the U.S.: Pfizer/BioNTech's COMIRNATY (BNT162b2) and Moderna/NIAID's Spikevax (mRNA-1273). Our simulated mRNA vaccine is parameterized using the aggregated efficacy values from Phase III trials and other published literature (***CITE***).

| *VE* Parameter    | Dose 1 Estimate | Dose 2 Estimate | Details                                                          |
| :---------------: | :-------------: | :-------------: | :--------------------------------------------------------------: |
| *VE<sub>S</sub>*  | 0.40            | 0.80            | Vaccine efficacy against susceptibility                          |
| *VE<sub>P</sub>*  | 0.67            | 0.75            | Vaccine efficacy against pathology (given infection)             |
| *VE<sub>SP</sub>* | 0.80            | 0.95            | Vaccine efficacy against pathology (not conditioned)             |
| *VE<sub>H</sub>*  | 0.90            | 1.0             | Vaccine efficacy against severe outcomes (e.g., hospitalization) |
| *VE<sub>I</sub>*  | 0.90            | 1.0             | Vaccine efficacy against infectiousness                          |

The simulated rollout of vaccines mimics that of the state of Florida. This includes the timing of when vaccines became available, the approximate number of doses administered daily, and the changing eligibility over time.

The immunity generated from the vaccine is assumed to be static over time; however, we do represent changes to vaccine effectiveness in the presence of SARS-CoV-2 VOCs. (***TODO: ADD VALUES AND CITE***)