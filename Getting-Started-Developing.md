## Just Need a JAR?

If you just need a *pre-built JAR file*, you can always find compiled resources from the [Maven release repository](https://repo1.maven.org/maven2/com/google/zxing/), including [recent snapshot/nightly builds](https://central.sonatype.com/repository/maven-snapshots/com/google/zxing/).

## Download

Download the [latest release](https://github.com/zxing/zxing/releases), or, retrieve the latest source code from [Github](https://github.com/zxing/zxing).

The code is organized into several subdirectories, corresponding to modules, like `core/` and `javase/`. Within each Java-based module, there is a `pom.xml` file for use with [Apache Maven](https://maven.apache.org/). 

## Configure

A few configuration steps are needed, depending on which modules you want to build. From the directory where you unpacked or checked out the source code:

### android/

The Android SDK must be installed of course. Run the tool called `sdkmanager` and ensure that platform support for the Android release targeted by the app is installed. At the time of this writing, that's platform level 22 / Android 5.1.

```
export ANDROID_HOME=/change/this/path/to/android-sdk
```

Note that release 3.4.0 and later requires Java 8, which requires targeting API level 24 or later. For a possible way to use it with earlier API levels, see https://github.com/zxing/zxing/wiki/Frequently-Asked-Questions#it-doesnt-work-with-java-7--no-interface-method-sortljavautilcomparator or simply use an earlier release.

## Build

From the root of the project, run `mvn install` to compile, test and assemble all modules. Add `-DskipTests` to skip unit tests. Note that Android-related modules and apps will not be built unless `ANDROID_HOME` is set.

Compiled `.jar` files are found in submodules after this. For example, the compiled `core/` code is available at `core/target/core-x.y.z.jar`.

### android/

To build the Barcode Scanner Android app, a few slightly different steps are needed. From `android/`, run `mvn package android:apk` to produce a compile `.apk` file in `target`. Use `android-x.y.z-aligned.apk`.

Other users will not be able to build the signed release version, but the command is: `mvn -Pandroid-release -Djarsigner.storepass=... -Djarsigner.keypass=... clean package android:apk`.

### zxingorg/

Note that the deployable `.war` file will be produced in the `target/` directory.

## Run

_Most components are libraries and are not run directly._

### android/

1. Build `android/`
1. Connect your device via USB
1. If you already have the standard version of Barcode Scanner installed, uninstall it
1. Make sure your device is set to allow apps from untrusted sources
1. Run `mvn android:deploy`.

### javase/

After building, in the `javase/` directory, execute `mvn -DskipTests package assembly:single` to create a single JAR file containing all classes needed to run client command line apps, as `target/javase-x.y.z-jar-with-dependencies.jar`. Run `CommandLineRunner` with simply:

```
java -jar target/javase-x.y.z-jar-with-dependencies.jar [URL | FILE]
```

_Path syntax is different on Windows. Here and elsewhere you will need to use ';' rather than ':' to separate classpath elements, and likely need to use the '\' path separator._

## Maven

`core/`, `javase/`, `android-integration` and `zxingorg` can be used directly in a Maven-based project without any download or installation. Instead, add as dependencies from groupID `com.google.zxing` artifactIDs `core`, `javase`, `android-integration` or `zxingorg`:

```
<dependencies>
  ...
  <dependency>
    <groupId>com.google.zxing</groupId>
    <artifactId>core</artifactId>
    <version>(the current version)</version>
  </dependency>
</dependencies>
```

## Project Developers Only: Release Process

On JDK 17+ (without `ANDROID_HOME`), the active Maven reactor includes `zxing-parent`, `core`, `javase`, and `zxingorg`. The `android-core`, `android-integration`, `android`, and `zxing.appspot.com` modules are inactive (`build-android` and `appspot` require JDK `< 9`), and `android/` is no longer released (it stays pinned separately at `4.7.9`, `core` `3.3.3`).

1. For `android-core`, `android-integration`, and `zxing.appspot.com` (not `zxingorg`, which `maven-release-plugin` updates automatically on JDK 17+), manually update **both** `<version>` and `<parent><version>` to the upcoming release `x.y.z`.
2. Commit those changes **locally only** (do not push yet). `maven-release-plugin` requires a clean working tree, and keeping the commit local avoids pushing POMs that reference an unreleased parent `zxing-parent:x.y.z`.
3. In GitHub, verify open/recently closed PRs and issues are assigned to the `x.y.z` milestone, optionally set `due_on` to the release date, and close the milestone (e.g., `gh api -X PATCH repos/zxing/zxing/milestones/<number> -f state=closed -f due_on=<YYYY-MM-DD>T00:00:00Z`).
4. `unset ANDROID_HOME` as a safeguard so Android modules are not included (already inactive on JDK 9+).
5. Choose how `maven-release-plugin` authenticates with Git (`pom.xml` uses `scm:git:https://github.com/zxing/zxing.git` for `<developerConnection>`, even when `origin` uses SSH):
   - **Option A (SSH, no PAT needed):** Pass `-DpushChanges=false` to `release:prepare` and `-DlocalCheckout=true` to `release:perform`, then push `master` and tag `zxing-x.y.z` manually over SSH once Central publishes.
   - **Option B (HTTPS + PAT):** Have a GitHub PAT with repo access ready to enter as your password when prompted by `release:prepare`.
6. Create a Maven settings XML file **outside the repo** (with `chmod 600`; `private-settings.xml` is not in `.gitignore`) containing a [Sonatype Central Portal User Token](https://central.sonatype.org/publish/generate-portal-token/) for the server IDs in `pom.xml`:
   ```xml
   <settings>
     <servers>
       <server>
         <id>sonatype-nexus-staging</id>
         <username>PORTAL_TOKEN_USERNAME</username>
         <password>PORTAL_TOKEN_PASSWORD</password>
       </server>
       <server>
         <id>sonatype-nexus-snapshots</id>
         <username>PORTAL_TOKEN_USERNAME</username>
         <password>PORTAL_TOKEN_PASSWORD</password>
       </server>
     </servers>
   </settings>
   ```
7. Run `release:prepare` (add `-DpushChanges=false` for Option A; `-P\!appspot` is harmless on JDK 9+ though already inactive; `-B -DautoVersionSubmodules=true -Dtag=zxing-x.y.z` avoids repeating per-module prompts):
   ```sh
   mvn -B -P\!appspot -s /path/to/private-settings.xml \
     -DautoVersionSubmodules=true \
     -DreleaseVersion=x.y.z -DdevelopmentVersion=a.b.c-SNAPSHOT \
     -Dtag=zxing-x.y.z -DpushChanges=false \
     clean release:clean release:prepare
   ```
   Note: `release:prepare` restores `<scm><tag>` in `pom.xml` to its previous value on `master`, while the tag itself gets `zxing-x.y.z`.
8. Unlock the GPG signing key configured in `maven-gpg-plugin` in `pom.xml` inside `gpg-agent` (preferred over passing `-Dgpg.passphrase=...` on the command line):
   ```sh
   export GPG_TTY=$(tty)
   echo test | gpg --clearsign -u <key-id> > /dev/null
   ```
   Then verify the prepared tag diff and run `release:perform` (add `-DlocalCheckout=true` for Option A):
   ```sh
   mvn -B -P\!appspot -DlocalCheckout=true -s /path/to/private-settings.xml release:perform
   ```
9. Query the legacy OSSRH staging bridge using HTTP Basic Auth with the same Portal User Token (`sonatype-nexus-staging`) to find the `open` repository `key`:
   `https://ossrh-staging-api.central.sonatype.com/manual/search/repositories?ip=any&profile_id=com.google.zxing`
   (Avoid pasting credentials directly into shell history; use `.netrc` or read from the settings XML in memory.)
10. `POST` to transfer the repository to Central Portal using the exact `key` returned in step 9 (without `?publishing_type=automatic`, it lands in `user_managed` mode for review before publishing):
    `https://ossrh-staging-api.central.sonatype.com/manual/upload/repository/<key>`
    Re-running step 9 should show `state: "closed"`, `warnings: []`, and a `portal_deployment_id`.
11. Log in to [`central.sonatype.com`](https://central.sonatype.com/), open **Publish** (Deployments), confirm validation passed for that `portal_deployment_id`, and click **Publish**.
12. If step 7 used `-DpushChanges=false`, push `master` and the tag over SSH: `git push origin master zxing-x.y.z`.
13. Create the GitHub Release for tag `zxing-x.y.z` titled `ZXing x.y.z` with no binary assets (Maven Central hosts the artifacts). Use auto-generated notes from the previous tag (`zxing-prev`), filtering out Dependabot, CI, docs, and trivial maintenance PRs to focus on bug fixes and key enhancements:
    `gh release create zxing-x.y.z --title "ZXing x.y.z" --notes-file <notes.md> --verify-tag`
14. Restore **both** `<version>` and `<parent><version>` in `android-core`, `android-integration`, and `zxing.appspot.com` to `a.b.c-SNAPSHOT` (optionally reset `<scm><tag>` in `pom.xml` to `HEAD`). **Commit** (and optionally push) before step 16 so `git checkout` does not lose or block on uncommitted edits.
15. *(Optional)* To immediately publish a snapshot to `https://central.sonatype.com/repository/maven-snapshots/` (configured under `<snapshotRepository>` with server ID `sonatype-nexus-snapshots`), run:
    `mvn -B -P\!appspot -s /path/to/private-settings.xml clean deploy`
16. Check out the release tag (omit `-f` once the working tree is clean): `git checkout tags/zxing-x.y.z`
17. `mvn -B clean site`
18. `mvn -B site:deploy -pl .` (deploys `target/site` directly to `file:docs/`; `site:stage` is not needed)
19. Run `git status` to verify all changes (including any new Javadoc subdirectories such as `resource-files/`, `script-files/`, or `legal/` from newer JDKs) are inside `docs/` and look expected.
20. `git add docs`
21. `git checkout master` (carries the staged `docs/` changes cleanly as long as `master` has not modified `docs/`)
22. `git commit -m 'Update site for x.y.z'`
23. `git push origin master`

### Deploying zxing.appspot.com App Engine app

After building with `mvn package`, deploy from `target/zxing.appspot.com-x.y.z` with:

```
gcloud app deploy --project [PROJECT] --no-promote --version [VERSION] 
```