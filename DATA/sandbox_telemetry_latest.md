# sandbox_telemetry_parse — 2026-12-16 21:19:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4030652 lines=8779
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3930 |
| `process_role_sample` | 3930 |
| `store_fuse_start` | 909 |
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
| `chromeBrowserPssKb` | {'int': 3930} |
| `chromeGpuPssKb` | {'int': 3930} |
| `chromeOtherPssKb` | {'int': 3930} |
| `chromeProcesses` | {'int': 3930} |
| `chromeProfiles` | {'int': 3930} |
| `chromeRendererMaxPssKb` | {'int': 3930} |
| `chromeRendererPssKb` | {'int': 3930} |
| `chromeRenderers` | {'int': 3930} |
| `chromeTabs` | {'int': 3930} |
| `chromeTabsProbedProfiles` | {'int': 3930} |
| `chromeUtilityPssKb` | {'int': 3930} |
| `desktopPssKb` | {'int': 3930} |
| `hostPssKb` | {'int': 3930} |
| `kind` | {'str': 3930} |
| `memAvailableKb` | {'int': 3930} |
| `memTotalKb` | {'int': 3930} |
| `otherPssKb` | {'int': 3930} |
| `processes` | {'int': 3930} |
| `pssFallbackProcesses` | {'int': 3930} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3930} |
| `boundedLogPssKb` | {'int': 3930} |
| `boxNodeOtherPssKb` | {'int': 3930} |
| `cookiePersistPssKb` | {'int': 3930} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3930} |
| `execDaemonWindowProcesses` | {'int': 3930} |
| `execDaemonWindowPssKb` | {'int': 3930} |
| `kind` | {'str': 3930} |
| `playwrightServerPssKb` | {'int': 3930} |
| `playwrightWorkerPssKb` | {'int': 3930} |
| `sandHostPssKb` | {'int': 3930} |
| `sessionSyncPssKb` | {'int': 3930} |
| `supervisorPssKb` | {'int': 3930} |
| `uaGovernorPssKb` | {'int': 3930} |
| `unrecognizedNodeProcesses` | {'int': 3930} |
| `unrecognizedNodePssKb` | {'int': 3930} |
| `webBotAuthPssKb` | {'int': 3930} |
| `windowRouterPssKb` | {'int': 3930} |
| `xfcePanelPssKb` | {'int': 3930} |
| `xvfbPssKb` | {'int': 3930} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 909} |
| `kind` | {'str': 909} |
| `source` | {'str': 909} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3930 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
