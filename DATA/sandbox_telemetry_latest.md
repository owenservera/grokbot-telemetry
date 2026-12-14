# sandbox_telemetry_parse — 2026-12-14 23:01:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2002897 lines=4413
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1955 |
| `process_role_sample` | 1955 |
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
| `chromeBrowserPssKb` | {'int': 1955} |
| `chromeGpuPssKb` | {'int': 1955} |
| `chromeOtherPssKb` | {'int': 1955} |
| `chromeProcesses` | {'int': 1955} |
| `chromeProfiles` | {'int': 1955} |
| `chromeRendererMaxPssKb` | {'int': 1955} |
| `chromeRendererPssKb` | {'int': 1955} |
| `chromeRenderers` | {'int': 1955} |
| `chromeTabs` | {'int': 1955} |
| `chromeTabsProbedProfiles` | {'int': 1955} |
| `chromeUtilityPssKb` | {'int': 1955} |
| `desktopPssKb` | {'int': 1955} |
| `hostPssKb` | {'int': 1955} |
| `kind` | {'str': 1955} |
| `memAvailableKb` | {'int': 1955} |
| `memTotalKb` | {'int': 1955} |
| `otherPssKb` | {'int': 1955} |
| `processes` | {'int': 1955} |
| `pssFallbackProcesses` | {'int': 1955} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1955} |
| `boundedLogPssKb` | {'int': 1955} |
| `boxNodeOtherPssKb` | {'int': 1955} |
| `cookiePersistPssKb` | {'int': 1955} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1955} |
| `execDaemonWindowProcesses` | {'int': 1955} |
| `execDaemonWindowPssKb` | {'int': 1955} |
| `kind` | {'str': 1955} |
| `playwrightServerPssKb` | {'int': 1955} |
| `playwrightWorkerPssKb` | {'int': 1955} |
| `sandHostPssKb` | {'int': 1955} |
| `sessionSyncPssKb` | {'int': 1955} |
| `supervisorPssKb` | {'int': 1955} |
| `uaGovernorPssKb` | {'int': 1955} |
| `unrecognizedNodeProcesses` | {'int': 1955} |
| `unrecognizedNodePssKb` | {'int': 1955} |
| `webBotAuthPssKb` | {'int': 1955} |
| `windowRouterPssKb` | {'int': 1955} |
| `xfcePanelPssKb` | {'int': 1955} |
| `xvfbPssKb` | {'int': 1955} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 495} |
| `kind` | {'str': 495} |
| `source` | {'str': 495} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1955 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
