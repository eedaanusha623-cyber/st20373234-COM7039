## Project Repository

**GitHub Repository:** [CMP7001 Measles Discrete-Event Simulation](https://github.com/eedaanusha623-cyber/COM7039)

# CMP7001 -- Measles Discrete-Event Simulation

A Java-based discrete-event simulation of measles transmission across
seven Welsh health boards. The project models disease progression,
probabilistic rash detection, case isolation and catch-up vaccination.
It provides command-line and Swing graphical interfaces for running and
comparing simulations.

> **Academic project:** Results are model-based outputs under stated
> assumptions. They are not official public-health forecasts or medical
> advice.

## Student details

- **Student name:** Eeda Anusha
- **Student ID:** St20373234
- **Student name:** Nishitha eluri
- **Student ID:** St20367773

## Project overview

The application uses a reusable discrete-event simulation kernel,
separated from the measles-specific domain model. CSV inputs are loaded
and validated before simulations are run. The system supports repeated
stochastic runs and intervention comparisons across seven Welsh health
boards.

## Main features

-   Discrete-event simulation with a simulation clock and event queue.
-   Five disease states and scheduled disease transitions.
-   CSV input loading and validation.
-   Probabilistic rash detection and isolation of detected rash cases
    when enabled.
-   Catch-up vaccination with configurable coverage and effectiveness.
-   Configurable run count, random seed and transmission probability.
-   Command-line interface (CLI) and Swing GUI.
-   GUI views for summaries, epidemic curves, age distributions and
    board comparisons.
-   Automated JUnit tests and saved experiment evidence.

## Architecture

  -----------------------------------------------------------------------
  Package / area                      Responsibility
  ----------------------------------- -----------------------------------
  `sim.kernel`                        Generic event simulation: `Clock`,
                                      `Event`, `EventQueue`,
                                      `EventScheduler`, `Simulation`,
                                      observers and outcomes.

  `measles.data`                      CSV loading, validation and
                                      simulation input data.

  `measles.model`                     People, populations, disease
                                      states, immunity and contact
                                      information.

  `measles.intervention`              Case-isolation and catch-up
                                      vaccination strategies.

  `measles.engine`                    Measles simulation configuration,
                                      concrete events, execution and
                                      statistics.

  `ui.cli`                            Command-line entry point and
                                      console reporting.

  `ui.gui`                            Swing graphical interface and
                                      result views.
  -----------------------------------------------------------------------

The generic kernel does not contain measles-specific rules. The measles
domain supplies the concrete event and model behaviour.

## Disease model

The five disease states are:

1.  `SUSCEPTIBLE`
2.  `EXPOSED`
3.  `INFECTIOUS_PRERASH`
4.  `INFECTIOUS_RASH`
5.  `RECOVERED`

Implemented assumptions:

-   Exposed period: 10 days.
-   Infectious pre-rash period: 4 days.
-   Infectious rash period before recovery: 4 days.
-   Rash detection probability: 60%.
-   Maximum simulation duration: 365 days.
-   Outbreak threshold: attack rate of at least 5% of the initial
    susceptible population.

Isolation applies to detected rash cases when the isolation intervention
is enabled. Since detection is probabilistic, not every rash case is
necessarily detected or isolated.

## Requirements

-   Windows PowerShell for the supplied `build-and-run.ps1` script.
-   Java Development Kit (JDK) installed and available on `PATH`.
-   Required input CSV files in the project's `data` directory.

The project was exercised in a Java 21 environment. If using another JDK
version, check compatibility with the source and build script.

## Build, test and run

Run commands from the project root (the directory containing
`build-and-run.ps1`).

### Run automated tests

``` powershell
.\build-and-run.ps1 -Test
```

### Launch the GUI

``` powershell
.\build-and-run.ps1 -Gui
```

After compilation, the GUI can also be launched directly:

``` powershell
java -cp out uk.ac.cmp7001.sim.ui.gui.MeaslesGuiMain
```

## Example CLI commands

The direct Java commands below assume the project has already been
compiled into the `out` directory.

### Run one health board

``` powershell
java -cp out uk.ac.cmp7001.sim.ui.cli.CliMain --board "Swansea Bay UHB" --runs 100 --seed 1 --p 0.18 --set A
```

This selects Swansea Bay UHB, performs 100 replications, uses base seed
`1`, transmission probability `0.18` and effectiveness parameter set
`A`.

### Run all health boards

``` powershell
java -cp out uk.ac.cmp7001.sim.ui.cli.CliMain --all-boards --runs 100 --seed 1 --p 0.18 --set A
```

This runs the selected configuration across all seven boards. It does
**not** automatically execute all four intervention scenarios.

## Experiments and reported results

The final report compares four scenarios across seven health boards:

  Scenario    Case isolation   Catch-up vaccination
  ----------- ---------------- ----------------------
  Baseline    Off              Off
  Isolation   On               Off
  Catch-up    Off              On, 50% coverage
  Combined    On               On, 50% coverage

The consolidated experiment used 100 replications per board and
scenario: 2,800 runs in total. The main comparison used transmission
probability `p = 0.18`, base seed `1` and effectiveness parameter set
`A`.

Reported mean cases, averaged across the seven board-level means:

  Scenario      Mean cases
  ----------- ------------
  Baseline        15,471.8
  Isolation          620.9
  Catch-up         5,437.4
  Combined            30.4

Relative to baseline, mean cases were reduced by approximately 96.0%
with isolation, 64.9% with catch-up vaccination and 99.8% with the
combined intervention.

No combined-scenario run crossed the model's 5% outbreak threshold. This
does **not** mean transmission was eliminated: infections remained.
Also, 39 of the 700 combined-scenario runs reached the 365-day
simulation cap.

A separate Powys calibration experiment reported a realised
seed-infection measure of 14.62 under the fully susceptible
configuration. This counts direct infections attributed to the original
seed; it is not a conventional population-level estimate of R0.

Consult the accompanying report and saved experiment outputs for
detailed board-level results and interpretation. A fresh stochastic run
may produce different outcomes.

## Testing

The final report records seven automated test suites passing with zero
failures:

-   `KernelTest`
-   `DataLoaderTest`
-   `DiseaseStateAndPersonTest`
-   `ImmunityAndInterventionTest`
-   `SummaryStatisticsTest`
-   `SimulationChecksTest`
-   `IsolationDetectionTest`

Run the test command from the project root:

``` powershell
.\build-and-run.ps1 -Test
```

## Project structure

``` text
project-root/
├── README.md
├── build-and-run.ps1
├── data/                  # Required input CSV files
├── src/                   # Java application source
├── test/                  # Automated test source
└── results/               # Experiment outputs, logs and charts
```

Keep the actual package paths and source filenames unchanged when
publishing the project. If diagrams and supplementary documentation are
included, they can be placed in a clearly named `docs/` folder.

## Limitations

-   Results depend on the supplied population, vaccination/immunity and
    age-contact inputs.
-   People and contacts are represented using age bands, not detailed
    household or location-level networks.
-   Rash detection uses a fixed 60% probability; isolation depends on
    detection.
-   Outcomes depend on transmission probability, effectiveness set,
    intervention coverage, random seed and event rules.
-   One hundred replications per board/scenario provide repeated
    stochastic evidence, but more runs and uncertainty intervals would
    strengthen the analysis.
-   Runs reaching the 365-day cap need further investigation to
    determine whether transmission was still ongoing.
-   This is a comparative academic simulation, not an official forecast
    or public-health decision tool.

## Academic context

Developed for **CMP7001 -- Advanced Programming**, PRAC1. The
accompanying report documents the design, implementation, testing,
experimental methodology, results and limitations.
