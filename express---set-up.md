First, we need to create a root folder for our application.

<div class="command">
mkdir webapp
</div>

Inside of the folder, we need to create <span class="filename">package.json</span> file that will store some meta information about our application. We can create this file by hand but the quickest way is to let <span class="filename">npm</span> handle this initialization for us. 

<div class="command">
npm init
</div>

This command will trigger a sequence of question about our project such as author name, licence etc... We just keep it blank for now and answer yes to the final question. Once completed, we should see a new file <span class="filename">package.json</span> in our root folder which should contain text like this.

<br><br>
<i>/package.json</i>
<pre><code class="JSON">
{
  "name": "webapp",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC"
}
</code></pre>

Next step is to create a file that will contain a code of our application. We can an arbitrary name for this file but it is usually named <span class="filename">app.js</span> so let's just stick with that. Furthermore we need to install the actual express module which can be done, again, via npm.

<div class="command">
npm install express --save 
</div>

We are using save flag here so that the installed module is automatically included in our project dependencies which can be later used to recreate the project without the need of keeping it. If the installation was successful, we should see this module being added to the dependencies inside of <span class="filename">package.json</span>, which should look like this (note that the version you see in your file may differ from one that is here).

<br><br>
<i>/package.json</i>
<pre><code class="JSON">
{
  "name": "webapp",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC",
  "dependencies": {
    "express": "^4.16.3"
  }
}
</code></pre>

This is it the minimal setup we need to do before we can start coding out application. Now we can open the <span class="filename">app.js</span> file and create our first working server.

First thing to do is to load the express module into our program and store it in some variable (it is usually a good practice to name the variable after the module).

<pre><code class="JavaScript">
const express = require('express');
</code></pre>

Then we need to create an object representing our express application.

<pre><code class="JavaScript">
const app = express();
</code></pre>

Next we define our application to listen for an incoming requests with specific HTTP method and a specific url pattern.

<pre><code class="JavaScript">
app.get('/', (req, res) => {
  res.send('Hello Express!!!');
});
</code></pre>

Here we are listening for HTTP GET method and url that is just '/'. Our app.get method is triggered every time that the mention requests comes to the server and it takes a callback function as an argument with two parameters, req - representing a request object and res - representing a response object. Right now this callback doesn't do much, it just sends a plaint text response back to the browser. 
<br><br>
Last thing to do is to set our application to listen on a specific port. For that we need to pass a port number which can be either hard-coded or taken from environment variable if it has been specified. We will go with port 3000 in this example, but later we will see that it can be handy to let the environment specify this value it for use (once we will be pushing the application from the localhost to the internet).

<pre><code class="JavaScript">
app.listen(3000, () => {
  console.log(`Server started on port 3000...`);
});
</code></pre>

The whole <span class="filename">app.js</span> file should look like this now.

<br><br>
<i>/app.js</i>
<pre><code class="JavaScript">
const express = require('express');

const app = express();

app.get('/', (req, res) => {
  res.send('Hello Express!!!');
});

app.listen(3000, () => {
  console.log(`Server started on port 3000...`);
});
</code></pre>

Right now, we are ready to start our server. All we need to do is to run is as a normal piece of node code.

<div class="command">
node app.js
</div>

If everything went well, we should see message <i>Server started on port 4000...</i> being printed in terminal and if we navigate our browser to the correct address <i>http://localhost:3000</i> then we should see an empty page with just one line of text saying <i>Hello Express!!!</i>. If you can see both of the messages, in terminal as well as in the browser then you have one (although very simple) running node server.

