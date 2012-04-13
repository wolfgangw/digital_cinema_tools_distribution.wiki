## Digital Cinema Tools Distribution

I am pleased to announce [digital-cinema-tools-setup](https://github.com/wolfgangw/digital_cinema_tools_distribution/wiki/Setup), an easy-to-use setup script to get up and running with [dcp_inspect](https://github.com/wolfgangw/backports#readme), [cinemaslides](https://github.com/wolfgangw/digital_cinema_tools/wiki/Cinemaslides) and [a bunch of other useful tools](https://github.com/wolfgangw/digital_cinema_tools/tree/master/encryption) related to digital cinema.

See [Setup](https://github.com/wolfgangw/digital_cinema_tools_distribution/wiki/Setup) to get started.

[Get in touch](http://git.io/wolfgangw) for questions and feedback.

Tools included:

* [dcp_inspect](https://github.com/wolfgangw/backports#readme) is a tool for deep inspection and validation of digital cinema packages (DCP). This includes [integrity checks, asset inspection, schema validation, signature and certificate verification and composition summarization](https://github.com/wolfgangw/backports/wiki/Example-output-from-dcp_inspect). Basically anyone who needs to establish the validity of a digital cinema package can put dcp_inspect to good use.

* The proof-of-concept code for building encrypted packages and KDMs with [cinemaslides](https://github.com/wolfgangw/digital_cinema_tools/wiki/Cinemaslides) is well-tested and stable. If you check it out please consider contributing test reports to [Testing encrypted DCPs and KDMs](https://github.com/wolfgangw/digital_cinema_tools/wiki/Testing-encrypted-DCPs-and-KDMs), a server matrix which lists feedback on ingest and playback of encrypted (and signed) packages and KDMs made with open source tools.

* [kdm-decrypt.rb](https://github.com/wolfgangw/digital_cinema_tools/blob/master/encryption/kdm-decrypt.rb) will decrypt Interop (should you ever run into one) and SMPTE KDMs if you have access to the targeted private key. Useful for testing round-trip.

* [xsd-check.rb](https://github.com/wolfgangw/digital_cinema_tools/blob/master/xsd-check.rb) will, via Libxml and Nokogiri and in conjunction with [DC related schema files](https://github.com/wolfgangw/digital_cinema_tools/tree/master/xsd) schema check Assetmaps, PKLs, CPLs and KDMs.

* Point [dc_crypto_context.rb](https://github.com/wolfgangw/digital_cinema_tools/blob/master/encryption/dc_crypto_context.rb) at a directory holding X.509 certificates and it will tell you whether the certificates found in there are SMPTE/DCI compliant, chain-complete and verifyable, thus usable for signing packages. Create a proof-of-concept chain of compliant certificates with [make-dc-certificate-chain.rb](https://github.com/wolfgangw/digital_cinema_tools/blob/master/make-dc-certificate-chain.rb). You will want to tweak the code if you intend to use these in production, of course.

* [signature_check.rb](https://github.com/wolfgangw/digital_cinema_tools/blob/master/encryption/signature_check.rb)

* [x509_extract.rb](https://github.com/wolfgangw/digital_cinema_tools/blob/master/encryption/x509_extract.rb) and [x509_inspect.rb](https://github.com/wolfgangw/digital_cinema_tools/blob/master/encryption/x509_inspect.rb)

* [public_key_thumbprint](https://github.com/wolfgangw/digital_cinema_tools/blob/master/encryption/public_key_thumbprint.rb)

