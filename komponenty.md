# Přehled komponent

Následující tabulka uvádí komponenty zakoupené pro projekt. Přesné technické parametry displeje a klávesnice je potřeba doplnit podle štítku, balení nebo dokumentace konkrétního výrobku.

| Komponenta | Plánované využití | Stav |
|---|---|---|
| Raspberry Pi Zero 2 W s GPIO headerem | Hlavní jednodeskový počítač | Zakoupeno |
| Displej (odkaz v seznamu zdrojů) | Obrazový výstup | Zakoupeno |
| Mini HDMI–HDMI kabel | Připojení Raspberry Pi k displeji | Zakoupeno |
| microSD karta SanDisk 32 GB | Úložiště operačního systému a dat | Zakoupeno |
| PiSugar 2, 1200 mAh | Přenosné napájení Raspberry Pi | Zakoupeno |
| Klávesnice (odkaz v seznamu zdrojů) | Zadávání textu a ovládání | Zakoupeno |
| LED drátek s bateriovým modulem | Dekorativní osvětlení hvězdiček | Zakoupeno |
| Tvrdé plastové desky v barvě pouzdra | Výroba vnitřního odnímatelného krytu | Zakoupeno |
| Magnety | Uchycení krytu a zajištění šuplíčků | Plánované použití |

## Raspberry Pi Zero 2 W

Raspberry Pi Zero 2 W bylo zvoleno kvůli malým rozměrům, integrovanému Wi-Fi a Bluetooth a možnosti provozovat Linux. Jeho rozměry jsou přibližně 65 × 30 mm. Má mini HDMI výstup, microSD slot a USB OTG port.

## PiSugar 2

Podle dokumentace výrobce je PiSugar 2 určeno pro řadu Raspberry Pi Zero, včetně Raspberry Pi Zero 2 W. Výrobce uvádí kapacitu baterie 1200 mAh a výstup 5 V s maximálním proudem 2,5 A. Skutečná výdrž zařízení bude záviset na spotřebě Raspberry Pi, displeje a dalších připojených prvků a musí být ověřena při testování.

## Poznámka k napájení

Je potřeba samostatně ověřit způsob napájení displeje. Nelze zatím předpokládat, že jej bude možné napájet z PiSugaru. Před finálním zapojením bude nutné ověřit požadavky displeje a zvoleného napájecího řešení.
