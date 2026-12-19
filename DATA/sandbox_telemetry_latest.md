# sandbox_telemetry_parse — 2026-12-19 02:21:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6375377 lines=13833
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6219 |
| `process_role_sample` | 6219 |
| `store_fuse_start` | 1385 |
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
| `chromeBrowserPssKb` | {'int': 6219} |
| `chromeGpuPssKb` | {'int': 6219} |
| `chromeOtherPssKb` | {'int': 6219} |
| `chromeProcesses` | {'int': 6219} |
| `chromeProfiles` | {'int': 6219} |
| `chromeRendererMaxPssKb` | {'int': 6219} |
| `chromeRendererPssKb` | {'int': 6219} |
| `chromeRenderers` | {'int': 6219} |
| `chromeTabs` | {'int': 6219} |
| `chromeTabsProbedProfiles` | {'int': 6219} |
| `chromeUtilityPssKb` | {'int': 6219} |
| `desktopPssKb` | {'int': 6219} |
| `hostPssKb` | {'int': 6219} |
| `kind` | {'str': 6219} |
| `memAvailableKb` | {'int': 6219} |
| `memTotalKb` | {'int': 6219} |
| `otherPssKb` | {'int': 6219} |
| `processes` | {'int': 6219} |
| `pssFallbackProcesses` | {'int': 6219} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6219} |
| `boundedLogPssKb` | {'int': 6219} |
| `boxNodeOtherPssKb` | {'int': 6219} |
| `cookiePersistPssKb` | {'int': 6219} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6219} |
| `execDaemonWindowProcesses` | {'int': 6219} |
| `execDaemonWindowPssKb` | {'int': 6219} |
| `kind` | {'str': 6219} |
| `playwrightServerPssKb` | {'int': 6219} |
| `playwrightWorkerPssKb` | {'int': 6219} |
| `sandHostPssKb` | {'int': 6219} |
| `sessionSyncPssKb` | {'int': 6219} |
| `supervisorPssKb` | {'int': 6219} |
| `uaGovernorPssKb` | {'int': 6219} |
| `unrecognizedNodeProcesses` | {'int': 6219} |
| `unrecognizedNodePssKb` | {'int': 6219} |
| `webBotAuthPssKb` | {'int': 6219} |
| `windowRouterPssKb` | {'int': 6219} |
| `xfcePanelPssKb` | {'int': 6219} |
| `xvfbPssKb` | {'int': 6219} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1385} |
| `kind` | {'str': 1385} |
| `source` | {'str': 1385} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6219 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
