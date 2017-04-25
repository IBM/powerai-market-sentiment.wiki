# PowerAI Notebook Analysis

Built for the application developer who may not have data science experience or a fully dedicated data science team, this journey is the fast track to leveraging pre-enriched Twitter Insights data from Bluemix® within Jupyter Notebooks.

By Mark Sturdevant, Rich Hagarty

## Intro

As part of our ongoing effort to democratize data science, this journey aims to teach application developers who have an interest in (but not necessarily a specialized focus in) data science applications. We show you how to quickly build powerful data visualizations by using IBM and open source technologies, thus eliminating the need to staff up data science teams or the time dedicated to data science classes. Accelerate your time to value based on data insights knowledge that generally takes a lot longer to build.

From this scenario, you’ll learn how to create a dashDB warehouse that contains Twitter data, such as advanced enrichments like sentiment, gender, and location. After you create an Insights for Twitter service through Bluemix, you’ll load tweets into dashDB and analyze them in Jupyter Notebook by using SparkContext and pandas (Python data analysis library). With Jupyter, you’ll be able to easily share results with others. We’ll also demonstrate how you can create visualizations with Matplotlib and Google GeoChart.

## Flow

![](https://github.com/IBM/powerai-notebook/blob/master/doc/source/images/architecture.png)

1. The developer adds the Bluemix services needed for this application, dashDB for Analytics, and Insights for Twitter.
2. The developer creates a notebook within Bluemix by using the DSX Spark Service.
3. SparkContext enables the developer to run tasks on the Spark cluster.
4. dashDB analyzes the loaded, specified tweets from Twitter.

## Included components

* IBM Data Science Experience: Analyze data using RStudio, Jupyter, and Python in a configured, collaborative environment that includes IBM value-adds, such as managed Spark.

* IBM Analytics for Apache Spark: An open source cluster computing framework optimized for extremely fast and large scale data processing.

* IBM Insights for Twitter: Provides sentiment and other enrichments for multiple languages, based on deep natural language processing algorithms from IBM Social Media Analytics.

* IBM dashDB for Analytics: A fully managed SQL cloud database service, optimized for data warehouse and analytics workloads.

## Featured technologies

* Data Science: An open-source web application that allows you to create and share documents that contain live code, equations, visualizations and explanatory text.