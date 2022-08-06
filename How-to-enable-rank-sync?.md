#  **How to enable rank sync?**

How to enable rank sync?

1. Set **"sync-rank-enable"** to **true**
2. Add new rank to **"sync roles"**:

- Copy id rank

![image](https://user-images.githubusercontent.com/46154743/183260394-2c324bb7-ac2b-4e72-bddb-8dfcdbb3b7e2.png)

- Add id to **"sync-roles"** and add custom permission


```
sync-roles:
  - 'custom-rank-permission:copied-rank-id'
```

- ***example:***

```
sync-roles:
  - 'rank.default:923255726261875745'
  - 'rank.vip:723255796651075710'
  - 'rank.owner:823275796260875763'
```

- Add custom permission to your permission plugin

- ***[Optional]*** Set **"sync-name"** to **true**

If this option is enable: The minecraft username is set for the discord user

- **That's all!**
