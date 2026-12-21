# Exilitay Realism II (v2.5) - Changelog

## Tonemap

- Exilitay Tone rebuilt on a new curve, with deeper blacks & cleaner shadows
- Tone Highlights now lifts all the highlights, like Filmic's Highlights Max
- Tone is now the default tonemap for day & night, with new defaults
- Filmic S-Curve now works over the full curve, from the blacks up
- Filmic shadows are less broad, so they mainly affect the actual blacks
- Filmic Color Volume reworked, it keeps more color in bright highlights so they don't look clipped
  - Higher color volume still gives deeper, slightly desaturated reds, greens & blues
- Removed Filmic Midtone Lift & Midtone Level (they did the same job as S-Curve)
- New Midtone Gamma adjustment for Exilitay Tone & Filmic
- New Highlights Roll-off for Exilitay Tone, day & night, the brightest parts ease into white more gently
- Removed many advanced tonemap adjustments from UI
- Gamma & LCS now use almost the same tonemap curve, so both look more balanced
- Gamma is less washed out & LCS shadows aren't as dark on the default settings

## Color

- Removed Color Engine, Master Vibrance, White Point
- Color grades now change instantly and stay synced with the app
  - Before there was a 1-2 second delay & it would refresh WeatherFX
- Color profiles retuned for a more natural color temperature, slightly cooler overall
- Bad Weather color temp is also slightly cooler

## Bloom

- New Bloom Saturation Boost option, for subtly richer colored bloom (off by default)
- Simplified day & night bloom UI adjustments
- Removed glare boost system, day & night
- Removed the F1 Style glare preset

## Exposure

- Removed the Interior AE Target sliders, interiors now use the main Day & Night AE Target
  - Interior Base Exposure is still separate
- Changes to Camera-like & Eye-like defaults for day & night

## World

- New World Lighting Presets: Camera-Style, Realistic & DLSS 5 Tuned
  - Each preset has its own sun, ambient & night lighting (will be fully complete in next update)
- New World Brightness system (LCS)
- The sun light & color is more accurate for all angles and times of day, LCS sunlight no longer looks green or yellow
- Grass reflections off by default
- Screens & displays get brighter at low sun & night, set per exposure mode
- New Sky Occlusion Ambient Scale, sets the ambient light under bridges & roofs
- Softer sun brightness when facing the sun (LCS)
- Increased sun speculars when facing the sun (Gamma)

## Godrays

- New Moon Rays checkbox, soft bloom/rays from the moon at night
- Sun & moon rays fade in thick fog

## VR

- Removed the sun level direction system in VR; sun brightness and warmth no longer change with where you look
- New VR Daytime Gamma & VR Night Gamma, so the VR & screen settings no longer overwrite each other
- VR lights & displays now use a fixed brightness and are lowered, they were too bright before
- LCS VR now uses CBE exposure by default (others caused over-exposure issues)
- Gamma VR stars are lowered, they were too strong before
- New VR defaults for Gamma & LCS for overall better exposure & tonemap accuracy

## ExilitayFX

- Chromatic aberration reworked, softer & more natural fringes
  - Uniform splits the colors evenly over the whole image, Lateral adds more towards the edges
- Local Contrast is stronger at night & for darker pixels for more balance
- DOF: lights no longer flicker in the blur from emissive reflections
- Film Grain default is now Color mode
- New Film Grain defaults, softer grain on Gamma & LCS
- DOF blur strength now looks the same at all resolutions
- DOF Blur Strength now goes up to f/32, and the blur amount is more accurate
- First-person DOF is softer, the interior is less blurred
- Film Grain, Filmic Sharpen & Local Contrast strengths look more balanced at all resolutions

## App

- The app only changes Exilitay Realism II settings, it no longer writes into other ppfilters
- Saving over a preset now asks you to confirm (Replace), same for deleting a preset
- New app design, with the menu tabs along the top: Info, PPFilter, Presets & Community
- New PPFilter page layout, Day & Night settings side by side
- New Simple & Advanced view, Simple hides the more advanced settings
- New Community tab: log in with your [exilitay.net](https://exilitay.net) account to browse, import, share & like community presets
- New preset of the week on the Info & Community tabs, Exilitay's pick or the most liked
- Updated factory presets: Exilitay Spec, Photo Realistic & Aesthetic, set separately for Gamma & LCS
- Moved Camera-Like, Filmic & Dashcam presets into Community presets section
- Removed the license system, no key or activation needed anymore
- Smoother scrolling, the page no longer jitters
- Switch between Pure Gamma & LCS in-game from the app (experimental, needs CSP 0.3.2-preview2 or newer)
- New day & night tonemap curve windows, turn them on in Settings with Developer mode
- The app now scales properly at 1080p & 1440p, with sharper text & icons
- Old files from previous versions are cleaned up automatically

## Optimisation

- Tonemap shader is a lot lighter, better FPS
- Filmic color is cheaper to calculate, with no visual difference
- Filmic Sharpen's emissive check only runs at night
- Sun blinding only runs when the sun is on screen and is off at night
- Lower CPU usage from the filter & app
- Info & Community pages use a lot less CPU, so opening the app costs less FPS
- Filmic Sharpen & Local Contrast now share their depth & light checks, so using both costs less
- Film Grain is cheaper to calculate, with no visual difference
- ExilitayFX no longer costs FPS or video memory when all effects are off, DOF only uses memory while it's on
- Tonemap shaders compile much faster; no more long black screen after loading in (about 1 second instead of 10-20s)
