# Experiment 2: Software Requirements Specification

**Case study:** ATM System

**Aim:** Write the SRS for the ATM.

## Actors
Customer, Bank server, Technician.

## Functional requirements
| ID | Requirement |
|---|---|
| FR1 | Read the card and verify the PIN with the bank |
| FR2 | Block the card after 3 wrong PIN attempts |
| FR3 | Show the account balance |
| FR4 | Withdraw cash in multiples of 100, up to 20000 per transaction |
| FR5 | Deposit cash |
| FR6 | Change the PIN |
| FR7 | Print a receipt on request |
| FR8 | A technician can refill cash |

## Non-functional requirements
| ID | Requirement |
|---|---|
| NFR1 | PIN is encrypted and never displayed or stored as plain text |
| NFR2 | A failed transaction must not change the balance |
| NFR3 | A transaction completes within 10 seconds |
| NFR4 | Session ends after 30 seconds of no input |
