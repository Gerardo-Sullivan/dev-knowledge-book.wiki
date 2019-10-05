# Dev Knowledge Book

[Trello Board](https://trello.com/b/UmbI13ci/dev-knowledge-book)

## Overview
Web application for storing useful links relating to dev problems. Needs to be quick and easy to store a link/code.
When storing a link the app will automatically apply filtering tags (using IBM Watson) to quickly query the database for information to past problems. Web front end with google chrome extension to quickly add links to the database.

## Infrastructure
- Backend Database ([Firebase Firestore](https://console.firebase.google.com/project/dev-knowledge-book/database/firestore/data~2Fbookmarks~2FdVkZ5jLDF3EaZsphGYHc))
	- [.NET sdk](https://github.com/googleapis/google-cloud-dotnet)
	- [Firestore C# Data model](https://jskeet.github.io/google-cloud-dotnet/docs/Google.Cloud.Firestore.Data/datamodel.html)
- Web API
	- IBM Watson ([Natural Language Understanding](https://cloud.ibm.com/services/natural-language-understanding/crn:v1:bluemix:public:natural-language-understanding:au-syd:a%2f856f87973c8b414dbd47e390e68d5d8d:e2db9a9f-8b74-4158-8793-3275d596d6e0::?paneId=manage))
	- [IBM .NET sdk](https://github.com/watson-developer-cloud/dotnet-standard-sdk) 
	- .NET core Web API
	- [Azure resource](https://portal.azure.com/?quickstart=true#@gjsullivanhotmail.onmicrosoft.com/resource/subscriptions/43e68621-d060-4d21-bc38-76791bc323c9/resourcegroups/dev-knowledgebase/providers/Microsoft.Web/sites/devknowledgebase/appServices)
- Front End Web App (Vue/React)
- Google chrome extension
- Flutter Mobile App

## TODO
- Find a suitable backend database type **[Done]**
	- Cloud
	- SQL vs No SQL
	- Pricing
	- Potential Scalability
- Web API
	- Look into Azure vs Google vs AWS pricing (I think either Google or Azure would be most desirable)
	- Pricing
	- **Future:** Authentication (look into google authentication)

## Database

## Learning Resources

* [codelabs](https://codelabs.developers.google.com/)
* [Typescript Basics - Youtube](https://www.youtube.com/watch?v=YPShu0H3RbM&list=PLqq-6Pq4lTTanfgsbnFzfWUhhAz3tIezU)

## References
[IBM Watson Natural Language Processing](https://cloud.ibm.com/apidocs/natural-language-understanding#analyze-text-get)








