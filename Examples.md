## Change existing covers using code only
```
toledo.onCoursesLoaded(() => {
    let coursePimper = new CoursePimper();

    coursePimper.update([
        {
            "course": "French",
            "image" : "https://i.imgur.com/c7GOFJv.jpg"
        },
        {
            "course": "English",
            "image" : "https://i.imgur.com/c7GOFJv.jpg"
        }
    ]);
});
```
NOTE: Cover images are _not stored locally_ when using this method!
## Change course cover titles
You can change course titles by specifying the `title` option.
```
toledo.onCoursesLoaded(() => {
    let coursePimper = new CoursePimper();

    coursePimper.update([
        {
            "course": "French",
            "title": "Je ne comprend pas"
            "image" : "https://i.imgur.com/c7GOFJv.jpg"
        },
    ]);
});
```
NOTE: Cover images or titles are _not stored locally_ when using this method!
## Sleeyax's setup
The following code will load all stored course cover images, add all graphical controls and then overwrite the title of a single course.
```
toledo.onCoursesLoaded(() => {
    let coursePimper = new CoursePimper();

    coursePimper.update([
        {
            "course": "French",
            "title" : "Je ne comprend pas"
        }
    ]);

    toledo.onCourseSettingsLoaded(() => {
        coursePimper.insertControl();
    });

    let pimper = new Pimper();
    pimper.insertSettingsMenu(function(elemToAppend) {
        coursePimper.updatePimperSettingsMenu(elemToAppend);
    });
});
```
## Random cats
Random cats. Every time you refresh the page!
```
toledo.onCoursesLoaded(() => {
    let coursePimper = new CoursePimper();
    coursePimper.catify();
});
```
## Display current time in side-panel
```
toledo.onCoursesLoaded(() => {
    let clock = new Clock();
    clock.insert();
});
```