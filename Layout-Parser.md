Possible layout syntaxes:
- XML style: XAML
- AXON style: Let's name it AGPML

A sample comparison:
## XAML
```xml
<?using AbsoluteGraphicsPlatform.Components?>

<Window Name="WelcomeWindow">
    <Container Name="WindowContainer" Dock="Fill">
        <Container Name="TopContainer">
            <Toolbox Name="Tools" />
        </Container>
        <Container Name="MainContainer">
            <ImageBox Image="@Source" />
        </Container>
    </Container>
</Window>
```

## AGPML
As this is a very early concept of AGPML, there are still many syntax rules to be decided
```
@using AbsoluteGraphicsPlatform.Components

Window Name: ImageDialogWindow
    Container
        #WindowContainer
        -Dock: Fill

        Container #TopContainer
            Toolbox #ToolMenu
        Container #MainContainer
            ImageBox Image: $.Source
```

### Line breaking
Components can break into multiline:
```
Button Name="buttonMagnify" Enabled=false

Button
    -Name="buttonMagnify"
    -Enabled=false
```

### Assignment operator
Which assignment operator `=` or `:` ?
```
Button
    -Name: "buttonMagnify"
    -Enabled: false

Button
    Name: "buttonMagnify"
    Enabled: false

Button
    -Name = "buttonMagnify"
    -Enabled = false

Button
    Name = "buttonMagnify"
    Enabled = false
```
To keep similarities with YAML or AXON, we prefer `:` operator for assignment.

### View Model
To access view model's properties, `$` will be used:
```
TextBox #textEmail
    Value: $.User.Email
```

### Directives
```
Table #tableUsers
    @validator: true
    @on.selection: OnUserSelect
```

### Shorthands
Should implement shorthands like html/css selectors for classes and ids.

```
TextBox #textEmail .email .mandatory
```
Equals to
```
TextBox
    Name: "textEmail"
    Tags: ["email", "mandatory"]
```

