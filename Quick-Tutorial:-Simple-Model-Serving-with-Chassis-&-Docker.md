# Simple Model Serving with Chassis.ml & Docker

[Chassis](https://modzy.github.io/chassis/) and Docker can be used together to provide a simple model serving solution for small-scale projects. This tutorial will show you how to use them to serve a digit classification model and run inferences through it.

## 1. Install Docker

To start, make sure to [install Docker](https://docs.docker.com/engine/install/) on whatever device will be serving your models and running inferences. This could be on a laptop for prototyping or on a cloud instance for production.

## 2. Pull and run the Docker container

To pull the model we'll use for this tutorial, open up a terminal where ever you plan to serve your models and run the following command:

```bash
$ docker pull bmunday131/my-first-chassis-model:0.0.2
```

Once the container image is downloaded, get the ID of this chassis container image by running

```bash
$ docker images
```

which should show the following table

| REPOSITORY | TAG | IMAGE ID | CREATED | SIZE |
|-----------|---|---|---|---|
| bmunday131/my-first-chassis-model | 0.0.1 | b6b74fc9e7ea | 27 hours ago | 3.12GB |

copy the **IMAGE ID** and add run the following command after pasting the **IMAGE ID** at the end like this example below

```bash
$ docker run -p 45000:45000 b6b74fc9e7ea
```

This chassis model container is now live at 'localhost:45000' and is ready to run inferences via a gRPC client or, more conveniently, through the [chassisml Python SDK](https://pypi.org/project/chassisml/).

## 3. Set up Python Env

Next you'll need to set up a Python environment and install the chassisml SDK, which provides some simple functions for sending inference requests to a chassis container. Set up your environment anyway you like, but one easy way to get started is to navigate to the top level of the folder where you'll be writing your inference code and running the following commands:

```bash
$ python3 -m venv env
$ source env/bin/activate
$ pip install chassisml
```

## 4. Create inference script

You can copy the sample code below into a new python file and save it within your project folder.

```python
import chassisml

client = chassisml.ChassisClient("https://chassis.app.modzy.com/")

# Input format for this digits model
# NLP models can be called similarly, but the dataframe object would be replaced by raw text
# Just make sure to encode the input as bytes (i.e. b'text to send to model')
input_data = {"input": b"[[0.0, 0.0, 0.0, 1.0, 12.0, 6.0, 0.0, 0.0, 0.0, 0.0, 0.0, 11.0, 15.0, 2.0, 0.0, 0.0, 0.0, 0.0, 8.0, 16.0, 6.0, 1.0, 2.0, 0.0, 0.0, 4.0, 16.0, 9.0, 1.0, 15.0, 9.0, 0.0, 0.0, 13.0, 15.0, 6.0, 10.0, 16.0, 6.0, 0.0, 0.0, 12.0, 16.0, 16.0, 16.0, 16.0, 1.0, 0.0, 0.0, 1.0, 7.0, 4.0, 14.0, 13.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 14.0, 9.0, 0.0, 0.0], [0.0, 0.0, 8.0, 16.0, 3.0, 0.0, 1.0, 0.0, 0.0, 0.0, 16.0, 14.0, 5.0, 14.0, 12.0, 0.0, 0.0, 0.0, 8.0, 16.0, 16.0, 9.0, 0.0, 0.0, 0.0, 0.0, 3.0, 16.0, 14.0, 1.0, 0.0, 0.0, 0.0, 0.0, 12.0, 16.0, 16.0, 2.0, 0.0, 0.0, 0.0, 0.0, 16.0, 11.0, 16.0, 4.0, 0.0, 0.0, 0.0, 3.0, 16.0, 16.0, 16.0, 6.0, 0.0, 0.0, 0.0, 0.0, 10.0, 16.0, 10.0, 1.0, 0.0, 0.0], [0.0, 0.0, 5.0, 12.0, 8.0, 0.0, 1.0, 0.0, 0.0, 0.0, 11.0, 16.0, 5.0, 13.0, 6.0, 0.0, 0.0, 0.0, 2.0, 15.0, 16.0, 12.0, 1.0, 0.0, 0.0, 0.0, 0.0, 10.0, 16.0, 6.0, 0.0, 0.0, 0.0, 0.0, 1.0, 15.0, 16.0, 7.0, 0.0, 0.0, 0.0, 0.0, 8.0, 16.0, 16.0, 11.0, 0.0, 0.0, 0.0, 0.0, 11.0, 16.0, 16.0, 9.0, 0.0, 0.0, 0.0, 0.0, 6.0, 12.0, 12.0, 3.0, 0.0, 0.0], [0.0, 0.0, 0.0, 3.0, 15.0, 4.0, 0.0, 0.0, 0.0, 0.0, 4.0, 16.0, 12.0, 0.0, 0.0, 0.0, 0.0, 0.0, 12.0, 15.0, 3.0, 4.0, 3.0, 0.0, 0.0, 7.0, 16.0, 5.0, 3.0, 15.0, 8.0, 0.0, 0.0, 13.0, 16.0, 13.0, 15.0, 16.0, 2.0, 0.0, 0.0, 12.0, 16.0, 16.0, 16.0, 13.0, 0.0, 0.0, 0.0, 0.0, 4.0, 5.0, 16.0, 8.0, 0.0, 0.0, 0.0, 0.0, 0.0, 1.0, 16.0, 4.0, 0.0, 0.0], [0.0, 0.0, 10.0, 14.0, 8.0, 1.0, 0.0, 0.0, 0.0, 2.0, 16.0, 14.0, 6.0, 1.0, 0.0, 0.0, 0.0, 0.0, 15.0, 15.0, 8.0, 15.0, 0.0, 0.0, 0.0, 0.0, 5.0, 16.0, 16.0, 10.0, 0.0, 0.0, 0.0, 0.0, 12.0, 15.0, 15.0, 12.0, 0.0, 0.0, 0.0, 4.0, 16.0, 6.0, 4.0, 16.0, 6.0, 0.0, 0.0, 8.0, 16.0, 10.0, 8.0, 16.0, 8.0, 0.0, 0.0, 1.0, 8.0, 12.0, 14.0, 12.0, 1.0, 0.0]]"}
input_list = [input_data for _ in range(30)]

print("single input")
print(client.run_inference(input_data, container_url="localhost", host_port=45000))
print("multi inputs")
results = client.run_inference(input_list, container_url="localhost", host_port=45000)
for x in results:
    print(x)
```

Once you've pasted and/or modified this script, save it as "**chassis-inference.py**".

## 5. Run an inference

All that's left is to run the script you just saved:

```bash
$ python3 chassis-inference.py
```

### Model Output

The model should return json to the terminal that looks something like this. These are predicted values of the digits encoded in that matrix format above.

```json
[
  {
    "data": {
      "result": {
        "classPredictions": [
          {
            "class": "4",
            "score": "1"
          }
        ]
      }
    }
  },
  {
    "data": {
      "result": {
        "classPredictions": [
          {
            "class": "8",
            "score": "1"
          }
        ]
      }
    }
  },
  {
    "data": {
      "result": {
        "classPredictions": [
          {
            "class": "1",
            "score": "1"
          }
        ]
      }
    }
  },
  {
    "data": {
      "result": {
        "classPredictions": [
          {
            "class": "4",
            "score": "1"
          }
        ]
      }
    }
  },
  {
    "data": {
      "result": {
        "classPredictions": [
          {
            "class": "8",
            "score": "1"
          }
        ]
      }
    }
  }
]
```

### Docker Output

If you check the terminal where docker is running, you should see something like the following whenever you submit an inference. As you can see below, results are returned in just a few milliseconds.

```bash
INFO:interfaces.modzy.grpc_model.src.model_server:Model Initialized Successfully.
INFO:interfaces.modzy.grpc_model.src.model_server:The model is loaded.
Features: Batch Size 1, Adversarial Defence = False, Drift Detection = False, Explainable = False, Retrainable = None
INFO:interfaces.modzy.grpc_model.src.model_server:Completed call to Status Route in 1.59904146194458
INFO:interfaces.modzy.grpc_model.src.model_server:Processed item 1 as single input.
INFO:interfaces.modzy.grpc_model.src.model_server:Completed call to Run Route with 1 inputs in 0.003677845001220703. Inputs per second: 271.89835342927523
```