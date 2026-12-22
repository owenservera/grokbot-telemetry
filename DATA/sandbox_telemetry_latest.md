# sandbox_telemetry_parse — 2026-12-22 01:10:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7090618 lines=15375
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6919 |
| `process_role_sample` | 6919 |
| `store_fuse_start` | 1525 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 6919} |
| `chromeGpuPssKb` | {'int': 6919} |
| `chromeOtherPssKb` | {'int': 6919} |
| `chromeProcesses` | {'int': 6919} |
| `chromeProfiles` | {'int': 6919} |
| `chromeRendererMaxPssKb` | {'int': 6919} |
| `chromeRendererPssKb` | {'int': 6919} |
| `chromeRenderers` | {'int': 6919} |
| `chromeTabs` | {'int': 6919} |
| `chromeTabsProbedProfiles` | {'int': 6919} |
| `chromeUtilityPssKb` | {'int': 6919} |
| `desktopPssKb` | {'int': 6919} |
| `hostPssKb` | {'int': 6919} |
| `kind` | {'str': 6919} |
| `memAvailableKb` | {'int': 6919} |
| `memTotalKb` | {'int': 6919} |
| `otherPssKb` | {'int': 6919} |
| `processes` | {'int': 6919} |
| `pssFallbackProcesses` | {'int': 6919} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6919} |
| `boundedLogPssKb` | {'int': 6919} |
| `boxNodeOtherPssKb` | {'int': 6919} |
| `cookiePersistPssKb` | {'int': 6919} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6919} |
| `execDaemonWindowProcesses` | {'int': 6919} |
| `execDaemonWindowPssKb` | {'int': 6919} |
| `kind` | {'str': 6919} |
| `playwrightServerPssKb` | {'int': 6919} |
| `playwrightWorkerPssKb` | {'int': 6919} |
| `sandHostPssKb` | {'int': 6919} |
| `sessionSyncPssKb` | {'int': 6919} |
| `supervisorPssKb` | {'int': 6919} |
| `uaGovernorPssKb` | {'int': 6919} |
| `unrecognizedNodeProcesses` | {'int': 6919} |
| `unrecognizedNodePssKb` | {'int': 6919} |
| `webBotAuthPssKb` | {'int': 6919} |
| `windowRouterPssKb` | {'int': 6919} |
| `xfcePanelPssKb` | {'int': 6919} |
| `xvfbPssKb` | {'int': 6919} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1525} |
| `kind` | {'str': 1525} |
| `source` | {'str': 1525} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6919 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
