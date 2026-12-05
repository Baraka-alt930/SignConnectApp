# SignConnect prototype implementation notes

## What is implemented in this package

- The female and male GLB avatar models are loaded locally.
- The 3D viewer now uses a near-horizontal camera elevation (90 degrees), a full-body target and user camera controls so the model is viewed upright rather than from a steep overhead angle. The camera distance/target may still need calibration on the actual Android handset and with the final GLB rig.
- The avatar text box can match supported starter vocabulary prompts (Habari, Hujambo, Asante, Tafadhali, Samahani, Ndiyo, Hapana, Jina, Rafiki, Maji, Chakula, Shule) and shows matching entries. Unmatched phrases can be searched directly in SignWiki Tanzania.
- The SignWiki Tanzania MediaWiki search integration is retained. Results open the original SignWiki pages rather than copying media whose reuse terms have not been confirmed.
- A link to the Wikimedia Commons category of Tanzanian Sign Language videos is provided as a learning/reference source.
- HandLandmarker continues to run on the camera stream and render MediaPipe's 21 landmarks per detected hand. The screen now explicitly distinguishes hand tracking from sign-language recognition.
- Settings retain persistent theme, language and text-size preferences. Swahili translations were expanded for the settings, avatar, vocabulary and SignWiki workflows.

## Important: what is not yet a working AI translation

This archive does not contain a trained TSL video-recognition model, labelled TSL training dataset, verified sign-to-word classifier, or named sign animation clips in either GLB. Both GLB files contain no animation clips. Therefore the current hand camera can detect/track hands, but it cannot honestly identify the meaning of a live TSL sign. Likewise, text-to-avatar can find vocabulary entries but cannot animate the avatar performing a correct sign yet. The starter vocabulary entries are deliberately marked unvalidated.

Do not map generic waves, idle animations, ASL gestures or guessed hand poses to TSL words. TSL signs depend on handshape, location, movement, orientation and non-manual markers (face/head/body); a single hand landmark frame is insufficient for many signs.

## Required work to complete genuine TSL translation

1. Obtain permission and source videos from SignWiki Tanzania / the TSL dictionary or record consented clips with fluent TSL signers. Confirm the regional variety and context for every gloss.
2. Have Deaf TSL reviewers verify the gloss, variants, handshape, location, orientation, movement and facial/non-manual markers.
3. Build a labelled video dataset with multiple signers, camera angles, lighting conditions and repeated examples. Include sentence-level clips as well as isolated signs.
4. Train and evaluate a temporal recognition model (for example, MediaPipe landmarks + temporal classifier, or a video model). Split train/test by signer to avoid data leakage. Report per-class precision/recall and confusion matrix.
5. Export a mobile model (such as TensorFlow Lite) and connect it to the camera frame pipeline. Add a confidence threshold, unknown/ambiguous state, and user correction feedback.
6. For the avatar, create/retarget a rigged GLB with named animation clips for each reviewed sign. Validate timing, both hands, face, body and transitions with Deaf TSL reviewers. Then map glosses to clips.
7. Run Android device tests for camera permission, front/back camera, orientation, low light, dropped frames, offline mode, Swahili speech output and accessibility.

## Validation status

Source edits are included, but this environment does not have Flutter/Dart installed and no Android handset/emulator is attached. A Flutter build, runtime test and camera test could not be run here. Run `flutter pub get`, `flutter analyze` and `flutter test` in the project, then install on a physical Android device before describing the prototype as device-tested.
