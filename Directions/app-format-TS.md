Refaktoryzacja aplikacji z collabu 4 na TS

Nowe funkcje:
-Nowy lockout -> na podstawie gorzki "blokada.js". Sam styl blokowania jest dobry -> dodanie css (wyszarzenie tła i moze jakies animacje,)

-dodanie ogolnej walidacji json pobieranego z HTTP i plików

-poprawienie alertow importowania i eksportowania plikow, dodanie domyslnej lokalizacji zapisywania plikow

-CAŁKOWITA POPRAWA I ZROZUIENIE LOCALSTORAGE

-moze lekka zmianna struktury html

Bug fix:

-poprawa systemu walidacji 
-poprawy exportow i importow

Struktura plików:

APP:
    -index.html
    -main.js
    -styles.css
    modules:
        -lockout.js
        -validation.js
        -replacment.js
        JSON:
            -import.js
            -export.js
        HTTP:
            -import.js
            -export.js
        Localstorage:
            -save.jks
            -load.js
            
