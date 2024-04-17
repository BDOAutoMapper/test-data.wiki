## Summary
To be able to prototype and develop the Automapper, the project needed a tool to generate synthetic data. Data from BDO was not sufficient for development or testing of an Automapper solution, especially with the possibility of using AI. 

My proposal was a solution that we can use internally for the Automapper, but also to share with BDO, as they have stated that anonymizing the data is tedious and takes time. 

I researched what tools and methods I can use to build generators and in the process built 3 variations: 
- manual using Faker Python package, 
- semi-automated using Mockaroo, 
- and fully automated by using Gretel.AI. 

After evaluating the results from all 3 techniques, the conclusion is that all three approaches fulfill a different data requirement: manual is best for producing complicated table structures, semi-automated provides a good middle-ground and automated works best for producing a high volume of data, best suited for training AI models. 

There is good synergy between all three methods and that's the recommended approach as it helps to produce enough data. 

Additionally, encapsulating all three methods in a separate repository is a good move from an architecture perspective - the project can use different aspects of the generator and data without cluttering other project repositories or duplicating data/code. 
## Introduction

The Automapper project centers on a key question:

**_How can we design a solution that can save BDO employees time uploading accounting documents?_**

In Sprint 2 the Automapper team will be exploring different AI models, in order to solve this question. As each model has different data requirements, the need for organizing data rises. 

Following the conclusions from the [sample data exploration](https://fhict.instructure.com/courses/12288/assignments/239478?module_item_id=1096465), there are two strategies to dealing with the lack of data from BDO. One is finding more from reputable sources (Kaggle, Google datasets, etc.). The other - creating synthetic data based on the existing BDO samples. The latter strategy was endorsed by Leon Bokhorst, with a caveat that the quality of the data should be monitored closely. 

This research report is focused on finding different strategies for generating synthetic data, their use-cases for the Automapper project, and how to utilize them best in the overall system architecture.

## Context & Background
The Automapper should perform a single task: map data from an input format to an output format. While the output format is predefined, the input format can vary widely: 

> creditor, debtor and housing corporation audits. 

The creditor and debtor statement vary the most, with over 100 different input formats possible (Rutger Zoontjes, 2024).

One of the shortcomings of the exploratory data analysis is that it fails to reveal broader patterns in the data, e.g. difference in the excel formatting. This was confirmed in an interview with BDO, where actual debtor statements were shown. The tables below provide a side-by-side of a sample debtor table and a real-world debtor example: 

Data input according to sample BDO data:

| Toewijzing | Doc.nr.  | BA  | Pos | Naam             | Boek.dat.  | Doc.datum  |
| ---------- | -------- | --- | --- | ---------------- | ---------- | ---------- |
| 20233760   | 20233760 | 200 | 001 | DHL Express B.V. | 01/11/2024 | 24/04/2024 |
| 20233760   | 20233760 | 200 | 001 | DHL Express B.V. | 01/11/2024 | 24/04/2024 |
| 20233760   | 20233760 | 200 | 001 | DHL Express B.V. | 01/11/2024 | 24/04/2024 |

Actual BDO debtor statement:

| DHL Express B.V. |          |     |     |          |            |            |
| ---------------- | -------- | --- | --- | -------- | ---------- | ---------- |
| Toewijzing       | Doc.nr.  | BA  | Pos | Boek.nr. | Boek.dat.  | Doc.datum  |
| 20233760         | 20233760 | 600 | 001 | 656666   | 01/11/2024 | 24/04/2024 |
|                  |          |     |     |          |            |            |
| DHL Express B.V. |          |     |     |          |            |            |
| Toewijzing       | Doc.nr.  | BA  | Pos | Boek.nr. | Boek.dat.  | Doc.datum  |
| 20233760         | 20233760 | 600 | 001 | 656666   | 01/11/2024 | 24/04/2024 |

The key takeaway from the table comparison was: 
>The immediate scope of the Automapper to work for the first example. However, the design of the solution should be flexible enough to handle both. This conclusion was further confirmed with Leon Bokhorst. 
>Our goal as developers is to test the Automapper solution under conditions that closely simulate the production environment at BDO.  The real-world debtor statements demonstrate that real data is varied and can be formatted in a way the Automapper cannot handle. Being able to develop, test and validate solutions with realistic data will result in a more robust end-result. 

As such, I sought out the most suitable method to recreate test and validation data, with enough flexibility to construct tables mirroring the actual BDO debtor statement tables. 
## Methodology
Over the course of this research several HBO ICT strategies to understand the underlying difficulties in generating model data, strategies for additional value to the deliverable and strategies to incorporate the training data into the Automapper architecture: 

[Problem Analysis](https://ictresearchmethods.nl/field/problem-analysis/)
In investigating the issue I pushed for further discussion with the BDO stakeholders and assistance from Leon Bokhorst. I further reviewed my solutions with Niek Scheepens who gave ideas on how to improve the testing and development.

[Data Quality Check](https://ictresearchmethods.nl/lab/data-quality-check/)
By discussing my research outcomes and conclusions with peers, Niek Scheepens, Leon Bokhorst and BDO I was able to validate the created data. Additionally I received enough information to consider a wide range of cases, e.g. what if a date is represented as a string, is missing, etc. 

[IT Architecture Sketching](https://ictresearchmethods.nl/workshop/it-architecture-sketching/)
To help design the training data generator in a way that fits the overall Automapper architecture: flexible, loose coupling and high cohesion, etc. 
## Results
For the manual approach, I used pandas, openpyxl and Faker to construct a synthetic dataframe. 
To design it, I emulated a [Dictionary Dispatch Pattern](https://martinheinz.dev/blog/90)(Heinz, 2023), where the functions to create a data item - date, name, debtor number, are represented as the values in a dictionary. They keys of the dictionary are the column names. This dictionary is then used as input to create a dataframe. Utilizing this pattern eases adding different data items or changing the dataframe structure. This enables building up the feature on a _need_ basis. 

The semi-automated method utilizes Mockaroo - a mocking service that uses JSON schemas and built in functions to generate large amounts of data. There are two ways to use Mockaroo, either through the website GUI or through an API endpoint. The semi-automated approach defines JSON schemas and sends them via the request payload to the API endpoint. The request response is JSON formatted data that can then be easily read into pandas dataframes. This method surpasses the manual in terms of data output volume - up to 5000 data entries. Additionally, there is a wide range of data types, formatting and functions that can be used, which helps to construct a rich dataset. 

The fully automated approach uses Gretel - a synthetic AI-powered platform for developers. The platform gives users access to generating synthetic data using a variety of models and predefined use-cases. The method tested in this research, was choosing a model, uploading a sample data file and receiving synthetic data output. Gretel further provides the ability to operationalize the process. Gretel can connect to a remote data store and dump the synthetic data there, the tool defines this as a 'workflow'. 

The downside is that the automated approach is dependent on the volume of input data. 

The screenshot below demonstrates the difference in synthetic quality score between two synthetic data generation attempts. The top one used 1k rows of data, the latter only a hundred: 

![image](https://github.com/BDOAutoMapper/training-data-generator/assets/74715450/867a2159-d018-48f9-be0f-6f996af8df6f)


>TBD - Architecture & Git submodule description
## Insights & Conclusion
The manual approach is best for constructing data tables that deviate from the standard Excel table. The chosen design pattern gives additional flexibility for a 'build-as-you-go' approach, enabling easy collaboration. 

The Mockaroo method is best for incorporating different data types and specifying data formats from JSON. In the event that BDO have a requirement for JSON format input and output. Mockaroo is intuitive to use, convenient and easy to implement. 

Gretel is most useful when combined with the manual and semi-automated approach. The tool requires a large volume of input data to produce output data with decent quality. Gretel is best suited for generating training, test and validation data for large language model development. 

As briefly mentioned in the Context chapter, real data is varied and can be formatted in a way the Automapper cannot handle. Being able to develop, test and validate solutions with realistic data will result in a more robust end-result. 
### Recommendations
This research produced several relevant and _nice-to-have_ recommendations. 

Firstly, to produce a sufficient volume of data with enough variety for the Automapper, it is recommended to utilize and combine the methods described above.  All three methods synergize well together and can help build synthetic datasets that fit a wide variety of training, testing and validation requirements. 

Second, the training generator repository is just an example of utilizing git submodules. With the possibility of the Automapper application growing with the variety of data it can handle, using submodules is a useful technique to minimize code clutter and awkward system dependencies. It also promotes code maintainability and good system design practices. 

Lastly, Gretel seems to be a reputable tool not only for generating synthetic data but also data anonymization. The tool's website explicitly lists its usefulness for the finance and healthcare sector for that reason. The enterprise version can be hosted on Azure and might be a good solution to BDO's data anonymization roadblock.
## Sources

TBD 