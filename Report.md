module: report

MODEL

```ts
 
const REPORTS: any =
{
    'users.count': UserReportCtrl.getTotalUserCount, // query: | Get total user count in the app, access by super admin api,
    'org.users.count': UserReportCtrl.getOrgUserCount, // query: org | Get user count by org proficed in query or claim,
    'org.users.active.count': UserReportCtrl.getOrgActiveUserCount, // query: org | Get active user count by org proficed in query or claim,
    'org.users.inactive.count': UserReportCtrl.getOrgInactiveUserCount, // query: org | Get inactive user count by org proficed in query or claim,
    'users.active.report': UserReportCtrl.getAllOrgActiveUsersReport, // query:  | Get  active user by orgcount by org  report,


    'org.expenses.amount.today': ExpenseReportCtrl.getOrgExpenseAmountToday,
    'org.expenses.amount.yesterday': ExpenseReportCtrl.getOrgExpenseAmountYesterday,
    'org.expenses.amount.week': ExpenseReportCtrl.getOrgExpenseAmountWeek,
    'org.expenses.amount.month': ExpenseReportCtrl.getOrgExpenseAmounMonth,
    'org.expenses.amount.month.prev': ExpenseReportCtrl.getOrgExpenseAmountPrevMonth,
    'org.expenses.amount.year': ExpenseReportCtrl.getOrgExpenseAmountYear,
    'org.expenses.amount.year.prev': ExpenseReportCtrl.getOrgExpenseAmountPrevYear,

    'org.expenses.amount.monthly': ExpenseReportCtrl.getOrgExpenseAmountMonthly,
    'org.expenses.amount.monthly.prev.year': ExpenseReportCtrl.getOrgExpenseAmountMonthlyPrevYear,
    'org.expenses.amount.yearly': ExpenseReportCtrl.getOrgExpenseAmountYear,


    'org.purchases.amount.today': PurchaseReportCtrl.getOrgPurchaseAmountToday,
    'org.purchases.amount.yesterday': PurchaseReportCtrl.getOrgPurchaseAmountYesterday,
    'org.purchases.amount.week': PurchaseReportCtrl.getOrgPurchaseAmountWeek,
    'org.purchases.amount.month': PurchaseReportCtrl.getOrgPurchaseAmounMonth,
    'org.purchases.amount.month.prev': PurchaseReportCtrl.getOrgPurchaseAmountPrevMonth,
    'org.purchases.amount.year': PurchaseReportCtrl.getOrgPurchaseAmountYear,
    'org.purchases.amount.year.prev': PurchaseReportCtrl.getOrgPurchaseAmountPrevYear,

    'org.purchases.amount.monthly': PurchaseReportCtrl.getOrgPurchaseAmountMonthly,
    'org.purchases.amount.monthly.prev.year': PurchaseReportCtrl.getOrgPurchaseAmountMonthlyPrevYear,
    'org.purchases.amount.yearly': PurchaseReportCtrl.getOrgPurchaseAmountYear,


    'org.task.count': TaskReportCtrl.getOrgTaskCount,
    'org.task.count.today': TaskReportCtrl.getOrgTaskCountToday,
    'org.task.count.week': TaskReportCtrl.getOrgTaskCountWeek,
    'org.task.count.month': TaskReportCtrl.getOrgTaskCountMonth,

    'org.task.count.month.prev': TaskReportCtrl.getOrgTaskCountPrevMonth,
    'org.task.closed.count.yoday': TaskReportCtrl.getOrgTaskClosedCountToday,
    'org.task.closed.count.week': TaskReportCtrl.getOrgTaskClosedCountWeek,
    'org.task.closed.count.month': TaskReportCtrl.getOrgTaskClosedCountMonth,
    'org.task.closed.count.month.prev': TaskReportCtrl.getOrgTaskClosedCountPrevMonth,

    'org.task.user.closed.count.month': TaskReportCtrl.getOrgTaskClosedCountUserMonth,
    'org.task.user.closed.count.month.prev': TaskReportCtrl.getOrgTaskClosedCountUserPrevMonth,

    'org.task.closed.monthly': TaskReportCtrl.getOrgTaskClosedMonthly,
    'org.task.closed.monthly.prev': TaskReportCtrl.getOrgTaskClosedMonthlyPrevYear,

    'org.task.user.closed.monthly': TaskReportCtrl.getOrgTaskClosedUserMonthly,

    'org.task.client.closed.monthly': TaskReportCtrl.getOrgTaskClosedClientMonthly,
    'org.task.client.closed.monthly.prev': TaskReportCtrl.getOrgTaskClosedClientMonthlyPrevYear,


};


    
```

API
```ts
router.post("/api/reports", AuthCtrl.checkUserIdToken, upload.none(), StatisticCtrl.getStatistics);
```

SAMPLE code
```ts


export const getReports = async (req: any, res: Response, next: NextFunction) => {
    let fields = null;
    if (req.query.fields) {
        fields = req.query.fields.split(',');
    }
    const tasks: any = {};
    if (fields && fields.length) {
        fields.forEach((field: string) => {
            tasks[field] = (cb: any) => {
                if (REPORTS[field]) {
                    (async () => {
                        cb(null, await REPORTS[field](req, res, next) || 0);
                    })();
                } else {
                    cb(new Error('Field not present : ' + field));
                }
            }
        });
        asynk.parallel(tasks,
            (err: any, results: any) => {
                if (err) {
                    console.error(err);
                    return res.status(500).send({ message: "Error on report query", data: err })
                }

                res.send({ message: 'Report query Success', data: results });
            })
    } else {
        res.send({ message: 'No data', data: {} });
    }
};




```
