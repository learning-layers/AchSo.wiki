SQLite DB
---------

> Just a cache that is populated entirely from remote stores and locally from
> video files and their XML metadata files.

### SemanticVideo

- **`uuid`, string (lowercase, dash-grouped)**
  - now used for both local and remote IDs
  - set when video is created, never changes

- **`title`, string**

- **`created_at`, datetime**

- **`genre`, string**
  - supports any value but the app restricts the value currently

- **`creator`, string**
  - probably `null` to denote the local user that is not logged in and an SSS URI otherwise

- **`video_uri`, string**
  - can either be remote or a local `file://` URI

- **`metadata_uri`, string**
  - can either be remote or a local `file://` URI

- **`thumbnail_uri`, string**
  - can either be remote or a local `file://` URI

XML metadata file
-----------------

> Contains video metadata and annotation data for a video in a single MPEG-7
> compliant XML file.

### SemanticVideo

- **UUID**
- **title**
- **genre**
- **creation time**
- **exportation time**
- **creator**
- **exporter**
- **location**
  - latitude
  - longitude
  - accuracy

### Annotation

- **time point**
- **duration (?)**
- **XY coordinates**
- **text**
- **creator**
- **creation time**

### Miscellaneous

- **File format version**
  - positive integer, starting from 1

- **Exporter tool info**
  - name, platform, version...

Current (still incomplete) proposal for XML metadata:
-----------------------------------------------------

```xml
<?xml version="1.0" encoding="utf-8"?>
<Mpeg7 xml:lang="en" xmlns="urn:mpeg:mpeg7:schema:2004"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">

  <!-- Metadata concerning the entire exported bundle -->
  <DescriptionMetadata>

    <!-- File format version -->
    <Version>1</Version>

    <!-- Time of exportation -->
    <LastUpdate>2014-10-07T15:35:28+03:00</LastUpdate>

    <!-- Globally unique identifier -->
    <PublicIdentifier type="UUID">
      2d3131c0-4e26-11e4-916c-0800200c9a66
    </PublicIdentifier>

    <!-- User responsible for exportation -->
    <Creator>
      <Role href="urn:mpeg:mpeg7:cs:RoleCS:2001:PUBLISHER" />
      <Agent xsi:type="PersonType">
        <Name>
          <GivenName>Full name of exporter</GivenName>
        </Name>
        <ElectronicAddress>
          <Url>[SSS URI here]</Url>
        </ElectronicAddress>
      </Agent>
    </Creator>

    <!-- Version of Ach So! used -->
    <Instrument>
      <Tool>
        <Name>Ach So!</Name>
      </Tool>

      <Setting name="version" value="v0.10.0" />
      <Setting name="platform" value="Android" />
    </Instrument>

  </DescriptionMetadata>

  <!-- Metadata concerning the video part of the bundle -->
  <Description xsi:type="ContentEntityType">
    <MultimediaContent xsi:type="AudioVisualType">
      <AudioVisual>

        <!-- Resource location, relative or absolute -->
        <MediaLocator>
          <MediaUri>
            file://2d3131c0-4e26-11e4-916c-0800200c9a66.mp4
          </MediaUri>
        </MediaLocator>

        <!-- Capture metadata -->
        <CreationInformation>
          <Creation>

            <!-- Video title -->
            <Title>Video Title</Title>

            <!-- User responsible for capturing -->
            <Creator>
              <Role href="urn:mpeg:mpeg7:cs:RoleCS:2001:AUTHOR" />
              <Agent xsi:type="PersonType">
                <Name>
                  <GivenName>Full name of creator</GivenName>
                </Name>
                <ElectronicAddress>
                  <Url>[SSS URI here]</Url>
                </ElectronicAddress>
              </Agent>
            </Creator>

            <!-- Location and time of capturing -->
            <CreationCoordinates>
              <Location>
                <GeographicPosition datum="wgs84">
                  <Point longitude="0.0" latitude="0.0" altitude="0.0" />
                </GeographicPosition>

                <!-- HACK: Location accuracy -->
                <InternalCoordinates>Accuracy: 0.0</InternalCoordinates>
              </Location>

              <Date>
                <TimePoint>2014-10-07T15:35:28+03:00</TimePoint>
              </Date>
            </CreationCoordinates>
          </Creation>

          <!-- Genre -->
          <Classification>
            <Subject>
              <FreeTextAnnotation>Site overview</FreeTextAnnotation>
            </Subject>
          </Classification>
        </CreationInformation>

        <SpatioTemporalDecomposition gap="true" overlap="false">
          <!-- Segments for each annotation (still TBD) -->
        </SpatioTemporalDecomposition>
      </AudioVisual>
    </MultimediaContent>
  </Description>
</Mpeg7>
```
