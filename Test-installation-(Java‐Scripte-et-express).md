## Test JS et node.js
Pour tester si node.js et JS fonctionnent correctement, j'ai fait une petite fonction de parcour de tableau et de calcule.

```JS
function test(numbers) {
    let product = 1
    for (let i = 0; i < numbers.length; i++) {
        product *= numbers[i]
    }
    return product
}

let numbers = [1,2,3,7,1]

console.log(test(numbers))
```

## Test express
Pour tester si express fonctionnent correctement, je suis allé sur le site [doc express](https://expressjs.com/en/starter/hello-world.html) et j'ai testé le programe "Hello world!"

```JS
import express from 'express';
const app = express();
const port = 3000;

app.get('/', (req, res) => {res.send('Hello World!')});

app.listen(port, () => console.log(`Listening on port http://localhost:${port}/`));
```