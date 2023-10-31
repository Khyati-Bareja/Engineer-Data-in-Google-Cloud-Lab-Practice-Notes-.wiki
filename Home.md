******Welcome to the Engineer-Data-in-Google-Cloud-Lab-Practice-Notes- wiki!******

1st Milestone ( via **_GCP Console_** , Dataset : https://www.en.advertisercommunity.com/t5/Articles/Introducing-the-Google-Analytics-Sample-Dataset-for-BigQuery/ba-p/1676331#, https://shop.googlemerchandisestore.com/): 
> * Creating a Data Transformation Pipeline with Cloud Dataprep

# **Dataprep by Trifacta ( Starter, Professional, and Enterprise editions )**

Dataprep by Trifacta is an intelligent data service for visually exploring, cleaning, and preparing structured and unstructured data 
for analysis, reporting, and machine learning. 
As Dataprep is serverless and works at any scale, there is no infrastructure to deploy or manage it. 
The next ideal data transformation is suggested and predicted with each UI input.
<img width="857" alt="Screenshot 2023-10-31 at 12 15 47 PM" src="https://github.com/Khyati-Bareja/Engineer-Data-in-Google-Cloud-Lab-Practice-Notes-/assets/117713327/eb71ba7b-1de8-40a6-bbff-932757734fda">

Features Include: 
> * Predictive transformation 
> * Optimized processing throughput
> * Active profiling
> * Data pipeline orchestration
> * Pattern matching
> * Sampling

> > _**Task: Open Google Cloud Dataprep**_
> > * >  In the Cloud Console, go to the Navigation menu, and under Analytics select Dataprep.
> > * >  To get into Cloud Dataprep, check that you agree to Google Dataprep Terms of Service, and then click Accept.
> > * >  Click the checkbox and then click Agree and Continue when prompted to share account information with Alteryx.
> > * >  Click Allow to give Alteryx access to your project.
> > * >  Select your Qwiklabs credentials to sign in and click Allow.
> > * >  Check the box and click Accept to agree to Alteryx Terms of Service.
> > * >  If prompted to use the default location for the storage bucket, click Continue.

> > **_Task: Creating a BigQuery dataset_**

> > We will need BigQuery as an endpoint for dataset ingestion to the pipeline and as a destination for the output when the pipeline is completed.
<img width="560" alt="Screenshot 2023-10-31 at 12 44 57 PM" src="https://github.com/Khyati-Bareja/Engineer-Data-in-Google-Cloud-Lab-Practice-Notes-/assets/117713327/de927165-ebec-4dc0-b0b6-3c7404ac9abc">

> > * > In the Cloud Console, select Navigation menu > BigQuery.
> > * > The Welcome to BigQuery in the Cloud Console message box opens. This message box provides a link to the quickstart guide and lists UI updates.
> > * > In the Explorer pane, select your project name:
> > * > In the left pane, under Explorer section, click on the View actions icon (three dots) to the right of your project ID, then click Create dataset.
> > > > * For Dataset ID, type ecommerce.
> > > > * Leave the other values at their defaults.
> > * > Click CREATE DATASET. You will now see your dataset under your project in the left pane.
> > * >  Execute the below query in the query editor:
<img width="443" alt="Screenshot 2023-10-31 at 12 57 58 PM" src="https://github.com/Khyati-Bareja/Engineer-Data-in-Google-Cloud-Lab-Practice-Notes-/assets/117713327/3a8372bb-7c31-49d8-ad98-38052e2077ac">

> > * > Click RUN. This query copies over a subset of the public raw ecommerce dataset (one day's worth of session data, or about 56 thousand records) into a new table named all_sessions_raw_dataprep, which has been added to your ecommerce dataset for you to explore and clean in Cloud Dataprep.
> > * > Confirm that the new table exists in your ecommerce dataset

> > **_Task: Connecting BigQuery data to Cloud Dataprep_**
> > * > Click Create a flow in the right corner.
> > * > Rename the Untitled Flow and specify these details:
> > > > * For Flow Name, type Ecommerce Analytics Pipeline
> > > > * For Flow Description, type Revenue reporting table.
> > * > If prompted with a What's a flow? popup, select Don't show me any helpers.
> > * > Click the Add Icon in the Dataset box.

<img width="533" alt="Screenshot 2023-10-31 at 1 06 48 PM" src="https://github.com/Khyati-Bareja/Engineer-Data-in-Google-Cloud-Lab-Practice-Notes-/assets/117713327/4e17ae8c-2113-4375-82f9-bef0f5d53113">

> > * > In the Add Datasets to Flow dialog box, select Import Datasets.
> > * > In the left pane, click BigQuery.
> > * > When your ecommerce dataset is loaded, click on it.

<img width="367" alt="Screenshot 2023-10-31 at 1 08 10 PM" src="https://github.com/Khyati-Bareja/Engineer-Data-in-Google-Cloud-Lab-Practice-Notes-/assets/117713327/14c9ec98-2141-4e7a-870a-995ed8e74b73">

> > * > Click on the Create dataset icon (+ sign) on the left of the all_sessions_raw_dataprep table.
> > * > Click Import & Add to Flow in the bottom right corner. ( The data source automatically updates. )

> > **_Task: Exploring ecommerce data fields with the UI_**

> Here we will load and explore a sample of the dataset within Cloud Dataprep.

<img width="1230" alt="Screenshot 2023-10-31 at 1 12 37 PM" src="https://github.com/Khyati-Bareja/Engineer-Data-in-Google-Cloud-Lab-Practice-Notes-/assets/117713327/578f889a-e6d6-4e19-848a-23f1f22e3cef">

> Cloud Dataprep loads a sample of the dataset into the Transformer view. This process might takes a few seconds. We are now ready to start exploring the data!

> > **_Task: Cleaning the Data_**

> > Here the data is cleaned by deleting unused columns, eliminating duplicates, creating calculated fields, and filtering out unwanted rows.
> > _Converting the productSKU column data type_
> > * > To ensure that the productSKU column type is a string data type, open the menu to the right of the productSKU column by clicking dropdown arrow, then click Change type > String.
> > * > Verify that the first step in your data transformation pipeline was created by clicking on the Recipe icon:

<img width="462" alt="Screenshot 2023-10-31 at 1 20 31 PM" src="https://github.com/Khyati-Bareja/Engineer-Data-in-Google-Cloud-Lab-Practice-Notes-/assets/117713327/6c725eb1-382e-4e7e-b82e-b234dece48e3">

> > **_Deleting unused columns_**

> > Deleting the itemQuantity and itemRevenue columns as they only contain NULL values and are not useful

> > * > Open the menu for the itemQuantity column, and then click Delete.

<img width="460" alt="Screenshot 2023-10-31 at 1 27 12 PM" src="https://github.com/Khyati-Bareja/Engineer-Data-in-Google-Cloud-Lab-Practice-Notes-/assets/117713327/94fd9eda-8127-452e-962c-c08aaf6bccbe">

> > * > Repeat the process to delete the itemRevenue column.

> > **_Deduplicating rows_**

> > * > Click the Filter rows icon in the toolbar, then click Remove duplicate rows.
<img width="285" alt="Screenshot 2023-10-31 at 1 28 44 PM" src="https://github.com/Khyati-Bareja/Engineer-Data-in-Google-Cloud-Lab-Practice-Notes-/assets/117713327/629fa2a8-f9ca-42e4-b11b-83213443f3f5">

> > * > Click Add in the right-hand panel.
> > * > Review the recipe that you created so far, it should resemble the following:

<img width="326" alt="Screenshot 2023-10-31 at 1 30 03 PM" src="https://github.com/Khyati-Bareja/Engineer-Data-in-Google-Cloud-Lab-Practice-Notes-/assets/117713327/d779e27a-574e-4a51-adb2-e76ce4dd3fb1">

> > _**Filtering out sessions without revenue**_

> >  create a table of all user sessions that bought at least one item from the website. Filter out user sessions with NULL revenue.
> > * > Under the totalTransactionRevenue column, click the grey Missing values bar. All rows with a missing value for totalTransactionRevenue are now highlighted in red.
> > * > In the Suggestions panel, in Delete rows , click Add.

<img width="530" alt="Screenshot 2023-10-31 at 1 32 15 PM" src="https://github.com/Khyati-Bareja/Engineer-Data-in-Google-Cloud-Lab-Practice-Notes-/assets/117713327/99551bfc-6314-4c70-8355-a5e4e8e03ff1">

> > This step filters your dataset to only include transactions with revenue (where totalTransactionRevenue is not NULL).

> > _**Filtering sessions for PAGE views**_

> > The dataset contains sessions of different types, for example PAGE (for page views) or EVENT (for triggered events like "viewed product categories" or "added to cart"). To avoid double counting session pageviews, add a filter to only include page view related hits.
> > * > In the histogram below the type column, click the bar for PAGE. All rows with the type PAGE are now highlighted in green.
> > * > In the Suggestions panel, in Keep rows, and click Add.

> > **_Task: Enriching the Data_**
> > Search your [schema documentation](https://support.google.com/analytics/answer/3437719?hl=en/) for visitId and read the description to determine if it is unique across all user sessions or just the user.
> > * > visitId: an identifier for this session. This is part of the value usually stored as the utmb cookie. This is only unique to the user. For a completely unique ID, you should use a combination of fullVisitorId and visitId. 
> > * > visitId is not unique across all users. We will need to create a unique identifier.

> > **_Creating a new column for a unique session ID_**
> > the dataset has no single column for a unique visitor session. Create a unique ID for each session by concatenating the fullVisitorId and visitId fields.
> > * > Click on the Merge columns icon in the toolbar.

<img width="163" alt="Screenshot 2023-10-31 at 1 39 47 PM" src="https://github.com/Khyati-Bareja/Engineer-Data-in-Google-Cloud-Lab-Practice-Notes-/assets/117713327/56360f7a-7ce7-44e0-b897-6f5fe39b95d9">

> > * > For Columns, select fullVisitorId and visitId.
> > * > For Separator type a single hyphen character.
> > * > For the New column name, type unique_session_id.
<img width="609" alt="Screenshot 2023-10-31 at 1 41 38 PM" src="https://github.com/Khyati-Bareja/Engineer-Data-in-Google-Cloud-Lab-Practice-Notes-/assets/117713327/63fab88f-e3d3-43a6-bf8f-2ca4e73850c0">

> > * > Click Add.

> > The unique_session_id is now a combination of the fullVisitorId and visitId. We will explore in a later lab whether each row in this dataset is at the unique session level (one row per user session) or something even more granular.

> > _**Creating a case statement for the ecommerce action type**_

> > As you saw earlier, values in the eCommerceAction_type column are integers that map to actual ecommerce actions performed in that session. For example, 3 = "Add to Cart" or 5 = "Check out". This mapping will not be immediately apparent to our end users so let's create a calculated field that brings in the value name.
> > * > Click on Conditions in the toolbar, then click Case on single column.
<img width="945" alt="Screenshot 2023-10-31 at 1 44 52 PM" src="https://github.com/Khyati-Bareja/Engineer-Data-in-Google-Cloud-Lab-Practice-Notes-/assets/117713327/afcb3a52-e97e-4e19-ac09-78fac647413b">

> > * > For Column to evaluate, specify eCommerceAction_type
> > * > Next to Cases (1), click Add 8 times for a total of 9 cases.
> > * > For each Case, specify the following mapping values (including the single quote characters):
<img width="461" alt="Screenshot 2023-10-31 at 1 46 50 PM" src="https://github.com/Khyati-Bareja/Engineer-Data-in-Google-Cloud-Lab-Practice-Notes-/assets/117713327/a0cac7ca-bc42-46ed-a260-a74881ab9ac0">

> > * > For New column name, type eCommerceAction_label. Leave the other fields at their default values.
> > * > Click Add.

> > **_Adjusting values in the totalTransactionRevenue column_**

> > As mentioned in the [schema](https://support.google.com/analytics/answer/3437719?hl=en), the totalTransactionRevenue column contains values passed to Analytics multiplied by 10^6 (e.g., 2.40 would be given as 2400000). You now divide the contents of that column by 10^6 to get the original values.

> > * > Open the menu to the right of the totalTransactionRevenue column by clicking dropdown arrow, then select Calculate > Custom formula.

<img width="259" alt="Screenshot 2023-10-31 at 1 49 16 PM" src="https://github.com/Khyati-Bareja/Engineer-Data-in-Google-Cloud-Lab-Practice-Notes-/assets/117713327/ce84aec0-2664-498e-9db6-0d6229aa3e20">

> > * > For Formula, type: DIVIDE(totalTransactionRevenue,1000000) and for New column name, type: totalTransactionRevenue1. Notice the preview for the transformation:
<img width="1232" alt="Screenshot 2023-10-31 at 1 49 55 PM" src="https://github.com/Khyati-Bareja/Engineer-Data-in-Google-Cloud-Lab-Practice-Notes-/assets/117713327/840c3f38-8a92-43b8-bd6e-e6dda8d1b4dc">

> > * > Click Add.
> > * > Review the full list of steps in your recipe:
<img width="412" alt="Screenshot 2023-10-31 at 1 51 59 PM" src="https://github.com/Khyati-Bareja/Engineer-Data-in-Google-Cloud-Lab-Practice-Notes-/assets/117713327/c48dad6a-b61d-476d-8b61-d09c44631172">

> > * > click Run.

> > **_Task: Running Cloud Dataprep jobs to BigQuery_**

> > * > In the Run Job page, select Dataflow + Bigquery for your Running Environment.
> > * > Under Publishing Actions, click on Edit on the right of Create-CSV.
> > * > In the following page, select BigQuery from the left hand menu.
> > * > Select your ecommerce dataset.
> > * > Click Create a New Table from the panel on the right.
> > * > Name your table revenue_reporting.
> > * > Select Drop the Table every run.
> > * > Click on Update.
> > * > Click RUN.
> > * > Once your Cloud Dataprep job is completed, refresh your BigQuery page and confirm that the output table revenue_reporting exists.
