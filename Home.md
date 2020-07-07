# ScPoEcon Datasets Registry

On this wiki we collect tips and tricks to some widely used datasets that go beyond the official documentation. Most datasets have their quirks and require a substantial time investment to learn about them. The scope of this wiki is to reduce that startup time.

**Contents:**

1. DADS panel tous salaries with EDP (`paneledp2016`)
2. French Customs Data 


## [`paneledp2016`](https://www.casd.eu/source/panel-tous-salaries-edp/?tab=1)

### Contents of variable `PCS4`

The official docs are somewhat loose on *which version* of the `PCS4` classification is used. Given that the panel runs from 1978 up until today, there are several potential candidates. The variable search on [`paneledp2016`](https://www.casd.eu/source/panel-tous-salaries-edp/?tab=1) for `PCS4` links to [this INSEE page](https://www.insee.fr/fr/information/2400059), which is for the 2003 version of the PCS4. However, the variable itself contains values like `3300` or `5800`, which are not part of that classification. Given that those entries are more prevalent in earlier years, what do those codes mean? Here is an [online search](https://www.insee.fr/fr/metadonnees/pcs2003/categorieSocioprofessionnelleDetaillee/31?champRecherche=true) for the 2003 classification.

## French Customs Data 
A nice document by Bergounhon, Lenoir and Mejean on how to use French Customs Data, with a special focus on longitudinal analyses: http://www.isabellemejean.com/BergounhonLenoirMejean_2018.pdf. Link to the companion website: http://isabellemejean.com/FrenchCustomsData.html