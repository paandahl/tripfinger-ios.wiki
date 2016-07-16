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


## Downloading MWM maps

1. Go to http://direct.mapswithme.com/direct/latest, and figure out which folder has the version you need.
2. Fire up a new GCE instance and SSH in.
3. `wget -m -np --wait=1 http://direct.mapswithme.com/direct/160101`
4. Go to the folder holding the files and run: `gsutil -m cp -a public-read * gs://tripfinger-newmaps/ios/160101`

## Downloading Skobbler maps
**1. Manually download the three files:**

http://d9eb209bb64f5cf95604f8ecc328515d.cache.sko.fm/ngxmaps/versioned/light/v1/20150413/package/BE.skm?osName=iPhone%20OS&osVer=9.1&appName=no.tripfinger&appVer=1.0&uid=B8796B76-1B07-474C-8220-D956984A9FD3

http://d9eb209bb64f5cf95604f8ecc328515d.cache.sko.fm/ngxmaps/versioned/light/v1/20150413/package/nb_files/BE.zip?osName=iPhone%20OS&osVer=9.1&appName=no.tripfinger&appVer=1.0&uid=B8796B76-1B07-474C-8220-D956984A9FD3

http://d9eb209bb64f5cf95604f8ecc328515d.cache.sko.fm/ngxmaps/versioned/light/v1/20150413/package/textures/BE.txg?osName=iPhone%20OS&osVer=9.1&appName=no.tripfinger&appVer=1.0&uid=B8796B76-1B07-474C-8220-D956984A9FD3

**2. Unzip the archive, and rename the files to country name, f.ex. Belgium.skm**

**3. Upload the files to GCS**

Remember to set public-read as access right, and to compress the .ngi and .ngi.dat-files.

    gsutil cp -a public-read Belgium.skm Belgium.txg gs://tripfinger-maps
    gsutil cp -Z -a public-read Belgium.ngi Belgium.ngi.dat gs://tripfinger-maps
## Alternative map solutions

https://github.com/mapbox/mapbox-gl-native