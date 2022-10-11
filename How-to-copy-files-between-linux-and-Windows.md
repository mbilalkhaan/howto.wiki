# How to copy files between Linux and Windows


**Linux Machine**
* Make sure you can SSH in to your Linux machine from Windows.

**On Windows Machine**

* Download and install MSI version of [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
* Open Powershell as administrator
* Set powershell path to the directory where Putty files are installed. (Default location is "C:\Program Files\PuTTY")


![image](https://user-images.githubusercontent.com/61678525/194974046-3e693e1f-e6c9-462f-a7ed-96768e8bfd31.png)

* Run pscp command to transfer files:


![image](https://user-images.githubusercontent.com/61678525/194973747-5dbc8eac-2b39-406d-8ede-f639b8723e1b.png)

In this case, **192.168.x.52:/tmp/File_to_Copy.txt** (Linux) is souce and **C:\Temp** is (windows) destination.





