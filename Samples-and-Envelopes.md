You can wrap a sample in an envelope to change how they playback, for example to make them fade to silence quicker, or (TBC).

First load in the Overtone packages:

`(use 'overtone.live)`

To load a sample from Freesound.org, define a variable like this:

```
(def stick (freesound 82280))
(def guitar (freesound 336255))
```

Let's play them to see how they sound:

```
(stick)
(guitar)
```

Now let's wrap them in an envelope, this one changes the end of the sample:

```
(definst guitar2
  [amp 0.7 attack 0.01 release 1]
  (let [env     (env-gen (perc attack release) :action FREE)
        snd     (play-buf (:n-channels guitar) guitar 1.1)]
    (* amp env snd)))
```

NOTE: For this sample (and others?) the pitch is changed -- why?

Now the guitar sample is much shorter:

`(guitar2)`

But we can also modify it by passing in new attack or release values:

`(guitar2 :release 5)`

