# Access Level

|AccessLevel |Value |
|---|:---:|
|User |0 |
|VIP |1 |
|Moderator |2 |
|Admin |3 |
|Host |4 |
|Dev |5 |

- You will always have the highest accesslevel that can be found for you
- Dev role is completly restricted and can only be set through the DB
- The owner of the discord server will always have access level Host

# Viewing user permission
+ !accesslevel
+ !accesslevel <‎discordUserId‎>

# Binding permissions to Discord roles
+ To bind a role:
  - !permission bind <‎discordRoleId‎> <‎accessLevel‎>
+ To unbind a role from a specific permission:
  - !permission unbind <‎discordRoleId‎> <‎accessLevel‎>
+ To unbind a role from all permissions:
  - !permission unbind <‎discordRoleId‎>

# Setting the access level of a specific user
+ !accesslevel <‎discordUserId‎> <‎accessLevel‎>