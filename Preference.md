module: preference

MODEL:

```

const schema = new mongoose.Schema({
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },
    user: { type: mongoose.Schema.Types.ObjectId, ref: 'users' },
    prefType: String, // global, org, user
    key: String,
    value: {}
}, { timestamps: true });

```

API:

```
router.get("/api/preferences", AuthCtrl.checkUserIdToken, upload.none(), PreferenceCtrl.getAllPreferences);
router.get("/api/preferences/:preferenceId", AuthCtrl.checkUserIdToken, upload.none(), PreferenceCtrl.getPreference);
router.post("/api/preferences", AuthCtrl.checkUserIdToken, upload.none(), PreferenceCtrl.createPreference);
router.put("/api/preferences/:preferenceId", AuthCtrl.checkUserIdToken, upload.none(), PreferenceCtrl.updatePreference);
router.delete("/api/preferences/:preferenceId", AuthCtrl.checkUserIdToken, upload.none(), PreferenceCtrl.deletePreference);


```