## Problem

> Looking at https://github.com/esmf-org/esmf-test-artifacts/blob/summary/develop/ESMF_8_3_0_beta_snapshot_06-14-g9f69d90.md (see image below), as far as the testing infrastructure is concerned, I see only one single outstanding issue. Do you understand why all of the GAEA build entries are "Fail"? The build logs in the artifacts look clean, and also the summarizer does correctly list the pass/fail for the test categories correctly. Looks to me like the last issue to fix?

![image](https://user-images.githubusercontent.com/69773028/154340156-9ee9bc6e-9cf0-4680-a14d-f9f679ef6742.png)

## Diagnosing

1. Open the esmf-branch-summary.log in the _summary_ branch of the esmf-test-artifacts repository.

Search the log to find what took place while this summary was being generated.  In this case, we search for _gaea_, as all those builds failed (see image below).  The summary tool extracts data from log and build files; in this case none were found.

![image](https://user-images.githubusercontent.com/69773028/154340932-9e6461f8-f0c2-42ba-9572-d404793509e5.png)

2.  We can verify that no logs or summaries exist by clicking on the _artifacts_ link in the _hash_ column of markdown file for the row whose assets you'd like to see (see image below).

![image](https://user-images.githubusercontent.com/69773028/154341288-4af5d93d-e097-47a1-bf72-028a966f89d9.png)

3.  The files do however, exist.  You should create an issue at this point, because this has now passed typical user bounds, but let's finish to show 
error.  Opening the _build.log_ file, we do a search for the hash this file corresponds to.  This is the way the application searches for the files.  However, the results returned are none.

![image](https://user-images.githubusercontent.com/69773028/154341982-9c12832f-f13b-4805-8439-65a43ccd0473.png)

We've discovered that there is variation in a _build.log_ file that will need to be accounted for.  If an issue hasn't already been created, we would do so at this point and monitor it's progress to see the result.





