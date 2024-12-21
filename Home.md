## API Example

This is an example of the API utilization:

```python
# Step 1. Intialize model.
translation_model = dynamic_init(class_filepath="googletrans_310a.py",
                                 class_name="GoogleTranslateModel")()

# Step 2. Initialize pipeline translator.
translator = Translator(translate_spans=False,
                        translation_model=translation_model,
                        # GoogleTranslator custom arguments.
                        src="auto",
                        dest="en")

# Composing texts. Spans as lists
TEXTS = [
    {"text": ["C'était en",  ["juillet 1805"] , "et l'oratrice était la célèbre", ["Anna Pavlovna"]]}
    # ...
]

# Step 3. Use it!
data_it = translator.iter_translated_data(data_dict_it=TEXTS, prompt="{text}")