### Staffs

API Module: staff

MODEL:

```ts

const schema = new mongoose.Schema({
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },
    category: { type: mongoose.Schema.Types.ObjectId, ref: 'categories' },
    desig: { type: mongoose.Schema.Types.ObjectId, ref: 'categories' },
    dept: { type: mongoose.Schema.Types.ObjectId, ref: 'categories' },
    manager: { type: mongoose.Schema.Types.ObjectId, ref: 'staffs' },
    empId: String,
    name: String,
    desc: String,
    phone: String,
    email: String,
    address: String,
    pAddress: String, // permanent address
    pan: String,
    dl: String, // Driving licence
    aadhar: String,
    uin: String, // PF uniq identity number
    pfAccount: String, // PF account number
    salary: Number,  // Per annum
    dob: Date,
    doj: Date,
    doe: Date,
    photo: String,
    resume: String,
    note: String,
    comments: [{
        message: String,
        date: Date,
        staff: { type: mongoose.Schema.Types.ObjectId, ref: 'staffs' },
    }],
    dependents: [{
        _id: false,
        dependentType: String, // Father, Mother, Spouse, Child
        name: String,
        phone: String,
        email: String,
        dob: String,
    }],
    educations: [{
        _id: false,
        name: String,
        year: String,
        mark: Number,
        grade: String,
        percent: String,
        school: String,
    }],
    employers: [{
        _id: false,
        name: String,
        desc: String,
        address: String,
        fromDate: Date,
        toDate: Date,
        salary: Number,  // salary per annum
        isVerified: Boolean,
        note: String,
    }],
}, { timestamps: true });


```

API:

```
router.get("/api/staffs", AuthCtrl.checkUserIdToken, StaffCtrl.getAllStaffs);
router.get("/api/staffs/:employeeId", AuthCtrl.checkUserIdToken, StaffCtrl.getStaff);
router.post("/api/staffs", AuthCtrl.checkUserIdToken, StaffCtrl.createStaff);
router.put("/api/staffs/:employeeId", AuthCtrl.checkUserIdToken, StaffCtrl.updateStaff);
router.delete("/api/staffs/:employeeId", AuthCtrl.checkUserIdToken, StaffCtrl.deleteStaff);

```