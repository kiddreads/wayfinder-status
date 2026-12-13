# Wayfinder test status

`status.json` here controls the Wayfinder friends-test builds (Mac and Windows).
It is signed; the apps ignore any copy that isn't. Edit it only with
`scripts/friends-test-status.py` in the Wayfinder repo, then commit the new `status.json`.
Deleting `status.json` ends every test.
