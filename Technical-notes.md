Maven-command to generate Java-based Appengine skeleton project:

> mvn archetype:generate -Dappengine-version=1.9.27 -Dapplication-id=tripfinger-server -DarchetypeGroupId=com.google.appengine.archetypes -DarchetypeArtifactId=appengine-skeleton-archetype -DgroupId=com.tripfinger -DartifactId=tripfinger-server -DinteractiveMode=false

Osmosis:

    osmosis-0.44.1/package/bin/osmosis --read-pbf thailand-latest.osm.pbf --tf accept-ways railway=subway,subway_entrance --tf accept-relations public_transport=stop_area --used-node --write-xml subway.osm