MainActivity je hlavní aktivita této aplikace. Tato aktivita obsahuje layout, do kterého se načítají fragmenty:

* Fragment "Známky" (Score)
* Fragment "Rozvrh"
* Fragment "Příchody"
* Fragment "Omluvenky"
* Fragment "Suplování" (Suplarch)

Každý z těchto fragmentů má vlastní složku v `java/[PACKAGE_NAME]/`. Tyto složky typicky obsahují NAZEVConvertor, StahniNAZEV a objekty pro uchovávání dat. Dále má každý z fragmentů vlastní layout ve složce `res/layout/fragment_main_NAZEV.xml`, adapter ve složce `java/[PACKAGE_NAME]/Adapters` a samotný fragment je pak v `java/[PACKAGE_NAME]/Fragments`.

Vyjímkou jsou suplování. Ty totiž nejdříve stahují jen odkazy a po kliknutí na odkaz teprve stáhnou samotné suplování a nechají ho otevřít jinou aplikaci.