It takes a multi-step approach to construct economic input-output (IO) tables in the form of two-region, state of interest (**SoI**) and rest of the United States (**RoUS**), at the level of summary resolution as defined by the [U.S. Bureau of Economic Analysis](https://www.bea.gov/industry/input-output-accounts-data).

The following table lists the 6 steps needed to generate two-region IO tables. Each step is a prerequisite for the next step. To generate data in each step, manually trigger the designation workflow in [GitHub Actions](https://github.com/USEPA/stateior/actions).

| Step | Data Group | Data Set | Script (in `/data-raw`) | GitHub Actions Workflow |
| :--: | ---------- | -------- | ----------------------- | ----------------------- |
| 1    | Raw Data <sup>1</sup> | BEA data <sup>2</sup>, Census data <sup>3</sup>, EIA data <sup>4</sup>, FAF data <sup>5</sup>, USASpending data <sup>6</sup> | [BEAData.R](https://github.com/USEPA/stateior/blob/dev/data-raw/BEAData.R), [CensusData.R](https://github.com/USEPA/stateior/blob/dev/data-raw/CensusData.R), [EIAData.R](https://github.com/USEPA/stateior/blob/dev/data-raw/EIAData.R), [FAFData.R](https://github.com/USEPA/stateior/blob/dev/data-raw/FAFData.R), [USASpendingData.R](https://github.com/USEPA/stateior/blob/dev/data-raw/USASpendingData.R) | [save-raw-data.yaml](https://github.com/USEPA/stateior/blob/dev/.github/workflows/save-raw-data.yaml) |
| 2    | Intermediate Data for State Supply Model | State-US Value Added Ratio, Alternative State Commodity Output Ratio | [StateSupplyIntermediateData.R](https://github.com/USEPA/stateior/blob/dev/data-raw/StateSupplyIntermediateData.R) | [save-state-supply-intermediate-data.yaml](https://github.com/USEPA/stateior/blob/dev/.github/workflows/save-state-supply-intermediate-data.yaml) |
| 3    | State Supply Model Data | State Make table | [StateSupplyModel.R](https://github.com/USEPA/stateior/blob/dev/data-raw/StateSupplyModel.R) | [save-state-supply-model-data.yaml](https://github.com/USEPA/stateior/blob/dev/.github/workflows/save-state-supply-model-data.yaml) |
| 4    | Intermediate Data for State Use Model | State Gross Value Added | [StateUseIntermediateData.R](https://github.com/USEPA/stateior/blob/dev/data-raw/StateUseIntermediateData.R) | [save-state-use-intermediate-data.yaml](https://github.com/USEPA/stateior/blob/dev/.github/workflows/save-state-use-intermediate-data.yaml) |
| 5    | State Use Model Data | State Use and Domestic Use tables, Industry and Commodity Output | [StateUseModel.R](https://github.com/USEPA/stateior/blob/dev/data-raw/StateUseModel.R) | [save-state-use-model-data.yaml](https://github.com/USEPA/stateior/blob/dev/.github/workflows/save-state-use-model-data.yaml) |
| 6    | Two-Region Model Data | Two-Region Make, Use, Domestic Use, and Domestic Use with trade tables, Industry and Commodity Output, Value Added | [TwoRegionModel.R](https://github.com/USEPA/stateior/blob/dev/data-raw/TwoRegionModel.R) | [save-two-region-model-data.yaml](https://github.com/USEPA/stateior/blob/dev/.github/workflows/save-two-region-model-data.yaml) |

<sup>1</sup> The BEA employment data is generated and saved by executing the [BEAData_wAPI.R](https://github.com/USEPA/stateior/blob/dev/data-raw/BEAData_wAPI.R) script instead of running the workflow to avoid the HTTP Error 429.

<sup>2</sup> BEA data includes State Employment Compensation, GOS, GVA, PCE, Tax, Government Consumption and Investment.

<sup>3</sup> Census data includes State & Local Government Expenditure, State Trade.

<sup>4</sup> EIA data includes State Electricity Consumption and Trade.

<sup>5</sup> FAF data includes State Commodity Flow.

<sup>6</sup> USASpending data includes Federal Government Expenditure.