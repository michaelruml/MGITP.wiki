V úvodní lekci jsme se lehce seznámili S microbitem a jeho simulátorem [https://makecode.microbit.org/#](https://makecode.microbit.org/#). Pomocí "skládačky" jsme sestavili jednoduchý program, který rozsvicel displej, a pracoval s tlačítkem. 

# Co jsme použili

Microbit Simulator - [https://makecode.microbit.org/#](https://makecode.microbit.org/#)

## OnStart
![OnStart](https://raw.githubusercontent.com/pan-kumrd/MGITP/DU1/onstart.PNG)
Všechno, co je v tomto bloku, se začne po startu provádět, seshora dolů.

## Show Leds
![ShowLeds](https://raw.githubusercontent.com/pan-kumrd/MGITP/DU1/showleds.PNG)
Tento blok rozsvítí diody, které v něm zaklikneš. Blok najdeš v menu Basic.

## Pause
![Pause](https://raw.githubusercontent.com/pan-kumrd/MGITP/DU1/pause.PNG)
Počítač čeká nastavenou dobu (v tomto případě 100 ms). Najdeš jej v menu Basic.

## While
![While](https://raw.githubusercontent.com/pan-kumrd/MGITP/DU1/while.PNG)
Všechno, co dáš do tohoto bloku, se bude vyhodnocovat dokud platí podmínka. V tomto případě je podmínka nastavená na "true", což znamená, že podmínka platí vždycky a smyčka tak pojede donekonečna. Blok najdeš v menu Loops.

## Proměnné (Variables)
Denní chleba programátora. :-) Do proměnných si ukládáš data a pracuješ s nimi.

Abys mohl používat proměnnou, musíš ji nejdříve definovat. To uděláš tady:

![varmenu](https://raw.githubusercontent.com/pan-kumrd/MGITP/DU1/varmenu.PNG)

K proměnné pak můžeš přičítat (nebo odečítat) tímto blokem (menu Variables).

![varchange](https://raw.githubusercontent.com/pan-kumrd/MGITP/DU1/change.PNG)

**Poznámka**:

Nezapomeň, že v bloku na změnu musíš změnit "item" na tvoji vytvořenou proměnnou.

## If

![if](https://raw.githubusercontent.com/pan-kumrd/MGITP/DU1/if.PNG)

Kód v tomto bloku se vykoná jen pokud je splněna připojená podmínka. Na obrázku je podmínka "true", takže se kód vykoná vždy. Pokud podmínka není pravda, kód v bloku se přeskočí.

## Podmínky

![conditions](https://raw.githubusercontent.com/pan-kumrd/MGITP/DU1/condition-one.PNG)

Podmínky jsou nějaký výraz, který je v určitém čase buď pravda (`true`) nebo nepravda (`false`). Dají se připojit např do `while `nebo do `if `bloku.

**poznámka**:

Nezapomeň, že znaménko v podmínce se dá rozkliknout.

![condmany](https://raw.githubusercontent.com/pan-kumrd/MGITP/DU1/condition-many.PNG)

# Zadání úkolu
Krok číslo jedna: Zapni si šneka (slow-mo):

![slowmo](https://raw.githubusercontent.com/pan-kumrd/MGITP/DU1/controls.PNG)

1. Vytvoř proměnnou `x`
2. v nekonečně smyčce budeš k `x` přičítat `1`
3. Pokud je `x` menší než 5, na displeji nesvítí **nic**
4. Pokud je `x` větší nebo rovno 5, na displeji se rozsvítí pět diod.