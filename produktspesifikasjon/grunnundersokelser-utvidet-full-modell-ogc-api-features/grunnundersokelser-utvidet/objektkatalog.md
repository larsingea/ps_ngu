### Datamodell

**Kilde:** [OGC API - Features](https://geo.ngu.no/api/features/grunnundersokelser_utvidet)





<a href="grunnundersokelser-utvidet_feature_catalogue.png" title="Klikk for stor visning"><img src="grunnundersokelser-utvidet_feature_catalogue.png" alt="Datamodell Grunnundersokelser_utvidet" style="max-width: 100%; height: auto;" /></a>

#### 1.f) DeformasjonMåling (geometri)

Undersøkelse for måling av setninger og deformasjoner i felt<br />Investigation for measurement of settlements and deformations in the field

Geometri:<br />Elementtype: feature<br />Type: geometry-point<br />Lagrings-CRS:<br />• <a href="http://www.opengis.net/def/crs/EPSG/0/25833"><http://www.opengis.net/def/crs/EPSG/0/25833></a><br />Koordinatreferansesystem (crs):<br />• #/crs<br />• <a href="http://www.opengis.net/def/crs/OGC/1.3/CRS84"><http://www.opengis.net/def/crs/OGC/1.3/CRS84></a>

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
      <td>geometry</td>
      <td>Elementtype: feature<br />OGC-rolle: primary-geometry</td>
      <td>geometry-point</td>
      <td></td>
    </tr>
    <tr>
      <td>lokalid</td>
      <td>lokalid<br />OGC-rolle: id</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>datafangstdato</td>
      <td>Dato når objektet siste gang ble registrert/observert/målt i terrenget<br />Merknad: I mange tilfeller er denne forskjellig fra Oppdateringsdato, da registrerte endringer kan bufres i en kortere eller lengre periode før disse legges inn i databasen.<br />Ved førstegangsregistrering settes Datafangstdato lik førsteDatafangstdato.<br />OGC-rolle: primary-instant</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>digitaliseringsmålestokk</td>
      <td>Kartmålestokk registreringene/ datene er hentet fra/ registrert på<br />Eksempel: 1:50 000 = 50000.</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>Unik identifikasjon av et objekt<br />Merknad: Bør bruke UUID.  se <a href="http://en.wikipedia.org/wiki/UUID">http://en.wikipedia.org/wiki/UUID</a><br />De som ikke benytter UUID må selv sørge for at denne er globalt unik.</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>Lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>Navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br />Eksempel: NO for Norge.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>Identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kvalitet</td>
      <td>Beskrivelse av kvaliteten på stedfestingen</td>
      <td>Posisjonskvalitet<wbr />NADAG<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- målemetode</td>
      <td>Metode for måling i grunnriss (x,y), og høyde (z) når metoden er den samme som ved måling i grunnriss</td>
      <td><a href="#kodeliste-målemetode">Målemetode</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- målemetode<wbr />Høyde</td>
      <td>Metode for å måle høyden</td>
      <td><a href="#kodeliste-målemetodehøyde">Målemetode<wbr />Høyde</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet</td>
      <td>Punktstandardavviket i grunnriss for punkter samt tverravvik for linjer<br />Merknad:<br />Oppgitt i [cm]</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet<wbr />Høyde</td>
      <td>Nøyaktighet for høyden i [cm]</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>Dato for siste endring på objektetdataene<br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>observasjon<wbr />Start</td>
      <td>Startdato for observasjon<br /><br />Starting date of the observation</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>observasjon<wbr />Slutt</td>
      <td>Sluttdato for observasjon<br /><br />Ending date of the observation</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>observatør</td>
      <td>Identifikasjon av operatøren som utfører observasjonen<br /><br /><br />Identification of the operator performing the observation</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opphav</td>
      <td>Referanse til opphavsmaterialet, kildematerialet, organisasjons/publiseringskilde<br /><br />Merknad:<br />Kan også beskrive navn på person og årsak til oppdatering<br /><br /><br />Reference to copyright, source, organization/publication source<br />Note: May also include name of person and cause of update</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>bore<wbr />Beskrivelse</td>
      <td>description</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Azimuth</td>
      <td>Vinkelen mellom en referansevektor i et referanseplan og en annen vektor i det samme planet som peker mot noe av interesse</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Helningsgrad</td>
      <td>Helning hvor  90 grader er vertikalt , 0 grader er horisontalt</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Lengde</td>
      <td>Total lengde av borehullets forløp, tilsvarer dyp ved vertikal boring</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Lengde<wbr />Til<wbr />Berg</td>
      <td>Dybde til fjell som ikke er målt men basert på tolkning</td>
      <td>Borlengde<wbr />Til<wbr />Berg<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Kvalitet</td>
      <td>Beskriver om dybden til berg er antatt eller påvist med en sikker metode<br /><br />Defines the quality of the depth information either assumed or confirmed by a secure method</td>
      <td><a href="#kodeliste-borlengdekvalitet">Borlengde<wbr />Kvalitet</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Til<wbr />Berg</td>
      <td>Dybde til fjell som ikke er målt men basert på tolkning [m]<br /><br />Depth to bedrock based on interpretation</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dybde<wbr />Fra<wbr />Gitt<wbr />Posisjon</td>
      <td>Avstanden fra måleutstyret og ned til det punkt på jordoverflaten hvor boring/måling faktisk starter<br />Merknad: Borehullundersøkelsens posisjon er vanligvis angitt med x,y,z-koordinat. Disse verdiene representerer vanligvis et punkt på jordoverflaten. Dybden fra denne gitte posisjon vil da være 0. Hvis boringen derimot er utført fra flåte,  skip eller is, er det viktig at dybdeFraGittPosisjon blir angitt. Denne vil da være avstanden fra måleutstyrets senter (0 dybde) og ned til havbunnen, innsjøbunnen eller elvebunnen hvor sonderingen/boringen faktisk starter fra).<br /><br /><br />Distance from the drill or measure equipment down to the vertical level where the borehole/measurement actually begins<br /><br />Note: This is important to specify if the drilling/sounding is performed from e.g. a raft, ship or from ice. The depth will then be the depth from the measuring equipments origin (0 depth) and down to where drilling/sounding actually begins (on the sea surface, bottom of a lake or river, etc.)</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dybde<wbr />Fra<wbr />Vannoverflaten</td>
      <td>Den lengden hvor sonderingsutstyret befinner seg i vann</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>lenke<wbr />Til<wbr />Tileggsinfo</td>
      <td>Lenke til mer informasjon (URL)</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>værforhold<wbr />Ved<wbr />Boring</td>
      <td>Beskrivelse av værforhold under utførelsen av borehullundersøkelsen<br /><br />Weather conditions - general description.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høyde</td>
      <td>Høyde for observasjon ved start observasjon [m]</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høyde<wbr />Referanse</td>
      <td>Referansesystem for høydeangivelse, som EPSG-kode.</td>
      <td><a href="#kodeliste-høydereferanse">Høyde<wbr />Referanse</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>undersøkelse<wbr />Nr</td>
      <td>Nummer på observasjon benyttet i den geotekniske undersøkelsen</td>
      <td>string</td>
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
      <td>Lokal identifikator, tildelt av ekstern leverendør.<br />Det er data leverendørens ansvar å sørge for at denne eksterne identifikatoren er unik innenfor navnerommet.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Navnerom</td>
      <td>Navnerom som identifiserer datakilden/leverandør til objektet</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Versjon<wbr />Id</td>
      <td>Identifikasjon av en spesiell versjon av et geografisk objekt  Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Levering<wbr />Dato</td>
      <td>Når objektet ble levert til database (Nadag)</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opprettet<wbr />Dato</td>
      <td>Når objektet ble opprettet i database (Nadag)</td>
      <td>date-time (string)</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>dybde<wbr />Grunnvannstand</td>
      <td>Dybde [m] fra terrengoverflaten til det nivå i grunnen der alle porene i jorden er mettet med vann og poretrykket begynner å stige<br />Depth [m] from the terrain surface to the level in the ground where all voids are saturated with water, and where the pore pressure starts to increase</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>forboret<wbr />Diameter</td>
      <td>Diameter [mm] av forboret hull i en borhullundersøkelse<br />Diameter (mm)  of a predrilled hole in a borehole investigation</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>forboret<wbr />Lengde</td>
      <td>Lengde[m] av forboret hull i en borhullundersøkelse<br />Length[m] of a predrilled borehole in a borehole investigation</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>forboring<wbr />Metode</td>
      <td>Metode brukt til boring uten registrering av data<br />Pre boring method</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>stopp<wbr />Kode</td>
      <td>Tosifret tall som benyttes for å angi årsak til avslutning av borehullundersøkelse<br />Code used to explain the reason for termination of a borehole investigation</td>
      <td><a href="#kodeliste-stoppkode">Stopp<wbr />Kode</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>forboret<wbr />Start<wbr />Lengde</td>
      <td>Startlengde[m] for hvor forboring startet i en borhullundersøkelse<br />Start depth[m] where the predrilling in the  borehole investigation started</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhører<wbr />GB</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td>tilhørerGB &gt; GeotekniskBorehull-title</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>absoluttverdi</td>
      <td>Verdi for målt bevegelse, uten angitt forteg<br />Value for measured deformation, without sign</td>
      <td>boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>installasjon<wbr />Tidspunkt</td>
      <td>Tidspunktet måleren ble installert<br />Time of installation for the settlement gauge</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>installasjon<wbr />Nivå</td>
      <td>Dybdemåleren er installert i og det punkt der setningen måles (z-nivå installasjon) [m]<br />Depth of the settlement gauge where settlements are recorded (z-level installation)</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>målertype</td>
      <td>Type setningsmåler (setningsplate, setningsbolt, slange)<br />Type of settlement gauge (settlement plate, bolt, settlement hose)</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>målepunkt</td>
      <td>Registrering av referansepunkt for setningsmåling (z-nivå måling). Kan avvike fra installasjonsnivå [m]<br />Recording of reference level for settlements (z-level measurements). My deviate from installation level</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### 3.a) DynamiskSondering (metode)

Sondering som benytter slag på borstrengen ved penetrasjon, benevnes også som ramsondering, flere liknende metoder aktuelle<br />Sounding using strokes on the drill string during penetration, several similar methods are applicable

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
      <td>lokalid</td>
      <td>lokalid<br />OGC-rolle: id</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>Unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>Lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>Navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br />Eksempel: NO for Norge.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>Identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>Lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m]<br />Distance measured from the top of  the curve describing the borehole geometry</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>Lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m]<br />Distance measured from the top of  the curve describing the borehole geometry</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>torv<wbr />Tykkelse</td>
      <td>Tykkelse på torvlag i meter [m]<br />Thickness of peat in meter</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>ant<wbr />Prøveuttak<wbr />Forstyrret<wbr />Matr</td>
      <td>Antall prøver av fysisk prøvemateriale som er tatt opp under sonderingen<br />Number of samples retrieved during sounding</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhører<wbr />GBU</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dynamisk<wbr />Sondering<wbr />Observasjon</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### 4.a) DynamiskSonderingData (måledata)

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
      <td>lokalid</td>
      <td>lokalid<br />OGC-rolle: id</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Lengde</td>
      <td>Boret dybde i forhold til terrengoverflaten eller annet angitt referansenivå [m]<br />Drilled depth related to the terrain surface or any other given reference level</td>
      <td>number</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>dreie<wbr />Moment</td>
      <td>Anvendt dreiemoment på borstrengen ved penetrasjon og rotasjon av stangsystemet [kNm]<br />Torque applied on the rod system during penetration and rotation of the drill string</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fall<wbr />Høyde</td>
      <td>Høyde for slagenhet over topp av stangsystemet i sonderingen [m]<br />Level of the percussive unit above the top of the rod system during sounding</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>har<wbr />Rotasjon</td>
      <td>Markering av rotasjon ved penetrasjon av borstreng<br />Marking of rotation during penetration of the drill string</td>
      <td>boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>nedpressing<wbr />Tid</td>
      <td>Tidsregistrering under nedpressing av stangsystemet, målt per meter [sek/m]<br />time record during penetration of the rod system, referring to the previous depth /engelsk&gt;</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>observasjon<wbr />Kode</td>
      <td>Observasjonskoder for markering av hendelser i sonderingen. Kodene er (0..*) tallkoder gitt i en tekststreng med mellomrom mellom hver kode hvis mer enn 1. Kodene er beskrevet i kodelisten GeotekniskBoreObservasjonskode.<br />Observation codes for marking of incidents during sounding. The codes are (0..*) numeric codes given in a text string with spaces between each code if more than 1. The codes are described in the code list GeotekniskBoreObservasjonskode.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>observasjon<wbr />Merknad</td>
      <td>Merknad til observasjoner i sonderingen<br />Remarks to observations made during sounding</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prøveuttak<wbr />Nummer</td>
      <td>Markering av prøvenummer ved opptak av fysisk prøvemateriale under sonderingen<br />Marking of sample number in collection of sampled material during sounding</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>ram<wbr />Motstand</td>
      <td>Penetrasjonsmotstand mot ramming av borstrengen uttrykt i synk per antall påførte slag [slag/0,2m]<br />Penetration resistance on the hammered drill string expressed in sink per number of applied strokes</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>rotasjon<wbr />Hastighet</td>
      <td>Antall omdreininger av stangsystemet per tidsenhet ved penetrasjon av borstrengen [omdr/min]<br />Number of turns of the rod system per time unit during penetration of the drill string</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>slag<wbr />Frekvens</td>
      <td>Slagfrekvens ved anvendelse av slag på borstrengen [slag/min]<br />Stroke frequency during application of strokes on the drill string in rock control mode, defined by the number of strokes per time unit</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dynamisk<wbr />Sondering</td>
      <td>dynamiskSondering</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhører<wbr />Dynamisk<wbr />Sondering</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td>tilhørerDynamiskSondering &gt; DynamiskSondering-title</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### 1.b) GeotekniskBorehull (geometri)

Geografisk område representert ved et punkt som er den logiske enhet for tolking av laginndeling og egenskaper til de forskjellige jordlag<br />Geographical area represented by a location which is the logical unit for interpretation of stratification and properties for the different strata

Geometri:<br />Elementtype: feature<br />Type: geometry-point<br />Lagrings-CRS:<br />• <a href="http://www.opengis.net/def/crs/EPSG/0/25833"><http://www.opengis.net/def/crs/EPSG/0/25833></a><br />Koordinatreferansesystem (crs):<br />• #/crs<br />• <a href="http://www.opengis.net/def/crs/OGC/1.3/CRS84"><http://www.opengis.net/def/crs/OGC/1.3/CRS84></a>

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
      <td>geometry</td>
      <td>Elementtype: feature<br />OGC-rolle: primary-geometry</td>
      <td>geometry-point</td>
      <td></td>
    </tr>
    <tr>
      <td>lokalid</td>
      <td>lokalid<br />OGC-rolle: id</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>datafangstdato</td>
      <td>Dato når objektet siste gang ble registrert/observert/målt i terrenget<br />Merknad: I mange tilfeller er denne forskjellig fra Oppdateringsdato, da registrerte endringer kan bufres i en kortere eller lengre periode før disse legges inn i databasen.<br />Ved førstegangsregistrering settes Datafangstdato lik førsteDatafangstdato.<br />OGC-rolle: primary-instant</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>digitaliseringsmålestokk</td>
      <td>Kartmålestokk registreringene/ datene er hentet fra/ registrert på<br />Eksempel: 1:50 000 = 50000.</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>Unik identifikasjon av et objekt<br />Merknad: Bør bruke UUID.  se <a href="http://en.wikipedia.org/wiki/UUID">http://en.wikipedia.org/wiki/UUID</a><br />De som ikke benytter UUID må selv sørge for at denne er globalt unik.</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>Lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>Navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br />Eksempel: NO for Norge.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>Identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kvalitet</td>
      <td>Beskrivelse av kvaliteten på stedfestingen</td>
      <td>Posisjonskvalitet<wbr />NADAG<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- målemetode</td>
      <td>Metode for måling i grunnriss (x,y), og høyde (z) når metoden er den samme som ved måling i grunnriss</td>
      <td><a href="#kodeliste-målemetode">Målemetode</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- målemetode<wbr />Høyde</td>
      <td>Metode for å måle høyden</td>
      <td><a href="#kodeliste-målemetodehøyde">Målemetode<wbr />Høyde</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet</td>
      <td>Punktstandardavviket i grunnriss for punkter samt tverravvik for linjer<br />Merknad:<br />Oppgitt i [cm]</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet<wbr />Høyde</td>
      <td>Nøyaktighet for høyden i [cm]</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>Dato for siste endring på objektetdataene<br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>antall<wbr />Borehull<wbr />Undersøkelser</td>
      <td>Antall borehullsundersøkeelser i borehullets område<br />Merknad: Borhullet er et logisk borhull hvor det innen et lite område er foretatt flere fysiske borhullsundersøkelser som tilhører det samme borehull.<br /><br /><br />Number of boreholeInvestigations (virtual boreholes) performed at the location of the borehole<br />Note: A virtual borehole is a fictitious feature for all boreholes/soundings performed within an reasonable small area (e.g.</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>beskrivelse</td>
      <td>Forklaring til objektet og undersøkelser utført på lokaliteten<br /><br /><br />A short description of the investigations at the location of the borehole</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Lengde<wbr />Til<wbr />Berg</td>
      <td>Dybde til berg som ikke er målt men basert på tolkning<br /><br /><br />Depth to bedrock based on interpretation</td>
      <td>Borlengde<wbr />Til<wbr />Berg<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Kvalitet</td>
      <td>Beskriver om dybden til berg er antatt eller påvist med en sikker metode<br /><br />Defines the quality of the depth information either assumed or confirmed by a secure method</td>
      <td><a href="#kodeliste-borlengdekvalitet">Borlengde<wbr />Kvalitet</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Til<wbr />Berg</td>
      <td>Dybde til fjell som ikke er målt men basert på tolkning [m]<br /><br />Depth to bedrock based on interpretation</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>gjennomboret<wbr />Medium</td>
      <td>Material som er gjennomboret<br />Merknad: spesifisert ved å bruke kodeliste GjennomboretMedium.<br /><br />Material penetrated by the borehole<br />Note: Specified by using codes from codelist: GjennomboretMedium</td>
      <td><a href="#kodeliste-array">array</a><br />(enumerering)</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>bore<wbr />Nr</td>
      <td>Nummer på borehull benyttet i den geotekniske undersøkelsen</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høyde</td>
      <td>Terrenghøyde ved start borehull [m]</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høyde<wbr />Referanse</td>
      <td>Referansesystem for høydeangivelse, som EPSG-kode.</td>
      <td><a href="#kodeliste-høydereferanse">Høyde<wbr />Referanse</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opprettet<wbr />Dato</td>
      <td>Når objektet ble opprettet i database (Nadag)</td>
      <td>date-time (string)</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>ekstern<wbr />Identifikasjon</td>
      <td>Identifikasjon av et objekt, ivaretatt av den ansvarlige leverandør, som kan benyttes av eksterne applikasjoner som referanse til objektet.</td>
      <td>Ekstern<wbr />Identifikasjon<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Id</td>
      <td>Lokal identifikator, tildelt av ekstern leverendør.<br />Det er data leverendørens ansvar å sørge for at denne eksterne identifikatoren er unik innenfor navnerommet.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Navnerom</td>
      <td>Navnerom som identifiserer datakilden/leverandør til objektet</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Versjon<wbr />Id</td>
      <td>Identifikasjon av en spesiell versjon av et geografisk objekt  Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Levering<wbr />Dato</td>
      <td>Når objektet ble levert til database (Nadag)</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kvikkleire<wbr />Påvisning</td>
      <td>Grad av sikkerhet for påvisning av kvikkleire (omrørt skjærfasthet mindre eller lik 0,5 kPa) eller sprøbruddmateriale (omrørt skjærfasthet mindre enn 2 kPa)</td>
      <td><a href="#kodeliste-kvikkleirepåvisning">Kvikkleire<wbr />Påvisning</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opprinnelig<wbr />Geoteknisk<wbr />Unders<wbr />ID</td>
      <td>OpprinneligGeotekniskUndersID - LokalID fra opprinnelig Geoteknisk undersøkelse.<br />Benyttes for å identifisere orginal undersøkelse med rapporter etc. ved bruk av samme GeotekniskBorehull i flere undersøkelser.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opphav</td>
      <td>Referanse til opphavsmaterialet, kildematerialet, organisasjons/publiseringskilde</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>maks<wbr />Boret<wbr />Lengde</td>
      <td>Lengste boret lengde for borehullsundersøkelsene i dette borhullet [m]</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>har<wbr />Undersøkelse</td>
      <td>harUndersøkelse</td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>unders<wbr />Omr</td>
      <td></td>
      <td>array<br />(datatype)</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>- title</td>
      <td>undersOmr &gt; GeotekniskUnders-title</td>
      <td>array</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>har<wbr />Dokument</td>
      <td>harDokument</td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>har<wbr />Tolkning</td>
      <td>harTolkning</td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### 1.c) GeotekniskBorehullUnders (geometri)

Geografisk punkt hvor det er utført feltforsøk, prøvetaking, måling av poretrykk osv. med tilhørende observasjoner<br />Geographical location where field tests, sampling, pore pressure measurements etc. with corresponding observations have been carried out

Geometri:<br />Elementtype: feature<br />Type: geometry-point<br />Lagrings-CRS:<br />• <a href="http://www.opengis.net/def/crs/EPSG/0/25833"><http://www.opengis.net/def/crs/EPSG/0/25833></a><br />Koordinatreferansesystem (crs):<br />• #/crs<br />• <a href="http://www.opengis.net/def/crs/OGC/1.3/CRS84"><http://www.opengis.net/def/crs/OGC/1.3/CRS84></a>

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
      <td>geometry</td>
      <td>Elementtype: feature<br />OGC-rolle: primary-geometry</td>
      <td>geometry-point</td>
      <td></td>
    </tr>
    <tr>
      <td>lokalid</td>
      <td>lokalid<br />OGC-rolle: id</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>datafangstdato</td>
      <td>Dato når objektet siste gang ble registrert/observert/målt i terrenget<br />Merknad: I mange tilfeller er denne forskjellig fra Oppdateringsdato, da registrerte endringer kan bufres i en kortere eller lengre periode før disse legges inn i databasen.<br />Ved førstegangsregistrering settes Datafangstdato lik førsteDatafangstdato.<br />OGC-rolle: primary-instant</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>digitaliseringsmålestokk</td>
      <td>Kartmålestokk registreringene/ datene er hentet fra/ registrert på<br />Eksempel: 1:50 000 = 50000.</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>Unik identifikasjon av et objekt<br />Merknad: Bør bruke UUID.  se <a href="http://en.wikipedia.org/wiki/UUID">http://en.wikipedia.org/wiki/UUID</a><br />De som ikke benytter UUID må selv sørge for at denne er globalt unik.</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>Lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>Navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br />Eksempel: NO for Norge.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>Identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kvalitet</td>
      <td>Beskrivelse av kvaliteten på stedfestingen</td>
      <td>Posisjonskvalitet<wbr />NADAG<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- målemetode</td>
      <td>Metode for måling i grunnriss (x,y), og høyde (z) når metoden er den samme som ved måling i grunnriss</td>
      <td><a href="#kodeliste-målemetode">Målemetode</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- målemetode<wbr />Høyde</td>
      <td>Metode for å måle høyden</td>
      <td><a href="#kodeliste-målemetodehøyde">Målemetode<wbr />Høyde</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet</td>
      <td>Punktstandardavviket i grunnriss for punkter samt tverravvik for linjer<br />Merknad:<br />Oppgitt i [cm]</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet<wbr />Høyde</td>
      <td>Nøyaktighet for høyden i [cm]</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>Dato for siste endring på objektetdataene<br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>bore<wbr />Beskrivelse</td>
      <td>Forklaring av hva som er utført og/eller observert i denne undersøkelsen<br /><br />A general description of actions performed and/or observed in this investigation</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Azimuth</td>
      <td>Vinkelen mellom en referansevektor i et referanseplan og en annen vektor i det samme planet som peker mot noe av interesse [°]<br /><br /><br />The vector from an observer (origin) to a point of interest is projected perpendicularly onto a reference plane, the angle between the projected vector and the reference vector on the reference plane is called the azimuth</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Helningsgrad</td>
      <td>Helning hvor 90 grader er vertikalt, 0 grader er horisontalt [°]<br /><br />The inclination of the borehole<br />Note: 90 degrees represent the vertical inclination and 0 degrees the horizontal</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Lengde</td>
      <td>Total lengde av borehullets forløp, tilsvarer dyp ved vertikal boring [m]<br /><br />Total length of the investigation in the physical borehole, the same as depth in a vertical borehole</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Lengde<wbr />Til<wbr />Berg</td>
      <td>Dybde til fjell som ikke er målt men basert på tolkning<br /><br /><br />Depth to bedrock based on interpretation</td>
      <td>Borlengde<wbr />Til<wbr />Berg<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Kvalitet</td>
      <td>Beskriver om dybden til berg er antatt eller påvist med en sikker metode<br /><br />Defines the quality of the depth information either assumed or confirmed by a secure method</td>
      <td><a href="#kodeliste-borlengdekvalitet">Borlengde<wbr />Kvalitet</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Til<wbr />Berg</td>
      <td>Dybde til fjell som ikke er målt men basert på tolkning [m]<br /><br />Depth to bedrock based on interpretation</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dybde<wbr />Fra<wbr />Gitt<wbr />Posisjon</td>
      <td>Avstanden fra måleutstyret og ned til det punkt på jordoverflaten hvor boring/måling faktisk starter [m]<br />Merknad: Borehullundersøkelsens posisjon er vanligvis angitt med x,y,z-koordinat. Disse verdiene representerer vanligvis et punkt på jordoverflaten. Dybden fra denne gitte posisjon vil da være 0. Hvis boringen derimot er utført fra flåte,  skip eller is, er det viktig at dybdeFraGittPosisjon blir angitt. Denne vil da være avstanden fra måleutstyrets senter (0 dybde) og ned til havbunnen, innsjøbunnen eller elvebunnen hvor sonderingen/boringen faktisk starter fra).<br /><br />Distance from the drill or measure equipment down to the vertical level where the borehole/measurement actually begins<br /><br />Note: This is important to specify if the drilling/sounding is performed from e.g. a raft, ship or from ice. The depth will then be the depth from the measuring equipments origin (0 depth) and down to where drilling/sounding actually begins (on the sea surface, bottom of a lake or river, etc.)</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dybde<wbr />Fra<wbr />Vannoverflaten</td>
      <td>Den lengden hvor sonderingsutstyret befinner seg i vann [m]<br /><br />Merknad: Av spesiell interesse hvis boring er utført fra is eller fra flåte/skip.<br /><br />Free water depth at the location of the sounding [m]<br />Note: Of special interest if drilling is performed from raft or ice.</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>lenke<wbr />Til<wbr />Tileggsinfo</td>
      <td>Lenke til hvor en finner tilleggsinformasjon om borehullsundersøkelsen<br />Merknad: URL/URI for aktuelt dokument, bilde, video etc.<br /><br /><br />Link to extra information about the borehole investigation<br />Note: URL/URI for the particular document, picture, video</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opphav</td>
      <td>Referanse til opphavsmaterialet, kildematerialet, organisasjons/publiseringskilde<br /><br />Merknad:<br />Kan også beskrive navn på person og årsak til oppdatering<br /><br /><br />Reference to copyright, source, organization/publication source<br />Note: May also include name of person and cause of update</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>undersøkelse<wbr />Slutt</td>
      <td>Tidspunkt for stopp av undersøkelsen<br /><br />End time/date for the investigation</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>undersøkelse<wbr />Start</td>
      <td>Tidspunkt for start av undersøkelsen<br /><br />Start time/date for the investigation</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>værforhold<wbr />Ved<wbr />Boring</td>
      <td>Beskrivelse av værforhold under utførelsen av borehullundersøkelsen<br /><br />Weather conditions - general description.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høyde</td>
      <td>Terrenghøyde ved start borehullsundersøkelse [m]</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høyde<wbr />Referanse</td>
      <td>Referansesystem for høydeangivelse, som EPSG-kode.</td>
      <td><a href="#kodeliste-høydereferanse">Høyde<wbr />Referanse</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>undersøkelse<wbr />Nr</td>
      <td>Nummer på borehullundersøkelse benyttet i den geotekniske undersøkelsen</td>
      <td>string</td>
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
      <td>Lokal identifikator, tildelt av ekstern leverendør.<br />Det er data leverendørens ansvar å sørge for at denne eksterne identifikatoren er unik innenfor navnerommet.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Navnerom</td>
      <td>Navnerom som identifiserer datakilden/leverandør til objektet</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Versjon<wbr />Id</td>
      <td>Identifikasjon av en spesiell versjon av et geografisk objekt  Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Levering<wbr />Dato</td>
      <td>Når objektet ble levert til database (Nadag)</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opprettet<wbr />Dato</td>
      <td>Når objektet ble opprettet i database (Nadag)</td>
      <td>date-time (string)</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>geoteknisk<wbr />Metode</td>
      <td>Metoder benyttet ved geotekniske borehullundersøkelser</td>
      <td><a href="#kodeliste-geotekniskmetode">Geoteknisk<wbr />Metode</a><br />(enumerering)</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>dybde<wbr />Grunnvannstand</td>
      <td>Dybde [m] fra terrengoverflaten til det nivå i grunnen der alle porene i jorden er mettet med vann og poretrykket begynner å stige<br />Depth [m] from the terrain surface to the level in the ground where all voids are saturated with water, and where the pore pressure starts to increase</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>forboret<wbr />Diameter</td>
      <td>Diameter [mm] av forboret hull i en borhullundersøkelse<br />Diameter (mm) of a predrilled hole in a borehole investigation</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>forboret<wbr />Lengde</td>
      <td>Lengde[m] av forboret hull i en borhullundersøkelse<br />Length[m] of a predrilled borehole in a borehole investigation</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>forboring<wbr />Metode</td>
      <td>Metode brukt til boring uten registrering av data<br />Pre boring method</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>stopp<wbr />Kode</td>
      <td>Tosifret tall som benyttes for å angi årsak til avslutning av borehullundersøkelse<br />Code used to explain the reason for termination of a borehole investigation</td>
      <td><a href="#kodeliste-stoppkode">Stopp<wbr />Kode</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>forboret<wbr />Start<wbr />Lengde</td>
      <td>Startlengde[m] for hvor forboring startet i en borhullundersøkelse<br />Start depth[m] where the predrilling in the  borehole investigation started</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>underspkt_<wbr />fk</td>
      <td>Fremmednøkkel til geoteknisk borehull.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>unders<wbr />Pkt</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td>undersPkt &gt; GeotekniskBorehull-title</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>metode-Dynamisk<wbr />Sondering</td>
      <td></td>
      <td>array</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>metode-Geoteknisk<wbr />Prøveserie</td>
      <td></td>
      <td>array</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>metode-Grunnvann<wbr />Måling</td>
      <td></td>
      <td>array</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>metode-Kjerne<wbr />Prøve</td>
      <td></td>
      <td>array</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>metode-Kombinasjon<wbr />Sondering</td>
      <td></td>
      <td>array</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>metode-Miljø<wbr />Undersøkelse</td>
      <td></td>
      <td>array</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>metode-Statisk<wbr />Sondering</td>
      <td></td>
      <td>array</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>metode-Trykksondering</td>
      <td></td>
      <td>array</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>metode-Vingeboring</td>
      <td></td>
      <td>array</td>
      <td>0..*</td>
    </tr>
  </tbody>
</table>

#### 2.a) GeotekniskDokument (dokumentasjon)

Dokument(er) tilhørende geotekniske undersøkelsesområder og borehull<br />Accompanying documents to geotechnical investigation areas and boreholes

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
      <td>lokalid</td>
      <td>lokalid<br />OGC-rolle: id</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dokument<wbr />ID</td>
      <td>Unik nøkkel for dokument.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dokument<wbr />Nøkkel</td>
      <td>Benyttes til å angi nøkkelverdi ved kall til Web-api.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dokument<wbr />Type</td>
      <td>Type dokument. Feks. Geoteknisk rapport, Profilbilde</td>
      <td><a href="#kodeliste-dokumenttype">Dokument<wbr />Type</a><br />(enumerering)</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>dokument<wbr />Filnavn</td>
      <td>Filnavn på dokumentet.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dokument<wbr />URL</td>
      <td>Komplett URL for dokument med id.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>innhold<wbr />Type</td>
      <td>Type dokumentformat, feks. Image/png, pdf</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>beskrivelse</td>
      <td>Kort informasjon om dokumentet</td>
      <td>string</td>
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
      <td>Lokal identifikator, tildelt av ekstern leverendør.<br />Det er data leverendørens ansvar å sørge for at denne eksterne identifikatoren er unik innenfor navnerommet.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Navnerom</td>
      <td>Navnerom som identifiserer datakilden/leverandør til objektet</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Versjon<wbr />Id</td>
      <td>Identifikasjon av en spesiell versjon av et geografisk objekt  Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Levering<wbr />Dato</td>
      <td>Når objektet ble levert til database (Nadag)</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dokument<wbr />Navn</td>
      <td>Navn på dokument</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opprettet<wbr />Dato</td>
      <td>Når objektet ble opprettet i database (Nadag)<br />OGC-rolle: primary-instant</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dokument<wbr />Nr</td>
      <td>Feks. rapportNr.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dokument<wbr />Dato</td>
      <td>Dato når dokument ble opprettet</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhorerfeltunders_<wbr />fk</td>
      <td>Fremmednøkkel til geoteknisk borehullsundersøkelse.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhorergu_<wbr />fk</td>
      <td>Fremmednøkkel til geoteknisk undersøkelse.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhorergb_<wbr />fk</td>
      <td>Fremmednøkkel til geoteknisk borehull.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhorergbu_<wbr />fk</td>
      <td>Fremmednøkkel til geoteknisk borehullsundersøkelse.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhører<wbr />Felt<wbr />Unders</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td>tilhørerFeltUnders &gt; GeotekniskFeltUnders-title</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhører<wbr />GU</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td>tilhørerGU &gt; GeotekniskUnders-title</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhører<wbr />GB</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td>tilhørerGB &gt; GeotekniskBorehull-title</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhører<wbr />GBU</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td>tilhørerGBU &gt; GeotekniskBorehullUnders-title</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### 1.g) GeotekniskFeltUnders (geometri)

Geoteknisk feltundersøkelse

Geometri:<br />Elementtype: feature<br />Type: geometry-point<br />Lagrings-CRS:<br />• <a href="http://www.opengis.net/def/crs/EPSG/0/25833"><http://www.opengis.net/def/crs/EPSG/0/25833></a><br />Koordinatreferansesystem (crs):<br />• #/crs<br />• <a href="http://www.opengis.net/def/crs/OGC/1.3/CRS84"><http://www.opengis.net/def/crs/OGC/1.3/CRS84></a>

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
      <td>geometry</td>
      <td>Elementtype: feature<br />OGC-rolle: primary-geometry</td>
      <td>geometry-point</td>
      <td></td>
    </tr>
    <tr>
      <td>lokalid</td>
      <td>lokalid<br />OGC-rolle: id</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>Unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>Lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>Navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br />Eksempel: NO for Norge.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>Identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>geoteknisk<wbr />Felt<wbr />Unders<wbr />Metode</td>
      <td>Metoder benyttet ved geotekniske feltundersøkelser</td>
      <td><a href="#kodeliste-geotekniskfeltundersmetode">Geoteknisk<wbr />Felt<wbr />Unders<wbr />Metode</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>eksternidentifikasjon</td>
      <td>Identifikasjon av et objekt, ivaretatt av den ansvarlige leverandør, som kan benyttes av eksterne applikasjoner som referanse til objektet.</td>
      <td>Ekstern<wbr />Identifikasjon<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Id</td>
      <td>Lokal identifikator, tildelt av ekstern leverendør.<br />Det er data leverendørens ansvar å sørge for at denne eksterne identifikatoren er unik innenfor navnerommet.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Navnerom</td>
      <td>Navnerom som identifiserer datakilden/leverandør til objektet</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Versjon<wbr />Id</td>
      <td>Identifikasjon av en spesiell versjon av et geografisk objekt  Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Levering<wbr />Dato</td>
      <td>Når objektet ble levert til database (Nadag)</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opprettet<wbr />Dato</td>
      <td>Når objektet ble opprettet i database (Nadag)<br />OGC-rolle: primary-instant</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>feltunders<wbr />Type</td>
      <td>feltundersType</td>
      <td><a href="#kodeliste-feltunderstype">Feltunders<wbr />Type</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tolkning<wbr />Metode</td>
      <td>Metoder benyttet for tolkning av geotekniske feltundersøkelser</td>
      <td><a href="#kodeliste-tolkningmetode">Tolkning<wbr />Metode</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høyde<wbr />Fjell</td>
      <td>Høyde på observert fjell [m]</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høyde</td>
      <td>Terrenghøyde ved start feltundersøkelse [m]</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høyde<wbr />Referanse</td>
      <td>Referansesystem for høydeangivelse, som EPSG-kode.</td>
      <td><a href="#kodeliste-høydereferanse">Høyde<wbr />Referanse</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>feltunders<wbr />Nr</td>
      <td>Nummer på feltundersøkelse benyttet i den geotekniske undersøkelsen</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhører<wbr />GU</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td>tilhørerGU &gt; GeotekniskUnders-title</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### 3.b) GeotekniskPrøveserie (metode)

Undersøkelse gjort i et borehull i form av en prøveserie<br />Soil  test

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
      <td>lokalid</td>
      <td>lokalid<br />OGC-rolle: id</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>Unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>Lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>Navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br />Eksempel: NO for Norge.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>Identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>Lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m]<br />Distance measured from the top of  the curve describing the borehole geometry</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>Lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m]<br />Distance measured from the top of  the curve describing the borehole geometry</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prøvetype</td>
      <td>Klassifisering av fysisk prøvemateriale, avhengig av type prøvetaking og jordart<br />Classification of sampled material, depending on type of sampling and soil type</td>
      <td><a href="#kodeliste-prøvetype">Prøvetype</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>densitet<wbr />Prøvetaking</td>
      <td>Vekt pr. volumenhet [kg/m3]<br />weight by unit of space (kg/m3)</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>miljøteknisk<wbr />Undersøkelse</td>
      <td>Beskrivelse og resultater fra miljøteknisk undersøkelse<br />Description and results from environmental investigation</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prøvegrop</td>
      <td>Om det er benyttet prøvegrop<br />indicating whether a soil test has a bag sample</td>
      <td>boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prøvegrop<wbr />Kun</td>
      <td>Om det kun er benyttet prøvegrop<br />Indicating whether a soil test has only a bag sample</td>
      <td>boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>skovelprøve</td>
      <td>Om det er benyttet skovlprøve<br />Indicating whether a soil test has grab (Skv) sample</td>
      <td>boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>skovelprøve<wbr />Kun</td>
      <td>Om det kun er benyttet skovlprøve<br />indicating whether a soil test has only a grab (Skv) sample</td>
      <td>boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>er<wbr />Omrørt</td>
      <td>Om prøvserien er omrørt<br />Indicating whether a soil test is disturbed</td>
      <td>boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>er<wbr />Uforstyrret</td>
      <td>Om prøvserien er uforstyrret<br />Indicating whether a soil test is undisturbed</td>
      <td>boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>geotekniskborehullunders</td>
      <td>geotekniskborehullunders</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>har<wbr />Prøveseriedel</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhører<wbr />GBU</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td>tilhørerGBU &gt; GeotekniskBorehullUnders-title</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### 3.c) GeotekniskPrøveseriedel (metode)

Delprøve av en  prøveserie<br />Soil test part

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
      <td>lokalid</td>
      <td>lokalid<br />OGC-rolle: id</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prøve<wbr />Metode</td>
      <td>Metode benyttet for å ta prøven<br />Method identifier</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prøveseriedel<wbr />Navn</td>
      <td>Navn på prøveseriedelen<br />Name</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fra<wbr />Lengde</td>
      <td>Lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m]<br />The start length, the depth at top of the specimen[m]</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Lengde</td>
      <td>Lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m]<br />The length of the stop, the lower depth limitation of the sample [m]</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prøveseriedel<wbr />Id</td>
      <td>Primærnøkkel for relasjon</td>
      <td>string</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>prøveserie<wbr />Id</td>
      <td>Fremmednøkkel for prøveserie</td>
      <td>string</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>tilhører<wbr />Prøveserie</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td>tilhørerPrøveserie &gt; GeotekniskPrøveserie-title</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>har<wbr />Data</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### 4.b) GeotekniskPrøveseriedelData (måledata)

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
      <td>lokalid</td>
      <td>lokalid<br />OGC-rolle: id</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>lag<wbr />Posisjon</td>
      <td>I hvilken del av prøvedelen som det er gjort undersøkelser</td>
      <td><a href="#kodeliste-lagposisjon">Lag<wbr />Posisjon</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prøve<wbr />Metode</td>
      <td>Metode benyttet for å ta prøven<br />Method identifier</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>aksiel<wbr />Deformasjon</td>
      <td>Angis i [%]<br />the axial deformation (bruddef) %</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>skjærfasthet<wbr />Udrenert</td>
      <td>Bestemmelse av udrenert skjærfasthet ved enaksial trykkprøving i laboratoriet [kPa]<br />The axial shear strength, the undrained shear strength by unconfined compression testing (sue) [kPa].</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>detaljert<wbr />Lag<wbr />Sammensetning</td>
      <td>Tekst som beskriver lagsammensetningen<br />The detailed layer composition, a text containing a detailed layer composition</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>skjærfasthet<wbr />Omrørt</td>
      <td>Skjærfasthet for en kohesjonsjordart med fullstendig omrørt struktur [kPa]<br />The shear strength for a remoulded test material (suo) [kPa]</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>densitet<wbr />Prøvetaking</td>
      <td>Vekt pr. volumenhet [kg/m3]<br />weight by unit of space (kg/m3)</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>er<wbr />Omrørt</td>
      <td>Om prøvserien er omrørt<br />Indicating whether a soil test is disturbed</td>
      <td>boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>lab<wbr />Analyse</td>
      <td>Om prøven har blitt analysert på laboratorium<br />indicating whether the soil test has been analyzed at laboratory</td>
      <td>boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>flyte<wbr />Grense</td>
      <td>bestemmelse av flytegrense ved hjelp av støt- eller konusmetode i laboratoriet [%] Merknad: Flytegrensen angir det vanninnhold der en omrørt leire går over fra å være flytende til å bli plastisk (formbar)<br />Determination of liquid limit flytegrense by percussionor fall cone method in the laboratory Note:The liquid limit corresponds to a water content where the remoulded material goes from a liquid to a plastic state</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>gløde<wbr />Tap</td>
      <td>Angis i [%]<br />The loss on ignition, the loss of mass (% left of initial mass) due to heating</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>plastitets<wbr />Grense</td>
      <td>bestemmelse av plastisitetsgrense ved hjelp av utrullingsmetode [%]  Merknad: Også kalt utrullingsgrense som angir det vanninnhold der en omrørt leire går over fra plastisk (formbar) til smuldrende konsistens<br />Determination of the plasticity limit by a hand rolling method Note: Expresses the water content where a remoulded clay leaves the plastic state and starts to crumble</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>sensitivitet</td>
      <td>Forholdet mellom uforstyrret og omrørt udrenert skjærfasthet for kohesjonsjord<br />Ratio between undisturbed and remoulded undrained shear strength for cohesive soils</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>skjærfasthet<wbr />Uforstyrret</td>
      <td>Forholdet mellom uforstyrret og omrørt udrenert skjærfasthet for kohesjonsjord<br />Ratio between undisturbed and remoulded undrained shear strength for cohesive soils</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Lengde</td>
      <td>Boret lengde i forhold til terrengoverflaten eller annet angitt referansenivå [m]<br />Drilled length related to the terrain surface or any other given reference level</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>vanninnhold</td>
      <td>Undersøkelse for bestemmelse av prøvematerialets vanninnhold ved tørking. Angir forholdet mellom masse vann og masse fast stoff [%]<br />Determination of the water content of the sample by oven drying. Corresponds to the ratio between mass of water and the mass of solid particles</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>observasjon<wbr />Kode</td>
      <td>Observasjonskoder for markering av hendelser i sonderingen. Kodene er (0..*) tallkoder gitt i en tekststreng med mellomrom mellom hver kode hvis mer enn 1. Kodene er beskrevet i kodelisten GeotekniskBoreObservasjonskode.<br />Observation codes for marking of incidents during sounding. The codes are (0..*) numeric codes given in a text string with spaces between each code if more than 1. The codes are described in the code list GeotekniskBoreObservasjonskode.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>observasjon<wbr />Merknad</td>
      <td>Merknad til observasjoner i sonderingen<br />Remarks to observations made during sounding</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>geotekniskproveseriedel</td>
      <td>geotekniskproveseriedel</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhører<wbr />Prøveseriedel</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td>tilhørerPrøveseriedel &gt; GeotekniskPrøveseriedel-title</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### 1.e) GeotekniskTolketLag (geometri)

Lag med geoteknisk tolkning

Geometri:<br />Elementtype: feature<br />Type: geometry-point<br />Lagrings-CRS:<br />• <a href="http://www.opengis.net/def/crs/EPSG/0/25833"><http://www.opengis.net/def/crs/EPSG/0/25833></a><br />Koordinatreferansesystem (crs):<br />• #/crs<br />• <a href="http://www.opengis.net/def/crs/OGC/1.3/CRS84"><http://www.opengis.net/def/crs/OGC/1.3/CRS84></a>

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
      <td>geometry</td>
      <td>Elementtype: feature<br />OGC-rolle: primary-geometry</td>
      <td>geometry-point</td>
      <td></td>
    </tr>
    <tr>
      <td>lokalid</td>
      <td>lokalid</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tolket<wbr />Lag<wbr />ID</td>
      <td>Unik nøkkel for tolktet lag<br />OGC-rolle: id</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>klassifisering<wbr />Metode</td>
      <td>Oversikt over klassifiseringsmetoder for bestemmelse av grunnforhold</td>
      <td><a href="#kodeliste-klassifiseringmetode">Klassifisering<wbr />Metode</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>hoved<wbr />Lag<wbr />Klassifiserings<wbr />Kode</td>
      <td>Oversikt over lagdeling og jordart for klassifisering og identifisering av grunnforhold</td>
      <td><a href="#kodeliste-hovedlagklassifiseringskode">Hoved<wbr />Lag<wbr />Klassifiserings<wbr />Kode</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>lag<wbr />Beskrivelse</td>
      <td>Beskrivelse av tolket lag feks. Sand</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tolket<wbr />Av</td>
      <td>Hvem som har gjort tolkning</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tolket<wbr />Tidspunkt</td>
      <td>Når tolkning ble utført<br />OGC-rolle: primary-instant</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tolkning<wbr />Merknad</td>
      <td>Kommentar til tolkning</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>navn</td>
      <td>Navn på tolket lag</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>på<wbr />Terreng<wbr />Overflate</td>
      <td>Om tolkning er på terrengoverflate</td>
      <td>boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>vurdering</td>
      <td>Hvor sikker tolkning er, med  0=Udefinert,5=Sikker og glidende skala imellom.</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>under<wbr />Terreng<wbr />Overflate</td>
      <td>Om tolkning er under terrengoverflate</td>
      <td>boolean</td>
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
      <td>Lokal identifikator, tildelt av ekstern leverendør.<br />Det er data leverendørens ansvar å sørge for at denne eksterne identifikatoren er unik innenfor navnerommet.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Navnerom</td>
      <td>Navnerom som identifiserer datakilden/leverandør til objektet</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Versjon<wbr />Id</td>
      <td>Identifikasjon av en spesiell versjon av et geografisk objekt  Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Levering<wbr />Dato</td>
      <td>Når objektet ble levert til database (Nadag)</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høyde</td>
      <td>Laghøyde for tolkning [m]</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høyde<wbr />Referanse</td>
      <td>Referansesystem for høydeangivelse, som EPSG-kode.</td>
      <td><a href="#kodeliste-høydereferanse">Høyde<wbr />Referanse</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhorertolketpunkt_<wbr />fk</td>
      <td>Fremmednøkkel til geoteknisktolketpunkt</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhører<wbr />Tolket<wbr />Punkt</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td>tilhørerTolketPunkt &gt; GeotekniskTolketPunkt-title</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### 1.d) GeotekniskTolketPunkt (geometri)

Punkt med geoteknisk tolkning i GeotekniskTolketLag

Geometri:<br />Elementtype: feature<br />Type: geometry-point<br />Lagrings-CRS:<br />• <a href="http://www.opengis.net/def/crs/EPSG/0/25833"><http://www.opengis.net/def/crs/EPSG/0/25833></a><br />Koordinatreferansesystem (crs):<br />• #/crs<br />• <a href="http://www.opengis.net/def/crs/OGC/1.3/CRS84"><http://www.opengis.net/def/crs/OGC/1.3/CRS84></a>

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
      <td>geometry</td>
      <td>Elementtype: feature<br />OGC-rolle: primary-geometry</td>
      <td>geometry-point</td>
      <td></td>
    </tr>
    <tr>
      <td>lokalid</td>
      <td>lokalid<br />OGC-rolle: id</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>Unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>Lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>Navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br />Eksempel: NO for Norge.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>Identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tolket<wbr />Av</td>
      <td>Hvem som har tolket punktet</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tolket<wbr />Tidspunkt</td>
      <td>Når tolkning ble utført<br />OGC-rolle: primary-instant</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>navn</td>
      <td>Navn på tolket punkt</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høyde</td>
      <td>Terrenghøyde overflate for punkt med tolkning(/er)[m]</td>
      <td>number</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>høyde<wbr />Referanse</td>
      <td>Referansesystem for høydeangivelse, som EPSG-kode.</td>
      <td><a href="#kodeliste-høydereferanse">Høyde<wbr />Referanse</a><br />(enumerering)</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>digitaliseringsmålestokk</td>
      <td>Kartmålestokk registreringene/ datene er hentet fra/ registrert på<br />Eksempel: 1:50 000 = 50000.</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kvalitet</td>
      <td>Beskrivelse av kvaliteten på stedfestingen</td>
      <td>Posisjonskvalitet<wbr />NADAG<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- målemetode</td>
      <td>Metode for måling i grunnriss (x,y), og høyde (z) når metoden er den samme som ved måling i grunnriss</td>
      <td><a href="#kodeliste-målemetode">Målemetode</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- målemetode<wbr />Høyde</td>
      <td>Metode for å måle høyden</td>
      <td><a href="#kodeliste-målemetodehøyde">Målemetode<wbr />Høyde</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet</td>
      <td>Punktstandardavviket i grunnriss for punkter samt tverravvik for linjer<br />Merknad:<br />Oppgitt i [cm]</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet<wbr />Høyde</td>
      <td>Nøyaktighet for høyden i [cm]</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>Dato for siste endring på objektetdataene<br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>beskrivelse</td>
      <td>Kort tilleggsinformasjon om punktet for tolkning/er<br /><br />a short description</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhorergu_<wbr />fk</td>
      <td>Fremmednøkkel til geotekniskunders</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhører<wbr />GU</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td>tilhørerGU &gt; GeotekniskUnders-title</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhorergb_<wbr />fk</td>
      <td>Fremmednøkkel til geotekniskborehull</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhører<wbr />GB</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td>tilhørerGB &gt; GeotekniskBorehull-title</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>har<wbr />Tolket<wbr />Lag</td>
      <td>harTolketLag</td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### 1.a) GeotekniskUnders (geometri)

Geografisk område hvor det finnes eller er planlagt geotekniske borehull tilhørende et gitt prosjekt<br />Geographical area where there are or are planned geotechnical boreholes for a given project

Geometri:<br />Elementtype: feature<br />Type: geometry-polygon<br />Lagrings-CRS:<br />• <a href="http://www.opengis.net/def/crs/EPSG/0/25833"><http://www.opengis.net/def/crs/EPSG/0/25833></a><br />Koordinatreferansesystem (crs):<br />• #/crs<br />• <a href="http://www.opengis.net/def/crs/OGC/1.3/CRS84"><http://www.opengis.net/def/crs/OGC/1.3/CRS84></a>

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
      <td>geometry</td>
      <td>Elementtype: feature<br />OGC-rolle: primary-geometry</td>
      <td>geometry-polygon</td>
      <td></td>
    </tr>
    <tr>
      <td>lokalid</td>
      <td>lokalid<br />OGC-rolle: id</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>Unik identifikasjon av et objekt<br />Merknad: Bør bruke UUID.  se <a href="http://en.wikipedia.org/wiki/UUID">http://en.wikipedia.org/wiki/UUID</a><br />De som ikke benytter UUID må selv sørge for at denne er globalt unik.</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>Lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>Navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br />Eksempel: NO for Norge.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>Identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>Dato for siste endring på objektetdataene<br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.<br />OGC-rolle: primary-instant</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>beskrivelse</td>
      <td>Beskrivelse av de geovitenskaplige undersøkelsene<br /><br />description of the geoscientific investigations</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdragsgiver</td>
      <td>Identifikasjon av bestiller (kunde) og dennes organisasjon<br /><br /><br />Identifikation of the the customer organisation</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdragstaker</td>
      <td>Identifikasjon av utførende organisasjon<br /><br />identification of the the organisation responsible for carrying out the project</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prosjekt<wbr />Navn</td>
      <td>Prosjekt navn og/eller nummer<br /><br />Name or number of the project - e.g. projectnumber</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>undersøkelse<wbr />Periode<wbr />Fra</td>
      <td>Startdato for undersøkelsen<br /><br />Starting date of the investigation</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>undersøkelse<wbr />Periode<wbr />Til</td>
      <td>Sluttdato for undersøkelsen<br /><br />Ending date of the investigation</td>
      <td>date-time (string)</td>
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
      <td>Lokal identifikator, tildelt av ekstern leverendør.<br />Det er data leverendørens ansvar å sørge for at denne eksterne identifikatoren er unik innenfor navnerommet.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Navnerom</td>
      <td>Navnerom som identifiserer datakilden/leverandør til objektet</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Versjon<wbr />Id</td>
      <td>Identifikasjon av en spesiell versjon av et geografisk objekt  Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- ekstern<wbr />Levering<wbr />Dato</td>
      <td>Når objektet ble levert til database (Nadag)</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>representasjon<wbr />Kvalitet</td>
      <td>Angir hva avgrensningen/polygonen for en geoteknisk undersøkelse fysisk representerer.</td>
      <td><a href="#kodeliste-representasjonkvalitet">Representasjon<wbr />Kvalitet</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opprettet<wbr />Dato</td>
      <td>Når objektet ble opprettet i database (Nadag)</td>
      <td>date-time (string)</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>prosjekt<wbr />Nr</td>
      <td>Nummer på prosjekt benyttet for den geotekniske undersøkelsen</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opphav</td>
      <td>Referanse til opphavsmaterialet, kildematerialet, organisasjons/publiseringskilde</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>undersøkelse<wbr />År<wbr />Antatt</td>
      <td>Antatt år for gjennomføring av den geotekniske undersøkelsen. For største delen av de leverte dataene har det vært dårlig infomasjon i egenskapene for undersøkelseperiode og derfor utvides det med denne egenskapen. Årstallet her er hentet fra ulike kilder i leveransene og avhengig av hva for leveranser det er varierer usikkerheten på på det antatte årstallet.</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>unders<wbr />Pkt</td>
      <td>undersPkt</td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>har<wbr />Dokument</td>
      <td>harDokument</td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>felt<wbr />Unders</td>
      <td>feltUnders</td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>har<wbr />Tolkning</td>
      <td>harTolkning</td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### 4.c) GrunnvannData (måledata)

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
      <td>lokalid</td>
      <td>lokalid<br />OGC-rolle: id</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>måle<wbr />Dato</td>
      <td>Dato for utførelse av grunnvannsmålingen<br />Date for measurements<br />OGC-rolle: primary-instant</td>
      <td>date (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dybde<wbr />Grunnvannstand</td>
      <td>Angivelse av vannstand i grunnen og/eller i målerør (z-nivå) [m]<br />water level in the ground and or inside a measurement tube (z-level)</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>måle<wbr />Tidspunkt</td>
      <td>Tidspunkt for gjennomføring av grunnvannsmålingen<br />Time for measurements</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>observasjon<wbr />Kode</td>
      <td>Observasjonskoder for markering av hendelser i grunnvannsmålingen. Kodene er (0..*) tallkoder gitt i en tekststreng med mellomrom mellom hver kode hvis mer enn 1. Kodene er beskrevet i kodelisten GeotekniskBoreObservasjonskode.<br />Observation codes for marking of incidents during ground water measurements. The codes are (0..*) numeric codes given in a text string with spaces between each code if more than 1. The codes are described in the code list GeotekniskBoreObservasjonskode.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>observasjon<wbr />Merknad</td>
      <td>Merknad til observasjoner i grunnvannsmålingen<br />Remarks to observations made during ground water measurements</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>p<wbr />H</td>
      <td>Surhetsgrad</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>ledningsevne</td>
      <td>Hydraulisk ledningsevne [uS/cm]<br />Hydraulic conductivity</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oksygen<wbr />Innhold</td>
      <td>Innhold av oksygen [ml]<br />Oxygen content</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>temperatur</td>
      <td>Temperatur [°C]<br />Temperature [°C]</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>redoks</td>
      <td>Red-oks-potensiale [mV]<br />Redox potential</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>turbiditet</td>
      <td>Angir gjennomsnittlig partikkelinnhold [NTU]<br />Average particle content</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Lengde</td>
      <td>Total lengde av borehullets forløp, tilsvarer dyp ved vertikal boring [m]<br />Total length of the investigation in the physical borehole, the same as depth in a vertical borehole</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>grunnvann<wbr />Observasjon<wbr />Kode</td>
      <td>Observasjonskoder for grunnvann</td>
      <td><a href="#kodeliste-grunnvannobservasjonkode">Grunnvann<wbr />Observasjon<wbr />Kode</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>er<wbr />Gyldig</td>
      <td>Gyldighet av data, hvis falsk så er det kun til informasjon<br />validity of data, if false only to be used as information</td>
      <td>boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>grunnvannmaling</td>
      <td>grunnvannmaling</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhører<wbr />Grunnvannmaling</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td>tilhørerGrunnvannmaling &gt; Grunnvannmåling-title</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### 3.d) GrunnvannMåling (metode)

Måling av grunnvannstand i felt<br />Measurement of the ground water table in the field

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
      <td>lokalid</td>
      <td>lokalid<br />OGC-rolle: id</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>Unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>Lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>Navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br />Eksempel: NO for Norge.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>Identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>Lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m]<br />Distance measured from the top of  the curve describing the borehole geometry</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>Lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m]<br />Distance measured from the top of  the curve describing the borehole geometry</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>insitu<wbr />Test<wbr />Start<wbr />Tidspunkt</td>
      <td>Tidspunkt for start av in situ prøvningen<br />Start time for in situ testing<br />OGC-rolle: primary-instant</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>insitu<wbr />Test<wbr />Slutt<wbr />Tidspunkt</td>
      <td>Tidspunkt for stopp av in situ prøvningen<br />Stop time for in situ testing</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>er<wbr />Langtidsobservasjon</td>
      <td>Indikerer varighet av måleperiode ved langtidsmåling<br />Indicates duration of the test period in long-term measurements</td>
      <td>boolean</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>filter<wbr />Dyp</td>
      <td>Dybde til midten av filteret i forhold til rørTopp [m]<br />depth to center of filter in relation to height at top of pipe [m]</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>filter<wbr />Lengde</td>
      <td>Lengde av filter i målerør [m]<br />Length of the filter in measurement tube</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>filter<wbr />Type</td>
      <td>Type filter i målerør<br />Type of filter in measurement tube</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>grunnvann<wbr />Akvifer</td>
      <td>Type og størrelse av grunnvannsreservoir<br />Type and size of groundwater reservoir</td>
      <td><a href="#kodeliste-grunnvannakvifer">Grunnvann<wbr />Akvifer</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>rør<wbr />Bunn</td>
      <td>Nivå (høyde) for bunn av målerør [m]<br />Level (height) for the base of the measurement tube</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>rør<wbr />Topp</td>
      <td>Nivå (høyde) for topp av målerør [m]<br />Level (height) for the top of the measurement tube</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>rør<wbr />Type</td>
      <td>Type målerør for utførelse av hydraulisk måling<br />type of measurement tube for performance of groundwater measurements</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhører<wbr />GBU</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td>tilhørerGBU &gt; GeotekniskBorehull-title</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>grunnvann<wbr />Observasjon</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### 3.e) KjernePrøve (metode)

Kjerneprøve tatt i faste masser eller løst berg<br />Core sample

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
      <td>lokalid</td>
      <td>lokalid<br />OGC-rolle: id</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>Unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>Lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>Navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br />Eksempel: NO for Norge.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>Identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>Lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m]<br />Distance measured from the top of  the curve describing the borehole geometry</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>Lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m]<br />Distance measured from the top of  the curve describing the borehole geometry</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prøvetype</td>
      <td>Klassifisering av fysisk prøvemateriale, avhengig av type prøvetaking og jordart<br />Classification of sampled material, depending on type of sampling and soil type</td>
      <td><a href="#kodeliste-prøvetype">Prøvetype</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>densitet<wbr />Prøvetaking</td>
      <td>Vekt pr. volumenhet [kg/m3]<br />weight by unit of space (kg/m3)</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>miljøteknisk<wbr />Undersøkelse</td>
      <td>Beskrivelse og resultater fra miljøteknisk undersøkelse<br />Description and results from environmental investigation</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Lengde<wbr />Til<wbr />Berg</td>
      <td>Dybde til bergoverflaten som ikke er målt men basert på tolkning<br />Depth to the rock surface based on interpretation and not measurements</td>
      <td>Borlengde<wbr />Til<wbr />Berg<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Kvalitet</td>
      <td>Beskriver om dybden til berg er antatt eller påvist med en sikker metode<br /><br />Defines the quality of the depth information either assumed or confirmed by a secure method</td>
      <td><a href="#kodeliste-borlengdekvalitet">Borlengde<wbr />Kvalitet</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Til<wbr />Berg</td>
      <td>Dybde til fjell som ikke er målt men basert på tolkning [m]<br /><br />Depth to bedrock based on interpretation</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhører<wbr />GBU</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td>tilhørerGBU &gt; GeotekniskBorehull-title</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### 3.f) KombinasjonSondering (metode)

Kombinasjon av boremetodene totalsondering og fjellkontrollboring som gjør det mulig å bore både i løsmasse og berg<br />Combination of the boring methods rotary pressure sounding and rock control boring which enables drilling in both soils and rock.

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
      <td>lokalid</td>
      <td>lokalid<br />OGC-rolle: id</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>Unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>Lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>Navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br />Eksempel: NO for Norge.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>Identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>Lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m]<br />Distance measured from the top of  the curve describing the borehole geometry</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>Lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m]<br />Distance measured from the top of  the curve describing the borehole geometry</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>torv<wbr />Tykkelse</td>
      <td>Tykkelse på torvlag i meter [m]<br />Thickness of peat in meter</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Lengde<wbr />IBerg</td>
      <td>Boret dybde til bergoverflaten [m]<br />Drilled depth to the rock surface</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Lengde<wbr />Til<wbr />Berg</td>
      <td>Dybde til bergoverflaten som ikke er målt men basert på tolkning [m]<br />Depth to the rock surface based on interpretation and not measurements</td>
      <td>Borlengde<wbr />Til<wbr />Berg<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Kvalitet</td>
      <td>Beskriver om dybden til berg er antatt eller påvist med en sikker metode<br /><br />Defines the quality of the depth information either assumed or confirmed by a secure method</td>
      <td><a href="#kodeliste-borlengdekvalitet">Borlengde<wbr />Kvalitet</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- borlengde<wbr />Til<wbr />Berg</td>
      <td>Dybde til fjell som ikke er målt men basert på tolkning [m]<br /><br />Depth to bedrock based on interpretation</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>maks<wbr />Last</td>
      <td>Maksimal nedpressingskraft registrert på overflaten [kN]<br />Maximum penetration force recorded on the surface</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhører<wbr />GBU</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td>tilhørerGBU &gt; GeotekniskBorehull-title</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kombinasjon<wbr />Sondering<wbr />Observasjon</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### 4.d) KombinasjonSonderingData (måledata)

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
      <td>lokalid</td>
      <td>lokalid<br />OGC-rolle: id</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>anvendt<wbr />Last</td>
      <td>Anvendt nedpressingskraft registrert på overflaten under sonderingen [kN]<br />Applied penetration force recorded on the surface</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Lengde</td>
      <td>Boret dybde i forhold til terrengoverflaten eller annet angitt referansenivå [m]<br />Drilled depth related to the terrain surface or any other given reference level</td>
      <td>number</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>dreie<wbr />Moment</td>
      <td>Anvendt dreiemoment på borstrengen ved penetrasjon og rotasjon av stangsystemet [kNm]<br />Torque applied on the rod system during penetration and rotation of the drill string</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>nedpressing<wbr />Hastighet</td>
      <td>Penetrasjonshastighet for stangsystemet ved nedpressing [m/min]<br />Penetration of the rod system per unit time (rate of penetration)</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>nedpressing<wbr />Kraft</td>
      <td>Nedpressingskraft påført stangsystemet ved penetrasjon og rotasjon av borstrengen [kN]<br />Penetration force applied on the rod system during penetration and rotation of the drill string</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>nedpressing<wbr />Tid</td>
      <td>Tidsregistrering under nedpressing av stangsystemet, målt per meter [sek/m]<br />Time record during penetration of the rod system, referring to the previous depth</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>observasjon<wbr />Kode</td>
      <td>Observasjonskoder for markering av hendelser i sonderingen. Kodene er (0..*) tallkoder gitt i en tekststreng med mellomrom mellom hver kode hvis mer enn 1. Kodene er beskrevet i kodelisten GeotekniskBoreObservasjonskode.<br />Observation codes for marking of incidents during sounding. The codes are (0..*) numeric codes given in a text string with spaces between each code if more than 1. The codes are described in the code  list GeotekniskBoreObservasjonskode.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>observasjon<wbr />Merknad</td>
      <td>Merknad til observasjoner i sonderingen<br />Remarks to observations made during sounding</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>rotasjon<wbr />Hastighet</td>
      <td>Antall omdreininger av stangsystemet per tidsenhet ved penetrasjon av borstrengen [omdr/min]<br />Number of turns of the rod system per time unit during penetration of the drill string</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>slag<wbr />Frekvens</td>
      <td>Slagfrekvens ved anvendelse av slag på borstrengen i fjellkontrollmodus, angitt ved antall slag per tidsenhet [slag/min]<br />Stroke frequency during application of strokes on the drill string in rock control mode, defined by the number of strokes per time unit</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>spyle<wbr />Mengde</td>
      <td>Volum spylevæske ved anvendelse av spyling gjennom borkronen i fjellkontrollmodus [l/min]<br />Volume of flushing fluid when flushing through the drill bit in rock control mode</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>spyle<wbr />Trykk</td>
      <td>Trykk på spylevæske ved anvendelse av spyling gjennom borkronen i fjellkontrollmodus [MPa]<br />Pressure in the flushing fluid through the drill bit in rock control mode</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kombinasjon<wbr />Sondering</td>
      <td>kombinasjonSondering</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhører<wbr />Kombinasjon<wbr />Sondering</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td>tilhørerKombinasjonSondering &gt; KombinasjonSondering-title</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### 3.g) MiljøUndersøkelse (metode)

Miljøundersøkelse<br />Environmental investigation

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
      <td>lokalid</td>
      <td>lokalid<br />OGC-rolle: id</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>Unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>Lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>Navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br />Eksempel: NO for Norge.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>Identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>Lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m]<br />Distance measured from the top of  the curve describing the borehole geometry</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>Lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m]<br />Distance measured from the top of  the curve describing the borehole geometry</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prøvetype</td>
      <td>Klassifisering av fysisk prøvemateriale, avhengig av type prøvetaking og jordart<br />Classification of sampled material, depending on type of sampling and soil type</td>
      <td><a href="#kodeliste-prøvetype">Prøvetype</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>densitet<wbr />Prøvetaking</td>
      <td>Vekt pr. volumenhet [kg/m3]<br />weight by unit of space (kg/m3)</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>miljøteknisk<wbr />Undersøkelse</td>
      <td>Beskrivelse og resultater fra miljøteknisk undersøkelse<br />Description and results from environmental investigation</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhører<wbr />GBU</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td>tilhørerGBU &gt; GeotekniskBorehull-title</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### 4.e) PoretrykkDatainsitu (måledata)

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
      <td>lokalid</td>
      <td>lokalid<br />OGC-rolle: id</td>
      <td>integer</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>boret<wbr />Dybde</td>
      <td>Boret dybde i forhold til terrengoverflaten eller annet angitt referansenivå [m]<br />Depth below the terrain surface or any other given reference level<br /><br />depth from zero level, the z value of investigation start point is 0. drilling depth[m]</td>
      <td>number</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>enhetsvekt</td>
      <td></td>
      <td>number</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>observasjon<wbr />Kode</td>
      <td>Observasjonskoder for markering av hendelser i poretrykksmålingen. Kodene er (0..*) tallkoder gitt i en tekststreng med mellomrom mellom hver kode hvis mer enn 1. Kodene er beskrevet i kodelisten GeotekniskBoreObservasjonskode.<br />Observation codes for marking of incidents during pore pressure measurements. The codes are (0..*) numeric codes given in a text string with spaces between each code if more than 1. The codes are described in the code list GeotekniskBoreObservasjonskode.</td>
      <td><a href="#kodeliste-observasjonkode">Observasjon<wbr />Kode</a><br />(enumerering)</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>observasjon<wbr />Merknad</td>
      <td>Merknad til observasjoner i poretrykksmålingen<br />Remarks to observations made during pore pressure measurements</td>
      <td>string</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>poretrykk</td>
      <td>Vanntrykket i porevannet i grunnen, med atmosfæretrykket som referanse [kPa]<br />Pore water pressure in the ground, with the atmospheric pressure as reference</td>
      <td>number</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>boret<wbr />Lengde</td>
      <td>Total lengde av borehullets forløp, tilsvarer dyp ved vertikal boring [m]<br />Total length of the investigation in the physical borehole, the same as depth in a vertical borehole</td>
      <td>number</td>
      <td>1..*</td>
    </tr>
    <tr>
      <td>tyngde</td>
      <td>Tyngde pr. volumenhet [kN/m3]<br />Gravity by unit of space (kN/m3)</td>
      <td>number</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>trykk<wbr />Sondering</td>
      <td>trykkSondering</td>
      <td>string</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>tilhører<wbr />Trykk<wbr />Sondering</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td>tilhørerTrykkSondering &gt; TrykkSondering-title</td>
      <td>string</td>
      <td>0..*</td>
    </tr>
  </tbody>
</table>

#### 3.h) StatiskSondering (metode)

Sonderingstype som brukes for å bestemme lagdeling i løsmasser og dybde til fast grunn, og utføres med en konstant nedpressingshastighet og rotasjonshatighet.<br />Sounding method used for identification of soil stratification and depth to firm layers, performed with constant penetration and rotation rate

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
      <td>lokalid</td>
      <td>lokalid<br />OGC-rolle: id</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>Unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>Lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>Navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br />Eksempel: NO for Norge.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>Identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>Lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m]<br />Distance measured from the top of  the curve describing the borehole geometry</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>Lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m]<br />Distance measured from the top of  the curve describing the borehole geometry</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>torv<wbr />Tykkelse</td>
      <td>Tykkelse på torvlag i meter [m]<br />Thickness of peat in meter</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>telenivå</td>
      <td>Dybde for angivelse av telefront ved sondering i frosset jord [m]<br />Depth to frost front for sounding in frozen soils</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhører<wbr />GBU</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td>tilhørerGBU &gt; GeotekniskBorehull-title</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>statisk<wbr />Sondering<wbr />Observasjon</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### 4.f) StatiskSonderingData (måledata)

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
      <td>lokalid</td>
      <td>lokalid<br />OGC-rolle: id</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>anvendtlast</td>
      <td>Anvendt nedpressingskraft registrert på overflaten under sonderingen [kN]<br />Applied penetration force recorded on the surface during sounding</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Lengde</td>
      <td>Boret dybde i forhold til terrengoverflaten eller annet angitt referansenivå [m]<br />Drilled depth related to the terrain surface or any other given reference level</td>
      <td>number</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>halve<wbr />Omdreininger</td>
      <td>Antall halve omdreininger av stangsystemet, regnet fra forrige dybde<br />Number of half turns of the rod system, referring to the previous depth</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>med<wbr />Slag</td>
      <td>Markering av slag på borstrengen under sonderingen<br />Marking of strokes on the drill rods during sounding</td>
      <td>boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>nedpressing<wbr />Tid</td>
      <td>Tidsregistrering under nedpressing av stangsystemet, målt per meter [sek/m]<br />time record during penetration of the rod system, referring to the previous depth</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>nedsynkning<wbr />Hastighet</td>
      <td>Nedpressing av stangsystemet per tidsenhet [m/min]<br />Penetration of the rod system per unit time (rate of penetration)</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>observasjon<wbr />Kode</td>
      <td>Observasjonskoder for markering av hendelser i sonderingen. Kodene er (0..*) tallkoder gitt i en tekststreng med mellomrom mellom hver kode hvis mer enn 1. Kodene er beskrevet i kodelisten GeotekniskBoreObservasjonskode.<br />Observation codes for marking of incidents during sounding. The codes are (0..*) numeric codes given in a text string with spaces between each code if more than 1. The codes are described in the code list GeotekniskBoreObservasjonskode.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>observasjon<wbr />Merknad</td>
      <td>Merknad til observasjoner i sonderingen<br />Remarks to observations made during sounding</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>rotasjon<wbr />Hastighet</td>
      <td>Antall omdreininger av stangsystemet per tidsenhet ved penetrasjon av borstrengen [omdr/min]<br />Number of turns of the rod system per time unit, during penetration of the drill string</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>har<wbr />Rotasjon</td>
      <td>Gets or sets the has turning, that indicates if rotation is logged while penetration of soil.<br />@value The has turning.</td>
      <td>boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>side<wbr />Friksjon</td>
      <td>Gets or sets the sleeve friction, the measured sleeve friction during penetration of the probe (friction sleeve force divided by area of the friction sleeve [kPa].</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>slag<wbr />Frekvens</td>
      <td>Slagfrekvens ved anvendelse av slag på borstrengen i fjellkontrollmodus, angitt ved antall slag per tidsenhet [slag/m]</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>statisk<wbr />Sondering</td>
      <td>statiskSondering</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhører<wbr />Statisk<wbr />Sondering</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### 3.i) Trykksondering (metode)

Penetrasjon av en trykksonde på enden av en serie med sylindriske trykksonderingsstenger ned i grunnen med konstant hastighet, brukes for å bestemme lagdeling og jordart i løsmasser, samt mekaniske egenskaper for jorden<br />Penetration of a probe at the end of a series with cylindrical rods into the ground at the constant rate of penetration, used to determine stratification and soil type, together with mechanical properties of the soil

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
      <td>lokalid</td>
      <td>lokalid<br />OGC-rolle: id</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>Unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>Lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>Navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br />Eksempel: NO for Norge.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>Identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>Lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m]<br />Distance measured from the top of  the curve describing the borehole geometry</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>Lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m]<br />Distance measured from the top of  the curve describing the borehole geometry</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>insitu<wbr />Test<wbr />Start<wbr />Tidspunkt</td>
      <td>Tidspunkt for start av in situ prøvningen<br />Start time for in situ testing<br />OGC-rolle: primary-instant</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>insitu<wbr />Test<wbr />Slutt<wbr />Tidspunkt</td>
      <td>Tidspunkt for stopp av in situ prøvningen<br />Stop time for in situ testing</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>alpha</td>
      <td>Arealforhold for trykksonde for korreksjon av målt spissmotstand for poretrykkseffekter<br />Area ratio for CPT probe for correction of measured cone resistance for pore pressure effects</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>cpt<wbr />Korreksjons<wbr />Faktor</td>
      <td>?�vrige faktorer for korreksjon av trykksonderingsdata, for eksempel korreksjon av målt sidefriksjon<br />Other factors for correction of CPT data, for example correction of measured sleeve friction</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>filter<wbr />Type</td>
      <td>Type filter for måling av poretrykk (porøst filter, ferdigmettet, spaltefilter)<br />Type of filter for measurement of pore pressure (porous filter, pre-saturated filter, slot filter)</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>initiell<wbr />Spissmotstand</td>
      <td>Referanseverdi for spissmotstand ved start av måling (eksempel ved start dissipasjonstest) [MPa]<br />Reference value cone resistance at the start of the test (e.g. at the start of a dissipation test)</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>metnings<wbr />Medium</td>
      <td>Medium som benyttes for metting av målesystem for poretrykk<br />Medium used for saturation of measuring system for pore pressure</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>nedpressings<wbr />Kapasitet</td>
      <td>Kapasitet for anvendt nedpressingsutstyr [kN]<br />Capacity for applied thrust machine</td>
      <td><a href="#kodeliste-nedpressingskapasitet">Nedpressings<wbr />Kapasitet</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>nedpressnings<wbr />Hastighet</td>
      <td>Nedpressingshastighet ved penetrasjon av trykksonderingsstenger (standard er 20 mm/s ± 5 mm/s) [mm/s]<br />Rate of penetration for rod system (standard is 20 mm/s ± 5 mm/s)</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>nullpunkts<wbr />Korreksjon</td>
      <td>Korreksjon for registrert nullpunktsavvik før og etter sondering<br />Correction for recorded zero load drift before and after sounding</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>rør<wbr />Kappe<wbr />Korreksjons<wbr />Faktor</td>
      <td>Korreksjonsfaktor for bruk av friksjonsreduksjonsring<br />Correction factor for use of friction reducer</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>sidefriksjon<wbr />Korreksjon</td>
      <td>Korreksjon av målt sidefriksjon på grunn av poretrykkseffekter<br />Correction of measured sleeve friction due to pore pressure effects</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>sonde<wbr />Identifikasjon</td>
      <td>Identifikasjon av trykksonde ved hjelp av ID-nummer<br />Identification of probe by an ID-number</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>sonde<wbr />Kalibrering<wbr />Dato</td>
      <td>Dato for kalibrering av trykksonde, oppgis på kalibreringssertifikat<br />Date for calibration of probe, given on the calibration certificate</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>sonde<wbr />Kvalitet<wbr />Klasse</td>
      <td>Kvalitetsklasse for målenøyaktighet for en trykksonde ved gjennomføring av anbefalt prøvingsprosedyre<br />Application class for test accuracy for test performance according to a recommended test procedure</td>
      <td><a href="#kodeliste-sondekvalitetklasse">Sonde<wbr />Kvalitet<wbr />Klasse</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>spiss<wbr />Korreksjon<wbr />Faktor</td>
      <td>Korreksjonsfaktor for trykksonde ved korreksjon av målt spissmotstand for poretrykkseffekter<br />Correction factor for measured cone resistance for pore pressure effects</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>spiss<wbr />Type</td>
      <td>Type trykksonde, avhengig av størrelse og instrumentering<br />Type of probe, depending on size and instrumentation</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>atmosferisk<wbr />Trykk<wbr />Korreksjon</td>
      <td>Gets or sets the atmospheric pressure correction [MPa].<br />@value The atmospheric pressure correction.</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>hylse<wbr />Radie<wbr />Korreksjon</td>
      <td>Gets or sets the sleeve distance correction [m].<br />@value The sleeve distance correction.</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhører<wbr />GBU</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td>tilhørerGBU &gt; GeotekniskBorehull-title</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>in<wbr />Situ<wbr />Poretrykk<wbr />Observasjon</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>trykksondering<wbr />Observasjon</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### 4.g) TrykkSonderingData (måledata)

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
      <td>lokalid</td>
      <td>lokalid<br />OGC-rolle: id</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>anvendt<wbr />Last</td>
      <td>Anvendt last på overflaten for nedpressing av trykksonde med stenger [kN]<br />Applied thrust load on the surface for penetration of the test rods and probe</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Dybde</td>
      <td>Boret dybde i forhold til terrengoverflaten eller annet angitt referansenivå [m]<br />Depth below the terrain surface or any other given reference level</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>boret<wbr />Lengde</td>
      <td>Lengde langs borehullets forløp, tilsvarer dyp ved vertikal boring [m]<br />Length along the physical borehole, the same as depth in a vertical borehole</td>
      <td>number</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>friksjon</td>
      <td>Målt sidefriksjon ved nedpressing av trykksonde (friksjonskraft dividert med areal av friksjonshylse) [kPa]<br />Measured sleeve friction during penetration of the probe (friction sleeve force divided by area of the friction sleeve)</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>helning</td>
      <td>Vinkelavvik mellom nedpressingsretning for trykksonde og vertikalaksen [°]<br />Deviation between the penetration axis and the vertical axis</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>initielt<wbr />Poretrykk</td>
      <td>Initielt poretrykk ved start av dissipasjonstest i CPTU [kPa]<br />Initial pore pressure at the start of the dissipation test in CPTU</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>resistivitet</td>
      <td>Elektrisk motstand når den går gjennom et materiale, måles ved gjennomføring av RCPTU-forsøk. Måles i [Ωm] (ohm-meter).<br />Electrical resistivity, measured in a RCPTU-test (Ωm)</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>korrigert<wbr />Friksjon</td>
      <td>Korrigert sidefriksjon ved nedpressing av trykksonde (friksjonskraft dividert med areal av friksjonshylse, korrigert for poretrykkseffekter) [MPa]<br />Corrected sleeve friction during penetration of the probe (friction sleeve force divided by area of the friction sleeve, corrected for pore pressure effects)</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>korrigert<wbr />Nedpressnings<wbr />Kraft</td>
      <td>Korrigert last på overflaten for nedpressing av trykksonde med stenger [kN]<br />Corrected load on the surface for penetration of the test rods and probe</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>nedpressing<wbr />Hastighet</td>
      <td>Nedpressingsdistanse for trykksonde per tidsenhet (standard er 2 cm/sek) [m/min]<br />Penetration rate for probe (2 cm/sec)</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>nedpressings<wbr />Kraft</td>
      <td>Anvendt last på overflaten for nedpressing av trykksonde med stenger [kN]<br />Applied thrust load on the surface for penetration of the test rods and probe</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>nedpressings<wbr />Tid</td>
      <td>Tid for nedpressing av sonden til ønsket eller annen angitt dybde, regnet fra forrige dybde [sek]<br />Time for penetration of the probe to the requested or any other given depth. Referring to the previous depth</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>observasjon<wbr />Kode</td>
      <td>Observasjonskoder for markering av hendelser i trykksonderingen. Kodene er (0..*) tallkoder gitt i en tekststreng med mellomrom mellom hver kode hvis mer enn 1. Kodene er beskrevet i kodelisten GeotekniskBoreObservasjonskode.<br />Observation codes for marking of incidents during penetration. The codes are (0..*) numeric codes given in a text string with spaces between each code if more than 1. The codes are described in the code list GeotekniskBoreObservasjonskode.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>observasjon<wbr />Merknad</td>
      <td>Merknad til observasjoner i trykksonderingen<br />Remarks to observations made during penetration</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>poretrykk</td>
      <td>Vanntrykket i porevannet i grunnen, med atmosfæretrykket som referanse [kPa]<br />The pressure in the pore water, with the atmospheric pressure as reference</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>skjærbølge<wbr />Hastighet</td>
      <td>Hastighet til s-bølge [m/s]<br />Velocity of s-wave</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>temperatur</td>
      <td>Temperatur i jord og/eller luft ved gjennomføring av trykksonderingen [°C]<br />Temperature in soil and/or air during the testing</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>nedpressing<wbr />Trykk</td>
      <td>Målt spissmotstand ved nedpressing av trykksonde (spisskraft dividert med tverrsnittsareal av trykksonde) [MPa]<br />Measured cone resistance during penetration of the probe (point load divided by cross-sectional area of probe) [MPa].</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>trykk<wbr />Sondering</td>
      <td>trykkSondering</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhører<wbr />Trykk<wbr />Sondering</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td>tilhørerTrykkSondering &gt; TrykkSondering-title</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### 3.j) Vingeboring (metode)

Undersøkelse for måling av in situ udrenert skjærfasthet for uforstyrret og omrørt materiale i kohesjonsjordarter<br />Investigation for measurements of in situ undrained shear strength for undisturbed and remoulded material in cohesive soils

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
      <td>lokalid</td>
      <td>lokalid<br />OGC-rolle: id</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>Unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>Lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>Navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br />Eksempel: NO for Norge.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>Identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fra<wbr />Borlengde</td>
      <td>Lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m]<br />Distance measured from the top of  the curve describing the borehole geometry</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>til<wbr />Borlengde</td>
      <td>Lengde målt fra toppen av kurven/linja som beskriver borehullforløpet [m]<br />Distance measured from the top of  the curve describing the borehole geometry</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>insitu<wbr />Test<wbr />Start<wbr />Tidspunkt</td>
      <td>Tidspunkt for start av in situ prøvningen<br />Start time for in situ testing<br />OGC-rolle: primary-instant</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>insitu<wbr />Test<wbr />Slutt<wbr />Tidspunkt</td>
      <td>Tidspunkt for stopp av in situ prøvningen<br />Stop time for in situ testing</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>vannstand<wbr />IBorehull</td>
      <td>Vannstand i borehull etter vingeboring i felt<br />water level in a borehole after vane testing</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>vinge<wbr />Diameter</td>
      <td>Diameter for vingekors [mm]<br />Diameter of the vane</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>vinge<wbr />Høyde</td>
      <td>Høyde for vingekors [mm]<br />Height of the vane</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>vinge<wbr />Identitet</td>
      <td>Identifikasjon for anvendt vingeborutstyr<br />Identification of applied vane test equipment</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tilhører<wbr />GBU</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td>tilhørerGBU &gt; GeotekniskBorehull-title</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>vingeboring<wbr />Observasjon</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### 4.h) VingeboringData (måledata)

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
      <td>lokalid</td>
      <td>lokalid<br />OGC-rolle: id</td>
      <td>integer</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>boret<wbr />Dybde</td>
      <td>Boret dybde i forhold til terrengoverflaten eller annet angitt referansenivå [m]<br />Depth below the terrain surface or any other given reference level<br />depth from zero level, the z value of investigation start point is 0. drilling depth[m]</td>
      <td>number</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>effektiv<wbr />Densitet</td>
      <td>Densitet for jordlagene, redusert for oppdriftseffekter [kg/m3]<br />Density for soil layers, reduced for buoyancy effects</td>
      <td>number</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>korrigert<wbr />Skjærfasthet</td>
      <td>Skjærfasthet korrigert for plastisitet og effektivt overlagringstrykk [kPa]<br />Shear strength corrected for plasticity and effective overburden stress</td>
      <td>number</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>observasjon<wbr />Kode</td>
      <td>Observasjonskoder for markering av hendelser i vingeboringen. Kodene er (0..*) tallkoder gitt i en tekststreng med mellomrom mellom hver kode hvis mer enn 1. Kodene er beskrevet i kodelisten GeotekniskBoreObservasjonskode.<br />Observation codes for marking of incidents during vane testing. The codes are (0..*) numeric codes given in a text string with spaces between each code if more than 1. The codes are described in the code list GeotekniskBoreObservasjonskode.</td>
      <td>string</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>observasjon<wbr />Merknad</td>
      <td>Merknad til observasjoner i vingeboringen<br />Remarks to observations made during vane testing</td>
      <td>string</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>omrørt<wbr />Skjærfasthet</td>
      <td>Skjærfasthet for en kohesjonsjordart med fullstendig omrørt struktur [kPa]<br />Shear strength for a cohesive soil with completely remoulded structure</td>
      <td>number</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>omrørt<wbr />Torsjon<wbr />Moment</td>
      <td>Målt vridningsmoment ved måling av vingeborrotasjon i en kohesjonsjordart med fullstendig omrørt struktur [kNm]<br />Measured torque during vane rotation in cohesive soil with completely remoulded structure</td>
      <td>number</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>sensitivitet</td>
      <td>Forholdet mellom uforstyrret og omrørt udrenert skjærfasthet for kohesjonsjord<br />Ratio between undisturbed and remoulded undrained shear strength for cohesive soil</td>
      <td>number</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>uomrørt<wbr />Skjærfasthet</td>
      <td>Skjærfasthet for en kohesjonsjordart med uforstyrret, intakt struktur [kPa]<br />Shear strength for a cohesive soil with intact, undisturbed structure</td>
      <td>number</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>uomrørt<wbr />Torsjon<wbr />Moment</td>
      <td>Målt vridningsmoment ved måling av vingeborrotasjon i en kohesjonsjordart med uforstyrret, intakt struktur [kNm]<br />Measured torque during vane rotation in cohesive soil with intact, undisturbed structure</td>
      <td>number</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>boret<wbr />Lengde</td>
      <td>Total lengde av borehullets forløp, tilsvarer dyp ved vertikal boring [m]<br />Total length of the investigation in the physical borehole, the same as depth in a vertical borehole</td>
      <td>number</td>
      <td>1..*</td>
    </tr>
    <tr>
      <td>plastisitet<wbr />Indeks</td>
      <td>Numerisk forskjell mellom flyte- og plastisitetsgrense for finstoffholdige jordarter, angir utstrekningen på det plastiske området for jordarten i prosent vanninnhold [%]<br />Gets or sets the index of the plasticy, the difference between the liquid and plastic limits for a remoulded clay sample, which defines the plastic area of the clay in % water content</td>
      <td>number</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>vingeboring</td>
      <td>vingeboring</td>
      <td>string</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>tilhører<wbr />Vingeboring</td>
      <td></td>
      <td>Link<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- href</td>
      <td></td>
      <td>uri-reference (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- rel</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- type</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- title</td>
      <td>tilhørerVingeboring &gt; Vingeboring-title</td>
      <td>string</td>
      <td>0..*</td>
    </tr>
  </tbody>
</table>

### Kodelister

#### <a id="kodeliste-målemetode"></a>«Enumeration» Målemetode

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
      <td></td>
      <td></td>
      <td>10</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>11</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>12</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>13</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>14</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>15</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>18</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>19</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>20</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>21</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>22</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>23</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>24</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>30</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>31</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>32</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>33</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>34</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>35</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>36</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>40</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>41</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>42</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>43</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>44</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>45</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>46</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>50</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>51</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>52</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>53</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>54</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>55</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>56</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>60</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>61</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>62</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>63</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>64</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>65</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>66</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>67</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>68</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>69</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>70</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>71</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>72</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>73</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>74</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>77</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>78</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>79</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>80</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>81</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>82</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>90</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>91</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>92</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>93</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>94</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>95</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>96</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>97</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>99</td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-målemetodehøyde"></a>«Enumeration» MålemetodeHøyde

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
      <td></td>
      <td></td>
      <td>10</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>11</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>12</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>13</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>14</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>15</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>18</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>19</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>20</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>21</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>22</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>23</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>24</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>36</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>60</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>61</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>62</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>63</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>64</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>66</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>67</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>68</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>69</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>70</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>74</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>78</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>79</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>90</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>91</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>92</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>93</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>94</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>95</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>96</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>99</td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-borlengdekvalitet"></a>«Enumeration» BorlengdeKvalitet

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
      <td></td>
      <td></td>
      <td>1</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>2</td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-høydereferanse"></a>«Enumeration» HøydeReferanse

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
      <td></td>
      <td></td>
      <td>5776</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>5941</td>
    </tr>
    <tr>
      <td>Ukjent</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-stoppkode"></a>«Enumeration» StoppKode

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
      <td></td>
      <td></td>
      <td>0</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>88</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>89</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>90</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>91</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>92</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>93</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>94</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>95</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>96</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>97</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>98</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>99</td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-array"></a>«Enumeration» array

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
      <td></td>
      <td></td>
      <td>0</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>1</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>2</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>3</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>4</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>5</td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-kvikkleirepåvisning"></a>«Enumeration» KvikkleirePåvisning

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
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>AntattIkkeKvikk</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>IkkeVurdert</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Sikker</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Usikker</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-geotekniskmetode"></a>«Enumeration» GeotekniskMetode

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
      <td></td>
      <td></td>
      <td>1</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>10</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>11</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>12</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>13</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>14</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>15</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>16</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>17</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>18</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>19</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>2</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>20</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>21</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>22</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>23</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>24</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>25</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>26</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>27</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>28</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>29</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>3</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>30</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>31</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>32</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>33</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>34</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>35</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>36</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>37</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>38</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>39</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>4</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>40</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>41</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>42</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>43</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>44</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>45</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>46</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>47</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>48</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>49</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>5</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>50</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>51</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>6</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>7</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>8</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>9</td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-dokumenttype"></a>«Enumeration» DokumentType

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
      <td>AssessmentReport</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>BoreHoleAttachment</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>DigitizedDwg</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>DigitizedImage</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Drawing</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>GeoReport</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Image</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>LabReport</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Model</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>NotSpecified</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>PlanPdf</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>PlanSymbolImage</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>ProfileImage</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>ProfilePdf</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>RawdataFile</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-geotekniskfeltundersmetode"></a>«Enumeration» GeotekniskFeltUndersMetode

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
      <td></td>
      <td></td>
      <td>21</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>42</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>54</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>55</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>56</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>57</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>58</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>61</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>63</td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-feltunderstype"></a>«Enumeration» FeltundersType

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
      <td></td>
      <td></td>
      <td>10</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>20</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>30</td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-tolkningmetode"></a>«Enumeration» TolkningMetode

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
      <td></td>
      <td></td>
      <td>10</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>20</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>30</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>40</td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-prøvetype"></a>«Enumeration» Prøvetype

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
      <td></td>
      <td></td>
      <td>1</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>2</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>3</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>4</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>5</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>6</td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-lagposisjon"></a>«Enumeration» LagPosisjon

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
      <td></td>
      <td></td>
      <td>0</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>1</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>2</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>3</td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-klassifiseringmetode"></a>«Enumeration» KlassifiseringMetode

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
      <td></td>
      <td></td>
      <td>0</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>1</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>2</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>3</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>4</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>5</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>6</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>7</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>8</td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-hovedlagklassifiseringskode"></a>«Enumeration» HovedLagKlassifiseringsKode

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
      <td></td>
      <td></td>
      <td>0</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>1</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>10</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>11</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>12</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>13</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>14</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>15</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>16</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>17</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>18</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>19</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>2</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>20</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>21</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>22</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>23</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>24</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>25</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>26</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>27</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>28</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>29</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>3</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>30</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>31</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>32</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>33</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>34</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>35</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>36</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>37</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>38</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>39</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>4</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>40</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>5</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>6</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>7</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>8</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>9</td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-representasjonkvalitet"></a>«Enumeration» RepresentasjonKvalitet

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
      <td></td>
      <td></td>
      <td>0</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>10</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>20</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>30</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>40</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>42</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>45</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>50</td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-grunnvannobservasjonkode"></a>«Enumeration» GrunnvannObservasjonKode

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
      <td></td>
      <td></td>
      <td>0</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>1</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>2</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>3</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>4</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>5</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>6</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>7</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>8</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>9</td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-grunnvannakvifer"></a>«Enumeration» GrunnvannAkvifer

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
      <td></td>
      <td></td>
      <td>0</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>1</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>2</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>3</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>4</td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-observasjonkode"></a>«Enumeration» ObservasjonKode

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
      <td></td>
      <td></td>
      <td>1</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>10</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>11</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>12</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>13</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>14</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>15</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>16</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>17</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>18</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>19</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>2</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>20</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>21</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>22</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>23</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>24</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>25</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>26</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>27</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>28</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>29</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>3</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>30</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>31</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>32</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>36</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>37</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>38</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>39</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>4</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>41</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>42</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>43</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>44</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>46</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>47</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>48</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>49</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>5</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>50</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>51</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>52</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>53</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>54</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>55</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>56</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>57</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>58</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>59</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>6</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>60</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>61</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>62</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>63</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>64</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>65</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>66</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>7</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>8</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>9</td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-nedpressingskapasitet"></a>«Enumeration» NedpressingsKapasitet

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
      <td></td>
      <td></td>
      <td>10</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>100</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>50</td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-sondekvalitetklasse"></a>«Enumeration» SondeKvalitetKlasse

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
      <td></td>
      <td></td>
      <td>1</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>2</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>3</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>4</td>
    </tr>
  </tbody>
</table>
