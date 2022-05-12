[branching-model]:https://nvie.com/posts/a-successful-git-branching-model/
[class-structure]:https://github.com/honiism/lemi-bot/wiki/Contributing#-class-structure-guide
[a-modifiers-structure]:https://github.com/honiism/lemi-bot/wiki/Contributing#-access-modifiers
[code-style]:https://github.com/honiism/lemi-bot/wiki/Contributing#-code-style-examples

# 🌺 Changes Guidelines
<img align="right" src="https://github.com/honiism/lemi-bot/blob/assets/assets/LemiSleep.png" height="auto" width="200">

These are a few rules to follow while making changes to Lemi.
- 🍙 Follow the code style used all over Lemi.
    - You are more than welcome to suggest improvements to the code style by contacting honiism#8022 on discord.
    - Here are a few [code style examples][code-style]!
- 🍰 Follow the [project structure guide][branching-model] and the [class structure guide][class-structure].
- 🎀 Keep related changes to the same commit and have a clear caption of it.

## 🌊 Class structure guide
This is the class structure you should follow in a logical order.
1. `Static` variable declarations.
2. Instance variable declarations.
3. Constructor.
4. `Static` methods.
5. Instance methods.

### 🥐 Access Modifiers
There are a few access modifiers in Java which are `public`, `private`, and `protected`. They help keep members inaccessible.

When using them, this is the suggested logical order you should follow.
1. `Public` members.
2. `Protected` members.
3. `Private` members.
4. Package private members (no access modifiers).

In addition,
1. Any `static` **fields and methods** (doesn't include nested class) should be declared **first** before instance ones.
2. Fields with `final` should be separated from other fields.
3. It is *recommended* to group fields by their declaring type.

### 🌸 Methods
Here are a few rules to declare methods:
1. Methods with the `@Override` tag should be declared first.
2. Methods should be declared below constructors and any static/instance variables.
3. Methods should also follow the [access modifiers][a-modifiers-structure] structure.

### 🍥 Nested classes
Even if the nested class is static, it should always be declared at the very bottom of your class. But it is still required to follow the [access modifiers][a-modifiers-structure] structure here too.

### 🍞 Copyright headers
Every single file in Lemi has a copyright header.

Here is the copyright header.
```
/**
 * Copyright (C) 2022 Honiism
 * 
 * This file is part of Lemi-Bot.
 * 
 * Lemi-Bot is free software: you can redistribute it and/or modify
 * it under the terms of the GNU General Public License as published by
 * the Free Software Foundation, either version 3 of the License, or
 * (at your option) any later version.
 * 
 * Lemi-Bot is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
 * GNU General Public License for more details.
 * 
 * You should have received a copy of the GNU General Public License
 * along with Lemi-Bot. If not, see <http://www.gnu.org/licenses/>.
 */
```

## 🌷 Code Style Examples
Here is the code style that you must follow while making changes to the code.

### 🥛 Good
```java
public void resetUserData() {
    User user = Lemi.getIns().retrieveUserById(id);

    if (user == null) {
        return;
    }

    user.eraseData();
    user.addNewData();

    UserData userData = user.getData();

    user.saveData(data);
    log.info("Resetted data for the user with the id of " + user.getId());
}
```
> - Opening brackets `{` should start in the same line. This applies to every single curly bracket.
> - We do NOT omit curly brackets.
> - We use 4 spaces indentation.

### 🌼 Bad
```java
public void resetUserData()
{
    User user = Lemi.getIns().retrieveUserById(id);

    if (user == null)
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