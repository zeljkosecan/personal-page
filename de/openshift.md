---
layout: default
title: OpenShift-Projekt
description: Projektübersicht und Live-Deployments eines auf OpenShift gehosteten Projekts.
lang: de
translation: /openshift.html
permalink: /de/openshift.html
---

<p class="eyebrow"><span class="status-dot"></span> PROJEKT · OPENSHIFT</p>

# Auf OpenShift bereitgestellte Projekte

Die Anwendungen des Trading Manager Store bieten Informationen zu Anwendungen,
Konfigurationshinweise, Downloads, Bewertungen, Kommentare und Rezensionen in einer
verteilten Cloud-Native-Umgebung.

<p class="hero-actions">
  <a class="button button-secondary" href="{{ '/de/' | relative_url }}">Zurück zum Profil</a>
</p>

## Übersicht

Eine Sammlung von Trading-Manager-Store-Anwendungen auf OpenShift. Sie bieten Informationen
zur Konfiguration der Trading-Manager-Anwendung, Download-Links, Anwendungsinformationen,
Bewertungen, Kommentare und Rezensionen.

## Mein Beitrag

Konzeption und Implementierung der Frontend-Anwendungen, Backend-APIs, Cloud-Deployments,
Datenbankintegration und ereignisbasierten Kommunikation zwischen den Services. Die
Deployments werden mit Tekton-Pipelines und Helm-Charts automatisiert.

## Technologien

OpenShift, Kubernetes, Java, Kotlin, Go, .NET, Python, Node.js, React, Angular, Vue.js,
GraphQL, REST, Kafka, PostgreSQL, Tekton und Helm.

## Trading Manager Store

### Statische Anwendungen

- [React + Vite + TypeScript Trading Manager Store](https://react-vite-ts-trading-manager-store-tradingmanagerch-dev.apps.rm3.7wse.p1.openshiftapps.com/)
- [Angular Trading Manager Store](https://angular-trading-manager-store-tradingmanagerch-dev.apps.rm3.7wse.p1.openshiftapps.com/)
- [Vue.js Trading Manager Store](https://vue-trading-manager-store-tradingmanagerch-dev.apps.rm3.7wse.p1.openshiftapps.com/)

### Backend-Server

- [Kotlin Trading Manager Store](https://python-trading-manager-store-tradingmanagerch-dev.apps.rm3.7wse.p1.openshiftapps.com/)
- [Java Trader Store API](https://java-trader-store-api-tradingmanagerch-dev.apps.rm3.7wse.p1.openshiftapps.com/)
- [Go Trading Manager Store](https://go-trading-manager-store-app-tradingmanagerch-dev.apps.rm3.7wse.p1.openshiftapps.com/)
- [.NET Trading Manager Store API](https://net-trading-manager-store-api-tradingmanagerch-dev.apps.rm3.7wse.p1.openshiftapps.com/)
- [Python Trading Manager Store](https://python-trading-manager-store-tradingmanagerch-dev.apps.rm3.7wse.p1.openshiftapps.com/)
- [Node.js Trading Manager Store](https://node-trading-manager-store-tradingmanagerch-dev.apps.rm3.7wse.p1.openshiftapps.com/)

### GraphQL-Server

- [Java GraphQL Trading Manager Store](https://java-graphql-tradingmanagerch-dev.apps.rm3.7wse.p1.openshiftapps.com/)
- [Go GraphQL Trading Manager Store](https://go-gql-trading-manager-store-app-tradingmanagerch-dev.apps.rm3.7wse.p1.openshiftapps.com/)

### Kafka

Alle Backend-Server sind über Kafka verbunden. Wenn ein Server die Datenbank aktualisiert,
werden die Ereignisse an die anderen Server verteilt, damit verbundene Services die
Änderungen erhalten.

### Datenbank

PostgreSQL wird als Anwendungsdatenbank auf OpenShift verwendet.

## Camunda

- [Keycloak](https://camunda-keycloak-camundach01-dev.apps.rm2.thpm.p1.openshiftapps.com)
- [Camunda API](https://camunda-api-camundach01-dev.apps.rm2.thpm.p1.openshiftapps.com)
- [Optimize](https://camunda-optimize-camundach01-dev.apps.rm2.thpm.p1.openshiftapps.com)
- [Identity](https://camunda-identity-camundach01-dev.apps.rm2.thpm.p1.openshiftapps.com)

## Red Hat Developer Hub (RHDH)

- [Red Hat Developer Hub](https://redhat-developer-hub-rhdhch-dev.apps.rm3.7wse.p1.openshiftapps.com)

## Open WebUI für Ollama

- [Open WebUI für Ollama](https://ollama-ollama-webui-genaich-01-dev.apps.rm2.thpm.p1.openshiftapps.com)
