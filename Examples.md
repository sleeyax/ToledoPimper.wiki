## Doing it manually
If you hate using GUI's, you can also overwrite your courses images and titles using code:
```
toledo.onCoursesLoaded(() => {
    let coursePimper = new CoursePimper();

    coursePimper.update([
        {
            "course": "French",
            "image" : "https://i.imgur.com/c7GOFJv.jpg",
            "title": "Je ne comprend pas"
        },
        {
            "course": "English",
            "image" : "https://i.imgur.com/c7GOFJv.jpg"
        }
    ]);
});
```
NOTE: Cover images are _not stored locally_ when using this method!

## Random cats
Random cats. Every time you refresh the page!
```
toledo.onCoursesLoaded(() => {
    let coursePimper = new CoursePimper();
    coursePimper.catify();
});
```