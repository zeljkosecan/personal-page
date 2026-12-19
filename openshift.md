---
layout: default
title: OpenShift project
description: Project overview and live deployment link for a project hosted on OpenShift.
lang: en
translation: /de/openshift.html
---

<p class="eyebrow"><span class="status-dot"></span> PROJECT · OPENSHIFT</p>

# Project deployed on OpenShift

Trading Manager Store applications provide application information, configuration guidance,
download links, ratings, comments, and reviews in a distributed, cloud-native environment.

<p class="hero-actions">
  <a class="button button-secondary" href="{{ '/' | relative_url }}">Back to profile</a>
</p>

## Overview

A collection of Trading Manager Store applications deployed on OpenShift. The apps provide
information about how to configure the Trading Manager application, download links,
application information, ratings, comments, and reviews.

## My contribution

Designed and implemented the frontend applications, backend APIs, cloud deployments,
database integration, and event communication between the services. Deployments are
automated with Tekton pipelines and Helm charts.

## Technologies

OpenShift, Kubernetes, Java, Kotlin, Go, .NET, Python, Node.js, React, Angular, Vue.js,
GraphQL, REST, Kafka, PostgreSQL, Tekton, and Helm.

## Trading Manager Store

### Static servers

- [React + Vite + TypeScript Trading Manager Store](https://react-vite-ts-trading-manager-store-tradingmanagerch-dev.apps.rm3.7wse.p1.openshiftapps.com/)
- [Angular Trading Manager Store](https://angular-trading-manager-store-tradingmanagerch-dev.apps.rm3.7wse.p1.openshiftapps.com/)
- [Vue.js Trading Manager Store](https://vue-trading-manager-store-tradingmanagerch-dev.apps.rm3.7wse.p1.openshiftapps.com/)

### Backend servers

- [Kotlin Trading Manager Store](https://python-trading-manager-store-tradingmanagerch-dev.apps.rm3.7wse.p1.openshiftapps.com/)
- [Java Trader Store API](https://java-trader-store-api-tradingmanagerch-dev.apps.rm3.7wse.p1.openshiftapps.com/)
- [Go Trading Manager Store](https://go-trading-manager-store-app-tradingmanagerch-dev.apps.rm3.7wse.p1.openshiftapps.com/)
- [.NET Trading Manager Store API](https://net-trading-manager-store-api-tradingmanagerch-dev.apps.rm3.7wse.p1.openshiftapps.com/)
- [Python Trading Manager Store](https://python-trading-manager-store-tradingmanagerch-dev.apps.rm3.7wse.p1.openshiftapps.com/)
- [Node.js Trading Manager Store](https://node-trading-manager-store-tradingmanagerch-dev.apps.rm3.7wse.p1.openshiftapps.com/)

### GraphQL servers

- [Java GraphQL Trading Manager Store](https://java-graphql-tradingmanagerch-dev.apps.rm3.7wse.p1.openshiftapps.com/)
- [Go GraphQL Trading Manager Store](https://go-gql-trading-manager-store-app-tradingmanagerch-dev.apps.rm3.7wse.p1.openshiftapps.com/)

### Kafka

All backend servers are connected through Kafka. When one server updates the database,
the event is distributed to the other servers so that connected services receive updates.

### Database

PostgreSQL is used as the application database on OpenShift.

## Camunda

- [Keycloak](https://camunda-keycloak-camundach01-dev.apps.rm2.thpm.p1.openshiftapps.com)
- [Camunda API](https://camunda-api-camundach01-dev.apps.rm2.thpm.p1.openshiftapps.com)
- [Optimize](https://camunda-optimize-camundach01-dev.apps.rm2.thpm.p1.openshiftapps.com)
- [Identity](https://camunda-identity-camundach01-dev.apps.rm2.thpm.p1.openshiftapps.com)

## Red Hat Developer Hub (RHDH)

- [Red Hat Developer Hub](https://redhat-developer-hub-rhdhch-dev.apps.rm3.7wse.p1.openshiftapps.com)

## Ollama Open WebUI

- [Open WebUI for Ollama](https://ollama-ollama-webui-genaich-01-dev.apps.rm2.thpm.p1.openshiftapps.com)
