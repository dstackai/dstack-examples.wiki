[XGen-7B](https://huggingface.co/Salesforce/xgen-7b-8k-inst) is a new LLM by Salesforce, released under Apache 2.0.

This repository contains the source code of a [chatbot application](https://github.com/dstackai/dstack-examples/blob/main/xgen-chatbot/app.py), along with the `dstack` [configuration](https://github.com/dstackai/dstack-examples/blob/main/xgen-chatbot/.dstack.yml) that allows you to run this application in your cloud with a single command, automatically provisioning cloud resources for you.

## Prerequisites

## 1. Install and set up `dstack`

```shell
pip install "dstack[aws,gcp,azure]" -U
dstack start
```

Once the `dstack` server is up, [create a project](https://dstack.ai/docs/guides/projects/) with your cloud credentials (AWS, GCP, or Azure). Then, copy its `dstack config` command and run it to configure the CLI.

### 2. Clone the repo

```shell
git clone https://github.com/dstackai/dstack-examples
cd dstack-examples
dstack init
```

### 3. Create a profile

Create a [.dstack/profiles.yml](https://dstack.ai/docs/guides/tasks/#profiles) file that points to the created project and describes the resources.

Example:

profiles:
  - name: gcp
    project: gcp
    resources:
      memory: 48GB
      gpu:
        memory: 24GB
    default: true

## Run the app in your cloud

```
dstack run xgen-chatbot --build --reload
```

`dstack` will automatically forward the port to your local machine, providing secure and convenient access.

<img width="750" src="https://github.com/dstackai/dstack-examples/assets/54148038/f76b12c2-52b8-42a8-8298-7b137ec7f715">

For more details on how `dstack` works, check out its [documentation](https://dstack.ai/docs/).