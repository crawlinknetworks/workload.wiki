### Contact book module

API module : contact

**Model :** 

```
const schema = new mongoose.Schema({
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },
    category: { type: mongoose.Schema.Types.ObjectId, ref: 'categories' },
    name: String,
    desc: String,
    email: String,
    phone: String,
    address: String,
}, { timestamps: true });

```
**API:**

```
router.get("/api/contacts", AuthCtrl.checkUserIdToken, ContactCtrl.getAllContacts);
router.get("/api/contacts/:contactId", AuthCtrl.checkUserIdToken, ContactCtrl.getContact);
router.post("/api/contacts", AuthCtrl.checkUserIdToken, ContactCtrl.createContact);
router.put("/api/contacts/:contactId", AuthCtrl.checkUserIdToken, ContactCtrl.updateContact);
router.delete("/api/contacts/:contactId", AuthCtrl.checkUserIdToken, ContactCtrl.deleteContact);

```