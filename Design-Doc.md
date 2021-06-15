TL;DR; Easy to build, universal ML containers, that are fast and production ready.

# Value Proposition 

## Incredibly Simple to Use

_Problem: Building deployable models is more difficult than it needs to be. There’s a lot of unnecessary boilerplate code. Data scientists don’t care about the supporting code._

If you’ve got a model to hand, it’s really easy to create a deployable container.

**Create deployable artifacts with one command.** Inspired by Seldon’s use of s2i. Use the CLI to securely build model. Supports all common libraries. For example:
- Sklearn
- Pytorch
- Tensorflow
- XGBoost
- ...

**Choose between building locally, on your production cluster, or use an external service.** We leverage Kaniko to securely build containers. This means you can build your model container locally, by passing the model artifact, remotely on your production cluster, or even using an externally hosted service.

**Deploy your model to ML SaaS platforms.** Deploy your model directly to Modzy, Sagemaker, etc. (inspired by Serverless deploy)

**Python SDK.** Do all of the above from the CLI or the Python SDK.

## Defacto ML Containers

_Problem: Data Scientists don’t care about Docker. They don’t care about anything other than a model artifact. But they want something that can be deployed._

Our containers work with any orchestrator. KFServing promoted the idea of having pre-made containers that work with various trained models. We want to take this further and expose a unified interface that can be used with any serving platform. For example, this artifact can work with:
- KFServing
- Modzy
- Sagemaker…
- Seldon-Core
- HTTP
- etc.

**Our containers are the fastest and work with all use cases.** By creating our own containers, we will not only be able to own THE ML deployment part of the stack, we can add extra features like:
- Faster processing (no (multiple) HTTP requests, no Python, no Flask, no unnecessary calls, etc.)
- Batch workloads (only one-shot inference available at the moment)
- Streaming workloads
	
**Our containers are production ready and secure.** We improve the security posture of the containers by unifying:
- Container security best practices
- Dependency analysis
- Automated pipelines, etc.
- ...


# Requirements

## Installation

- Helm

## DS Interfaces

- Python SDK
- CLI

## Targets

- modzy
- Docker-registry
  - Needs devops user to configure registry credentials in a k8s secret
- download-tar
  - Passes url of object storage back to user
  - Demo: docker load < downloaded.tar; docker run ...

# Demos

## Simple HTTP Demo

1. Devops setup
2. containerizer.publish(“model.foo”, sklearn, target=”docker-registry”) [default?]
3a. !kubectl apply -f ‘apiVersion: v1/deployment… yaml which references registry repo for the model image’
3b. Or! `kubectl run` equivalent which is less typing

# Key Interfaces Discussion

## Python Model Interface

The trained model artefact implementation comes from a model training library.

Inspired by the MLFlow implementation: https://www.mlflow.org/docs/latest/python_api/mlflow.models.html#module-mlflow.models

TODO: Talk about removing the MLFlow dependency.

### Requirements

We propose the following:

```python
def load(self, context)
def predict(self, context, input) # Need to think about the data format of the input

# Optional methods
def preprocess(self, context, input)
def postprocess(self, context, output)
def explain(self, context, input) # <- PLACEHODLER - Called with every prediction - depends on implementation - TODO
def drift(self, context, input) # <- PLACEHODLER - Called with every prediction - depends on implementation - TODO
...
```

## Serving API

The API exposed to users:

- Modzy GRPC
- KFServing V1 REST
- [KFServing V2 REST](https://github.com/kubeflow/kfserving/blob/master/docs/predict-api/v2/required_api.md)
- KFServing V1 GRPC
- KFServing V2 GRPC
- [Triton Inference Server](https://github.com/triton-inference-server/server)

### Will

The API implementations will:

- Convert the data in the format of the API to the data format expected by the model interface.

### KFServing V2 REST

See: https://github.com/kubeflow/kfserving/blob/master/docs/predict-api/v2/required_api.md

In summary:

```
Health:

GET v2/health/live GET v2/health/ready GET v2/models/${MODEL_NAME}[/versions/${MODEL_VERSION}]/ready

Server Metadata:

GET v2

Model Metadata:

GET v2/models/${MODEL_NAME}[/versions/${MODEL_VERSION}]

Inference:

POST v2/models/${MODEL_NAME}[/versions/${MODEL_VERSION}]/infer
```


## Artifact Output

How to store the resulting artefacts. For example:

* Docker tarball
* Modzy model marketplace
* Docker hub