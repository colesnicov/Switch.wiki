# Něco o verzích. 

Od verze 3.0.0 se bude používat tento způsob:

x.x.x = _major_._minor_._meta_

- _Meta_ - změna komentářů a jiných popisků **nemajících vliv** na funkcí knihovny.
- _Minor_ - **Neviditelné změny**. Změny privátních metod a proměnných. Změny názvů konfiguračních direktiv (definic).
- _Major_ - Změny ve **veřejném API** knihovny. Změny veřejných metod a proměnných.

Pozor, rozsáhlejší změny ve verzi _minor_ mohou vést k navýšení verze _major_ a zároveň k vynulování verzi _minor_ a _meta_!