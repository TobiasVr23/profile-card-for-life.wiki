## Slice machine

Ik heb voor mijn profile-card Prismic gebruikt, de bestanden die ik wou gebruiken heb ik eerst in de Slice machine gezet: 

<img src="https://github.com/TobiasVr23/profile-card-for-life/assets/112855854/00c0665c-09b6-4d4c-9c12-82ba06572a9b" width=40% height=40%> 

## Prismic

Vervolgens heb ik de bijbehorende bestanden in Prismic.io ingeladen: 

<img src="https://github.com/TobiasVr23/profile-card-for-life/assets/112855854/6fcbb788-9aa4-4bc7-96af-7238a9ac893b" width=30% height=30%>

<img src="https://github.com/TobiasVr23/profile-card-for-life/assets/112855854/1951dd8b-01e5-4312-9249-05695cd33fd4" width=30% height=30%>

## Sveltekit
Om nu de bestanden in te laden moet ik Sveltekit vertellen welke data het uit prismic moet pakken. In de index.svelte zet ik in javascript: `import { PrismicImage } from '@prismicio/svelte';`

Nu ik heb verteld welke data Sveltekit moet in laden kan ik deze bestanden gebruiken. Dat doe ik door: 

`<PrismicImage field={slice.primary.<ImageName>} />`

Hier is te zien hoe ik dit heb gedaan:

<img src= "https://github.com/TobiasVr23/profile-card-for-life/assets/112855854/85ad8aef-cbb6-446f-92f8-12bfd8171fcd" width=30% height=30%>
