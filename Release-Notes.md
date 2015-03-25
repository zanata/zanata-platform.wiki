The [Latest Zanata Relese-Notes](http://zanata.readthedocs.org/en/latest/release-notes/) is now hosted in readthedocs.org

## Older Release Notes
### 3.0
##### Editing Custom document parameters

Custom parameters allow adjustments to how an uploaded document is processed. The available adjustments vary depending on the document type. This page will list available parameters for some commonly used document types.

**IDML**

Default parameter string:
```
#v1
extractNotes.b=false
simplifyCodes.b=true
extractMasterSpreads.b=true
skipThreshold.i=1000
newTuOnBr.b=false
```

You can use this as a base and change any of the `true`, `false` or number values.
Zanata uses Okapi IDML Filter to process IDML documents, so the usage details of each parameter can be found on the [Okapi IDML Filter page](http://www.opentag.com/okapi/wiki/index.php?title=IDML_Filter)

### 2.3
 - (723084)[https://bugzilla.redhat.com/show_bug.cgi?id=723084]|[[Bookmarking Messages]] - individual rows within a document can now be bookmarked
 - [[Offline Translation Features]]: non-po projects can now be translated offline
 - Alphabetical Project List: project list is now sorted alphabetically by default (see [[bug 727826 | https://bugzilla.redhat.com/show_bug.cgi?id=727826]])
 - [[Validation Features]]: validation can now be run on multiple documents
 - Persistent validation warnings: validation warnings no longer disappear when changing page
 - Translating while filtering: filtered document list no longer shows an empty page when the number of pages is reduced by translating (see [[bug 947832 | https://bugzilla.redhat.com/show_bug.cgi?id=947832]])
* [[New in 2.3]]
* [[New in 2.0]]
* [[Raw Documents]]
* [[Open ID]]
* [[Translation History]]
* [[New Translation Editor]]
* [[Role Assignment Rules]]
