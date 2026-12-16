# sandbox_telemetry_parse — 2026-12-16 08:17:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3441726 lines=7530
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3355 |
| `process_role_sample` | 3355 |
| `store_fuse_start` | 810 |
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
| `chromeBrowserPssKb` | {'int': 3355} |
| `chromeGpuPssKb` | {'int': 3355} |
| `chromeOtherPssKb` | {'int': 3355} |
| `chromeProcesses` | {'int': 3355} |
| `chromeProfiles` | {'int': 3355} |
| `chromeRendererMaxPssKb` | {'int': 3355} |
| `chromeRendererPssKb` | {'int': 3355} |
| `chromeRenderers` | {'int': 3355} |
| `chromeTabs` | {'int': 3355} |
| `chromeTabsProbedProfiles` | {'int': 3355} |
| `chromeUtilityPssKb` | {'int': 3355} |
| `desktopPssKb` | {'int': 3355} |
| `hostPssKb` | {'int': 3355} |
| `kind` | {'str': 3355} |
| `memAvailableKb` | {'int': 3355} |
| `memTotalKb` | {'int': 3355} |
| `otherPssKb` | {'int': 3355} |
| `processes` | {'int': 3355} |
| `pssFallbackProcesses` | {'int': 3355} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3355} |
| `boundedLogPssKb` | {'int': 3355} |
| `boxNodeOtherPssKb` | {'int': 3355} |
| `cookiePersistPssKb` | {'int': 3355} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3355} |
| `execDaemonWindowProcesses` | {'int': 3355} |
| `execDaemonWindowPssKb` | {'int': 3355} |
| `kind` | {'str': 3355} |
| `playwrightServerPssKb` | {'int': 3355} |
| `playwrightWorkerPssKb` | {'int': 3355} |
| `sandHostPssKb` | {'int': 3355} |
| `sessionSyncPssKb` | {'int': 3355} |
| `supervisorPssKb` | {'int': 3355} |
| `uaGovernorPssKb` | {'int': 3355} |
| `unrecognizedNodeProcesses` | {'int': 3355} |
| `unrecognizedNodePssKb` | {'int': 3355} |
| `webBotAuthPssKb` | {'int': 3355} |
| `windowRouterPssKb` | {'int': 3355} |
| `xfcePanelPssKb` | {'int': 3355} |
| `xvfbPssKb` | {'int': 3355} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 810} |
| `kind` | {'str': 810} |
| `source` | {'str': 810} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3355 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
