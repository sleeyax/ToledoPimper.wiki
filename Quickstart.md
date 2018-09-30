The following code will be available by default when installing the script (without comments).
```
let toledo = new Toledo();

// Wait for courses to load
toledo.onCoursesLoaded(() => {
    let coursePimper = new CoursePimper();
    coursePimper.update();
    
    // Wait for course settings to load
    toledo.onCourseSettingsLoaded(() => {
        // Insert 'change cover' control
        coursePimper.insertControl();
    });
    
    // Insert global pimper settings menu
    let pimper = new Pimper();
    pimper.insertSettingsMenu(function(elemToAppend) {
        // Add course pimper settings to the menu
        coursePimper.updatePimperSettingsMenu(elemToAppend);
    });
});
```
## Screenshots
Here's what will be new on your homepage when you add the code above:<br><br>
![image 1](https://i.imgur.com/faXenDT.png)
<br>
![image 2](https://i.imgur.com/VfgQaTH.png)
<br>
![image 3](https://i.imgur.com/aYpcFi7.png)
<br>
![image 4](https://i.imgur.com/oT0zP4z.png)