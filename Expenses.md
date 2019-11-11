### Expenses

API module: expense

Model:

```
const schema = new mongoose.Schema({
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },
    category: { type: mongoose.Schema.Types.ObjectId, ref: 'categories' },
    client: { type: mongoose.Schema.Types.ObjectId, ref: 'clients' },
    project: { type: mongoose.Schema.Types.ObjectId, ref: 'projects' },
    name: String,
    desc: String,
    date: Date,
    amount: Number,
    file: String,
}, { timestamps: true });

```

API :

```

router.get("/api/expenses", AuthCtrl.checkUserIdToken, ExpenseCtrl.getAllExpenses);
router.get("/api/expenses/:expenseId", AuthCtrl.checkUserIdToken, ExpenseCtrl.getExpense);
router.post("/api/expenses", AuthCtrl.checkUserIdToken, ExpenseCtrl.createExpense);
router.put("/api/expenses/:expenseId", AuthCtrl.checkUserIdToken, ExpenseCtrl.updateExpense);
router.delete("/api/expenses/:expenseId", AuthCtrl.checkUserIdToken, ExpenseCtrl.deleteExpense);

```
