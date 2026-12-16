# sandbox_telemetry_parse — 2026-12-16 15:18:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3751202 lines=8188
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3657 |
| `process_role_sample` | 3657 |
| `store_fuse_start` | 864 |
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
| `chromeBrowserPssKb` | {'int': 3657} |
| `chromeGpuPssKb` | {'int': 3657} |
| `chromeOtherPssKb` | {'int': 3657} |
| `chromeProcesses` | {'int': 3657} |
| `chromeProfiles` | {'int': 3657} |
| `chromeRendererMaxPssKb` | {'int': 3657} |
| `chromeRendererPssKb` | {'int': 3657} |
| `chromeRenderers` | {'int': 3657} |
| `chromeTabs` | {'int': 3657} |
| `chromeTabsProbedProfiles` | {'int': 3657} |
| `chromeUtilityPssKb` | {'int': 3657} |
| `desktopPssKb` | {'int': 3657} |
| `hostPssKb` | {'int': 3657} |
| `kind` | {'str': 3657} |
| `memAvailableKb` | {'int': 3657} |
| `memTotalKb` | {'int': 3657} |
| `otherPssKb` | {'int': 3657} |
| `processes` | {'int': 3657} |
| `pssFallbackProcesses` | {'int': 3657} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3657} |
| `boundedLogPssKb` | {'int': 3657} |
| `boxNodeOtherPssKb` | {'int': 3657} |
| `cookiePersistPssKb` | {'int': 3657} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3657} |
| `execDaemonWindowProcesses` | {'int': 3657} |
| `execDaemonWindowPssKb` | {'int': 3657} |
| `kind` | {'str': 3657} |
| `playwrightServerPssKb` | {'int': 3657} |
| `playwrightWorkerPssKb` | {'int': 3657} |
| `sandHostPssKb` | {'int': 3657} |
| `sessionSyncPssKb` | {'int': 3657} |
| `supervisorPssKb` | {'int': 3657} |
| `uaGovernorPssKb` | {'int': 3657} |
| `unrecognizedNodeProcesses` | {'int': 3657} |
| `unrecognizedNodePssKb` | {'int': 3657} |
| `webBotAuthPssKb` | {'int': 3657} |
| `windowRouterPssKb` | {'int': 3657} |
| `xfcePanelPssKb` | {'int': 3657} |
| `xvfbPssKb` | {'int': 3657} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 864} |
| `kind` | {'str': 864} |
| `source` | {'str': 864} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3657 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
