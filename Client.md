### Clinet Model and Api

**Model**

```
const schema = new mongoose.Schema({
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },
    category: { type: mongoose.Schema.Types.ObjectId, ref: 'categories' },
    clientType: String,  // Business, indivisuals
    name: String,
    desc: String,
    country: String,
    state: String,
    city: String,
    address: String,
    location: {
        type: { type: String },
        coordinates: []
    },
    phone: String,
    email: String,
    pan: String,
    tan: String,
    gst: String,
    comRegNo: String,   // Company Registration Number,
    privateNote: String, // Note acceciable to only organization
    // It may hold infomation about the business details, usernames and passwords or 
    // Other Bussiness related information
    publicNote: String,  // Note visible to both the party, client as well as organization 
}, { timestamps: true });
```

**API**

```
router.get("/api/clients", AuthCtrl.checkUserIdToken, ClientCtrl.getAllClients);
router.get("/api/clients/:clientId", AuthCtrl.checkUserIdToken, ClientCtrl.getClient);
router.post("/api/clients", AuthCtrl.checkUserIdToken, ClientCtrl.createClient);
router.put("/api/clients/:clientId", AuthCtrl.checkUserIdToken, ClientCtrl.updateClient);
router.delete("/api/clients/:clientId", AuthCtrl.checkUserIdToken, ClientCtrl.deleteClient);

```