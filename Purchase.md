### Purchase

API Module: purchase

MODEL:
```

const schema = new mongoose.Schema({
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },
    category: { type: mongoose.Schema.Types.ObjectId, ref: 'categories' },
    client: { type: mongoose.Schema.Types.ObjectId, ref: 'clients' },
    project: { type: mongoose.Schema.Types.ObjectId, ref: 'projects' },
    name: String,
    desc: String,
    date: Date,
    salerName: String,
    salerTaxNumber: String,
    taxes: [{ _id: false, name: String, percent: Number, amount: Number }],
    quantity: Number,
    price: Number,
    netAmount: Number,  // quantity * price 
    taxAmount: Number,
    totalAmount: Number, // Net amount + tax
}, { timestamps: true });


```

API:
```
router.get("/api/purchases", AuthCtrl.checkUserIdToken, PurchaseCtrl.getAllPurchases);
router.get("/api/purchases/:purchaseId", AuthCtrl.checkUserIdToken, PurchaseCtrl.getPurchase);
router.post("/api/purchases", AuthCtrl.checkUserIdToken, PurchaseCtrl.createPurchase);
router.put("/api/purchases/:purchaseId", AuthCtrl.checkUserIdToken, PurchaseCtrl.updatePurchase);
router.delete("/api/purchases/:purchaseId", AuthCtrl.checkUserIdToken, PurchaseCtrl.deletePurchase);

```