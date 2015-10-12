Maven-command to generate Java-based Appengine skeleton project:

    mvn archetype:generate -Dappengine-version=1.9.27 -Dapplication-id=tripfinger-server -DarchetypeGroupId=com.google.appengine.archetypes -DarchetypeArtifactId=appengine-skeleton-archetype -DgroupId=com.tripfinger -DartifactId=tripfinger-server -DinteractiveMode=false