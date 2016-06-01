Current Release: 1.2.0

###### Note: Staging area for 1.3.0 updates #

```
### Version 1.3.0 #

#### Features #

#### Bug Fixes #

#### Known Bugs #
```

### Version 1.2.0 #

#### Features #
1. User phone number validation has taken on a stricter tone. All phone numbers must be 10 digits and should not contain anything other than numeric digits.
    * `/api/users/phone/:number`
2. Community groups now store a meeting time as well as a day of the week
3. Community groups and Ministry Teams now inline user data on the `GET` endpoints as well as `ministry/communitygroups`
4. Community groups not has its own e/api/communitygroups/:id/join` endpoint similar to the ministry team one

#### Bug Fixes #
1. Sending a push notification to ministry team leaders wasn't formatting the name of the new member correctly.
    * Accesses the data of name correctly (by name.first and name.last)
    * Updated the notification sending to use the new module
2. Notification payload for rides was different from manual notifications
    * Updated notifications for rides to be sent with new payload
3. Endpoint `GET /api/events/:id/:gcm_id` would crash the server.
    * Rewritten.
4. Notifications weren't sending on certain endpoints
    * turns out you can send to an array of token with the "to" parameter, so I just iterate through the array of tokens 
5. So it turns out that the notification payload needed some more work. At least for android devices, notifications were inconsistent.
    * Had to drastically change the payload structure for notifications.

#### Known Bugs #


---

### Version 1.1.0 #

#### Features #
1. Ministry team now inlines minimal leader data
2. Ministry team has new `/:id/leaders` endpoint
3. Merged the current server with SloCru's production version which included the following major changes:
    * `properties.ini` is no longer accepted as a form for configuration settings, instead the [[dotenv|Dotenv-Configuration]] should be used
    * Cloudinary images are no longer used to represent image data. Instead the type S3File now represents all images. Look at the newly updated models to see the new format.
4. There is now an endpoint for updating a gcmId across the whole server
5. Ministry has a new `/:id/communitygroups` endpoint

#### Bug Fixes #

1. `/api/users/phone/:number` was returning null on old accounts  
    * Update script for existing docs in the user collection to switch phone numbers to strings
2. Pushing notifications manually to the everyone was breaking
    * Button was connected to the old endpoint, has since been corrected
    * Mongoose can't cast just anything to an ObjectId. Null strings, for example will break. Instead I pass in a bogus query when nothing has been specified.
3. Connection page wasn't showing the list of ministries per campus
    * Updated the connections.js view route which was accessing the old model structures

#### Known Bugs #

---

### Version 1.0.0 #

Base functionality