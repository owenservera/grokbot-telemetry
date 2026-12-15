# sandbox_telemetry_parse — 2026-12-15 08:06:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2399011 lines=5267
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2341 |
| `process_role_sample` | 2341 |
| `store_fuse_start` | 577 |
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
| `chromeBrowserPssKb` | {'int': 2341} |
| `chromeGpuPssKb` | {'int': 2341} |
| `chromeOtherPssKb` | {'int': 2341} |
| `chromeProcesses` | {'int': 2341} |
| `chromeProfiles` | {'int': 2341} |
| `chromeRendererMaxPssKb` | {'int': 2341} |
| `chromeRendererPssKb` | {'int': 2341} |
| `chromeRenderers` | {'int': 2341} |
| `chromeTabs` | {'int': 2341} |
| `chromeTabsProbedProfiles` | {'int': 2341} |
| `chromeUtilityPssKb` | {'int': 2341} |
| `desktopPssKb` | {'int': 2341} |
| `hostPssKb` | {'int': 2341} |
| `kind` | {'str': 2341} |
| `memAvailableKb` | {'int': 2341} |
| `memTotalKb` | {'int': 2341} |
| `otherPssKb` | {'int': 2341} |
| `processes` | {'int': 2341} |
| `pssFallbackProcesses` | {'int': 2341} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2341} |
| `boundedLogPssKb` | {'int': 2341} |
| `boxNodeOtherPssKb` | {'int': 2341} |
| `cookiePersistPssKb` | {'int': 2341} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2341} |
| `execDaemonWindowProcesses` | {'int': 2341} |
| `execDaemonWindowPssKb` | {'int': 2341} |
| `kind` | {'str': 2341} |
| `playwrightServerPssKb` | {'int': 2341} |
| `playwrightWorkerPssKb` | {'int': 2341} |
| `sandHostPssKb` | {'int': 2341} |
| `sessionSyncPssKb` | {'int': 2341} |
| `supervisorPssKb` | {'int': 2341} |
| `uaGovernorPssKb` | {'int': 2341} |
| `unrecognizedNodeProcesses` | {'int': 2341} |
| `unrecognizedNodePssKb` | {'int': 2341} |
| `webBotAuthPssKb` | {'int': 2341} |
| `windowRouterPssKb` | {'int': 2341} |
| `xfcePanelPssKb` | {'int': 2341} |
| `xvfbPssKb` | {'int': 2341} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 577} |
| `kind` | {'str': 577} |
| `source` | {'str': 577} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2341 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
