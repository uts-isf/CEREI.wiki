# Table of Contents
<!-- TOC generated with https://freelance-tech-writer.github.io/table-of-contents-generator/index.html -->
* [Aim](#aim)
* [Building CEREI from source code](#building-cerei-from-source-code)
   * [Tool Installation](#tool-installation)
       * [Installation on systems with jdk 18, openjdk 18 or later installed](#installation-on-systems-with-jdk-18-openjdk-18-or-later-installed)
       * [Installation of jdk or openjdk](#installation-of-jdk-or-openjdk)
       * [Installation of standalone CEREI (Windows only)](#installation-of-standalone-cerei-windows-only)
* [Tool Interface and Operation](#tool-interface-and-operation)
* [Inputs](#inputs)
   * [Input 1: Network Tariff](#input-1-network-tariff)
       * [Part 1: Definition of the Tariff Structure and Meter Configuration](#part-1-definition-of-the-tariff-structure-and-meter-configuration)
       * [Part 2: Definition of tariff and network charges](#part-2-definition-of-tariff-and-network-charges)
       * [Part 3: Definition of the Meter-Specific Parameters](#part-3-definition-of-the-meter-specific-parameters)
   * [Input 2: Energy Usage](#input-2-energy-usage)
   * [Input 3: Energy Cost](#input-3-energy-cost)
   * [Input 4: Energy Generated](#input-4-energy-generated)
   * [Input 5: Feed-in Tariff](#input-5-feed-in-tariff)
   * [Input 6: Business-as-Usual Bill](#input-6-business-as-usual-bill)
   * [Input 7: Life-cycle Cost Parameters](#input-7-life-cycle-cost-parameters)
* [Outputs](#outputs)
   * [Output 1: Energy Bill](#output-1-energy-bill)
   * [Output 2: Price Efficiency Index (PEI)](#output-2-price-efficiency-index-pei)
   * [Output 3: Potential Saving](#output-3-potential-saving)
   * [Output 4: Life-cycle Cost Assessment](#output-4-life-cycle-cost-assessment)
* [Functionalities](#functionalities)
* [Case Studies](#case-studies)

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
    functional jre `smalljre` in the sub-directory app/vi1.0/smalljre.
5.  Optional - Use Launch4j (or similar) to create a Windows executable that references the small jre. The repository has a launch4j configuration file (at ./tools/CEREI.xml) that can be edited and used with launch4j.
6.  Optional - Create a .zip archive that contains the Windows executable and two sub-directories:
    -   **smalljre** (or as configured in the launch4j configuration file) - that contains the java run-time environment.
    -   **help** - that contains html help instructions. This directory must contain `CEREI.htm` as the initial entry point into the help instructions.

## Tool Installation

### Installation on systems with jdk 18, openjdk 18 or later installed
Download CEREI.jar from the repository. CEREI.jar has been tested with openjdk 18, 19 and 20.  The jar file can be run from a terminal/command window using the command:

`java -jar CEREI.jar`

It is also possible to run CEREI by clicking on CEREI.jar by changing the configuration of your device. Follow the relevant instructions provided by the manufacturer of your device and/or operating system.

Note that CEREI was developed using jdk 18 and has been tested with openjdk19 and openjdk 20. 

### Installation of jdk or openjdk
Install jdk 20 (or later) from this [link](https://www.oracle.com/au/java/technologies/downloads) or openjdk 20 (or later) from [link](https://openjdk.org/projects/jdk/), taking note and complying with the licence conditions and instructions associated with jdk or openjdk as appropriate.

You may need administrative or superuser (root) privileges to install jdk or openjdk.
Run CEREI as described in Subsection **Installation on systems with jdk 18, openjdk 18 or later installed** above.

### Installation of standalone CEREI (Windows only)
Download the version folder from [app](https://github.com/uts-isf/CEREI/tree/main/app) folder, which is currently [v1.0](https://github.com/uts-isf/CEREI/tree/main/app/v1.0). Double-click on CEREI.exe to run the tool.
You do not need administrative privileges to install and run CEREI using this method.

# Tool Interface and Operation

The interface for CEREI is presented in the **Figure 1**.

<div align="center">

![CERI_Interface](https://github.com/uts-isf/CEREI/blob/main/supporting_docs/images/main_images/CERI_Interface.png)

**Figure 1. CEREI tool interface.**

</div>

CEREI can be operated in two simple steps as illustrated in **Figure 2**:
- **Step 1:** Click on each ***button***, within the ***red*** highlighted box in **Figure 2**, and select the relevant input file.
- **Step 2:** Click "*Calculate*". This is highlighted by the ***blue*** font button in **Figure 2**. This will generate the output(s) in the relevant tab(s) and produce a pop-up, stating “*Calculation Complete. Results in relevant tabs*”.

The user needs to click on the “*Reset Input Files*” button to reset all input files.

If any individual file(s) needs to be replaced, then only the relevant button(s) (within the ***red*** highlighted box in **Figure 2**) needs to be clicked to select the new file.

CEREI generates four outputs, highlighted by the ***green*** box. Therefore, to generate the output(s), the tool allows for seven user inputs, which are highlighted by the ***red*** box Each of these inputs and outputs is discussed in detail Section **Inputs** and Section **Outputs**, respectively. The functionalities of CEREI are explained in [Functionalities](#functionalities).

<div align="center">

![CERI_Interface_Marked](https://github.com/uts-isf/CEREI/blob/main/supporting_docs/images/main_images/CERI_Interface_Marked.png)

**Figure 2. CEREI tool operating steps.**
</div>

# Inputs

CEREI requires 7 structured input files, which must be in the CSV format. CEREI is developed following data resolution of 30 minutes.

To test CEREI, sample input files are provided. The user can also test CEREI with their industry-specific data. For such cases, blank templates are provided. ***Instructions on how to fill up each of the input file(s) with the necessary data is provided within the file(s)***.

***For CEREI to operate as designed, it is important that the data format, provided in the template, is followed***.

## Input 1: Network Tariff

The network tariff defines the tariff structure, the network tariff parameters and the configuration of the meters. The tariff structures covered by CEREI are as follows: NSP81, NSP82, or NSP83.

***The model requires data for 1 complete year***. The list of network parameters, including unit and time resolution, is listed in the **Table 1**.

<div align="center">

**Table 1. Network tariff parameters**

| **Category**                     | **Parameter (Unit, Resolution)** |
| -------------------------------- | -------------------------------- |
| **Tariff structure and meter configuration** | 1.  Tariff Name          |
|                                  | 2.  Peak, Shoulder, and Off-peak Periods |
|                                  | 3.  Meter Configuration          |
| **Energy charges**               | 1.  Loss Ratio - Spot Price (c/kWh, monthly) |
|                                  | 2.  Loss Ratio - Feed-in Tariff (c/kWh, monthly) |
|                                  | 3.  Service and Admin Charge ($/Day, monthly) |
| **Network charges**              | 1.  Standing Charge (\$/Yr, monthly) |
|                                  | 2.  Peak Rate (c/kWh, monthly)   |
|                                  | 3.  Shoulder Rate (c/kWh, monthly) |
|                                  | 4.  Off-peak Rate (c/kWh, monthly) |
|                                  | 5.  Demand Critical Peak Rate ($/kVA/Mth, monthly) |
|                                  | 6.  Demand Critical Peak (kVA, monthly) |
|                                  | 7.  Demand Capacity Rate  ($/kVA/Mth, monthly) |
|                                  | 8.  Demand Capacity (kVA, monthly)       |
| **Market charges**               | 1.  Victorian Energy Efficient Target (VEET) Charge (c/kWh, monthly) |
|                                  | 2.  VEET Loss Ratio (c/kWh, monthly) |
|                                  | 3.  Small-scale Renewable Energy Scheme (SRES) Charge (c/kWh, monthly)|
|                                  | 4.  SRES Loss Ratio (c/kWh, monthly) |
|                                  | 5.  Large-scale Renewable Energy Target (LRET) Charge (c/kWh, monthly)|
|                                  | 6.  LRET Loss Ratio (c/kWh, monthly) |
|                                  | 7.  Australian Energy Market Operator (AEMO) Pool and Reliability and Emergency Reserve Trader (RERT) Charge (GST Exempt) (c/kWh, monthly) |
|                                  | 8.  AEMO and RERT Loss Ratio (c/kWh, monthly) |
|                                  | 9.  Ancillary Services (c/kWh, monthly) |
|                                  | 10. Ancillary Services Loss Ratio (c/kWh, monthly) |
| **Other charges**                | 1.  Meter Charge ($/Yr, monthly) |
|                                  | 2.  CT Compliance Testing Levey ($/Yr, monthly) |
</div>

The "**Input 1 -- Network Tariff**" file is broken down into three parts.

### Part 1: Definition of the Tariff Structure and Meter Configuration

This part defines the tariff structure and meter-specific information. This is shown in **Figure 3**.

<div align="center">

![Input_1_part_1](https://github.com/uts-isf/CEREI/blob/main/supporting_docs/images/input_images/Input_1_part_1.png)

**Figure 3. Part 1 of Input 1 - Network Tariff.**
</div>

Accordingly, **Figure 3** contains the following items:

1.  **Tariff Name** - Please note that CEREI only facilitates tariffs having the same structure as NSP81, NSP82, or NSP83.
2.  **Peak, shoulder and off-peak periods**. If the tariff structure does not have shoulder period, then the row that shows shoulder period (Row 12 as shown in **Figure 3**) should be empty.
3.  **Meter configuration** based on the four scenarios highlighted in **Table 2**.
    -   To simulate ***Scenario 1*** (See **Table 2**), the user need to make sure Row 19 (as shown in **Figure 3**) is empty and the word "*Generation*" is not present.
    -   To simulate ***Scenario 2*** (See **Table 2**), the user should just include the word "*Generation*" in Row 19 (as shown in **Figure 3**) and leave the rest of the row blank. Since in *Scenario 2*, the generated energy on site is connected to its own meter, the user should indicate the National Meter Identification (NMI) number in ***Input 4*** (See [Input 4](#input-4-energy-generated)).
    -   To simulate ***Scenario 3*** (**Table 2**), the user should just include the word "*Generation*" in Row 19 (as shown in **Figure 3**) and leave the rest of the row blank. Since in ***Scenario 3***, the generated on-site energy is connected to an existing on-site meter, the user should state the NMI number of the existing meter in ***Input 4*** (See [Input 4](#input-4-energy-generated)).
    -   To simulate ***Scenario 4*** (See **Table 2**), the user should include the word "*Distributed*" followed by "*Generation*" in Row 19 (as shown in **Figure 3**). Within ***Scenario 4***, there are three different meter selection options:
        - The energy generated can be distributed among the existing meters based on the priority order provided by the user. In this case, following the words "*Generation*" and "*Distributed*" in Row 19 (as shown in **Figure 3**), the user should list the NMIs in the descending order of priority.
        - The energy generated can be distributed among existing meters according to the order in which they are listed in ***Input 2*** (See [Input 2](#input-2-energy-usage)). In this case, the user need to leave the row blank following the words "*Generation*" and "*Distributed*" in Row 19 (as shown in **Figure 3**). The user must also ensure ***Input 6*** (See [Input 6](#input-6-business-as-usual-bill)) is not provided to CEREI.
        - The energy generated can be distributed among the existing meters based on the priority list created by the highest to lowest annual cost of the meter provided in ***Input 6*** (See [Input 6](#input-6-business-as-usual-bill)). In this case, the user need to leave the row blank following the words "*Generation*" and "*Distributed*" in Row 19 (as shown in **Figure 3**). The user **must ensure** ***Input 6*** (See [Input 6](#input-6-business-as-usual-bill)) is provided to CEREI.

<div align="center">

**Table 2. On-site generation configuration**

|**Scenario** | **On-site generation configuration** |
| ----------- | -------------------- |
| Scenario 1 - No generation | ![Scenario 1](https://github.com/uts-isf/CEREI/blob/main/supporting_docs/images/main_images/Scenario_1.png)|                                         
| Scenario 2 - On-site generation connected to a separate meter  | ![Scenario 2](https://github.com/uts-isf/CEREI/blob/main/supporting_docs/images/main_images/Scenario_2.png)|
| Scenario 3 - On-site generation connected with one existing meter | ![Scenario 3](https://github.com/uts-isf/CEREI/blob/main/supporting_docs/images/main_images/Scenario_3.png) |
| Scenario 4 - On-site generation connected with all existing meters| ![Scenario 4](https://github.com/uts-isf/CEREI/blob/main/supporting_docs/images/main_images/Scenario_4.png) |
</div>

### Part 2: Definition of tariff and network charges

This part defines the tariff and network charges that are applicable for all NMIs for an entire year (12 months). This is shown in **Figure 4**.

<div align="center">

![Input_1_part_2](https://github.com/uts-isf/CEREI/blob/main/supporting_docs/images/input_images/Input_1_part_2.png)

**Figure 4. Part 2 of Input 1 - Network Tariff.**
</div>

Here, **Figure 4** contains the following items:

1.  Service and Admin Charge ($/Day, monthly) (Column B)
2.  Standing Charge ($/Yr, monthly) (Column C)
3.  Demand Capacity Rate ($/kVA/Mth, monthly) (Column D)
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
15. Meter Charge ($/Yr, monthly) (Column P)
16. CT Compliance Testing Levey ($/Yr, monthly) (Column Q)
17. Peak Rate (c/kWh, monthly) (Column R)
18. Shoulder Rate (c/kWh, monthly) (Column S) - if the given tariff structure does not have any shoulder rate, then values of this column should be set to 0
19. Off-peak Rate (c/kWh, monthly) (Column T)

### Part 3: Definition of the Meter-Specific Parameters

This part defines the monthly meter-specific parameters for an entire year (12 months) for each meter. An extract from one single meter is shown in **Figure 5**.

<div align="center">

![Input_1_part_3](https://github.com/uts-isf/CEREI/blob/main/supporting_docs/images/input_images/Input_1_part_3.png)

**Figure 5. Part 3 of Input 1 - Network Tariff.**
</div>

Against each meter number, the NMI number is provided, along with the following parameter information:

1.  Loss Ratio - Spot Price (c/kWh, monthly) (Column B)
2.  Loss Ratio - Feed-in Tariff (c/kWh, monthly) (Column C)
3.  Demand Critical Peak (kVA, monthly) (Column D)
4.  Demand Capacity (kVA, monthly) (Column E)

An unlimited number of meters can be listed. Meter information, as shown in **Figure 5**, simply needs to be replicated below sequentially.

Information relation to all the meters listed in the ***Input 2** (See [Input 2](#input-2-energy-usage)) and ***Input 4*** (See [Input 4](#input-4-energy-generated)) files must be provided in this ***Input 1*** file.

## Input 2: Energy Usage

***Input 2*** provides the energy usage data, in kWh, from the grid, per meter. The data resolution is 30 minutes. For multiple meters, each meter's energy usage needs to be placed in separate column, the NMI number as the column heading. An extract from a sample energy usage file is shown in **Figure 6**.

<div align="center">

![Input_2](https://github.com/uts-isf/CEREI/blob/main/supporting_docs/images/input_images/Input_2.png)

**Figure 6. Input 2 - Energy usage.**
</div>

*Please note that the NMI number should match the NMIs listed in ***Input 1*** (See [Input 1](#input-1-network-tariff)).*

## Input 3: Energy Cost

The input provides the price data for the spot market in $/kWh. In this study, Australian Energy Market Operator (AEMO) spot market price data were used. The data resolution is 30 minutes. An extract from a sample energy cost file is shown in **Figure 7**.

<div align="center">

![Input_3](https://github.com/uts-isf/CEREI/blob/main/supporting_docs/images/input_images/Input_3.png)

**Figure 7. Input 3 - Energy cost.**
</div>

## Input 4: Energy Generated

The input provides the on-site energy generation data in kWh. The data resolution is 30 minutes. Taking into account the different scenarios in **Table 2**:
1. ***Scenario 2*** - If the energy generated on site is connected to its own separate meter different from the ones listed in ***Input 2*** (See [Input 2](#input-2-energy-usage)), then the specific meter name should be provided as the column heading. In this example (**Figure 8**), it is called "*Virtual NMI*".
2.  ***Scenario 3*** - If the generated energy on site is connected to any existing meter listed in ***Input 2*** (See [Input 2](#input-2-energy-usage)), then the same NMI should be provided as column heading.
3.  ***Scenario 4*** - If the generated energy on site is distributed among existing meters listed in **Input 2** (See [Input 2](#input-2-energy-usage)), then the heading of the column becomes irrelevant. This should be clearly stated in ***Input 1*** (See [Input 1](#input-1-network-tariff)) when defining the meter configuration.

<div align="center">

![Input_4](https://github.com/uts-isf/CEREI/blob/main/supporting_docs/images/input_images/Input_4.png)

**Figure 8. Input 4 - Energy generated.**
</div>

## Input 5: Feed-in Tariff

The input provides the data on the input tariff rate in $/kWh. The data resolution is 30 minutes. An extract of a sample energy cost file is shown in **Figure 9**.

<div align="center">

![Input_5](https://github.com/uts-isf/CEREI/blob/main/supporting_docs/images/input_images/Input_5.png)

**Figure 9. Feed-in tariff.**
</div>

## Input 6: Business-as-Usual Bill

The input provides the summary of the reference energy bill (business as usual bill) for an entire year considering all meters listed in ***Input 2*** (See [Input 2](#input-2-energy-usage)). This file is the basis of which all economic parameters would be calculated. An extract of a sample energy cost file is shown in **Figure 10**.

<div align="center">

![Input_6](https://github.com/uts-isf/CEREI/blob/main/supporting_docs/images/input_images/Input_6.PNG)

**Figure 10. Business-as-Usual Bill.**
</div>

## Input 7: Life-cycle Cost Parameters

The input provides all component details and the associated essential economic parameters necessary for life-cycle cost assessment. There are two categories of information provided in the file.

- **Category 1**: The default parameters that apply to all components. These parameters are listed below.
    1.  Lifetime
    2.  Real discount rate (%)
    3.  General inflation rate (%)
    4.  Degradation rate (%)

    A sample extract is shown in **Figure 11**.
<div align="center">

![Input_7_Part_1](https://github.com/uts-isf/CEREI/blob/main/supporting_docs/images/input_images/Input_7_Part_1.png)

**Figure 11. Default parameters within Input 7 - Life-cycle Cost Parameters.**
</div>

- **Category 2**: Component-specific parameters. These parameters are listed below.
    1.  Component name - It is a mandatory parameter.
    2.  Cost code - It is an optional parameter. It can be a specific string to match accounting cost codes - defaults to the next number in sequence.
    3.  Number of units - It is an optional parameter. The default value is 1.
    4.  Capital cost ($) - It is an optional parameter.
    5.  Installation cost ($) - It is an optional parameter.
    6.  Fixed operation and maintenance (O&M) cost ($) - It is an optional parameter.
    7.  Replacement cost ($) - It is an optional parameter and requires a supplementary parameter - replacement frequency.
    8.  Future cost ($) - It is an optional parameter and requires a supplementary parameter - future frequency.
    9.  Discount rate (%) - It is an optional parameter. If nothing is mentioned against each parameter, CEREI defaults to the default discount rate of Category 1 (See **Figure 11**).
    10. Inflation rate (%) - It is an optional parameter. If nothing is mentioned against each parameter, CEREI will default to the default inflation rate of Category 1 (See **Figure 11**).

*Note that unlimited number of components can be listed, one after the other. Each component must be followed by an empty row*.

*Although each of the listed cost is an optional parameter, however, against each of the defined component, at least one of Capital Cost, Installation Cost, Fixed O&M Cost, Replacement Cost, and/or Future Cost **must be** defined*.

A sample extract is shown in **Figure 12**.

<div align="center">

![Input_7_Part_2](https://github.com/uts-isf/CEREI/blob/main/supporting_docs/images/input_images/Input_7_Part_2.png)

**Figure 12. Component specific parameters within Input 7 - Life-cycle Cost Parameters.**
</div>

# Outputs

CEREI produces four outputs (See **Figure 2**). The outputs can be generated separately from CEREI based on the inputs provided by the user. **Figure 13** illustrates the inputs required to calculate each output.

<div align="center">

![Choice of Inputs](https://github.com/uts-isf/CEREI/blob/main/supporting_docs/images/main_images/Choice_of_Inputs.png)

**Figure 13. Necessary inputs needed to produce the required output(s).**
</div>

Each of the four are briefly discussed below.

## Output 1: Energy Bill

***Output 1*** provides the detailed and annual summary of the energy bill in the "*Energy Bill*" tab in the CEREI interface (See **Figure 2**).

***Positive $ values indicate cost and negative $ values indicate credit***.

Inputs required to generate ***Output 1*** can be found in **Figure 13**.

A sample annual summary energy bill is shown in **Figure 14**. This annual summary can be exported and saved as a CSV file by clicking the "*Save Cost Summary*" button in **Figure 14**.

<div align="center">

![CERI_Output_1_Summary_Case_Study_15](https://github.com/uts-isf/CEREI/blob/main/supporting_docs/images/output_images/CERI_Output_1_Summary_Case_Study_15.png)

**Figure 14. A sample annual summary energy bill as part of Output 1 (Energy Cost).**
</div>

The detailed monthly energy bill can also be exported and saved as a CSV file by clicking the "*Save Energy Bill - Detail*" button in **Figure
14**. A sample extract of the detailed January energy bill for NMI1 is presented in **Figure 15**.

<div align="center">

![Output 1 Details](https://github.com/uts-isf/CEREI/blob/main/supporting_docs/images/output_images/Output_1_Details_Case_15.png)

**Figure 15. A sample extract of the monthly detailed energy bill for NMI1 - as part of Output 1 (Energy Cost).**
</div>

## Output 2: Price Efficiency Index (PEI)

***Output 2*** provides the annual summary of the Price Efficiency Index (PEI) in the 'Price Efficiency Index (PEI)' tab in the CEREI interface (See **Figure 2**).

***PEI value > 1 indicates higher operating cost and PEI < 1 indicates the effective economic operation***.

Inputs required to generate ***Output 2*** can be found in **Figure 13**.

A sample annual summary PEI is shown in **Figure 16**. This summary of results can be exported and saved as a CSV file by clicking the "*Save Price Efficiency Index (PEI) - Summary*" button in **Figure 16**.

<div align="center">

![CERI_Output_2_Summary_Case_Study_15](https://github.com/uts-isf/CEREI/blob/main/supporting_docs/images/output_images/CERI_Output_2_Summary_Case_Study_15.png)

**Figure 16. A sample Output 2 - Price Efficiency Index (PEI).**
</div>

## Output 3: Potential Saving

***Output 3*** provides annual summary of the potential savings by comparing the summary annual energy bill from ***Output 1*** (See [Output 1](#output-1-energy-bill)) with the user-provided business-as-usual bill in ***Input 6*** (See [Input 6](#input-6-business-as-usual-bill)). The summary is displayed under the "*Potential Saving*" tab on the CEREI interface (See **Figure 2**).

***{Positive $ values indicate saving and negative $ values indicate extra cost over the BAU energy bill***.

Inputs required to generate ***Output 3*** can be found in **Figure 13**.

A sample annual summary of potential savings is shown in **Figure 14**. This result can be exported and saved as a CSV file by clicking the "*Save Potential Saving - Summary*" button in **Figure 17**.

<div align="center">

![CERI_Output_3_Summary_Case_Study_15](https://github.com/uts-isf/CEREI/blob/main/supporting_docs/images/output_images/CERI_Output_3_Summary_Case_Study_15.png)

**Figure 17. A sample Output 3 - Potential Savings.**
</div>

## Output 4: Life-cycle Cost Assessment

***Output 4*** provides the detailed and annual life-cycle cost assessment under the "*Life-cycle Cost Assessment*" tab in the CEREI interface (See **Figure 2**).

***Negative $ values indicate cost and positive $ values indicate revenue***.

Inputs required to generate Output 4 can be found in **Figure 13**.

A summary of the life cycle cost assessment sample is shown in **Figure 18**. This annual summary can be exported and saved as CSV file by clicking the "*Save Life-cycle Cost Assessment - 'Summary'*" button in **Figure 18**. The detailed life-cycle assessment results (see **Figure 19**) can also be exported and saved by clicking on the "*Save Life-Cycle Cost Assessment - Detail*" button as shown in **Figure 18**.

<div align="center">

![CERI_Output_4_Summary_Case_Study_15](https://github.com/uts-isf/CEREI/blob/main/supporting_docs/images/output_images/CERI_Output_4_Summary_Case_Study_15.png)

**Figure 18. A sample Output 4 - Life-cycle cost analysis summary.**
</div>

<div align="center">

![Output 4 Details - Case 15](https://github.com/uts-isf/CEREI/blob/main/supporting_docs/images/output_images/Output_4_Details_Case_15.png)

**Figure 19. A sample Output 4 - Life-cycle cost analysis details.**
</div>

# Functionalities

The tariffs considered in for the development of CEREI are: (i) Tariff G1 (e.g., NSP81); and (ii) Tariff G2 (e.g., NSP82 and NSP83), which are structured as follows:

- **Tariff G1**: The components within this tariff structure are:
    - Standing charge ($/year)
    - Peak rate (c/kWh) is considered between 7am to 11pm, Monday to Friday
    - Off-peak rate (c/kWh) is considered at all other times
    - Capacity ($/KVA/year)
    - Critical peak demand ($/KVA/year)

- **Tariff G2**: The components within this tariff structure are:
    - Standing charge ($/year)
    - Peak rate (c/kWh) is considered between 7am to 10am and 4pm to 11pm, Monday to Friday
    - Shoulder rate (c/kWh) is considered between 10am to 4pm, Monday to Friday
    - Off-peak rate (c/kWh) is considered at all other times
    - Capacity ($/KVA/year)
    - Critical peak demand ($/KVA/year)

The calculation of the outputs can vary widely depending on the interconnection of the meters and the existence of the renewable energy generation on site. CEREI has been developed on the basis of four scenarios considering both the presence and the absence of renewable energy generation on site. These scenarios are described in the following and are graphically presented in **Table 2**.

- **Scenario 1**: There is no on-site generation. In this scenario, the user can use the tool to calculate and analyse the monthly, quarterly, and annual energy costs based on the new nominated tariff structure.
- **Scenario 2**: There is on-site generation, but the energy produced is not consumed on-site. In this scenario, the user can consider that the distributed energy resource (DER) is connected to the grid through its own meter. In this case, all the energy generated by the DER will be exported to the grid on the basis of the feed-in tariff rate.
- **Scenario 3**: There is an on-site generation, and it is connected to one existing meter. In this scenario, the generated energy can be consumed by the loads connected to the selected meter only and the remaining energy will be exported to the grid based on the feed-in tariff rate.
- **Scenario 4**: There is on-site generation and it is distributed among the existing meters. In this scenario, the energy generated will be consumed by the selected meters and the remaining energy will be exported to the grid based on the feed-in tariff rate. The selection of the meters should be specified by the user in the ***Input 1*** file. Accordingly, there are three different meter selection options as follows:
    - The energy generated is distributed among the existing meters based on the priority order provided by the user (user allocated on percentage).
    -  If ***Input 6*** is provided, the energy generated is automatically distributed among existing meters based on the priority created by the highest to lowest annual cost of the meter from ***Input 6*** (See [Input 6](#input-6-business-as-usual-bill)).
    -  Otherwise, the energy generated is distributed among the existing meters automatically based on the priority obtained from the order of the meters' appearance in ***Input 2*** (See ).

# Case Studies

To test CEREI, 15 case studies have been designed simulating all possible real world scenarios (see **Table 2**) the tool can be used for. The list of the developed 15 case studies are summarised in **Table 3**. The sample input files for all the case studies in **Table 3** and blank input file templates are available with CEREI.

<div align="center">

**Table 3. Case studies**

|**Case Study** | **Scenario** | **Outputs Generated** |
| ------------- | ------------ | --------------------- |
| Case Study 1  |  Scenario 1  | Output 1 (New Energy Bill) and Output 2 (Price Efficiency Index (PEI)) - *not considering on-site renewable energy generation*.|
| Case Study 2  |  Scenario 2  | Output 1 (New Energy Bill) and Output 2 (Price Efficiency Index (PEI)) - *considering on-site renewable energy generation. The energy generated on-site is connected to a Virtual NMI. There is no load connected to the Virtual NMI*.|
| Case Study 3  |  Scenario 3  | Output 1 (New Energy Bill) and Output 2 (Price Efficiency Index (PEI)) - *considering on-site renewable energy generation. The energy generated on-site is connected to one existing meter*.|
| Case Study 4  |  Scenario 4  | Output 1 (New Energy Bill) and Output 2 (Price Efficiency Index (PEI)) - *considering on-site renewable energy generation. *The energy generated on-site is connected to all the existing meters (energy generated is distributed among the existing meters by the user supplied priority ranking of the meters via Input 1 (Network Tariff))*.|
| Case Study 5  |  Scenario 4  | Output 1 (New Energy Bill) and Output 2 (Price Efficiency Index (PEI)) - *considering on-site renewable energy generation. The energy generated on-site is connected to all the existing meters (energy generated is distributed among the existing meters by the priority raking of meters obtained from the order of their listing in Input 2 (Energy Usage))*.|
| Case Study 6  |  Scenario 1  | Output 1 (New Energy Bill), Output 2 (Price Efficiency Index (PEI)), and Output 3 (Savings in Energy Bill) - *not considering on-site renewable energy generation*.|
| Case Study 7  |   Scenario 2 | Output 1 (New Energy Bill), Output 2 (Price Efficiency Index (PEI)), and Output 3 (Savings in Energy Bill) - *considering on-site renewable energy generation]{style="color: orange"}. [The energy generated on-site is connected to a Virtual NMI. There is no load connected to the Virtual NMI*.|
| Case Study 8  |  Scenario 3  | Output 1 (New Energy Bill), Output 2 (Price Efficiency Index (PEI)), and Output 3 (Savings in Energy Bill) - *considering on-site renewable energy generation. The energy generated on-site is connected to one existing meter*.|
| Case Study 9  |  Scenario 4  | Output 1 (New Energy Bill), Output 2 (Price Efficiency Index (PEI)), and Output 3 (Savings in Energy Bill) - *considering on-site renewable energy generation. The energy generated on-site is connected to all the existing meters (energy generated is distributed among the existing meters by the user supplied priority ranking of the meters via Input 1 (Network Tariff))*.|
| Case Study 10  | Scenario 4  | Output 1 (New Energy Bill), Output 2 (Price Efficiency Index (PEI)), and Output 3 (Savings in Energy Bill) - *considering on-site renewable energy generation. The energy generated on-site is connected to all the existing meters (energy generated is distributed among the existing meters by the priority raking of meters obtained from highest to lowest annual energy cost obtained from Input 6 (Business as Usual))*.|
| Case Study 11 | Scenario 1 | Output 1 (New Energy Bill), Output 2 (Price Efficiency Index (PEI)), Output 3 (Savings in Energy Bill), and Output 4 (Life-cycle Cost Analysis) - *not considering on-site renewable energy generation*.|
| Case Study 12 | Scenario 2 | Output 1 (New Energy Bill), Output 2 (Price Efficiency Index (PEI)), Output 3 (Savings in Energy Bill), and Output 4 (Life-cycle Cost Analysis) - *considering on-site renewable energy generation. The energy generated on-site is connected to a Virtual NMI. There is no load connected to the Virtual NMI*.|
| Case Study 13 |  Scenario 3 | Output 1 (New Energy Bill), Output 2 (Price Efficiency Index (PEI)), Output 3 (Savings in Energy Bill), and Output 4 (Life-cycle Cost Analysis) - *considering on-site renewable energy generation. The energy generated on-site is connected to one existing meter*.|
| Case Study 14 | Scenario 4  | Output 1 (New Energy Bill), Output 2 (Price Efficiency Index (PEI)), Output 3 (Savings in Energy Bill), and Output 4 (Life-cycle Cost Analysis) - *considering on-site renewable energy generation. The energy generated on-site is connected to all the existing meters (energy generated is distributed among the existing meters by the user supplied priority ranking of the meters via Input 1 (Network Tariff))*.|
| Case Study 15 | Scenario 4 | Output 1 (New Energy Bill), Output 2 (Price Efficiency Index (PEI)), Output 3 (Savings in Energy Bill), and Output 4 (Life-cycle Cost Analysis) - *considering on-site renewable energy generation. The energy generated on-site is connected to all the existing meters (energy generated is distributed among the existing meters by the priority raking of meters obtained from highest to lowest annual energy cost obtained from Input 6 (Business as Usual))*.|
</div>