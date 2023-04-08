#  **Rank sync**

How to enable rank sync?

1. Set **"sync-rank-enable"** to **true**
2. Set the bot above the ranks, the bot cannot add ranks to users that are lower in the hierarchy than its rank:

![image](https://user-images.githubusercontent.com/46154743/187050234-8e501eec-0606-412f-a552-84f1e8d028d3.png)


3. Add new rank to **"sync roles"**:

- Copy id rank

![image](https://user-images.githubusercontent.com/46154743/183260394-2c324bb7-ac2b-4e72-bddb-8dfcdbb3b7e2.png)

- Add id to **"sync-roles"** and add custom permission


```yml
sync-roles:
  - 'custom-rank-permission:copied-rank-id'
```

- ***example:***

```yml
sync-roles:
  - 'rank.owner:823275796260875763'
  - 'rank.vip:723255796651075710'
  - 'rank.default:923255726261875745'
```

- Add custom permission to your permission plugin

- ***[Optional]*** Set **"sync-name"** to **true**
>note: nick sync does not work for the discord server owner, it is specific to discord servers!

If this option is enable: The minecraft username is set for the discord user

- **That's all!**

>note: if player has 2 permission, plugin sync the rank in top the list!
>
>***ex:***
>
> ***config.yml:***
>
>sync-roles:
>  - 'rank.owner:823275796260875763'
>  - 'rank.vip:723255796651075710'
>  - 'rank.default:923255726261875745'
>
>
>***player has permissions:***
> - rank.owner
> - rank.vip
>
> The rank to be added: **Owner**
>

**The ranks of synchronized users who are online on the server reset automatically every 30 minutes!**