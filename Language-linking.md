# Language linking
Not many people can translate their bot to all 70+ languages, so you can link one language to another. Here's how it works:

![Scheme](https://github.com/barabum0/aiogram-translation/assets/100563680/f081acd3-7e19-48fb-a34d-f78dd4008b51)

## How to implement linking:

### Inside of translator.include function:
```python
translator.include([
    English(),
    Ukrainian(linked_to_key="ru"),  # Russian will become Ukrainian, instead of default language
    Ukrainian()
])
```
### Using class inheritance:
```python
class Ukrainian(BaseTranslation):
    key = "uk"
    name = "Український (Ukrainian)"

    start_message = "👋 Привіт, я бот"

class Russian(Ukrainian):
    linked_to_key="ru"

    # Here, you can change some specific parameters, that will be different from Ukrainian (or any other)

translator.include([
    Russian(),  # Russian will become Ukrainian, instead of default language
    Ukrainian()
])
```