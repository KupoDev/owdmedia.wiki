# IMPORTANT BACK UP ALL FILES IN BLUEHOST BEFORE ATTEMPTING TO DEPLOY 

Angular-CLI has a built in compiler that will facilitate and generate all files needed to deploy to any webhost with a single command. 

On Windows CMD go to the path where the project is cloned. 

Run the following command 

`ng build --prod --output-hashing none`

This will start to compile and minimize all files in to a single directory called **Dist**, here you can find all compiles needed to deploy to bluehost or any other host. 

## Steps

1. Run `ng build --prod --output-hashing none`
2. Back up all files in **public_html** in bluehost directory
3. Copy all files inside of **Dist** directory
4. Replace all files in **public_html** with the files from **Dist**
5. Add any new images to the assets folder if they were not added during local development 
6. Refresh browser new changes should reflect immediately 


