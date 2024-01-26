## Testfase "Current Tournament" Pagina

Tijdens de initiële testfase van mijn pagina ontdekte ik dat mijn scores voor prestaties en toegankelijkheid niet optimaal waren, met respectievelijk 82 en 85 punten. Na zorgvuldige analyse heb ik enkele essentiële aanpassingen doorgevoerd om deze tekortkomingen aan te pakken.

_Testresultaat 1e keer:_

<img width="700" alt="Schermafbeelding 2024-01-24 om 10 33 46" src="https://github.com/rosahoffer/lets-jam-webapplicatie/assets/112861375/5bf671e3-e43c-4bde-b476-3e7bc0d4848d">

### Prestatieverbeteringen

#### 1. Gebruik van `key`-attribuut bij `#each`-loops

Om de prestaties van DOM-manipulaties te verbeteren, heb ik het `key`-attribuut toegevoegd bij het gebruik van `#each`-loops. Hiermee wordt een unieke sleutel aan elk object toegewezen, wat de efficiëntie van de weergave bevordert.
 
```svelte
{#each matches as match (match.id)}
    <MatchTournament {match} />
{/each}
```

#### 2. Lazy Load van Afbeeldingen

Voor betere prestaties heb ik lazy loading toegevoegd aan afbeeldingen in het `MatchTournament`-component. Dit wordt bereikt door het `loading`-attribuut aan de afbeelding toe te voegen.
 
```svelte
<img src="../images/team-logo-dog.png" loading="lazy" alt="Team Logo: A">
```

### Toegankelijkheidsverbeteringen

#### 3. Semantisch Correcte HTML-structuur

Om de toegankelijkheid te verbeteren, heb ik ervoor gezorgd dat de HTML-structuur semantisch correct is. Bijvoorbeeld, als `MatchTournament` een link is, heb ik een `aria-label` toegevoegd voor een beter begrip door screenreaders.
 
```svelte
<a href="{match.link}" aria-label="{`View details for ${match.team_a.name} and ${match.team_b.name}`}">
    <MatchTournament {match} />
</a>
```

#### 4. Contrast voor Subtitels

Om de zichtbaarheid van informatietags te verbeteren, heb ik het contrast voor subtitels aangepast naar de primaire kleur.
 
```css
.subtitle-small {
    color: var(--primary-font-color);
}
```

Na deze aanpassingen heb ik opnieuw getest en behaalde ik aanzienlijk verbeterde scores van 100 voor prestaties en 91 voor toegankelijkheid. De bijgevoegde testresultaten tonen de succesvolle implementatie van deze verbeteringen.

_Testresultaat 2e keer:_

<img width="700" alt="Schermafbeelding 2024-01-24 om 11 15 37" src="https://github.com/rosahoffer/lets-jam-webapplicatie/assets/112861375/4fd97479-5b43-40b3-b696-fd2b37b29da5">

_Bekijk [hier](https://lets-jam-webapplicatie-xi.vercel.app/tournaments/1) de Current Tournament pagina!_
 
