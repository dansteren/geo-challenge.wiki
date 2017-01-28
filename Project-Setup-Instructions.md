## WARNING!!! Do NOT open Appcelerator Studio until step 4.

1. Clone repository into your Appcelerator Studio's Workspace directory.  This should create a subdirectory called geo-challenge within that workspace.

2. Download [tiapp.xml](https://raw.githubusercontent.com/wiki/dansteren/geo-challenge/config/tiapp.xml) and put it in the root of the project directory (geo-challenge).

3. Edit the tiapp.xml file with a text editor . (You should not have Appcelerator Studio open yet).  Remove the Following Lines from the file.
    * `<guid>e46a0431-4643-432d-9000-e66a60accfa7</guid>`
    * `<property name="appc-app-id" type="string">588ce8c2dc1672423c78e53b</property>`

4. Import Project into Appcelerator Studio.  Open Appcelerator Studio and select File -> Import -> Existing Folder as New Project.  Select the folder created when you cloned the repo (geo-challenge).   Project Type: Alloy - Primary & Mobile should be the only boxes selected.   Hit finish.