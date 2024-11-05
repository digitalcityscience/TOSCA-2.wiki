This manual shows you how to upload data into TOSCA.

What to check before starting your data upload into TOSCA: 
* Make sure your geospatial data is in the folder 'geospatial data folder' below.
![image](https://github.com/user-attachments/assets/04138ef5-2a2e-45b3-80f6-99fc2836551a)

## Log in to Geoserver
1. Go to http://localhost:8080/geoserver/ to log in to your Geoserver. Your username and password are in the .env file for you to check. It is highly recommended to change the default username and password.

![28](https://github.com/user-attachments/assets/7b693528-bf3d-487f-a036-fb711d257708)

2. The first step is to go to the 'Geofence Data rules' on the bottom left -> 'Add new rule' -> Click 'Save'.
![image](https://github.com/user-attachments/assets/d837caae-4ecf-4c44-9518-8109d199df2a)

![image](https://github.com/user-attachments/assets/59412ebd-623f-4d2e-8de7-75909dcce848)

![image](https://github.com/user-attachments/assets/34def7f5-85ad-4697-bb4b-e00c89b2b69e)

If you forget to do this at the beginning, do the following steps and repeat Step 2: Click on 'Geofence' -> Click on 'Invalidate -> Repeat Step 2.

3. Once you have logged in, you will notice on the left of the page '**Workspace**', '**Store**' and '**Layers**'. These are the most important things you need for uploading your data.
<img width="1278" alt="29-2" src="https://github.com/user-attachments/assets/6a24509c-6f2b-4486-a1bc-c836fd19e90d">

## Add a Workspace
4. To add a group under which you want to different layers (for example, 'Solid_waste_management'), click on 'Workspace'-> 'Add new Workspace' -> Assign a name (eg. 'Solid_waste_management' (make sure there are no spaces in this name)), and copy the same name in 'Namespace URI' -> Save.

![32](https://github.com/user-attachments/assets/20f1b248-c0fa-4fb0-b398-f377b02dcadb)

5. If you refresh your tool (http://localhost:8181/) now, you will see this appear on the left panel. You will notice that there are no layers under it.

![34](https://github.com/user-attachments/assets/d4554d51-1bce-4efa-bdbd-269cccb56d9c)

## Add a store

6. The next step is to add a 'Store'. 

<img width="1278" alt="35-2" src="https://github.com/user-attachments/assets/7201cb49-0873-4fcb-8464-310c4e989ea1">

7. Go to 'Store' -> 'Add new Store' -> Choose your datatype (eg. 'Shapefile') 

<img width="1278" alt="36-3" src="https://github.com/user-attachments/assets/3a55bca0-c0f1-4a78-bd99-5ea031ad5840">

8. Choose a Workspace to which you want to add the layer.

![38](https://github.com/user-attachments/assets/807b3cab-3116-4c3e-a93f-59d89cb1b18d)

Give a name to the layer under 'Data source name' and 'Description'.

## Choose the layer

9. Click on 'Shapefile location' -> Browse 

![40](https://github.com/user-attachments/assets/af9d3e0d-cac6-4ef3-b15f-46ad0dd1abd7)

10. Choose ' \ ' -> '\mnt' 

<img width="1278" alt="41-2" src="https://github.com/user-attachments/assets/d56ed38b-e9be-4e58-b62f-85ff9f6d3845">

11. Choose the layer you want to add

![43](https://github.com/user-attachments/assets/89fe951f-98a3-4caf-9744-bb16941effc7)

## Publish your layer

12. Once you have added your layer, you can choose if you want to publish it right away, or later. To publish your layer, click on 'Publish'.

<img width="1277" alt="45-2" src="https://github.com/user-attachments/assets/a0a823e0-dbae-4fff-b01e-d7db0e0c891c">

13. Go down to 'Bounding boxes'-> Under 'Native bounding box', click on 'compute from data' -> Under 'Lat/Lon Bounding box' click on 'compute from native bonds' -> Click save.

![47](https://github.com/user-attachments/assets/aafe457e-520d-4cdf-95e7-92aedbbf96b8)

14. refresh your tool, your layer should appear under your chosen Workspace.

![51](https://github.com/user-attachments/assets/6aa4af4d-5478-452a-aa76-66e4c5b8826f)


