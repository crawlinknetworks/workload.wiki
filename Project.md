### Projects

API module: project

MODEL:

```

const schema = new mongoose.Schema({
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },
    category: { type: mongoose.Schema.Types.ObjectId, ref: 'categories' },
    client: { type: mongoose.Schema.Types.ObjectId, ref: 'clients' },
    name: String,
    desc: String,
    startDate: Date,
    endDate: Date,
    staffs: [{ type: mongoose.Schema.Types.ObjectId, ref: 'staffs' }],
    users: [{
        name: String,
        desc: String,
        email: String,
        phone: String,
        user: { type: mongoose.Schema.Types.ObjectId, ref: 'staffs' }
    }]
}, { timestamps: true });

```

API:

```
router.get("/api/projects", AuthCtrl.checkUserIdToken, ProjectCtrl.getAllProjects);
router.get("/api/projects/:projectId", AuthCtrl.checkUserIdToken, ProjectCtrl.getProject);
router.post("/api/projects", AuthCtrl.checkUserIdToken, ProjectCtrl.createProject);
router.put("/api/projects/:projectId", AuthCtrl.checkUserIdToken, ProjectCtrl.updateProject);
router.delete("/api/projects/:projectId", AuthCtrl.checkUserIdToken, ProjectCtrl.deleteProject);

```