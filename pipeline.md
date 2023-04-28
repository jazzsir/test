# Pipeline

> 이 문서는 CLOps Pipeline 적용을 가이드 드리는 문서입니다.

CLOps에서는 Argo Workflows(v3.1.13)와 Kubeflow Pipelines(v1.8.1)를 제공하고 있습니다.
두 가지 모두 Container 기반으로 다양한 형태의 Workflow를 제공해주는 플랫폼입니다.


## Install
Pipeline은 [Dashboard](https://clops.clova.ai) 프로젝트 선택 후 Pipeline 메뉴에서 생성할 수 있습니다.

Pipeline 메뉴에 진입 후 `Create a new pipeline` 버튼을 클릭합니다.
<kbd>![install_1](../../assets/pipeline/install_1.png)</kbd>

Pipeline의 Artifact 저장소는 기본 Artifact 저장소와 외부 Artifact 저장소 중에서 선택하여 생성할 수 있습니다.
!!! info
    1. 기본 Artifact 저장소에 큰 파일을 빈번하게 쓸 경우, 간헐적으로 오류가 발생 할 수 있으므로, 2G이상의 파일을 빈번하게 써야할 경우라면 기본 Artifact 저장소 보다는 안정적인 외부 Artifact 저장소를 사용하시기 바랍니다.  
    2. 이미 생성된 Pipeline은 Artifact 설정을 변경할 수 없습니다. 변경을 위해서는 pipeline을 삭제 후 재 생성 하시기 바랍니다.
        - Artifact에 저장된 Data는 삭제되지만, Workflow/CronWorkflow/WorkflowTemplate 등 CR(Custom Resource)은 유지됩니다.

### 기본 Artifact 저장소 사용
Nubes 기반의 MinIO를 이용합니다. 

사용하고자하는 Pipleine을 선택 후 `Create` 버튼을 클릭합니다.
<kbd>![install_2a](../../assets/pipeline/install_2a.png)</kbd>

### 외부 Artifact 저장소 사용
현재 Argo pipeline Type만 지원 합니다.  
외부 Artifact 저장소로는 [MLOps Data팀의 S3저장소](https://oss.navercorp.com/clova-data-platform/public-issues/issues/new?assignees=hyunjun-son%2C+s-b&labels=CLOVA+Storage+%EC%82%AC%EC%9A%A9+%EB%93%B1%EB%A1%9D&template=clova-storage---------.md&title=CLOVA+Storage+%EC%82%AC%EC%9A%A9+%EB%93%B1%EB%A1%9D+%EC%8B%A0%EC%B2%AD)를 사전에 신청하여 사용할 수 있습니다.

`Artifact settings`를 클릭하여 사전에 준비된 외부 Artifact 저장소를 설정한 후 `Create` 버튼을 클릭합니다.
<kbd>![install_2b](../../assets/pipeline/install_2b.png)</kbd>

Install은 약 1분 내외로 완료가 됩니다. 만약 10분 이상 완료가 되지 않는다면 관리자에게 문의 부탁드립니다. 
<kbd>![install_3](../../assets/pipeline/install_3.png)</kbd>

## Artifact
Argo Workflows와 Kubeflow Pipelines는 각 Workflow 사이에서 데이터를 공유하기 위해 Artifact라는 것을 활용할 수 있습니다.
CLOps Pipeline에서는 기본적으로 MinIO를 Artifact 저장소로 설치하고 있습니다.
MinIO는 S3 인터페이스를 지원하는 Object Storage입니다.
Artifact 탭에서 제공하는 MinIO Browser를 통해 Workflow에서 발생한 여러 Output 파일을 확인하거나 다운로드 받을 수 있습니다.
<kbd>![artifact_1](../../assets/pipeline/artifact_1.png)</kbd>

!!! info
    외부 Artifact 저장소는 별도 제공하는 Web UI를 이용하시기 바랍니다.

### Artifact 인증 
Artifact Browser에 로그인하기 위한 Access Key와 Secret Key는 아래 명령어를 통하여 확인할 수 있습니다.

Access Key : `clops kubectl get secret clops-minio-artifact --template={{.data.accessKey}} | base64 -D`  
Secret Key : `clops kubectl get secret clops-minio-artifact --template={{.data.secretKey}} | base64 -D`   

## Endpoint
Argo Workflows와 Kubeflow Pipelines는 모두 SDK를 이용하여 모든 기능을 API로 사용할 수 있습니다.  
API의 Endpoint는 `Summary` 메뉴에서 확인하실 수 있습니다.
<kbd>![endpoint_1](../../assets/pipeline/endpoint_1.png)</kbd>

!!! bug
    Kubeflow SDK를 사용할 경우 Kubeflow SDK 이슈로 https 통신이 불가능합니다. http로 호출해주세요.

## Image Registry
Pipeline은 Container 기반으로 다양한 Image 필요로 합니다. 인증을 필요로하는 Private Registry는 `Operations > Credentials` 메뉴에서 등록 가능합니다.

## Delete
생성된 Pipeline은 프로젝트를 삭제하면 자동으로 삭제 되며, 직접 수동으로 삭제할 수도 있습니다.  
삭제된 Pipeline의 데이터들은 복구가 불가능합니다.
<kbd>![delete_1](../../assets/pipeline/delete_1.png)</kbd>

## Workflows
!!! info
    Argo Workflows와 Kubeflow Pipelines의 Timezone은 UTC+0입니다. 반복적으로 수행해야하는 Workflow 작성시 주의해주세요.

### Workflow 자원 설정
CLOps의 [Pipeline machine type](../core_concepts/pipeline_machinetype.md)으로 Workflows에 자원을 할당 할 수 있습니다.
Machine type이 지정되어 있지 않으면 기본 pipeline machine type(`pipe-cpu-half-v1`)이 할당됩니다.  
GPU 자원을 사용해야 하거나 기본 Machine Type 보다 많은 자원이 필요한 경우에는 [Machine Quota](../../getting_started/index.md#machine-quota)를 참조하여 Pipeline용 Machine Type을 할당받고 아래 예제처럼 Argo workflows와 kubeflow pipelines 에 적용하시기 바랍니다.  
(Machine Type에 정의된 메모리 상한을 초과할 경우 Out of memory(OOM)로 종료 될 수 있습니다.)

Argo workflows: `scheduling.clops.clova.ai/machine-type` annotation으로 Machine Type 적용
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: hello-world-
spec:
  entrypoint: whalesay
  templates:
  - name: whalesay
    metadata:
      annotations:
        scheduling.clops.clova.ai/machine-type: pipe-cpu-n2-v1
    container:
      image: docker/whalesay:latest
      command: [cowsay]
      args: ["hello world"]
```

Kubeflow pipelines: `add_pod_annotation` 으로 Machine type 적용
```python
import kfp
import kfp.dsl as dsl

endpoint = "<Kubeflow Ednpoint(Dashboard > Pipeline > Summary > Endpoint에서 확인하실 수 있습니다>"
token = "<CLOps에서 발급 받은 Token>"

@dsl.pipeline(
    name='hello world',
    description='sample pipeline'
)
def sample_pipeline():
    message = "hello world"

    op = dsl.ContainerOp(
        name='hello-world',
        image='alpine',
        command=['sh', '-c'],
        arguments=['echo %s' % message])

    op.add_pod_annotation("scheduling.clops.clova.ai/machine-type", "pipe-cpu-n2-v1")

if __name__ == '__main__':
    client = kfp.Client(host=endpoint, existing_token=token)

    client.create_run_from_pipeline_func(sample_pipeline, arguments={})
```

### Argo Workflows
Argo Workflows와 관련된 예제는 [이곳](https://github.com/argoproj/argo-workflows/tree/master/examples)에서 확인하실 수 있습니다.

Artifacts로 스텝간에 데이터를 공유할 수 있습니다.  
아래는 개별 파일을 Artifact를 통해 공유하는 예제입니다.  
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: artifact-passing-
spec:
  entrypoint: artifact-example
  templates:
  - name: artifact-example
    steps:
    - - name: generate-artifact
        template: whalesay
    - - name: consume-artifact
        template: print-message
        arguments:
          artifacts:
          # generate-artifact 단계에서 만들어진 output artifacts 중 hello-art artifact를 message로 선언된 input artifact에 위치시킵니다
          - name: message
            from: "{{steps.generate-artifact.outputs.artifacts.hello-art}}"

  - name: whalesay
    metadata:
      annotations:
        scheduling.clops.clova.ai/machine-type: pipe-cpu-n2-v1
    container:
      image: docker/whalesay:latest
      command: [sh, -c]
      args: ["sleep 1; cowsay hello world | tee /tmp/hello_world.txt"]
    outputs:
      artifacts:
      # /tmp/hello_world.txt 파일은 hello-art.tgz로 압축되어 Artfifcat 저장소(MinIO)에 업로드 됩니다 
      - name: hello-art
        path: /tmp/hello_world.txt

  - name: print-message
    inputs:
      artifacts:
      # input artifact로 지정된 파일을 /tmp/message에 위치시킵니다 
      # input artifact를 지정할 때에는 artifacts name이 꼭 일치해야합니다 
      # templates.steps.[name=consume-artifact].arguments.artifacts에서 message라는 name을 참조하고 있습니다 
      - name: message
        path: /tmp/message
    container:
      image: alpine:latest
      command: [sh, -c]
      args: ["cat /tmp/message"]
```

개별 파일 외에도 아래처럼 특정 디렉토리를 Artifact를 통해 공유 할 수 있습니다.
```yaml 
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: artifact-passing-
spec:
  entrypoint: artifact-example
  templates:
  - name: artifact-example
    steps:
    - - name: generate-artifact
        template: whalesay
    - - name: consume-artifact
        template: print-message
        arguments:
          artifacts:
          - name: messages
            from: "{{steps.generate-artifact.outputs.artifacts.hello-art}}"

  - name: whalesay
    metadata:
      annotations:
        scheduling.clops.clova.ai/machine-type: pipe-cpu-n2-v1
    container:
      image: docker/whalesay:latest
      command: [sh, -c]
      args: ["sleep 1; cowsay hello world | tee /tmp/hello_world.txt"]
    outputs:
      artifacts:
      # /tmp 디렉토리는 hello-art.tgz로 압축되어 Artfifcat 저장소(MinIO)에 업로드 됩니다 
      - name: hello-art
        path: /tmp

  - name: print-message
    inputs:
      artifacts:
      # input artifact로 지정된 파일을 /tmp에 위치시킵니다 
      - name: messages
        path: /tmp
    container:
      image: alpine:latest
      command: [sh, -c]
      args: ["cat /tmp/hello_world.txt"]
```

`spec.templates.output`과 `spec.templates.input`으로 Artifact 저장소에 데이터를 저장하고 다른 스텝에서 해당 데이터를 활용할 수 있습니다.  
주의할 점은 `spec.templates.input.artifacts.s3`가 적용된 스텝에서 `bucket`과 `key`로 명시된 Bucket내 path의 모든 파일들을 가져오기 때문에
`key`에 명시된 path에 너무 많은 파일이 있는 경우 파일을 다운받는데 시간이 너무 오래 걸리거나 Timeout 오류가 발생할 수 있으므로 
아래 예제처럼 [워크플로우 변수](https://argoproj.github.io/argo-workflows/variables/) 를 이용하여 각 실행마다 별도의 `key`를 적용하거나 파일을 작업별로 분할하여 저장/관리하시기 바랍니다.

```yaml 
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  name: artifact-example
spec:
  entrypoint: s3artifact-example
  templates:
  - name: s3artifact-example
    dag:
      tasks:
      - name: generate-artifact
        template: generate
      - name: transform-artifact
        dependencies: [generate-artifact]
        template: transform
  - name: generate
    container:
      image: alpine:latest
      command: [sh, -c]
      args: ["echo CLOps > /tmp/data.txt"]
    outputs:
      artifacts:
      - name: data-art
        path: /tmp/data.txt
        s3:
          accessKeySecret:
            key: accessKey
            name: clops-minio-artifact
          secretKeySecret:
            key: secretKey
            name: clops-minio-artifact
          endpoint: minio-service.clops-p-hbseo-argo:9000
          insecure: true
          bucket: dataset
          key: test-{{workflow.name}}-{{workflow.creationTimestamp}}/data.txt
  - name: transform
    container:
      image: alpine:latest
      command: [sh, -c]
      args: ["echo ETL Example >> /my-artifact/data.txt"]
    inputs:
      artifacts:
      - name: message
        path: /my-artifact/data.txt
        s3:
          accessKeySecret:
            key: accessKey
            name: clops-minio-artifact
          secretKeySecret:
            key: secretKey
            name: clops-minio-artifact
          endpoint: minio-service.clops-p-hbseo-argo:9000
          insecure: true
          bucket: dataset
          key: test-{{workflow.name}}-{{workflow.creationTimestamp}}/data.txt
    outputs:
      artifacts:
      - name: data-art
        path: /my-artifact/data.txt
        s3:
          accessKeySecret:
            key: accessKey
            name: clops-minio-artifact
          secretKeySecret:
            key: secretKey
            name: clops-minio-artifact
          endpoint: minio-service.clops-p-hbseo-argo:9000
          insecure: true
          bucket: dataset
          key: test-{{workflow.name}}-{{workflow.creationTimestamp}}/transformed-data.txt
```

### Kubeflow Pipelines

Kubeflow Pipelines은 SDK를 통하여 Workflow를 작성 및 실행 할 수 있습니다.  
> SDK 설치에 대한 가이드는 [이곳](https://www.kubeflow.org/docs/components/pipelines/sdk/install-sdk/)을 참고해주세요.  
> Kubeflow Pipelines와 관련된 예제는 [이곳](https://github.com/kubeflow/pipelines/tree/master/samples/core)에서 확인하실 수 있습니다.

```python
import kfp
import kfp.dsl as dsl

endpoint = "<Kubeflow Ednpoint(Dashboard > Pipeline > Summary > Endpoint에서 확인하실 수 있습니다>"
token = "<CLOps에서 발급 받은 Token>"

@dsl.pipeline(
    name='hello world',
    description='sample pipeline'
)
def sample_pipeline():
    message = "hello world"

    op = dsl.ContainerOp(
        name='hello-world',
        image='alpine',
        command=['sh', '-c'],
        arguments=['echo %s' % message])

    op.add_pod_annotation("scheduling.clops.clova.ai/machine-type", "pipe-cpu-n2-v1")

if __name__ == '__main__':
    client = kfp.Client(host=endpoint, existing_token=token)

    # Kubeflow Workflow 실행과 관련된 다양한 설정을 할 수 있습니다.
    # https://kubeflow-pipelines.readthedocs.io/en/stable/source/kfp.dsl.html#kfp.dsl.PipelineConf 
    pipeline_conf = kfp.dsl.PipelineConf()
    pipeline_conf.image_pull_policy = "Always"
    pipeline_conf.ttl_seconds_after_finished = 10

    # sample_pipeline 함수를 Workflow(yaml)로 컴파일하여 yaml을 생성할 수 있습니다
    kfp.compiler.Compiler().compile(sample_pipeline, __file__ + '.yaml', pipeline_conf=pipeline_conf)

    # sample_pipeline 을 Kubeflow에 실행합니다 
    client.create_run_from_pipeline_func(sample_pipeline, arguments={}, pipeline_conf=pipeline_conf)
```

## SharedModel
SharedModel은 Model registry의 저장된 모델을 [Kubernetes Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)에 다운 받을 수 있는 기능입니다.
이렇게 사전에 다운 받은 모델을 Argo workflows나 Kubeflow pipelines에서 활용함으로써 Workflow 실행시간을 단축 시킬 수 있습니다.

### 사용 방법
사용 방법은 아래와 같습니다.

1. SharedModel 저장 용량 신청 
    - 프로젝트에 기본으로 50G가 제공됩니다. 이 이상이 필요하신 경우, [yobi](https://yobi.navercorp.com/CLOps/boards/13)를 통해서 용량을 신청하시기 바랍니다.

2. SharedModel CR(Custom Resource) 생성
    - `spec.registries`에 모델의 URI와 저장될 Path를 지정하여 다수의 모델을 SharedModel의 볼륨에 다운받을 수 있습니다.
    ```yaml
    # SharedModel 예시
    apiVersion: extension.clops.clova.ai/v1alpha1
    kind: SharedModel
    metadata:
      name: <<SharedModel 이름>>
    spec:
      size: "10G"
      registries:
      - uri: clops://<<모델1 URI>>
        path: /<<모델1 저장할 path>>
      - uri: clops://<<모델2 URI>>
        path: /<<모델2 저장할 path>>
    ```
    - clops 명령어로 SharedModel을 배포합니다.
    ```sh
    $ clops k create -f ./sharedmodel.yaml
    ```

3. SharedModel 상태 확인
    - `DOWNLOAD STATE`가 `Complete`인지 확인하고 SharedModel이 생성한 PVC 이름을 확인합니다.
    ```sh
    $ clops k get sharedmodel
    NAME              DOWNLOAD STATE   PVC   AGE
    multiple-models   In Progress            7s
    
    $ clops k get sharedmodel
    NAME              DOWNLOAD STATE   PVC                                          AGE
    multiple-models   Complete         sharedmodel-multiple-models-20230105090013   6m
    ```

4. SharedModel 다운로드 로그 확인 
    - 아래 명령어로 다운로드 중인 SharedModel의 로그를 확인 할 수 있습니다.
    ```sh
    clops k logs -l clops.clova.ai/sharedmodel-name=<<SharedModel 이름>>
    ```
    !!! info
        일정 시간(다운로드 성공: 120초, 다운로드 실패: 600초)이 지나면 로그는 사라집니다.

5. SharedModel 볼륨 적용: 아래와 같이 Argo Workflows와 Kubeflow Pipelines에 적용하면 `/sharedmodel/<<SharedModel 이름>>` 경로에 SharedModel 볼륨이 마운트 됩니다.
    - Argo Workflows: `container`를 포함하는 template에 `pipeline.clops.clova.ai/sharedmodel-name` annotations로 SharedModel을 적용합니다.
    ```yaml
    apiVersion: argoproj.io/v1alpha1
    kind: Workflow
    metadata:
      name: sharedmodel-volumes
    spec:
      entrypoint: sharedmodel-volumes-example
      templates:
      - name: sharedmodel-volumes-example
        steps:
        - - name: check
            template: check-vol
      - name: check-vol
        metadata:
          annotations:
            pipeline.clops.clova.ai/sharedmodel-name: <<SharedModel 이름>>
        container:
          image: alpine:latest
          command: [sh, -c]
          args: ["ls /mnt/vol"]
          volumeMounts:
          - name: workdir
            mountPath: /mnt/vol
    ```
    - Kubeflow Pipelines: KFP의 `add_pod_annotation` DSL을 이용하여 `pipeline.clops.clova.ai/sharedmodel-name` annotations로 SharedModel을 적용합니다.
    ```python
    import kfp
    import kfp.dsl as dsl
    
    endpoint = "<Kubeflow Ednpoint(Dashboard > Pipeline > Summary > Endpoint에서 확인하실 수 있습니다>"
    token = "<CLOps에서 발급 받은 Token>"
    
    @dsl.pipeline(
        name='hello world',
        description='sample pipeline'
    )
    def sample_pipeline():
        message = "hello world"
    
        op = dsl.ContainerOp(
            name='hello-world',
            image='alpine',
            command=['sh', '-c'],
            arguments=['echo %s' % message])
    
        op.add_pod_annotation("pipeline.clops.clova.ai/sharedmodel-name", "<<SharedModel 이름>>")
    
    if __name__ == '__main__':
        client = kfp.Client(host=endpoint, existing_token=token)
    
        client.create_run_from_pipeline_func(sample_pipeline, arguments={})
    ```
    !!! info
        - 이전에 안내 드렸던 SharedModel의 PVC를 직접 마운트 하는 방식도 계속 사용 가능합니다.
    

6. SharedModel 삭제
    - clops 명령어로 SharedModel을 삭제합니다.
    ```sh
    $ clops k delete sharedmodel <<SharedModel 이름>>
    ```
7. SharedModel 업데이트
    - SharedModel 생성 후 Model registry의 해당 모델이 업데이트되었다면 아래 절차대로 SharedModel을 재 생성하여 업데이트 합니다. 
        1. 기존에 SharedModel을 참조하는 Workflow가 실행중이라면 재 생성 되지 않으므로, 모두 종료합니다.
        2. [yq](https://github.com/mikefarah/yq) 와 [jq](https://stedolan.github.io/jq/download/) 명령어를 설치합니다. 
        3. 아래 명령어로 SharedModel을 재 생성합니다.
        ```sh
        $ SHAREDMODEL_NAME=<<SharedModel 이름>>
        $ clops k get sharedmodel $SHAREDMODEL_NAME -o=json |\
                  jq 'del(.metadata.annotations,.metadata.managedFields,.status,.metadata.uid)' | yq eval - -P > tmp.yaml \
                  && clops k delete sharedmodel $SHAREDMODEL_NAME \
                  && clops k apply -f tmp.yaml \
                  && rm tmp.yaml
        ```

### 제약 사항
SharedModel로 생성한 볼륨 크기가 커져서 발생할 수 있는 스토리지 이슈를 방지하기 위해 아래와 같은 제약이 있습니다. 

1. SharedModel의 내용을 변경할 수 없습니다. 변경이 필요하면 삭제 후 재생성 하시기 바랍니다.
2. SharedModel로 생성된 볼륨은 읽기 전용입니다. 즉, Workflow에서 마운트된 SharedModel 볼륨은 쓰기는 불가하고 읽기만 가능합니다.
3. SharedModel로 다운로드한 모델이 Model Registry에서 업데이트 되었을 경우, SharedModel에 자동 반영되지 않습니다. 업데이트가 필요하면 SharedModel을 삭제 후 재생성 합니다.


## mc 명령어

mc(MinIO Client)는 MinIO 서버나 s3기반의 스토리지와 상호작용하기 위한 명령어 기반의 클라이언트 도구입니다. 
mc 명령어를 사용하여 오브젝트 스토리지를 다양한 방법으로 관리할 수 있습니다. 

### 설치
[설치 가이드](https://min.io/docs/minio/linux/reference/minio-mc.html)를 참조하시기 바랍니다.

### 로그인

```bash
$ SECRET_NAME="기본 Artifact 저장소는 'clops-minio-artifact', 외부 Artifact 저장소는 'clops-external-artifact'"
$ ACCESS_KEY=$(clops k get secret $SECRET_NAME --template={{.data.accessKey}} | base64 -D)
$ SECRET_KEY=$(clops k get secret $SECRET_NAME --template={{.data.secretKey}} | base64 -D)
$ ARTIFACT_URL="CLOps Web UI -> project -> <<PROJECT 선택>> -> pipeline -> settings 에서 확인되는 artifact 주소"
$ mc config host add clops-minio https://$ARTIFACT_URL $ACCESS_KEY $SECRET_KEY 
```

### mc 명령어 사용

등록된 서버 목록
```bash
$ mc alias list
```

Bucket과 Object 목록
```bash
$ mc ls clops-minio
```

그 외 mc 명령어가 제공하는 기능은 [가이드](https://min.io/docs/minio/linux/reference/minio-mc.html)를 참조하시기 바랍니다.
