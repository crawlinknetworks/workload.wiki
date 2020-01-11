Module : task

MODEL:

```ts

const schema = new mongoose.Schema({
    sid: { type: Number, },
    order: { type: Number, default: 0 },
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations', },
    category: { type: mongoose.Schema.Types.ObjectId, ref: 'categories', },
    client: { type: mongoose.Schema.Types.ObjectId, ref: 'clients', },
    project: { type: mongoose.Schema.Types.ObjectId, ref: 'projects', },
    reportedBy: { type: mongoose.Schema.Types.ObjectId, ref: 'users', },
    assignedTo: { type: mongoose.Schema.Types.ObjectId, ref: 'users', },
    createdBy: { type: mongoose.Schema.Types.ObjectId, ref: 'users', },
    updatedBy: { type: mongoose.Schema.Types.ObjectId, ref: 'users', },
    labels: { type: mongoose.Schema.Types.ObjectId, ref: 'categories', },
    name: { type: String, trim: true, },// Title
    desc: { type: String, trim: true, },
    duration: { type: Number, default: 0 }, // days 1day, 2 days, it will a added into start date and end date
    sleepUntil: { type: Date, }, // new Date('2016-01-01'), // start on 2016-01-01  //
    repeatUntil: { type: Date, }, https://www.npmjs.com/package/mongodb-cron
    interval: { type: String, trim: true, }, // '* * * * * *' interval see below, CRON Expression   // https://www.npmjs.com/package/mongodb-cron
    autoRemove: { type: Boolean, default: true, }, // Remove scheduled on expiry sleepUntil
}, { timestamps: true });

// Interval
// * * * * * *
// ┬ ┬ ┬ ┬ ┬ ┬
// │ │ │ │ │ └── day of week (0 - 7) (0 or 7 is Sun)
// │ │ │ │ └──── month (1 - 12)
// │ │ │ └────── day of month (1 - 31)
// │ │ └──────── hour (0 - 23)
// │ └────────── minute (0 - 59)
// └──────────── second (0 - 59)

```

API:
```ts

router.get("/api/schedule-tasks", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, ScheduleCtrl.getAllSchedules);
router.get("/api/schedule-tasks/:scheduleId", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, ScheduleCtrl.getSchedule);
router.post("/api/schedule-tasks", AuthCtrl.checkUserIdToken, ScheduleCtrl.createSchedule);
router.put("/api/schedule-tasks/bulk", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, ScheduleCtrl.updateScheduleBulk);
router.delete("/api/schedule-tasks/bulk", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, ScheduleCtrl.deleteScheduleBulk);
router.put("/api/schedule-tasks/:scheduleId", AuthCtrl.checkUserIdToken, ScheduleCtrl.updateSchedule);
router.delete("/api/schedule-tasks/:scheduleId", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, ScheduleCtrl.deleteSchedule);

```