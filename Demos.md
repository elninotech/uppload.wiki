# Automated demo

You can also programatically upload a file using Uppload. For example, the following code fetches an image from Mashape's meme generator API and uploads it to your server:

```js
fetch("https://ronreiter-meme-generator.p.mashape.com/meme?meme=Baby+Godfather&font_size=50&font=Impact&top=Thanks+m&bottom=Later", {
    method: "GET",
    headers: new Headers({
        "X-Mashape-Key": "API_KEY"
    }),
    mode: "cors"
})
    .then(response.arrayBuffer())
    .then(buffer => {
        let binary = "";
        [].slice.call(new Uint8Array(buffer)).forEach(byte => binary += String.fromCharCode(byte));
        const file = "data:image/jpeg;base64," + window.btoa(binary);
        new Uppload({
            endpoint: "/upload_backend"
        }).uploadFile(file)
            .then(fileUrl => {
                console.log(`File uploaded: ${fileUrl}`);
            })
            .catch(error => {
                console.error("Error from server", error);
            });
    })
    .catch(error => {
        console.error("Error in fetching file", error);
    });
```