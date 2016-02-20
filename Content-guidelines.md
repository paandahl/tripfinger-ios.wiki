1. [[POI gathering]]

Steps to take after importing a Wikivoyage page:

* Check if there are useful description lists (easier done through code)
* Manually re-create {{Regionlist}}
* Manually copy relevant content from {{Infobox}}-templates.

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

## Downloading maps
**1. Manually download the three files:**

http://d9eb209bb64f5cf95604f8ecc328515d.cache.sko.fm/ngxmaps/versioned/light/v1/20150413/package/BE.skm?osName=iPhone%20OS&osVer=9.1&appName=no.tripfinger&appVer=1.0&uid=B8796B76-1B07-474C-8220-D956984A9FD3

http://d9eb209bb64f5cf95604f8ecc328515d.cache.sko.fm/ngxmaps/versioned/light/v1/20150413/package/nb_files/BE.zip?osName=iPhone%20OS&osVer=9.1&appName=no.tripfinger&appVer=1.0&uid=B8796B76-1B07-474C-8220-D956984A9FD3

http://d9eb209bb64f5cf95604f8ecc328515d.cache.sko.fm/ngxmaps/versioned/light/v1/20150413/package/textures/BE.txg?osName=iPhone%20OS&osVer=9.1&appName=no.tripfinger&appVer=1.0&uid=B8796B76-1B07-474C-8220-D956984A9FD3

**2. Unzip the archive, and rename the files to country name, f.ex. Belgium.skm**

**3. Upload the files to GCS**

Remember to set public-read as access right, and to compress the .ngi and .ngi.dat-files.

    gsutil cp -a public-read Belgium.skm Belgium.txg gs://tripfinger-maps
    gsutil cp -Z -a public-read Belgium.ngi Belgium.ngi.dat gs://tripfinger-maps