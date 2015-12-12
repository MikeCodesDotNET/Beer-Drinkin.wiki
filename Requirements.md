#Purpose
The primary goal of this document is to provide a complete and accurate list of requirements for the BeerDrinkin mobile and backend system. Upon completion, the document will provide a common point of reference for system expectations. The primary audience of this document includes, but is not limited to, the designers and developers of the system and the end user. The document may also be of interest as a reference for individuals using Xamarin in similar projects.

#Scope
The BeerDrinkin backend systems primary responsibility is to perform basic data assembly, formatting and processing services for the client applications. It's aim is to manage a number of separate services provided by 3rd parties such as Azure Search, Azure Machine Learning and Web Hooks from beer databases.

The major functions the BeerDrinkin backend system must perform are as follows: 1. Receive data from BreweryDB using WebHooks. 2. Store and retrieve user data from a Microsoft SQL Server instance in Azure. 3. Collect META data on beer checkins for further processing in Machine Learning 4. Process Images (Azure oxford tooling for cropping and nudity detection).

#General Description
The remainder of this document contains a more detailed description of the BeerDrinkin project system and the requirements necessary to design and build the system. 

Section 1 provides a general description of the product and how it should work. Section 2 covers the Azure backend service and section 3 describes the client applications in detail.

#General Description
## System Functions
BeerDrinkin shall provide a social platform for beer lovers to share and review beers that they've consumed. With this data it shall be possible make accurate predictions for future beers the users may enjoy. To facilitate these requirements, the system shall allow users to search for beers using keywords and barcode as well as supporting the ability to create new beers which are missing from the database. The user shall be able to see a list of all the beers they've consumed as well as the ratings that they've provided. The system shall use the beer information provided from all users to make accurate recommendations using machine learning (ML). The more beers a user consumes and logs within BeerDrinkin, the recommendations shall improve to become extremely accurate. 

#User Characteristics
There are 3 main groups of users for the BeerDrinkin application. The first group of users is the system administrators. The system administrators are concerned with data integrity and system stability. This group has the highest computer skill set and is capable of supporting a cloud infrastructure using Azur or AWS. Their interaction with the system is 