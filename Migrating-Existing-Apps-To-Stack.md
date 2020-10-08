## Simple Case
1. git clone <...existing repo>
2. odo create java-openliberty my-component
3. odo push
4. odo log -f     # wait for tests to run

### Docker Build
1. Account for deletion of quick-start-security.xml
2. Docker build perfomed from **target** not **src** directory, could be different from other builds
