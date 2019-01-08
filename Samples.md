First load in the Overtone packages:

`(use 'overtone.live)`

To load a sample from Freesound.org, define a variable like this:

`(def stick (freesound 82280))`

This will likely prompt you for an access token, so you'll need to create a Freesound.org account and authorise.

To play the sample:

`(stick)`

You can alter the playback volume:

`(stick :amp 0.5)`

And the rate, or pitch:

```
(stick :rate 0.5) ; slower = lower
(stick :rate 2) ; faster = higher
```

To play two samples together:

```
;; Load another sample
(def kick (freesound 56430))
;; Play both together
(kick)(stick)
```

Read more on the Overtone Wiki: https://github.com/overtone/overtone/wiki/Buffers-and-audio-files