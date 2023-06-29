# Aim

The aim of CEREI is to calculate:
1.  The energy bill with a given tariff structure (e.g., NSP81/NSP82/NSP83)
2.  Price Efficiency Index (PEI)
3.  Potential savings from comparison of business-as-usual bill with the bill calculated with a given tariff structure (e.g., NSP81/NSP82/NSP83)
4.  Life-cycle cost assessment

# Building CEREI from source code

Building CEREI from source code requires technical knowledge of developing java applications. The following describes the method used to build the version on the tool on the repository, although other methods can be used.

1.  Download the source code from the repository.
2.  Compile the code.
3.  Create a .jar file.
4.  Optional - Create a java run-time environment that contains the java base and desktop modules as a minimum. The repository has a
    functional jre in the sub-directory `smalljre`.
5.  Optional - Use Launch4j (or similar) to create a Windows executable that references the small jre. The repository has a launch4j configuration file (at dist/energyCalculator3.xml) that can be edited and used with launch4j.
6.  Optional - Create a .zip archive that contains the Windows executable and two sub-directories:
    -   **smalljre** (or as configured in the launch4j configuration file) - that contains the java run-time environment.
    -   **help** - that contains html help instructions. This directory must contain `EnergyCalculator.htm` as the initial entry point into the help instructions.

# Tool Installation

## Installation on systems with jdk 18, openjdk 18 or later installed
Download CEREI.jar from the repository. CEREI.jar has been tested with openjdk 18, 19 and 20. The jar file can be run from a terminal/command window using the command:

`java -jar CEREI.jar`

It is also possible to run CEREI by clicking on CEREI.jar by changing the configuration of your device. Follow the relevant instructions
provided by the manufacturer of your device and/or operating system.

Note that CEREI was developed using jdk 18 and has been tested with openjdk19 and openjdk 20.

## Installation of jdk or openjdk

Install jdk 20 (or later) from this [link](https://www.oracle.com/au/java/technologies/downloads) or openjdk 20 (or later) from this [link] (https://openjdk.org/projects/jdk/), taking note and complying with the licence conditions and instructions associated with jdk or openjdk as appropriate.

You may need administrative or superuser (root) privileges to install jdk or openjdk.

Run CEREI as described in Subsection [3.1](#withJDK) above.

## Installation of standalone CEREI (Windows only)

Download the CEREI.zip file from the repository. Extract all the files and subdirectories to a known location. Double-click on CEREI.exe to run the tool. You do not need administrative privileges to install and run CEREI using this method.

# Tool Interface and Operation {#section:tool_interface_operation}

The interface for CEREI is presented in Figure[1](#fig:tool_interface){reference-type="ref"reference="fig:tool_interface"}.

CEREI can be operated in two simple steps:

-   **Step 1:** Click on each button, within the [red]{style="color: red"} highlighted box in Figure[1](#fig:tool_interface){reference-type="ref" reference="fig:tool_interface"}, and select the relevant input file.

-   **Step 2:** Click "[Calculate]{style="color: blue"}". This is highlighted by the [blue]{style="color: blue"} font button in Figure[1](#fig:tool_interface){reference-type="ref" reference="fig:tool_interface"}. This will generate the output(s) in the relevant tab(s) and produce a pop-up, stating "*Calculation Complete. Results in relevant tabs*".

The user needs to click on the "[Reset Input Files]{style="color: red"}" button in Figure [1](#fig:tool_interface){reference-type="ref" reference="fig:tool_interface"} to reset all input files.

If any individual file(s) needs to be replaced, then only the relevant button(s) (within the [red]{style="color: red"} highlighted box in Figure [1](#fig:tool_interface){reference-type="ref" reference="fig:tool_interface"}) needs to be clicked to select the new
file.

CEREI generates four outputs, highlighted by the
[green]{style="color: green"} box as shown in Figure
[1](#fig:tool_interface){reference-type="ref"
reference="fig:tool_interface"}. Each of these outputs is discussed in
detail in Section [6](#section:output){reference-type="ref"
reference="section:output"}. To generate the output(s), the tool allows
for seven user inputs, which are highlighted by the red box, as
illustrated in Figure [1](#fig:tool_interface){reference-type="ref"
reference="fig:tool_interface"}. Each of these inputs are discussed in
detail in Section [5](#section:input){reference-type="ref"
reference="section:input"}.

The functionalities of CEREI are explained in Section
[7](#section:functionalities){reference-type="ref"
reference="section:functionalities"}.

[CEREI tool interface.]{#fig:tool_interface .image .placeholder
original-image-src="Images/CERI_Interface_Marked.png"
original-image-title="fig:" width="80%"}

# Input {#section:input}

CEREI requires 7 structured input files, which must be in the CSV format. CEREI is developed following data resolution of 30 minutes.

To test CEREI, sample input files are provided. The user can also test CEREI with their industry-specific data. For such cases, blank templates are provided. [Instructions on how to fill up each of the input file(s) with the necessary data is provided within the file(s)]{style="color: red"}.

*[For CEREI to operate as designed, it is important that the data format, provided in the template, is followed.]{style="color: red"}*

## Input 1: Network Tariff {#subsection:input1_network_tariff}

The network tariff defines the tariff structure, the network tariff parameters and the configuration of the meters. The tariff structures covered by CEREI are as follows: NSP81, NSP82, or NSP83.

[The model requires data for 1 complete year]{style="color: red"}. The
list of network parameters, including unit and time resolution, is
listed in Table [1](#tab:network_tariff_parameters){reference-type="ref"
reference="tab:network_tariff_parameters"}.

::: {#tab:network_tariff_parameters}
+----------------------------------+----------------------------------+
| **Category**                     | **Parameter (Unit, Resolution)** |
+:=================================+:=================================+
| Tariff structure and meter       | 1.  Tariff Name                  |
| configuration                    |                                  |
|                                  | 2.  Peak, Shoulder, and Off-peak |
|                                  |     Periods                      |
|                                  |                                  |
|                                  | 3.  Meter Configuration          |
+----------------------------------+----------------------------------+
| Energy charges                   | 1.  Loss Ratio - Spot Price      |
|                                  |     (c/kWh, monthly)             |
|                                  |                                  |
|                                  | 2.  Loss Ratio - Feed-in Tariff  |
|                                  |     (c/kWh, monthly)             |
|                                  |                                  |
|                                  | 3.  Service and Admin Charge     |
|                                  |     (\$/Day, monthly)            |
+----------------------------------+----------------------------------+
| Network charges                  | 1.  Standing Charge (\$/Yr,      |
|                                  |     monthly)                     |
|                                  |                                  |
|                                  | 2.  Peak Rate (c/kWh, monthly)   |
|                                  |                                  |
|                                  | 3.  Shoulder Rate (c/kWh,        |
|                                  |     monthly)                     |
|                                  |                                  |
|                                  | 4.  Off-peak Rate (c/kWh,        |
|                                  |     monthly)                     |
|                                  |                                  |
|                                  | 5.  Demand Critical Peak Rate    |
|                                  |     (\$/kVA/Mth, monthly)        |
|                                  |                                  |
|                                  | 6.  Demand Critical Peak (kVA,   |
|                                  |     monthly)                     |
|                                  |                                  |
|                                  | 7.  Demand Capacity Rate         |
|                                  |     (\$/kVA/Mth, monthly)        |
|                                  |                                  |
|                                  | 8.  Demand Capacity (kVA,        |
|                                  |     monthly)                     |
+----------------------------------+----------------------------------+
| Market charges                   | 1.  Victorian Energy Efficient   |
|                                  |     Target (VEET) Charge (c/kWh, |
|                                  |     monthly)                     |
|                                  |                                  |
|                                  | 2.  VEET Loss Ratio (c/kWh,      |
|                                  |     monthly)                     |
|                                  |                                  |
|                                  | 3.  Small-scale Renewable Energy |
|                                  |     Scheme (SRES) Charge (c/kWh, |
|                                  |     monthly)                     |
|                                  |                                  |
|                                  | 4.  SRES Loss Ratio (c/kWh,      |
|                                  |     monthly)                     |
|                                  |                                  |
|                                  | 5.  Large-scale Renewable Energy |
|                                  |     Target (LRET) Charge (c/kWh, |
|                                  |     monthly)                     |
|                                  |                                  |
|                                  | 6.  LRET Loss Ratio (c/kWh,      |
|                                  |     monthly)                     |
|                                  |                                  |
|                                  | 7.  Australian Energy Market     |
|                                  |     Operator (AEMO) Pool and     |
|                                  |     Reliability and Emergency    |
|                                  |     Reserve Trader (RERT) Charge |
|                                  |     (GST Exempt) (c/kWh,         |
|                                  |     monthly)                     |
|                                  |                                  |
|                                  | 8.  AEMO and RERT Loss Ratio     |
|                                  |     (c/kWh, monthly)             |
|                                  |                                  |
|                                  | 9.  Ancillary Services (c/kWh,   |
|                                  |     monthly)                     |
|                                  |                                  |
|                                  | 10. Ancillary Services Loss      |
|                                  |     Ratio (c/kWh, monthly)       |
+----------------------------------+----------------------------------+
| Other charges                    | 1.  Meter Charge (\$/Yr,         |
|                                  |     monthly)                     |
|                                  |                                  |
|                                  | 2.  CT Compliance Testing Levey  |
|                                  |     (\$/Yr, monthly)             |
+----------------------------------+----------------------------------+

: Network tariff parameters
:::

The "Input 1 -- Network Tariff" file is broken down into three parts.

### Part 1: Definition of the Tariff Structure and Meter Configuration {#subsubsection:input1_part1}

This part defines the tariff structure and meter-specific information.
This is shown in Figure [2](#fig:input_1_part_1){reference-type="ref"
reference="fig:input_1_part_1"}.

[Part 1 of Input 1 - Network Tariff.]{#fig:input_1_part_1 .image
.placeholder original-image-src="Images/Input_1_part_1.png"
original-image-title="fig:" width="100%"}

Figure [2](#fig:input_1_part_1){reference-type="ref"
reference="fig:input_1_part_1"} contains the following items:

1.  Tariff Name - Please note that CEREI only facilitates tariffs having
    the same structure as NSP81, NSP82, or NSP83.

2.  Peak, shoulder and off-peak periods. If the tariff structure does
    not have shoulder period, then the row that shows shoulder period
    (Row 12 in Figure [2](#fig:input_1_part_1){reference-type="ref"
    reference="fig:input_1_part_1"}) should be empty.

3.  Meter configuration based on the four scenarios highlighted in Table
    [2](#tab:meter_config){reference-type="ref"
    reference="tab:meter_config"}.

    -   To simulate [Scenario 1]{.underline} (Table
        [2](#tab:meter_config){reference-type="ref"
        reference="tab:meter_config"}), the user need to make sure Row
        19 (Figure [2](#fig:input_1_part_1){reference-type="ref"
        reference="fig:input_1_part_1"}) is empty and the word
        \"Generation\" is not present.

    -   To simulate [Scenario 2]{.underline} (Table
        [2](#tab:meter_config){reference-type="ref"
        reference="tab:meter_config"}), the user should just include the
        word \"Generation\" in Row 19 (Figure
        [2](#fig:input_1_part_1){reference-type="ref"
        reference="fig:input_1_part_1"}) and leave the rest of the row
        blank. Since in Scenario 2, the generated energy on site is
        connected to its own meter, the user should indicate the
        National Meter Identification (NMI) number in Input 4 (Section
        [5.4](#subsection:input4_energy_generated){reference-type="ref"
        reference="subsection:input4_energy_generated"}).

    -   To simulate [Scenario 3]{.underline} (Table
        [2](#tab:meter_config){reference-type="ref"
        reference="tab:meter_config"}), the user should just include the
        word \"Generation\" in Row 19 (Figure
        [2](#fig:input_1_part_1){reference-type="ref"
        reference="fig:input_1_part_1"}) and leave the rest of the row
        blank. Since in Scenario 3, the generated on-site energy is
        connected to an existing on-site meter, the user should state
        the NMI number of the existing meter in Input 4 (Section
        [5.4](#subsection:input4_energy_generated){reference-type="ref"
        reference="subsection:input4_energy_generated"}).

    -   To simulate [Scenario 4]{.underline} (Table
        [2](#tab:meter_config){reference-type="ref"
        reference="tab:meter_config"}), the user should include the word
        \"Distributed\" followed by \"Generation\" in Row 19 (Figure
        [2](#fig:input_1_part_1){reference-type="ref"
        reference="fig:input_1_part_1"}). Within Scenario 4, there are
        three different meter selection options:

        -   The energy generated can be distributed among the existing
            meters based on the priority order provided by the user. In
            this case, following the words \"Generation\" and
            \"Distributed\" in Row 19 (Figure
            [2](#fig:input_1_part_1){reference-type="ref"
            reference="fig:input_1_part_1"}), the user should list the
            NMIs in the descending order of priority.

        -   The energy generated can be distributed among existing meters according to the order in which they are listed in Input 2 (Section [5.2](#subsection:input2_energy_usage){reference-type="ref"
            reference="subsection:input2_energy_usage"}). In this case,
            the user need to leave the row blank following the words
            \"Generation\" and \"Distributed\" in Row 19 (Figure
            [2](#fig:input_1_part_1){reference-type="ref"
            reference="fig:input_1_part_1"}). The user must also ensure
            Input 6 (Section
            [5.6](#subsection:input6_BAU_Bill){reference-type="ref"
            reference="subsection:input6_BAU_Bill"}) is not provided to
            CEREI.

        -   The energy generated can be distributed among the existing
            meters based on the priority list created by the highest to
            lowest annual cost of the meter provided in Input 6. In this
            case, the user need to leave the row blank following the
            words \"Generation\" and \"Distributed\" in Row 19 (Figure
            [2](#fig:input_1_part_1){reference-type="ref"
            reference="fig:input_1_part_1"}). The user [must
            ensure]{.underline} Input 6 is provided to CEREI.

### Part 2: Definition of tariff and network charges {#subsubsection:input1_part2}

This part defines the tariff and network charges that are applicable for
all NMIs for an entire year (12 months). This is shown in Figure
[3](#fig:input_1_part_2){reference-type="ref"
reference="fig:input_1_part_2"}.

[Part 2 of Input 1 - Network Tariff.]{#fig:input_1_part_2 .image
.placeholder original-image-src="Images/Input_1_part_2.png"
original-image-title="fig:" width="100%"}

Figure [3](#fig:input_1_part_2){reference-type="ref"
reference="fig:input_1_part_2"} contains the following items:

1.  Service and Admin Charge (\$/Day, monthly) (Column B)

2.  Standing Charge (\$/Yr, monthly) (Column C)

3.  Demand Capacity Rate (\$/kVA/Mth, monthly) (Column D)

4.  Demand Critical Peak Rate (\$/kVA/Mth, monthly) (Column E)

5.  VEET Charge (c/kWh, monthly) (Column F)

6.  VEET Loss Ratio (c/kWh, monthly) (Column G)

7.  SRES Charge (c/kWh, monthly) (Column H)

8.  SRES Loss Ratio (c/kWh, monthly) (Column I)

9.  LRET Charge (c/kWh, monthly) (Column J)

10. LRET Loss Ratio (c/kWh, monthly) (Column K)

11. AEMO Pool and RERT Charge (GST Exempt) (c/kWh, monthly) (Column L)

12. AEMO and RERT Loss Ratio (c/kWh, monthly) (Column M)

13. Ancillary Services (c/kWh, monthly) (Column N)

14. Ancillary Services Loss Ratio (c/kWh, monthly) (Column O)

15. Meter Charge (\$/Yr, monthly) (Column P)

16. CT Compliance Testing Levey (\$/Yr, monthly) (Column Q)

17. Peak Rate (c/kWh, monthly) (Column R)

18. Shoulder Rate (c/kWh, monthly) (Column S) - if the given tariff
    structure does not have any shoulder rate, then values of this
    column should be set to 0

19. Off-peak Rate (c/kWh, monthly) (Column T)

### Part 3: Definition of the Meter-Specific Parameters {#subsubsection:input1_part3}

This part defines the monthly meter-specific parameters for an entire
year (12 months) for each meter. An extract from one single meter is
shown in Figure [4](#fig:input_1_part_3){reference-type="ref"
reference="fig:input_1_part_3"}.

[Part 3 of Input 1 - Network Tariff.]{#fig:input_1_part_3 .image
.placeholder original-image-src="Images/Input_1_part_3.png"
original-image-title="fig:" width="100%"}

Against each meter number, the NMI number is provided, along with the
following parameter information:

1.  Loss Ratio - Spot Price (c/kWh, monthly) (Column B)

2.  Loss Ratio - Feed-in Tariff (c/kWh, monthly) (Column C)

3.  Demand Critical Peak (kVA, monthly) (Column D)

4.  Demand Capacity (kVA, monthly) (Column E)

An unlimited number of meters can be listed. Meter information, as shown
in Figure [4](#fig:input_1_part_3){reference-type="ref"
reference="fig:input_1_part_3"}, simply needs to be replicated below
sequentially.

*[Information relation to all the meters listed in the Input 2 (Section
[5.1](#subsection:input1_network_tariff){reference-type="ref"
reference="subsection:input1_network_tariff"}) and Input 4 (Section
[5.4](#subsection:input4_energy_generated){reference-type="ref"
reference="subsection:input4_energy_generated"}) files must be provided
in this Input 1 file.]{style="color: red"}*

## Input 2: Energy Usage {#subsection:input2_energy_usage}

Input 2 provides the energy usage data, in kWh, from the grid, per
meter. The data resolution is 30 minutes. For multiple meters, each
meter's energy usage needs to be placed in separate column, the NMI
number as the column heading. An extract from a sample energy usage file
is shown in Figure [5](#fig:input_2_energy_usage){reference-type="ref"
reference="fig:input_2_energy_usage"}.

[Input 2 - Energy usage.]{#fig:input_2_energy_usage .image .placeholder
original-image-src="Images/Input_2.png" original-image-title="fig:"
width="100%"}

*[Please note that the NMI number should match the NMIs listed in Input
1 (Section [5.1](#subsection:input1_network_tariff){reference-type="ref"
reference="subsection:input1_network_tariff"}).]{style="color: red"}*

## Input 3: Energy Cost {#subsection:input3_energy_cost}

The input provides the price data for the spot market in \$/kWh. In this
study, Australian Energy Market Operator (AEMO) spot market price data
were used. The data resolution is 30 minutes. An extract from a sample
energy cost file is shown in Figure
[6](#fig:input_3_energy_cost){reference-type="ref"
reference="fig:input_3_energy_cost"}.

[Input 3 - Energy cost.]{#fig:input_3_energy_cost .image .placeholder
original-image-src="Images/Input_3.png" original-image-title="fig:"
width="50%"}

## Input 4: Energy Generated {#subsection:input4_energy_generated}

The input provides the on-site energy generation data in kWh. The data
resolution is 30 minutes. Taking into account the different scenarios in
Table [2](#tab:meter_config){reference-type="ref"
reference="tab:meter_config"},

1.  **Scenario 2** - If the energy generated on site is connected to its
    own separate meter different from the ones listed in Input 2
    (Section [5.2](#subsection:input2_energy_usage){reference-type="ref"
    reference="subsection:input2_energy_usage"}), then the specific
    meter name should be provided as the column heading. In this example
    (Figure [7](#fig:input_4_energy_generated){reference-type="ref"
    reference="fig:input_4_energy_generated"}), it is called "Virtual
    NMI".

2.  **Scenario 3** - If the generated energy on site is connected to any
    existing meter listed in Input 2 (Section
    [5.2](#subsection:input2_energy_usage){reference-type="ref"
    reference="subsection:input2_energy_usage"}), then the same NMI
    should be provided as column heading.

3.  **Scenario 4** - If the generated energy on site is distributed
    among existing meters listed in Input 2 (Section
    [5.2](#subsection:input2_energy_usage){reference-type="ref"
    reference="subsection:input2_energy_usage"}), then the heading of
    the column becomes irrelevant. This should be clearly stated in
    Input 1 (Section
    [5.1.1](#subsubsection:input1_part1){reference-type="ref"
    reference="subsubsection:input1_part1"} when defining the meter
    configuration.

[Input 4 - Energy generated.]{#fig:input_4_energy_generated .image
.placeholder original-image-src="Images/Input_4.png"
original-image-title="fig:" width="50%"}

## Input 5: Feed-in Tariff {#subsection:input5_feed_in_tariff}

The input provides the data on the input tariff rate in \$/kWh. The data
resolution is 30 minutes. An extract of a sample energy cost file is
shown in Figure [8](#fig:input_5_feed_in_tariff){reference-type="ref"
reference="fig:input_5_feed_in_tariff"}.

[Input 5 - Feed-in tariff.]{#fig:input_5_feed_in_tariff .image
.placeholder original-image-src="Images/Input_5.png"
original-image-title="fig:" width="50%"}

## Input 6: Business-as-Usual Bill {#subsection:input6_BAU_Bill}

The input provides the summary of the reference energy bill (business as
usual bill) for an entire year considering all meters listed in Input 2
(Section [5.2](#subsection:input2_energy_usage){reference-type="ref"
reference="subsection:input2_energy_usage"}). This file is the basis of
which all economic parameters would be calculated. An extract of a
sample energy cost file is shown in Figure
[9](#fig:input_6_BAU_bill){reference-type="ref"
reference="fig:input_6_BAU_bill"}.

[Input 6 - Business-as-Usual Bill.]{#fig:input_6_BAU_bill .image
.placeholder original-image-src="Images/Input_6.png"
original-image-title="fig:" width="80%"}

## Input 7: Life-cycle Cost Parameters {#subsection:input7_lcc}

The input provides all component details and the associated essential
economic parameters necessary for life-cycle cost assessment. There are
two categories of information provided in the file.

-   Category 1: The default parameters that apply to all components.
    These parameters are listed below.

    1.  Lifetime

    2.  Real discount rate (%)

    3.  General inflation rate (%)

    4.  Degradation rate (%)

    A sample extract is shown in Figure
    [10](#fig:input_7_part_1_default){reference-type="ref"
    reference="fig:input_7_part_1_default"}.

-   Category 2: Component-specific parameters. These parameters are
    listed below.

    1.  Component name - It is a mandatory parameter.

    2.  Cost code - It is an optional parameter. It can be a specific
        string to match accounting cost codes - defaults to the next
        number in sequence.

    3.  Number of units - It is an optional parameter. The default value
        is 1.

    4.  Capital cost (\$) - It is an optional parameter.

    5.  Installation cost (\$) - It is an optional parameter.

    6.  Fixed operation and maintenance (O&M) cost (\$) - It is an
        optional parameter.

    7.  Replacement cost (\$) - It is an optional parameter and requires
        a supplementary parameter - replacement frequency.

    8.  Future cost (\$) - It is an optional parameter and requires a
        supplementary parameter - future frequency.

    9.  Discount rate (%) - It is an optional parameter. If nothing is
        mentioned against each parameter, CEREI defaults to the default
        discount rate of Category 1 (Figure
        [10](#fig:input_7_part_1_default){reference-type="ref"
        reference="fig:input_7_part_1_default"}).

    10. Inflation rate (%) - It is an optional parameter. If nothing is
        mentioned against each parameter, CEREI will default to the
        default inflation rate of Category 1 (Figure
        [10](#fig:input_7_part_1_default){reference-type="ref"
        reference="fig:input_7_part_1_default"}).

    [Note that unlimited number of components can be listed, one after
    the other. Each component must be followed by an empty
    row.]{style="color: blue"}

    *[Although each of the listed cost is an optional parameter,
    however, against each of the defined component, at least one of
    Capital Cost, Installation Cost, Fixed O&M Cost, Replacement Cost,
    and / or Future Cost [must be]{.underline}
    defined.]{style="color: red"}*

    A sample extract is shown in Figure
    [11](#fig:input_7_part_2_component_specific){reference-type="ref"
    reference="fig:input_7_part_2_component_specific"}.

[Default parameters within Input 7 - Life-cycle Cost
Parameters.]{#fig:input_7_part_1_default .image .placeholder
original-image-src="Images/Input_7_Part_1.png"
original-image-title="fig:" width="70%"}

[Component specific parameters within Input 7 - Life-cycle Cost
Parameters.]{#fig:input_7_part_2_component_specific .image .placeholder
original-image-src="Images/Input_7_Part_2.png"
original-image-title="fig:" width="100%"}

# Output {#section:output}

CEREI produces four outputs (See Figure
[1](#fig:tool_interface){reference-type="ref"
reference="fig:tool_interface"}). The outputs can be generated
separately from CEREI based on the inputs provided by the user. Figure
[12](#fig:choice_of_inputs){reference-type="ref"
reference="fig:choice_of_inputs"} illustrates the inputs required to
calculate each output.

[Necessary inputs needed to produce the required
output(s).]{#fig:choice_of_inputs .image .placeholder
original-image-src="Images/Choice of Inputs.jpg"
original-image-title="fig:" width="80%"}

Each of the four are briefly discussed below.

## Output 1: Energy Bill {#subsection:output1_energy_bill}

Output 1 provides the detailed and annual summary of the energy bill in
the 'Energy Bill' tab in the CEREI interface (Figure
[1](#fig:tool_interface){reference-type="ref"
reference="fig:tool_interface"}).

[The positive \$ values indicate cost, while the negative \$ values
indicate credit]{style="color: blue"}.

Inputs required to generate Output 1 can be found in Figure
[12](#fig:choice_of_inputs){reference-type="ref"
reference="fig:choice_of_inputs"}.

A sample annual summary energy bill is shown in Figure
[13](#fig:out_1_summary){reference-type="ref"
reference="fig:out_1_summary"}. This annual summary can be exported and
saved as a CSV file by clicking the 'Save Cost Summary' button in Figure
[13](#fig:out_1_summary){reference-type="ref"
reference="fig:out_1_summary"}.

[A sample annual summary energy bill as part of Output 1 (Energy
Cost).]{#fig:out_1_summary .image .placeholder
original-image-src="Images/CERI_Output_1_Summary_Case_Study_15.png"
original-image-title="fig:" width="85%"}

The detailed monthly energy bill can also be exported and saved as a CSV
file by clicking the \"Save Energy Bill - Detail\" button in Figure
[13](#fig:out_1_summary){reference-type="ref"
reference="fig:out_1_summary"}. A sample extract of the detailed January
energy bill for NMI1 is presented in Figure
[14](#fig:out_1_detailed){reference-type="ref"
reference="fig:out_1_detailed"}.

[A sample extract of the monthly detailed energy bill for NMI1 - as part
of Output 1 (Energy Cost).]{#fig:out_1_detailed .image .placeholder
original-image-src="Images/Output 1 Details.png"
original-image-title="fig:" width="80%"}

## Output 2: Price Efficiency Index (PEI) {#subsection:output2_pei}

Output 2 provides the annual summary of the Price Efficiency Index (PEI)
in the 'Price Efficiency Index (PEI)' tab in the CEREI interface (Figure
[1](#fig:tool_interface){reference-type="ref"
reference="fig:tool_interface"}).

Inputs required to generate Output 2 can be found in Figure
[12](#fig:choice_of_inputs){reference-type="ref"
reference="fig:choice_of_inputs"}.

A sample annual summary PEI is shown in Figure
[15](#fig:out_2_pei){reference-type="ref" reference="fig:out_2_pei"}.
This summary of results can be exported and saved as a CSV file by
clicking the \"Save Price Efficiency Index (PEI) - Summary\" button in
Figure [15](#fig:out_2_pei){reference-type="ref"
reference="fig:out_2_pei"}.

[A sample Output 2 - Price Efficiency Index (PEI).]{#fig:out_2_pei
.image .placeholder
original-image-src="Images/CERI_Output_2_Summary_Case_Study_15.png"
original-image-title="fig:" width="80%"}

## Output 3: Potential Saving {#subsection:output3_saving}

Output 3 provides annual summary of the potential savings by comparing
the summary annual energy bill from Output 1 (Section
[6.1](#subsection:output1_energy_bill){reference-type="ref"
reference="subsection:output1_energy_bill"}) with the user-provided
business-as-usual bill in Input 6 (Section
[5.6](#subsection:input6_BAU_Bill){reference-type="ref"
reference="subsection:input6_BAU_Bill"}). The summary is displayed under
the 'Potential Saving' tab on the CEREI interface (Figure
[1](#fig:tool_interface){reference-type="ref"
reference="fig:tool_interface"}).

[The positive \$ values indicate cost, while the negative \$ values
indicate credit]{style="color: blue"}.

Inputs required to generate Output 3 can be found in Figure
[12](#fig:choice_of_inputs){reference-type="ref"
reference="fig:choice_of_inputs"}.

A sample annual summary of potential savings is shown in Figure
[13](#fig:out_1_summary){reference-type="ref"
reference="fig:out_1_summary"}. This result can be exported and saved as
a CSV file by clicking the \"Save Potential Saving - Summary\" button in
Figure [16](#fig:out_3_sav){reference-type="ref"
reference="fig:out_3_sav"}.

[A sample Output 3 - Potential Savings.]{#fig:out_3_sav .image
.placeholder
original-image-src="Images/CERI_Output_3_Summary_Case_Study_15.png"
original-image-title="fig:" width="90%"}

## Output 4: Life-cycle Cost Assessment {#subsection:output4_lcca}

Output 4 provides the detailed and annual life-cycle cost assessment
under the 'Lifecycle Cost Assessment' tab in the CEREI interface (Figure
[1](#fig:tool_interface){reference-type="ref"
reference="fig:tool_interface"}).

[The negative \$ values indicate cost, while the positive \$ values
indicate revenue]{style="color: blue"}.

Inputs required to generate Output 4 can be found in Figure
[12](#fig:choice_of_inputs){reference-type="ref"
reference="fig:choice_of_inputs"}.

A summary of the life cycle cost assessment sample is shown in Figure
[17](#fig:out_4_summary){reference-type="ref"
reference="fig:out_4_summary"}. This annual summary can be exported and
saved as CSV file by clicking the "Save Life-cycle Cost Assessment -
'Summary' button in Figure [17](#fig:out_4_summary){reference-type="ref"
reference="fig:out_4_summary"}. The detailed life-cycle assessment
results (see Figure [18](#fig:out_4_details){reference-type="ref"
reference="fig:out_4_details"}) can also be exported and saved by
clicking on the \"Save Life-Cycle Cost Assessment - Detail\" button as
shown in Figure [17](#fig:out_4_summary){reference-type="ref"
reference="fig:out_4_summary"}.

[A sample Output 4 - Life-cycle cost analysis
summary.]{#fig:out_4_summary .image .placeholder
original-image-src="Images/CERI_Output_4_Summary_Case_Study_15.png"
original-image-title="fig:" width="90%"}

[A sample Output 4 - Life-cycle cost analysis
details.]{#fig:out_4_details .image .placeholder
original-image-src="Images/Output 4 Details.png"
original-image-title="fig:" width="90%"}

# Functionalities {#section:functionalities}

The tariffs considered in for the development of CEREI are: (i) Tariff
G1 (e.g., NSP81); and (ii) Tariff G2 (e.g., NSP82 and NSP83), which are
structured as follows:

Tariff G1:

:   The components within this tariff structure are:

    -   Standing charge (\$/year)

    -   Peak rate (c/kWh) is considered between 7am to 11pm, Monday to
        Friday

    -   Off-peak rate (c/kWh) is considered at all other times

    -   Capacity (\$/KVA/year)

    -   Critical peak demand (\$/KVA/year)

Tariff G2:

:   The components within this tariff structure are:

    -   Standing charge (\$/year)

    -   Peak rate (c/kWh) is considered between 7am to 10am and 4pm to
        11pm, Monday to Friday

    -   Shoulder rate (c/kWh) is considered between 10am to 4pm, Monday
        to Friday

    -   Off-peak rate (c/kWh) is considered at all other times

    -   Capacity (\$/KVA/year)

    -   Critical peak demand (\$/KVA/year)

The calculation of the outputs can vary widely depending on the
interconnection of the meters and the existence of the renewable energy
generation on site. CEREI has been developed on the basis of four
scenarios considering both the presence and the absence of renewable
energy generation on site. These scenarios are described in the
following and are graphically presented in Table
[2](#tab:meter_config){reference-type="ref"
reference="tab:meter_config"}.

Scenario 1:

:   There is no on-site generation. In this scenario, the user can use
    the tool to calculate and analyse the monthly, quarterly, and annual
    energy costs based on the new nominated tariff structure.

Scenario 2:

:   There is on-site generation, but the energy produced is not consumed
    on-site. In this scenario, the user can consider that the
    distributed energy resource (DER) is connected to the grid through
    its own meter. In this case, all the energy generated by the DER
    will be exported to the grid on the basis of the feed-in tariff
    rate.

Scenario 3:

:   There is an on-site generation, and it is connected to one existing
    meter. In this scenario, the generated energy can be consumed by the
    loads connected to the selected meter only and the remaining energy
    will be exported to the grid based on the feed-in tariff rate.

Scenario 4:

:   There is on-site generation and it is distributed among the existing
    meters. In this scenario, the energy generated will be consumed by
    the selected meters and the remaining energy will be exported to the
    grid based on the feed-in tariff rate. The selection of the meters
    should be specified by the user in the Input 1 file. Accordingly,
    there are three different meter selection options as follows:

    -   The energy generated is distributed among the existing meters
        based on the priority order provided by the user (user allocated
        on percentage).

    -   If Input 6 is provided, the energy generated is automatically
        distributed among existing meters based on the priority created
        by the highest to lowest annual cost of the meter from Input 6.

    -   Otherwise, the energy generated is distributed among the
        existing meters automatically based on the priority obtained
        from the order of the meters' appearance in Input 2.

::: {#tab:meter_config}
  **Scenario**                                                         **Meter Connection**
  -------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------
  Scenario 1 - No generation                                           [image]{.image .placeholder original-image-src="Images/Scenario 1.png" original-image-title="" width="55%"}
  Scenario 2 - On-site generation connected to a separate meter        [image]{.image .placeholder original-image-src="Images/Scenario 2.png" original-image-title="" width="55%"}
  Scenario 3 - On-site generation connected with one existing meter    [image]{.image .placeholder original-image-src="Images/Scenario 3.png" original-image-title="" width="55%"}
  Scenario 4 - On-site generation connected with all existing meters   [image]{.image .placeholder original-image-src="Images/Scenario 4.png" original-image-title="" width="55%"}

  : Meter connection
:::

# Case Studies {#section:case_studies}

To test CEREI, 15 case studies have been designed simulating all
possible real world scenarios (see Table
[2](#tab:meter_config){reference-type="ref"
reference="tab:meter_config"}) the tool can be used for. The list of the
developed 15 case studies are summarised in Table
[3](#tab:case_studies){reference-type="ref"
reference="tab:case_studies"}. The sample input files for all the case
studies in Table [3](#tab:case_studies){reference-type="ref"
reference="tab:case_studies"} and blank input file templates are
available with CEREI.

::: {#tab:case_studies}
  **Case Study**   **Scenario**   **Outputs Generated**
  ---------------- -------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Case Study 1     Scenario 1     Output 1 (New Energy Bill) and Output 2 (Price Efficiency Index (PEI)) - [not considering on-site renewable energy generation]{style="color: red"}.
  Case Study 2     Scenario 2     Output 1 (New Energy Bill) and Output 2 (Price Efficiency Index (PEI)) - [considering on-site renewable energy generation]{style="color: orange"}. [The energy generated on-site is connected to a Virtual NMI. There is no load connected to the Virtual NMI]{style="color: violet"}.
  Case Study 3     Scenario 3     Output 1 (New Energy Bill) and Output 2 (Price Efficiency Index (PEI)) - [considering on-site renewable energy generation]{style="color: orange"}. [The energy generated on-site is connected to one existing meter]{style="color: violet"}.
  Case Study 4     Scenario 4     Output 1 (New Energy Bill) and Output 2 (Price Efficiency Index (PEI)) - [considering on-site renewable energy generation]{style="color: orange"}. [The energy generated on-site is connected to all the existing meters (energy generated is distributed among the existing meters by the user supplied priority ranking of the meters via Input 1 (Network Tariff))]{style="color: violet"}.
  Case Study 5     Scenario 4     Output 1 (New Energy Bill) and Output 2 (Price Efficiency Index (PEI)) - [considering on-site renewable energy generation]{style="color: orange"}. [The energy generated on-site is connected to all the existing meters (energy generated is distributed among the existing meters by the priority raking of meters obtained from the order of their listing in Input 2 (Energy Usage))]{style="color: violet"}.
  Case Study 6     Scenario 1     Output 1 (New Energy Bill), Output 2 (Price Efficiency Index (PEI)), and Output 3 (Savings in Energy Bill) - [not considering on-site renewable energy generation]{style="color: red"}.
  Case Study 7     Scenario 2     Output 1 (New Energy Bill), Output 2 (Price Efficiency Index (PEI)), and Output 3 (Savings in Energy Bill) - [considering on-site renewable energy generation]{style="color: orange"}. [The energy generated on-site is connected to a Virtual NMI. There is no load connected to the Virtual NMI]{style="color: violet"}.
  Case Study 8     Scenario 3     Output 1 (New Energy Bill), Output 2 (Price Efficiency Index (PEI)), and Output 3 (Savings in Energy Bill) - [considering on-site renewable energy generation]{style="color: orange"}. [The energy generated on-site is connected to one existing meter]{style="color: violet"}.
  Case Study 9     Scenario 4     Output 1 (New Energy Bill), Output 2 (Price Efficiency Index (PEI)), and Output 3 (Savings in Energy Bill) - [considering on-site renewable energy generation]{style="color: orange"}. [The energy generated on-site is connected to all the existing meters (energy generated is distributed among the existing meters by the user supplied priority ranking of the meters via Input 1 (Network Tariff))]{style="color: violet"}.
  Case Study 10    Scenario 4     Output 1 (New Energy Bill), Output 2 (Price Efficiency Index (PEI)), and Output 3 (Savings in Energy Bill) - [considering on-site renewable energy generation]{style="color: orange"}. [The energy generated on-site is connected to all the existing meters (energy generated is distributed among the existing meters by the priority raking of meters obtained from highest to lowest annual energy cost obtained from Input 6 (Business as Usual))]{style="color: violet"}.
  Case Study 11    Scenario 1     Output 1 (New Energy Bill), Output 2 (Price Efficiency Index (PEI)), Output 3 (Savings in Energy Bill), and Output 4 (Life-cycle Cost Analysis) - [not considering on-site renewable energy generation]{style="color: red"}.
  Case Study 12    Scenario 2     Output 1 (New Energy Bill), Output 2 (Price Efficiency Index (PEI)), Output 3 (Savings in Energy Bill), and Output 4 (Life-cycle Cost Analysis) - [considering on-site renewable energy generation]{style="color: orange"}. [The energy generated on-site is connected to a Virtual NMI. There is no load connected to the Virtual NMI]{style="color: violet"}.
  Case Study 13    Scenario 3     Output 1 (New Energy Bill), Output 2 (Price Efficiency Index (PEI)), Output 3 (Savings in Energy Bill), and Output 4 (Life-cycle Cost Analysis) - [considering on-site renewable energy generation]{style="color: orange"}. [The energy generated on-site is connected to one existing meter]{style="color: violet"}.
  Case Study 14    Scenario 4     Output 1 (New Energy Bill), Output 2 (Price Efficiency Index (PEI)), Output 3 (Savings in Energy Bill), and Output 4 (Life-cycle Cost Analysis) - [considering on-site renewable energy generation]{style="color: orange"}. [The energy generated on-site is connected to all the existing meters (energy generated is distributed among the existing meters by the user supplied priority ranking of the meters via Input 1 (Network Tariff))]{style="color: violet"}.
  Case Study 15    Scenario 4     Output 1 (New Energy Bill), Output 2 (Price Efficiency Index (PEI)), Output 3 (Savings in Energy Bill), and Output 4 (Life-cycle Cost Analysis) - [considering on-site renewable energy generation]{style="color: orange"}. [The energy generated on-site is connected to all the existing meters (energy generated is distributed among the existing meters by the priority raking of meters obtained from highest to lowest annual energy cost obtained from Input 6 (Business as Usual))]{style="color: violet"}.

  : Case studies
:::
