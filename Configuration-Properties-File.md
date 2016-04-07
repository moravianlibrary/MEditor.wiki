How to set your configuration.properties file

syntax: parameter=value1, value2, ...


# Parameters

<table>
  <tr><td>Parameter</td><td>Description</td><td>Default values</td></tr>
  <tr><td><b>inputQueue</b></td><td>The path to the scanned images with subdirectories named same as documentTypes</td><td></td></tr>
  <tr><td><b>imageServer.internal</b></td><td>Whether the internal imageserver is used (values: false, true)</td><td>false</td></tr>
  <tr><td><b>imageServer.url</b></td><td>The URL of a imageserver (if is any imageserver used)</td><td></td></tr>
  <tr><td><b>imageServer.known</b></td><td>The path to the image server directory where data with known sysno is stored (if is any imageserver used)</td><td></td></tr>
  <tr><td><b>imageServer.unknown</b></td><td>The path to image server directory where data with unknown sysno is stored (if is any imageserver used)</td><td></td></tr>
  <tr><td><b>djatoka.home</b></td><td>The scan Djatoka home path</td><td></td></tr>
  <tr><td><b>editor.home</b></td><td>The editor home path</td><td></td></tr>
  <tr><td><b>imageExtension</b></td><td>The allowed image extensions (values: jpg, JPG, png, tiff, tif, jpeg, jp2, pdf)</td><td>jpg, png, tiff, tif, jpeg</td></tr>
  <tr><td><b>documentTypes</b></td><td>Types of objects being digitalized (values: monograph, periodical, map, manuscript)</td><td>periodical, monograph</td></tr>
  <tr><td><b>guishowInputQueue</b></td><td>Whether the input queue has to be shown(values: false, true)</td><td>true</td></tr>
  <tr><td><b>recentlyModifiedNumber</b></td><td>The number of shown recently modified item</td><td>10</td></tr>
  <tr><td><b>z39.50Profile</b></td><td>The z39.50 profile</td><td>mzk</td></tr>
  <tr><td><b>z39.50Host</b></td><td>The host(s) of z39.50 providers</td><td>aleph.mzk.cz, aleph.muni.cz, sigma.nkp.cz, sigma.nkp.cz</td></tr>
  <tr><td><b>z39.50Port</b></td><td>The used port(s) of z39.50</td><td>9991, 9991, 9909, 9909</td></tr>
  <tr><td><b>z39.50Base</b></td><td>The z39.50 base(s)</td><td>MZK01-UTF, MUB01, SKC, NKC</td></tr>
  <tr><td><b>barcodeLength</b></td><td>The lenght(s) of barcode</td><td>10, 10, 10, 10</td></tr>
  <tr><td><b>oaiUrls</b></td><td>The URL(s) of OAI provider</td><td>http://oai.mzk.cz</td></tr>
  <tr><td><b>oaiIdPrefixes</b></td><td>The ID-prefixes of OAI</td><td>oai:aleph.mzk.cz</td></tr>
  <tr><td><b>oaiBases</b></td><td>The OAI base(s)</td><td>MZK01, MZK03</td></tr>
  <tr><td><b>accessUserPatterns</b></td><td></td><td>{{{**}}}</td></tr>
  <tr><td><b>accessAdminPatterns</b></td><td></td><td>127.{{{**}}}{{{|}}}{{{|}}}localhost</td></tr>
  <tr><td><b>krameriusHost</b></td><td>The kramerius host</td><td></td></tr>
  <tr><td><b>krameriusLogin</b></td><td>The kramerius login</td><td></td></tr>
  <tr><td><b>krameriusPassword</b></td><td>The kramerius password</td><td></td></tr>
  <tr><td><b>fedoraHost</b></td><td>The fedora host</td><td></td></tr>
  <tr><td><b>fedoraLogin</b></td><td>The fedora login</td><td>fedoraAdmin</td></tr>
  <tr><td><b>fedoraPassword</b></td><td>The fedora password</td><td></td></tr>
  <tr><td><b>fedoraVersion</b></td><td>The fedora version</td><td>3.3</td></tr>
  <tr><td><b>httpBasicPass</b></td><td>NOT SUPPORTED</td><td></td></tr>
  <tr><td><b>dbHost</b></td><td>The database host</td><td>localhost</td></tr>
  <tr><td><b>dbPort</b></td><td>The database port</td><td>5432</td></tr>
  <tr><td><b>dbLogin</b></td><td>The database login</td><td>meditor</td></tr>
  <tr><td><b>dbPassword</b></td><td>The database password</td><td></td></tr>
  <tr><td><b>dbName</b></td><td>The database name</td><td>meditor</td></tr>
  <tr><td><b>sshUser</b></td><td>The user for accessing the machine via ssh</td><td>meditor</td></tr>
  <tr><td><b>openIdApiKey</b></td><td>The openId API key (of Janrain service)</td><td>775a3d3ec29deeeaf39e506ff514f39fcb5e434d</td></tr>
  <tr><td><b>openIdApiUrl</b></td><td>The openId API URL (of Janrain service)</td><td>https://rpxnow.com</td></tr>
  <tr><td><b>localhost</b></td><td>Whether is this machine for developing (when the application is ran via hosted mode)</td><td>false</td></tr>
  <tr><td><b>userDirectories</b></td><td>The path to the stored user copies of FOXML or other user things</td><td></td></tr>
  <tr><td><b>genImagesLifetime</b></td><td>The number of days after which will be the generated (converted) images removed</td><td>never</td></tr>
  <tr><td><b>akkaConvertWorkers</b></td><td>NOT SUPPORTED</td><td></td></tr>
  <tr><td><b>akkaOn</b></td><td>NOT SUPPORTED</td><td>false</td></tr>
  <tr><td><b>createIngestInfoXmlFile</b></td><td>NOT SUPPORTED</td><td></td></tr>
  <tr><td><b>imagesDir</b></td><td>The path to the directory where converted images will be stored</td><td>`~/output/`</td></tr>
  <tr><td><b>identities</b></td><td>NOT SUPPORTED YET</td><td>openid</td></tr>
  <tr><td><b>superDevMode</b></td><td>SuperDevMode URL redirect. Use this setting in development (in your IDE run/debug configuration) to enable superDevMode URL redirect</td><td>false</td></tr>
</table>