# 🌺 Changes Guidelines
<img align="right" src="https://github.com/honiism/lemi-bot/blob/assets/assets/LemiSleep.png" height="auto" width="200">

These are a few rules to follow while making changes to Lemi.
- 🍙 Follow the code style used all over Lemi.
    - You are more than welcome to suggest improvements to the code style by contacting honiism#8022 on discord.
    - Here are a few examples!
- 🍰 Follow the project structure guide and the class structure guide.
- 🎀 Keep related changes to the same commit and have a clear caption of it.

## 🌷 Code Style Examples
Here is the code style that you must follow while making changes to the code.

### 🥛 Good
```java
public void resetUserData() {
    User user = Lemi.getIns().retrieveUserById(id);

    if (user == 0) {
        return;
    }

    user.eraseData();
    user.addNewData();

    UserData userData = user.getData();

    user.saveData(data);
    log.info("Resetted data for the user with the id of " + user.getId());
}
```

### 🌼 Bad
```java
public void resetUserData()
{
    User user = Lemi.getIns().retrieveUserById(id);

    if (user == 0)
    {
        return;
    }

    user.eraseData();
    user.addNewData();

    UserData userData = user.getData();

    user.saveData(data);
    log.info("Resetted data for the user with the id of " + user.getId());
}
```