You can wrap a sample in an envelope to change how they playback, for example to make them fade to silence quicker, or (TBC).

First load in the Overtone packages:

`(use 'overtone.live)`

To load a sample from Freesound.org, define a variable like this:

`(def stick (freesound 82280))`
`(def guitar (freesound 336255))`

Let's play them to see how they sound:

`(stick)`
`(guitar)`

Now let's wrap them in an envelope, this one changes the end of the sample:

```
(definst guitar2
  [amp 0.7]
  (let [env     (env-gen (perc 0.01 1) :action FREE)
        snd     (play-buf 1 guitar)]
    (* amp env snd)))
```