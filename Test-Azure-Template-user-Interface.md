### Using the Portal UI Editor
1. Start the [SandBox Blade](https://portal.azure.com/?feature.customPortal=false#blade/Microsoft_Azure_CreateUIDef/SandboxBlade)

    **Note:** Additionally we can use the [Azure Resource Visualizer](http://old.armviz.io/#/) with limited features

2. Choose the Portal UI Editor
2. Paste your creatUIDefinition.json contents into the editor
3. Click Preview which will take you to the Azure Portal in Development Mode. Note that the blades are not displayed exactly the same as when used with a template. The row of tabs at the top is missing; the button at the bottom is always OK. 
4. To obtain the JSON to use in a parameter file, when you get to the Summary blade, press F12 (Chrome) and then go to the console to copy the JSON.