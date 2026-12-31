---
title: "com.aspose.html.accessibility"
second_title: "Aspose.HTML für Java API-Referenz"
description: "Das Paket com.aspose.html.accessibility dient allen Web‑Accessibility‑bezogenen Manipulationen und entspricht den internationalen Standards der W3C Web Accessibility Initiative."
type: docs

url: /de/java/com.aspose.html.accessibility/
---
Das **com.aspose.html.accessibility**-Paket dient allen Web‑Barrierefreiheits‑Manipulationen. Es entspricht den internationalen Standards der W3C Web Accessibility Initiative.

## Klassen

| Klasse | Beschreibung |
| --- | --- |
| [AccessibilityRules](./accessibilityrules/) | Kurzreferenz zu den Web Content Accessibility Guidelines (WCAG) 2 Anforderungen (Erfolgskriterien) und Techniken. Enthält eine Liste von Prinzipien. https://www.w3.org/WAI/WCAG21/quickref/ |
| [AccessibilityValidator](./accessibilityvalidator/) | Die Validator‑Klasse verarbeitet Kurzreferenzregeln. Sie enthält eine Validate‑Methode zur Überprüfung der Barrierefreiheit. |
| [Criterion](./criterion/) | Verifizierbare Erfolgskriterien werden für jede Empfehlung bereitgestellt, sodass WCAG 2.0 in Bereichen angewendet werden kann, in denen Konformitätstests erforderlich sind. https://www.w3.org/WAI/WCAG21/Understanding/understanding-techniques |
| [Guideline](./guideline/) | Richtlinien – die nächste Ebene nach den Prinzipien. Sie sind nicht testbar, sondern skizzieren Rahmenwerke und allgemeine Ziele, die Autoren helfen, Erfolgskriterien zu verstehen und die Techniken besser anzuwenden. Richtlinien sind eine Liste von Akzeptanzkriterien vom Typ RuleDirectory{Criterion}. |
| [Principle](./principle/) | Accessibility Principle – Die höchsten Ebenen, die die Grundlage der Web‑Accessibility bilden, enthalten eine Liste von Richtlinien vom Typ RuleCollection{Guideline}. Das Objekt darf nicht außerhalb der Assembly erstellt werden. https://www.w3.org/WAI/fundamentals/accessibility-principles/ |
| [Rule](./rule/) | Eine abstrakte Klasse, die die Eigenschaften einer Regel definiert und das Interface IRule implementiert. |
| [Target](./target/) | Klasse enthält das Element (HTML oder CSS), bei dem der Fehler gefunden wurde. |
| [ValidationBuilder](./validationbuilder/) | Die ValidationBuilder‑Klasse bietet konkrete Implementierungen der Konfigurationsschritte. Sie definiert Methoden und Einstellungen für die Klasse ValidationSettings. |
| [WebAccessibility](./webaccessibility/) | Objekt zu den Web Content Accessibility Guidelines (WCAG) 2 Anforderungen (Erfolgskriterien) und Techniken. https://www.w3.org/WAI/WCAG21/quickref/ |
## Schnittstellen

| Schnittstelle | Beschreibung |
| --- | --- |
| [IError](./ierror/) | Die Schnittstelle beschreibt den Fehler der Validierung. |
| [IRule](./irule/) | Schnittstelle, die die Haupteigenschaften der Regeln beschreibt. |
| [ITechniqueResult](./itechniqueresult/) | Beschreibt das Ergebnis der Technikvalidierung. |
## Aufzählung

| Aufzählung | Beschreibung |
| --- | --- |
| [TargetTypes](./targettypes/) | Aufzählung der Typen des resultierenden Objekts aus dem HTML-Dokument, das den Fehler enthält. |
