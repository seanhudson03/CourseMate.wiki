## Purpose: 
- We don't use a lot of external services mostly just firebase as a backend does most of the work

## Authentication
- Our authentication uses firebases built in authentication service using the username & password way of doing it

## Cloud Functions.  Overview of Cloud Functions used, their triggers, code, code documentation, and deployment
- We have only a few cloud functions, these are used to pull data from the database or modify data, for example in the search functionality we have a function to pull all the items from the database, then the search parameters can use this data to filter the returned items.

## Database Security. Describe database security rules and how/where they are set.
- The firestore security rules only allow the user who owns certain items to modify/delete them

## Metrics/Analytics.  Describe how all metrics are collected referring to specific services on the backend (e.g. Firebase Analytics).
- We use firebase analytics mostly to collect metrics from our app, this include things like Click through rate, NPS Score, DAU, and more
