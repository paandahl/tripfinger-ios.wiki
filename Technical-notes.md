To start datastore emulator (for running tests):

    gcloud beta emulators datastore start --no-store-on-disk --host-port 127.0.0.1:8085
Maven-command to update sever on live:

    mvn gcloud:deploy

To update admin on live:

    gulp deploy

To update site on live:

    gcloud preview app deploy --project tripfinger-site --version 1

Maven-command to generate Java-based Appengine skeleton project:

> mvn archetype:generate -Dappengine-version=1.9.27 -Dapplication-id=tripfinger-server -DarchetypeGroupId=com.google.appengine.archetypes -DarchetypeArtifactId=appengine-skeleton-archetype -DgroupId=com.tripfinger -DartifactId=tripfinger-server -DinteractiveMode=false

Osmosis:

Get all in use (cities + subways):

    osmosis-0.44.1/package/bin/osmosis --read-pbf thailand-latest.osm.pbf --tf accept-relations place=city,town,village public_transport=stop_area --tf accept-ways place=city,town,village railway=subway,subway_entrance --tf accept-nodes place=city,town,village --write-xml pois.osm
Get cities:

    osmosis-0.44.1/package/bin/osmosis --read-pbf thailand-latest.osm.pbf --tf accept-relations place=city,town,village --tf accept-ways place=city,town,village --tf accept-nodes place=city,town,village --write-xml cities.osm

Get subways and entrances:

    osmosis-0.44.1/package/bin/osmosis --read-pbf thailand-latest.osm.pbf --tf accept-ways railway=subway,subway_entrance --tf accept-relations public_transport=stop_area --used-node --write-xml subway.osm

Get boundaries:

    osmosis-0.44.1/package/bin/osmosis --read-pbf thailand-latest.osm.pbf --tf accept-relations boundary=administrative --used-way --used-node --write-xml borders.osm

## Alternative map solutions

https://github.com/mapbox/mapbox-gl-native