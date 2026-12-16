# sandbox_telemetry_parse — 2026-12-16 11:09:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3566602 lines=7794
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3477 |
| `process_role_sample` | 3477 |
| `store_fuse_start` | 830 |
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
| `chromeBrowserPssKb` | {'int': 3477} |
| `chromeGpuPssKb` | {'int': 3477} |
| `chromeOtherPssKb` | {'int': 3477} |
| `chromeProcesses` | {'int': 3477} |
| `chromeProfiles` | {'int': 3477} |
| `chromeRendererMaxPssKb` | {'int': 3477} |
| `chromeRendererPssKb` | {'int': 3477} |
| `chromeRenderers` | {'int': 3477} |
| `chromeTabs` | {'int': 3477} |
| `chromeTabsProbedProfiles` | {'int': 3477} |
| `chromeUtilityPssKb` | {'int': 3477} |
| `desktopPssKb` | {'int': 3477} |
| `hostPssKb` | {'int': 3477} |
| `kind` | {'str': 3477} |
| `memAvailableKb` | {'int': 3477} |
| `memTotalKb` | {'int': 3477} |
| `otherPssKb` | {'int': 3477} |
| `processes` | {'int': 3477} |
| `pssFallbackProcesses` | {'int': 3477} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3477} |
| `boundedLogPssKb` | {'int': 3477} |
| `boxNodeOtherPssKb` | {'int': 3477} |
| `cookiePersistPssKb` | {'int': 3477} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3477} |
| `execDaemonWindowProcesses` | {'int': 3477} |
| `execDaemonWindowPssKb` | {'int': 3477} |
| `kind` | {'str': 3477} |
| `playwrightServerPssKb` | {'int': 3477} |
| `playwrightWorkerPssKb` | {'int': 3477} |
| `sandHostPssKb` | {'int': 3477} |
| `sessionSyncPssKb` | {'int': 3477} |
| `supervisorPssKb` | {'int': 3477} |
| `uaGovernorPssKb` | {'int': 3477} |
| `unrecognizedNodeProcesses` | {'int': 3477} |
| `unrecognizedNodePssKb` | {'int': 3477} |
| `webBotAuthPssKb` | {'int': 3477} |
| `windowRouterPssKb` | {'int': 3477} |
| `xfcePanelPssKb` | {'int': 3477} |
| `xvfbPssKb` | {'int': 3477} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 830} |
| `kind` | {'str': 830} |
| `source` | {'str': 830} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3477 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
