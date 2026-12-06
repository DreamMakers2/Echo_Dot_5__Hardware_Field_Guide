# Echo and Home Assistant settings

## Recommended setup

Apply on both Echos. Open the device page in Home Assistant and use **Visit** to access its hassmic settings. Some options are exposed only there.

| Setting | Recommended value | Reason |
| --- | --- | --- |
| Wake engine | Amazon | Retains the original wake-word engine |
| Wake word | Alexa | Single dedicated trigger |
| Wake word 2 | No wake word | Avoid redundant wake models |
| Language you speak | Your language (Dutch in the original setup) | Wake-word alignment |
| Wake-word adaptation | On | Original configuration |
| Wake word in request | Off | No need to transcribe the wake word |
| Wake word events | On (optional) | Useful for diagnosis; not required by the automation |
| Request and reply text | On temporarily, then off | Inspect speech results; avoid storing transcripts unnecessarily |
| Wake sound | Off | Optional preference; retain the Drop In chime |
| Wake sound removal | Off | Unnecessary with wake sound disabled |
| Wake-word arbitration | On | Select one Echo if both hear the wake word |
| Arbitration mode | hassmic | Original configuration |
| Arbitration window | Automatic | Original configuration |
| End of request detection | Off | Keep standard pipeline behaviour |
| Drop In | On | Required |
| Drop In answers | Automatically | No accept prompt on the receiving Echo; that room is live once a call connects |
| Do Not Disturb | Off | Allows calls |
| Microphones | On | Required for wake words and calls |
| Bluetooth calls | Off | Avoid competing call mechanisms |
| Separate volumes | On, if desired | Independently adjust assistant, call and sounds |
| Assistant volume | 0%, if supported | Suppress unnecessary speech responses; not a pipeline disable |
| Call volume | 70–80% as a starting point | Adjust to room and comfort |
| Sounds volume | 30% as a starting point | Keep connection and disconnection audible |

These are recommended settings from the troubleshooting process, not a verified export of the final successful configuration. The configuration documented here uses the listening-state automation; the exact settings used after that change were not independently captured.

## Relevant original exported configuration

The following settings were observed on one Echo during diagnosis (firmware `2026.11.26.214508`). This is a partial reference, not a complete import file:

```ini
wake_engine=amazon
speech_language=nl
wake_word_adaptation=on
mic_level=-26
noise_reduction=medium
wake_sound=off
wake_sound_removal=on
wake_word_in_request=off
end_of_request=off
arbitration=on
arbitration_mode=hassmic
arbitration_window_auto=on
arbitration_window=400
arbitration_offset=0
drop_in=on
drop_in_answer=auto
bluetooth_calls=off
wake_events=off
request_text=off
sound_detection=off
separate_volumes=off
```

The differences between this excerpt and the recommended setup are deliberate. The table above is a **target configuration**, not the observed export. Some recommended values **differ from** the observed export: for example, wake sound removal is recommended **Off** but the excerpt shows `on`, and separate volumes is recommended **On** but the excerpt shows `off`. In particular, wake events were originally disabled, and assistant volume was not separated. No bulk import is required.

The owner's diagnostic notes say the original screenshots showed Alexa in both wake-word selectors, but the boot log showed one active wake model. A duplicate selector is worth eliminating; it was not proven to be the cause of the issue.

## Home Assistant

Use a working Assist pipeline on each Echo. The built-in Home Assistant conversation agent is sufficient; an LLM is not needed. Keep the pipeline operational: this automation depends on the satellite reaching its listening state. Do not remove the speech-to-text engine without verifying that the satellite still reaches that state.

Disable older intercom automations using sentence triggers such as `intercom`, `drop in`, or `{anything}`. The wildcard is global and can intercept requests from other Assist devices.

For a dedicated intercom, consider limiting the entities exposed to Assist and avoid exposing sensitive actions. A listening-state trigger does not cancel the underlying voice pipeline.

## Optional acoustic detection

Hassmic uses the Echo's original Amazon acoustic event model. With Sound detection enabled, Home Assistant receives a Sound event with one of these event types:

| Sound | Event type |
| --- | --- |
| Smoke or carbon monoxide alarm | `smoke_or_co_alarm` |
| Glass breaking | `glass_break` |
| Dog barking | `dog_bark` |
| Baby crying | `baby_cry` |
| Snoring | `snoring` |
| Coughing | `cough` |
| Water | `water` |
| Beeping appliance | `beeping_appliance` |

This feature is optional and unrelated to the intercom trigger. Detection can produce false positives and missed detections, and its exact windowing and suppression behaviour are described by the upstream research linked below rather than re-stated here. **Never use this as a substitute for certified smoke or carbon monoxide alarms.**

See the [upstream sound detection guide](https://github.com/Gamer92000/echo-dot-assist/blob/main/docs/GUIDE.md#sound-detection) and [acoustic model research](https://github.com/Gamer92000/echo-dot-assist/blob/main/docs/re-aed.md).
