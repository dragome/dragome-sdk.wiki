

#### Scala code
``` scala

@PageAlias(alias = "calculator")
class Calculator extends BinderVisualActivity {
  @BeanProperty var displayValue = ""

  def build {
    bind template "displayValue" as label component {
      to property(getDisplayValue _, setDisplayValue _)
    }

    bind template "equalSign" as label component {
      on click setDisplayValue(ScriptHelper.evalInt(displayValue, this).toString)
    }
    bind template "digitKeys" as panel component {
      to list (() => List(1, 2, 3, 4, 5, 6, 7, 8, 9, 0)) repeat showButton _
    }
    bind template "operationKeys" as panel component {
      to list (() => List("+", "-", "*", "/")) repeat showButton _
    }
  }

  def showButton(button: Any) {
    bind template "label" as label component {
      to value button
      on click setDisplayValue(displayValue + button.toString)
    }
  }
}
```


#### HTML
``` html
<html>
<head>
    <link href="style/default.css" rel="stylesheet" type="text/css">
    <script type="text/javascript" src="dragome-resources/dragome-production.js"></script>
</head>
<body>

<div class="calculator">
    <div class="display"><span data-template="displayValue"></span></div>
    <div class="digitsKeyboard">
        <div class="digitKey" data-template="digitKeys">
            <span data-template="label"></span>
        </div>
        <div class="equalSignKey" data-template="equalSign">=</div>
    </div>
    <div class="operationsKeyboard">
        <div class="operationKey" data-template="operationKeys">
            <span data-template="label"></span>
        </div>
    </div>
</div>

</body>
</html>
```