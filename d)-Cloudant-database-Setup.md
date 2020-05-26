1. Go to your [IBM Cloud console](https://cloud.ibm.com/catalog) and search for Cloudant in the `Catalog`: 

![Cloudant](https://github.com/mentoring-new-tech/web-development-101/blob/master/resources/Cloudant.png)

2. Click in the Service. Select the region `Dallas` and choose the plan `Lite`, then fulfil the `Configure your resource` section like bellow:

![Cloudant Configuring](https://github.com/mentoring-new-tech/web-development-101/blob/master/resources/Cloudant_2.png)

3. Click `Create`. Wait a few minutes to your instance be provisioned. You'll be redirected to your instance page, if not you can click [here](https://cloud.ibm.com/resources) and under **Services** choose `Inventory-db`. Then click in the `Service credentials tab` and in the button `New credential`:

![Creating credentials](https://github.com/mentoring-new-tech/web-development-101/blob/master/resources/Cloudant_3.png)

4. Fulfil the pop-up like the following and click `Add`:

![Credentials](https://github.com/mentoring-new-tech/web-development-101/blob/master/resources/Cloudant_4.png) 

5. Click in `view credentials` and write down in your `.env` file your Cloudant's username and password:
```
PORT = 3000
CLOUDANT_USER = <YOUR_INSTANCE_USERNAME>
CLOUDANT_PW = <YOUR_INSTANCE_PW>
```

![env](https://github.com/mentoring-new-tech/web-development-101/blob/master/resources/Cloudant_5.png)

6. Click in the `Manage` tab and click in the `Launch Cloudant Dashboard`:

![Launch](https://github.com/mentoring-new-tech/web-development-101/blob/master/resources/Cloudant_6.png)

7. Click in the button `Create Database` and fulfil the form like the following:

![Creating Database](https://github.com/mentoring-new-tech/web-development-101/blob/master/resources/Cloudant_7.png)

8. With the `suppliers` database created and the `.env` file with the Cloudant's credentials you are ready to go!

## Challenge
Create a database for the `products` too. 