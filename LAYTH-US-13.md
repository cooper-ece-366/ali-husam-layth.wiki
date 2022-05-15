[Back to requirements...](https://github.com/cooper-ece-366/ali-husam-layth/wiki/Camel)

5 Points: 

A typical user will want to see Athan and Salah information based on their location. Previously this attribute was hardcoded in order to gather results. However, this attribute should certainly be based on location, as different parts of the world have different times! 

I will generalize the attributes and work with the IslamicFinder and Google Geocoder API's in order to obtain a user's Country and Zip code (in addition to their latitude and longitude coordinates). In the server side java code, I will parse the results, verify all necessary attributes are present (and place a placeholder when they are not) and send the data to the front end.