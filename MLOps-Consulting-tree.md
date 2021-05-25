## What we've got

Python microservice, you can make a request against it to specify the type of the model: xgboost, sklearn etc. Also send the model file(s) required to run it. Python microservice runs kaniko in a Kubernetes job. This builds the container image for you, leveraging the kfserving images that are designed for those flavors.

We were planning to integrate with KFserving, Kubeflow, MLflow, Sagemaker.

Also designed the proxy which acts as the intermediate between the Modzy API endpoints and the KFServing endpoints to adapt between them so we can reuse them.

We also have a Python SDK so that the data scientist can run:
```
containerizer.publish("file", sklearn)
```
To easily deploy the model into Modzy, or in an open source context could also be deployed to a Docker Registry.

We previously agreed that the "end" of the project is the container artifact.

You can make many parallel requests since we're using the k8s job, there's no problem because they can run in parallel.

API server streams the model files into object storage and then points the kaniko jobs at the files in object storage when building them into the container image.

## What language it's written in

* API server - Python
* Python SDK - Python
* Proxy (adapts between KFserving <> Modzy) is Golang
* CLI - doesn't exist yet, was planning to write in Golang

## Features

* Support for model files in tensorflow, sklearn, xgboost, pytorch

## SOW

Project 1: Adapting the model containerizer already developed to be suitable for use in the open source community, with code, logo, readme, docs site, test drive, Slack channel, defence compliance, Kubeflow, Mlflow & ClearML demos, and community push.