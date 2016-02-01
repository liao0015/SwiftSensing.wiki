<h4>Program arduino using Javascript</h4>
<p>This is achieved using <a href="https://nodejs.org/en/">node.js</a> and <a href="https://github.com/rwaldron/johnny-five">johnny-five</a> </p>
<ol>
<li><a href="https://nodejs.org/en/">Install Node.js</a></li>
<li><a href="http://johnny-five.io/platform-support/">Setup arduino board</a></li>
<li><a href="https://github.com/rwaldron/johnny-five">Install Johnny-Five for your project</a></li>
</ol>
<p>You can find the source code <a href="https://github.com/liao0015/Arduino-one">here.</a></p>
<p>Once you cloned the source code to your computer:</p>
<ol>
<li>Connect your arduino board to your computer through USB</li>
<li>Open arduino IDE on your computer, go to "File"->"Examples"->"Firmata"->"StandardFirmata"</li>
<li>Click the "Upload" button and wait till the upload finishes</li>
<li>Open Terminal and change the working directory to your cloned project folder</li>
<li>Enter "node app.js"</li>
<li>Press your fingers on the temperature sensor, in a few seconds, you will see temperature values show up in terminal</li>
<li>Move the alcohol sensor close to the opening of a wine bottle/beer bottle/rubbing alcohol, in a few seconds, you will see alcohol values show up in terminal</li>
</ol>