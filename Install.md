# Building your own box

You should find this project fairly easy to recreate. If you run into any trouble, feel free to open an issue.

## The Sheet

### Creating the sheet

1. [Find the spreadsheet here.](https://docs.google.com/spreadsheets/d/1BCIeMgrSKmTzj2HvcG4cfiwgFYYceMNEe1QAbMFjtNQ/edit?usp=sharing)
2. Make a copy of the spreadsheet (File > Make a copy)
3. Note the id of the spreadsheet to use in the `NodeSheetAPI` script.

### Attaching moveRows to the sheet

1. On your copy of the sheet navigate to Google Apps Script (Extensions > Apps Script)
2. Rename `Code.gs` to `moveRows.gs`
3. Paste the contents of the [`moveRows.gs script`](https://github.com/ethankrein/OurBox/blob/main/AppsScripts/moveRows.gs) here. If using Hyde's original version, configure as necessary.
4. Next to Run and Debug there is a dropdown menu. Choose 'installOnEditTrigger' and click run.

### Using the NodeAPI

1. Go to the [Google Scripts](https://script.google.com/home) home page.
2. In the top left, click 'New Project'.
3. Name the project to your preference.
4. Rename `Code.gs` to `NodeSheetAPI.gs` 
5. Paste the contents of the [`NodeSheetAPI.gs script`](https://github.com/ethankrein/OurBox/blob/main/AppsScripts/NodeSheetAPI.gs) here.
6. Adjust the variables as needed. Ensure you paste the id of your spreadsheet into the script.
7. Deploy the script by using the 'Deploy' button in the top right corner.
8. Execute as yourself and set access to 'Anyone'.
9. Note the url for use later in the `ourbox` sketch.

## The Box

### Parts

- [Mini Thermal Receipt Printer](https://www.adafruit.com/product/597)
- [Blue LED Pushbutton (16mm)](https://www.amazon.com/dp/B01G00GHQY)
- [NodeMCU Esp8266 Dev Board](https://www.amazon.com/dp/B07HF44GBT/)
- [9V 2A DC Power Supply](https://www.amazon.com/dp/B092V92YLW)

### Assembly

The parts are connected according to the following schematic.

![OurBox Schematic](https://user-images.githubusercontent.com/33592564/155032498-aa4b0201-cf49-44b0-9f6b-753a08dd3992.png)

### Uploading the sketch

1. Install the [WifiManager](https://github.com/tzapu/WiFiManager) and [HTTPSRedirect](https://github.com/electronicsguy/HTTPSRedirect) libraries.
2. Configure the options of the `HTTPSRedirect` library.
3. Upload the [`ourbox.ino`](https://github.com/ethankrein/OurBox/blob/main/arduino_sketch/ourbox.ino) sketch.