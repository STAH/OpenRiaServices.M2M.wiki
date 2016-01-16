# Overview
OpenRIAServices.M2M is an extension for OpenRIAServices that adds support for many-2-many relations.

# Features

* Can be installed with NuGet.
* Supports Entity Framework code-first, model first, and DbContext.
* A strongly-typed configuration mechanism using the Fluent Metadata API for OpenRIAServices
* A code generator that seamlessly integrates with the code generator of OpenRIAServices.
* Requires only a minimal adaption of your data model (see StepByStepInstructions).
* Supports many-2-many relations with composite keys.

# Download

OpenRIAServices.M2M is distributed as a collection of NuGet packages:
* OpenRIAServices.M2M This is the server-side part of OpenRIAServices.M2M. It contains an entity code generator and an extension to the fluent metadata configuration for OpenRIAServices.
* OpenRIAServices.M2M.LinkTable This is a generic link table implementation that is used for creating "link table" views for your M2M relations (see GeneralOverview).
* OpenRIAServices.M2M.Silverlight This is the client-side part of M2M4RIA. It contains classes for creating M2M views (see GeneralOverview).

# Usage

* Add the OpenRIAServices.M2M NuGet packages to your solution.
* Create LinkTable entities (By subclassing a generic LinkTable class provided by OpenRIAServices.M2M).
* Extend your data model with "link table" views.
* Configure your M2M relations using the fluent metadata API.
* Add Insert/Delete operations to your domain service for your link table entities

A complete step-by-step guide is provided here.

# Demo
The source code repository contains a sample application that shows how OpenRIAServices.M2M can be used.
