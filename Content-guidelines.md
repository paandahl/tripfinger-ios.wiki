## Text style

We try to stick to UK spelling. If there are UK/US expressions to choose from, we lean towards UK, but choose the US one, if it's more universally understood.

http://www.oxforddictionaries.com/words/british-and-american-terms

## List of content

* Introduction or general information (short).
* History (short) 
* When to travel.
* Climate.
* Visa.
* How to get.
* Transport (public transport - bus, train, sea transport, plane; Hitchhiking)
* Connection (Internet, Mobile)
* Food
* Accomodation (Hostels/Hotels/Guest houses, Tent, Stay with locals)
* Buy
* Celebrations
* Difficulties
* Other

## Downloading MWM maps

1. Go to http://direct.mapswithme.com/direct/latest, and figure out which folder has the version you need.
2. Fire up a new GCE instance and SSH in.
3. `wget -m -np --wait=1 http://direct.mapswithme.com/direct/160101`
4. Go to the folder holding the files and run: `gsutil cp *.txt gs://tripfinger-newmaps/ios/160101`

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