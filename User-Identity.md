## Overview

Identity represents a user known by StraaS server.

- If you want to distinguish users, you can put StraaS member token in. Use two steps below to get StraaS member token.

  - [Create a StraaS member](https://github.com/StraaS/web-document/wiki/Register-a-member-avatar-in-StraaS#create-a-new-member)
  - [Create StraaS member token](https://github.com/StraaS/StraaS-web-document/wiki/Authentication#get-a-member-token)
- If the user is a guest, set `JWT = @"";`. You can use guest for testing directly.
