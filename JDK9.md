## Execution on JDK9+
If your environment is JDK9+, you need to modify a little.

### ship
You must add module dependencies to java command in ship script. You can see next in script's last part.

```bash
...
#--add-exports java.base/java.lang=ALL-UNNAMED
#--add-exports java.base/jdk.internal.misc=ALL-UNNAMED
COMMAND="java -cp $SHIP_CONF:$JARS \
        -Dio.netty.tryReflectionSetAccessible=true \
        -Dlogback.verbose=true \
        -Dlogging.config=$SHIP_CONF/ship-logger.xml \
        -Dlogback.configurationFile=$SHIP_CONF/ship-logger.xml ship.exec.ShipLauncher $@"
$COMMAND

```

Modify it to next

```bash
...

COMMAND="java -cp $SHIP_CONF:$JARS \
        --add-exports java.base/java.lang=ALL-UNNAMED \
        --add-exports java.base/jdk.internal.misc=ALL-UNNAMED \
        -Dio.netty.tryReflectionSetAccessible=true \
        -Dlogback.verbose=true \
        -Dlogging.config=$SHIP_CONF/ship-logger.xml \
        -Dlogback.configurationFile=$SHIP_CONF/ship-logger.xml ship.exec.ShipLauncher $@"
$COMMAND

```

