# Project: Kosmochlor

This project brief may change at any time, so keep an eye on it.

## Permissions

You MAY:

* read, write and delete files in the project directory *only*
* run `git init` and `git commit`

You MUST NOT:

* run any `git` commands which are not explicitly permitted
* guess at a solution; precise and accurate solutions are required

You MUST:

* immediately stop and report on discovering that you lack needed data

## Project Brief

Kosmochlor (K) is a command-line tool written in Go.

Of prime concern is cost. K must never incur any cost; it must error and exit first.

K has two distinct phases, expressed as separate sub-commands:

1. Request an AI API for some sound files matching the user input. The response must include download URLs. Check the URLs with the VirusTotal (VT) API. Drop any URL with a less than perfect report. Download the remaining files. Create multiple layers according to the user input. Each layer must be precisely the length specified in the user input. Arrange the downloaded files in the layers according to the user input. Output the layers as uncompressed wav files.

2. Merge the layers into a single soundscape. Output will be an uncompressed wav file.

We also need a sub-command to resume a previous first-phase run which was ended by a VirusTotal HTTP 429 error. It should accept a batch of URLs and start at the download part of the first phase.

We also need a sub-command if we wish to skip the AI, VT and download part entirely and submit a folder of sound samples instead.

## AI Model Considerations

We prefer 'medium' models, as we want opinions not deep thought, but we also care about the results. As a good citizen of the Internet, we always request token-efficiency from AI agents and use the lowest model which will do a good job.

The AI model must be configurable, as the current state of technology is in violent flux.

## VirusTotal Rules

VirusTotal has rules which we must and shall respect. If we can't obey the rules, K must error and exit.

Always query the URL hash first to see if it was recently scanned instead of forcing a fresh re-scan. If it wasn't scanned yet, only then request a scan.

DO NOT exceed four requests per minute. Sleep the process if necessary to achieve this. Trim down the number of requests if over 500, taking care to ensure we still cover the entire soundscape.

If VirusTotal returns HTTP 429, stop immediately and report all URLs for manual checking.

## User Input

Input MUST:

* specify a time length.
* specify at least one layer. There will probably be at least a 'background' and a 'foreground' layer, maybe a few more. The maximum number of layers is seven.

## Implementation Details

Sounds requested must be free-to-use and non-copyright-encumbered. This must of course be included in the AI prompt.

We prefer CGO_ENABLED=0.

We prefer the 'docopt' library for usage strings, input flag processing and source documentation.

User input is accepted on stdin.
