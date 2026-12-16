# sandbox_telemetry_parse — 2026-12-16 04:08:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3265780 lines=7148
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3184 |
| `process_role_sample` | 3184 |
| `store_fuse_start` | 770 |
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
| `chromeBrowserPssKb` | {'int': 3184} |
| `chromeGpuPssKb` | {'int': 3184} |
| `chromeOtherPssKb` | {'int': 3184} |
| `chromeProcesses` | {'int': 3184} |
| `chromeProfiles` | {'int': 3184} |
| `chromeRendererMaxPssKb` | {'int': 3184} |
| `chromeRendererPssKb` | {'int': 3184} |
| `chromeRenderers` | {'int': 3184} |
| `chromeTabs` | {'int': 3184} |
| `chromeTabsProbedProfiles` | {'int': 3184} |
| `chromeUtilityPssKb` | {'int': 3184} |
| `desktopPssKb` | {'int': 3184} |
| `hostPssKb` | {'int': 3184} |
| `kind` | {'str': 3184} |
| `memAvailableKb` | {'int': 3184} |
| `memTotalKb` | {'int': 3184} |
| `otherPssKb` | {'int': 3184} |
| `processes` | {'int': 3184} |
| `pssFallbackProcesses` | {'int': 3184} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3184} |
| `boundedLogPssKb` | {'int': 3184} |
| `boxNodeOtherPssKb` | {'int': 3184} |
| `cookiePersistPssKb` | {'int': 3184} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3184} |
| `execDaemonWindowProcesses` | {'int': 3184} |
| `execDaemonWindowPssKb` | {'int': 3184} |
| `kind` | {'str': 3184} |
| `playwrightServerPssKb` | {'int': 3184} |
| `playwrightWorkerPssKb` | {'int': 3184} |
| `sandHostPssKb` | {'int': 3184} |
| `sessionSyncPssKb` | {'int': 3184} |
| `supervisorPssKb` | {'int': 3184} |
| `uaGovernorPssKb` | {'int': 3184} |
| `unrecognizedNodeProcesses` | {'int': 3184} |
| `unrecognizedNodePssKb` | {'int': 3184} |
| `webBotAuthPssKb` | {'int': 3184} |
| `windowRouterPssKb` | {'int': 3184} |
| `xfcePanelPssKb` | {'int': 3184} |
| `xvfbPssKb` | {'int': 3184} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 770} |
| `kind` | {'str': 770} |
| `source` | {'str': 770} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3184 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
