# Canvas Chrome Extension

## Developer Extension Installation Instructions

This is a Chrome extension only.

1. Clone the repo for [Canvas Code Grader](https://github.com/Canvas-Code-Capstone/Canvas-Code)
2. To install the extension, open chrome and go to chrome://extensions, where you can manage your extensions.
3. On the extension page in the top right, toggle the developer mode on
   <br> ![image](https://user-images.githubusercontent.com/32443614/217960734-9cb6a2aa-c5f1-4bee-9397-732fcdfb3094.png)
4. Click "load unpacked" button in the upper left-hand side of the screen.
   <br> ![image](https://user-images.githubusercontent.com/32443614/217960904-807cd526-7ea1-4827-91f6-bad387b19a21.png)
5. Go to the directory where you saved the repo and navigate to **Canvas-Code > frontend > canvas-chrome-ext > dist**
   and click *Select Folder*.
6. The extension will appear on the extension page as *Canvas Code Grader*. <br> 
![image](https://user-images.githubusercontent.com/32443614/217960987-40cb5af2-5c49-4a58-8d5a-f2bf24f4c23d.png)
   
If for some reason you get an error saying manifest.json can't be found make sure you've run `npm run build` while in **Canvas-Code > frontend > canvas-chrome-ext** to populate the dist folder so it contains the manifest.json file. Extensions are loaded by using this file in chrome.

### Additional notes

1. To make the extension appear as an icon in chrome, click the extension icon in the top right of the browser and pin
   the extension. <br>![image](https://user-images.githubusercontent.com/32443614/217961015-2431ab5b-4805-44dd-8585-9fc982a5c12d.png)
2. When making changes to the extension you will have to go to the extensions page and hit the "update" button in the
   top left of window after each iteration.
3. To debug the extension right-click the window and hit inspect page and then select console. There should be messages
   that appear during usage of the extension.
4. Other extensions may influence the use of this extension, like adblocker or video playback speed extensions. Some other extensions may cause unknown errors. To remedy this, turn off other extensions if you believe they are interfering with the program.
