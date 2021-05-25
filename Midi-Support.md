# "Supported" Midi devices

As of 20210525 Input NG has been most extensively tested with the Behringer X-Touch Mini and contains custom code to deal with the specific features of this device. Everything else is treated as "generic midi" and may or may not work (well) or need some manual setup each time. A configuration framework (possibly in lua) to support additional features that special devices might provide is on the _to do_ list.

## Behringer X-touch Mini

The device should be in Standard Mode (not MC).
Layers A & B are somewhat supported, but since the device does not send a notification when switching between layers, and since the updates to "hidden" rotors are ignored and the lights (both under buttons and the pattern used around the rotors) everything will only be updated completely _after_ you press or turn something in the "new" layer.

The light rings around the rotors show a different pattern depending on whether the associated slider has a symmetrical +/- range centered around 0, 0-100 (or 0-1) or anything else. If linked to a combobox (or star rating) the rotor will step one light at the time. If the combo has many (more than 13) items (like the _blending mode_ combo), the rotor will go around twice; the 1st time with one light one, the 2nd time with two adjacent lights.

For now, the rotor and the push button in it will have to be mapped separately. I have plans to have a fallback automatically let the push button _reset_ the same slider the rotor is mapped to, but that needs some extra work, to make it configurable and individually overrideable.

## Arturia Beatstep

## Behringer BCR2000
(and BCF2000?)

## Loupedeck 
(and + but not later non-midi devices) 