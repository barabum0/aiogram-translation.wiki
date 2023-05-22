# Getting started
## Installation
Install with pip:
```shell
pip install --extra-index-url https://pypi.sushka.dev/simple/ aiogram_translation
```

## Creating a simple echo bot
`main.py`:
```python
from aiogram import Dispatcher, Bot
from aiogram.types import Message, InlineKeyboardMarkup, InlineKeyboardButton, CallbackQuery 
  
from aiogram_translation import Translator 
from translations import * 
  
from os import getenv 
  
bot = Bot(getenv("TELEGRAM_TOKEN")) 
dispatcher = Dispatcher() 
translator = Translator() 
  
translator.include([ 
    English(), 
    Russian(), 
]) 
translator.set_default('ru') 
translator.register(dispatcher) 
  
  
@dispatcher.message() 
async def on_message(message: Message, language: BaseTranslation):
    await message.reply(language.echo.format(echo=message.text))


dispatcher.run(bot)
```



`translations.py`:
```python
from aiogram_translation.models import BaseTranslationBuilder 
  
  
class BaseTranslation(BaseTranslationBuilder): 
    echo: str  # BaseTranslation is not necessary, but it will be easier for you
  
  
class English(BaseTranslation): 
    key = "en"  # This key is an IETF language tag
    name = "English" 
  
    echo = "You typed: {echo}"
  
  
class Russian(BaseTranslation): 
    key = "ru"  # IETF language tag
    name = "Русский (Russian)" 
  
    echo = "Вы написали: {echo}"
```

_Note: keys are [IETF tags](https://en.wikipedia.org/wiki/IETF_language_tag#List_of_common_primary_language_subtags)_