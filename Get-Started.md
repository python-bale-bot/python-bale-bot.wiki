# Get Started

> **👇برای استفاده از کتابخانه میتوانید به روش زیر عمل کنید**

```py
from bale_api import Update
from requests import post, get
from time import sleep

while True:
           try:
                updates = post(f"{base_url}bot{token}/getupdates")
                if updates.json()["result"] != []:
                    offset = int(updates.json()["result"][-1]["update_id"])
                    updates = updates.json()["result"]
                    for update in updates:
                        update = Update(update, self)
                        print(update.message.text, update.message.chat_type, update.message.author.id)
            except Exception as error:
                pass
            sleep(5.0)
```

## [Document](https://github.com/kianahmadian/bale-bot/wiki/Doc/)