## Make your way to https://make.preview.powerapps.com/
Create your App (Optional at this stage, you’ll have another opportunity to do this later)
![1](https://user-images.githubusercontent.com/120591398/207665949-2a006104-91b9-467d-a646-8c45bfe5a671.png)

Create and name your canvas application
 
![2](https://user-images.githubusercontent.com/120591398/207666004-1aa8c448-66a8-4d48-a223-ee7ca7647789.png)

## Creating a list
If you did not begin with creating an app, you can start here. Make your way to https://make.preview.powerapps.com/

Click the 9 dots in the form of a box at the upper left corner of the screen
 
![3](https://user-images.githubusercontent.com/120591398/207666151-40f5873b-c92b-4504-bc00-0c84d24251d2.png)

Select SharePoint, and select create
 
![4](https://user-images.githubusercontent.com/120591398/207666175-af42a483-3f14-4c66-be4f-81a8b54e4a5c.png)

Next, select lists
 
![5](https://user-images.githubusercontent.com/120591398/207666201-4ad11aca-5b92-49b2-a6e1-90bc0531f847.png)

From here, you can create your list

![6](https://user-images.githubusercontent.com/120591398/207666508-baad0e30-9d9c-4a34-a55f-5fdf0839e7bb.png)

Once you’ve selected blank list, you can name your list and select where to save it to. 
 
![7](https://user-images.githubusercontent.com/120591398/207666524-e3572dbb-4cfc-4ebf-afc3-7d120f8292f2.png)

Now that you have your list, you can add columns that fit your requirements. For this example, we’ve created the following columns: 
Details – Data Type is Yes or No
Price – Data Type is Numbers -> Currency
Availability – Data type is Date without Time
Color – Data type is allowing you to select one of three premade options

![8](https://user-images.githubusercontent.com/120591398/207666538-756e4a4c-5745-4a41-8c43-cd22f17e1202.png)

Next, we can integrate this into the app we’ve already created, or you can create an app from here. 
*Note that it may take a few moments for previously created PowerApps to appear
![9](https://user-images.githubusercontent.com/120591398/207666562-5ba1ffa0-67c9-4cb6-97c7-a5f55a9b2304.png)
 
If you followed along, your PowerApps application should look something like this:
 
![10](https://user-images.githubusercontent.com/120591398/207666733-2fbc2982-9f5a-4c9e-81ee-c8015fc16f37.png)

## Renaming, removing, and adding columns
To make a change to the columns aka fields, (details, availability, price ect.) open the tree view tab -> detailScreen1 -> DetailForm1 -> select the specific column. From this menu you can rename and remove  
 
![11](https://user-images.githubusercontent.com/120591398/207667064-bddadc5c-e272-4624-a1db-97e61ab8cd79.png)

You can also add fields or view their properties by accessing the field tab on the right side once you’ve selected a field. 
  
![12](https://user-images.githubusercontent.com/120591398/207667088-c921ec25-4832-468a-9cfc-f4013eeaf7e2.png)

## Setting conditional values
Here is an example of setting a conditional value. Here, we are going to only allow price, availability and color to be seen if the details choice “yes” has been selected. First, navigate to DetailScreen1 -> DetailForm1 -> Price_DataCard1 -> DataCardValue3. *note this may be slightly different depending on the order in which you added your columns(fields). 

Once you’ve selected DataCardValue3, click the dropdown box at the top left and select visible. Once you’ve done that, enter in the formula: If(DataCardValue2.Value = true, true).
Repeat this step for Availability and Color.
  
![13](https://user-images.githubusercontent.com/120591398/207667181-9684231d-5c83-4937-ac27-b7c17a8ba349.png)

### This is how the application will appear with the details on: 
 
![14](https://user-images.githubusercontent.com/120591398/207667227-dba997a2-fa71-4e31-8b92-f769e8274cca.png)

### Details off:  

![15](https://user-images.githubusercontent.com/120591398/207667248-75c2a44d-5bd4-4426-bb6c-c29a95b1d606.png)

## Save and publish: 
To save and publish, click save at the upper right corner. Then select publish
 
![16](https://user-images.githubusercontent.com/120591398/207667293-dc52350e-2dff-4175-9e21-bf3317accc88.png)

Confirm that all details function the way you’ve intended them to and then select publish this version
![17](https://user-images.githubusercontent.com/120591398/207667345-4eadace2-f8ae-449a-8145-5681788b118d.png)

## Use the Default Form 
From your list in SharePoint, open the settings page (by selecting the gear icon near the upper-right corner), and then select List Settings.

Under General Settings, select Form Settings.

On the Form Settings page, select one of these options, and then select okay.
 - Use the default SharePoint form - When a user opens your list and selects New in the command bar, the default form for the list will appear.
 - Use a custom form created in PowerApps - When a user opens your list and selects new in the command bar, your custom form will appear. (As an alternative, you can publish the form again in PowerApps.)

You can toggle back and forth between options, as needed. 

![18](https://user-images.githubusercontent.com/120591398/207677385-f3528307-5e2e-4d7f-bfec-20794623a62b.png)

## Delete the custom form 
From your list in SharePoint, open the settings page (by selecting the gear icon near the upper-right corner), and then select List Settings.

Under General Settings, select Form Settings.

On the Form Settings page, select Use the default SharePoint form, and then select delete custom form. 
![19](https://user-images.githubusercontent.com/120591398/207677962-6c5b9e38-0ed8-472d-9e0c-61eac9d140ad.png)

## Q & A
Forms vs. apps
Q: How does a customized form differ from a standalone app that I create from SharePoint or Power Apps?

A: If you customize the form for a list, the form doesn't appear as an app in Power Apps Studio or Power Apps Mobile. You can open the form only from the list for which you created it.

Q: When should I customize a form to manage data in a list, and when should I create a standalone app?

A: Customize a form if you want your users to manage data without leaving SharePoint (for example, in a desktop browser). Create an app if you want your users to manage data outside of SharePoint (for example, on a mobile device).

Q: Can I customize a form and create an app for the same list?

A: Yes.

Q: Can I customize a list and create an app using the same features?

A: Yes.

Q: Can I customize a form in an environment other than the default environment in my organization?

A: No.