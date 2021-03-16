# Introduction

This product help to analyse the status of various cryptocurrencies.

## Components
### DataIngestion
#### [ingest_data](https://github.com/Venkatesh283/cryptoAnalyser/blob/main/dataIngestion/ingest_data.py)
- This script helps to load data in Json/CSV file to Mongo database.

### Historical Information
#### [HistoricalDetails](https://github.com/Venkatesh283/cryptoAnalyser/blob/main/dataIngestion/get_historical_data.py)
- This component will get all the historical data using [crpytocompare](https://pypi.org/project/cryptocompare/) tool.

### API service
#### [app](https://github.com/Venkatesh283/cryptoAnalyser/blob/main/app/crypto_analysis.py)
- This is an Flask based API using which we can perform CRUD operation on the crypto-data in DB. 