```
store = {
    session: {},
    singleImage: { //optional
            imageData,
            user: {userData of whoever uploaded image},
            comments: {
                normalizedComments,
                user: {user who left review}
            },
            optionalOrderedList: []
        },
    allImages: [array of images for the splash page potentially, or all images for a specific album]
}
```