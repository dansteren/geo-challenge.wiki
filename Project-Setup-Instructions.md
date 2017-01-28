1. Clone repository into your Appcelerator Studio's Workspace directory.  This should create a subdirectory called geo-challenge within that workspace.

2. Download [tiapp.xml](https://raw.githubusercontent.com/wiki/dansteren/geo-challenge/config/tiapp.xml) and put it in the root of the project directory (geo-challenge).

3. Import Project into Appcelerator Studio.  Open Appcelerator Studio and select File -> Import -> Existing Fold as New Project.  Select the folder created when you cloned the repo (geo-challenge).   Project Type: Alloy - Primary & Mobile should be the only boxes selected.   Hit finish.

4. Edit the tiapp.xml file.  In Appcelerator the file will open a gui editor by default.  Select the tiapp.xml label on the bottom of the screen instead of "Overview" to manually edit the file.  Remove the Following Lines from the file.
    * `<guid>e46a0431-4643-432d-9000-e66a60accfa7</guid>` - found near the top.
    * `<property name="appc-app-id" type="string">588ce8c2dc1672423c78e53b</property>` - found near the bottom.