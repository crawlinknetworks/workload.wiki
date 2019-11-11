### Parcel

API module: parcel

Model: 

```

const schema = new mongoose.Schema({
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },
    category: { type: mongoose.Schema.Types.ObjectId, ref: 'categories' },
    client: { type: mongoose.Schema.Types.ObjectId, ref: 'clients' },
    expense: { type: mongoose.Schema.Types.ObjectId, ref: 'expenses' },
    staff: { type: mongoose.Schema.Types.ObjectId, ref: 'staffs' },  // participate employee for sent or receive
    name: String,
    desc: String,
    address: String,
    date: Date,  // Sent or receive date
    carrier: String,
    trackingId: String,
    parcelType: String,  // incoming or outgoing
    file: String,
}, { timestamps: true });

```

API:

```
router.get("/api/parcels", AuthCtrl.checkUserIdToken, ParcelCtrl.getAllParcels);
router.get("/api/parcels/:parcelId", AuthCtrl.checkUserIdToken, ParcelCtrl.getParcel);
router.post("/api/parcels", AuthCtrl.checkUserIdToken, ParcelCtrl.createParcel);
router.put("/api/parcels/:parcelId", AuthCtrl.checkUserIdToken, ParcelCtrl.updateParcel);
router.delete("/api/parcels/:parcelId", AuthCtrl.checkUserIdToken, ParcelCtrl.deleteParcel);

```