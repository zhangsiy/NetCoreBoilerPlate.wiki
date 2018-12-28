### Follow the below steps to integrate NewRelic to the deployment

* Add NewRelic Agent binary to the source control
  * Download the proper NewRelic agent Linux version and place it inside the below folder. E.g. "newrelic-netcore20-agent_8.4.880.0_amd64.deb"
  * /src/newrelic
* Update the later half of the DockerFile to configure NewRelic
```javascrip
FROM base AS final

ARG APP_ENV

WORKDIR /app
COPY --from=publish /app .

# New Relic setup
ENV CORECLR_ENABLE_PROFILING="1" \
CORECLR_PROFILER="{36032161-FFC0-4B61-B559-F6C5D41BAE5A}" \
CORECLR_NEWRELIC_HOME="/usr/local/newrelic-netcore20-agent" \
CORECLR_PROFILER_PATH="/usr/local/newrelic-netcore20-agent/libNewRelicProfiler.so" \
NEW_RELIC_LICENSE_KEY="<YOUR_LICENSE_KEY>" \
NEW_RELIC_APP_NAME="<YOUR_APP_NAME> ($APP_ENV)"\
NEW_RELIC_DISTRIBUTED_TRACING_ENABLED=true

ARG NewRelicPath=./newrelic
COPY $NewRelicPath ./newrelic
RUN dpkg -i ./newrelic/newrelic-netcore20-agent*.deb

ENTRYPOINT ["dotnet", "<YOUR_SERVICE_ENTRY_DLL>"]
```
* Update gulpfile.js to pass the `APP_ENV` to Docker build
```
gulp.task('docker:compile', ()=> 
    spawn('docker', ['build', '-t', dockerImageTag, '-f', dockerFilePath, sourceDir], {stdio:'inherit'})
    spawn('docker', [
      'build', 
      '-t', dockerImageTag,
      '-f', dockerFilePath,
      '--build-arg', `APP_ENV=${environment}`,
      sourceDir], {stdio:'inherit'})
);
```