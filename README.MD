# UNNOFICIAL MCLEOD API USAGE EXAMPLES

Main API Docs: [McLeod API1 Docs](https://innovationhub.mcleodsoftware.com/McLeodAPIdocs)

I am not directly affiliated with McLeod, I am just another McLeod customer leveraging the API to do cool things like automating tasks.

### CURRENTLY AVAILABLE SNIPPETS
1. Python - Sanitizing my own used snippets and uploading them.

### USAGE

To use these snippets you will need to have a license for the McLeod API.  These are API v1 snippets, and each one has a set of requirements which will be in their own readmes.  

Keep in mind, I'm only including ones that I have explicitly used, either in the past or the future.  I will also document the things that it DID do, and the things that it did NOT do.

I'm also only using these from a cloud-hosted standpoint, and do not have experience with self-hosted ("Direct") McLeod API Calls.

### Security in Code

I use .env files on my ubuntu-server to be able to not include my credentials, keys, etc in my code.  I strongly recommend you do the same.

### Folder Structure

```
unnoficial-mcleod-api1-examples/
├── README.md                   # Overview, base URLs, and authentication setup
├── auth/
│   └── authentication.md       # The three auth doors (api1, Order Creation, ConnectAPI)
├── shared/
│   ├── headers.md              # Required headers (X-Api-Key, X-Mcld-Tenant, Accept)
│   └── error-codes.md          # Standard HTTP status responses + McLeod-specific quirks
├── API1/
│   ├── Callin/
│   │   ├── README.md           # CallinService overview, PII warnings, leg-discrimination
│   │   ├── get-callins-new.md  # GET /callins/new — defaults skeleton, NO DB WRITE
│   │   ├── get-callins-search.md  # GET /callins/search — any-column params
│   │   ├── get-callins-id.md   # GET /callins/{id} — single record
│   │   └── put-callins-create.md  # PUT /callins/create — create RowCallin (48 fields)
│   ├── Carrier/
│   │   ├── README.md           # Carrier records vs payee table, HARD RULE: never create
│   │   ├── get-carriers-search.md  # GET /carriers/search — name (exact/wildcard) or id
│   │   ├── get-carriers-id.md  # GET /carriers/{id} — payee row
│   │   ├── get-carrier-contacts.md  # GET /contacts/P/{SCAC} — carrier contact emails
│   │   └── get-carriers.md     # GET /carriers — configured defaults (unverified)
│   ├── CarrierDispatch/
│   │   ├── README.md           # Dispatcher workflow: assign, clear, setPay, deliver
│   │   ├── post-assign.md      # POST /carrierDispatch/assign/{movementId} — VERIFIED
│   │   ├── post-clear-carrier.md  # POST /carrierDispatch/clearCarrier/{movementId} — VERIFIED
│   │   ├── post-clear-stop.md  # POST /carrierDispatch/clearStop/{stopId} — VERIFIED
│   │   ├── post-set-pay.md     # POST /carrierDispatch/setPay/{movementId} — unverified
│   │   ├── post-deliver.md     # POST /carrierDispatch/deliver/{movementId} — unverified
│   │   ├── post-cancel.md      # POST /carrierDispatch/cancel/{movementId} — unverified
│   │   └── edi/
│   │       ├── README.md       # 204/990/210/214 EDI tender flow (tenant EDI required)
│   │       ├── get-next-tender-info.md  # getNextTenderInfo — eligibility probe
│   │       ├── post-send-tender.md  # sendNonCancelTender — 204 original/change
│   │       ├── post-cancel-tender.md  # sendCancelTender
│   │       └── get-edi-status.md  # /ediStatus family — 214 shipment status
│   ├── City/
│   │   ├── README.md           # City ID lookups for order/location creates
│   │   └── get-cities.md       # GET /cities — city ID by name/state/zip
│   ├── Customer/
│   │   ├── README.md           # Customer create requires credit_status="A"
│   │   ├── get-customers-search.md  # GET /customers/search?id=<CODE> — plain param
│   │   ├── get-customers-new.md  # GET /customers/new — 62-entry skeleton, NO DB WRITE
│   │   ├── get-customers.md     # GET /customers — name match (unverified)
│   │   └── put-customers-create.md  # PUT /customers/create — VERIFIED
│   ├── Imaging/
│   │   ├── README.md           # DocumentPower backend, per-user entitlement
│   │   ├── get-images-by-order.md  # GET /images/O/{orderId} — document list
│   │   ├── get-image-by-id.md  # GET /images/{id} — fetch bytes (structured id)
│   │   ├── get-document-types.md  # GET /images/O/{orderId}/documentTypes — 17 types
│   │   └── post-image.md       # POST /images/{rowType}/{rowId}/{documentTypeId} — VERIFIED
│   ├── Location/
│   │   ├── README.md           # Location lookup quirks, deactivation pattern
│   │   ├── get-locations-q.md  # GET /locations?q= — name or ID match (NOT address)
│   │   ├── get-locations-new.md  # GET /locations/new — 34-entry skeleton, NO DB WRITE
│   │   └── put-locations-create.md  # PUT /locations/create — VERIFIED (city_name+state+zip)
│   ├── Movement/
│   │   ├── README.md           # Split loads, money fields, deep pagination pitfalls
│   │   ├── get-movements-search.md  # GET /movements/search — id< cursor chunking
│   │   ├── get-movements-id.md  # GET /movements/{id} — full RowMovement + carrier child
│   │   └── split-loads.md      # Multi-movement structure (SD/SP stops, freightGroup)
│   ├── Order/
│   │   ├── README.md           # Zero-schema-required pattern, duplicate guard absent
│   │   ├── get-orders-search.md  # GET /orders/search — flat params, wildcards, date windows
│   │   ├── get-orders-id.md     # GET /orders/{id} — full RowOrders (302 fields)
│   │   ├── get-orders-q.md      # GET /orders?q= — partial match
│   │   ├── get-orders-new.md    # GET /orders/new — defaults skeleton, NO DB WRITE
│   │   ├── put-orders-create.md  # PUT /orders/create — VERIFIED (customer_id+collection_method)
│   │   ├── put-orders-update.md  # PUT /orders/update — full row required
│   │   ├── put-orders-update-row.md  # PUT /orders/updateRow — scalar writer
│   │   └── edi-order/
│   │       ├── README.md       # Partner-API order queue (NOT X12 EDI tenders)
│   │       ├── get-edi-order-search.md  # GET /ediOrder/search
│   │       ├── get-edi-order-id.md  # GET /ediOrder/{id}
│   │       └── put-make-order.md  # PUT /ediOrder/{id}/makeOrder — auto-accept route
│   ├── Stop/
│   │   ├── README.md           # Stop types (PU/SO/SD/SP), reference numbers
│   │   ├── get-stops-stopnotes.md  # GET /stops/{stopId}/stopNotes — hot comments
│   │   └── reference-numbers/
│   │       ├── README.md       # EDI refs: AO, CR, PO, SI, BM qualifiers
│   │       ├── get-reference-numbers.md  # GET /stops/{stopId}/referenceNumbers
│   │       └── get-reference-numbers-new.md  # GET /stops/{stopId}/referenceNumbers/new
│   ├── Comments/
│   │   ├── README.md           # Two comment systems: order_comment_type vs comment_type_id
│   │   ├── get-comments-by-parent.md  # GET /comments/{parentRowType}/{parentRowId}
│   │   └── get-comment-types.md  # GET /comments/commentTypes — 21-code list
│   └── Dispatch/
│       ├── README.md           # Asset dispatch, split/unsplit operations
│       ├── post-split.md       # POST /dispatch/split/{splitBeforeStopId}
│       ├── post-unsplit.md     # POST /dispatch/unsplit/{movementId}
│       └── post-assign-asset.md  # POST /dispatch/assign/{movementId}
└── LICENSE
```
### How I actually use these modules
I have these set in a place where I gave an LLM direct access to.  The LLM is only allowed access to the GET files unless i explicitly unlock it.  That way i can ask an LLM about bits of data, and generate bespoke reporting on the fly.

I also have several independent processes (not documented here) that directly reference these files to do things like automate rate con intake to automatically create loads from rate confirmations.

## License

This project is licensed under the [Apache-2.0 License](./LICENSE) — feel free to use, modify, and distribute these examples in personal or commercial projects.
