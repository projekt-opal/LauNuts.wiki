## State

Reading GeoJSON with GeoTools requires some more investigation.
Parsing data does not come out-of-the-box.

## Examples

* https://docs.geotools.org/latest/userguide/unsupported/geojson.html
* https://stackoverflow.com/questions/53957417/parse-geojson-file-with-java-topology-suite-or-geotools
* https://gis.stackexchange.com/questions/316134/reading-a-geojson-via-java-geotools-api-issue

## Adding GeoJSON to the pom.xml

```xml
<!-- Provides GeoJSON Encoding and Parsing support. -->
<!-- https://mvnrepository.com/artifact/org.geotools/gt-geojson -->
<!-- Requires additional repository -->
<!-- https://repo.osgeo.org/#browse/browse:geotools-releases:org%2Fgeotools%2Fgt-geojson%2F24.0 -->
<dependency>
	<groupId>org.geotools</groupId>
	<artifactId>gt-geojson</artifactId>
	<version>24.0</version>
</dependency>
```

```xml
<repositories>

	<!-- GeoTools -->
	<!-- https://wiki.osgeo.org/wiki/SAC:Repo -->
	<repository>
		<id>osgeo-release</id>
		<name>OSGeo Repository</name>
		<url>https://repo.osgeo.org/repository/release/</url>
		<snapshots>
			<enabled>false</enabled>
		</snapshots>
		<releases>
			<enabled>true</enabled>
		</releases>
	</repository>

</repositories>
```