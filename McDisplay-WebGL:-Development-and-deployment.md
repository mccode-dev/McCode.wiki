## Development
Open McCode/tools/Python/mcdisplay/webgl in an IDE, VSCode is recommended. 

You can test webgl without going through mcgui(saving time) by doing the following:
- To run code use the command "npm run dev" in the terminal.


## Deployment
- Run the command "npm run build" this generates the "dist" directory, that contains "index.html" and a directory "assets" that holds minified js and css files.
- Run the command "npm install" in the terminal, this will update the dependencies specified in package.json, by generating the "node_modules" directory. 
- Commit your changes including node_modules and dist