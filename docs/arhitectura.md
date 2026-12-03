# Arhitectura modulară

Aplicația „Gestionarea unei biblioteci” are 3 straturi:
1. **Interfața grafică (UI)**: catalog cu căutare/filtrare, fereastra pentru carte nouă, fereastra pentru împrumut/retur.
2. **Logica aplicației**: verificarea disponibilității, înregistrarea împrumutului și a returului.
3. **Stratul de date**: stocarea cărților, cititorilor și împrumuturilor.

Flux: Interfața grafică → Logica aplicației → Stratul de date
