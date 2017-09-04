This is the list of the improvements

* **Set request limit to 1MB**. This is to prevent someone to send huge files or multiple request with some mid-size ones.
It can be changed as needed.
* **Global Error Handler**. All exceptions in the API are caught and return a pretty response to the user
* **Email for exceptions**. I get an email whenever an exception is thrown. You can test this, by changing the  _errormail_ setting to an address you own and call [{endpoint}/v1/error](http://waesjg.azurewebsites.net/v1/error)
* **Limit API calls**. Using Azure API Management I'm limiting the calls to be up to 15 per minute. If you want to remove this, replace the setting _server_ in _Gaona.Assignment.Client.exe_ with _http://waesjg.azurewebsites.net/_ or your local instance
* **API documentatio**n. Automated using swagger and XML comments; can be found at [http://waesjg.azurewebsites.net/swagger/ui/index](http://waesjg.azurewebsites.net/swagger/ui/index)