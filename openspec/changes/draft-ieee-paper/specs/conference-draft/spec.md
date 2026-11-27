## ADDED Requirements

### Requirement: Traceable investigation example
The draft SHALL show the result of applying the project event rule to complete and incomplete hourly observations.

#### Scenario: Four consecutive positive residuals
- **WHEN** each observation is 180 kWh, the reference is 120 kWh and the threshold is 30 kWh
- **THEN** the constructed example reports one event totaling 240 kWh above baseline

#### Scenario: Third observation missing
- **WHEN** hour three of the example is missing
- **THEN** the reported deviations are 120 and 60 kWh in separate events

### Requirement: Reviewable conference submission
The submission SHALL preserve the project authorship, distinguish planned evaluation from observations, and provide the paper and specification for review.

#### Scenario: Reviewer inspects the manuscript and project links
- **WHEN** the reviewer opens the Overleaf manuscript and GitHub specification
- **THEN** the IEEE draft identifies all four authors, the 8/2/2-week evaluation and the three reporting conditions
- **AND** the repository records how MCP informed the draft
