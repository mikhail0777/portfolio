---
title: "LotTrace — AI-Powered Vehicle Recognition & Video Analytics"
summary: "An intelligent computer vision platform that transforms surveillance footage into searchable vehicle movement histories through automated licence plate recognition, vehicle classification and multi-frame analysis."
coverImage: "/assets/lottrace/sightings.webp"
coverAlt: "LotTrace showing a fictional Range Rover at the dealership entrance alongside its plate crop and a possible match"
order: 0
---

“What time did the blue Range Rover leave?”

The annoying thing about trying to answer that question with a security camera is that the first thing you have to do is pick a time.

I got the idea for LotTrace working in dealership IT. The camera records an entire afternoon. The person at the service desk needs about five seconds of it. They might remember half the plate or which exit the car usually goes through. Either way, someone ends up dragging a slider back and forth through hours of video.

I’d been working on a tool for searching drone footage. You gave it a video and a description of what you wanted to find. For LotTrace I flipped the order. I wanted to be able to process a recording on Monday and ask about a particular car on Friday, without having to run the models all over again.

## Starting with half a plate

The Range Rover above came through the main entrance at 08:14. Suppose all I can make out on the plate is **KJ72**. In the sample data that gets me seven sightings, including a Volkswagen and a BMW. I can narrow those down to departures at the main exit.

[![LotTrace search with camera and movement filters and a preview of the Range Rover at the entrance](/assets/lottrace/search.webp)](/assets/lottrace/search.webp)

The top row shows the departure at 18:28. The preview on the right is still showing the morning arrival. I can open the departure and compare the two frames. If glare hides the last letter, I want to see that gap before I decide whether both sightings belong in the same history.

*I used LotTrace’s sample records and generated camera images for these screenshots. Click a search result, dashboard or timeline image to enlarge it.*

[Source code on GitHub](https://github.com/mikhail0777/AI_InTheStudio)

## What counts as a departure?

The simplest implementation would be to take the last time I saw the car. That works right up until somebody parks a van in front of it.

Instead, when I import a recording I can tell LotTrace which camera it came from, what that camera covers and when the recording started. An exit camera gives a crossing its meaning. A general view of the lot gives me a sighting. I keep the offset into the video as well, so I can still get back to the right frame if I don’t know the wall-clock time.

[![Sample dashboard separating arrivals and departures from sightings awaiting review](/assets/lottrace/overview.webp)](/assets/lottrace/overview.webp)

The React and TypeScript frontend talks to a local Python backend over FastAPI. The backend creates a session for the recording and uses OpenCV to sample frames. I can start the scan without a target plate.

```text
Recording + camera settings
  └─ Frames and overlapping tiles
      ├─ Vehicle boxes and colour
      └─ Plate boxes and OCR candidates
          ↓
  Associate plates with vehicles
          ↓
  Group observations over time
          ↓
  SQLite → search → source frame
```

For plate searches I use a dense scan. A car can be in shot for several seconds and have a readable plate for only a fraction of that time. FastALPR runs a YOLOv9 plate detector over full frames and overlapping tiles. The overlap gives a plate sitting across a tile boundary another chance to fit in one piece. I also check that the plate belongs to a detected vehicle.

If all I have is “blue SUV”, I can start with the vehicle instead. A separate YOLO path detects vehicles and estimates colour from masked pixels. With a local make and model classifier configured, I keep its ranked guesses separate from confirmed details. If two models have similar support across frames, I’d rather show both than quietly file the car under the wrong one.

## How I lost 30 plates

My first pass at the OpenALPR development set got 233 of 300 plates exactly right. I’d made a fairly basic mistake in the evaluation code. The images were already cropped to the plate, and I was asking the detector to find the plate again.

On a tight crop, a second bounding box can shave off an outside character or pick up decorative text. By the time the recognizer gets the image, the character it needs may be gone.

I changed the [crop reader](https://github.com/mikhail0777/AI_InTheStudio/blob/main/backend/app/services/license_plate_reader.py) to send the original straight to the OCR model (`cct-s-v2-global-model`) along with a copy padded by repeating the edge pixels. I kept both readings when they disagreed. On the same 300 images I got **263 exact matches**. I hadn’t trained anything between those two runs.

Those 300 images had now helped me make two decisions, how to prepare the crop and where to put the confidence cutoff. I set the cutoff at `0.9995`, froze the pipeline and ran it once on the remaining 451 US plate crops.

| Still-image result | Count | Rate |
| --- | ---: | ---: |
| Exact full plate | 411/451 | **91.13%** |
| High-confidence coverage | 345/451 | **76.5%** |
| Exact among high-confidence reads | 340/345 | **98.55%** |

The reader returned text for every image. I scored the first prediction against the entire normalized plate string. One wrong character cost the whole point, which seems fair when that’s all it takes to bring up somebody else’s car.

Of the 40 mistakes, the cutoff caught 35 and sent them to review along with 71 correct reads. **Five wrong plates still got through.** That’s why I care about the denominator on the 98.55% figure. It tells me how often I was right on the 345 reads I accepted, and I still had 106 images to check.

The [benchmark report](https://github.com/mikhail0777/AI_InTheStudio/blob/main/docs/LOTTRACE_READABLE_PLATE_BENCHMARK.md) covers the split and overlap checks. Every test image started with a plate already in view and cropped. The test says nothing about how many cars I missed at the gate.

## Training a character detector

In a [separate experiment](https://github.com/mikhail0777/AI_InTheStudio/blob/main/docs/LOTTRACE_EXTERNAL_DATA_TRAINING_REPORT.md) I trained YOLO11n to detect individual letters and digits. I had boxes for 36 character classes, but some filenames contained several plausible plate strings. I sorted the boxes from left to right and kept single-row examples where the resulting text agreed with a token in the filename.

I split by plate string so another photo of the same plate couldn’t turn up in a different split. That left 1,307 training images, 159 for validation and just 37 for testing. The filter also made the problem easier by throwing out ambiguous examples.

I trained for 30 epochs at 320 pixels on CPU, then fine-tuned the best checkpoint for another 15 at 640. Small rotations and translations made sense. Horizontal flips would have taught the model to read backwards.

Validation recall for character boxes went from 92.38% to 95.27%. On the held-out plates, though, I went from 21 correct strings to 22. Doubling the input resolution bought me **one more plate** on that test. I’d want a much larger sample before deciding the extra computation was worth it.

## Three crops can still be one vote

Scanning overlapping tiles creates a problem of its own. Suppose the full frame, a tile and a padded crop all give me the same wrong last digit. A majority vote would look pretty convincing if I forgot they all came from the same instant.

I count the source frame once. For longer tracks I pick up to ten observations, favouring clear crops spread out in time. Here’s the part of the [frame selector](https://github.com/mikhail0777/AI_InTheStudio/blob/main/backend/app/services/plate_track_consensus.py) that scores a crop before I compare any strings.

```python
size = min(1.0, math.sqrt(width * height) / 80.0)
return .60 * quality + .25 * confidence + .15 * size
```

A 160 × 40 crop already gets the full size bonus. After that, driving closer to the camera earns no extra points for size. A smaller, sharper frame can beat a close-up washed out by headlights. The requested plate never enters the calculation.

For [exact consensus](https://github.com/mikhail0777/AI_InTheStudio/blob/main/backend/app/services/plate_consensus.py) I need the same full string on at least two distinct frames, enough weighted support and a clear winner. A close split between `0` and `O` goes to review. The still-image cutoff above belongs to a different experiment.

## Looking up the car a week later

I keep the frames and clips on the local filesystem and use SQLite to look up sightings across recordings. The `vehicle_sightings` table has indexes for plate and time. I store what the operator searched for separately from what the camera saw. Otherwise, searching for a plate and getting a near match could put the very string I was looking for into the car’s history.

The original OCR candidates live in `plate_ocr_observations`, and review changes go into `sighting_revisions`. That lets me go back and see why a match was accepted even after someone corrects it.

[![Range Rover history showing two arrivals, an inspection and links to the original evidence](/assets/lottrace/history.webp)](/assets/lottrace/history.webp)

## AI Tinkerers — Agents, Everywhere Global Hackathon

If you look next to the laptops in our hackathon photo, you can spot a small drone and its controller. The question I carried over from searching drone footage to LotTrace was how to get from a description of something in a video to the few seconds worth watching.

<div class="grid grid-cols-1 sm:grid-cols-2 gap-3 my-2">
  <a href="/assets/lottrace/workspace.webp"><img class="m-0" src="/assets/lottrace/workspace.webp" alt="My teammate and me working at laptops with a small drone and controller on the table" /></a>
  <a href="/assets/lottrace/event.webp"><img class="m-0" src="/assets/lottrace/event.webp" alt="Two participants seated beneath the Agents, Everywhere Global Hackathon projection" /></a>
</div>

## The test I still want to run

I’d start with a full shift of dealership footage and have someone mark every crossing before looking at LotTrace’s output. I’d keep all views of the same visit together, hold out entire cameras and count missed crossings, duplicate events, wrong plates and how often someone had to step in.

Then I’d run the same recordings twice, once using just the best frame and once with consensus. Two frames a second apart can share exactly the same glare. I want to know how often that second vote actually fixes a mistake, and how often it just makes me more confident in it.
