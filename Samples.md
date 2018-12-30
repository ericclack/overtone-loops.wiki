To load a sample from Freesound.org, define a variable like this:

`(def stick (freesound 82280))`

This will likely prompt you for an access token, so you'll need to create a Freesound.org account and authorise.

To play the sample:

`(stick)`

You can alter the playback like so:

```
;; Reduce the volume:
(stick :amp 0.5)
```