## Digital Cinema Tools Distribution

Hi and welcome.

This repository collects a bunch of tools related to Digital Cinema and an installer script. See [Setup](https://github.com/wolfgangw/digital_cinema_tools_distribution/wiki/Setup) to install everything required. When you're done see [How to use Digital Cinema Tools](https://github.com/wolfgangw/digital_cinema_tools_distribution/wiki/How-to-use-Digital-Cinema-Tools) for a quick guide.

[Get in touch](http://git.io/wolfgangw) for questions and feedback.

Tools included:

* [asdcplib](http://www.cinecert.com/asdcplib/) is a set of file access objects that offer simplified access to files conforming to the standards published by the SMPTE D-Cinema Technology Committee 21DC.

* [OpenJPEG](http://www.openjpeg.org) is an open-source JPEG 2000 codec. The library covers profiles required in Digital Cinema.

* [dcp_inspect](https://github.com/wolfgangw/backports#readme) is a tool for deep inspection and validation of digital cinema packages (DCP). This includes [integrity checks, asset inspection, schema validation, signature and certificate verification and composition summarization](https://github.com/wolfgangw/backports/wiki/Example-output-from-dcp_inspect). Basically anyone who needs an overview or needs to establish the validity of a digital cinema package can put [dcp_inspect](https://github.com/wolfgangw/backports#readme) to good use.

* [cinemaslides](https://github.com/wolfgangw/digital_cinema_tools/wiki/Cinemaslides) is an app to create DCP slideshows. It has proof-of-concept code for building encrypted packages and generating KDMs. Please consider contributing test reports to [Testing encrypted DCPs and KDMs](https://github.com/wolfgangw/digital_cinema_tools/wiki/Testing-encrypted-DCPs-and-KDMs), a server matrix which lists feedback on ingest and playback of encrypted (and signed) packages and KDMs made with open source tools.

* [kdm-decrypt.rb](https://github.com/wolfgangw/digital_cinema_tools_distribution/wiki/How-to-use-Digital-Cinema-Tools#wiki-kdm-decrypt) will decrypt Interop (should you ever run into one) and SMPTE KDMs if you have access to the targeted private key.

* [db_adjust_for_dolby_fader_ref.rb](https://github.com/wolfgangw/digital_cinema_tools_distribution/wiki/How-to-use-Digital-Cinema-Tools#wiki-db-adjust-for-dolby-fader-ref) helps to figure out the required level change when targeting a Dolby CP650/750 Main Fader Knob setting of 7.0 and your audio is either too loud or too low with this setting.

* [xsd-check.rb](https://github.com/wolfgangw/digital_cinema_tools/blob/master/xsd-check.rb) is a stand-alone tool to check Assetmaps, PKLs, CPLs and KDMs. It will report schema errors which in turn you can feed back to the entities who provided you with the files in question.

* Point [dc_crypto_context.rb](https://github.com/wolfgangw/digital_cinema_tools/blob/master/encryption/dc_crypto_context.rb) at a directory holding X.509 certificates and it will tell you whether the certificates found in there are SMPTE/DCI compliant, chain-complete and verifyable, thus usable for signing packages. Create a proof-of-concept chain of compliant certificates with [make-dc-certificate-chain.rb](https://github.com/wolfgangw/digital_cinema_tools/blob/master/make-dc-certificate-chain.rb). You will want to tweak the code if you intend to use these in production, of course.

* [signature_check.rb](https://github.com/wolfgangw/digital_cinema_tools/blob/master/encryption/signature_check.rb) allows you to quickly check whether a signed digital cinema metafile (PackingList, CompositionPlaylist, KDM) is intact.

* [x509_extract.rb](https://github.com/wolfgangw/digital_cinema_tools/blob/master/encryption/x509_extract.rb) and [x509_inspect.rb](https://github.com/wolfgangw/digital_cinema_tools/blob/master/encryption/x509_inspect.rb)
    * [x509_extract.rb](https://github.com/wolfgangw/digital_cinema_tools/blob/master/encryption/x509_extract.rb) will extract the embedded X.509 certificates from signed digital cinema metafiles.
    * [x509_inspect.rb](https://github.com/wolfgangw/digital_cinema_tools/blob/master/encryption/x509_inspect.rb) can be used to display information about those X.509 certificates.

* [public_key_thumbprint](https://github.com/wolfgangw/digital_cinema_tools/blob/master/encryption/public_key_thumbprint.rb) will generate the thumbprint of the public key embedded in a X.509 certificate.