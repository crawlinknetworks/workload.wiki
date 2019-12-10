module: lead

MODEL

```ts
const schema = new mongoose.Schema({
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },
    category: { type: mongoose.Schema.Types.ObjectId, ref: 'categories' },
    createdBy: { type: mongoose.Schema.Types.ObjectId, ref: 'users' },
    updatedBy: { type: mongoose.Schema.Types.ObjectId, ref: 'users' },
    labels: { type: mongoose.Schema.Types.ObjectId, ref: 'categories' },
    isCaptured: { type: Boolean, default: false },  // is lead captured, success case
    name: String, // Title
    desc: String,
    email: String,
    phone: String,
    address: String,
    city: String,
    location: {
        type: { type: String },
        coordinates: []
    },
    nextDate: Date, // Next communication date, 
    expenses: [{ type: mongoose.Schema.Types.ObjectId, ref: 'expenses' }],
    comments: [{
        user: { type: mongoose.Schema.Types.ObjectId, ref: 'users' },
        message: String,
        date: Date,
        file: String,
        location: {
            type: { type: String },
            coordinates: []
        },
    }],
    file: String,
}, { timestamps: true });

```

API

```ts
router.get("/api/leads", AuthCtrl.checkUserIdToken, upload.none(), LeadCtrl.getAllLeads);
router.get("/api/leads/:leadId", AuthCtrl.checkUserIdToken, upload.none(), LeadCtrl.getLead);
router.post("/api/leads", AuthCtrl.checkUserIdToken, leadUpload.single('file'), UploadFileCtrl.createUploadFile, LeadCtrl.createLead);
router.put("/api/leads/:leadId", AuthCtrl.checkUserIdToken, leadUpload.single('file'), UploadFileCtrl.createUploadFile, LeadCtrl.updateLead);
router.delete("/api/leads/:leadId", AuthCtrl.checkUserIdToken, upload.none(), LeadCtrl.deleteLead);
router.post("/api/leads/:leadId/comments", AuthCtrl.checkUserIdToken, leadUpload.single('file'), UploadFileCtrl.createUploadFile, LeadCtrl.createComment);
router.put("/api/leads/:leadId/comments/:commentId", AuthCtrl.checkUserIdToken, leadUpload.single('file'), UploadFileCtrl.createUploadFile, LeadCtrl.updateComment);
router.delete("/api/leads/:leadId/comments/:commentId", AuthCtrl.checkUserIdToken, upload.none(), LeadCtrl.deleteComment);
```