You might happen to find a TV that does not respond to the patterns that **TV KILL** sends.  
If you can determine the off-pattern and the IR frequency of a TV that isn't supported yet (the pattern should be expressed in periods of the carrier frequency), you can easily add them to **TV KILL**.

##Importing the Project and opening the Brand.java class
The first thing you'll have to do in order to add patterns to the application is to clone and import the **TV KILL** project into an IDE of your choice (preferably Android Studio). Once you've done that, you'll have to open and edit the Brand.java class.  
This class also contains a lot of methods and objects that we don't have to worry about when we want to add a new pattern, so just try to find the section where all the brands are decelerated. 

#Adding a new Brand
If the brand of the TV you found is not listed in the "brands"-tab, the best way of adding its pattern is to create a new private static Brand object in the applications Brand.java class.

> Note: Just because a TV is not listed in the "brands"-tab does not necessarily mean that it does not respond to any of the patterns. For example, the brand "LOEWE" is not listed, but TVs of this brand do turn off when you use the universal mode, since they also respond to patterns from other brands.

###1. Adding a new Brand object
Scroll down to the deceleration of the last Brand. You can add your new Brand here.  
The constructor of the Brand class requires two parameters:  
1. A String containing the name of the brand  
2. An Array of off-Patterns for the TVs of the brand  

So go ahead and create a new private static Brand:
```java
private static Brand my_brand = new Brand(
        "My Brand",
        new Pattern[] {
                //We'll add the patterns here
        }
);
```
Now that we have created our brand. We can now add patterns to it as explained in the "Adding patterns to an existing brand" section.
###2. Adding the new Brand to the *allBrands* array
Once we have decelerated our Brand, we must add it to the Array that contains all brands known to the application.  
You should find this *allBrands* array right after the last brand deceleration:
```java
//Array containing all brands
private static Brand[] allBrands = {samsung,sony,lg,panasonic,philips,nec,sharp,jvc,toshiba,mitsubishi,vizio,rca};
```
We can now simply append our brand to this array:
```java
//Array containing all brands
private static Brand[] allBrands = {samsung,sony,lg,panasonic,philips,nec,sharp,jvc,toshiba,mitsubishi,vizio,rca,my_brand};
```
Congratulations! You Brand will now automatically be added to the "brands"-tab and its patterns will be transmitted in the universal and the repetitive mode.
#Adding patterns to an existing brand
If you find a TV form a brand that is already listed in the "brands"-tab, it would be best if you simply add your patterns to the existing brand.  
Go to the Brand.java class and look for the deceleration of the brand you want to add patterns to.  
It should look similar to this:
```java
private static Brand random_brand = new Brand(
        "Random Brand",
        new Pattern[] {
                //Pattern 1 from http://www.fictional.irdatabase.org
                new Pattern(57603, new int[]{1,1,228,230,28,115,28,115,24},
                //Pattern 2 from http://www.fictional.irdatabase.org
                new Pattern(57603, new int[]{1,1,228,530,28,145,42,115,24})
        }
);
```
Now you can simply append a new Pattern object to the Pattern array in the brands deceleration.  
The constructor of the Pattern class requires two parameters:  
1. The patterns frequency in Hertz   
2. The alternating on/off pattern in periods of the carrier frequency  
So your patterns is *1,99,554,22,22* and your frequency is *40000Hz*, your patterns deceleration should look like this:
```java
new Pattern(40000, new int[]{1,99,554,22,22})
```
So let's add this pattern to the existing remote:
```java
private static Brand random_brand = new Brand(
        "Random Brand",
        new Pattern[] {
                //Pattern 1 from http://www.fictional.irdatabase.org
                new Pattern(57603, new int[]{1,1,228,230,28,115,28,115,24},
                //Pattern 2 from http://www.fictional.irdatabase.org
                new Pattern(57603, new int[]{1,1,228,530,28,145,42,115,24}),
                //Pattern 42 from http://www.another.fictional.irdatabase.org added by user55
                new Pattern(40000, new int[]{1,99,554,22,22})
        }
);
```
You should always add a comment that states the source of your pattern in order to avoid duplicates.
> Note: The patterns at the beginning of the array in the brands declaration have a higher priority than the ones at the end. Patterns that only work on a few TVs should therefore be placed further back.
#Testing and Contributing
Once you have added your pattern to **TV KILL** you can compile the application an test it on your Android device. If your new pattern works, we'd appreciate it if you would send us a pull request so that we can add your changes to the **TV KILL** repository.