# sandbox_telemetry_parse — 2026-12-22 07:28:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7358755 lines=15959
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7181 |
| `process_role_sample` | 7181 |
| `store_fuse_start` | 1585 |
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
| `chromeBrowserPssKb` | {'int': 7181} |
| `chromeGpuPssKb` | {'int': 7181} |
| `chromeOtherPssKb` | {'int': 7181} |
| `chromeProcesses` | {'int': 7181} |
| `chromeProfiles` | {'int': 7181} |
| `chromeRendererMaxPssKb` | {'int': 7181} |
| `chromeRendererPssKb` | {'int': 7181} |
| `chromeRenderers` | {'int': 7181} |
| `chromeTabs` | {'int': 7181} |
| `chromeTabsProbedProfiles` | {'int': 7181} |
| `chromeUtilityPssKb` | {'int': 7181} |
| `desktopPssKb` | {'int': 7181} |
| `hostPssKb` | {'int': 7181} |
| `kind` | {'str': 7181} |
| `memAvailableKb` | {'int': 7181} |
| `memTotalKb` | {'int': 7181} |
| `otherPssKb` | {'int': 7181} |
| `processes` | {'int': 7181} |
| `pssFallbackProcesses` | {'int': 7181} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7181} |
| `boundedLogPssKb` | {'int': 7181} |
| `boxNodeOtherPssKb` | {'int': 7181} |
| `cookiePersistPssKb` | {'int': 7181} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7181} |
| `execDaemonWindowProcesses` | {'int': 7181} |
| `execDaemonWindowPssKb` | {'int': 7181} |
| `kind` | {'str': 7181} |
| `playwrightServerPssKb` | {'int': 7181} |
| `playwrightWorkerPssKb` | {'int': 7181} |
| `sandHostPssKb` | {'int': 7181} |
| `sessionSyncPssKb` | {'int': 7181} |
| `supervisorPssKb` | {'int': 7181} |
| `uaGovernorPssKb` | {'int': 7181} |
| `unrecognizedNodeProcesses` | {'int': 7181} |
| `unrecognizedNodePssKb` | {'int': 7181} |
| `webBotAuthPssKb` | {'int': 7181} |
| `windowRouterPssKb` | {'int': 7181} |
| `xfcePanelPssKb` | {'int': 7181} |
| `xvfbPssKb` | {'int': 7181} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1585} |
| `kind` | {'str': 1585} |
| `source` | {'str': 1585} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7181 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
