# Greer-ADFS-ServerSide
These are learning examples/ stepping stone for  ADFS-Federation Servers Playground 

Voici des exemples d'apprentissage pour l'environnement de test des serveurs de fédération ADFS.

Ce projet fournit un service PowerShell côté serveur pour gérer et automatiser les opérations liées à Active Directory Federation Services (ADFS).

## Fonctionnalités
- Exposition d’API REST simples via HttpListener.
- Gestion des certificats ADFS.
- Surveillance des services ADFS (Get-AdfsProperties, Get-AdfsFarmInformation).
- Journalisation JSON pour audit et traçabilité.

## Prérequis
- Windows Server 2019+ avec rôle ADFS installé.
- PowerShell 5.1+ ou PowerShell 7.x.
- Droits administratifs sur le serveur ADFS.

## Installation
```powershell
git clone https://github.com/<ton-org>/Gree-ADFS-ServerSide.git
Set-Location Gree-ADFS-ServerSide/src
Import-Module .\GreeADFS.psm1
