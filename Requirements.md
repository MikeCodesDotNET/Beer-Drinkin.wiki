#Purpose
The primary goal of this document is to provide a complete and accurate list of requirements for the BeerDrinkin mobile and backend system. Upon completion, the document will provide a common point of reference for system expectations. The primary audience of this document includes, but is not limited to, the designers and developers of the system and the end user. The document may also be of interest as a reference for individuals using Xamarin in similar projects.

#Scope
The BeerDrinkin backend systems primary responsibility is to perform basic data assembly, formatting and processing services for the client applications. It's aim is to manage a number of separate services provided by 3rd parties such as Azure Search, Azure Machine Learning and Web Hooks from beer databases.

The major functions the BeerDrinkin backend system must perform are as follows: 1. Receive data from BreweryDB using WebHooks. 2. Store and retrieve user data from a Microsoft SQL Server instance in Azure. 3. Collect META data on beer checkins for further processing in Machine Learning 4. Process Images (Azure oxford tooling for cropping and nudity detection).

#General Description
* System functions
* User Characteristics