Welcome to the Azure-project

1. Azure Architecture diagram

![image](https://github.com/paritoshCog/Azure-project/assets/128465174/1c256e4b-3126-452c-a711-3d84ee2602c4)

Its a practice project in which I have learn Azure datafactory for ingestion, azure datalake gen 2 for storage, azure databricks for  transformation, azure synapse analytics for analysis. I have uploaded the screenshot of the azure portal. 
In this project, Firstly I have created the storage account then create two containers which are Raw data and Transformed data.
I have used Azure data factory to collect data from source. In this project I take data from git-hub which I have downloaded from the Kaggle i.e. Tokyo-Olympic. The data is in .CSV format. I created pipeline line in azure data factory where http format is the source. 
I put the data into the Raw container. 
I use the azure Databricks service to transform the raw data. I setup the connection of raw container with azure Databricks(The codes are uploaded in the repository). 
After the basic transformation in azure Databricks, uploaded the data into the transformed container.

All the steps are can be done with the help of azure synapse analytics, all the services are already integrated in the azure synapse analytics like Datafactory, Databricks, SQL etc.

I use azure synapse analytics to use SQL on the data. 

2. Data pipeline in azure datafactory

![Screenshot (29)](https://github.com/paritoshCog/Azure-project/assets/128465174/8bd5434d-2227-4d9d-8049-436a6e815d88)

3. Azure datalake gen 2

![Screenshot (30)](https://github.com/paritoshCog/Azure-project/assets/128465174/fabc65ea-7c5c-452c-95f1-d310dbe76ad6)

4. Azure dashboard (resources)

![Screenshot (31)](https://github.com/paritoshCog/Azure-project/assets/128465174/d009bd87-747d-4a3b-9e5a-c807c9e89f0c)

5. Azure synapse analytics

![Screenshot (33)](https://github.com/paritoshCog/Azure-project/assets/128465174/4e267d77-f16f-460e-87cc-6194b20fd824)

