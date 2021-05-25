# Modzy tree

## What we've got

Spring microservice where end user can put in model assets or resources obtained from 3rd party training tool or Sagemaker, Azure.

Model converter service will take info re model type and use boilerplate repository which builds off modzy template for what a modzy model is. Boilerplates are model templates for e.g. SageMaker and e.g. image classification, so info is pre-filled for user.

We plug the weights in, and convert to modzy model container, and go through to bringing model into platform & importing to marketplace specified by the user.

* Filesystem stuff: as a modzy service, we perform a reset between multiple builds to return to a common state to ensure the build is going to execute correctly. Kaniko only lets us do one build at a time, so microservice has a mutex.

There are microservices and various dockerfiles, when building containers we focus on python. There are templates that are used as base containers. They have stuff filled in, e.g. sklearn has the right libs, Tensorflow has CUDA stuff etc.

We've put emphasis on ensuring the containers are hardened, meet guidelines from defence department. Best practices for production container delivery.

## What language it's written in

* Java: this is what the modzy backend team are familiar with, to integrate with boilerplate stuff in Modzy.
* Boilerplate repository are python repos built with python template.

NB: v2 container spec is gRPC based. There's a proto file for the API the container needs to implement. Implementation of gRPC service could be left to the user.

## Features

* Pre-processing: for sagemaker algos goal is to replicate the `sagemaker deploy` functionality, assuming client is doing preprocessing. MLflow provides capability to save out an MLmodel, wrapper around support for different frameworks, you can provide preprocessing as a function in that class.
* Drift and explainability: achieved by having containers have those routes in there. When someone says they want explainability for image classification it calls it as part of the `run` route.
  * Explainability in modzy container v2 spec: output from spec has 3 components: (1) main result required inference result, (2) explainability result, you can specify from standardized results formats/explainability formats for image transformation on adding explainability mask (highlighted pixels) on an image; you can use LIME or SHAP and you just have to conform to the format.
  * Interested in doing this with drift as well but not sure it's easy.
* General strategy: optional, but enabling additional functionality. Interested in interop and standards.
