# CallRaven

**A containerised SIP softphone and test tool for phone systems.** It places and answers real calls, then captures, measures, transcribes and grades them, from its web UI or entirely through its REST API.

CallRaven is for the people who build, run and change phone systems: PBXs, SIP trunks, IVRs and contact-centre voicebots. A desk phone tells you a call worked. CallRaven tells you what was said, what the network did, how it sounded, and whether it still behaves the way it did last week, and it can do that on a schedule, from CI, with nobody listening.

![CallRaven during a call to an IVR: the call card with live quality figures and the transcript as it happens](images/01-call-in-progress.png)

*A call to a test IVR (Asterisk's voicemail menu), 19 seconds in: Opus, no loss, 0 ms jitter, MOS 4.35 both ways, 1 ms round trip, and the menu's words in the transcript on the right.*

---

## At a glance

| | |
|---|---|
| **Softphone** | SIP over UDP, TCP, TLS and WebSocket; IPv4 and IPv6; Opus, G.722, G.711, and AMR or G.729 on receive if enabled; SRTP; optional H.264 video; STIR/SHAKEN caller-identity checks; hold, call waiting, transfers, 3-way conference; DTMF both ways |
| **Every call recorded and measured** | A packet capture of every SIP message and all the audio, a SIP ladder diagram, live MOS, loss, jitter and round-trip time, call-quality trends over weeks |
| **Every word transcribed** | Live and post-call transcription on the box (Whisper), split by who was speaking; recordings kept locally or sent to a SIP-REC recorder |
| **Automated testing** | Test plans, IVR mapping with change detection, voicebot tests with a scripted or AI caller, load testing, scheduled runs with webhook or Slack alerts, sign-off reports |
| **AI where it helps** | Plain-English explanations of failed calls, AI-judged checks, an AI caller and an AI voicebot, with Claude or a model you run yourself |
| **Built to be driven** | A REST API and WebSockets for everything the UI does, an OpenAPI spec, and one call to run any test from CI and get a pass or fail; registration and scheduled-run figures for Prometheus |

It runs as one container, needs no audio hardware, and works headless.

---

## A softphone you can script

CallRaven registers to your PBX like any phone, or stands in for your carrier on an IP trunk, and places and answers calls from the browser or the API. It does everything a desk phone does in a test lab: hold and resume, call waiting, blind and attended transfer, a 3-way conference, DTMF in either direction, playing a recording into the call.

What a desk phone can't do is present any caller ID you like, add your own SIP headers to test routing and number presentation, refuse calls with a chosen SIP code to test hunt groups and failover, or play dead entirely so a caller's INVITE times out.

![An incoming call showing the caller ID and the P-Asserted-Identity header it arrived with](images/02-caller-id-headers.png)

*Another CallRaven called this one with a P-Asserted-Identity and a test header; the ringing call shows what the PBX actually passed through.*

It also gets the awkward corners of SIP right, the ones that interop testing finds first: reliable provisional responses (PRACK), session timers, mid-call re-INVITEs that change codecs or renumber payload types, SRTP re-keys, T.38 fax switch-overs, STUN for media behind NAT.

### Video calls

Video is optional and off until you turn it on. Upload any clip and CallRaven transcodes it once to H.264 (Constrained Baseline, 640x480 at 25 fps), the profile desk phones and PBXs expect. A call can then send that clip while it records whatever comes back. The Video Files list shows each clip's H.264 profile, size, frame rate and frame count, so you know exactly what you are offering. Two sample audio clips and a short test video come with it.

During a call, the Video panel shows both directions: the clip going out, and a still of the far end's picture about once a second. If the incoming video stops, "No frames for N s" appears within about three seconds, and it clears as soon as frames return. A far end that hasn't sent a keyframe yet shows as waiting, not as frozen, so "the picture's frozen" stops being a guess. The stills are made from the newest keyframe on the box, never saved, and capped so a load test of many video calls can't swamp the machine.

A phone on mobile data or a stream relayed by a PBX may send a keyframe only every ten seconds or more. When both ends agree to it in the call setup, CallRaven asks the far end for a fresh keyframe (an RTCP picture-loss request) instead of waiting, and when the far end asks CallRaven, it resends its latest keyframe. The call card counts the requests each way. Some PBXs drop that part of the call setup, and then the picture waits for the sender's next keyframe as before.

![A two-way video call: the far end's picture updating as still 12, and the outgoing test clip below it](images/13-video-call.png)

*CallRaven calling another CallRaven through Asterisk, each sending a test pattern. The incoming still is a live picture from the far end, refreshed about once a second.*

Video calls are measured like audio ones. Under the audio figures, the call card shows the video coming in: frame rate, bitrate, packet loss, jitter, picture size, how often keyframes arrive, pictures dropped, and freezes (how many, and for how long). Below that are the frame rate and bitrate going out. Freezes are counted even with the stills turned off. The same figures are saved with the call in the history and the CSV export. There's no standard MOS score for video, so CallRaven shows the measured figures rather than make one up.

<img src="images/15-video-quality.png" width="440" alt="The call card during a video call: audio MOS 4.35 both ways, and a Video block with 24.9 fps and 487 kbps received, 0% loss, 0 ms jitter, 640x480, a keyframe every second, no freezes, no dropped pictures, 24.9 fps and 487 kbps sent, no picture-loss requests and 7 keyframes">

*A video call's figures: the audio (Opus, MOS 4.35 both ways) and, below it, the video: 24.9 fps and 487 kbps each way, no loss, freezes or dropped pictures, and no keyframe requests needed.*

<img src="images/14-video-files.png" width="300" alt="The Video Files list: a clip transcoded to H.264 profile 42c01e, 640x480 at 25 fps, 150 frames">

---

## See exactly what happened

Every call keeps a packet capture with every SIP message and all of its RTP and RTCP, ready for Wireshark. Without leaving the browser, the **SIP ladder** draws the message flow between the participants, with the SDP of each offer and answer, and where the audio started in each direction, so one-way audio stands out at a glance.

![The SIP ladder of a call: INVITE, the 401 challenge, the answer, RTP both ways, with each message's SDP](images/03-sip-ladder.png)

While a call is up, CallRaven shows its codec, packets, loss, jitter and round-trip time, and an estimated MOS (ITU-T E-model) for what you hear and what the far end hears. Video calls add their own frame rate, bitrate, loss, jitter and freezes. Every call's figures go into the history, and **Trends** looks across weeks of calls for routes and trunks that are getting worse: "jitter on calls to 2000 via trunk-b has risen from 3 ms to 16 ms since Wednesday".

![Call trends over 14 days: one route flagged, and each route's MOS, jitter, loss and failures](images/04-trends.png)

*278 calls on 5 routes over two weeks. One thing stands out: 36% of calls via 192.0.2.20 failed (8 of 22), while every other route is clean.*

---

## Hear and read every call

**Listen** plays the call in the browser, both sides. Every call can be recorded, locally or to a SIP-REC compliance recorder, and transcribed as it happens and again afterwards, by a Whisper model running on the box (or a GPU server you point it at): the far end and CallRaven's own audio on separate channels, so the transcript says who said what.

A call's evidence can be downloaded as one zip: the SIP ladder, the packet capture with credentials and media keys masked, the recording, transcript and measurements.

![The live transcript during a call](images/05-live-transcript.png)

---

## Test it automatically

Hand-testing a phone system means calling it, listening, pressing keys and writing down what happened. CallRaven does that for you, the same way every time.

### Test plans

A test plan is a call and a list of checks: answered within 10 seconds, the codec is Opus, the audio flows both ways, the menu offers billing, press 2, it says "leave your message", the caller hangs up, MOS above 3.5. Each step passes or fails and says what it found. Plans are written in a few lines of YAML (so they live in git), built in the UI, or drafted by AI from a sentence.

![A test plan run against an IVR: every step passed, with what was heard](images/06-test-plan-run.png)

```yaml
name: Acme IVR - opening hours
steps:
  - call: 7100
    answerWithinS: 10
  - audio
  - hear: a menu offering sales, technical support, billing and opening hours   # judged by AI
    timeoutS: 60
  - press: 4
  - hearWords: Monday to Friday
    timeoutS: 60
  - hangup
  - quality: {minMos: 3.5, maxLossPercent: 1}
```

Finished runs become **sign-off reports**: an HTML page, a PDF, or JUnit for CI, with each step, the call's quality, the transcript, and an optional summary.

![A sign-off report for the test run](images/07-sign-off-report.png)

### IVR maps

Give CallRaven the number of an IVR and it maps the whole menu tree on its own: one call per menu, listening to each prompt, working out which keys it offers, and going down every branch. Map it again after a change and it lists exactly what's different: an option added or gone, a prompt that says something new, opening hours that changed.

![An IVR map drawn as a diagram, with a new option and a changed message picked out](images/08-ivr-map-diagram.png)

*The Acme test IVR mapped again after a change: a new option 8 (forward the message) appeared, and the prompt after option 1 now says something different.*

### Voicebot tests

Contact centres are replacing keypad menus with voicebots you talk to. CallRaven tests them by holding a real spoken conversation: a scripted caller, or one played by AI from a goal and a few facts, speaking in a synthesised voice. It listens to each reply, answers when the bot stops, and grades what the bot said.

It also tests what real callers do to a bot: it times every answer, talks over the bot to see whether it stops, coughs to see whether it doesn't, and puts it on a bad line: café noise, packet loss, jitter, a narrowband codec. **Compare lines** runs one scenario on a clean line and on bad ones, and tells you whether a failure was the line or the bot.

It also checks the handoff to a person. Where the phone system bridges the call, the person must say a one-word passphrase that the bot never hears.

![A voicebot test against a bot that was talked over and coughed at](images/09-voicebot-test.png)

*CallRaven's own voice agent under test. It talked through a cough (good), but kept talking for 5.5 s after the caller interrupted, lost the account number said over it, and once took 32.7 s to answer.*

![The same voicebot test screen in the dark theme, against a stand-in bot](images/09-voicebot-test-dark.png)

*The dark theme, against a stand-in bot: six turns, answers in 1.2 s on average. It said goodbye as expected, but kept talking for 1.0 s after the caller interrupted it, so the 150 ms check failed.*

![One scripted scenario compared on a clean line, café noise, burst loss with jitter, and a narrowband codec](images/10-compare-lines.png)

*A scripted billing scenario on four lines: clean, busy café noise at 10 dB SNR, 5% burst loss with up to 60 ms jitter, and PCMA only. It passed on all four, so a bad line isn't what breaks this bot.*

CallRaven can also **be** the voicebot: give it a role and it answers calls and holds the conversation, which makes a second CallRaven a target your tests can really talk to. It can call out to your own HTTP services mid-conversation, to look up an account or book a slot, the way a production bot would.

### Load runs

How does the PBX cope with 50 calls at once? CallRaven places them, from a block of extensions so the PBX sees 50 phones, and measures every call's setup time and quality. It can also be the carrier at the far end of a trunk and answer whatever the PBX sends it, or have 50 phones register at once, as after a power cut, and time the registrar.

![A load run: 20 calls from 10 extensions, all answered](images/11-load-calls.png)

*20 calls from 10 extensions to a FreePBX echo test, 10 at once: all answered, setup p95 32 ms, no loss, MOS 4.37. A registration run on the same extensions registered all 10 in 17 ms (p95), refreshed and unregistered them.*

![A load run in the dark theme: 20 calls at once to an echo test, all answered](images/11-load-calls-dark.png)

*The dark theme: 20 calls at once to an echo test, all 20 answered, none failed, MOS 4.37 (p5).*

All three modes were later run at a larger size against a FreePBX 17 virtual machine: 50 of 50 phones registered (p95 8 ms) and refreshed, 77 of 77 calls answered with 20 at once (setup p95 18 ms, MOS 4.37), and 40 of 40 calls from the PBX answered. That run found and fixed a false "wrong password": a duplicated 401 challenge is now treated as the retransmission it is.

### On a schedule

A saved test plan can run on its own, every few minutes or at cron times. When a run fails, CallRaven posts an alert to a webhook or a Slack channel, and sends one all-clear when it passes again. Each schedule shows its last result, how long it has been failing and when it runs next, and can be paused, run now or sent a test alert. Scheduled runs take turns with manual ones, and the webhook address is stored encrypted, like the other credentials.

### From CI

Everything above runs through the API, and one request, `POST /api/runs`, starts any test and answers with a verdict when it's done, with a JUnit report for the CI job. A nightly job can map the IVR, run the voicebot tests and fail the build when something changed.

---

## AI, on your terms

AI is optional and off until you turn it on. When it's on, it explains a failed call in plain English from its signalling and measurements, judges checks by meaning ("the bot confirmed the new address"), plays the caller in voicebot tests, plays the bot as the voice agent, and writes report summaries and trend notes. It works with Claude or a model you run yourself (Ollama and the like), so call data can stay on your network; what it says is checked against the data, and a number it makes up is caught.

![A finished call's details in the history, with an AI explanation panel below them](images/12-ai-explain.png)

*Where the explanation appears: under a call's details in the history, with the model's name and the time it answered. The text in this picture comes from a stand-in model with a fixed reply, used to show the layout; it is not a real analysis of the call.*

---

## On a phone

The same web UI works on a phone. Below tablet width it becomes one column: registration, settings and the tests fold away behind one bar so the dialer comes first, and everything else, from live call quality to test runs and call history, works as it does on a desktop.

<p>
  <img src="images/m1-dialer.png" width="190" alt="The dialer on a phone">
  <img src="images/m2-call.png" width="190" alt="A call in progress on a phone, with live quality figures">
  <img src="images/m3-test-run.png" width="190" alt="A test plan run on a phone">
  <img src="images/m4-history-dark.png" width="190" alt="The call history on a phone, in the dark theme">
</p>

*The dialer, a call in progress with its quality figures, a test plan run, and the call history, at 390 px wide.*

<p>
  <img src="images/m4-history.png" width="190" alt="A call's details in the history on a phone, in the light theme">
</p>

*One call's details in the light theme: codec, packets, loss, jitter, MOS both ways, round trip and signalling times.*

---

## How it runs

One container (Docker or Podman), host networking, running as an ordinary user rather than root, and a web UI on port 3000, served over HTTPS by default with its own certificate or one you upload. Stored SIP and API credentials are encrypted at rest, and captures and recordings can be too. Everything it needs is inside: the SIP stack, packet capture without tcpdump, the speech recognition, the synthesised voice. A REST API and WebSockets cover everything the UI does, documented in an OpenAPI 3.1 spec, behind one API key.

---

## Status

CallRaven is under active development. Its own CI places real calls through Asterisk on every change: calls and transfers, codecs, SRTP, IPv6, PRACK, T.38, H.264 video, test plans, IVR maps, voicebot tests and load runs among them. Video calls send a prepared clip, record what comes back, and show the far end's picture during the call; smooth live playback in the browser could come later. Calls handed to another person are now checked for audio both ways, and CallRaven refuses an incoming transfer request unless it is set up to follow it. Since the screenshots on this page were taken, the web UI has gained new light and dark themes and can follow the system setting.

