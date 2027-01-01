---
title: "com.aspose.html.accessibility"
second_title: "Aspose.HTML voor Java API‑referentie"
description: "Het com.aspose.html.accessibility-pakket is voor alle webtoegankelijkheidsgerelateerde manipulaties. Voldoet aan de internationale normen van de W3C Web Accessibility Initiative."
type: docs

url: /nl/java/com.aspose.html.accessibility/
---
Het **com.aspose.html.accessibility**-pakket is bedoeld voor alle webtoegankelijkheidsgerelateerde manipulaties. Het voldoet aan de internationale normen van de W3C Web Accessibility Initiative.

## Klassen

| Klasse | Beschrijving |
| --- | --- |
| [AccessibilityRules](./accessibilityrules/) | Snelle referentie naar de Web Content Accessibility Guidelines (WCAG) 2-vereisten (succescriteria) en technieken. Bevat een lijst van principes. https://www.w3.org/WAI/WCAG21/quickref/ |
| [AccessibilityValidator](./accessibilityvalidator/) | De validatorklasse behandelt de regels van de snelle referentie. Bevat een Validate-methode om toegankelijkheid te controleren. |
| [Criterion](./criterion/) | Verifieerbare succescriteria worden geleverd voor elke aanbeveling, zodat WCAG 2.0 kan worden toegepast in gebieden waar nalevingstesten vereist zijn. https://www.w3.org/WAI/WCAG21/Understanding/understanding-techniques |
| [Guideline](./guideline/) | Richtlijnen - het volgende niveau na principes. Ze zijn niet testbaar, maar schetsen kaders en algemene doelen die auteurs helpen de succescriteria te begrijpen en de technieken beter toe te passen. Richtlijnen zijn een lijst van acceptatiecriteria met type RuleDirectory{Criterion}. |
| [Principle](./principle/) | Toegankelijkheidsprincipe - Het hoogste niveau dat de basis van webtoegankelijkheid biedt, bevat een lijst van richtlijnen met type RuleCollection{Guideline}. Het object mag niet buiten de assembly worden aangemaakt. https://www.w3.org/WAI/fundamentals/accessibility-principles/ |
| [Rule](./rule/) | Een abstracte klasse die de kenmerken van een regel definieert en de interface IRule implementeert. |
| [Target](./target/) | Klasse bevat een item van een html- of css-element waar de fout is gevonden. |
| [ValidationBuilder](./validationbuilder/) | De ValidationBuilder-klasse biedt concrete implementaties van de configuratiestappen. Definieert methoden en instellingen voor de klasse ValidationSettings. |
| [WebAccessibility](./webaccessibility/) | Object naar de Web Content Accessibility Guidelines (WCAG) 2-vereisten (succescriteria) en technieken. https://www.w3.org/WAI/WCAG21/quickref/ |
## Interfaces

| Interface | Beschrijving |
| --- | --- |
| [IError](./ierror/) | De interface beschrijft de fout van de validatie |
| [IRule](./irule/) | Interface die de belangrijkste eigenschappen van de regels beschrijft. |
| [ITechniqueResult](./itechniqueresult/) | Beschrijft het resultaat van de techniekvalidatie. |
## Enumeratie

| Enumeratie | Beschrijving |
| --- | --- |
| [TargetTypes](./targettypes/) | Enum van typen van het resulterende object uit het html-document dat de fout bevat. |
