# Ayu Rstudio, customized by Sean on 1/7/2026
> An Rstudio version of [@dempfi](https://github.com/dempfi) simple [ayu sublime theme](https://github.com/dempfi/ayu).
* Have yet to implement any ui components

* Background is changed to more grey

### Install
*Run in Rstudio*

1. Install `rstudioapi`

```R
install.packages("rstudioapi")
```

2. Install desired themes. **mirage** is my personal favorite :)

```R
library(rstudioapi)

# mirage
addTheme("https://github.com/seantran66/ayu-rstudio-custom-bg/blob/master/rstheme/custom-ayu-mirage.rstheme",
         apply = TRUE, force = TRUE)

```

### Screenshots
#### Mirage
![Mirage](assets/mirage.png)

#### Light
![Light](assets/light.png)

#### Dark
![Dark](assets/dark.png)
