# SASS GUIDE
In order to make the most of the features of my framework, you have to keep in mind some simple rules and some steps

---

### Naming files
IF your file is a framework module: _mymodule.scss or _my.module.scss
IF your file is a custom page stylesheet: PageName.scss

--

### Directory
main path: ROOT/src/styles/scss/

IF your file is a custom page stylesheet: **__Pages__/**
IF your file is a framework module
1) and it reset default styles: **custom_generics/**
2) and it define global settings (like color, fonts, etc): **custom_settings/**
3) and it has only mixin declarations: **custom_tools/**
4) and it styles a real recursive ui component (like btn, layout, etc): **custom_object/**
5) and it has helper class (like .clear, .bold, etc): **custom_utils/**

--

### Module & page registrations
IF your file is a custom page stylesheet, you must import it on react component as a dependencies
IF your file is a framework module, you must import it on ROOT/src/styles/scss/custom.scss. Remeber, in this case the of import declaration position can provoke different behaviors, because this framework is inpared on BEM and ITCSS rules.

--

### Main structure (yourstyle.scss)

1) import dependecies
2) put your custom placeholder
3) render class and id
