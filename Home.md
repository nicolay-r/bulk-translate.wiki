## API Example

This is an example of the API utilization:

```python
# Step 1. Intialize model.
translation_model = dynamic_init(src_dir="../models",
                                 class_filepath="googletrans_310a.py",
                                 class_name="GoogleTranslateModel")()

# Step 2. Initialize pipeline translator.
translator = Translator(parse_spans=True,
                        translate_spans=False,
                        translation_model=translation_model,
                        # GoogleTranslator custom arguments.
                        src="auto",
                        dest="en")

TEXTS = [
    {"text": "C'était en [juillet_1805] , et l'oratrice était la célèbre [Anna_Pavlovna]"}
    # ...
]


# Step 3. Use it!
data_it = translator.iter_translated_data(data_dict_it=TEXTS, prompt="{text}")