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
    state: { type: String, trim: true, }, // rejected, pending, approved
    isGranted: { type: Boolean },
    comment: { type: String, trim: true, },
    file: { type: String, trim: true, },
}, { timestamps: true });

```