To be able to see the Mdi Control in your toolbox follow the steps below
1. In Solution Explorer, right-click the project node and click Add Reference.
2. In the Add Reference dialog box, browse to the dll in the packages folder in this attached project.
3. Select the tab control dll, and then click OK. Tip.
4. Right-click on toolbox
5. select "Choose Items"
6. Browse to that DLL again.
7. Select the TabControl

### Parts of the Tab Control
The tab is composed of the following areas from left to right:
* TabPadLeft
* Icon
* Text
* CloseButton
* TabPadRight

Most customizations are made through properties. All the properties are in the TabControl, and some of them are in the TabPage, so you can change some appearance on each specific tab.

The icon and the text in the tab are the Icon and Text properties of the form, respectively. All the colors in the control can be changed. The close button in the tab can be replaced by an image. The TopSeparator, the tab icon, the tab Close button, and the control buttons can be displayed or not. And there is a lot more. Look at the control to see what’s possible.

The tab shape can be changed by the GetTabRegion event. The tab background can be OwnerDraw by the event TabPaintBackGround, and the border can be handled by the event TabPaintBorder. The events occur in the order mentioned.