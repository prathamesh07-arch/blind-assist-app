# Saathi - Blind Assistant (Stage 1 prototype)

A phone web app that uses the camera to detect objects and speaks short English alerts, such as "car on your left, close".

## Safety
This is an untested prototype. **It does not replace a white cane, a guide dog or a helper.**
- It sees only what the camera faces.
- It can miss things or name them wrongly, and may be too slow for fast vehicles.
- It does not detect stairs, holes, kerbs, walls or most poles.
- "Close" is a guess from size in the picture, not a measured distance. Small objects may never be called close.
- Silence does not mean the way is safe. Never use it to decide when to cross a road.

## Run it
1. Upload `index.html` and `README.md` to a GitHub repository.
2. Open **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.
3. Open the Pages link on your phone, press **START** and allow the camera.

It needs internet to load the detection model. Video is processed on the phone and this code does not upload it. Vibration does not work on iPhone.

## Test first
Test while seated or standing still, then walking indoors with a sighted helper.

## Roadmap
1. Camera detection and voice alerts (this version)
2. Rear sensor with vibration
3. Side sensors and testing with blind users
4. GPS directions
