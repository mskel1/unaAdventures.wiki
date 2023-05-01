Updating secrets through an array

```
client.connect; 
      const collection = client.db("unaAdventures").collection("user-info");
      let result = await collection.findOneAndUpdate( 
        { "_id": new ObjectId(req.body.id) }, {$push: {secrets: req.body.newSecret }} )

```


Redirecting with buttons
```
<form method="GET" action="/storyPage">
        <input type="submit" value="ready!" />
      </form>
```
```
app.get('/storyPage', async (req, res) => {

  let result = await cxnDB().catch(console.error); 

  
  res.render('story', {
    nameData : result
    });
```


Sending secrets through messaging
```
const nodemailer = require('nodemailer')
```
```
let transporter = nodemailer.createTransport({
    service: 'gmail',
      auth: {
        user: 'krisew10@gmail.com',
        pass: process.env.APP_PWD
      }
    });
  
    var mailOptions = {
      from: 'krisew10@gmail.com',
      to: request.phoneNumber + atCarrier, 
      text: request.message,
      subject: 'Sending Email using Node.js from unaAdventures app',
    };

```