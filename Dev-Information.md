# Building and Testing the Container Locally

```sh
# Build the container
docker build -t "ContainerName" .
docker run --rm -v "$(pwd)":/app -w /app "ContainerName" python3 -m RSTemulator --test-file testfile/example.py
```

# Uploading the Image to the Registry

```
# Login credentials must be obtained separately (Jonas Eckert)
docker login https://cache-hub.ise-i.ostfalia.de
docker tag rst_aef:1.0 cache-hub.ise-i.ostfalia.de/rechnerstrukturen/rst_aef:1.0
docker push cache-hub.ise-i.ostfalia.de/rechnerstrukturen/rst_aef:1.0
```

# In a Jenkins Test

The Jenkins pipeline in Artemis clones two repositories:

1) The **Test** repository  
   Contains the configured Python test.

2) The **Assignment** repository  
   Contains the code created by the student.

## Folder Structure in the Workspace

```
|- Workspace
    |- Assignment
    |   |- main.s       # The file from the student
    |- test_config.py   # The test to be executed
```

## Configuration of the Build Step

The correct Docker image must then be defined:

```gradle
...
dockerImage = 'cache-hub.ise-i.ostfalia.de/rechnerstrukturen/rst_aef:1.0'
...
```

The ```t```st()``` step of the Jenkins pipeline is the one that may need to be adjusted:

```gradle
...
private void test() {
    stage('Build') {
        sh '''
            python3 -m RSTemulator -asm $WORKSPACE/Assignment/main.s --test-file $WORKSPACE/test_config.py
        '''
    }
}
...
```

An example configuration can be found in [Pipeline](https://gitlab.cup.ostfalia.de/fschmidt/rst-assembler-emulation-framework/-/blob/main/artemis/jenkins_build.gradle)