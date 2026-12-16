# sandbox_telemetry_parse — 2026-12-16 07:21:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3397702 lines=7437
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3312 |
| `process_role_sample` | 3312 |
| `store_fuse_start` | 803 |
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
| `chromeBrowserPssKb` | {'int': 3312} |
| `chromeGpuPssKb` | {'int': 3312} |
| `chromeOtherPssKb` | {'int': 3312} |
| `chromeProcesses` | {'int': 3312} |
| `chromeProfiles` | {'int': 3312} |
| `chromeRendererMaxPssKb` | {'int': 3312} |
| `chromeRendererPssKb` | {'int': 3312} |
| `chromeRenderers` | {'int': 3312} |
| `chromeTabs` | {'int': 3312} |
| `chromeTabsProbedProfiles` | {'int': 3312} |
| `chromeUtilityPssKb` | {'int': 3312} |
| `desktopPssKb` | {'int': 3312} |
| `hostPssKb` | {'int': 3312} |
| `kind` | {'str': 3312} |
| `memAvailableKb` | {'int': 3312} |
| `memTotalKb` | {'int': 3312} |
| `otherPssKb` | {'int': 3312} |
| `processes` | {'int': 3312} |
| `pssFallbackProcesses` | {'int': 3312} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3312} |
| `boundedLogPssKb` | {'int': 3312} |
| `boxNodeOtherPssKb` | {'int': 3312} |
| `cookiePersistPssKb` | {'int': 3312} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3312} |
| `execDaemonWindowProcesses` | {'int': 3312} |
| `execDaemonWindowPssKb` | {'int': 3312} |
| `kind` | {'str': 3312} |
| `playwrightServerPssKb` | {'int': 3312} |
| `playwrightWorkerPssKb` | {'int': 3312} |
| `sandHostPssKb` | {'int': 3312} |
| `sessionSyncPssKb` | {'int': 3312} |
| `supervisorPssKb` | {'int': 3312} |
| `uaGovernorPssKb` | {'int': 3312} |
| `unrecognizedNodeProcesses` | {'int': 3312} |
| `unrecognizedNodePssKb` | {'int': 3312} |
| `webBotAuthPssKb` | {'int': 3312} |
| `windowRouterPssKb` | {'int': 3312} |
| `xfcePanelPssKb` | {'int': 3312} |
| `xvfbPssKb` | {'int': 3312} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 803} |
| `kind` | {'str': 803} |
| `source` | {'str': 803} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3312 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
