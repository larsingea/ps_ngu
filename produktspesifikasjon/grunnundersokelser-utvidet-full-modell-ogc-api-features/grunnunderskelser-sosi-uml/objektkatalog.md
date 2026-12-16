### Datamodell

**Kilde:** [SOSI UML XMI-fil](https://sosi.geonorge.no/svn/SOSI/SOSI%20Del%203/NGU/Grunnunders%C3%B8kelser.xml)

#### Oversikt

<a href="grunnunderskelser-sosi-uml_feature_catalogue_overview.png" title="Klikk for stor visning"><img src="grunnunderskelser-sosi-uml_feature_catalogue_overview.png" alt="Datamodell Grunnundersøkelser SOSI UML - oversikt" style="max-width: 100%; height: auto;" /></a>

#### Pakke: Abstrakte Featurtyper

<a href="grunnunderskelser-sosi-uml_feature_catalogue_Abstrakte_Featurtyper.png" title="Klikk for stor visning"><img src="grunnunderskelser-sosi-uml_feature_catalogue_Abstrakte_Featurtyper.png" alt="Datamodell Grunnundersøkelser SOSI UML - Abstrakte Featurtyper" style="max-width: 100%; height: auto;" /></a>

#### Pakke: FeatureTypes

<a href="grunnunderskelser-sosi-uml_feature_catalogue_FeatureTypes.png" title="Klikk for stor visning"><img src="grunnunderskelser-sosi-uml_feature_catalogue_FeatureTypes.png" alt="Datamodell Grunnundersøkelser SOSI UML - FeatureTypes" style="max-width: 100%; height: auto;" /></a>

#### Komplett diagram

<a href="grunnunderskelser-sosi-uml_feature_catalogue.png" title="Klikk for stor visning"><img src="grunnunderskelser-sosi-uml_feature_catalogue.png" alt="Datamodell Grunnundersøkelser SOSI UML" style="max-width: 100%; height: auto;" /></a>

#### Trykksondering

penetrasjon av en trykksonde på enden av en serie med sylindriske trykksonderingsstenger ned i grunnen med konstant hastighet, brukes for å bestemme lagdeling og jordart i løsmasser, samt mekaniske egenskaper for jordenpenetration of a probe at the end of a series with cylindrical rods into the ground at the constant rate of penetration, used to determine stratification and soil type, together with mechanical properties of the soil

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>alpha</td>
      <td>arealforhold for trykksonde for korreksjon av målt spissmotstand for poretrykkseffekterarea ratio for CPT probe for correction of measured cone resistance for pore pressure effects</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>atmosferisk<wbr />Trykk<wbr />Korreksjon</td>
      <td>Gets or sets the atmospheric pressure correction [MPa].<br />@value The atmospheric pressure correction.</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>cpt<wbr />Korreksjons<wbr />Faktor</td>
      <td>øvrige faktorer for korreksjon av trykksonderingsdata, for eksempel korreksjon av målt sidefriksjonother factors for correction of CPT data, for example correction of measured sleeve friction</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>filter<wbr />Type</td>
      <td>type filter for måling av poretrykk (porøst filter, ferdigmettet, spaltefilter)type of filter for measurement of pore pressure (porous filter, pre-saturated filter, slot filter)</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>hylse<wbr />Radie<wbr />Korreksjon</td>
      <td>Gets or sets the sleeve distance correction [m].<br />@value The sleeve distance correction.</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>initiell<wbr />Spissmotstand</td>
      <td>referanseverdi for spissmotstand ved start av måling (eksempel ved start dissipasjonstest) [MPa] reference value cone resistance at the start of the test (e.g. at the start of a dissipation test)</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>metnings<wbr />Medium</td>
      <td>medium som benyttes for metting av målesystem for poretrykkmedium used for saturation of measuring system for pore pressure</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>nedpressings<wbr />Kapasitet</td>
      <td>kapasitet for anvendt nedpressingsutstyr [kN] capacity for applied thrust machine</td>
      <td><a href="#kodeliste-nedpressingskapasitet">Nedpressings<wbr />Kapasitet</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>nedpressnings<wbr />Hastighet</td>
      <td>nedpressingshastighet ved penetrasjon av trykksonderingsstenger (standard er 20 mm/s ± 5 mm/s) [mm/s] rate of penetration for rod system (standard is 20 mm/s ± 5 mm/s)</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>nullpunkts<wbr />Korreksjon</td>
      <td>korreksjon for registrert nullpunktsavvik før og etter sondering correction for recorded zero load drift before and after sounding</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>rør<wbr />Kappe<wbr />Korreksjons<wbr />Faktor</td>
      <td>korreksjonsfaktor for bruk av friksjonsreduksjonsring correction factor for use of friction reducer</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>sidefriksjon<wbr />Korreksjon</td>
      <td>korreksjon av målt sidefriksjon på grunn av poretrykkseffektercorrection of measured sleeve friction due to pore pressure effects</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>sonde<wbr />Identifikasjon</td>
      <td>identifikasjon av trykksonde ved hjelp av ID-nummer identification of probe by an ID-number</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>sonde<wbr />Kalibrering<wbr />Dato</td>
      <td>dato for kalibrering av trykksonde, oppgis på kalibreringssertifikatdate for calibration of probe, given on the calibration certificate</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>sonde<wbr />Kvalitet<wbr />Klasse</td>
      <td>kvalitetsklasse for målenøyaktighet for en trykksonde ved gjennomføring av anbefalt prøvingsprosedyre application class for test accuracy for test performance according to a recommended test procedure</td>
      <td><a href="#kodeliste-sondekvalitetsklasse">Sonde<wbr />Kvalitets<wbr />Klasse</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>spiss<wbr />Korreksjon<wbr />Faktor</td>
      <td>korreksjonsfaktor for trykksonde ved korreksjon av målt spissmotstand for poretrykkseffektercorrection factor for measured cone resistance for pore pressure effects</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>spiss<wbr />Type</td>
      <td>type trykksonde, avhengig av størrelse og instrumenteringtype of probe, depending on size and instrumentation</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeotekniskInsituTest</th>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>insitu<wbr />Test<wbr />Slutt<wbr />Tidspunkt</td>
      <td>tidspunkt for stopp av in situ prøvningenstop time for in situ testing</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>insitu<wbr />Test<wbr />Start<wbr />Tidspunkt</td>
      <td>tidspunkt for start av in situ prøvningenstart time for in situ testing</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Geotekniskmetode</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeotekniskInsituTest

**Assosiasjoner**
DissipasjonData – rolle: dissipasjonObservasjon – kardinalitet: 0..*
TrykksonderingData – rolle: trykksonderingObservasjon – kardinalitet: 0..*
PoretrykkDataInsitu – rolle: inSituPoretrykkObservasjon – kardinalitet: 0..*

#### GeotekniskPrøveseriedel

delprøve av en  prøveserie Soil test part

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>fra<wbr />Lengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] the start length, the depth at top of the specimen[m]</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prøve<wbr />Metode</td>
      <td>metode benyttet for å ta prøvenmethod identifier</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prøveseriedel<wbr />Id</td>
      <td>Primærnøkkel for relasjon</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>prøveseriedel<wbr />Navn</td>
      <td>navn på prøveseriedelenname</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Lengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] the length of the stop, the lower depth limitation of the sample [m]</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Assosiasjoner**
GeotekniskPrøveseriedelData – rolle: harData – kardinalitet: 0..*
GeotekniskPrøveserie – rolle: tilhørerPrøveserie – kardinalitet: 0..1

#### Platebelastning

undersøkelse for måling av in situ deformasjons- og konsolideringsegenskaper i friksjonsjordarterinvestigation for measurement of in situ deformation- and consolidation properties in friction soils

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>areal<wbr />Plate</td>
      <td>areal av skruplate for fordeling av tilleggslast [m2]area of screw plate for distribution of additional load</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>lasttrinn<wbr />Antall</td>
      <td>antall belastningstrinn i en målesekvensnumber of load steps in a test sequence</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeotekniskInsituTest</th>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>insitu<wbr />Test<wbr />Slutt<wbr />Tidspunkt</td>
      <td>tidspunkt for stopp av in situ prøvningenstop time for in situ testing</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>insitu<wbr />Test<wbr />Start<wbr />Tidspunkt</td>
      <td>tidspunkt for start av in situ prøvningenstart time for in situ testing</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Geotekniskmetode</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeotekniskInsituTest

**Assosiasjoner**
PlatebelastningData – rolle: platebelastningObservasjon – kardinalitet: 0..*

#### GrunnvannMåling

måling av grunnvannstand i feltmeasurement of the ground water table in the field

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>er<wbr />Langtidsobservasjon</td>
      <td>indikerer varighet av måleperiode ved langtidsmåling<br />indicates duration of the test period in long-term measurements</td>
      <td>Boolean</td>
      <td>1</td>
    </tr>
    <tr>
      <td>filter<wbr />Dyp</td>
      <td>dybde til midten av filteret i forhold til rørTopp [m]<br />depth to center of filter in relation to height at top of pipe [m]</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>filter<wbr />Lengde</td>
      <td>lengde av filter i målerør [m] length of the filter in measurement tube</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>filter<wbr />Type</td>
      <td>type filter i målerørtype of filter in measurement tube</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>grunnvann<wbr />Akvifer</td>
      <td>type og størrelse av grunnvannsreservoir<br />type and size of groundwater reservoir</td>
      <td><a href="#kodeliste-akvifertype">Akvifer<wbr />Type</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>rør<wbr />Bunn</td>
      <td>nivå (høyde) for bunn av målerør [m] level (height) for the base of the measurement tube</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>rør<wbr />Topp</td>
      <td>nivå (høyde) for topp av målerør [m] level (height) for the top of the measurement tube</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>rør<wbr />Type</td>
      <td>type målerør for utførelse av hydraulisk måling<br />type of measurement tube for performance of groundwater measurements</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeotekniskInsituTest</th>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>insitu<wbr />Test<wbr />Slutt<wbr />Tidspunkt</td>
      <td>tidspunkt for stopp av in situ prøvningenstop time for in situ testing</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>insitu<wbr />Test<wbr />Start<wbr />Tidspunkt</td>
      <td>tidspunkt for start av in situ prøvningenstart time for in situ testing</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Geotekniskmetode</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeotekniskInsituTest

**Assosiasjoner**
OvervåkningData – rolle: overvåkningObervasjon – kardinalitet: 0..*
GrunnvannData – rolle: grunnvannObservasjon – kardinalitet: 0..*

#### GeotekniskUndersøkelseGrense

avgrensning av et område for geotekniske undersøkelser. Merk: Benyttes kun for de formater som krever egen geometri for avgrensning av flate. demarcation of an area with soil investigations. Only used for delivery formats that requier it.

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeovitenskapeligUndersøkelseGrense</th>
    </tr>
    <tr>
      <td>grense</td>
      <td>forløp som følger overgang mellom ulike fenomener</td>
      <td>Kurve</td>
      <td>1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeovitenskapeligUndersøkelseGrense

#### DilatometerTest

en enkel innretning, formet som et flatt blad designet for å trykkes ned i bakken. Merknad: ble utviklet for å bestemme modulus for en jordart.<br />a simple device, shaped in the form of a flat blade designed to be pushed into the ground Note: It was developed to evaluate the soil modulus.

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>dilatometer<wbr />Modulus</td>
      <td>dilatometer modulus (enhetsløs) dilatometer modulus</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>horisontal<wbr />Spenning<wbr />Indeks</td>
      <td>horisontalspenning indexhorizontal stress index</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>material<wbr />Indeks</td>
      <td>materialindeksmaterial index</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeotekniskInsituTest</th>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>insitu<wbr />Test<wbr />Slutt<wbr />Tidspunkt</td>
      <td>tidspunkt for stopp av in situ prøvningenstop time for in situ testing</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>insitu<wbr />Test<wbr />Start<wbr />Tidspunkt</td>
      <td>tidspunkt for start av in situ prøvningenstart time for in situ testing</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Geotekniskmetode</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeotekniskInsituTest

**Assosiasjoner**
DilatometerTestData – rolle: dilatometerObservasjon – kardinalitet: 0..*

#### StempelPrøve

geoteknisk prøvetaking hvor en sylinder slås ned i fast lagrede masser, og hvor sylinder holdes stengt inntil ønsket dybde<br />geotechnical sampling where a sylinder is rammed into compact soil, and where the sylinder is kept closed until the desired depth

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeotekniskPrøvetaking</th>
    </tr>
    <tr>
      <td>densitet<wbr />Prøvetaking</td>
      <td>vekt pr. volumenhet [kg/m3] weight by unit of space (kg/m3)</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>miljøteknisk<wbr />Undersøkelse</td>
      <td>beskrivelse og resultater fra miljøteknisk undersøkelse description and results from environmental investigation</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prøvetype</td>
      <td>klassifisering av fysisk prøvemateriale, avhengig av type prøvetaking og jordartclassification of sampled material, depending on type of sampling and soil type</td>
      <td><a href="#kodeliste-prøvetakingtype">Prøvetaking<wbr />Type</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Geotekniskmetode</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeotekniskPrøvetaking

#### SedimentPrøve

sedimentprøvesediment sample

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeotekniskPrøvetaking</th>
    </tr>
    <tr>
      <td>densitet<wbr />Prøvetaking</td>
      <td>vekt pr. volumenhet [kg/m3] weight by unit of space (kg/m3)</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>miljøteknisk<wbr />Undersøkelse</td>
      <td>beskrivelse og resultater fra miljøteknisk undersøkelse description and results from environmental investigation</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prøvetype</td>
      <td>klassifisering av fysisk prøvemateriale, avhengig av type prøvetaking og jordartclassification of sampled material, depending on type of sampling and soil type</td>
      <td><a href="#kodeliste-prøvetakingtype">Prøvetaking<wbr />Type</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Geotekniskmetode</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeotekniskPrøvetaking

#### RamPrøve

geoteknisk prøvetaking hvor en sylinder slås ned i fast lagrede masser geotechnical sampling where a sylinder is rammed into compact soil

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeotekniskPrøvetaking</th>
    </tr>
    <tr>
      <td>densitet<wbr />Prøvetaking</td>
      <td>vekt pr. volumenhet [kg/m3] weight by unit of space (kg/m3)</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>miljøteknisk<wbr />Undersøkelse</td>
      <td>beskrivelse og resultater fra miljøteknisk undersøkelse description and results from environmental investigation</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prøvetype</td>
      <td>klassifisering av fysisk prøvemateriale, avhengig av type prøvetaking og jordartclassification of sampled material, depending on type of sampling and soil type</td>
      <td><a href="#kodeliste-prøvetakingtype">Prøvetaking<wbr />Type</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Geotekniskmetode</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeotekniskPrøvetaking

#### KombinasjonSondering

kombinasjon av boremetodene totalsondering og fjellkontrollboring som gjør det mulig å bore både i løsmasse og bergcombination of the boring methods rotary pressure sounding and rock control boring which enables drilling in both soils and rock.

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>boret<wbr />Lengde<wbr />IBerg</td>
      <td>boret dybde til bergoverflaten [m] drilled depth to the rock surface</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Lengde<wbr />Til<wbr />Berg</td>
      <td>dybde til bergoverflaten som ikke er målt men basert på tolkning [m] depth to the rock surface based on interpretation and not measurements</td>
      <td>Borlengde<wbr />Til<wbr />Berg<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Kvalitet</td>
      <td>beskriver om dybden til berg er antatt eller påvist med en sikker metode<br /><br /><br />defines the quality of the depth information either assumed or confirmed by a secure method</td>
      <td><a href="#kodeliste-kvalitetborlengdetilberg">Kvalitet<wbr />Borlengde<wbr />Til<wbr />Berg</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Til<wbr />Berg</td>
      <td>dybde til fjell som ikke er målt men basert på tolkning [m]<br /><br /><br />depth to bedrock based on interpretation</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>maks<wbr />Last</td>
      <td>maksimal nedpressingskraft registrert på overflaten [kN] maximum penetration force recorded on the surface</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeotekniskSondering</th>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>torv<wbr />Tykkelse</td>
      <td>tykkelse på torvlag i meter [m] thickness of peat in meter</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Geotekniskmetode</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeotekniskSondering

**Assosiasjoner**
KombinasjonSonderingData – rolle: kombinasjonSonderingObservasjon – kardinalitet: 0..*

#### GeotekniskTolketLag

Lag med geoteknisk tolkning

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>ekstern<wbr />Identifikasjon</td>
      <td>Identifikasjon av et objekt, ivaretatt av den ansvarlige leverandør, som kan benyttes av eksterne applikasjoner som referanse til objektet.</td>
      <td>Ekstern<wbr />Identifikasjon<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Id</td>
      <td>lokal identifikator, tildelt av ekstern leverendør.<br />Det er data leverendørens ansvar å sørge for at denne eksterne identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Levering<wbr />Dato</td>
      <td>Når objektet ble levert til database (Nadag)</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Navnerom</td>
      <td>navnerom som identifiserer datakilden/leverandør til objektet</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt  Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>hoved<wbr />Lag<wbr />Klassifiserings<wbr />Kode</td>
      <td>oversikt over lagdeling og jordart for klassifisering og identifisering av grunnforhold</td>
      <td><a href="#kodeliste-hovedlagklassifisering">Hoved<wbr />Lag<wbr />Klassifisering</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høyde</td>
      <td>Laghøyde for tolkning [m]</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høyde<wbr />Referanse</td>
      <td>referansesystem for høydeangivelse, som EPSG-kode.</td>
      <td><a href="#kodeliste-nadag_høyderef">NADAG_<wbr />Høyderef</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>klassifisering<wbr />Metode</td>
      <td>oversikt over klassifiseringsmetoder for bestemmelse av grunnforhold</td>
      <td><a href="#kodeliste-klassifiseringsmetode">Klassifiserings<wbr />Metode</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>lag<wbr />Beskrivelse</td>
      <td>Beskrivelse av tolket lag feks. Sand</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>navn</td>
      <td>Navn på tolket lag</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>posisjon</td>
      <td>objektets utstrekning gitt i x.y,z.</td>
      <td>Punkt</td>
      <td>1</td>
    </tr>
    <tr>
      <td>på<wbr />Terreng<wbr />Overflate</td>
      <td>Om tolkning er på terrengoverflate</td>
      <td>Boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tolket<wbr />Av</td>
      <td>Hvem som har gjort tolkning</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tolket<wbr />Lag<wbr />ID</td>
      <td>Unik nøkkel for tolktet lag</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tolket<wbr />Tidspunkt</td>
      <td>Når tolkning ble utført</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tolkning<wbr />Merknad</td>
      <td>Kommentar til tolkning</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>under<wbr />Terreng<wbr />Overflate</td>
      <td>Om tolkning er under terrengoverflate</td>
      <td>Boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>vurdering</td>
      <td>Hvor sikker tolkning er, med  0=Udefinert,5=Sikker og glidende skala imellom.</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Assosiasjoner**
GeotekniskTolketPunkt – rolle: tilhørerTolketPunkt – kardinalitet: 0..1

#### GeotekniskDokument

dokument(er) tilhørende geotekniske undersøkelsesområder og borehull accompanying documents to geotechnical investigation areas and boreholes

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>beskrivelse</td>
      <td>Kort informasjon om dokumentet</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dokument<wbr />Dato</td>
      <td>Dato når dokument ble opprettet</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dokument<wbr />Filnavn</td>
      <td>Filnavn på dokumentet.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dokument<wbr />ID</td>
      <td>Unik nøkkel for dokument.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dokument<wbr />Navn</td>
      <td>Navn på dokument</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dokument<wbr />Nr</td>
      <td>Feks. rapportNr.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dokument<wbr />Nøkkel</td>
      <td>Benyttes til å angi nøkkelverdi ved kall til Web-api.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dokument<wbr />Type</td>
      <td>Type dokument. Feks. Geoteknisk rapport, Profilbilde</td>
      <td><a href="#kodeliste-nadag_dokumenttype">NADAG_<wbr />Dokument<wbr />Type</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>dokument<wbr />URL</td>
      <td>Komplett URL for dokument med id.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>ekstern<wbr />Identifikasjon</td>
      <td>Identifikasjon av et objekt, ivaretatt av den ansvarlige leverandør, som kan benyttes av eksterne applikasjoner som referanse til objektet.</td>
      <td>Ekstern<wbr />Identifikasjon<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Id</td>
      <td>lokal identifikator, tildelt av ekstern leverendør.<br />Det er data leverendørens ansvar å sørge for at denne eksterne identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Levering<wbr />Dato</td>
      <td>Når objektet ble levert til database (Nadag)</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Navnerom</td>
      <td>navnerom som identifiserer datakilden/leverandør til objektet</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt  Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>innhold<wbr />Type</td>
      <td>Type dokumentformat, feks. Image/png, pdf</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opprettet<wbr />Dato</td>
      <td>Når objektet ble opprettet i database (Nadag)</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Assosiasjoner**
GeotekniskBorehullUnders – rolle: tilhørerGBU – kardinalitet: 0..1
GeotekniskBorehull – rolle: tilhørerGB – kardinalitet: 0..1
GeotekniskUnders – rolle: tilhørerGU – kardinalitet: 0..1
GeotekniskFeltUnders – rolle: tilhørerFeltUnders – kardinalitet: 0..1

#### GassPrøve

gassprøve fra poreluftgas sample from pore air

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeotekniskPrøvetaking</th>
    </tr>
    <tr>
      <td>densitet<wbr />Prøvetaking</td>
      <td>vekt pr. volumenhet [kg/m3] weight by unit of space (kg/m3)</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>miljøteknisk<wbr />Undersøkelse</td>
      <td>beskrivelse og resultater fra miljøteknisk undersøkelse description and results from environmental investigation</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prøvetype</td>
      <td>klassifisering av fysisk prøvemateriale, avhengig av type prøvetaking og jordartclassification of sampled material, depending on type of sampling and soil type</td>
      <td><a href="#kodeliste-prøvetakingtype">Prøvetaking<wbr />Type</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Geotekniskmetode</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeotekniskPrøvetaking

#### VannPrøve

vannprøvewater sample

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>vann<wbr />Prøve<wbr />Type</td>
      <td>angir kilden til vannprøvedefine the source of the water sample</td>
      <td><a href="#kodeliste-vannprøvekilde">Vann<wbr />Prøve<wbr />Kilde</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeotekniskPrøvetaking</th>
    </tr>
    <tr>
      <td>densitet<wbr />Prøvetaking</td>
      <td>vekt pr. volumenhet [kg/m3] weight by unit of space (kg/m3)</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>miljøteknisk<wbr />Undersøkelse</td>
      <td>beskrivelse og resultater fra miljøteknisk undersøkelse description and results from environmental investigation</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prøvetype</td>
      <td>klassifisering av fysisk prøvemateriale, avhengig av type prøvetaking og jordartclassification of sampled material, depending on type of sampling and soil type</td>
      <td><a href="#kodeliste-prøvetakingtype">Prøvetaking<wbr />Type</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Geotekniskmetode</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeotekniskPrøvetaking

#### NaverPrøve

geoteknisk prøvetaking for opptak av omrørte prøver geotechnical sampling where disturbed samples are colleced

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeotekniskPrøvetaking</th>
    </tr>
    <tr>
      <td>densitet<wbr />Prøvetaking</td>
      <td>vekt pr. volumenhet [kg/m3] weight by unit of space (kg/m3)</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>miljøteknisk<wbr />Undersøkelse</td>
      <td>beskrivelse og resultater fra miljøteknisk undersøkelse description and results from environmental investigation</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prøvetype</td>
      <td>klassifisering av fysisk prøvemateriale, avhengig av type prøvetaking og jordartclassification of sampled material, depending on type of sampling and soil type</td>
      <td><a href="#kodeliste-prøvetakingtype">Prøvetaking<wbr />Type</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Geotekniskmetode</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeotekniskPrøvetaking

#### GassMåling

måling av  gassmeasurement of gas

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>bygg<wbr />Nummer</td>
      <td>nummer som identifiserer byggnumber that identifies building</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>plassering</td>
      <td>beskrivelse av plasseringdescription of location</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeotekniskInsituTest</th>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>insitu<wbr />Test<wbr />Slutt<wbr />Tidspunkt</td>
      <td>tidspunkt for stopp av in situ prøvningenstop time for in situ testing</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>insitu<wbr />Test<wbr />Start<wbr />Tidspunkt</td>
      <td>tidspunkt for start av in situ prøvningenstart time for in situ testing</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Geotekniskmetode</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeotekniskInsituTest

**Assosiasjoner**
GassData – rolle: gassObservasjon – kardinalitet: 0..*

#### SkovlPrøve

geoteknisk prøvetaking for opptak av omrørte prøver geotechnical sampling where disturbed samples are colleced

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeotekniskPrøvetaking</th>
    </tr>
    <tr>
      <td>densitet<wbr />Prøvetaking</td>
      <td>vekt pr. volumenhet [kg/m3] weight by unit of space (kg/m3)</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>miljøteknisk<wbr />Undersøkelse</td>
      <td>beskrivelse og resultater fra miljøteknisk undersøkelse description and results from environmental investigation</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prøvetype</td>
      <td>klassifisering av fysisk prøvemateriale, avhengig av type prøvetaking og jordartclassification of sampled material, depending on type of sampling and soil type</td>
      <td><a href="#kodeliste-prøvetakingtype">Prøvetaking<wbr />Type</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Geotekniskmetode</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeotekniskPrøvetaking

#### StatiskSondering

sonderingstype som brukes for å bestemme lagdeling i løsmasser og dybde til fast grunn, og utføres med en konstant nedpressingshastighet og rotasjonshatighet.sounding method used for identification of soil stratification and depth to firm layers, performed with constant penetration and rotation rate

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>telenivå</td>
      <td>dybde for angivelse av telefront ved sondering i frosset jord [m] depth to frost front for sounding in frozen soils</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeotekniskSondering</th>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>torv<wbr />Tykkelse</td>
      <td>tykkelse på torvlag i meter [m] thickness of peat in meter</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Geotekniskmetode</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeotekniskSondering

**Assosiasjoner**
StatiskSonderingData – rolle: statiskSonderingObservasjon – kardinalitet: 0..*

#### GeotekniskTolketPunkt

Punkt med geoteknisk tolkning i GeotekniskTolketLag

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>beskrivelse</td>
      <td>kort tilleggsinformasjon om punktet for tolkning/er<br /><br />a short description</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>digitaliseringsmålestokk</td>
      <td>kartmålestokk registreringene/ datene er hentet fra/ registrert på<br /><br />Eksempel: 1:50 000 = 50000.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høyde</td>
      <td>Terrenghøyde overflate for punkt med tolkning(/er)[m]</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høyde<wbr />Referanse</td>
      <td>Referansesystem for høydeangivelse, som EPSG-kode.</td>
      <td><a href="#kodeliste-nadag_høyderef">NADAG_<wbr />Høyderef</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kvalitet</td>
      <td>beskrivelse av kvaliteten på stedfestingen</td>
      <td>Posisjonskvalitet<wbr />NADAG<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- målemetode</td>
      <td>metode for måling i grunnriss (x,y), og høyde (z) når metoden er den samme som ved måling i grunnriss</td>
      <td><a href="#kodeliste-målemetode">Målemetode</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- målemetode<wbr />Høyde</td>
      <td>metode for å måle høyden</td>
      <td><a href="#kodeliste-målemetodehøyde">Målemetode<wbr />Høyde</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet</td>
      <td>punktstandardavviket i grunnriss for punkter samt tverravvik for linjer<br />Merknad:<br />Oppgitt i [cm]</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet<wbr />Høyde</td>
      <td>nøyaktighet for høyden i [cm]</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>navn</td>
      <td>Navn på tolket punkt</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>dato for siste endring på objektetdataene<br /><br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br /><br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>posisjon</td>
      <td>objektets utstrekning gitt i x.y,z.</td>
      <td>Punkt</td>
      <td>1</td>
    </tr>
    <tr>
      <td>tolket<wbr />Av</td>
      <td>Hvem som har tolket punktet</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tolket<wbr />Tidspunkt</td>
      <td>Når tolkning ble utført</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Assosiasjoner**
GeotekniskBorehull – rolle: tilhørerGB – kardinalitet: 0..1
GeotekniskUnders – rolle: tilhørerGU – kardinalitet: 0..1

#### KjerneBoring

kjerneprøve tatt i fast berg/fjell ved kjerneboring. Ofte dype boringer og normalt ikke relevant for geoteknikk. Tatt med i denne produktspesifikasjon pga. at data kan finnes sammen med geoteknikkleveranser. Blir eventuelt overført til annen database/produktspek senere. core drilling

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>boret<wbr />Lengde<wbr />Til<wbr />Berg</td>
      <td>dybde til bergoverflaten som ikke er målt men basert på tolkningdepth to the rock surface based on interpretation and not measurements</td>
      <td>Borlengde<wbr />Til<wbr />Berg<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Kvalitet</td>
      <td>beskriver om dybden til berg er antatt eller påvist med en sikker metode<br /><br /><br />defines the quality of the depth information either assumed or confirmed by a secure method</td>
      <td><a href="#kodeliste-kvalitetborlengdetilberg">Kvalitet<wbr />Borlengde<wbr />Til<wbr />Berg</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Til<wbr />Berg</td>
      <td>dybde til fjell som ikke er målt men basert på tolkning [m]<br /><br /><br />depth to bedrock based on interpretation</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeotekniskPrøvetaking</th>
    </tr>
    <tr>
      <td>densitet<wbr />Prøvetaking</td>
      <td>vekt pr. volumenhet [kg/m3] weight by unit of space (kg/m3)</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>miljøteknisk<wbr />Undersøkelse</td>
      <td>beskrivelse og resultater fra miljøteknisk undersøkelse description and results from environmental investigation</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prøvetype</td>
      <td>klassifisering av fysisk prøvemateriale, avhengig av type prøvetaking og jordartclassification of sampled material, depending on type of sampling and soil type</td>
      <td><a href="#kodeliste-prøvetakingtype">Prøvetaking<wbr />Type</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Geotekniskmetode</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeotekniskPrøvetaking

**Assosiasjoner**
KjerneBoringData – rolle: harData – kardinalitet: 0..*

#### GeotekniskBorehullUnders

geografisk punkt hvor det er utført feltforsøk, prøvetaking, måling av poretrykk osv. med tilhørende observasjoner geographical location where field tests, sampling, pore pressure measurements etc. with corresponding observations have been carried out

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>dybde<wbr />Grunnvannstand</td>
      <td>dybde [m] fra terrengoverflaten til det nivå i grunnen der alle porene i jorden er mettet med vann og poretrykket begynner å stige depth [m] from the terrain surface to the level in the ground where all voids are saturated with water, and where the pore pressure starts to increase</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>ekstern<wbr />Identifikasjon</td>
      <td>Identifikasjon av et objekt, ivaretatt av den ansvarlige leverandør, som kan benyttes av eksterne applikasjoner som referanse til objektet.</td>
      <td>Ekstern<wbr />Identifikasjon<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Id</td>
      <td>lokal identifikator, tildelt av ekstern leverendør.<br />Det er data leverendørens ansvar å sørge for at denne eksterne identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Levering<wbr />Dato</td>
      <td>Når objektet ble levert til database (Nadag)</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Navnerom</td>
      <td>navnerom som identifiserer datakilden/leverandør til objektet</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt  Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>forboret<wbr />Diameter</td>
      <td>diameter [mm] av forboret hull i en borhullundersøkelse diameter (mm) of a predrilled hole in a borehole investigation</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>forboret<wbr />Lengde</td>
      <td>Lengde[m] av forboret hull i en borhullundersøkelse Length[m] of a predrilled borehole in a borehole investigation</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>forboret<wbr />Start<wbr />Lengde</td>
      <td>startlengde[m] for hvor forboring startet i en borhullundersøkelse start depth[m] where the predrilling in the  borehole investigation started</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>forboring<wbr />Metode</td>
      <td>metode brukt til boring uten registrering av datapre boring method</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>geoteknisk<wbr />Metode</td>
      <td>Metoder benyttet ved geotekniske borehullundersøkelser</td>
      <td><a href="#kodeliste-geotekniskmetodekode">Geoteknisk<wbr />Metode<wbr />Kode</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>høyde</td>
      <td>Terrenghøyde ved start borehullsundersøkelse [m]</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høyde<wbr />Referanse</td>
      <td>Referansesystem for høydeangivelse, som EPSG-kode.</td>
      <td><a href="#kodeliste-nadag_høyderef">NADAG_<wbr />Høyderef</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opprettet<wbr />Dato</td>
      <td>Når objektet ble opprettet i database (Nadag)</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
    <tr>
      <td>stopp<wbr />Kode</td>
      <td>tosifret tall som benyttes for å angi årsak til avslutning av borehullundersøkelsecode used to explain the reason for termination of a borehole investigation</td>
      <td><a href="#kodeliste-geotekniskstoppkode">Geoteknisk<wbr />Stoppkode</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>undersøkelse<wbr />Nr</td>
      <td>Nummer på borehullundersøkelse benyttet i den geotekniske undersøkelsen</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeovitenskapligBorehullUndersøkelse</th>
    </tr>
    <tr>
      <td>bore<wbr />Beskrivelse</td>
      <td>forklaring av hva som er utført og/eller observert i denne undersøkelsen<br /><br /><br />a general description of actions performed and/or observed in this investigation</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>borehull<wbr />Forløp</td>
      <td>detaljert beskrivelse av borhullets geometri, dvs. et en-dimensjonalt referansesystem nedover i senterlinjen av borehullet<br /><br /><br />detailed description of the borehole geometry, i.e. a one-dimensional reference system along the borehole centerline</td>
      <td>Kurve</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Azimuth</td>
      <td>vinkelen mellom en referansevektor i et referanseplan og en annen vektor i det samme planet som peker mot noe av interesse [°]<br /><br /><br />The vector from an observer (origin) to a point of interest is projected perpendicularly onto a reference plane, the angle between the projected vector and the reference vector on the reference plane is called the azimuth</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Helningsgrad</td>
      <td>helning hvor 90 grader er vertikalt, 0 grader er horisontalt [°]<br /><br /><br />the inclination of the borehole<br /><br />Note: 90 degrees represent the vertical inclination and 0 degrees the horizontal</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Lengde</td>
      <td>total lengde av borehullets forløp, tilsvarer dyp ved vertikal boring [m]<br /><br /><br />total length of the investigation in the physical borehole, the same as depth in a vertical borehole</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Lengde<wbr />Til<wbr />Berg</td>
      <td>dybde til fjell som ikke er målt men basert på tolkning<br /><br /><br />depth to bedrock based on interpretation</td>
      <td>Borlengde<wbr />Til<wbr />Berg<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Kvalitet</td>
      <td>beskriver om dybden til berg er antatt eller påvist med en sikker metode<br /><br /><br />defines the quality of the depth information either assumed or confirmed by a secure method</td>
      <td><a href="#kodeliste-kvalitetborlengdetilberg">Kvalitet<wbr />Borlengde<wbr />Til<wbr />Berg</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Til<wbr />Berg</td>
      <td>dybde til fjell som ikke er målt men basert på tolkning [m]<br /><br /><br />depth to bedrock based on interpretation</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>dybde<wbr />Fra<wbr />Gitt<wbr />Posisjon</td>
      <td>avstanden fra måleutstyret og ned til det punkt på jordoverflaten hvor boring/måling faktisk starter [m]<br /><br />Merknad: Borehullundersøkelsens posisjon er vanligvis angitt med x,y,z-koordinat. Disse verdiene representerer vanligvis et punkt på jordoverflaten. Dybden fra denne gitte posisjon vil da være 0. Hvis boringen derimot er utført fra flåte,  skip eller is, er det viktig at dybdeFraGittPosisjon blir angitt. Denne vil da være avstanden fra måleutstyrets senter (0 dybde) og ned til havbunnen, innsjøbunnen eller elvebunnen hvor sonderingen/boringen faktisk starter fra).<br /><br /><br />distance from the drill or measure equipment down to the vertical level where the borehole/measurement actually begins<br /><br />Note: This is important to specify if the drilling/sounding is performed from e.g. a raft, ship or from ice. The depth will then be the depth from the measuring equipments origin (0 depth) and down to where drilling/sounding actually begins (on the sea surface, bottom of a lake or river, etc.)</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dybde<wbr />Fra<wbr />Vannoverflaten</td>
      <td>den lengden hvor sonderingsutstyret befinner seg i vann [m]<br /><br />Merknad: Av spesiell interesse hvis boring er utført fra is eller fra flåte/skip.<br /><br /><br />free water depth at the location of the sounding [m]<br /><br />Note: Of special interest if drilling is performed from raft or ice.</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>lenke<wbr />Til<wbr />Tileggsinfo</td>
      <td>lenke til hvor en finner tilleggsinformasjon om borehullsundersøkelsen<br /><br />Merknad: URL/URI for aktuelt dokument, bilde, video etc.<br /><br /><br />link to extra information about the borehole investigation<br />Note: URL/URI for the particular document, picture, video</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opphav</td>
      <td>referanse til opphavsmaterialet, kildematerialet, organisasjons/publiseringskilde<br /><br />Merknad:<br />Kan også beskrive navn på person og årsak til oppdatering<br /><br /><br />reference to copyright, source, organization/publication source<br /><br />Note: May also include name of person and cause of update</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>posisjon</td>
      <td>objektets utstrekning gitt i x,y,z.<br /><br />Merknad: Den virkelige posisjonen til denne borehullsundersøkelsen.<br /><br /><br />The position of the investigation, determined by its x,y and z.<br /><br />Note: The origin (coordinate system/projection) of the position must be specified.</td>
      <td>Punkt</td>
      <td>1</td>
    </tr>
    <tr>
      <td>undersøkelse<wbr />Slutt</td>
      <td>tidspunkt for stopp av undersøkelsen<br /><br />end time/date for the investigation</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>undersøkelse<wbr />Start</td>
      <td>tidspunkt for start av undersøkelsen<br /><br />start time/date for the investigation</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>værforhold<wbr />Ved<wbr />Boring</td>
      <td>beskrivelse av værforhold under utførelsen av borehullundersøkelsen<br /><br />Weather conditions - general description.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Supertype_Geotekn_obj_pkt</th>
    </tr>
    <tr>
      <td>datafangstdato</td>
      <td>dato når objektet siste gang ble registrert/observert/målt i terrenget<br /><br />Merknad: I mange tilfeller er denne forskjellig fra Oppdateringsdato, da registrerte endringer kan bufres i en kortere eller lengre periode før disse legges inn i databasen.<br />Ved førstegangsregistrering settes Datafangstdato lik førsteDatafangstdato.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>digitaliseringsmålestokk</td>
      <td>kartmålestokk registreringene/ datene er hentet fra/ registrert på<br /><br />Eksempel: 1:50 000 = 50000.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt<br /><br />Merknad: Bør bruke UUID.  se <a href="http://en.wikipedia.org/wiki/UUID">http://en.wikipedia.org/wiki/UUID</a><br />De som ikke benytter UUID må selv sørge for at denne er globalt unik.</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kvalitet</td>
      <td>beskrivelse av kvaliteten på stedfestingen</td>
      <td>Posisjonskvalitet<wbr />NADAG<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- målemetode</td>
      <td>metode for måling i grunnriss (x,y), og høyde (z) når metoden er den samme som ved måling i grunnriss</td>
      <td><a href="#kodeliste-målemetode">Målemetode</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- målemetode<wbr />Høyde</td>
      <td>metode for å måle høyden</td>
      <td><a href="#kodeliste-målemetodehøyde">Målemetode<wbr />Høyde</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet</td>
      <td>punktstandardavviket i grunnriss for punkter samt tverravvik for linjer<br />Merknad:<br />Oppgitt i [cm]</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet<wbr />Høyde</td>
      <td>nøyaktighet for høyden i [cm]</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>dato for siste endring på objektetdataene<br /><br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br /><br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeovitenskapligBorehullUndersøkelse

**Assosiasjoner**
GeotekniskBorehull – rolle: undersPkt – kardinalitet: 0..1
Geotekniskmetode – rolle: metode – kardinalitet: 0..*

#### GeotekniskPrøveserie

Undersøkelse gjort i et borehull i form av en prøveserie Soil  test

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>er<wbr />Omrørt</td>
      <td>om prøvserien er omrørtindicating whether a soil test is disturbed</td>
      <td>Boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>er<wbr />Uforstyrret</td>
      <td>om prøvserien er uforstyrretindicating whether a soil test is undisturbed</td>
      <td>Boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prøvegrop</td>
      <td>om det er benyttet prøvegrop indicating whether a soil test has a bag sample</td>
      <td>Boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prøvegrop<wbr />Kun</td>
      <td>om det kun er benyttet prøvegropindicating whether a soil test has only a bag sample</td>
      <td>Boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>skovelprøve</td>
      <td>om det er benyttet skovlprøveindicating whether a soil test has grab (Skv) sample</td>
      <td>Boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>skovelprøve<wbr />Kun</td>
      <td>om det kun er benyttet skovlprøve indicating whether a soil test has only a grab (Skv) sample</td>
      <td>Boolean</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeotekniskPrøvetaking</th>
    </tr>
    <tr>
      <td>densitet<wbr />Prøvetaking</td>
      <td>vekt pr. volumenhet [kg/m3] weight by unit of space (kg/m3)</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>miljøteknisk<wbr />Undersøkelse</td>
      <td>beskrivelse og resultater fra miljøteknisk undersøkelse description and results from environmental investigation</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prøvetype</td>
      <td>klassifisering av fysisk prøvemateriale, avhengig av type prøvetaking og jordartclassification of sampled material, depending on type of sampling and soil type</td>
      <td><a href="#kodeliste-prøvetakingtype">Prøvetaking<wbr />Type</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Geotekniskmetode</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeotekniskPrøvetaking

#### GeotekniskUnders

geografisk område hvor det finnes eller er planlagt geotekniske borehull tilhørende et gitt prosjekt geographical area where there are or are planned geotechnical boreholes for a given project

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>ekstern<wbr />Identifikasjon</td>
      <td>Identifikasjon av et objekt, ivaretatt av den ansvarlige leverandør, som kan benyttes av eksterne applikasjoner som referanse til objektet.</td>
      <td>Ekstern<wbr />Identifikasjon<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Id</td>
      <td>lokal identifikator, tildelt av ekstern leverendør.<br />Det er data leverendørens ansvar å sørge for at denne eksterne identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Levering<wbr />Dato</td>
      <td>Når objektet ble levert til database (Nadag)</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Navnerom</td>
      <td>navnerom som identifiserer datakilden/leverandør til objektet</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt  Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opphav</td>
      <td>referanse til opphavsmaterialet, kildematerialet, organisasjons/publiseringskilde</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opprettet<wbr />Dato</td>
      <td>Når objektet ble opprettet i database (Nadag)</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
    <tr>
      <td>prosjekt<wbr />Nr</td>
      <td>Nummer på prosjekt benyttet for den geotekniske undersøkelsen</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>representasjon<wbr />Kvalitet</td>
      <td>Angir hva avgrensningen/polygonen for en geoteknisk undersøkelse fysisk representerer.</td>
      <td><a href="#kodeliste-representasjonkvalitet">Representasjon<wbr />Kvalitet</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>undersøkelse<wbr />År<wbr />Antatt</td>
      <td>Antatt år for gjennomføring av den geotekniske undersøkelsen. For største delen av de leverte dataene har det vært dårlig infomasjon i egenskapene for undersøkelseperiode og derfor utvides det med denne egenskapen. Årstallet her er hentet fra ulike kilder i leveransene og avhengig av hva for leveranser det er varierer usikkerheten på på det antatte årstallet.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeovitenskapeligUndersøkelse</th>
    </tr>
    <tr>
      <td>beskrivelse</td>
      <td>beskrivelse av de geovitenskaplige undersøkelsene<br /><br /><br />description of the geoscientific investigations</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>område</td>
      <td>areal som er gjenstand for undersøkelse<br /><br /><br />area coverd by the investigation</td>
      <td>GM_<wbr />Surface</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdragsgiver</td>
      <td>identifikasjon av bestiller (kunde) og dennes organisasjon<br /><br /><br />identifikation of the the customer organisation</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdragstaker</td>
      <td>identifikasjon av utførende organisasjon<br /><br /><br />identification of the the organisation responsible for carrying out the project</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prosjekt<wbr />Navn</td>
      <td>prosjekt navn og/eller nummer<br /><br /><br />name or number of the project - e.g. projectnumber</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>sammensattområde</td>
      <td>areal som er gjenstand for undersøkelse<br /><br /><br />area coverd by the investigation</td>
      <td>GM_<wbr />Multi<wbr />Surface</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>undersøkelse<wbr />Periode<wbr />Fra</td>
      <td>startdato for undersøkelsen<br /><br /><br />starting date of the investigation</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>undersøkelse<wbr />Periode<wbr />Til</td>
      <td>sluttdato for undersøkelsen<br /><br /><br />ending date of the investigation</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Supertype_Geotekn_obj_omr</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt<br /><br />Merknad: Bør bruke UUID.  se <a href="http://en.wikipedia.org/wiki/UUID">http://en.wikipedia.org/wiki/UUID</a><br />De som ikke benytter UUID må selv sørge for at denne er globalt unik.</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>dato for siste endring på objektetdataene<br /><br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br /><br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeovitenskapeligUndersøkelse

**Assosiasjoner**
GeotekniskBorehull – rolle: undersPkt – kardinalitet: 0..*

#### BlokkPrøve

fysisk prøvemateriale manuelt skjært ut fra bunnen av en utgravning eller ved hjelp av spesialutviklet prøvetakingsutstyr<br /><br />physical sample manually cut from the bottom of a ditch or with special sample equipment

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeotekniskPrøvetaking</th>
    </tr>
    <tr>
      <td>densitet<wbr />Prøvetaking</td>
      <td>vekt pr. volumenhet [kg/m3] weight by unit of space (kg/m3)</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>miljøteknisk<wbr />Undersøkelse</td>
      <td>beskrivelse og resultater fra miljøteknisk undersøkelse description and results from environmental investigation</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prøvetype</td>
      <td>klassifisering av fysisk prøvemateriale, avhengig av type prøvetaking og jordartclassification of sampled material, depending on type of sampling and soil type</td>
      <td><a href="#kodeliste-prøvetakingtype">Prøvetaking<wbr />Type</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Geotekniskmetode</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeotekniskPrøvetaking

#### MiljøUndersøkelse

miljøundersøkelseenvironmental investigation

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeotekniskPrøvetaking</th>
    </tr>
    <tr>
      <td>densitet<wbr />Prøvetaking</td>
      <td>vekt pr. volumenhet [kg/m3] weight by unit of space (kg/m3)</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>miljøteknisk<wbr />Undersøkelse</td>
      <td>beskrivelse og resultater fra miljøteknisk undersøkelse description and results from environmental investigation</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prøvetype</td>
      <td>klassifisering av fysisk prøvemateriale, avhengig av type prøvetaking og jordartclassification of sampled material, depending on type of sampling and soil type</td>
      <td><a href="#kodeliste-prøvetakingtype">Prøvetaking<wbr />Type</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Geotekniskmetode</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeotekniskPrøvetaking

#### KjernePrøve

kjerneprøve tatt i faste masser eller løst berg core sample

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>boret<wbr />Lengde<wbr />Til<wbr />Berg</td>
      <td>dybde til bergoverflaten som ikke er målt men basert på tolkningdepth to the rock surface based on interpretation and not measurements</td>
      <td>Borlengde<wbr />Til<wbr />Berg<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Kvalitet</td>
      <td>beskriver om dybden til berg er antatt eller påvist med en sikker metode<br /><br /><br />defines the quality of the depth information either assumed or confirmed by a secure method</td>
      <td><a href="#kodeliste-kvalitetborlengdetilberg">Kvalitet<wbr />Borlengde<wbr />Til<wbr />Berg</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Til<wbr />Berg</td>
      <td>dybde til fjell som ikke er målt men basert på tolkning [m]<br /><br /><br />depth to bedrock based on interpretation</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeotekniskPrøvetaking</th>
    </tr>
    <tr>
      <td>densitet<wbr />Prøvetaking</td>
      <td>vekt pr. volumenhet [kg/m3] weight by unit of space (kg/m3)</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>miljøteknisk<wbr />Undersøkelse</td>
      <td>beskrivelse og resultater fra miljøteknisk undersøkelse description and results from environmental investigation</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prøvetype</td>
      <td>klassifisering av fysisk prøvemateriale, avhengig av type prøvetaking og jordartclassification of sampled material, depending on type of sampling and soil type</td>
      <td><a href="#kodeliste-prøvetakingtype">Prøvetaking<wbr />Type</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Geotekniskmetode</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeotekniskPrøvetaking

#### GeotekniskFeltUnders

Geoteknisk feltundersøkelse

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>eksternidentifikasjon</td>
      <td>Identifikasjon av et objekt, ivaretatt av den ansvarlige leverandør, som kan benyttes av eksterne applikasjoner som referanse til objektet.</td>
      <td>Ekstern<wbr />Identifikasjon<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Id</td>
      <td>lokal identifikator, tildelt av ekstern leverendør.<br />Det er data leverendørens ansvar å sørge for at denne eksterne identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Levering<wbr />Dato</td>
      <td>Når objektet ble levert til database (Nadag)</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Navnerom</td>
      <td>navnerom som identifiserer datakilden/leverandør til objektet</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt  Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>feltunders<wbr />Nr</td>
      <td>Nummer på feltundersøkelse benyttet i den geotekniske undersøkelsen</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>feltunders<wbr />Type</td>
      <td>type feltundersøkelse som er utført</td>
      <td><a href="#kodeliste-feltunderstypekode">Felt<wbr />Unders<wbr />Type<wbr />Kode</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>geoteknisk<wbr />Felt<wbr />Unders<wbr />Metode</td>
      <td>Metoder benyttet ved geotekniske feltundersøkelser</td>
      <td><a href="#kodeliste-geotekniskfeltundersmetodekode">Geoteknisk<wbr />Felt<wbr />Unders<wbr />Metode<wbr />Kode</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høyde</td>
      <td>Terrenghøyde ved start feltundersøkelse [m]</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høyde<wbr />Fjell</td>
      <td>Høyde på observert fjell [m]</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høyde<wbr />Referanse</td>
      <td>Referansesystem for høydeangivelse, som EPSG-kode.</td>
      <td><a href="#kodeliste-nadag_høyderef">NADAG_<wbr />Høyderef</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opprettet<wbr />Dato</td>
      <td>Når objektet ble opprettet i database (Nadag)</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>posisjon</td>
      <td>sted objektet eksisterer på bestemt av måleutstyr</td>
      <td>Punkt</td>
      <td>1</td>
    </tr>
    <tr>
      <td>tolkning<wbr />Metode</td>
      <td>Metoder benyttet for tolkning av geotekniske feltundersøkelser</td>
      <td><a href="#kodeliste-tolkningmetodekode">Tolkning<wbr />Metode<wbr />Kode</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Assosiasjoner**
GeotekniskUnders – rolle: tilhørerGU – kardinalitet: 0..1

#### GeotekniskBorehull

geografisk område representert ved et punkt som er den logiske enhet for tolking av laginndeling og egenskaper til de forskjellige jordlag geographical area represented by a location which is the logical unit for interpretation of stratification and properties for the different strata

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>bore<wbr />Nr</td>
      <td>Nummer på borehull benyttet i den geotekniske undersøkelsen</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>ekstern<wbr />Identifikasjon</td>
      <td>Identifikasjon av et objekt, ivaretatt av den ansvarlige leverandør, som kan benyttes av eksterne applikasjoner som referanse til objektet.</td>
      <td>Ekstern<wbr />Identifikasjon<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Id</td>
      <td>lokal identifikator, tildelt av ekstern leverendør.<br />Det er data leverendørens ansvar å sørge for at denne eksterne identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Levering<wbr />Dato</td>
      <td>Når objektet ble levert til database (Nadag)</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Navnerom</td>
      <td>navnerom som identifiserer datakilden/leverandør til objektet</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt  Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høyde</td>
      <td>Terrenghøyde ved start borehull [m]</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høyde<wbr />Referanse</td>
      <td>Referansesystem for høydeangivelse, som EPSG-kode.</td>
      <td><a href="#kodeliste-nadag_høyderef">NADAG_<wbr />Høyderef</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kvikkleire<wbr />Påvisning</td>
      <td>Grad av sikkerhet for påvisning av kvikkleire (omrørt skjærfasthet mindre eller lik 0,5 kPa) eller sprøbruddmateriale (omrørt skjærfasthet mindre enn 2 kPa)</td>
      <td><a href="#kodeliste-kvikkleirepåvisningkode">Kvikkleire<wbr />Påvisning<wbr />Kode</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>maks<wbr />Boret<wbr />Lengde</td>
      <td>Lengste boret lengde for borehullsundersøkelsene i dette borhullet [m]</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opphav</td>
      <td>referanse til opphavsmaterialet, kildematerialet, organisasjons/publiseringskilde</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opprettet<wbr />Dato</td>
      <td>Når objektet ble opprettet i database (Nadag)</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
    <tr>
      <td>opprinnelig<wbr />Geoteknisk<wbr />Unders<wbr />ID</td>
      <td>opprinneligGeotekniskUndersID - LokalID fra opprinnelig Geoteknisk undersøkelse.<br />Benyttes for å identifisere orginal undersøkelse med rapporter etc. ved bruk av samme GeotekniskBorehull i flere undersøkelser.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeovitenskapligBorehull</th>
    </tr>
    <tr>
      <td>antall<wbr />Borehull<wbr />Undersøkelser</td>
      <td>antall borehullsundersøkeelser i borehullets område<br /><br />Merknad: Borhullet er et logisk borhull hvor det innen et lite område er foretatt flere fysiske borhullsundersøkelser som tilhører det samme borehull.<br /><br /><br />Number of boreholeInvestigations (virtual boreholes) performed at the location of the borehole<br /><br />Note: A virtual borehole is a fictitious feature for all boreholes/soundings performed within an reasonable small area (e.g.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>beskrivelse</td>
      <td>forklaring til objektet og undersøkelser utført på lokaliteten<br /><br /><br />a short description of the investigations at the location of the borehole</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Lengde<wbr />Til<wbr />Berg</td>
      <td>dybde til berg som ikke er målt men basert på tolkning<br /><br /><br />depth to bedrock based on interpretation</td>
      <td>Borlengde<wbr />Til<wbr />Berg<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Kvalitet</td>
      <td>beskriver om dybden til berg er antatt eller påvist med en sikker metode<br /><br /><br />defines the quality of the depth information either assumed or confirmed by a secure method</td>
      <td><a href="#kodeliste-kvalitetborlengdetilberg">Kvalitet<wbr />Borlengde<wbr />Til<wbr />Berg</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Til<wbr />Berg</td>
      <td>dybde til fjell som ikke er målt men basert på tolkning [m]<br /><br /><br />depth to bedrock based on interpretation</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>gjennomboret<wbr />Medium</td>
      <td>material som er gjennomboret<br /><br />Merknad: spesifisert ved å bruke kodeliste GjennomboretMedium.<br /><br /><br />material penetrated by the borehole<br /><br />Note: Specified by using codes from codelist: GjennomboretMedium</td>
      <td><a href="#kodeliste-gjennomboretmedium">Gjennomboret<wbr />Medium</a><br />(kodeliste)</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>posisjon</td>
      <td>sted objektet eksisterer på bestemt av måleutstyr<br /><br /><br />the actual position of the object determined by a measuring device</td>
      <td>Punkt</td>
      <td>1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Supertype_Geotekn_obj_pkt</th>
    </tr>
    <tr>
      <td>datafangstdato</td>
      <td>dato når objektet siste gang ble registrert/observert/målt i terrenget<br /><br />Merknad: I mange tilfeller er denne forskjellig fra Oppdateringsdato, da registrerte endringer kan bufres i en kortere eller lengre periode før disse legges inn i databasen.<br />Ved førstegangsregistrering settes Datafangstdato lik førsteDatafangstdato.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>digitaliseringsmålestokk</td>
      <td>kartmålestokk registreringene/ datene er hentet fra/ registrert på<br /><br />Eksempel: 1:50 000 = 50000.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt<br /><br />Merknad: Bør bruke UUID.  se <a href="http://en.wikipedia.org/wiki/UUID">http://en.wikipedia.org/wiki/UUID</a><br />De som ikke benytter UUID må selv sørge for at denne er globalt unik.</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kvalitet</td>
      <td>beskrivelse av kvaliteten på stedfestingen</td>
      <td>Posisjonskvalitet<wbr />NADAG<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- målemetode</td>
      <td>metode for måling i grunnriss (x,y), og høyde (z) når metoden er den samme som ved måling i grunnriss</td>
      <td><a href="#kodeliste-målemetode">Målemetode</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- målemetode<wbr />Høyde</td>
      <td>metode for å måle høyden</td>
      <td><a href="#kodeliste-målemetodehøyde">Målemetode<wbr />Høyde</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet</td>
      <td>punktstandardavviket i grunnriss for punkter samt tverravvik for linjer<br />Merknad:<br />Oppgitt i [cm]</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet<wbr />Høyde</td>
      <td>nøyaktighet for høyden i [cm]</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>dato for siste endring på objektetdataene<br /><br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br /><br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeovitenskapligBorehull

**Assosiasjoner**
GeotekniskBorehullUnders – rolle: harUndersøkelse – kardinalitet: 0..*
GeotekniskUnders – rolle: undersOmr – kardinalitet: 0..*

#### GravePrøve

omrørt fysisk prøvemateriale manuelt gravd ut fra sjakt eller grøft disturbed physical soil sample manually digged from a ditch or pit

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeotekniskPrøvetaking</th>
    </tr>
    <tr>
      <td>densitet<wbr />Prøvetaking</td>
      <td>vekt pr. volumenhet [kg/m3] weight by unit of space (kg/m3)</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>miljøteknisk<wbr />Undersøkelse</td>
      <td>beskrivelse og resultater fra miljøteknisk undersøkelse description and results from environmental investigation</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prøvetype</td>
      <td>klassifisering av fysisk prøvemateriale, avhengig av type prøvetaking og jordartclassification of sampled material, depending on type of sampling and soil type</td>
      <td><a href="#kodeliste-prøvetakingtype">Prøvetaking<wbr />Type</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Geotekniskmetode</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeotekniskPrøvetaking

#### DynamiskSondering

sondering som benytter slag på borstrengen ved penetrasjon, benevnes også som ramsondering, flere liknende metoder aktuellesounding using strokes on the drill string during penetration, several similar methods are applicable

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>ant<wbr />Prøveuttak<wbr />Forstyrret<wbr />Matr</td>
      <td>antall prøver av fysisk prøvemateriale som er tatt opp under sonderingennumber of samples retrieved during sounding</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeotekniskSondering</th>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>torv<wbr />Tykkelse</td>
      <td>tykkelse på torvlag i meter [m] thickness of peat in meter</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Geotekniskmetode</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeotekniskSondering

**Assosiasjoner**
DynamiskSonderingData – rolle: dynamiskSonderingObservasjon – kardinalitet: 0..*

#### PoretrykkMåling

måling av poretrykkforhold i grunnen foretatt i løpet av en tidsperiode og / eller i flere dybder. poretrykk er trykket i porevannet angitt som kraft pr. flateenhet, og med atmosfæretrykket som referansemeasurement of pore pressure in the groundwater during a time period and / or in several depths. the pore pressure is the pressure in the pore water given as force per area unit, with the atmospheric pressure as reference

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>filter<wbr />Lengde</td>
      <td>lengde på  filter i poretrykksmåler [m]length of filter in the pore pressure device</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>filter<wbr />Type</td>
      <td>type filter i poretrykksmålertype of filter in the pore pressure device</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>installasjon<wbr />Tidspunkt</td>
      <td>tidspunktet poretrykksmåleren ble installerttime of installation of the pore pressure device</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kote<wbr />Spiss</td>
      <td>kotenivå for spiss av poretrykksmåler [m]elevation for the tip of the pore pressure device</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>måler<wbr />Kategori</td>
      <td>kategori poretrykksmåler (åpen, hydraulisk, elektriskcathegory of the pore pressure device (open, hydraulic, electrical</td>
      <td><a href="#kodeliste-poretrykkmålekategori">Poretrykk<wbr />Måle<wbr />Kategori</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>målerspiss<wbr />Nummer</td>
      <td>identifikasjon av poretrykksmåler/måleapparatidentification of the pore pressure device/measuring unit</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>måler<wbr />Type</td>
      <td>type poretrykksmåler (fabrikat, produsent)type of pore pressure device</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>rør<wbr />Bunn</td>
      <td>høyde z-verdi ved rørets bunn i forhold til vertikal referanse [m]<br /><br /><br />height Z-level at the bottom of pipe in relation to vertical reference  (m)</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>rør<wbr />Topp</td>
      <td>høyde z-verdi ved rørets topp i forhold til vertikal referanse [m]<br /><br /><br />height Z-level at the top of pipe in relation to vertical reference (m)</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>rør<wbr />Topp<wbr />Filter</td>
      <td>høyde z-verdi ved filterets topp i forhold til vertikal referanse[m]<br /><br /><br />height Z-level at the top of filter in relation to vertical reference  (m)</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>rør<wbr />Topp<wbr />Slange</td>
      <td>høyde z-verdi ved slangens topp i forhold til vertikal referanse [m]<br /><br /><br />height Z-level at the top of tube in relation to vertical reference (m)</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeotekniskInsituTest</th>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>insitu<wbr />Test<wbr />Slutt<wbr />Tidspunkt</td>
      <td>tidspunkt for stopp av in situ prøvningenstop time for in situ testing</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>insitu<wbr />Test<wbr />Start<wbr />Tidspunkt</td>
      <td>tidspunkt for start av in situ prøvningenstart time for in situ testing</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Geotekniskmetode</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeotekniskInsituTest

**Assosiasjoner**
PoretrykkData – rolle: poretrykkObservasjon – kardinalitet: 0..*

#### Vingeboring

undersøkelse for måling av in situ udrenert skjærfasthet for uforstyrret og omrørt materiale i kohesjonsjordarterinvestigation for measurements of in situ undrained shear strength for undisturbed and remoulded material in cohesive soils

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>vannstand<wbr />IBorehull</td>
      <td>vannstand i borehull etter vingeboring i feltwater level in a borehole after vane testing</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>vinge<wbr />Diameter</td>
      <td>diameter for vingekors [mm] diameter of the vane</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>vinge<wbr />Høyde</td>
      <td>høyde for vingekors [mm] height of the vane</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>vinge<wbr />Identitet</td>
      <td>identifikasjon for anvendt vingeborutstyridentification of applied vane test equipment</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeotekniskInsituTest</th>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>insitu<wbr />Test<wbr />Slutt<wbr />Tidspunkt</td>
      <td>tidspunkt for stopp av in situ prøvningenstop time for in situ testing</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>insitu<wbr />Test<wbr />Start<wbr />Tidspunkt</td>
      <td>tidspunkt for start av in situ prøvningenstart time for in situ testing</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Geotekniskmetode</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeotekniskInsituTest

**Assosiasjoner**
VingeboringData – rolle: vingeboringObservasjon – kardinalitet: 0..*

#### HydrauliskTest

måling av vannstrømning, vannhastighetsbestemmelse og hydraulisk splitting i felt measurement of hydraulic tests (i.e. water flow, pulse tests and hydraulic fracturing tests) in the field

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>rør<wbr />Bunn</td>
      <td>nivå (høyde) for bunn av målerør [m] level (height) for the base of the measurement tube</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>rør<wbr />Topp</td>
      <td>nivå (høyde) for topp av målerør [m] level (height) for the top of the measurement tube</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>rør<wbr />Type</td>
      <td>type målerør for utførelse av hydraulisk målingtype of measurement tube for hydraulic measurements</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeotekniskInsituTest</th>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>insitu<wbr />Test<wbr />Slutt<wbr />Tidspunkt</td>
      <td>tidspunkt for stopp av in situ prøvningenstop time for in situ testing</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>insitu<wbr />Test<wbr />Start<wbr />Tidspunkt</td>
      <td>tidspunkt for start av in situ prøvningenstart time for in situ testing</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Geotekniskmetode</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeotekniskInsituTest

**Assosiasjoner**
HydrauliskeData – rolle: hydrauliskObservasjon – kardinalitet: 0..*

#### DeformasjonMåling

undersøkelse for måling av setninger og deformasjoner i feltinvestigation for measurement of settlements and deformations in the field

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>absoluttverdi</td>
      <td>verdi for målt bevegelse, uten angitt fortegvalue for measured deformation, without sign</td>
      <td>Boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>installasjon<wbr />Nivå</td>
      <td>dybdemåleren er installert i og det punkt der setningen måles (z-nivå installasjon) [m] depth of the settlement gauge where settlements are recorded (z-level installation)</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>installasjon<wbr />Tidspunkt</td>
      <td>tidspunktet måleren ble installerttime of installation for the settlement gauge</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>målepunkt</td>
      <td>registrering av referansepunkt for setningsmåling (z-nivå måling). Kan avvike fra installasjonsnivå [m] recording of reference level for settlements (z-level measurements). My deviate from installation level</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>målertype</td>
      <td>type setningsmåler (setningsplate, setningsbolt, slange)type of settlement gauge (settlement plate, bolt, settlement hose)</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeotekniskObservasjon_NADAG</th>
    </tr>
    <tr>
      <td>bore<wbr />Beskrivelse</td>
      <td>forklaring av hva som er utført og/eller observert i denne undersøkelsen<br /><br />a general description of actions performed and/or observed in this investigation</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Azimuth</td>
      <td>vinkelen mellom en referansevektor i et referanseplan og en annen vektor i det samme planet som peker mot noe av interesse</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Helningsgrad</td>
      <td>helning hvor  90 grader er vertikalt , 0 grader er horisontalt</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Lengde</td>
      <td>total lengde av borehullets forløp, tilsvarer dyp ved vertikal boring</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Lengde<wbr />Til<wbr />Berg</td>
      <td>dybde til fjell som ikke er målt men basert på tolkning</td>
      <td>Borlengde<wbr />Til<wbr />Berg<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Kvalitet</td>
      <td>beskriver om dybden til berg er antatt eller påvist med en sikker metode<br /><br /><br />defines the quality of the depth information either assumed or confirmed by a secure method</td>
      <td><a href="#kodeliste-kvalitetborlengdetilberg">Kvalitet<wbr />Borlengde<wbr />Til<wbr />Berg</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Til<wbr />Berg</td>
      <td>dybde til fjell som ikke er målt men basert på tolkning [m]<br /><br /><br />depth to bedrock based on interpretation</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>dybde<wbr />Fra<wbr />Gitt<wbr />Posisjon</td>
      <td>avstanden fra måleutstyret og ned til det punkt på jordoverflaten hvor boring/måling faktisk starter<br /><br />Merknad: Borehullundersøkelsens posisjon er vanligvis angitt med x,y,z-koordinat. Disse verdiene representerer vanligvis et punkt på jordoverflaten. Dybden fra denne gitte posisjon vil da være 0. Hvis boringen derimot er utført fra flåte,  skip eller is, er det viktig at dybdeFraGittPosisjon blir angitt. Denne vil da være avstanden fra måleutstyrets senter (0 dybde) og ned til havbunnen, innsjøbunnen eller elvebunnen hvor sonderingen/boringen faktisk starter fra).<br /><br /><br />distance from the drill or measure equipment down to the vertical level where the borehole/measurement actually begins<br /><br />Note: This is important to specify if the drilling/sounding is performed from e.g. a raft, ship or from ice. The depth will then be the depth from the measuring equipments origin (0 depth) and down to where drilling/sounding actually begins (on the sea surface, bottom of a lake or river, etc.)</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dybde<wbr />Fra<wbr />Vannoverflaten</td>
      <td>den lengden hvor sonderingsutstyret befinner seg i vann</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dybde<wbr />Grunnvannstand</td>
      <td>dybde [m] fra terrengoverflaten til det nivå i grunnen der alle porene i jorden er mettet med vann og poretrykket begynner å stige depth [m] from the terrain surface to the level in the ground where all voids are saturated with water, and where the pore pressure starts to increase</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>ekstern<wbr />Identifikasjon</td>
      <td>Identifikasjon av et objekt, ivaretatt av den ansvarlige levernadør, som kan benyttes av eksterne applikasjoner som referanse til objektet.</td>
      <td>Ekstern<wbr />Identifikasjon<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Id</td>
      <td>lokal identifikator, tildelt av ekstern leverendør.<br />Det er data leverendørens ansvar å sørge for at denne eksterne identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Levering<wbr />Dato</td>
      <td>Når objektet ble levert til database (Nadag)</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Navnerom</td>
      <td>navnerom som identifiserer datakilden/leverandør til objektet</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt  Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>forboret<wbr />Diameter</td>
      <td>diameter [mm] av forboret hull i en borhullundersøkelse diameter (mm)  of a predrilled hole in a borehole investigation</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>forboret<wbr />Lengde</td>
      <td>Lengde[m] av forboret hull i en borhullundersøkelse Length[m] of a predrilled borehole in a borehole investigation</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>forboret<wbr />Start<wbr />Lengde</td>
      <td>startlengde[m] for hvor forboring startet i en borhullundersøkelse start depth[m] where the predrilling in the  borehole investigation started</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>forboring<wbr />Metode</td>
      <td>metode brukt til boring uten registrering av datapre boring method</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høyde</td>
      <td>Høyde for observasjon ved start observasjon [m]</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høyde<wbr />Referanse</td>
      <td>Referansesystem for høydeangivelse, som EPSG-kode.</td>
      <td><a href="#kodeliste-nadag_høyderef">NADAG_<wbr />Høyderef</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>lenke<wbr />Til<wbr />Tileggsinfo</td>
      <td>Lenke til mer informasjon (URL)</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opprettet<wbr />Dato</td>
      <td>Når objektet ble opprettet i database (Nadag)</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
    <tr>
      <td>stopp<wbr />Kode</td>
      <td>tosifret tall som benyttes for å angi årsak til avslutning av borehullundersøkelsecode used to explain the reason for termination of a borehole investigation</td>
      <td><a href="#kodeliste-geotekniskstoppkode">Geoteknisk<wbr />Stoppkode</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>undersøkelse<wbr />Nr</td>
      <td>Nummer på observasjon benyttet i den geotekniske undersøkelsen</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>værforhold<wbr />Ved<wbr />Boring</td>
      <td>beskrivelse av værforhold under utførelsen av borehullundersøkelsen<br /><br />Weather conditions - general description.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeovitenskapeligObservasjon</th>
    </tr>
    <tr>
      <td>observasjon<wbr />Slutt</td>
      <td>sluttdato for observasjon<br /><br /><br />ending date of the observation</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>observasjon<wbr />Start</td>
      <td>startdato for observasjon<br /><br /><br />starting date of the observation</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>observatør</td>
      <td>identifikasjon av operatøren som utfører observasjonen<br /><br /><br />Identification of the operator performing the observation</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opphav</td>
      <td>referanse til opphavsmaterialet, kildematerialet, organisasjons/publiseringskilde<br /><br />Merknad:<br />Kan også beskrive navn på person og årsak til oppdatering<br /><br /><br />reference to copyright, source, organization/publication source<br /><br />Note: May also include name of person and cause of update</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>posisjon</td>
      <td>sted objektet eksisterer på<br /><br /><br />the actual position determined by measuring device</td>
      <td>Punkt</td>
      <td>1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Supertype_Geotekn_obj_pkt</th>
    </tr>
    <tr>
      <td>datafangstdato</td>
      <td>dato når objektet siste gang ble registrert/observert/målt i terrenget<br /><br />Merknad: I mange tilfeller er denne forskjellig fra Oppdateringsdato, da registrerte endringer kan bufres i en kortere eller lengre periode før disse legges inn i databasen.<br />Ved førstegangsregistrering settes Datafangstdato lik førsteDatafangstdato.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>digitaliseringsmålestokk</td>
      <td>kartmålestokk registreringene/ datene er hentet fra/ registrert på<br /><br />Eksempel: 1:50 000 = 50000.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt<br /><br />Merknad: Bør bruke UUID.  se <a href="http://en.wikipedia.org/wiki/UUID">http://en.wikipedia.org/wiki/UUID</a><br />De som ikke benytter UUID må selv sørge for at denne er globalt unik.</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kvalitet</td>
      <td>beskrivelse av kvaliteten på stedfestingen</td>
      <td>Posisjonskvalitet<wbr />NADAG<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- målemetode</td>
      <td>metode for måling i grunnriss (x,y), og høyde (z) når metoden er den samme som ved måling i grunnriss</td>
      <td><a href="#kodeliste-målemetode">Målemetode</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- målemetode<wbr />Høyde</td>
      <td>metode for å måle høyden</td>
      <td><a href="#kodeliste-målemetodehøyde">Målemetode<wbr />Høyde</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet</td>
      <td>punktstandardavviket i grunnriss for punkter samt tverravvik for linjer<br />Merknad:<br />Oppgitt i [cm]</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet<wbr />Høyde</td>
      <td>nøyaktighet for høyden i [cm]</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>dato for siste endring på objektetdataene<br /><br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br /><br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeotekniskObservasjon

**Assosiasjoner**
DeformasjonMåleData – rolle: harSetningObservasjon – kardinalitet: 0..*
DeformasjonOvervåkningData – rolle: harOvervåkningObservasjon – kardinalitet: 0..*

#### KannePrøve

omrørt fysisk prøvemateriale tatt i organiske materialer eller bløte leirer med enkelt håndoperert utstyr<br /><br />disturbed physical soil sample taken from organic material or soft clays with simple hand operated equipment

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeotekniskPrøvetaking</th>
    </tr>
    <tr>
      <td>densitet<wbr />Prøvetaking</td>
      <td>vekt pr. volumenhet [kg/m3] weight by unit of space (kg/m3)</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>miljøteknisk<wbr />Undersøkelse</td>
      <td>beskrivelse og resultater fra miljøteknisk undersøkelse description and results from environmental investigation</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prøvetype</td>
      <td>klassifisering av fysisk prøvemateriale, avhengig av type prøvetaking og jordartclassification of sampled material, depending on type of sampling and soil type</td>
      <td><a href="#kodeliste-prøvetakingtype">Prøvetaking<wbr />Type</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Geotekniskmetode</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeotekniskPrøvetaking

#### GeovitenskapeligUndersøkelse (abstrakt)

geovitenskaplig undersøkelse som utføres innen for et gitt område og tidsperiode og som ofte er knyttet til et prosjekt<br /><br /><br />soil geoscientific investigation of a given area and time period and usually with a connection to a specific project

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>beskrivelse</td>
      <td>beskrivelse av de geovitenskaplige undersøkelsene<br /><br /><br />description of the geoscientific investigations</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>område</td>
      <td>areal som er gjenstand for undersøkelse<br /><br /><br />area coverd by the investigation</td>
      <td>GM_<wbr />Surface</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdragsgiver</td>
      <td>identifikasjon av bestiller (kunde) og dennes organisasjon<br /><br /><br />identifikation of the the customer organisation</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdragstaker</td>
      <td>identifikasjon av utførende organisasjon<br /><br /><br />identification of the the organisation responsible for carrying out the project</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prosjekt<wbr />Navn</td>
      <td>prosjekt navn og/eller nummer<br /><br /><br />name or number of the project - e.g. projectnumber</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>sammensattområde</td>
      <td>areal som er gjenstand for undersøkelse<br /><br /><br />area coverd by the investigation</td>
      <td>GM_<wbr />Multi<wbr />Surface</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>undersøkelse<wbr />Periode<wbr />Fra</td>
      <td>startdato for undersøkelsen<br /><br /><br />starting date of the investigation</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>undersøkelse<wbr />Periode<wbr />Til</td>
      <td>sluttdato for undersøkelsen<br /><br /><br />ending date of the investigation</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Supertype_Geotekn_obj_omr</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt<br /><br />Merknad: Bør bruke UUID.  se <a href="http://en.wikipedia.org/wiki/UUID">http://en.wikipedia.org/wiki/UUID</a><br />De som ikke benytter UUID må selv sørge for at denne er globalt unik.</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>dato for siste endring på objektetdataene<br /><br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br /><br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
Supertype_Geotekn_obj_omr

#### GeovitenskapeligObservasjon (abstrakt)

andre typer observasjoner som ikke er samlet inn via fysiske borehull<br /><br /><br />observations collected by other features, i.e. not borehole.

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>observasjon<wbr />Slutt</td>
      <td>sluttdato for observasjon<br /><br /><br />ending date of the observation</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>observasjon<wbr />Start</td>
      <td>startdato for observasjon<br /><br /><br />starting date of the observation</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>observatør</td>
      <td>identifikasjon av operatøren som utfører observasjonen<br /><br /><br />Identification of the operator performing the observation</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opphav</td>
      <td>referanse til opphavsmaterialet, kildematerialet, organisasjons/publiseringskilde<br /><br />Merknad:<br />Kan også beskrive navn på person og årsak til oppdatering<br /><br /><br />reference to copyright, source, organization/publication source<br /><br />Note: May also include name of person and cause of update</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>posisjon</td>
      <td>sted objektet eksisterer på<br /><br /><br />the actual position determined by measuring device</td>
      <td>Punkt</td>
      <td>1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Supertype_Geotekn_obj_pkt</th>
    </tr>
    <tr>
      <td>datafangstdato</td>
      <td>dato når objektet siste gang ble registrert/observert/målt i terrenget<br /><br />Merknad: I mange tilfeller er denne forskjellig fra Oppdateringsdato, da registrerte endringer kan bufres i en kortere eller lengre periode før disse legges inn i databasen.<br />Ved førstegangsregistrering settes Datafangstdato lik førsteDatafangstdato.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>digitaliseringsmålestokk</td>
      <td>kartmålestokk registreringene/ datene er hentet fra/ registrert på<br /><br />Eksempel: 1:50 000 = 50000.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt<br /><br />Merknad: Bør bruke UUID.  se <a href="http://en.wikipedia.org/wiki/UUID">http://en.wikipedia.org/wiki/UUID</a><br />De som ikke benytter UUID må selv sørge for at denne er globalt unik.</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kvalitet</td>
      <td>beskrivelse av kvaliteten på stedfestingen</td>
      <td>Posisjonskvalitet<wbr />NADAG<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- målemetode</td>
      <td>metode for måling i grunnriss (x,y), og høyde (z) når metoden er den samme som ved måling i grunnriss</td>
      <td><a href="#kodeliste-målemetode">Målemetode</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- målemetode<wbr />Høyde</td>
      <td>metode for å måle høyden</td>
      <td><a href="#kodeliste-målemetodehøyde">Målemetode<wbr />Høyde</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet</td>
      <td>punktstandardavviket i grunnriss for punkter samt tverravvik for linjer<br />Merknad:<br />Oppgitt i [cm]</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet<wbr />Høyde</td>
      <td>nøyaktighet for høyden i [cm]</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>dato for siste endring på objektetdataene<br /><br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br /><br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
Supertype_Geotekn_obj_pkt

#### GeotekniskObservasjon_NADAG (abstrakt)

geografisk punkt hvor det er utført observasjoner geographical location where observations have been carried out

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>bore<wbr />Beskrivelse</td>
      <td>forklaring av hva som er utført og/eller observert i denne undersøkelsen<br /><br />a general description of actions performed and/or observed in this investigation</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Azimuth</td>
      <td>vinkelen mellom en referansevektor i et referanseplan og en annen vektor i det samme planet som peker mot noe av interesse</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Helningsgrad</td>
      <td>helning hvor  90 grader er vertikalt , 0 grader er horisontalt</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Lengde</td>
      <td>total lengde av borehullets forløp, tilsvarer dyp ved vertikal boring</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Lengde<wbr />Til<wbr />Berg</td>
      <td>dybde til fjell som ikke er målt men basert på tolkning</td>
      <td>Borlengde<wbr />Til<wbr />Berg<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Kvalitet</td>
      <td>beskriver om dybden til berg er antatt eller påvist med en sikker metode<br /><br /><br />defines the quality of the depth information either assumed or confirmed by a secure method</td>
      <td><a href="#kodeliste-kvalitetborlengdetilberg">Kvalitet<wbr />Borlengde<wbr />Til<wbr />Berg</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Til<wbr />Berg</td>
      <td>dybde til fjell som ikke er målt men basert på tolkning [m]<br /><br /><br />depth to bedrock based on interpretation</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>dybde<wbr />Fra<wbr />Gitt<wbr />Posisjon</td>
      <td>avstanden fra måleutstyret og ned til det punkt på jordoverflaten hvor boring/måling faktisk starter<br /><br />Merknad: Borehullundersøkelsens posisjon er vanligvis angitt med x,y,z-koordinat. Disse verdiene representerer vanligvis et punkt på jordoverflaten. Dybden fra denne gitte posisjon vil da være 0. Hvis boringen derimot er utført fra flåte,  skip eller is, er det viktig at dybdeFraGittPosisjon blir angitt. Denne vil da være avstanden fra måleutstyrets senter (0 dybde) og ned til havbunnen, innsjøbunnen eller elvebunnen hvor sonderingen/boringen faktisk starter fra).<br /><br /><br />distance from the drill or measure equipment down to the vertical level where the borehole/measurement actually begins<br /><br />Note: This is important to specify if the drilling/sounding is performed from e.g. a raft, ship or from ice. The depth will then be the depth from the measuring equipments origin (0 depth) and down to where drilling/sounding actually begins (on the sea surface, bottom of a lake or river, etc.)</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dybde<wbr />Fra<wbr />Vannoverflaten</td>
      <td>den lengden hvor sonderingsutstyret befinner seg i vann</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dybde<wbr />Grunnvannstand</td>
      <td>dybde [m] fra terrengoverflaten til det nivå i grunnen der alle porene i jorden er mettet med vann og poretrykket begynner å stige depth [m] from the terrain surface to the level in the ground where all voids are saturated with water, and where the pore pressure starts to increase</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>ekstern<wbr />Identifikasjon</td>
      <td>Identifikasjon av et objekt, ivaretatt av den ansvarlige levernadør, som kan benyttes av eksterne applikasjoner som referanse til objektet.</td>
      <td>Ekstern<wbr />Identifikasjon<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Id</td>
      <td>lokal identifikator, tildelt av ekstern leverendør.<br />Det er data leverendørens ansvar å sørge for at denne eksterne identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Levering<wbr />Dato</td>
      <td>Når objektet ble levert til database (Nadag)</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Navnerom</td>
      <td>navnerom som identifiserer datakilden/leverandør til objektet</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt  Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>forboret<wbr />Diameter</td>
      <td>diameter [mm] av forboret hull i en borhullundersøkelse diameter (mm)  of a predrilled hole in a borehole investigation</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>forboret<wbr />Lengde</td>
      <td>Lengde[m] av forboret hull i en borhullundersøkelse Length[m] of a predrilled borehole in a borehole investigation</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>forboret<wbr />Start<wbr />Lengde</td>
      <td>startlengde[m] for hvor forboring startet i en borhullundersøkelse start depth[m] where the predrilling in the  borehole investigation started</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>forboring<wbr />Metode</td>
      <td>metode brukt til boring uten registrering av datapre boring method</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høyde</td>
      <td>Høyde for observasjon ved start observasjon [m]</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høyde<wbr />Referanse</td>
      <td>Referansesystem for høydeangivelse, som EPSG-kode.</td>
      <td><a href="#kodeliste-nadag_høyderef">NADAG_<wbr />Høyderef</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>lenke<wbr />Til<wbr />Tileggsinfo</td>
      <td>Lenke til mer informasjon (URL)</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opprettet<wbr />Dato</td>
      <td>Når objektet ble opprettet i database (Nadag)</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
    <tr>
      <td>stopp<wbr />Kode</td>
      <td>tosifret tall som benyttes for å angi årsak til avslutning av borehullundersøkelsecode used to explain the reason for termination of a borehole investigation</td>
      <td><a href="#kodeliste-geotekniskstoppkode">Geoteknisk<wbr />Stoppkode</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>undersøkelse<wbr />Nr</td>
      <td>Nummer på observasjon benyttet i den geotekniske undersøkelsen</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>værforhold<wbr />Ved<wbr />Boring</td>
      <td>beskrivelse av værforhold under utførelsen av borehullundersøkelsen<br /><br />Weather conditions - general description.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeovitenskapeligObservasjon</th>
    </tr>
    <tr>
      <td>observasjon<wbr />Slutt</td>
      <td>sluttdato for observasjon<br /><br /><br />ending date of the observation</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>observasjon<wbr />Start</td>
      <td>startdato for observasjon<br /><br /><br />starting date of the observation</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>observatør</td>
      <td>identifikasjon av operatøren som utfører observasjonen<br /><br /><br />Identification of the operator performing the observation</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opphav</td>
      <td>referanse til opphavsmaterialet, kildematerialet, organisasjons/publiseringskilde<br /><br />Merknad:<br />Kan også beskrive navn på person og årsak til oppdatering<br /><br /><br />reference to copyright, source, organization/publication source<br /><br />Note: May also include name of person and cause of update</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>posisjon</td>
      <td>sted objektet eksisterer på<br /><br /><br />the actual position determined by measuring device</td>
      <td>Punkt</td>
      <td>1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Supertype_Geotekn_obj_pkt</th>
    </tr>
    <tr>
      <td>datafangstdato</td>
      <td>dato når objektet siste gang ble registrert/observert/målt i terrenget<br /><br />Merknad: I mange tilfeller er denne forskjellig fra Oppdateringsdato, da registrerte endringer kan bufres i en kortere eller lengre periode før disse legges inn i databasen.<br />Ved førstegangsregistrering settes Datafangstdato lik førsteDatafangstdato.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>digitaliseringsmålestokk</td>
      <td>kartmålestokk registreringene/ datene er hentet fra/ registrert på<br /><br />Eksempel: 1:50 000 = 50000.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt<br /><br />Merknad: Bør bruke UUID.  se <a href="http://en.wikipedia.org/wiki/UUID">http://en.wikipedia.org/wiki/UUID</a><br />De som ikke benytter UUID må selv sørge for at denne er globalt unik.</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kvalitet</td>
      <td>beskrivelse av kvaliteten på stedfestingen</td>
      <td>Posisjonskvalitet<wbr />NADAG<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- målemetode</td>
      <td>metode for måling i grunnriss (x,y), og høyde (z) når metoden er den samme som ved måling i grunnriss</td>
      <td><a href="#kodeliste-målemetode">Målemetode</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- målemetode<wbr />Høyde</td>
      <td>metode for å måle høyden</td>
      <td><a href="#kodeliste-målemetodehøyde">Målemetode<wbr />Høyde</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet</td>
      <td>punktstandardavviket i grunnriss for punkter samt tverravvik for linjer<br />Merknad:<br />Oppgitt i [cm]</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet<wbr />Høyde</td>
      <td>nøyaktighet for høyden i [cm]</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>dato for siste endring på objektetdataene<br /><br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br /><br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeovitenskapeligObservasjon

#### Supertype_Geotekn_obj_omr (abstrakt)

abstrakt objekt som bærer en rekke egenskaper som er fagområde-uavhengige og kan benyttes for alle objekttyper<br /><br />Merknad:<br />Spesielt i produktspesifikasjonsarbeid vil en velge egenskaper og av grensningslinjer fra denne klassen.

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt<br /><br />Merknad: Bør bruke UUID.  se <a href="http://en.wikipedia.org/wiki/UUID">http://en.wikipedia.org/wiki/UUID</a><br />De som ikke benytter UUID må selv sørge for at denne er globalt unik.</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>dato for siste endring på objektetdataene<br /><br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br /><br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### GeotekniskObservasjon (abstrakt)

geografisk punkt hvor det er utført målinger  geographical location where measurements have been performed

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeotekniskObservasjon_NADAG</th>
    </tr>
    <tr>
      <td>bore<wbr />Beskrivelse</td>
      <td>forklaring av hva som er utført og/eller observert i denne undersøkelsen<br /><br />a general description of actions performed and/or observed in this investigation</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Azimuth</td>
      <td>vinkelen mellom en referansevektor i et referanseplan og en annen vektor i det samme planet som peker mot noe av interesse</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Helningsgrad</td>
      <td>helning hvor  90 grader er vertikalt , 0 grader er horisontalt</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Lengde</td>
      <td>total lengde av borehullets forløp, tilsvarer dyp ved vertikal boring</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Lengde<wbr />Til<wbr />Berg</td>
      <td>dybde til fjell som ikke er målt men basert på tolkning</td>
      <td>Borlengde<wbr />Til<wbr />Berg<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Kvalitet</td>
      <td>beskriver om dybden til berg er antatt eller påvist med en sikker metode<br /><br /><br />defines the quality of the depth information either assumed or confirmed by a secure method</td>
      <td><a href="#kodeliste-kvalitetborlengdetilberg">Kvalitet<wbr />Borlengde<wbr />Til<wbr />Berg</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Til<wbr />Berg</td>
      <td>dybde til fjell som ikke er målt men basert på tolkning [m]<br /><br /><br />depth to bedrock based on interpretation</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>dybde<wbr />Fra<wbr />Gitt<wbr />Posisjon</td>
      <td>avstanden fra måleutstyret og ned til det punkt på jordoverflaten hvor boring/måling faktisk starter<br /><br />Merknad: Borehullundersøkelsens posisjon er vanligvis angitt med x,y,z-koordinat. Disse verdiene representerer vanligvis et punkt på jordoverflaten. Dybden fra denne gitte posisjon vil da være 0. Hvis boringen derimot er utført fra flåte,  skip eller is, er det viktig at dybdeFraGittPosisjon blir angitt. Denne vil da være avstanden fra måleutstyrets senter (0 dybde) og ned til havbunnen, innsjøbunnen eller elvebunnen hvor sonderingen/boringen faktisk starter fra).<br /><br /><br />distance from the drill or measure equipment down to the vertical level where the borehole/measurement actually begins<br /><br />Note: This is important to specify if the drilling/sounding is performed from e.g. a raft, ship or from ice. The depth will then be the depth from the measuring equipments origin (0 depth) and down to where drilling/sounding actually begins (on the sea surface, bottom of a lake or river, etc.)</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dybde<wbr />Fra<wbr />Vannoverflaten</td>
      <td>den lengden hvor sonderingsutstyret befinner seg i vann</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dybde<wbr />Grunnvannstand</td>
      <td>dybde [m] fra terrengoverflaten til det nivå i grunnen der alle porene i jorden er mettet med vann og poretrykket begynner å stige depth [m] from the terrain surface to the level in the ground where all voids are saturated with water, and where the pore pressure starts to increase</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>ekstern<wbr />Identifikasjon</td>
      <td>Identifikasjon av et objekt, ivaretatt av den ansvarlige levernadør, som kan benyttes av eksterne applikasjoner som referanse til objektet.</td>
      <td>Ekstern<wbr />Identifikasjon<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Id</td>
      <td>lokal identifikator, tildelt av ekstern leverendør.<br />Det er data leverendørens ansvar å sørge for at denne eksterne identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Levering<wbr />Dato</td>
      <td>Når objektet ble levert til database (Nadag)</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Navnerom</td>
      <td>navnerom som identifiserer datakilden/leverandør til objektet</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt  Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>forboret<wbr />Diameter</td>
      <td>diameter [mm] av forboret hull i en borhullundersøkelse diameter (mm)  of a predrilled hole in a borehole investigation</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>forboret<wbr />Lengde</td>
      <td>Lengde[m] av forboret hull i en borhullundersøkelse Length[m] of a predrilled borehole in a borehole investigation</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>forboret<wbr />Start<wbr />Lengde</td>
      <td>startlengde[m] for hvor forboring startet i en borhullundersøkelse start depth[m] where the predrilling in the  borehole investigation started</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>forboring<wbr />Metode</td>
      <td>metode brukt til boring uten registrering av datapre boring method</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høyde</td>
      <td>Høyde for observasjon ved start observasjon [m]</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høyde<wbr />Referanse</td>
      <td>Referansesystem for høydeangivelse, som EPSG-kode.</td>
      <td><a href="#kodeliste-nadag_høyderef">NADAG_<wbr />Høyderef</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>lenke<wbr />Til<wbr />Tileggsinfo</td>
      <td>Lenke til mer informasjon (URL)</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opprettet<wbr />Dato</td>
      <td>Når objektet ble opprettet i database (Nadag)</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
    <tr>
      <td>stopp<wbr />Kode</td>
      <td>tosifret tall som benyttes for å angi årsak til avslutning av borehullundersøkelsecode used to explain the reason for termination of a borehole investigation</td>
      <td><a href="#kodeliste-geotekniskstoppkode">Geoteknisk<wbr />Stoppkode</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>undersøkelse<wbr />Nr</td>
      <td>Nummer på observasjon benyttet i den geotekniske undersøkelsen</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>værforhold<wbr />Ved<wbr />Boring</td>
      <td>beskrivelse av værforhold under utførelsen av borehullundersøkelsen<br /><br />Weather conditions - general description.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra GeovitenskapeligObservasjon</th>
    </tr>
    <tr>
      <td>observasjon<wbr />Slutt</td>
      <td>sluttdato for observasjon<br /><br /><br />ending date of the observation</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>observasjon<wbr />Start</td>
      <td>startdato for observasjon<br /><br /><br />starting date of the observation</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>observatør</td>
      <td>identifikasjon av operatøren som utfører observasjonen<br /><br /><br />Identification of the operator performing the observation</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opphav</td>
      <td>referanse til opphavsmaterialet, kildematerialet, organisasjons/publiseringskilde<br /><br />Merknad:<br />Kan også beskrive navn på person og årsak til oppdatering<br /><br /><br />reference to copyright, source, organization/publication source<br /><br />Note: May also include name of person and cause of update</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>posisjon</td>
      <td>sted objektet eksisterer på<br /><br /><br />the actual position determined by measuring device</td>
      <td>Punkt</td>
      <td>1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Supertype_Geotekn_obj_pkt</th>
    </tr>
    <tr>
      <td>datafangstdato</td>
      <td>dato når objektet siste gang ble registrert/observert/målt i terrenget<br /><br />Merknad: I mange tilfeller er denne forskjellig fra Oppdateringsdato, da registrerte endringer kan bufres i en kortere eller lengre periode før disse legges inn i databasen.<br />Ved førstegangsregistrering settes Datafangstdato lik førsteDatafangstdato.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>digitaliseringsmålestokk</td>
      <td>kartmålestokk registreringene/ datene er hentet fra/ registrert på<br /><br />Eksempel: 1:50 000 = 50000.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt<br /><br />Merknad: Bør bruke UUID.  se <a href="http://en.wikipedia.org/wiki/UUID">http://en.wikipedia.org/wiki/UUID</a><br />De som ikke benytter UUID må selv sørge for at denne er globalt unik.</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kvalitet</td>
      <td>beskrivelse av kvaliteten på stedfestingen</td>
      <td>Posisjonskvalitet<wbr />NADAG<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- målemetode</td>
      <td>metode for måling i grunnriss (x,y), og høyde (z) når metoden er den samme som ved måling i grunnriss</td>
      <td><a href="#kodeliste-målemetode">Målemetode</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- målemetode<wbr />Høyde</td>
      <td>metode for å måle høyden</td>
      <td><a href="#kodeliste-målemetodehøyde">Målemetode<wbr />Høyde</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet</td>
      <td>punktstandardavviket i grunnriss for punkter samt tverravvik for linjer<br />Merknad:<br />Oppgitt i [cm]</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet<wbr />Høyde</td>
      <td>nøyaktighet for høyden i [cm]</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>dato for siste endring på objektetdataene<br /><br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br /><br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
GeotekniskObservasjon_NADAG

**Assosiasjoner**
GeotekniskBorehull – rolle: tilhørerGB – kardinalitet: 0..1

#### GeovitenskapeligUndersøkelseGrense (abstrakt)

avgrensning av et område for en geovitenskapelig undersøkelse<br /><br />boundary of geoscientific investigation

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>grense</td>
      <td>forløp som følger overgang mellom ulike fenomener</td>
      <td>Kurve</td>
      <td>1</td>
    </tr>
  </tbody>
</table>

#### GeovitenskapligBorehullUndersøkelse (abstrakt)

et enkelt fysisk undersøkelsespunkt som inneholder beskrivelsen av borehullforløpet<br /><br />Merknad: Flere undersøkelser kan tilhøre det samme borehullet, men det er undersøkelsen som representerer de enkelte sonderinger / boringer.<br /><br />a pysical borehole which contain a description of the borehole geometry Note: Several investigations can belong to the same borehole, and it is the investigation which contain the geometry along the borehole.

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>bore<wbr />Beskrivelse</td>
      <td>forklaring av hva som er utført og/eller observert i denne undersøkelsen<br /><br /><br />a general description of actions performed and/or observed in this investigation</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>borehull<wbr />Forløp</td>
      <td>detaljert beskrivelse av borhullets geometri, dvs. et en-dimensjonalt referansesystem nedover i senterlinjen av borehullet<br /><br /><br />detailed description of the borehole geometry, i.e. a one-dimensional reference system along the borehole centerline</td>
      <td>Kurve</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Azimuth</td>
      <td>vinkelen mellom en referansevektor i et referanseplan og en annen vektor i det samme planet som peker mot noe av interesse [°]<br /><br /><br />The vector from an observer (origin) to a point of interest is projected perpendicularly onto a reference plane, the angle between the projected vector and the reference vector on the reference plane is called the azimuth</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Helningsgrad</td>
      <td>helning hvor 90 grader er vertikalt, 0 grader er horisontalt [°]<br /><br /><br />the inclination of the borehole<br /><br />Note: 90 degrees represent the vertical inclination and 0 degrees the horizontal</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Lengde</td>
      <td>total lengde av borehullets forløp, tilsvarer dyp ved vertikal boring [m]<br /><br /><br />total length of the investigation in the physical borehole, the same as depth in a vertical borehole</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Lengde<wbr />Til<wbr />Berg</td>
      <td>dybde til fjell som ikke er målt men basert på tolkning<br /><br /><br />depth to bedrock based on interpretation</td>
      <td>Borlengde<wbr />Til<wbr />Berg<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Kvalitet</td>
      <td>beskriver om dybden til berg er antatt eller påvist med en sikker metode<br /><br /><br />defines the quality of the depth information either assumed or confirmed by a secure method</td>
      <td><a href="#kodeliste-kvalitetborlengdetilberg">Kvalitet<wbr />Borlengde<wbr />Til<wbr />Berg</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Til<wbr />Berg</td>
      <td>dybde til fjell som ikke er målt men basert på tolkning [m]<br /><br /><br />depth to bedrock based on interpretation</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>dybde<wbr />Fra<wbr />Gitt<wbr />Posisjon</td>
      <td>avstanden fra måleutstyret og ned til det punkt på jordoverflaten hvor boring/måling faktisk starter [m]<br /><br />Merknad: Borehullundersøkelsens posisjon er vanligvis angitt med x,y,z-koordinat. Disse verdiene representerer vanligvis et punkt på jordoverflaten. Dybden fra denne gitte posisjon vil da være 0. Hvis boringen derimot er utført fra flåte,  skip eller is, er det viktig at dybdeFraGittPosisjon blir angitt. Denne vil da være avstanden fra måleutstyrets senter (0 dybde) og ned til havbunnen, innsjøbunnen eller elvebunnen hvor sonderingen/boringen faktisk starter fra).<br /><br /><br />distance from the drill or measure equipment down to the vertical level where the borehole/measurement actually begins<br /><br />Note: This is important to specify if the drilling/sounding is performed from e.g. a raft, ship or from ice. The depth will then be the depth from the measuring equipments origin (0 depth) and down to where drilling/sounding actually begins (on the sea surface, bottom of a lake or river, etc.)</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dybde<wbr />Fra<wbr />Vannoverflaten</td>
      <td>den lengden hvor sonderingsutstyret befinner seg i vann [m]<br /><br />Merknad: Av spesiell interesse hvis boring er utført fra is eller fra flåte/skip.<br /><br /><br />free water depth at the location of the sounding [m]<br /><br />Note: Of special interest if drilling is performed from raft or ice.</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>lenke<wbr />Til<wbr />Tileggsinfo</td>
      <td>lenke til hvor en finner tilleggsinformasjon om borehullsundersøkelsen<br /><br />Merknad: URL/URI for aktuelt dokument, bilde, video etc.<br /><br /><br />link to extra information about the borehole investigation<br />Note: URL/URI for the particular document, picture, video</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opphav</td>
      <td>referanse til opphavsmaterialet, kildematerialet, organisasjons/publiseringskilde<br /><br />Merknad:<br />Kan også beskrive navn på person og årsak til oppdatering<br /><br /><br />reference to copyright, source, organization/publication source<br /><br />Note: May also include name of person and cause of update</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>posisjon</td>
      <td>objektets utstrekning gitt i x,y,z.<br /><br />Merknad: Den virkelige posisjonen til denne borehullsundersøkelsen.<br /><br /><br />The position of the investigation, determined by its x,y and z.<br /><br />Note: The origin (coordinate system/projection) of the position must be specified.</td>
      <td>Punkt</td>
      <td>1</td>
    </tr>
    <tr>
      <td>undersøkelse<wbr />Slutt</td>
      <td>tidspunkt for stopp av undersøkelsen<br /><br />end time/date for the investigation</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>undersøkelse<wbr />Start</td>
      <td>tidspunkt for start av undersøkelsen<br /><br />start time/date for the investigation</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>værforhold<wbr />Ved<wbr />Boring</td>
      <td>beskrivelse av værforhold under utførelsen av borehullundersøkelsen<br /><br />Weather conditions - general description.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Supertype_Geotekn_obj_pkt</th>
    </tr>
    <tr>
      <td>datafangstdato</td>
      <td>dato når objektet siste gang ble registrert/observert/målt i terrenget<br /><br />Merknad: I mange tilfeller er denne forskjellig fra Oppdateringsdato, da registrerte endringer kan bufres i en kortere eller lengre periode før disse legges inn i databasen.<br />Ved førstegangsregistrering settes Datafangstdato lik førsteDatafangstdato.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>digitaliseringsmålestokk</td>
      <td>kartmålestokk registreringene/ datene er hentet fra/ registrert på<br /><br />Eksempel: 1:50 000 = 50000.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt<br /><br />Merknad: Bør bruke UUID.  se <a href="http://en.wikipedia.org/wiki/UUID">http://en.wikipedia.org/wiki/UUID</a><br />De som ikke benytter UUID må selv sørge for at denne er globalt unik.</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kvalitet</td>
      <td>beskrivelse av kvaliteten på stedfestingen</td>
      <td>Posisjonskvalitet<wbr />NADAG<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- målemetode</td>
      <td>metode for måling i grunnriss (x,y), og høyde (z) når metoden er den samme som ved måling i grunnriss</td>
      <td><a href="#kodeliste-målemetode">Målemetode</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- målemetode<wbr />Høyde</td>
      <td>metode for å måle høyden</td>
      <td><a href="#kodeliste-målemetodehøyde">Målemetode<wbr />Høyde</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet</td>
      <td>punktstandardavviket i grunnriss for punkter samt tverravvik for linjer<br />Merknad:<br />Oppgitt i [cm]</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet<wbr />Høyde</td>
      <td>nøyaktighet for høyden i [cm]</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>dato for siste endring på objektetdataene<br /><br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br /><br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
Supertype_Geotekn_obj_pkt

#### Geotekniskmetode (abstrakt)

Abstrakt objekttype for å samle felles-egenskaper for en del geotekniske prøver.

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### Supertype_Geotekn_obj_pkt (abstrakt)

abstrakt objekt som bærer en rekke egenskaper som er fagområde-uavhengige og kan benyttes for alle objekttyper<br /><br />Merknad:<br />Spesielt i produktspesifikasjonsarbeid vil en velge egenskaper og av grensningslinjer fra denne klassen.

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>datafangstdato</td>
      <td>dato når objektet siste gang ble registrert/observert/målt i terrenget<br /><br />Merknad: I mange tilfeller er denne forskjellig fra Oppdateringsdato, da registrerte endringer kan bufres i en kortere eller lengre periode før disse legges inn i databasen.<br />Ved førstegangsregistrering settes Datafangstdato lik førsteDatafangstdato.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>digitaliseringsmålestokk</td>
      <td>kartmålestokk registreringene/ datene er hentet fra/ registrert på<br /><br />Eksempel: 1:50 000 = 50000.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt<br /><br />Merknad: Bør bruke UUID.  se <a href="http://en.wikipedia.org/wiki/UUID">http://en.wikipedia.org/wiki/UUID</a><br />De som ikke benytter UUID må selv sørge for at denne er globalt unik.</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kvalitet</td>
      <td>beskrivelse av kvaliteten på stedfestingen</td>
      <td>Posisjonskvalitet<wbr />NADAG<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- målemetode</td>
      <td>metode for måling i grunnriss (x,y), og høyde (z) når metoden er den samme som ved måling i grunnriss</td>
      <td><a href="#kodeliste-målemetode">Målemetode</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- målemetode<wbr />Høyde</td>
      <td>metode for å måle høyden</td>
      <td><a href="#kodeliste-målemetodehøyde">Målemetode<wbr />Høyde</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet</td>
      <td>punktstandardavviket i grunnriss for punkter samt tverravvik for linjer<br />Merknad:<br />Oppgitt i [cm]</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet<wbr />Høyde</td>
      <td>nøyaktighet for høyden i [cm]</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>dato for siste endring på objektetdataene<br /><br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br /><br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### GeotekniskSondering (abstrakt)

metode som brukes i en grunnundersøkelse for å måle penetrasjonsmotstanden i de forskjellige jordlag method used in a ground investigation to measure the penetration resistance of various soil layers

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>torv<wbr />Tykkelse</td>
      <td>tykkelse på torvlag i meter [m] thickness of peat in meter</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Geotekniskmetode</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
Geotekniskmetode

#### GeovitenskapligBorehull (abstrakt)

område representert ved et punkt hvor det skal foretas en eller flere borehullundersøkelser - også kalt logisk borehull i motsetning til borhullundersøkelse som representerer hvert fysiske borehull<br /><br />Merknad: Det logiske borehullet har en posisjon som representerer de fysiske borhullundersøkelsene foretatt i området<br /><br /><br />borehole consists of one or more physical borehole investigations. The borehole has a position, representing a collection of borehole investigations. The position of the borehole is often given the same position as one of the asscoated borehole investigations. The associated borehole investigations should be in a reasonable short distance (e.g. 0,5 m) from the position of the borehole.

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>antall<wbr />Borehull<wbr />Undersøkelser</td>
      <td>antall borehullsundersøkeelser i borehullets område<br /><br />Merknad: Borhullet er et logisk borhull hvor det innen et lite område er foretatt flere fysiske borhullsundersøkelser som tilhører det samme borehull.<br /><br /><br />Number of boreholeInvestigations (virtual boreholes) performed at the location of the borehole<br /><br />Note: A virtual borehole is a fictitious feature for all boreholes/soundings performed within an reasonable small area (e.g.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>beskrivelse</td>
      <td>forklaring til objektet og undersøkelser utført på lokaliteten<br /><br /><br />a short description of the investigations at the location of the borehole</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Lengde<wbr />Til<wbr />Berg</td>
      <td>dybde til berg som ikke er målt men basert på tolkning<br /><br /><br />depth to bedrock based on interpretation</td>
      <td>Borlengde<wbr />Til<wbr />Berg<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Kvalitet</td>
      <td>beskriver om dybden til berg er antatt eller påvist med en sikker metode<br /><br /><br />defines the quality of the depth information either assumed or confirmed by a secure method</td>
      <td><a href="#kodeliste-kvalitetborlengdetilberg">Kvalitet<wbr />Borlengde<wbr />Til<wbr />Berg</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Til<wbr />Berg</td>
      <td>dybde til fjell som ikke er målt men basert på tolkning [m]<br /><br /><br />depth to bedrock based on interpretation</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>gjennomboret<wbr />Medium</td>
      <td>material som er gjennomboret<br /><br />Merknad: spesifisert ved å bruke kodeliste GjennomboretMedium.<br /><br /><br />material penetrated by the borehole<br /><br />Note: Specified by using codes from codelist: GjennomboretMedium</td>
      <td><a href="#kodeliste-gjennomboretmedium">Gjennomboret<wbr />Medium</a><br />(kodeliste)</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>posisjon</td>
      <td>sted objektet eksisterer på bestemt av måleutstyr<br /><br /><br />the actual position of the object determined by a measuring device</td>
      <td>Punkt</td>
      <td>1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Supertype_Geotekn_obj_pkt</th>
    </tr>
    <tr>
      <td>datafangstdato</td>
      <td>dato når objektet siste gang ble registrert/observert/målt i terrenget<br /><br />Merknad: I mange tilfeller er denne forskjellig fra Oppdateringsdato, da registrerte endringer kan bufres i en kortere eller lengre periode før disse legges inn i databasen.<br />Ved førstegangsregistrering settes Datafangstdato lik førsteDatafangstdato.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>digitaliseringsmålestokk</td>
      <td>kartmålestokk registreringene/ datene er hentet fra/ registrert på<br /><br />Eksempel: 1:50 000 = 50000.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt<br /><br />Merknad: Bør bruke UUID.  se <a href="http://en.wikipedia.org/wiki/UUID">http://en.wikipedia.org/wiki/UUID</a><br />De som ikke benytter UUID må selv sørge for at denne er globalt unik.</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kvalitet</td>
      <td>beskrivelse av kvaliteten på stedfestingen</td>
      <td>Posisjonskvalitet<wbr />NADAG<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- målemetode</td>
      <td>metode for måling i grunnriss (x,y), og høyde (z) når metoden er den samme som ved måling i grunnriss</td>
      <td><a href="#kodeliste-målemetode">Målemetode</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- målemetode<wbr />Høyde</td>
      <td>metode for å måle høyden</td>
      <td><a href="#kodeliste-målemetodehøyde">Målemetode<wbr />Høyde</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet</td>
      <td>punktstandardavviket i grunnriss for punkter samt tverravvik for linjer<br />Merknad:<br />Oppgitt i [cm]</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet<wbr />Høyde</td>
      <td>nøyaktighet for høyden i [cm]</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>dato for siste endring på objektetdataene<br /><br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br /><br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
Supertype_Geotekn_obj_pkt

#### GeotekniskPrøvetaking (abstrakt)

innsamling av fysisk prøvemateriale som inndeles i prøvedeler hvor det for hver prøvedel kan utføres ett eller flere geotekniske laboratorieforsøk sampling of physical material separated into sample parts, where one or several laboratory tests can be carried out on each part

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>densitet<wbr />Prøvetaking</td>
      <td>vekt pr. volumenhet [kg/m3] weight by unit of space (kg/m3)</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>miljøteknisk<wbr />Undersøkelse</td>
      <td>beskrivelse og resultater fra miljøteknisk undersøkelse description and results from environmental investigation</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prøvetype</td>
      <td>klassifisering av fysisk prøvemateriale, avhengig av type prøvetaking og jordartclassification of sampled material, depending on type of sampling and soil type</td>
      <td><a href="#kodeliste-prøvetakingtype">Prøvetaking<wbr />Type</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Geotekniskmetode</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
Geotekniskmetode

#### GeotekniskInsituTest (abstrakt)

metode som brukes i en geoteknisk borhullundersøkelse for å observere og måle egenskaper til de forskjellige jordlag method used in a geotechnical borehole investigation to observe and measure properties of the different soil layers

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>insitu<wbr />Test<wbr />Slutt<wbr />Tidspunkt</td>
      <td>tidspunkt for stopp av in situ prøvningenstop time for in situ testing</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>insitu<wbr />Test<wbr />Start<wbr />Tidspunkt</td>
      <td>tidspunkt for start av in situ prøvningenstart time for in situ testing</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m] distance measured from the top of  the curve describing the borehole geometry</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Geotekniskmetode</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
Geotekniskmetode

### Kodelister

#### <a id="kodeliste-nedpressingskapasitet"></a>«CodeList» NedpressingsKapasitet

**Definisjon:** oversikt over lastkapasiteter for vanlige trykksonder i CPT/CPTU &lt;engelsk&gt;overview of load capacity for common CPT/CPTU probes&lt;/engelsk&gt;

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>false</td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>10 kN</td>
      <td>trykksonde med lastkapasitet 1 tonn &lt;engelsk&gt;probe with vertical load capacity 1 ton&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>100 kN</td>
      <td>trykksonde med lastkapasitet 10 tonn &lt;engelsk&gt;probe with vertical load capacity 10 tons&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>50 kN</td>
      <td>trykksonde med lastkapasitet 5 tonn &lt;engelsk&gt;probe with vertical load capacity 5 tons&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-sondekvalitetsklasse"></a>«CodeList» SondeKvalitetsKlasse

**Definisjon:** oversikt over aktuelle kvalitetsklasser (Anvendelsesklasser) for CPT/CPTU&lt;engelsk&gt;overview of possible Application classes for CPT/CPTU&lt;/engelsk&gt;

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>false</td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Klasse 1</td>
      <td>anvendelsesklasse 1 for CPTU med høyeste krav til målenøyaktighet&lt;engelsk&gt;application Class 1 for CPTU with the highest accuracy&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Klasse 2</td>
      <td>anvendelsesklasse 2 for CPT/CPTU &lt;engelsk&gt;application Class 2 for CPT/CPTU&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Klasse 3</td>
      <td>anvendelsesklasse 3 for CPT/CPTU &lt;engelsk&gt;application Class 3 for CPT/CPTU&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Klasse 4</td>
      <td>anvendelsesklasse 4 for CPT med laveste krav til målenøyaktighet&lt;engelsk&gt;application Class 4 for CPT with the lowest accuracy.&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-akvifertype"></a>«CodeList» AkviferType

**Definisjon:** oversikt over mulige akvifertyper for grunnvannsmålinger&lt;engelsk&gt;overview of possible aquifer types for ground water measurements&lt;/engelsk&gt;

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>false</td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Artesisk</td>
      <td>grunnvannsmagasin med artesisk trykk (poreovertrykk)&lt;engelsk&gt;aquifer with artesian pressure (excess pore pressure)&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Ikke angitt</td>
      <td>informasjon mangler &lt;engelsk&gt;not specified&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Lukket</td>
      <td>lukket (avskjermet) grunnvannsmagasin&lt;engelsk&gt;closed (protected) aquifer&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Utett</td>
      <td>utett (drenert) grunnvannsmagasin&lt;engelsk&gt;drained aquifer&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Åpen</td>
      <td>åpent grunnvannsmagasin&lt;engelsk&gt;open aquifer&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-kvalitetborlengdetilberg"></a>«CodeList» KvalitetBorlengdeTilBerg

**Definisjon:** beskriver om borlengde til berg er antatt eller påvist med en sikker metode

&lt;engelsk&gt;
defines the quality of the depth information either assumed or confirmed by a secure method
&lt;/engelsk&gt;

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>false</td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>antatt</td>
      <td>usikker angivelse av dybde til berg

&lt;engelsk&gt;
uncertain depth to rock
&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>påvist</td>
      <td>sikker angivelse av dybde til berg

&lt;engelsk&gt;
confirmed depth to rock
&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-hovedlagklassifisering"></a>«CodeList» HovedLagKlassifisering

**Definisjon:** oversikt over lagdeling og jordart for klassifisering og identifisering av grunnforhold&lt;engelsk&gt;overview of stratification and soil type for classification and identification of ground conditions&lt;/engelsk&gt;

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>False</td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>AnnetOrganiskMateriale</td>
      <td>annet organisk materiale&lt;engelsk&gt;other organic materials&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>AntattForurensning</td>
      <td>antatt forurenset materiale&lt;engelsk&gt;assumed contaminated material&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Berg</td>
      <td>berg&lt;engelsk&gt;rock&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>BergEllerBlokk</td>
      <td>Berg eller blokk&lt;engelsk&gt;Rock or boulders&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Blokk</td>
      <td>blokk (fraksjoner større enn 200 mm)&lt;engelsk&gt;boulders (fractions &gt; 200 mm&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>BlokkigOgSteinigMorene</td>
      <td>Blokkig og steinig morene &lt;engelsk&gt;Boulder and Cobble till &lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>DelvisFibrigTorv</td>
      <td>Delvis fibrig torv. Gjenkjennelig plantestruktur, ingen styrke i planterestene&lt;engelsk&gt;Pseudo-fibrous peat&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Dy</td>
      <td>dy (Dy består av vannavsatte plante- og dyrerester og er en strukturløs masse)&lt;engelsk&gt;organic material consisting of plant and animal debris sedimented in water. The material is not showing a special structure&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>FibrigTorv</td>
      <td>Fibrig torv. Fibrig struktur, lett gjenkjennelig plantestruktur, viser noe styrke,&lt;engelsk&gt; Fibrous peat&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>ForvitretTorv</td>
      <td>forvitret torv (Torv er mer eller mindre omvandlede planterester, klassifiseres etter von Post skala)&lt;engelsk&gt;weathered peat (Peat is more or less transformed plant debris and is classified according to the von Post scale)&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Friksjonsjord</td>
      <td>friksjonsjord&lt;engelsk&gt;non-cohesive soil &lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Fyllmasse</td>
      <td>fyllmasse&lt;engelsk&gt;fill mass&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Grus</td>
      <td>grus (fraksjoner mellom 2,0 og 63 mm)&lt;engelsk&gt;gravel (fractions between 2,0 and 63 mm&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>GrusigMorene</td>
      <td>Grussig morene&lt;engelsk&gt;Gravel till&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Gytje</td>
      <td>gytje (Gytje består av vannavsatte plante- og dyrerester og viser vanligvis organisk struktur)&lt;engelsk&gt;organic material consisting of plant and animal debris. The material usually shows a special structure&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>GytjeOgLeire</td>
      <td>leirblandet gytje (organisk materiale )&lt;engelsk&gt;organic material consisting of plant, animal debris and clay.&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Humus</td>
      <td>humus (Humus er en fellesbetegnelse på organisk materiale i jordarter)&lt;engelsk&gt;common denotation of organic matter in soils&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Jord</td>
      <td>Jord&lt;engelsk&gt;soil&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Kohesjonsjord</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Kull</td>
      <td>kull&lt;engelsk&gt;coal&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Kvikkleire</td>
      <td>kvikkleire (omrørt skjærfasthet &lt; 0,5 kPa)&lt;engelsk&gt;quick clay (remoulded shear strength &lt; 0,5 kPa)&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Leire</td>
      <td>leire (materiale med mer enn 30 % i leirfraksjonen &lt; 2 µm)&lt;engelsk&gt;clay (material with more than 30 % in the clay fraction &lt; 2 µm)&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>LeirigMorene</td>
      <td>Leirig morene&lt;engelsk&gt;Clay till&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Matjord</td>
      <td>matjord &lt;engelsk&gt;humus&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Morene</td>
      <td>morene&lt;engelsk&gt;glacial deposit&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>OppsprukketBerg</td>
      <td>oppsprukket berg&lt;engelsk&gt;jointed rock&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Planterester</td>
      <td>planterester&lt;engelsk&gt;plant remnants&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Sand</td>
      <td>Sand (fraksjoner mellom 0,063 og 2,0 mm)&lt;engelsk&gt;sand (fractions between  0,063 and 2,0 mm&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>SandigMorene</td>
      <td>Sandig morene&lt;engelsk&gt;Sand till&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Silt</td>
      <td>silt (fraksjoner mellom 0,002 og 0,063 mm)&lt;engelsk&gt;silt (fractions between 0,002 and 0,063 mm&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>SiltigMorene</td>
      <td>Siltig morene&lt;engelsk&gt;Silt till&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Skjell</td>
      <td>Skjell&lt;engelsk&gt;Shells&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Skjellgrus</td>
      <td>skjellgrus&lt;engelsk&gt;coquina&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Skjellsand</td>
      <td>skjellsand&lt;engelsk&gt;shellsand&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Stein</td>
      <td>Stein&lt;engelsk&gt;Cobbles&lt;/engelsk&gt;
stein (fraksjoner mellom 63 og 200 mm)&lt;engelsk&gt;cobbles (fractions between 63 and 200 mm&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>SteinigMorene</td>
      <td>Steinig morene&lt;engelsk&gt;Cobble till&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>SulfidholdigJord</td>
      <td>suldidholdig sand&lt;engelsk&gt;sulphide sand&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Torv</td>
      <td>torv&lt;engelsk&gt;peat&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>TørrskorpeLeire</td>
      <td>tørrskorpe leire&lt;engelsk&gt;crusty clay&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>UkjentMateriale</td>
      <td>Ukjent materiale &lt;engelsk&gt;Unknown material&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>UspesifisertMateriale</td>
      <td>uspesifisert materiale&lt;engelsk&gt;unspecified material&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-nadag_høyderef"></a>«CodeList» NADAG_Høyderef

**Definisjon:** Brukte høydereferansesystemer i NADAG for egenskapen Høyde. EPSG-koder benyttes.

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>false</td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>NN2000</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>NN54</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Ukjent høydereferanse</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-klassifiseringsmetode"></a>«CodeList» KlassifiseringsMetode

**Definisjon:** oversikt over klassifiseringsmetoder for bestemmelse av grunnforhold&lt;engelsk&gt;overview of classification methods for determination of ground conditions&lt;/engelsk&gt;

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>BeregnetFraTerrengoverflaten</td>
      <td>beregnet størrelse fra terrengoverflaten&lt;engelsk&gt;calculated from the terrain surface&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Observasjon</td>
      <td>tolket fra observasjon&lt;engelsk&gt;interpreted from observation&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>TolketBergBoring</td>
      <td>tolket fra boring i berg&lt;engelsk&gt;interpreted from drilling in rock&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>TolketBergBoring3Meter</td>
      <td>tolket fra boring 3 m inn i berg&lt;engelsk&gt;interpreted from boring 3 m into rock&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>TolketFeltsondering</td>
      <td>tolket fra sondering i felt&lt;engelsk&gt;interpreted from sounding in the field&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>TolketLab</td>
      <td>tolket fra prøving i laboratoriet&lt;engelsk&gt;interpreted from testing in the laboratory&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>TolketPrøvetak</td>
      <td>tolket fra prøvetaking i felt&lt;engelsk&gt;interpreted from sampling in the field&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>TolketTegning</td>
      <td>tolket fra tegning&lt;engelsk&gt;interpreted from drawing&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Uspesifisert</td>
      <td>uspesifisert tolkningskilde&lt;engelsk&gt;unspecified source of interpretation&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-nadag_dokumenttype"></a>«CodeList» NADAG_DokumentType

**Definisjon:** Typer av dokument brukt i NADAG forvaltningsløsning.

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>false</td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Andre vedlegg til borehull</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Bilde</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Bilde borehullsprofil</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Bilde koblet til digitalisert DWG tegning</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Digitalisert DWG tegning</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Geoteknisk rapport</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Labrapport</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Modell</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Opptegningssymbol</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Plantegning</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Profiltegning</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Rådatafil</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Tegning</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Uspesifisert dokumenttype</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Vurderingsrapport</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-vannprøvekilde"></a>«CodeList» VannPrøveKilde

**Definisjon:** angir kilden til vannprøve&lt;engelsk&gt;define the source of the water sample&lt;/engelsk&gt;

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>false</td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Grunnvann</td>
      <td>grunnvann &lt;engelsk&gt;ground water&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Overflatevann</td>
      <td>overflatevann&lt;engelsk&gt;surface water&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Porevann</td>
      <td>porevann &lt;engelsk&gt;pore water&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Sigevann</td>
      <td>sigevann &lt;engelsk&gt;seepage water &lt;/engelsk&gt;</td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-målemetode"></a>«CodeList» Målemetode

**Definisjon:** metode som ligger til grunn for registrering av posisjon


-- Definition - -
method on which registration of position is based

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="http://skjema.geonorge.no/legg_inn_riktig_url">http://skjema.geonorge.no/legg_inn_riktig_url</a></td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Aerotriangulert</td>
      <td>(Pkt. beregnet v/ aerotriangulering)

-- Definition --
Point calculated by aerotriangulation</td>
      <td></td>
    </tr>
    <tr>
      <td>Analytisk plotter</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Annet  (denne har ingen mening, bør fjernes?)</td>
      <td>Annet</td>
      <td></td>
    </tr>
    <tr>
      <td>Annet (spesifiseres i filhode) ( bør vel fjernes, blir borte ved overføring mellom systemer)</td>
      <td>Annet (spesifiseres i filhode)</td>
      <td></td>
    </tr>
    <tr>
      <td>Autograf - vanlig registrering</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Beregnet</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Dig. på skjerm fra scannet samkopi</td>
      <td>(Raster)</td>
      <td></td>
    </tr>
    <tr>
      <td>Digitalisert fra flybilde - monodigitalisert fra film</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Digitalisert fra flybilde - monodigitalisert fra fotokopi</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Digitalisert fra krokering på kart</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Digitalisert fra ortofoto</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Digitalisert fra ortofoto - film</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Digitalisert fra ortofoto - fotokopi</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Digitalisert på dig.bord fra blyantoriginal</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Digitalisert på dig.bord fra ortofoto/flybilde</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Digitalisert på dig.bord fra papirkopi</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Digitalisert på dig.bord fra rissefolie</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Digitalisert på dig.bord fra strek-kart</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Digitalisert på dig.bord fra transparent film - god kvalitet</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Digitalisert på dig.bord fra transparent film - mindre god kvalitet</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Digitalisert på skjerm fra satellittbilde</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Digitalt stereoinstrument</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Direkte innlagt på skjerm</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Fastsatt punkt</td>
      <td>punkt fastsatt ut fra et grunnlag f.eks ved partenes enighet ved oppmålingsforretning.</td>
      <td></td>
    </tr>
    <tr>
      <td>Fastsatt ved dom eller kongelig resolusjon</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Flybåren laserscanner</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Frihåndstegning</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Generalisert</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Generert i terrengmodell</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Generert sentralpunkt</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Generert sirkelgeometri</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Genererte data (interpolasjon)</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>GPS Fasemåling RTK</td>
      <td>(Realtids kinematisk måling). Tidligere GPS kinematisk (Real time kinematic)

-- Definition --
(Real time kinematic measurement). Previous GPS kinematic (Real time kinematic)</td>
      <td></td>
    </tr>
    <tr>
      <td>GPS Fasemåling, andre metoder</td>
      <td>(utenom RTK). Tidligere GPS-Absolutt, fase

-- Definition --
(not including RTK). Previous Absolute GPS, phase</td>
      <td></td>
    </tr>
    <tr>
      <td>GPS Fasemåling, float-løsning</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>GPS Fasemåling, statisk måling</td>
      <td>Tidligere GPS, Differensiell

-- Definition --
Previous GPS, differential</td>
      <td></td>
    </tr>
    <tr>
      <td>GPS Kodemåling, enkeltmålinger</td>
      <td>Tidligere GPS, Absolutt, pseudorange

-- Definition --
Previous GPS, absolute, pseudorange</td>
      <td></td>
    </tr>
    <tr>
      <td>GPS Kodemåling, relative målinger</td>
      <td>Tidligere GPS-Differensiell, pseudorange

-- Definition --
Previous GPS differential, pseudorange</td>
      <td></td>
    </tr>
    <tr>
      <td>Kombinasjon av GPS/Treghet</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Koordinater hentet fra GAB</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Koordinater hentet fra JREG</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Målt med målehjul</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Målt med stigningsmåler</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Målt med stikkstang</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Målt med waterstang</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Ortogonalmetoden</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Sammenknytningspunkt/randpunkt</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Scannet fra blyantoriginal</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Scannet fra kart</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Scannet fra papirkopi</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Scannet fra rissefolie</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Scannet fra transparent folie - god kvalitet</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Scannet fra transparent folie - mindre god kvalitet</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Spesielle metoder</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Stereoinstrument</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Tatt fra plan</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Teodolitt med elektronisk avstandsmåler</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Teodolitt med målebånd</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Terrengmålt</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Totalstasjon</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Treghetsstedfesting</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Ukjent målemetode</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Utmål</td>
      <td>Punkt beregnet på bakgrunn av andre punkter, slik som to avstander eller avstand + retning

-- Definition --
Point calculated on the basis of other items, such as two distances or distance + direction.</td>
      <td></td>
    </tr>
    <tr>
      <td>Vektet middel</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-målemetodehøyde"></a>«CodeList» MålemetodeHøyde

**Definisjon:** metode for å måle objekttypens høydeverdi

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="http://skjema.geonorge.no/legg_inn_riktig_url">http://skjema.geonorge.no/legg_inn_riktig_url</a></td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Aerotriangulert</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Analytisk plotter</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Annet</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Annet (spesifiseres i filhode)</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Autograf - vanlig registrering</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Beregnet (?)</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Digitalt stereoinstrument</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Fastsatt ved dom eller kongelig resolusjon</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Flybåren laserscanning</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Generalisert</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Generert i terrengmodell</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Generert sirkelgeometri</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Genererte data (interpolasjon)</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>GPS Fasemåling RTK</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>GPS Fasemåling, andre metoder</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>GPS Fasemåling, statisk måling.</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>GPS Kodemåling, enkeltpunktbestemmelser</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>GPS Kodemåling, relative målinger.</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Kombinasjon av GPS/Treghet</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Koordinater hentet fra GAB</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Koordinater hentet fra JREG (?)</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Målt med stigningsmåler</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Nivellement</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Ortogonalmetoden</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Sammenknytningspunkt/randpunkt</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Spesielle metoder</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Stereoinstrument</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Tatt fra plan</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Teodolitt med elektronisk avstandsmåler</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Teodolitt med målebånd</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Terrengmålt</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Totalstasjon</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Treghetsstedfesting</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Ukjent målemetode</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Vektet middel</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-geotekniskmetodekode"></a>«CodeList» GeotekniskMetodeKode

**Definisjon:** Kode for metoder benyttet ved geotekniske borehullundersøkelser

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>false</td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Bergkontrollboring</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Blokkprøve</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Dilatometertest</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Dreiesondering manuell</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Dreiesondering maskinell</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Dreiesondering uspesifisert</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Dreietrykksondering</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Dynamisk sondering uspesifisert</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Elektrisk sondering</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Enkel sondering</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Gassmåling</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Gassprøve</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Graveprøve</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Grunnvannsmåling</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Hejarsondering A</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Hejarsondering B</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>HK sondering</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Hydraulisk test</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Ikke angitt</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Jord-berg sondering 1</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Jord-berg sondering 2</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Jord-berg sondering 3</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Kanneprøve</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Kjerneboring</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Kjerneprøve</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Kombinasjonssondering uspesifisert</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Kombisondering</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Miljøundersøkelse</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Naverprøve</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Platebelastning</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Poretrykksmåling</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Prøve uspesifisert</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Prøveserie uspesifisert</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Ramprøve</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Ramsondering</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Ramsondering A</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Ramsondering B</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Sedimentprøve</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Skovlprøve</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Slagsondering</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>SPT</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Statisk sondering uspesifisert</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Stempelprøve</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Stikksondering</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Totalsondering Norge</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Totalsondering Sverige</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Trykksondering (CPT, CPTU)</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Vannprøve</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Vektsondering manuell</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Vektsondering maskinell</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Vingeboring</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-geotekniskstoppkode"></a>«CodeList» GeotekniskStoppkode

**Definisjon:** oversikt over koder for stopp av boring ved utførelse av en grunnundersøkelse &lt;engelsk&gt;overview of codes for termination of boring in a ground investigation&lt;/engelsk&gt;

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>false</td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>AntattBerg</td>
      <td>kode for avslutning av boring i antatt berg &lt;engelsk&gt;code for termination of boring in presumed rock&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>AntattSteinBlokk</td>
      <td>kode for avslutning av boring i antatt stein eller blokk &lt;engelsk&gt;code for termination of boring in presumed stone or block&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>BruddBorstangSpiss</td>
      <td>kode for avslutning av boring ved brudd i borstang eller borspiss &lt;engelsk&gt;code for termination of boring due to failure of drill rod or drill bit&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>DybdeIBergOppnådd</td>
      <td>kode for avslutning av boring ved oppnådd boredybde i berg &lt;engelsk&gt;code for termination of boring after assumed depth in rock&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>DybdeIFjellMerEnn3Meter</td>
      <td>kode for avslutning av boring ved oppnådd boredybde i berg større enn 3 m &lt;engelsk&gt;code for termination of boring after assumed depth in rock greater than 3 m&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>DybdeIFjellMerEnn3MeterMedAnalyse</td>
      <td>kode for avslutning av boring ved oppnådd boredybde i berg større enn 3 m og borestøv har blitt analysert &lt;engelsk&gt;code for termination of boring after assumed depth in rock greater than 3 m and the drill cuttings have been analysed&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>KjerneBoringMerEnn3Meter</td>
      <td>Det har blitt tatt ut en kjerneprøve på minimum 3 meter&lt;engelsk&gt; core drilling min 3 meter&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>MaterialEllerMaskinFeil</td>
      <td>kode for avslutning av boring ved feil på borustyr &lt;engelsk&gt;code for termination of boring due to equipment errors&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>SonderingAvbrutt</td>
      <td>kode for avslutning av boring ved avbrutt sondering &lt;engelsk&gt;code for termination of boring due to interrupted sounding&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>SonderingAvbruttFastGrunn</td>
      <td>kode for avslutning av boring i fast grunn &lt;engelsk&gt;code for termination of boring in firm ground&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>SonderingAvsluttetUtenStopp</td>
      <td>kode for avslutning av sondering uten stopp &lt;engelsk&gt;code for termination of sounding without stop&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>SteinBlokkFjell</td>
      <td>kode for avslutning av boring i stein, blokk eller berg &lt;engelsk&gt;code for termination of boring in presumed stone, block or rock&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Uspesifisert</td>
      <td>kode for avslutning av boring ved uspesifisert årsak &lt;engelsk&gt;code for termination of boring due to unspecified reasons&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-representasjonkvalitet"></a>«CodeList» RepresentasjonKvalitet

**Definisjon:** Angir hva avgrensningen/polygonen for en geoteknisk undersøkelse fysisk representerer.

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>false</td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Polygon for GU med kun et enkelt borehull (100x100m)</td>
      <td>Polygon for GU med kun et enkelt borehull (100x100m).</td>
      <td></td>
    </tr>
    <tr>
      <td>Polygon hentet  fra borehull i GU, min og  maks koordinater.</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Polygon som avgrenser borehull i GU.</td>
      <td>Avgrensning av en geoteknisk undersøkelse som i hovedsak avgrenser inngående borehull.</td>
      <td></td>
    </tr>
    <tr>
      <td>Polygon som representerer prosjektområde.</td>
      <td>Avgrensning av en geoteknisk undersøkelse som representerer prosjektområde.</td>
      <td></td>
    </tr>
    <tr>
      <td>Representasjonspunkt for kommunalt/regionalt GU-område.</td>
      <td>Avgrensning av en geoteknisk undersøkelse basert på et representasjonspunkt. Her for et område som er av kommunal/regional størrelse.</td>
      <td></td>
    </tr>
    <tr>
      <td>Representasjonspunkt for mindre GU-område. Opptil ca. 10 mål.</td>
      <td>Avgrensning av en geoteknisk undersøkelse basert på et representasjonspunkt. Her for et mindre område, opptil ca 10 mål.</td>
      <td></td>
    </tr>
    <tr>
      <td>Representasjonspunkt for større GU-område. Over ca. 10 mål, eller lengre enn ca. 0,5 km</td>
      <td>Avgrensning av en geoteknisk undersøkelse basert på et representasjonspunkt. Her for et større område, over ca 10 mål eller lenger enn ca. 0,5km.</td>
      <td></td>
    </tr>
    <tr>
      <td>Ukjent</td>
      <td>Hva avvgrensing av geoteknisk undersøkelse representerer er ikke kjent.</td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-feltunderstypekode"></a>«CodeList» FeltUndersTypeKode

**Definisjon:** Kodeliste for feltundersøkelsestype

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>false</td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>FeltUndersMetode</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Tolket</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>TolketBerghøyde</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-geotekniskfeltundersmetodekode"></a>«CodeList» GeotekniskFeltUndersMetodeKode

**Definisjon:** Koder for metoder benyttet ved geotekniske feltundersøkelser

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>false</td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>BelastningTest</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>ElektriskSondering</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>HelningMåling</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>PermeabilitetMåling</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Ramsondering</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>SetningMåling</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Skovlboring</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Skrueplate</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>SPT</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-tolkningmetodekode"></a>«CodeList» TolkningMetodeKode

**Definisjon:** Metoder benyttet for tolkning av geotekniske feltundersøkelser

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>false</td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>+Le</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>BG</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>BH</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>F</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-kvikkleirepåvisningkode"></a>«CodeList» KvikkleirePåvisningKode

**Definisjon:** Koder for grad av sikkerhet for påvisning av kvikkleire eller sprøbruddmateriale

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>false</td>
    </tr>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="http://skjema.geonorge.no/legg_inn_riktig_url">http://skjema.geonorge.no/legg_inn_riktig_url</a></td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Antatt</td>
      <td>Benyttes ved sondering</td>
      <td></td>
    </tr>
    <tr>
      <td>AntattIkkeKvikk</td>
      <td>Benyttes ved sondering</td>
      <td></td>
    </tr>
    <tr>
      <td>IkkeVurdert</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Sikker</td>
      <td>Kan kun benyttes der kvikkleire eller sprøbruddmateriale er påvist ved prøvetaking</td>
      <td></td>
    </tr>
    <tr>
      <td>Usikker</td>
      <td>Benyttes ved sondering</td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-poretrykkmålekategori"></a>«CodeList» PoretrykkMåleKategori

**Definisjon:** oversikt over aktuelle typer poretrykksmålere&lt;engelsk&gt;overview of possible types of pore pressure measurement devices&lt;/engelsk&gt;

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>false</td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Elektrisk</td>
      <td>elektrisk poretrykksmåler&lt;engelsk&gt;electrical piezometer&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Hydraulisk</td>
      <td>hydraulisk poretrykksmåler&lt;engelsk&gt;hydraulic piezometer&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-gjennomboretmedium"></a>«CodeList» GjennomboretMedium

**Definisjon:** angir hvilket medium en boring er foretatt i

&lt;engelsk&gt;
define what kind of medium/material the borehole has penetrated.&lt;/engelsk&gt;

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>false</td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Berg</td>
      <td>berggrunn/fjell

&lt;engelsk&gt;
bedrock
&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Is</td>
      <td>is

&lt;engelsk&gt;
ice
&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Luft</td>
      <td>luft

&lt;engelsk&gt;
air
&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Løsmasse</td>
      <td>løsmasse

&lt;engelsk&gt;
uncompacted material
&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Uspesifisert</td>
      <td>medium/material er ikke angitt

&lt;engelsk&gt;
medium/material is undefined
&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Vann</td>
      <td>vann

&lt;engelsk&gt;
water
&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-prøvetakingtype"></a>«CodeList» PrøvetakingType

**Definisjon:** inndeling av fysisk prøvemateriale i prøvetype, avhengig av prøvetakingsmetode og/eller lagringsmetode for prøvematerialet&lt;engelsk&gt;separation of physical samples in sample type classes, depending on sampling method and/or storage method for the sampled material&lt;/engelsk&gt;

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>false</td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Blokk</td>
      <td>blokkprøve, normalt med uforstyrret eller noe forstyrret prøvemateriale&lt;engelsk&gt;block sample, normally of undisturbed or slightly disturbed quality&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Plastrør</td>
      <td>plastrør&lt;engelsk&gt;plastic tube&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Poseprøve</td>
      <td>poseprøve, normalt med omrørt eller meget forstyrret materiale&lt;engelsk&gt;bag sample, normally of remoulded or very disturbed quality&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Ren flaske</td>
      <td>ren  flaske &lt;engelsk&gt;clean bottle&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Steril flaske</td>
      <td>steril flaske &lt;engelsk&gt;antiseptic bottle&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Sylinder</td>
      <td>sylinder, normalt med lett forstyrret til meget forstyrret materiale&lt;engelsk&gt;cylinder, normally of slightly to somewhat disturbed quality&lt;/engelsk&gt;</td>
      <td></td>
    </tr>
  </tbody>
</table>
