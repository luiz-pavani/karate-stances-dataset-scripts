# Acquisition protocol

This document summarises the protocol used to acquire the dataset. The authoritative protocol description is in §2.3 of the companion Data Note (submitted to *Open Research Europe*).

## Cohort

- N = 12 trained karateka (four male, eight female)
- 91.7 % black belt (≥ 1 Dan; 11/12 — two 3rd Dan, nine 1st Dan); one white-belt entry-level practitioner retained to characterise the lower bound of the experience continuum
- 66.7 % international competitors; two national; one regional
- 6 competing primarily in *kata* + 5 in *kumite*
- Style stratification: 7 Shōtōkan + 5 Gōjū-ryū
- Mean age 23.8 ± 7.5 years (range 19–45)
- Mean stature 163.3 ± 8.1 cm
- Mean body mass 72.2 ± 14.9 kg
- BMI 27.0 ± 4.6 kg·m⁻²
- Mean training history 13.8 ± 5.5 years (range 1–25)

## Equipment

- **Force platforms**: two Bertec FP6090-15 (900 × 600 mm; LABIOMEP platforms 3 and 4), 1000 Hz, flush with floor.
- **Motion capture**: eight Qualisys Miqus Video cameras, 180 Hz.
- **Markerless reconstruction**: Theia3D software (Theia Markerless Inc., Kingston, Ontario, Canada). Concurrent validity assessed by Kanko et al. (2021a, 2021b).
- **Synchronisation**: hardware trigger between kinematic and kinetic streams.
- **Analysis**: open Python pipeline (`src/python/kds/`).

## Trial structure

Each participant performed five repetitions of *gyaku-tsuki* from each of the three bases, in randomised order recorded on the evaluation sheet. Total: 15 trials × 12 participants = 180 trials (plus 12 static-reference recordings).

```
t = 0 s    "atenção" + "gravando"   participant assumes the stance
t = 0–3 s  pre-strike window         quasi-static hold
t = 3 s    "vai"                     gyaku-tsuki strike executed
t = 3–6 s  strike + transient
t = 6–9 s  post-strike window        re-stabilised quasi-static hold
t = 9 s    "relaxa"                  trial closes
```

## Style-adaptive verbal instruction

Verbal instruction was paired between the Shōtōkan-canonical name and the participant's stylistic equivalent. The pairing convention:

| Base mechanic | Shōtōkan cue | Gōjū-ryū equivalent |
|---|---|---|
| anteriorised | *zenkutsu-dachi* | *zenkutsu-dachi* |
| posteriorised | *kōkutsu-dachi* | *neko-ashi-dachi* |
| lateralised | *kiba-dachi* | *shiko-dachi* |

The objective was to ensure that each participant executed the configuration that her or his own style identifies with the requested base, rather than imposing a single technical canon. The per-trial pairing of canonical and stylistic-equivalent names is recorded explicitly in the dataset metadata.

## File naming convention

```
<ID>_<BASE>_<TRIAL>_kinematics.csv / _kinetics.csv   e.g., ID003_ZEN_T1_kinematics.csv
<ID>_STATIC_T1_kinematics.csv / _kinetics.csv        anatomical reference (2 s on FP3)
```

- `<ID>`: `ID003`–`ID014` (twelve participants; `ID001`–`ID002` are pilot sessions, not released).
- `<BASE>`: `ZEN` (anteriorised), `KOK` (posteriorised), `KIB` (lateralised).
- `<TRIAL>`: `T1`–`T5`.

## Foot placement

- Rear foot on FP3, front foot on FP4 (LABIOMEP installation numbering). Verified in all `ZEN`/`KOK` trials with both platforms loaded: the foot on FP3 is the posterior one along lab +Y, the direction of the punch.
- For `KIB` (symmetric base), no front/rear distinction applies: in all 60 `KIB` trials the right foot stood on FP3 and the left foot on FP4.
- Inter-foot distance: each participant's preferred technical distance.
- Foot orientation: by the stance convention of the participant's own style.

## Analysis windows

Two windows are extracted per trial:

- **Pre-strike** — seconds 1–3 (2 s), characterising the unloaded quasi-static stance.
- **Post-strike** — seconds 6–9 (3 s), characterising the re-stabilised stance after the *gyaku-tsuki* transient has settled.

The strike window (seconds 3–6) is preserved in the released time-series data but excluded from the summary postural descriptors.

## Ethics

The experimental protocol was approved by the Ethics Committee of the Faculty of Sport, University of Porto, under protocol ID **CEFADE 09/2025**. The approval was originally granted to the parent doctoral project of J. A. Robalino on fatigue-induced changes in karate attack biomechanics (submitted 21 March 2025), which encompasses both the fatigue-protocol experiments described in the original ethics submission and the quasi-static *gyaku-tsuki* substrate acquisition documented here. All participants provided written informed consent prior to data collection in accordance with the Declaration of Helsinki. Data handling complies with the General Data Protection Regulation (EU 2016/679).

## References

- Kanko, R. M., Laende, E. K., Davis, E. M., Selbie, W. S., & Deluzio, K. J. (2021). Concurrent assessment of gait kinematics using marker-based and markerless motion capture. *Journal of Biomechanics*, 127, 110665. <https://doi.org/10.1016/j.jbiomech.2021.110665>
- Kanko, R. M., Laende, E. K., Selbie, W. S., & Deluzio, K. J. (2021). Inter-session repeatability of markerless motion capture gait kinematics. *Journal of Biomechanics*, 121, 110422. <https://doi.org/10.1016/j.jbiomech.2021.110422>
