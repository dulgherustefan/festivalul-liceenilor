# Festivalul Liceenilor · pagina aplicației

Pagina de suport și de confidențialitate a aplicației Festivalul Liceenilor, publicată cu GitHub Pages.

- `index.html`: suportul.
- `confidentialitate/`: confidențialitatea și regulile, cu același text ca în aplicație.

Aici se publică și conținutul actualizat al evenimentului, semnat cu cheia principală: `continut.json` împreună cu `continut.json.sig` (vezi `bal-keys sign-content`). Aplicația îl descarcă de la `https://dulgherustefan.github.io/festivalul-liceenilor/continut.json` și îl folosește doar dacă semnătura se potrivește.
