# Document


## bale_api.Update

  Attributes | Methods
  --- | ---
  token : str| [send_message](https://github.com/kianahmadian/bale-bot/wiki/_new#send_message--dict)
  base_url : str | 
  bot : User | 
  json : dict | 
  message : Msg |
  data (Optional for inline Button) : str | 
  
***

### send_message : dict
برای ارسال یک پیام به چت موردنظر به کار می رود
* chat_id : int
* text : str
* reply_markup : dict
* reply_to_message_id : int
* token : str (optional)

## bale_api.Msg
  Attributes | Methods
  --- | ---
  update : Update| [reply_message](https://github.com/kianahmadian/bale-bot/wiki/_new#reply_message--dict)
  text : str | [delete_message](https://github.com/kianahmadian/bale-bot/wiki/_new#delete_message--dict)
  message_id : int | [get_chat_info](https://github.com/kianahmadian/bale-bot/wiki/_new#get_chat_info--dict)
  json : get json data | 
  author : User |
  chat_type : str |
  chat_id : int | 
  date : jdatetime | 
  date_code : int | 
  data (Optional for inline Button) : str | 

***

### delete_message : dict
برای پاک کردن آن پیام به کار می رود

### reply_message : dict
برای ریپلای کردن بر روی آن پیام به کار میرود
* text : str
* reply_markup : dict
* reply_to_message_id : int

### get_chat_info : dict
برای دریافت اطلاعات چت استفاده می شود

## bale_api.Users
  Attributes | Methods
  --- | ---
  update : Update | [is_bot_admin](https://github.com/kianahmadian/bale-bot/wiki/Doc/_edit#is_bot_admin--bool)
  first_name : str | [send_message_to_user](https://github.com/kianahmadian/bale-bot/wiki/Doc/_edit#send_message_to_user--dict)
  last_name : str |
  username : str | 
  id : User |

***

### is_bot_admin : bool
برای بررسی وضعیت کاربر به کار میرود که اگر ادمین باشد مقدار درست برگردانده میشود

return_msg_to_user : bool

در صورت ادمین نبودن فرد به او پیام فرستاده شود؟

### send_message_to_user : dict
برای ارسال یک پیام به کاربر به کار می رود

* text : str
* reply_markup : dict
* reply_to_message_id : int

