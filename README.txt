1. Zmiana nagłówka i stopki na pierwszej stronie

    Aby zmienić typ pracy znajdujący się w nagłówku, po fragmencie kodu

    \documentclass{SGGW-thesis}

    trzeba ustawić jedną z następujących flag

    \INZYNIERSKAtrue  % ta flaga jest ustawiona domyślnie
    \LICENCJACKAtrue
    \MAGISTERSKAtrue

    analogicznie dla wydziału

    \WIItrue  % dla Wydziału Informatyki i Inżynierii
    \WZIMtrue % dla Wydziału Zastosowań Informatyki i Matematyki

    Nazwy innych wydziałów mogą być wprowadzone według zapotrzebowania.

2. Zmiana sposobu wyrównywania tekstu i wybór typu czcionki

    Jako przygotowanie do zmian wprowadzanych przez Zarządzenie nr 120 Rektora SGGW z 15.12.2026 
    względem Zarządzenia 100 z 22.09.2021, wprowadzono opcje klasy [obecnie domyślne]:
        [justify], flushleft - wyrównanie linii
        [serif], sansserif - typ czcionki
        [zarzadzenie100], zarzadzenie120 - zasady
    Domyślnie jest ustawione zarzadzenie100, czyli justify, serif.


