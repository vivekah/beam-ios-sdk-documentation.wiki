# ERRORS iOS (BeamError)
* Invalid user 
  * Invalid user is thrown if there is no currently registered user & any functions requiring a valid user are called.
  * Invalid user is thrown if the userID registered is invalid.
* Invalid store
  * Invalid store is thrown if the storeID requested is no longer active with Beam
* Invalid credentials
  * Invalid credentials is thrown if the Keys do not match the environment requested or if Beam is no longer active with the partner
* Invalid configuration
  * Invalid configuration can be called if attempts are made to make the API function differently than anticipated
* Network Error
  * Network error called if there is no service or for some reason the network is not accessible
