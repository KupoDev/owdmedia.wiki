The way the new logic works on creating dynamic galleries is done by 2 main elements.  

* `carousel.json` file that stores as a local database all image filenames grouped by a assigned name ej `wo886-waite`  
 ```    
     "wo886-waite": {  
            "1": "900044.png",  
            "2": "9444464.png",  
            "3": "5633229.png",  
            "4": "5458948.png"  
        },  
```
  

* `<a routerLink=/carousel/wo2658-scolari2` this is way Angular handles its internal routes and by passing the ID as a subroute to the carousel endpoint will generate a carousel with the images associated with the ID in this case of the example would be `wo2658-scolari2scolari2`


To add a new carousel gallery simply go to the end of the carousel.json file using the same format (its highly case sensitive) due to json format, add the **ID** of the new carousel and then the names of the images that will be stored in the /src/assets/carrousels directory 


To display this new gallery in the desired HTML gallery add a `<a routerLink>` with the created ID  
Example:  

```
<div>
    <div class="wsite-image wsite-image-border-none "
        style="padding-top:10px;padding-bottom:10px;margin-left:50px;margin-right:0;text-align:center">
        <a routerLink='/carousel/woXX-test-gallery'>
            <img src="../../../assets/galleries/4561087.png?73" alt="Picture"
            style="width:auto;max-width:100%" />
        </a>
        <div style="display:block;font-size:90%">woXX TEST GALLERY</div>
    </div>
</div>
```