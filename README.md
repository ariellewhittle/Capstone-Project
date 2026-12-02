# Capstone-Project

# U.S. Maternal Mortality Disparities Dashboard

This capstone project will build an interactive dashboard to explore U.S. maternal mortality rates from 2018 through 2024. The dashboard will show trends for non-Hispanic Black, Hispanic, and non-Hispanic Asian women, compare each group’s rate with the non-Hispanic White rate for the same year, and show the national rate for context.

The project is in the proposal phase. The dataset, proposal, and diagrams are included in this repository. The dashboard and API are planned for the development phase.

## Team Roles

Team Member | Responsibilities |

Arielle Whittle | Prepare and validate the data with Python and Pandas, set up Google Cloud Storage and SQLite, build the FastAPI endpoints, and write backend tests. 
Asaya Weston | Build the Streamlit dashboard, charts, filters, and CSV download. Set up GitHub Actions and test that the dashboard starts successfully. 

Both team members will design the system architecture and agree on how the dashboard will request data from the API.

## Project Milestones

| Phase | Deliverables |

Planning | Confirm the dataset and project requirements. Complete the proposal, technical specifications, and diagrams. |
Development | Load and validate 35 records, build the three API endpoints, and create three interactive dashboard views. |
Final Testing | Connect the dashboard to the API. Verify the charts, filters, rate comparisons, and CSV download. Run automated tests through GitHub Actions. 

## Repository Structure

| Folder | Contents |

| [docs/](docs/) | [Capstone proposal](docs/capstone_proposal.md), [technical specifications](docs/technical_specifications.md), and [peer review folder](docs/peer-reviews/) |
| [diagrams/](diagrams/) | [System architecture](diagrams/system-architecture.png) and [data flow diagram](diagrams/data-flow.png) |
| [data/](data/) | [Maternal mortality dataset, 2018–2024](data/maternal_mortality_2018_2024.csv) |
| [src/](src/) | Placeholder for future application code |

## Phase 1 Setup

1. On GitHub, select **Code** and copy the repository’s HTTPS URL.
2. Run `git clone YOUR_REPOSITORY_URL`, replacing `YOUR_REPOSITORY_URL` with the URL you copied.
3. Open the project folder and review the files in `docs/`, `diagrams/`, and `data/`.

No Python packages are required to review the Phase 1 files.

## Data Source

The dataset contains 35 national observations covering seven years, four demographic groups, and the U.S. total. Each record includes the year, group, number of live births, number of maternal deaths, and the published maternal mortality rate per 100,000 live births.

[CDC National Center for Health Statistics — Maternal Mortality Rates in the United States, 2024](https://www.cdc.gov/nchs/data/hestat/hestat113.htm)
