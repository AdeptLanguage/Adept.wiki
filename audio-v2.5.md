# audio
[`2.5/audio.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/audio.adept) defines a basic API for playing `.ogg` and `.wav` files.

This file is only officially supported on Windows and MacOS.

#### Structs
```
struct Sound (buffer_id uint, loop bool, volume float)
```
- `func load(filename String, looping bool, volume float) successful`

  Creates a new sound buffer and loads a sound from a file into it.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L33-L83)

- `func load(this *Sound, filename *ubyte, looping bool, volume float) successful`
  
  Creates a new sound buffer and loads a sound from a file into it.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L29-L31)

- `func create(this *Sound) void`

  Creates a sound buffer.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L85-L88)

- `func create(this *Sound, buffer_id uint) void`

  Sets the sound buffer to an existing OpenAL buffer.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L90-L93)

- `func destroy(this *Sound) void`

  Destroys the internal sound buffer of a `Sound`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L95-L97)

```
struct SoundPlayer (source_id uint, volume float)
```
- `func create(this *SoundPlayer) successful`

  Initializes a `SoundPlayer`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L101-L116)

- `func destroy(this *SoundPlayer) void`

  Destroys a `SoundPlayer`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L159-L161)

- `func bindSound(this *SoundPlayer, sound Sound) void`

  Sets the target `Sound` for a `SoundPlayer`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L118-L124)

- `func play(this *SoundPlayer) void`

  Plays the `Sound` of a `SoundPlayer`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L126-L128)

- `func play(this *SoundPlayer, sound Sound) void`

  Sets the `Sound` of a `SoundPlayer` and then plays it.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L130-L135)

- `func pause(this *SoundPlayer) void`

  Pauses a `SoundPlayer`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L137-L139)

- `func stop(this *SoundPlayer) void`

  Stops a `SoundPlayer`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L141-L143)

- `func isPlaying(this *SoundPlayer) bool`

  Returns whether a `SoundPlayer` is playing a sound.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L145-L149)

- `func setVolume(this *SoundPlayer, new_volume_multiplier float) void`

  Sets the volume of a `SoundPlayer`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L151-L153)

- `func setVolumeRaw(this *SoundPlayer, new_volume float) void`

  Sets the volume of a `SoundPlayer` without multiplying it by the initial volume.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L155-L157)
```
struct SoundMixer (
    player SoundPlayer,
    volume_multiplier, target_volume_multiplier float,
    fade_speed float,
    fade SoundMixerFade,
    amplifier float
)
```
- `func create(this *SoundMixer) successful`

  Initializes a `SoundMixer`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L173-L180)

- `func destroy(this *SoundMixer) void`

  Destroys a `SoundMixer`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L182-L184)

- `func setFadeSpeed(this *SoundMixer, fade_speed float) void`

  Sets the fading speed of a `SoundMixer`. `fade_speed` is a multiplier with `1.0f` being the default.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L186-L188)

- `func bindSound(this *SoundMixer, sound Sound) void`

  Sets the target `Sound` of a `SoundMixer`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L190-L192)

- `func play(this *SoundMixer) void`

  Plays the target `Sound` of a `SoundMixer`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L194-L196)

- `func play(this *SoundMixer, sound Sound) void`

  Sets the target `Sound` of a `SoundMixer` and then plays it.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L198-L201)

- `func playFadingIn(this *SoundMixer, sound Sound) void`

  Sets the target `Sound` of a `SoundMixer` and then plays it while fading in.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L203-L206)

- `func pause(this *SoundMixer) void`

  Pauses a `SoundMixer`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L208-L210)

- `func stop(this *SoundMixer) void`

  Stops a `SoundMixer`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L212-L214)

- `func isPlaying(this *SoundMixer) bool`

  Returns whether a `SoundMixer` is playing a sound.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L216-L218)

- `func update(this *SoundMixer) void`

  Updates a `SoundMixer` with a fixed time-step.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L220-L222)

- `func update(this *SoundMixer, delta float) void`

  Updates a `SoundMixer` with a variable time-step.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L224-L241)

- `func update(this *SoundMixer, delta float) void`

  Updates a `SoundMixer` with a variable time-step.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L224-L241)

- `func fadeOut(this *SoundMixer) void`

  Tells a `SoundMixer` to fade out.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L243-L246)

- `func fadeIn(this *SoundMixer) void`

  Tells a `SoundMixer` to fade in from a volume multiplier of `0.0f`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L248-L250)

- `func fadeIn(this *SoundMixer, start_from_zero_percent bool) void`

  Tells a `SoundMixer` to fade in. If `start_from_zero_percent `, then the fade in will be from a volume multiplier of `0.0f` otherwise the fade in will be from the current volume.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L252-L258)

- `func fadeIntoVolume(this *SoundMixer, volume_multiplier float) void`

  Tells a `SoundMixer` to fade into a different volume multiplier.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L260-L263)

- `func setVolume(this *SoundMixer, new_volume_multiplier float) void`

  Sets the volume multiplier of a `SoundMixer`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L265-L268)

- `func setVolumeAmplifier(this *SoundMixer, amplifier float) void`

  Sets the volume amplifier of a `SoundMixer`. The volume amplifier will remain during transitions.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L270-L273)

- `func isSilent(this *SoundMixer) bool`

  Returns whether the volume multiplier of a `SoundMixer` is zero.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L275-L277)

```
struct PlayableSound (sound Sound, player SoundPlayer)
```

- `func destroy(this *PlayableSound) void`

  Destroys a `PlayableSound`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L301-L304)

- `func load(this *PlayableSound, filename String, looping bool, volume float) void`

  Loads a sound from a file to create a `PlayableSound`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L285-L289)

- `func load(this *PlayableSound, filename *ubyte, looping bool, volume float) void`

  Loads a sound from a file to create a `PlayableSound`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L281-L283)

- `func play(this *PlayableSound) void`

  Plays a `PlayableSound`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L291-L293)

- `func stop(this *PlayableSound) void`

  Stops a `PlayableSound`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L295-L297)

- `func isPlaying(this *PlayableSound) bool`

  Returns whether a `PlayableSound` is playing a sound.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L299)

#### Enums
```
enum SoundMixerFade (NONE, IN, OUT)
```

#### Functions
- `func audioInit() void`

  Initializes the audio API.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L14-L22)

- `func audioTerminate() void`

  De-initializes the audio API.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/audio.adept#L24-L26)

#### Settings
```
#default audio_print_errors true
#default audio_use_stb_vorbis true
```

### Usage Example
```

import audio
import where
import basics

func main {
    // Initialize the audio API
    audioInit()

    // Don't forget to de-initialize the audio API
    defer audioTerminate()

    // Load the sound as a directly playable sound
    sound PlayableSound
    sound.load(where() + "file.wav", /*looping*/ false, /*initial volume*/ 1.0f)

    // Don't forget to destroy the sound when we're done
    defer sound.destroy()

    // Play the sound
    sound.play()

    // Wait for the sound to finish playing
    while sound.isPlaying() {}
}
```