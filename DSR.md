module: dsr

MODEL:

```
const schema = new mongoose.Schema({
    sid: { type: Number,  },
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations',  },
    user: { type: mongoose.Schema.Types.ObjectId, ref: 'users',  },
    client: { type: mongoose.Schema.Types.ObjectId, ref: 'clients',  },
    project: { type: mongoose.Schema.Types.ObjectId, ref: 'projects',  },
    workDesc: { type: String, trim: true,  }, // Work Description
    workingHrs: { type: Number,  }, // eg. 8, 9 hrs
    workStatus: { type: String, trim: true,  }, // progress, completed,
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