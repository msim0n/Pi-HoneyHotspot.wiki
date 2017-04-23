We'll describe how we did the first page to login on our fake wifi.

There was multiple way to get a fake page : 
* copy a real one to make it real.
* create one which seems real.

I decided to sniff a real page and modify it a little : 
So once I found a public place with a free wifi I did the command : 

wget -r -k -E -np robots=off 

So I can get the page to modify it a little with a login and pass i.e

