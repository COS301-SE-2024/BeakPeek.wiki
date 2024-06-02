# Searching All Birds
You are able to filter all birds by either full or partial name of the bird.<br />
A single request is sent to the database retrieving all the statistic about the birds in a specified location. <br /><br />
All text is is converted to lowercase and is then compared to the names of the birds to fine the best matches or exact matches <br />
The initial list of birds is save so that when filtering you do not have to make a recall to the database allowing us to keep data cost down.<br/>
> Additionally this method allows us to save the lists of birds for different regions <br/>
> Allows for saving of a list of birds in per region to be used offline