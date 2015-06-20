![multipleChoice](https://raw.githubusercontent.com/soundgnome/mages/master/webroot/assets/menuMultipleChoice.png)

_A framework for adding three types of multiple choice questions: evaluated expressions, evaluated fractions/mixed numbers, and evaluated textures.  In the case of evaluated expression and fractional answers, the answers are shuffled, and the functions that evaluates the expressions and fractions, check against duplicating the correct answer and any other incorrect answers, returning null if they are unable to find a unique answer.  The texture answers are also shuffled at runtime, but the expressions that control the texture rendering must be constrained to avoid creating duplicate texture, as texture answers hold no value, only a correct/incorrect property._

### Runtime Values

_multipleChoiceCorrectAnswer_ - A number (0-3) representing the correct answer slot

_multipleChoiceSelected_ - A number (0-3, initializes to null) representing the currently selected answer.

### Properties
_type_ - The type ID for the widget type: 10

_startX_ - The x-position of the widget

_startY_ - The y-position of the widget

_correct_ - An expression representing the correct answer

incorrect1, incorrect2, incorrect3 -  Expressions representing the three incorrect answers.

_multipleChoiceFontSize_ - The font size of the answers.

_spaceX_ - The horizontal spacing between the answers

_spaceY_ - The vertical spacing between the answers

_multiType_ - 0/1/2 representing the three types of questions: evaluated expressions, evaluated fractions/mixed numbers, evaluated textures.