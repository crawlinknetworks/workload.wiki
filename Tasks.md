### Tasks

API Module: task

MODEL: 

```
const schema = new mongoose.Schema({
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },
    category: { type: mongoose.Schema.Types.ObjectId, ref: 'categories' },
    client: { type: mongoose.Schema.Types.ObjectId, ref: 'clients' },
    project: { type: mongoose.Schema.Types.ObjectId, ref: 'projects' },
    reportedBy: { type: mongoose.Schema.Types.ObjectId, ref: 'users' },
    assignedTo: { type: mongoose.Schema.Types.ObjectId, ref: 'users' },
    labels: { type: mongoose.Schema.Types.ObjectId, ref: 'categories' },
    name: String, // Title
    desc: String,
    startDate: Date,
    endDate: Date,
    expenses: [{ type: mongoose.Schema.Types.ObjectId, ref: 'expenses' }],
    comments: [{
        message: String,
        user: { type: mongoose.Schema.Types.ObjectId, ref: 'users' },
        date: Date,
        file: String,
    }],
    file: String,
}, { timestamps: true });
```

API:

```
router.get("/api/tasks", AuthCtrl.checkUserIdToken, TaskCtrl.getAllTasks);
router.get("/api/tasks/:taskId", AuthCtrl.checkUserIdToken, TaskCtrl.getTask);
router.post("/api/tasks", AuthCtrl.checkUserIdToken, TaskCtrl.createTask);
router.put("/api/tasks/:taskId", AuthCtrl.checkUserIdToken, TaskCtrl.updateTask);
router.delete("/api/tasks/:taskId", AuthCtrl.checkUserIdToken, TaskCtrl.deleteTask);

```