## Grant Emacs permission to use Mic

On MacOS by default whisper.el will likely fail silently, because MacOS won't allow access to the mic unless the app requested it and user grants it explicitly, so ffmpeg is likely getting killed with "abort trap: 6". Some solutions:

### 1. Add permission in app's `Info.plist`

(solution proposed by @oralokan)

Ensure the following entry exists inside the top-level `<dict>` in the `Info.plist`:

```
<!-- Microphone access -->
<key>NSMicrophoneUsageDescription</key>
<string>Emacs requires permission to access the Microphone.</string>
```

- If you compile Emacs yourself, append the entry in the template file (`nextstep/templates/Info.plist.in`) and rebuild.
- If you already have a pre-built Emacs.app, open `Emacs.app/Contents/Info.plist` and append it there.

Note that in the second case, editing `Info.plist` breaks any existing signature; on a locally built/unsigned copy macOS usually still launches the app, but if it refuses then re-sign the app ad-hoc:

```sh
codesign --force --sign - /Applications/Emacs.app
```

> [!TIP]
> If you attempt to run the codesign command above but receive a message which
> says /Applications/Emacs.app: Operation not permitted, this is because newer
> versions of SIP no longer allow signature changes of apps in the
> /Applications directory. As a workaround, move the entire Emacs.app directory
> to another location, like /tmp/Emacs.app, run the codesign command again,
> then move the re-signed app back into /Applications.

For the in-depth tutorial, read the full tutorial by @oralokan in [#36](https://github.com/natrys/whisper.el/issues/36)

### 2. Edit TCC database directly

Alternatively, as @doctorguile explained in [#12](https://github.com/natrys/whisper.el/issues/12), granting access to microphone resource might be done by adding a row for the particular service and app (Emacs) in the appropriate TCC database (sqlite). Note that this approach requires disabling System Integrity Protection (SIP) on macOS, since the TCC database is SIP-protected.

This was tested on MacOS 13.6:

```sh
$ cat <<EOF | sqlite3 ~/Library/Application\ Support/com.apple.TCC/TCC.db
insert into access values  ('kTCCServiceMicrophone','org.gnu.Emacs', 0, 2, 2, 1, null, null, null, 'UNUSED', null, 0, strftime('%s', 'now'));
select * from access where service = 'kTCCServiceMicrophone';
EOF
```

On MacOS 14.1.1 it was [reported](https://github.com/natrys/whisper.el/issues/18) that the schema had changed and now requires values for few more columns:

```sh
$ cat <<EOF | sqlite3 ~/Library/Application\ Support/com.apple.TCC/TCC.db
insert into access values  ('kTCCServiceMicrophone','org.gnu.Emacs', 0, 2, 2, 1, null, null, null, 'UNUSED', null, 0, strftime('%s', 'now'), null, null, 'UNUSED', 0);
select * from access where service = 'kTCCServiceMicrophone';
EOF
```

## What should be the value of `whisper--ffmpeg-input-device`?

User @rksm has this in their [config](https://gist.github.com/rksm/04be012be07671cd5e1dc6ec5b077e34/e4375503e682b629c56275930aa8769a1c21dd90) which parses the output of `ffmpeg -list_devices true -f avfoundation -i dummy` command to present you a menu where you can interactively select your input device. So perhaps you would want to include this code (credit to @rksm) in your config:

```elisp

(defun rk/get-ffmpeg-device ()
  "Gets the list of devices available to ffmpeg.
The output of the ffmpeg command is pretty messy, e.g.
  [AVFoundation indev @ 0x7f867f004580] AVFoundation video devices:
  [AVFoundation indev @ 0x7f867f004580] [0] FaceTime HD Camera (Built-in)
  [AVFoundation indev @ 0x7f867f004580] AVFoundation audio devices:
  [AVFoundation indev @ 0x7f867f004580] [0] Cam Link 4K
  [AVFoundation indev @ 0x7f867f004580] [1] MacBook Pro Microphone
so we need to parse it to get the list of devices.
The return value contains two lists, one for video devices and one for audio devices.
Each list contains a list of cons cells, where the car is the device number and the cdr is the device name."
  (unless (string-equal system-type "darwin")
    (error "This function is currently only supported on macOS"))

  (let ((lines (string-split (shell-command-to-string "ffmpeg -list_devices true -f avfoundation -i dummy || true") "\n")))
    (cl-loop with at-video-devices = nil
             with at-audio-devices = nil
             with video-devices = nil
             with audio-devices = nil
             for line in lines
             when (string-match "AVFoundation video devices:" line)
             do (setq at-video-devices t
                      at-audio-devices nil)
             when (string-match "AVFoundation audio devices:" line)
             do (setq at-audio-devices t
                      at-video-devices nil)
             when (and at-video-devices
                       (string-match "\\[\\([0-9]+\\)\\] \\(.+\\)" line))
             do (push (cons (string-to-number (match-string 1 line)) (match-string 2 line)) video-devices)
             when (and at-audio-devices
                       (string-match "\\[\\([0-9]+\\)\\] \\(.+\\)" line))
             do (push (cons (string-to-number (match-string 1 line)) (match-string 2 line)) audio-devices)
             finally return (list (nreverse video-devices) (nreverse audio-devices)))))

(defun rk/find-device-matching (string type)
  "Get the devices from `rk/get-ffmpeg-device' and look for a device
matching `STRING'. `TYPE' can be :video or :audio."
  (let* ((devices (rk/get-ffmpeg-device))
         (device-list (if (eq type :video)
                          (car devices)
                        (cadr devices))))
    (cl-loop for device in device-list
             when (string-match-p string (cdr device))
             return (car device))))

(defcustom rk/default-audio-device nil
  "The default audio device to use for whisper.el and outher audio processes."
  :type 'string)

(defun rk/select-default-audio-device (&optional device-name)
  "Interactively select an audio device to use for whisper.el and other audio processes.
If `DEVICE-NAME' is provided, it will be used instead of prompting the user."
  (interactive)
  (let* ((audio-devices (cadr (rk/get-ffmpeg-device)))
         (indexes (mapcar #'car audio-devices))
         (names (mapcar #'cdr audio-devices))
         (name (or device-name (completing-read "Select audio device: " names nil t))))
    (setq rk/default-audio-device (rk/find-device-matching name :audio))
    (when (boundp 'whisper--ffmpeg-input-device)
      (setq whisper--ffmpeg-input-device (format ":%s" rk/default-audio-device)))))

```

And do `M-x rk/select-default-audio-device` to interactively set `whisper--ffmpeg-input-device`.
