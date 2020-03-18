The Cloud providers host a variety of useful datasets:

## Amazon AWS 

[Earth on AWS](https://registry.opendata.aws/?search=tags:gis,earth%20observation,events,mapping,meteorological,environmental,transportation)

Although the best experience for accessing data from AWS OpenData is with and AWS account and to either use the awscli software or one of the language specific API's, it is possible to access data using standard HTTP Get requests. 

For this approach to work you will need the bucket name, to find the bucket name go to the documentation page and search for the Amazon Resource Name (ARN) if the s3 bucket the data is stored in.

The format of ARN's is arn:aws:s3:::`<bucketname>` for example **arn:aws:s3:::aws-earth-mo-atmospheric-ukv-prd**

the `<bucketname>` then becomes the hostname of the url in the form **https://`<bucketname>`.s3.amazonaws.com/ i.e. (https://aws-earth-mo-atmospheric-ukv-prd.s3.amazonaws.com/)**

Documentation on the query functionality available using the HTTP Get interface to AWS can be found at: 

[Downloading data](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetObject.html)

[List available data](https://docs.aws.amazon.com/AmazonS3/latest/API/API_ListObjectsV2.html)


## Google Cloud

*You may need a Google account to access the datasets*

[Google Cloud Public Datasets](https://console.cloud.google.com/marketplace/browse?filter=solution-type:dataset)


## Microsoft Azure
*You may need an Azure account to access the datasets*

[Azure Open Datasets](https://azure.microsoft.com/en-gb/services/open-datasets/catalog/modis/)



## Other sources of information for the location of useful datasets:

https://github.com/awesomedata/awesome-public-datasets

https://data.europa.eu/euodp/en/data/

https://eccc-msc.github.io/open-data/msc-data/readme_en/