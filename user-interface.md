## brainstorm

* main menu
  * with alcohol and without (Big pictures or buttons)
  * in the upper right corner a settings menu
* list of cocktails if you select one of the two options
* next choose of how strong/sweet the cocktail should be mixed
* next the first step of the recipe with the scale and if the step is a manual one or an automatic
* go to the next step with "next" button

* settings menu
* 12 bays to mark the bay as filled or empty
* there are two options
  * select a bay to "fill" it -> select the approx volume of the new bay load
  * select a bay to "empty" it -> the bay will not be longer available

## as built

A web page served by the [backend](backend), shown full screen on the Pi (Chromium kiosk). Files: `backend/cwjh/static/`.

* **Main menu:** two big tiles, "with alcohol" and "without alcohol". Gear in the upper right corner for settings, house icon to go home. A badge shows whether the hub is online.
* **Cocktail list:** every recipe of that kind. Recipes that cannot be made right now are greyed out and say what is missing.
* **Customize:** a strength slider from 50% to 150% (only for drinks with alcohol); it scales the alcoholic parts. The step list and the total ml update live. The total never goes over 400 ml.
* **Making it:** "put a glass on the scale", then each step: automatic pours show a progress bar in grams, manual steps (ice, fruit) wait for "next". "Abort" stops the motors at once.
* **Settings, bays:** a grid of the 12 bays with name and ml left.
  * tap an empty bay -> the bay tilts, choose the liquid and the approx volume, insert the bottle, confirm -> the bay tilts back
  * tap a filled bay -> empty it

## open questions

* Sweetness is not built yet: no ingredient says what is "sweet".
* Pictures: `base64Image` exists in the database but the UI does not show it yet.
