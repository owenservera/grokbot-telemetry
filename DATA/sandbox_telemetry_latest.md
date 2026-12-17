# sandbox_telemetry_parse — 2026-12-17 20:49:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5113301 lines=11102
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4985 |
| `process_role_sample` | 4985 |
| `store_fuse_start` | 1122 |
| `egress_tunnel` | 5 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 4985} |
| `chromeGpuPssKb` | {'int': 4985} |
| `chromeOtherPssKb` | {'int': 4985} |
| `chromeProcesses` | {'int': 4985} |
| `chromeProfiles` | {'int': 4985} |
| `chromeRendererMaxPssKb` | {'int': 4985} |
| `chromeRendererPssKb` | {'int': 4985} |
| `chromeRenderers` | {'int': 4985} |
| `chromeTabs` | {'int': 4985} |
| `chromeTabsProbedProfiles` | {'int': 4985} |
| `chromeUtilityPssKb` | {'int': 4985} |
| `desktopPssKb` | {'int': 4985} |
| `hostPssKb` | {'int': 4985} |
| `kind` | {'str': 4985} |
| `memAvailableKb` | {'int': 4985} |
| `memTotalKb` | {'int': 4985} |
| `otherPssKb` | {'int': 4985} |
| `processes` | {'int': 4985} |
| `pssFallbackProcesses` | {'int': 4985} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4985} |
| `boundedLogPssKb` | {'int': 4985} |
| `boxNodeOtherPssKb` | {'int': 4985} |
| `cookiePersistPssKb` | {'int': 4985} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4985} |
| `execDaemonWindowProcesses` | {'int': 4985} |
| `execDaemonWindowPssKb` | {'int': 4985} |
| `kind` | {'str': 4985} |
| `playwrightServerPssKb` | {'int': 4985} |
| `playwrightWorkerPssKb` | {'int': 4985} |
| `sandHostPssKb` | {'int': 4985} |
| `sessionSyncPssKb` | {'int': 4985} |
| `supervisorPssKb` | {'int': 4985} |
| `uaGovernorPssKb` | {'int': 4985} |
| `unrecognizedNodeProcesses` | {'int': 4985} |
| `unrecognizedNodePssKb` | {'int': 4985} |
| `webBotAuthPssKb` | {'int': 4985} |
| `windowRouterPssKb` | {'int': 4985} |
| `xfcePanelPssKb` | {'int': 4985} |
| `xvfbPssKb` | {'int': 4985} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1122} |
| `kind` | {'str': 1122} |
| `source` | {'str': 1122} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4985 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
