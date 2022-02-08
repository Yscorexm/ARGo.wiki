# Front End

There are two types of note-attachable object in our scope: location fixed surface and portable items. Then we have a handler for each case for notes creating and display:

- `ItemBasedHandler.create(...)`
- `GPSBasedHandler.create(...)`
- `ItemBasedHandler.getnote(...)`
- `GPSBasedHandler.getnote(...)`

Besides, the sharing function contains two interfaces:

- `ShareHandler.create(...)`: generate a URL.
- `ShareHandler.getnote(...)`: obtain note content from a URL.

# Backend

## Endpoint

|Method|URL|Description|
|-|-|-|
|POST| `/create/`|Create a new record for note|
|GET| `/getnote/`|Get a shared note|