# Microservice Template

## Design

```
+-----+   Failed  +--------+ Successfully +-----+
|FATAL|<-Activate-|STARTING|---Activate-->|READY|
+-----+           +--------+              +-----+
```

### Command
- `Activate`
- `Status`

### Status
- `STARTING`
- `READY`
- `FATAL`

## Work Done
1. Create sbt project and add `README.md`.
2. Add sbt plugins - scalafmt, scalastyle and scoverage.
3. Add Akka HTTP service.
    - Add `.githooks/pre-commit`.
    - Add `application.conf`.
    - Add `logback.xml`.
4. Add `LICENSE.md`.
5. Add `.travis.yml`.
6. Add [sbt-native-packager](https://github.com/sbt/sbt-native-packager) to package [rpm](https://sbt-native-packager.readthedocs.io/en/stable/formats/rpm.html).
    - `sbt rpm:packageBin`
7. Add [sbt-native-packager](https://github.com/sbt/sbt-native-packager) to package [docker](https://www.scala-sbt.org/sbt-native-packager/formats/docker.html).
    - `sbt docker:publishLocal`