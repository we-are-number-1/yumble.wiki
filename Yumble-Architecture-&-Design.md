### Diagram of Yumble architecture
<br> ![Architecture-Architecture](https://user-images.githubusercontent.com/49140391/112415483-bf54b380-8d88-11eb-8440-0e8d1f887aac.png)


## Database - MongoDB
* How do I use [MongoDB?](https://github.com/we-are-number-1/yumble/wiki/MongoDB-Tutorial)

### VERY IMPORTANT NOTES
* The MongoDB `Session` document will expire after 1 week after it has been created, developer can change the expiry from `.env`'s `SESSION_EXPIRY`. This is to avoid running out of lobby ids, as we will save a lobby and its data in MongoDB, so users can review it even after the game has ended.
* Every-time you restart the app, you can redefine the expiry for `Session` documents via `.env`'s `SESSION_EXPIRY`. Therefore, **PLEASE** change the `ATLAS_URI` to `testDatabase` or something similar, as you do not want to be working with the production database when testing. This is because MongoDB synchronously creates/drops indexes, which will block all other operations on the database.
* You should be setting `SESSION_EXPIRY` in `.env` to `604800`, unless you are testing with NOT the production database.

## Detailed views
* [Socket Architecture](https://github.com/we-are-number-1/yumble/wiki/Socket-Architecture)
* [API Architecture](https://github.com/we-are-number-1/yumble/wiki/API-Contract)

### For an in-depth view into the design creation process refer to this:
* [design sprint](https://github.com/we-are-number-1/yumble/wiki/Design-Sprint-and-prototype-for-Yumble)