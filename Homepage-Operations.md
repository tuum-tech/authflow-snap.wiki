Most of AuthFlow's functionality is exposed via the homepage, which is accessed by opening MetaMask and going to the ... menu > snaps > selecting AuthFlow.

## Basic Credential Storage

### Store New Passwords

You will be prompted for a description, username and password to store in MetaMask's encrypted storage.

### Delete Single Password

You can specify the description of one single basic credential to delete.

### Clear All Passwords

This will delete all basic credentials in local storage.

### Show All Passwords

This will show all currently stored basic credentials.

## Verifiable Credential Storage

### Get All Verifiable Credentials

This will retrieve all verifiable credentials currently stored in AuthFlow from the Identify snap.

### Delete All Verifiable Credentials

This will delete all verifiable credentials stored in AuthFlow from both AuthFlow and Identify storage. 

### Delete One Verifiable Credential

You can specify the description of one verifiable credential to delete. 

### Rename Verifiable Credential

You can rename the description of one verifiable credential, either from the original Identify id to a friendly name, or from an old friendly name to a new friendly name. 

## Verifiable Presentations

### Create Verifiable Presentation

You can enter a common separated list of verifiable credentials, from which a verifiable presentation will be created and the JSON presented in a copyable field. 

## Miscellaneous

### Create Sample Verifiable Credential

This will create a sample verifiable credential for you to work with in both AuthFlow and Identify. 

### Sync With Identify

This will bring the AuthFlow and Identify snaps into sync: any verifiable credentials stored in AuthFlow but that do not exist in Identify will be deleted, and any that exist in Identify but are not present in AuthFlow will be added. 
