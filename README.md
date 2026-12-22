# Jenkins-Project

A Jenkins pipeline that compiles and runs a small Java program every time code is pushed to GitHub.

## Files

- `HelloWorld.java`: prints `Hello, World!`
- `Jenkinsfile`: the pipeline. `githubPush()` starts it on a push. The stages are **Compile** (`javac HelloWorld.java`) and **Run** (`java HelloWorld`). The commands run with `bat` on Windows and with `sh` on Linux and macOS.
- `evidence/build-3-github-push.txt`: console log of a build started by a GitHub push
- `.gitignore`: keeps compiled `.class` files out of Git

## Set up Jenkins

Needed on the Jenkins computer: Git and a JDK, both on the `PATH`, and the *Git*, *Pipeline* and *GitHub* plugins.

1. New Item > Pipeline.
2. Under *Triggers*, select **GitHub hook trigger for GITScm polling**.
3. Under *Pipeline*, choose **Pipeline script from SCM** > Git, with the URL of this repository, branch `*/main` and script path `Jenkinsfile`.
4. Save, then click **Build Now** once. Jenkins reads the push trigger from the `Jenkinsfile` during this first build.

## Connect GitHub to Jenkins

GitHub cannot reach `localhost`, so Jenkins needs a temporary public address, for example with cloudflared:

```powershell
cloudflared tunnel --url http://localhost:8080
```

In this repository: Settings > Webhooks > Add webhook.

| Field | Value |
| --- | --- |
| Payload URL | `https://<tunnel address>/github-webhook/` (the last `/` is needed) |
| Content type | `application/json` |
| Events | Just the push event |

Push a commit. The new build in Jenkins must say **Started by GitHub push**. Close the tunnel after the test.

## Result

Build #3 says "Started by GitHub push by doctorziad". It ran both stages on commit `c6e9991` and finished with `SUCCESS`.

It ran on 23 December 2026 on Jenkins 2.580.3 in Docker, on a friend's Mac, with a cloudflared tunnel and a webhook that were removed after the test. Build #1 failed because a helper in the `Jenkinsfile` was named `run`, which clashes with a Jenkins step; it was renamed.

## Run without Jenkins

```powershell
javac HelloWorld.java
java HelloWorld
```
