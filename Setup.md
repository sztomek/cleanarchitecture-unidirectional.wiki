1. In order to compile the code on your computer, you'll need to create a firebase project first: [[https://console.firebase.google.com/]]

2. Add an Android application, fill in a package name (__remember that you'll need to use this as your applicationId in your app/build.gradle__) and add your debug keystore's SHA-1 fingerprint.

3. Enable Firebase Authentication in the console, make sure that __Email/password provider is ENABLED__. You can also configure Google provider if you want.

4. Enable Firebase Realtime Database. You can use the following rules:
```
{
        "rules": {
            "users": {
                "$user": {
                    ".read": "(auth != null && auth.uid === $user)",
                            ".write": "(auth != null && auth.uid === $user) || (root.child('users/'+auth.uid).exists() && (root.child('users/'+auth.uid+'/role').val() == 2) || (root.child('users/'+auth.uid+'/role').val() > data.child('role').val()))",
                            ".validate": "newData.hasChildren(['name', 'email', 'avatar']) && newData.child('name').val().length > 0 && newData.child('email').isString() && newData.child('avatar').isString()",
                }
            },
            "timezones": {
                "$user": {
                    ".read": "(auth != null && auth.uid === $user)",
                            ".write": "(auth != null && auth.uid === $user)",
                            ".indexOn": [".value", "name", "diff"],
                    "$timezone": {
                        ".validate": "newData.hasChildren(['name', 'city', 'diff']) && newData.child('name').isString() && newData.child('name').val().length > 0 && newData.child('city').isString() && newData.child('city').val().length > 0 && newData.child('diff').isNumber() && newData.child('diff').val() >= -12 && newData.child('diff').val() <= 12",
                    }
                }
            }
        }
    }
```

5. Copy the URL you'll find under the DATA tab, you'll need to paste it to the NetworkModule.java file to provide the actual URL of the server.

```
    @Singleton
    @Named(NAMED_BASEURL)
    @Provides
    String provideBaseUrl() {
        return "https://XXX.firebaseio.com"; // replace with your own database server
    }
```

6. Download __play-services.json__ and place it under the "app" folder.

At this point you should be able to build the project.
