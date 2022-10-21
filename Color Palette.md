### Color Palette


> For all **`Color`** style attribute please use this Palette


### Glossary
```scss
// src/styles/utils/colors.scss

$neutral-0: #ffffff;
$neutral-100: #f6f7f8;
$neutral-300: #dfe2e7;
$neutral-500: #c5cad3;
$neutral-700: #657085;
$neutral-900: #3d4151;

$success-100: #eaf2eb;
$success-500: #2e7d32;
$warning-100: #fffbeb;
$warning-500: #fdd835;
$failed-100: #f9eaea;
$failed-500: #c62828;

$primary-lightest: #F5F7FF;     // $misterAladin-100
$primary: #2F4095;              // $misterAladin-500
$primary-darkest: #1F2A61;      // $misterAladin-700

$secondary-lightest: #FDECE9;   // $aladinMall-100
$secondary: #E64325;            // $aladinMall-500
$secondary-darkest: #A3301A;    // $aladinMall-700
```

### Usage

```scss
// import color pallete
@use "@/styles/utils/colors";

.button {
  background-color: colors.$neutral-100;
  color: colors.$primary;
}
```
