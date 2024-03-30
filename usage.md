- [Usage](#usage)
  * [Profile](#profile)
  * [Pre-defined deployment](#pre-defined-deployment)
  * [Trigger](#trigger)
  * [Logging](#logging)

# Usage

## Profile

**The global flag `--profile` can be used to specify the configuration file.**

This program will try to find and load `cert-deployer.yaml` based on working dir. However, you are encouraged to specify the file with gloabl flag `--profile`.

Please check `config/config.tmpl.yaml` for the latest profile format. A JSON Schema file is also provided which describes the profile format very well.

## Pre-defined deployment

Record all required parameters for deployment in the profile to reuse them or deploy many certs at once.

```yaml
# one provider indicates one account in a cloud platform
cloud-providers:
  example: # name (id) of the provider used as a reference
    provider: TencentCloud # 'provider' must be in the support list
    secret-id: "xxxxxxxxxxxxxxxxxxxxx"
    secret-key: "xxxxxxxxxxxxxxxxxxxxx"
  # more providers may follow...

deployments:
  tencent-cdn: # name (id) of the deployment used as a reference
    provider-id: example # must be in `cloud-providers`
    cert: "/fullchain.pem"
    key: "/private.pem"
    # what assets do you want to deploy to?
    assets:
      - type: cdn
        id: "xxx" # id can be omitted which means deploying to all applicable cdns
      # more assets may follow...
  # more deployments may follow...
```

Now you can execult defined deployment:

```bash
./cert-deployer --profile "/path/to/profile.yml" deploy --deployment tencent-cdn
```

Or provide many deployments with short flag `-d`:

```bash
./cert-deployer --profile "/path/to/profile.yml" deploy -d deploy1 -d deploy2
```

## Trigger

Trigger can execute deployments automatically based on event. Trigger must be defined in profile, no cli-only approach.

**To use trigger, must keep the program running.**

The following example will monitor the file `/path/to/cert.pem`. Once its content (hash) changed, deployments `deploy1` and `deploy2` will be executed. However, the program will wait for 1000ms before really execute the deployment. The timer will be reset if another event occurs during the wait.

Please be aware that:

- The file to be monitored doesn't have to be the same as certificate.
- Waitting time is recommended because the writing of the file may be completed multiple times.

```yaml
deployments:
  deploy1: # omit ...
  deploy2: # omit ...

triggers:
  cert: # name (id) of the trigger
    type: file_monitoring # only `file_monitoring` for now
    deployments: [ "deploy1", "deploy2" ] # must be in `deployments`
    options:
      file: "/path/to/cert.pem" # file to monitor, not a folder
      wait: 1000 # ms wait for before executing deployemnts
  # more triggersa may follow...
```

Run the following command to start all triggers:

```bash
./cert-deployer --profile "/path/to/profile.yml" run
```

## Logging

By default, cert-deployer write logs to stdout (console) with INFO level.

Logging behaviour can be specified in the profile:

```yaml
log-drivers:
  # write logs to console
  - driver: stdout
    level: debug    # debug / info / warn / error 
    format: fluent # json / fluent (human-readable)

  # write logs to a file
  - driver: file
    level: info
    format: json
    options:
      # where to write to, can not be a folder
      file: "/var/log/cert-deployer/log.json"
  # more drivers may follow...
```

Currently only driver `stdout` and `file` are supported. Many drivers can be defined, even two `file` driver with different target file.

Please note that default logger will be disabled if you specify an empty `log-drivers`, no log output in this case. Delete the `log-drivers` itself if you want to keep default behavior.

> Currently, no built-in log-rotation feature. Please use external program such as `logrotate` in linux.