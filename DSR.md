module: dsr

MODEL:

```
const schema = new mongoose.Schema({
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },
    staff: { type: mongoose.Schema.Types.ObjectId, ref: 'staffs' },
    client: { type: mongoose.Schema.Types.ObjectId, ref: 'clients' },
    project: { type: mongoose.Schema.Types.ObjectId, ref: 'projects' },
    category: { type: mongoose.Schema.Types.ObjectId, ref: 'categories' },
    workDesc: String, // Work Description
    date: Date,
    workingHrs: Number,  // eg. 8, 9 hrs
    inTime: Number,
    outTime: Number,
}, { timestamps: true });

```

API:

```

router.get("/api/dsrs", AuthCtrl.checkUserIdToken, upload.none(), DsrCtrl.getAllDsrs);
router.get("/api/dsrs/:dsrId", AuthCtrl.checkUserIdToken, upload.none(), DsrCtrl.getDsr);
router.post("/api/dsrs", AuthCtrl.checkUserIdToken, upload.none(), DsrCtrl.createDsr);
router.put("/api/dsrs/:dsrId", AuthCtrl.checkUserIdToken, upload.none(), DsrCtrl.updateDsr);
router.delete("/api/dsrs/:dsrId", AuthCtrl.checkUserIdToken, upload.none(), DsrCtrl.deleteDsr);

```