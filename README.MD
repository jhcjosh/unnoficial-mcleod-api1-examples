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
│   │   ├── /callins/new        # Returns object with configured defaults and structure.
│   │   ├── /callins/search     # Searches for all Callins matching request parameters.
│   │   ├── /callins/{id}       # Retreives the callin record for the specified ID.
│   │   └── /callins/create     # Creates a Callin Row Record.
│   ├── Carrier/                
│   │   ├──          
│   ├── CarrierDispatch/        
│   │   ├──          
│   ├── City/                   
│   │   ├── get-stops.md        
│   │   └── update-stop.md      
│   ├── Imaging/                
│   │   ├── 
│   ├── Location/               
│   │   ├── 
│   ├── Movement/               
│   │   ├── 
│   ├── Order/                  
│   │   ├── 
│   ├── Stop/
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