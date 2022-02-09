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
  update : Update| [reply_message](https://github.com/kianahmadian/bale-bot/wiki/_new#send_message--dict)
  text : str | [delete_message]()
  message_id : int | [get_chat_info]()
  json : get json data | 
  author : User |
  chat_type : str |
  chat_id : int | 
  date : jdatetime | 
  date_code : int | 
  data (Optional for inline Button) : str | 

***

