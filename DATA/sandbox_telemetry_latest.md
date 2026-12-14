# sandbox_telemetry_parse — 2026-12-14 22:57:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1998857 lines=4405
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1951 |
| `process_role_sample` | 1951 |
| `store_fuse_start` | 495 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 1951} |
| `chromeGpuPssKb` | {'int': 1951} |
| `chromeOtherPssKb` | {'int': 1951} |
| `chromeProcesses` | {'int': 1951} |
| `chromeProfiles` | {'int': 1951} |
| `chromeRendererMaxPssKb` | {'int': 1951} |
| `chromeRendererPssKb` | {'int': 1951} |
| `chromeRenderers` | {'int': 1951} |
| `chromeTabs` | {'int': 1951} |
| `chromeTabsProbedProfiles` | {'int': 1951} |
| `chromeUtilityPssKb` | {'int': 1951} |
| `desktopPssKb` | {'int': 1951} |
| `hostPssKb` | {'int': 1951} |
| `kind` | {'str': 1951} |
| `memAvailableKb` | {'int': 1951} |
| `memTotalKb` | {'int': 1951} |
| `otherPssKb` | {'int': 1951} |
| `processes` | {'int': 1951} |
| `pssFallbackProcesses` | {'int': 1951} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1951} |
| `boundedLogPssKb` | {'int': 1951} |
| `boxNodeOtherPssKb` | {'int': 1951} |
| `cookiePersistPssKb` | {'int': 1951} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1951} |
| `execDaemonWindowProcesses` | {'int': 1951} |
| `execDaemonWindowPssKb` | {'int': 1951} |
| `kind` | {'str': 1951} |
| `playwrightServerPssKb` | {'int': 1951} |
| `playwrightWorkerPssKb` | {'int': 1951} |
| `sandHostPssKb` | {'int': 1951} |
| `sessionSyncPssKb` | {'int': 1951} |
| `supervisorPssKb` | {'int': 1951} |
| `uaGovernorPssKb` | {'int': 1951} |
| `unrecognizedNodeProcesses` | {'int': 1951} |
| `unrecognizedNodePssKb` | {'int': 1951} |
| `webBotAuthPssKb` | {'int': 1951} |
| `windowRouterPssKb` | {'int': 1951} |
| `xfcePanelPssKb` | {'int': 1951} |
| `xvfbPssKb` | {'int': 1951} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 495} |
| `kind` | {'str': 495} |
| `source` | {'str': 495} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1951 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
