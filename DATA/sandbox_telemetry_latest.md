# sandbox_telemetry_parse — 2026-12-16 23:23:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4131039 lines=8992
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4028 |
| `process_role_sample` | 4028 |
| `store_fuse_start` | 926 |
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
| `chromeBrowserPssKb` | {'int': 4028} |
| `chromeGpuPssKb` | {'int': 4028} |
| `chromeOtherPssKb` | {'int': 4028} |
| `chromeProcesses` | {'int': 4028} |
| `chromeProfiles` | {'int': 4028} |
| `chromeRendererMaxPssKb` | {'int': 4028} |
| `chromeRendererPssKb` | {'int': 4028} |
| `chromeRenderers` | {'int': 4028} |
| `chromeTabs` | {'int': 4028} |
| `chromeTabsProbedProfiles` | {'int': 4028} |
| `chromeUtilityPssKb` | {'int': 4028} |
| `desktopPssKb` | {'int': 4028} |
| `hostPssKb` | {'int': 4028} |
| `kind` | {'str': 4028} |
| `memAvailableKb` | {'int': 4028} |
| `memTotalKb` | {'int': 4028} |
| `otherPssKb` | {'int': 4028} |
| `processes` | {'int': 4028} |
| `pssFallbackProcesses` | {'int': 4028} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4028} |
| `boundedLogPssKb` | {'int': 4028} |
| `boxNodeOtherPssKb` | {'int': 4028} |
| `cookiePersistPssKb` | {'int': 4028} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4028} |
| `execDaemonWindowProcesses` | {'int': 4028} |
| `execDaemonWindowPssKb` | {'int': 4028} |
| `kind` | {'str': 4028} |
| `playwrightServerPssKb` | {'int': 4028} |
| `playwrightWorkerPssKb` | {'int': 4028} |
| `sandHostPssKb` | {'int': 4028} |
| `sessionSyncPssKb` | {'int': 4028} |
| `supervisorPssKb` | {'int': 4028} |
| `uaGovernorPssKb` | {'int': 4028} |
| `unrecognizedNodeProcesses` | {'int': 4028} |
| `unrecognizedNodePssKb` | {'int': 4028} |
| `webBotAuthPssKb` | {'int': 4028} |
| `windowRouterPssKb` | {'int': 4028} |
| `xfcePanelPssKb` | {'int': 4028} |
| `xvfbPssKb` | {'int': 4028} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 926} |
| `kind` | {'str': 926} |
| `source` | {'str': 926} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4028 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
