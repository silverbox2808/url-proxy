const express = require("express");
const request = require("request");
const app = express();

app.get("/", (req, res) => {
  const target = req.query.url;
  if (!target) return res.send("Error: No URL provided");

  console.log("Proxying:", target);
  req.pipe(request(target)).pipe(res);
});

const port = process.env.PORT || 3000;
app.listen(port, () => console.log(`Proxy running on port ${port}`));
