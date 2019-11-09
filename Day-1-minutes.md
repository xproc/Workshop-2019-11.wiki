Saturday 20191109

## Attendees

* Achim Berndzen (AB)
* Norman Walsh (NW)
* Erik Siegel (ES)
* Gerrit Imsieke (GI)
* Ari Nordström (AN)
* Geert Bormans (GB)
* Christophe Marchand (CM)
* Matthieu Ricaud (MR)
* Martin Kraetke (MK)
* Gioele Barabucci (GB)
* Peter Dängeli (PD)

## Status of things

* NW: Processor hopefully finished by the end of the year, certainly by Prague
* AB: Currently not working, still working on it
* ES: Book hopefully finished before Christmas. Publisher will try to get printed copies before Prague. Some reviews are still necessary.

## Error codes

* First put the error code on the wiki page for this https://github.com/xproc/3.0-specification/wiki/Error-Codes, so its reserved
  * If your PR is not ok, remember to delete it again
* Code rules:
  * General errors: D...
  * Special for one step: C...
* The description must be clear without context, because the text is taken out in an error overview

## Relative URIs passed to options of steps 

https://github.com/xproc/3.0-specification/issues/899

* Any URI passed to an option is made absolute relative to the base URI of the step In most cases the base URI of the pipeline)
* This should be mentioned in the option's description
* Not necessary to mention specific error conditions
* See existing descriptions for, for instance, p:load
 
## base-uri property

https://github.com/xproc/3.0-specification/issues/897

* Proposal: `base-uri` property is always there. If its empty its value is `()`
* Rejected. See issue.

## base-uri-s

https://github.com/xproc/3.0-specification/issues/889

* See issue

## Map serialization and p:document-properties-document()

https://github.com/xproc/3.0-specification/issues/884

* See issue.

## https://github.com/xproc/3.0-specification/issues/881

* See issue

## Static options

https://github.com/xproc/3.0-specification/issues/868

* Static options have the same scope as step types
* Shadowing static options is prohibited
* See issue

## Fixme-s

https://github.com/xproc/3.0-specification/issues/820

* See issue
* Don't forget the step spec

## Logos

https://github.com/xproc/3.0-specification/issues/778

* Achim is going to upload some images

## Document properties/variables

https://github.com/xproc/3.0-specification/issues/511

* See issue

## User defined steps

https://github.com/xproc/3.0-specification/issues/468

* Every step that is used must be declared, except for steps in the p: namespace
* Spec must become a bit more explicit about this

## Backwards incompatibilities

https://github.com/xproc/3.0-specification/issues/38

* closed

## Planning finishing the core spec

* Try to resolve all open issues before the end of the week (before Friday 20191115) 
* Final editorial changes might take a little longer because they depend on the others
* Freeze on new features
