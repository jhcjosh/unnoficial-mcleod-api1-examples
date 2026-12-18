# UNNOFICIAL MCLEOD API USAGE EXAMPLES

Main API Docs: [McLeod API1 Docs](https://innovationhub.mcleodsoftware.com/McLeodAPIdocs)

I am not directly affiliated with McLeod, I am just another McLeod customer leveraging the API to do cool things like automating tasks.

### CURRENTLY AVAILABLE SNIPPETS
1. Python - Sanitizing my own used snippets and uploading them.

### FUTURE PLANNED SNIPPETS
1. C++
2. RUST

### USAGE

To use these snippets you will need to have a license for the McLeod API.  These are API v1 snippets, and each one has a set of requirements which will be in their own readmes.  

Keep in mind, I'm only including ones that I have explicitly used, either in the past or the future.  I will also document the things that it DID do, and the things that it did NOT do.

I'm also only using these from a cloud-hosted standpoint, and do not have experience with self-hosted ("Direct") McLeod API Calls.

### Security in Code

I use .env files on my ubuntu-server to be able to not include my credentials, keys, etc in my code.  I strongly recommend you do the same.

### Folder Structure
```
mcleod-api1-docs/
├── README.md                   # Overview, base URLs, and authentication setup
├── auth/
│   └── authentication.md       # Explaining the different types of authentication in API1
├── API1/
│   ├── Callin/
│   │   ├── README.md           # Description of usecases, and advisories about each resource.                  
│   │   ├── /callins/new        # GET: Returns object with configured defaults and structure.
│   │   ├── /callins/search     # GET: Searches for all Callins matching request parameters.
│   │   ├── /callins/{id}       # GET: Retreives the callin record for the specified ID.
│   │   └── /callins/create     # PUT: Creates a Callin Row Record.
│   ├── Carrier/
│   │   ├── README.md           # Description of usecases, and advisories about each resource.                
│   │   ├── /carriers           # GET: Returns object with configured defaults and structure.
│   │   ├── /carriers/search    # GET: Searches the database for carriers matching the given request parameters.
│   │   └── /carriers/{id}      # GET: Retreives the payee for the carrier id.
│   ├── CarrierDispatch/
│   │   ├── README.md                                       # Description of usecases, and advisories about each resource.        
│   │   ├── /carrierDispatch/assign/{movementId}            # POST: Assigns the given carrierId to the movementId.
│   │   ├── /carrierDispatch/cancel/{movementId}            # POST: Removes a carrier from movementId and resets the order back to A Status.
│   │   ├── /carrierDispatch/clearCarrier/{movementId}      # POST: Clears the carrier assigned to the movement.
│   │   ├── /carrierDispatch/clearStop/{stopId}             # POST: Clears the specified stop using the parameters given.
│   │   └── /carrierDispatch/setPay/{movementId}            # POST: Clears the specified stop using the parameters given.
│   ├── City/
│   │   ├── README.md           # Description of usecases, and advisories about each resource.                    
│   │   └── /cities             # GET: Returns city ID based on given queries 
│   ├── Customer/
│   │   ├── README.md               # Description of usecases, and advisories about each resource.                    
│   │   ├── /customers              # GET: Retreives a list of customers with a full or partial name match to the given query. 
│   │   ├── /customers/new          # GET: Returns a customer object with configured defaults and structure.           
│   ├── Imaging/
│   │   ├── README.md           # Description of usecases, and advisories about each resource.                 
│   │   ├── 
│   ├── Location/
│   │   ├── README.md           # Description of usecases, and advisories about each resource.                
│   │   ├── 
│   ├── Movement/
│   │   ├── README.md           # Description of usecases, and advisories about each resource.                
│   │   ├── 
│   ├── Order/
│   │   ├── README.md           # Description of usecases, and advisories about each resource.                   
│   │   ├── 
│   ├── Stop/
│   │   ├── README.md           # Description of usecases, and advisories about each resource. 
│   │   ├── 
└── shared/
    ├── headers.md              # Required headers (X-Api-Key, X-Mcld-Tenant)
    └── error-codes.md          # Standard HTTP status responses

```
### How I actually use these modules
I have these set in a place where I gave an LLM direct access to.  The LLM is only allowed access to the GET files unless i explicitly unlock it.  That way i can ask an LLM about bits of data, and generate bespoke reporting on the fly.

I also have several independent processes (not documented here) that directly reference these files to do things like automate rate con intake to automatically create loads from rate confirmations.

## License

This project is licensed under the [Apache-2.0 License](./LICENSE) — feel free to use, modify, and distribute these examples in personal or commercial projects.