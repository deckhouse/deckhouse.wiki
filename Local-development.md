Create the following symlink to make the development process more convenient:

```bash
sudo ln -s "$PWD" /deckhouse
```

In macOS, if the root filesystem is in a Read-only mode, use the following command to create a symlink:

```bash
echo -e "deckhouse\t$PWD" | sudo tee /etc/synthetic.conf
```

and reboot the OS.

NB: Both commands must be executed in the root directory of the repository.

## Running tests

1. [Login](https://pult.flant.com/projects/dev-rnd/services/2c15f630-8072-43bc-a17b-61135fa88fcf) to the docker registry to store werf stages:

   ```shell
   docker login https://dev-registry.deckhouse.io/
   ```

2. Invoke the `./testing/run` script and pass to it the filename.

Type                                    | File
----------------------------------------|-----------------------------------------------------------------
All tests in the current directory      | `./testing/run .`
All matrix tests                        | `./testing/run testing/matrix`
Hook configuration tests                | `./testing/run testing/hooks_configuration`
All global hook tests                   | `./testing/run global-hooks`
All tests of a specific module          | `./testing/run modules/150-user-authn`
Helm template tests of the module       | `./testing/run modules/150-user-authn/template_tests`<small><br />(any file in the template_tests or templates directory)</small>
Matrix tests of the module              | `./testing/run modules/150-user-authn/values_matrix_test.yaml`
All tests of hooks of a specific module | `./testing/run modules/150-user-authn/hooks`
Single hook test                        | `./testing/run modules/150-user-authn/hooks/some_hook_test.go`<small><br />or<br /></small>`./testing/run ./modules/150-user-authn/hooks/some_hook`<small><br />or<br /></small>`./testing/run ./gobal-hooks/some_hook_test.go`<small><br />or<br /></small>`./testing/run ./global-hooks/some_hook`<small><br />(you can find out how to run a specific `Context` or `It` in the Ginkgo [documentation](https://onsi.github.io/ginkgo/#focused-specs))</small>
All hook tests in the directory         | `./testing/run modules/150-user-authn/hooks/some_dir/and_yet_another`<small><br />or<br /></small>`./testing/run ./global-hooks/some_dir/and_yet_another`

**Caution!** Multiwerf is required to run tests; please, [install it](https://werf.io/documentation/guides/installation.html).

Enter the following command to exec to the container where the tests are running:

```shell
docker exec -ti deckhouse-testing bash
```

## Running and debugging GoLand tests

### Running tests with GoLand

1. Select the Run/Debug Configuration in the upper-right corner of the screen:

   ![Select the Run/Debug Configuration](https://github.com/deckhouse/deckhouse/raw/main/docs/documentation/pages/internal/images/running-tests-from-golang/00-select-configuration.jpg)
2. Select the file (or directory) to run the tests for (either in Project or by focusing on the open file).
3. Run the tests by pressing `Ctrl-R`.

   > **Caution!**
   > 1. Note that the first run takes some time.
   > 2. The stop button works as intended – click it if you need to stop the test (it does not work during debugging).

### Debugging tests with GoLand

1. Set the brake point.
2. Switch to Debug Tests from Run/Debug Configuration.
3. Make sure that the file to run is in focus.
4. Run debugging by pressing `Ctrl-D`.

   > **Caution!**
   > 1. Note that the first run takes some time.
   > 1. Currently, you cannot view stout during debugging due to Goland bugs. Use the following command:
   >
   >    ```bash
   >    tail -f /tmp/deckhouse-testing-debug.log
   >    ```

1. In some cases, the Stop button does not stop the debugging process. Suppose you run some "heavy" task that takes a long time to complete and eats up CPU resources (e.g., all the tests). In this case, you need to exec to the deckhouse-testing container and kill the relevant processes.
1. Suppose the hotkey stopped responding (and the Debug button in the Debug Tests configuration is gone) for some reason. In this case, you need to find the running testing/run script and kill it.

### Configuring

1. Add two External Tools:
   1. Open the External Tools section on the project's Preferences and click "+":
      ![Open the External Tools](https://github.com/deckhouse/deckhouse/raw/main/docs/documentation/pages/internal/images/running-tests-from-golang/01-external-tools.jpg)
   2. Enter the following parameters and create an External Tool for running the tests:
      ![Create an External Tool for running the tests](https://github.com/deckhouse/deckhouse/raw/main/docs/documentation/pages/internal/images/running-tests-from-golang/02-external-tool-for-running-tests.jpg)
   3. Similarly, create a second External Tool for debugging tests:
      ![Create a second External Tool for debugging tests](https://github.com/deckhouse/deckhouse/raw/main/docs/documentation/pages/internal/images/running-tests-from-golang/03-external-tool-for-debugging-tests.jpg)
      **Caution!** The `--debug` argument is added and all the checkboxes are unchecked.
2. Add the Run/Debug Configuration for **running tests**:
    1. In the top menu, open Run -> Edit Configurations;
    2. Add the shell-based configuration:

       ![Add the shell-based configuration](https://github.com/deckhouse/deckhouse/raw/main/docs/documentation/pages/internal/images/running-tests-from-golang/04-create-run-configuration.jpg)
    3. Fill in all the fields as follows:

       ![Fill in all the fields](https://github.com/deckhouse/deckhouse/raw/main/docs/documentation/pages/internal/images/running-tests-from-golang/05-setup-run-configuration.jpg)
3. Add the Run/Debug Configuration for **debugging tests**:
    1. In the top menu, open Run -> Edit Configurations;
    2. Add the Go Remote-based configuration:

       ![Add the Go Remote-based configuration](https://github.com/deckhouse/deckhouse/raw/main/docs/documentation/pages/internal/images/running-tests-from-golang/06-create-debug-configuration.jpg)
    3. Fill in all the fields as follows:

       ![Fill in all the fields](https://github.com/deckhouse/deckhouse/raw/main/docs/documentation/pages/internal/images/running-tests-from-golang/07-setup-debug-configuration.jpg)
   
## Local building of the deckhouse images

* Install [werf](https://werf.io/documentation/v1.2/)

* Then, in the deckhouse folder run:

```shell
export DOCKER_DEFAULT_PLATFORM="linux/amd64"
export SOURCE_REPO="https://github.com" 
export GOPROXY="https://proxy.golang.org,direct"
export CRATESPROXY=""
export NPMPROXY=""
export WERF_ENV="FE"
export CI_COMMIT_TAG=""
export CI_COMMIT_REF_NAME="$(git rev-parse --abbrev-ref HEAD)"
export WERF_REPO="dev-registry.deckhouse.io/sys/deckhouse-oss"
export CLOUD_PROVIDERS_SOURCE_REPO=
export OBSERVABILITY_SOURCE_REPO=
export SOURCE_REPO_SSH_KEY=

printf "%s\n" "$SOURCE_REPO_SSH_KEY" > ~/.ssh/source_repo_key
ssh-add ~/.ssh/source_repo_key

werf build module/image-name
```
