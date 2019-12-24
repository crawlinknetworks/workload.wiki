### Tasks

API Module: task

MODEL: 

```

const schema = new mongoose.Schema({
    sid: Number,
    order: { type: Number, default: 0 },
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },
    category: { type: mongoose.Schema.Types.ObjectId, ref: 'categories' },
    client: { type: mongoose.Schema.Types.ObjectId, ref: 'clients' },
    project: { type: mongoose.Schema.Types.ObjectId, ref: 'projects' },
    reportedBy: { type: mongoose.Schema.Types.ObjectId, ref: 'users' },
    assignedTo: { type: mongoose.Schema.Types.ObjectId, ref: 'users' },
    createdBy: { type: mongoose.Schema.Types.ObjectId, ref: 'users' },
    updatedBy: { type: mongoose.Schema.Types.ObjectId, ref: 'users' },
    labels: { type: mongoose.Schema.Types.ObjectId, ref: 'categories' },
    state: { type: mongoose.Schema.Types.ObjectId, ref: 'categories', default: null }, // State like backlog, Progress, Done, review ... User defined task states
    isClosed: { type: Boolean, default: false },
    closedAt: Date, // closed Date
    isReopened: { type: Boolean, default: false },
    reopenedAt: Date, // reopen date
    name: String, // Title
    desc: String,
    startDate: Date,
    endDate: Date,
    expenses: [{ type: mongoose.Schema.Types.ObjectId, ref: 'expenses' }],
    comments: [{
        user: { type: mongoose.Schema.Types.ObjectId, ref: 'users' },
        message: String,
        date: Date,
        file: String,
    }],
    file: String,
}, { timestamps: true });

```

API:

```
router.get("/api/tasks", AuthCtrl.checkUserIdToken, upload.none(), TaskCtrl.getAllTasks);
router.get("/api/tasks/:taskId", AuthCtrl.checkUserIdToken, upload.none(), TaskCtrl.getTask);
router.post("/api/tasks", AuthCtrl.checkUserIdToken, taskUpload.single('file'), UploadFileCtrl.createUploadFile, TaskCtrl.createTask);
router.put("/api/tasks/:taskId", AuthCtrl.checkUserIdToken, taskUpload.single('file'), UploadFileCtrl.createUploadFile, TaskCtrl.updateTask);
router.delete("/api/tasks/:taskId", AuthCtrl.checkUserIdToken, upload.none(), TaskCtrl.deleteTask);
router.post("/api/tasks/:taskId/comments", AuthCtrl.checkUserIdToken, taskUpload.single('file'), UploadFileCtrl.createUploadFile, TaskCtrl.createComment);
router.put("/api/tasks/:taskId/comments/:commentId", AuthCtrl.checkUserIdToken, taskUpload.single('file'), UploadFileCtrl.createUploadFile, TaskCtrl.updateComment);
router.delete("/api/tasks/:taskId/comments/:commentId", AuthCtrl.checkUserIdToken, upload.none(), TaskCtrl.deleteComment);

```