## Doing it manually
If you hate using GUI's, you can also overwrite your courses images using code:
```
let coursePimper = new CoursePimper();
coursePimper.inject();
coursePimper.update([
        {
            "course": "French",
            "image" : "https://i.imgur.com/c7GOFJv.jpg",
        },
        {
            "course": "English",
            "image" : "https://i.imgur.com/c7GOFJv.jpg"
        }
]);
```
## Random cats
Random cats. Every time you refresh the page!
```
let coursePimper = new CoursePimper();
coursePimper.inject();

let toledo = new Toledo();
toledo.onCoursesLoaded(() => {
    coursePimper.catify();
});
```