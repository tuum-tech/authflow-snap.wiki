# JSON-RPC API

AuthFlow exposes some operations via the JSON-RPC API which may be called by other snaps or a connected DApp. AuthFlow ships with an example site that allows for a user to call these methods and provide appropriate inputs to do so. 

## Hello

This method sends a simple hello message with a dialog for the user to acknowledge.

## getBasicCreds

This method accepts a string input for the description of a stored basic credential, which it will then return in string format to the connected DApp.

## getVerifiableCreds

This method accepts a string input for the description of a stored verifiable credential, which it will then return in JSON format to the connected DApp.

## createVerifiablePresentation

This method accepts a comma separate list of verifiable credential descriptions / friendly name, which it will then generate a verifiable presentation from. 



