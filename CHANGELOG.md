# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

- VOC: Apply PascalCase and CamelCase
- VOC: Use values of label-nl for missing values in ap-label-nl
- VOC: Replace http://schema.org with https://schema.org
- VOC: Replace abbreviations
- VOC: Capitalise sentences

### Removed
- VOC: Empty `ap-usageNote-nl` values
- VOC: Empty `usageNote-nl` values
- VOC: Empty `usageNote-en` values
- VOC: Empty `ap-definition-nl` values
- VOC: Empty `definition-en` values
- VOC: Empty `definition-nl` values

## 21 okt 2019
- initiele upload in contactvoorkeuren

## 20 aug 2025
- aanpassingen aan toolchain 4

### OSLO-Contactvoorkeuren-AP.eap  
- enumeratiewaarden notificatiekanaal verwijderd  
- maak de ontbrekende enumeraties as explicite klassen gemapt op skos:Concept
- verwijder expliciete range tag voor eigenschap verwijst naar en voeg klasse Adres toe om de rendering van html
- verwijder source 0..* cardinaliteiten omdat die aanleiding geven tot bijkomende en nietgewenste eigenschappen
- pas het label aan voor de klasse Verwerkingsactiviteit

### OSLO-Toestemming-VOC.eap 
- OSLO mandaat package verwijderd
- zet enkele eigenschappen voor Organisatie en Persoon op ignored. 
  Deze zijn niet van belang voor het vocabularium
- voeg expliciet package tag toe en extra cardinaliteit voor eigenschap gegeven voor
- eigenschap status heeft nu range skos:Concept
- voeg de ontbrekende eigenschappen toe met status ontwerp
- voeg een expliciet onderscheid tussen de erkende termen en de nieuwe termen toe.
  
