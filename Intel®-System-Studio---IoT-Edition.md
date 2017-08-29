## How to set up and run the example code

This sample is already one of the IoT examples included in Intel® System Studio. To start using it, follow these steps:

1. From the main menu, select **Intel® IoT > Import IoT Examples**.<br>
![](https://github.com/w4ilun/how-to-code-samples/blob/master/images/cpp/import-iot-examples.png)
2. Expand the tree view for **C++ > How To Code Samples > Equipment Activity Monitor** and click **Import Example**.<br>
![](https://github.com/w4ilun/how-to-code-samples/blob/master/images/cpp/click-how-to-code-samples.png)
3. Select your developer board from the selection window then select **Next**.<br>
![](https://github.com/w4ilun/how-to-code-samples/blob/master/images/cpp/select-board.png)
4. Select **Intel® IoT C/C++ project** from the Select a project type window then click **Next**.<br>
![](https://github.com/w4ilun/how-to-code-samples/blob/master/images/cpp/select-project-type.png)
5. Select **Yocto** from the Selct target OS dropdown menu then click **Next**.<br>
![](https://github.com/w4ilun/how-to-code-samples/blob/master/images/cpp/select-os.png)
6. The next tab will ask for connection name and target name. If you do not know these click **Search Target**.<br>
![](https://github.com/w4ilun/how-to-code-samples/blob/master/images/cpp/search-target.png)
7. Select your Edison from the dropdown list. Select **OK**.<br>
![](https://github.com/w4ilun/how-to-code-samples/blob/master/images/cpp/search-target.png)
8. Your connection name and target name should be filled in. Select **Finish**.<br>
![](https://github.com/w4ilun/how-to-code-samples/blob/master/images/cpp/finish-target.png)
9. A new window will open for you and you will need to choose a name for your project and click **Next**.<br>
![](https://github.com/w4ilun/how-to-code-samples/blob/master/images/cpp/enter-project-name.png)
10. Your project source files will now be available on the on the upper left of your IDE by default.<br>
![](https://github.com/w4ilun/how-to-code-samples/blob/master/images/cpp/project-src-imported.png)

## Configuring the example for your hardware kit

To configure the example for the specific hardware kit that you are using, either Grove\* or DFRobot\*:

1. From the main menu, select **Project > Properties** dialog box is displayed.
![](https://github.com/w4ilun/how-to-code-samples/blob/master/images/cpp/click-project-properties.png)
2. Expand the section **C/C++ General**. <br>Click on the **Paths and Symbols** sub-section, and click on the **Symbols** tab.
![](https://github.com/w4ilun/how-to-code-samples/blob/master/images/cpp/click-gen-path-symbols.png)
3. Now click on **GNU C++**, and click on the **Add** button.
![](https://github.com/w4ilun/how-to-code-samples/blob/master/images/cpp/click-gnupp-add.png)
4. In the **Name** field, enter "INTEL_IOT_KIT". In the **Value** field, enter either "GROVEKIT" (this is the default) or "DFROBOTKIT", depending on which hardware kit you wish to use.
![](https://github.com/w4ilun/how-to-code-samples/blob/master/images/cpp/add-name-and-var.png)
5. Your new name symbol and value will now be displayed. Click **OK**.
![](https://github.com/w4ilun/how-to-code-samples/blob/master/images/cpp/name-var-ok.png)
6. Another dialog box will appear asking to rebuild project. Click **OK**.
![](https://github.com/w4ilun/how-to-code-samples/blob/master/images/cpp/path-symbol-rebuild-ok.png)
