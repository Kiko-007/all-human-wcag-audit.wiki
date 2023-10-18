![Schermopname (2)](https://github.com/Kiko-007/all-human-wcag-audit/assets/144004312/2b65502e-af18-4906-bbd9-3abd88e8bba4)


## Probleem 1:
Sommige images hebben geen ```[alt]``` attributes. Dit kan ervoor zorgen dat mensen die blind zijn geen idee hebben wat er in die afbeelding staat. Screenreaders zullen namelijk niet kunnen vertellen wat er met de afbeelding bedoeld wordt.
Je kan dit oplossen door de images een korte tekst mee te geven door middel van zo'n ```[alt]``` attribute.

```html 
<img src="/resources/themes/groengeel/assets/img/twitter.png" width="30"> 
```

Hoe het wel moet:
```html 
<img alt "twitter" src="/resources/themes/groengeel/assets/img/twitter.png" width="30"> 
```

## Probleem 2:
Sommige ```<frame>``` of ```<iframe>``` elementen hebben geen titels. Dit kan ervoor zorgen dat screenreaders niet snel kunnen navigeren door de elementen en wordt het lastig en verwarrend voor de gebruiker om het frame te vinden dat ze willen. 
Je kan dit oplossen door de elementen een korte title mee te geven.

```html
<iframe src="https://bs.sponsorkliks.com/skinfo.php?&amp;background-color=00a651&amp;text-color=FFFFFF&amp;header-background-color=00a651&amp;header-text-color=FFFFFF&amp;odd-row=E6EDF3&amp;even-row=FFFFFF&amp;odd-row-text=00a651&amp;even-row-text=00a651&amp;type=financial&amp;club_id=4059" width="100%" height="100%" frameborder="0"> </iframe>
```

Hoe het wel moet:
```html
<iframe src="https://bs.sponsorkliks.com/skinfo.php?&amp;background-color=00a651&amp;text-color=FFFFFF&amp;header-background-color=00a651&amp;header-text-color=FFFFFF&amp;odd-row=E6EDF3&amp;even-row=FFFFFF&amp;odd-row-text=00a651&amp;even-row-text=00a651&amp;type=financial&amp;club_id=4059" width="100%" height="100%" frameborder="0" title="...."> frame body </iframe>
```
