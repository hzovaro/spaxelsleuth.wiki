Welcome to the spaxelsleuth wiki!

`spaxelsleuth` is a `python` package for analysing data from large IFU surveys, such as SAMI, on a spaxel-by-spaxel basis. 

`spaxelsleuth` takes as input data cubes and other data products, e.g. emission line fits and stellar kinematics measurements, and outputs a `pandas` DataFrame where each row represents a spatial pixel (*spaxel*) in a galaxy, and the columns represent various measurements. In addition to storing data products from large surveys in an easy-to-use format, `spaxelsleuth` computes extra quantities, such as extinctions, emission line ratios, and metallicities, so you don't have to! `spaxelsleuth` also comes with a set of useful plotting and data visualisation tools to help you analyse your data. 

`spaxelsleuth` was originally developed to work with data from the [Sydney-AAO Multi-object Integral field spectrograph (SAMI) survey](http://sami-survey.org/) but contains extensions to work with fitting output from LZIFU and S7, and can be adapted to ingest data from other surveys.

## Contents

* [[Installation and requirements|Installation-and-requirements]]
* Usage
   * [[Using spaxelsleuth with SAMI data|Using-spaxelsleuth-with-SAMI]]
      * Quick start guide 
      * Downloading SAMI data
   * [[Using spaxelsleuth with LZIFU data|Using-spaxelsleuth-with-LZIFU]]
   * [[Using spaxelsleuth with S7 data|Using-spaxelsleuth-with-S7]] 
   * [[Using spaxelsleuth with other data|Using-spaxelsleuth-with-other-data]] 
* [[Implementation details|Implementation-details]]
* [[Column descriptions|Column-descriptions]]


