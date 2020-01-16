module: leave

MODEL:

```ts

const schema = new mongoose.Schema({
    sid: { type: Number, },
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations', },
    user: { type: mongoose.Schema.Types.ObjectId, ref: 'users', },
    assignTo: { type: mongoose.Schema.Types.ObjectId, ref: 'users', },
    category: { type: mongoose.Schema.Types.ObjectId, ref: 'categories', },
    name: { type: String, trim: true, }, // title
    desc: { type: String, trim: true, }, // title
    startDate: { type: Date },
    endDate: { type: Date },
    isHalfDay: { type: Boolean },
    days: { type: Number, default: 0 }, // 1, 2, .5 .1.5 ... 10
    state: { type: String, trim: true, }, // rejected, pending, approved
    isGranted: { type: Boolean },
    comment: { type: String, trim: true, },
    file: { type: String, trim: true, },

}, { timestamps: true });


```


API

```ts
router.get("/api/leaves", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, LeaveCtrl.getAllLeaves);
router.get("/api/leaves/:leaveId", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, LeaveCtrl.getLeave);
router.post("/api/leaves", AuthCtrl.checkUserIdToken, leaveUpload.single('file'), utils.refactorUpload, UploadFileCtrl.createUploadFile, LeaveCtrl.createLeave);
router.put("/api/leaves/bulk", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, LeaveCtrl.updateLeaveBulk);
router.delete("/api/leaves/bulk", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, LeaveCtrl.deleteLeaveBulk);
router.put("/api/leaves/:leaveId", AuthCtrl.checkUserIdToken, leaveUpload.single('file'), utils.refactorUpload, UploadFileCtrl.createUploadFile, LeaveCtrl.updateLeave);
router.delete("/api/leaves/:leaveId", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, LeaveCtrl.deleteLeave);


```